# Architecture Documentation

## Overview

Architecture and design decisions for EKS 1.31 cluster with Karpenter-based multi-architecture auto-scaling.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              AWS Region (us-east-1)                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                           VPC (10.0.0.0/16)                         ││
│  │                                                                     ││
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   ││
│  │  │   us-east-1a     │  │   us-east-1b     │  │   us-east-1c     │   ││
│  │  │                  │  │                  │  │                  │   ││
│  │  │  ┌────────────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │   ││
│  │  │  │ Public     │  │  │  │ Public     │  │  │  │ Public     │  │   ││
│  │  │  │ 10.0.101/24│◄─┼──┼──┤ 10.0.102/24│◄─┼──┼──┤ 10.0.103/24│  │   ││
│  │  │  └─────┬──────┘  │  │  └────────────┘  │  │  └────────────┘  │   ││
│  │  │        │         │  │                  │  │                  │   ││
│  │  │  ┌─────▼──────┐  │  │                  │  │                  │   ││
│  │  │  │ NAT Gateway│  │  │                  │  │                  │   ││
│  │  │  └─────┬──────┘  │  │                  │  │                  │   ││
│  │  │        │         │  │                  │  │                  │   ││
│  │  │  ┌─────▼──────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │   ││
│  │  │  │ Private    │  │  │  │ Private    │  │  │  │ Private    │  │   ││
│  │  │  │ 10.0.1/24  │  │  │  │ 10.0.2/24  │  │  │  │ 10.0.3/24  │  │   ││
│  │  │  │            │  │  │  │            │  │  │  │            │  │   ││
│  │  │  │ ┌────────┐ │  │  │  │ ┌────────┐ │  │  │  │ ┌────────┐ │  │   ││
│  │  │  │ │EKS Node│ │  │  │  │ │EKS Node│ │  │  │  │ │EKS Node│ │  │   ││
│  │  │  │ │(System)│ │  │  │  │ │(System)│ │  │  │  │ │        │ │  │   ││
│  │  │  │ └────────┘ │  │  │  │ └────────┘ │  │  │  │ └────────┘ │  │   ││
│  │  │  │            │  │  │  │            │  │  │  │            │  │   ││
│  │  │  │ ┌────────┐ │  │  │  │ ┌────────┐ │  │  │  │ ┌────────┐ │  │   ││
│  │  │  │ │Karpenter │  │  │  │ │Karpenter││  │  │  │ Karpenter│ │  │   ││
│  │  │  │ │x86 Spot│ │  │  │  │ ARM Spot │ │  │  │  │ Nodes    │ │  │   ││
│  │  │  │ └────────┘ │  │  │  │ └────────┘ │  │  │  │ └────────┘ │  │   ││
│  │  │  └────────────┘  │  │  └────────────┘  │  │  └────────────┘  │   ││
│  │  └──────────────────┘  └──────────────────┘  └──────────────────┘   ││
│  │                                                                     ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                          EKS Control Plane                          ││
│  │                          (Managed by AWS)                           ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                         Supporting Services                         ││
│  │  • SQS Queue (Spot Interruption Handling)                           ││
│  │  • IAM Roles (IRSA for Karpenter, VPC CNI, EBS CSI)                 ││
│  │  • Security Groups (Cluster, Nodes)                                 ││
│  └─────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. VPC (Virtual Private Cloud)

**Configuration:**
- CIDR: 10.0.0.0/16
- 3 Availability Zones (us-east-1a, 1b, 1c)
- 3 Public Subnets (10.0.101.0/24, 10.0.102.0/24, 10.0.103.0/24)
- 3 Private Subnets (10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24)

**Features:**
- Single NAT Gateway in us-east-1a (cost optimization)
- Internet Gateway for public subnet access
- DNS support and hostnames enabled
- Subnet tagging for EKS and Karpenter discovery

**Design rationale:**
- Multi-AZ deployment for high availability
- Private subnets isolate workload nodes from internet
- NAT Gateway provides private subnet egress
- Single NAT reduces cost by 67% ($32 vs $96/month)

