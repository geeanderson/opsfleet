# EKS with Karpenter - Multi-Architecture Auto-Scaling

Production-ready EKS cluster with Karpenter for cost-optimized node provisioning across x86_64 and ARM64 architectures with Spot instances.

## Architecture

**Infrastructure:**
- EKS 1.31 in dedicated VPC across 3 AZs
- Karpenter v1.0.1 for dynamic node provisioning
- Managed node group for system components
- VPC CNI with prefix delegation, EBS CSI driver

**Node Pools:**
- **x86_64**: Flexible instance selection (c/m/r/t families, gen 5+, 2-32 vCPUs)
- **ARM64**: Graviton instances (c6g/c7g, m6g/m7g, r6g/r7g, t4g, 2-64 vCPUs)
- Both use Spot instances with automatic consolidation

**Cost Optimization:**
- ~70% savings with Spot instances
- Additional 20% savings with ARM64/Graviton
- Automatic consolidation after 1 minute idle
- Single NAT gateway (configure `single_nat_gateway = false` in production for HA)

## Prerequisites

### Required Tools

- AWS CLI v2+
- Terraform v1.5+
- kubectl (matching EKS version)
- Helm v3.12+

Verify installations:
```bash
aws --version && terraform version && kubectl version --client && helm version
```

### AWS Credentials

Configure AWS credentials with appropriate permissions:
```bash
aws configure
aws sts get-caller-identity
```

Required IAM permissions:
- EC2, VPC, EKS management
- IAM role creation
- S3, CloudWatch access
- Service-linked role creation (or pre-existing roles)

### AWS Service-Linked Roles

**CRITICAL:** Create the EC2 Spot service-linked role before deploying. Without this role, Spot provisioning fails with AuthFailure errors.

```bash
aws iam create-service-linked-role --aws-service-name spot.amazonaws.com
```

If the role exists, you'll receive an error stating the role name is already taken. This is expected and safe to ignore.

## Directory Structure

```
terraform/
├── *.tf                    # Terraform configuration
├── karpenter-config/       # NodePool and EC2NodeClass manifests
├── examples/               # Sample deployments (x86, ARM64, multi-arch)
├── docs/                   # General Docs (Architecture, Deployment Guide and test Results)
└── *.md                    # Documentation
```

## Deployment

### Initialize and Deploy

```bash
cd terraform/
terraform init
terraform plan
terraform apply  # Completes in 15-20 minutes
```

### Configure kubectl

```bash
aws eks update-kubeconfig --region us-east-1 --name innovate-dev
kubectl get nodes
kubectl get pods -n karpenter
```

### Apply Karpenter NodePools and EC2NodeClasses

**REQUIRED:** Karpenter NodePools are Kubernetes CRDs that must be applied after the controller is running.

```bash
kubectl apply -f karpenter-config/
kubectl get nodepools
kubectl get ec2nodeclasses
```

Verify both NodePools are ready:
```bash
kubectl get nodepools -o wide
# Expected: x86-spot (Ready), arm64-spot (Ready)
```

### Verify Multi-Architecture Provisioning

Deploy test workloads to validate x86_64 and ARM64 node provisioning:

```bash
kubectl apply -f examples/deployment-x86.yaml
kubectl apply -f examples/deployment-arm64.yaml
kubectl apply -f examples/deployment-multi-arch.yaml

# Monitor Karpenter provisioning
kubectl logs -f -n karpenter -l app.kubernetes.io/name=karpenter
kubectl get nodes -L kubernetes.io/arch,karpenter.sh/capacity-type,nodepool
```

## Deploying Workloads

### Target Specific Architecture

**x86_64:**
```yaml
spec:
  template:
    spec:
      nodeSelector:
        kubernetes.io/arch: amd64
        nodepool: x86-spot
```

**ARM64:**
```yaml
spec:
  template:
    spec:
      nodeSelector:
        kubernetes.io/arch: arm64
        nodepool: arm64-spot
```

### Multi-Architecture (Automatic Selection)

Omit nodeSelector to allow Karpenter to select the most cost-effective architecture. Container images must support both x86_64 and ARM64.

```yaml
spec:
  template:
    spec:
      # No nodeSelector - Karpenter picks best option
      containers:
      - name: app
        image: nginx:alpine  # Multi-arch image
```