### 2. EKS Cluster

**Configuration:**
- Kubernetes Version: 1.31 (latest at time of creation)
- Control Plane: Fully managed by AWS
- Endpoint Access: Both public and private enabled

**Managed Node Group (System Nodes):**
- Name: initial
- Instance Type: t3.medium
- Capacity: 2-3 nodes (desired: 2)
- Capacity Type: On-Demand (for stability)
- Purpose: Run critical system components
  - Karpenter controller
  - CoreDNS
  - VPC CNI
  - EBS CSI driver
- Taint: CriticalAddonsOnly=true:NoSchedule

**Addons:**
1. **vpc-cni**: Network plugin for pod networking
   - Prefix delegation enabled
   - Pod ENI enabled
   - Network policies enabled

2. **coredns**: DNS service for cluster

3. **kube-proxy**: Network proxy for services

4. **aws-ebs-csi-driver**: EBS volume provisioning

**Design rationale:**
- Managed node group provides stable foundation for Karpenter controller
- Taint isolates system components from application workloads
- Latest Kubernetes version (1.31) includes security patches and new features
- IRSA eliminates need for node-level AWS credentials

### 3. Karpenter

**Version:** 1.0.1 (installed via Helm)

**Controller Configuration:**
- Namespace: karpenter
- Replicas: 2 (high availability)
- Resources:
  - Requests: 1 CPU, 1Gi memory
  - Limits: 2 CPU, 2Gi memory
- Webhook: Enabled for validation

**IAM Roles:**
1. **Controller Role** (IRSA):
   - Permissions to launch/terminate EC2 instances
   - SQS queue access for interruption handling
   - EC2 describe permissions for discovery

2. **Node Role**:
   - EKS worker node permissions
   - ECR pull permissions
   - SSM access for debugging

**SQS Queue:**
- Purpose: Receive EC2 Spot interruption notifications
- Karpenter subscribes to gracefully handle interruptions
- 2-minute warning before termination

**Design rationale:**
- Helm chart simplifies version management and upgrades
- Two replicas ensure controller availability during updates
- IRSA provides least-privilege AWS API access
- SQS queue receives 2-minute early warning for Spot interruptions

### 4. Karpenter NodePools

#### x86_64 NodePool (x86-spot)

**Configuration:**
```yaml
Architecture: amd64
Capacity Type: Spot only
Instance Categories: c, m, r, t
Instance Generations: 5+
CPU Range: 2-32 vCPUs
Weight: 10
```

**Features:**
- Flexible instance type selection across categories
- Spot instances for cost savings
- Consolidation after 1 minute of underutilization
- Disruption budget: 10% of nodes
- No taints (general purpose)

**Instance Type Examples:**
- c5.large, c5.xlarge, c6i.2xlarge
- m5.large, m5.xlarge, m6i.2xlarge
- r5.large, r6i.xlarge
- t3.medium, t3.large

**Design rationale:**
- Broad instance selection increases Spot availability (reduces interruptions)
- Multiple generations enable price optimization
- Diverse families (c/m/r/t) support varied workload requirements
- Weight 10 (vs ARM64 weight 20) deprioritizes x86 for cost savings

#### ARM64 NodePool (arm64-spot)

**Configuration:**
```yaml
Architecture: arm64
Capacity Type: Spot only
Instance Families: c6g, c7g, m6g, m7g, r6g, r7g, t4g
CPU Range: 2-64 vCPUs
Weight: 20
```

**Features:**
- Graviton2/Graviton3 processors
- Spot instances for additional savings
- Consolidation after 1 minute of underutilization
- Disruption budget: 10% of nodes
- No taints (general purpose)

**Instance Type Examples:**
- c6g.large, c6g.xlarge, c7g.2xlarge
- m6g.large, m6g.xlarge, m7g.2xlarge
- r6g.large, r6g.xlarge, r7g.2xlarge
- t4g.small, t4g.medium

**Design rationale:**
- Graviton2/3 delivers 20-40% better price/performance than x86
- Latest generations (c7g/m7g/r7g) offer highest efficiency
- Weight 20 prioritizes ARM64 selection for cost reduction
- Explicit family list ensures Graviton processors (not older ARM chips)

### 5. EC2NodeClasses

Both x86 and ARM64 node classes share:

**AMI Selection:**
- Amazon Linux 2023 (AL2023)
- Latest EKS-optimized AMI for respective architecture
- Automatically updates to latest AMI

**Storage:**
- Root Volume: 100GB GP3 EBS
- IOPS: 3000
- Throughput: 125 MB/s
- Encrypted: Yes
- Delete on termination: Yes

**Security:**
- IMDSv2 required (prevents SSRF attacks)
- Instance metadata hop limit: 2
- IAM instance profile attached

**Discovery:**
- Subnets: Tagged with `karpenter.sh/discovery`
- Security Groups: Tagged with `karpenter.sh/discovery`
- Automatic discovery by Karpenter

**Design rationale:**
- AL2023 provides extended support (5 years) and quarterly updates
- GP3 delivers 20% better cost efficiency than GP2
- Default encryption protects data at rest (compliance requirement)
- IMDSv2 prevents SSRF attacks and credential theft
- Tag-based discovery eliminates hardcoded resource IDs

## Network Flow

### Pod to Internet

```
Pod → Node → NAT Gateway → Internet Gateway → Internet
```

### Pod to Pod (Same Node)

```
Pod A → veth → Bridge → veth → Pod B
```

### Pod to Pod (Different Nodes)

```
Pod A → veth → ENI → VPC Routing → ENI → veth → Pod B
```

### External to Service (LoadBalancer)

```
Internet → IGW → ELB → NodePort → kube-proxy → Pod
```

## Security Architecture

### Network Security

1. **Layers:**
   - VPC isolation
   - Security groups (cluster, node)
   - Network policies (optional)

2. **Security Groups:**
   - Cluster SG: EKS control plane
   - Node SG: Worker nodes
   - Rules: Minimal required access

3. **Private Subnets:**
   - Nodes not directly accessible from internet
   - Egress via NAT Gateway

### Identity and Access

1. **IRSA (IAM Roles for Service Accounts):**
   - Fine-grained pod permissions
   - No static credentials
   - AWS STS temporary credentials

2. **Node IAM Roles:**
   - Worker node permissions
   - ECR, EC2, EBS access
   - SSM for debugging

3. **Kubernetes RBAC:**
   - Service account permissions
   - Namespace isolation
   - Role-based access

### Data Security

1. **Encryption:**
   - EBS volumes encrypted at rest
   - Secrets encryption at rest (optional)
   - TLS for control plane communication

2. **Secrets Management:**
   - Kubernetes secrets
   - AWS Secrets Manager (optional)
   - External Secrets Operator (optional)

## Scaling Architecture

### Horizontal Scaling (Karpenter)

**Provisioning flow:**
1. Pod unschedulable (insufficient resources on existing nodes)
2. Kubernetes marks pod Pending
3. Karpenter detects pending pod within seconds
4. Analyzes requirements: CPU, memory, architecture, node selectors, affinity rules, tolerations
5. Calculates optimal instance type(s) considering cost and availability
6. Launches EC2 instance via AWS API
7. Node joins cluster (30-60 seconds typical)
8. Scheduler places pod on new node

**Consolidation flow:**
1. Karpenter continuously evaluates node utilization
2. After 1 minute of underutilization:
   - Simulate pod placement on remaining nodes
   - Verify disruption budgets honored
   - Cordon underutilized node
   - Drain pods (respecting termination grace periods)
   - Terminate empty node
3. Automatic cost reduction without manual intervention

### Vertical Scaling (VPA)

Not included by default, but can be added:
- Vertical Pod Autoscaler
- Right-sizes pod resource requests
- Works alongside Karpenter