### Advanced Scheduling

```yaml
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values: [arm64]
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: [spot]
```

## Configuration

### Customize Deployment

Configure variables in `terraform.tfvars`:

```hcl
aws_region        = "us-east-1"
project_name      = "eks-karpenter"
environment       = "dev"
cluster_version   = "1.31"
karpenter_version = "1.0.1"

# Production HA requires false
single_nat_gateway = true
```

### NodePool Limits

Modify resource limits in `karpenter-config/nodepool-*.yaml`:

```yaml
limits:
  cpu: "1000"
  memory: "1000Gi"

disruption:
  consolidateAfter: 1m
  budgets:
    - nodes: "10%"
```

## Operations

### Monitor Karpenter

```bash
kubectl logs -f -n karpenter -l app.kubernetes.io/name=karpenter
kubectl describe nodepool x86-spot
kubectl get nodes -L kubernetes.io/arch,nodepool,karpenter.sh/capacity-type
```

### Scale Workloads

```bash
kubectl scale deployment nginx-arm64 --replicas=10
# Karpenter provisions nodes automatically
```

### Check Spot Interruptions

```bash
kubectl get events --sort-by='.lastTimestamp' | grep -i spot
aws sqs get-queue-attributes \
  --queue-url $(terraform output -raw karpenter_queue_name) \
  --attribute-names ApproximateNumberOfMessages
```

## Troubleshooting

### Pods Stuck Pending

```bash
kubectl describe pod <pod-name>
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=100
```

**Common causes:**
- NodePool limits reached (check `kubectl describe nodepool`)
- Invalid node selectors or affinity rules
- Insufficient Spot capacity in selected instance types/AZs

**Resolution:**
- Increase NodePool CPU/memory limits
- Expand instance type selection in EC2NodeClass
- Remove restrictive scheduling constraints

### Karpenter Controller Issues

```bash
kubectl get pods -n karpenter
kubectl describe pod -n karpenter -l app.kubernetes.io/name=karpenter
kubectl rollout restart deployment karpenter -n karpenter
```

### High Costs

```bash
kubectl top nodes
kubectl get nodes --show-labels
```

Review consolidation policy and adjust pod resource requests. Enable debug logging in Karpenter for detailed provisioning decisions.

## Cost Estimate (us-east-1)

| Component                             | Monthly Cost |
|---------------------------------------|--------------|
| EKS Control Plane                     | $73          |
| NAT Gateway                           | $32          |
| System Nodes (2x t3.medium On-Demand) | $60          |
| Karpenter Nodes (10x mixed Spot)      | $150-200     |
| Data Transfer                         | $20-50       |
| **Total**                             | **$335-415** |

On-Demand equivalent: ~$1,200/month (65-70% savings)

## Security

- Nodes in private subnets with NAT egress
- IMDSv2 required on all instances
- EBS volumes encrypted at rest
- IRSA for fine-grained pod IAM permissions
- Security groups follow least-privilege
- Control plane endpoint: public + private (restrict public access via CIDR for production)

## Cleanup

```bash
# Delete Karpenter-managed nodes first
kubectl delete nodepools --all
kubectl get nodes -w  # Wait for termination

# Delete workloads
kubectl delete -f examples/

# Destroy infrastructure
terraform destroy
```

## Production Recommendations

1. **High Availability:**
   - Set `single_nat_gateway = false`
   - Use PodDisruptionBudgets
   - Multiple replicas with topology spread constraints

2. **Monitoring:**
   - CloudWatch Container Insights
   - Prometheus + Grafana
   - Alert on pending pods and spot interruptions

3. **Security:**
   - Restrict control plane endpoint CIDR
   - Enable secrets encryption at rest
   - Implement network policies
   - Regular AMI and addon updates

4. **GitOps:**
   - Store Karpenter configs in Git
   - Use ArgoCD
   - Automated deployments

5. **Backup:**
   - Store Terraform state in S3 with versioning
   - Enable state locking with DynamoDB
   - Regular EBS snapshots for stateful workloads

---

===================================================
**Document Version:** 1.0
**Date:** February 2026
**Author:** Geanderson Santos - DevOps Engineer/SRE
===================================================