### Application Scaling (HPA)

Not included by default, but commonly used:
- Horizontal Pod Autoscaler
- Scales pod replicas based on metrics
- Triggers Karpenter to add nodes as needed

## Cost Optimization

### Strategies Implemented

1. **Spot Instances:**
   - ~70% savings vs On-Demand
   - Graceful interruption handling
   - Diverse instance selection

2. **ARM64/Graviton:**
   - 20-40% better price/performance
   - Prioritized via weight
   - Latest generations

3. **Consolidation:**
   - Automatic node optimization
   - Removes underutilized nodes
   - Bin-packing for efficiency

4. **Single NAT Gateway:**
   - $32/month vs $96/month (HA)
   - Suitable for dev/test
   - Upgrade to HA for production

5. **Right-sizing:**
   - Flexible instance selection
   - Karpenter picks optimal size
   - No over-provisioning

### Cost Breakdown (Monthly, us-east-1)

```
EKS Control Plane:           $73
NAT Gateway:                 $32
System Nodes (2x t3.medium): $60
Karpenter Nodes (estimated):$150-200
Data Transfer:               $20-50
────────────────────────────────
Total:                      ~$335-415/month
```

**Comparison to On-Demand:**
- On-Demand equivalent: ~$1,200/month
- Savings: ~65-70%

## High Availability

### Control Plane

- Managed by AWS across multiple AZs
- Automatic failover
- 99.95% SLA

### Worker Nodes

- Multiple AZs (3)
- Karpenter spreads across AZs
- Topology spread constraints (optional)

### Application Level

**Production requirements:**
1. Multiple replicas (minimum 3 across AZs)
2. PodDisruptionBudgets (prevent simultaneous disruption)
3. Topology spread constraints (distribute across zones/nodes)
4. Liveness and readiness probes
5. Rolling update strategy with surge/unavailable limits

### Data

- EBS volumes in single AZ
- Use EBS snapshots for backup
- Consider EFS for multi-AZ storage

## Disaster Recovery

### Backup Components

1. **Terraform State:**
   - Store in S3 with versioning
   - Enable state locking with DynamoDB

2. **Kubernetes Manifests:**
   - Git repository (GitOps)
   - Version controlled

3. **Application Data:**
   - EBS snapshots
   - Application-specific backups

### Recovery Procedures

1. **Region failure:**
   - Execute Terraform in new region
   - Restore persistent data from snapshots
   - Update Route53 DNS records

2. **Cluster failure:**
   - Redeploy cluster in same region via Terraform
   - Apply Kubernetes manifests from Git
   - Restore stateful data from backups

3. **Node failure:**
   - Automated: Karpenter detects and provisions replacement
   - Kubernetes reschedules pods automatically

## Monitoring and Observability

### Recommended Additions in the future after cluster deployed

1. **Metrics:**
   - Prometheus
   - CloudWatch Container Insights
   - Karpenter metrics

2. **Logging:**
   - CloudWatch Logs
   - Another Centralized logging solution

3. **Tracing:**
   - OpenTelemetry

4. **Dashboards:**
   - Grafana
   - CloudWatch Dashboards

### Key Metrics

- Node count, CPU/memory utilization
- Spot interruption frequency
- Pod pending duration (target: <60 seconds)
- Karpenter provisioning latency
- Cost allocation by namespace/label
- Scheduling failure events

## Future Enhancements

### Improvements

1. **GitOps:**
   - ArgoCD
   - Automated deployments
   - Drift detection

2. **Service Mesh:**
   - Istio
   - Traffic management

3. **Policy Enforcement:**
   - Pod Security Standards
   - Network policies

4. **Advanced Monitoring:**
   - Full observability stack
   - Custom dashboards
   - Automated alerting

5. **CI/CD Integration:**
   - GitHub Actions
   - Automated testing

---

===================================================
**Document Version:** 1.0
**Date:** February 2026
**Author:** Geanderson Santos - DevOps Engineer/SRE
===================================================