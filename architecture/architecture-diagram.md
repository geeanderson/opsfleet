# Architecture Diagrams - Innovate Inc.

This document contains Mermaid diagrams for the Innovate Inc. cloud architecture.

## 1. High-Level Multi-Account Architecture

```mermaid
graph TB
    subgraph "AWS Organizations"
        ROOT[Management Account<br/>Billing & Organization Policies]

        subgraph "Security OU"
            SEC[Security Account<br/>CloudTrail, IAM Identity Center]
        end

        subgraph "Infrastructure OU"
            SHARED[Shared Services Account<br/>ECR, Monitoring, DNS]
        end

        subgraph "Workloads OU"
            PROD[Production Account<br/>Prod EKS, RDS, VPC]
            NONPROD[Non-Production Account<br/>Dev/Staging Environments]
        end
    end

    ROOT -->|Manages| SEC
    ROOT -->|Manages| SHARED
    ROOT -->|Manages| PROD
    ROOT -->|Manages| NONPROD

    SEC -->|Security Monitoring| PROD
    SEC -->|Security Monitoring| NONPROD
    SHARED -->|CI/CD Pipelines| PROD
    SHARED -->|CI/CD Pipelines| NONPROD

    style ROOT fill:#ff9999
    style SEC fill:#ffcc99
    style SHARED fill:#99ccff
    style PROD fill:#99ff99
    style NONPROD fill:#ffff99
```

## 2. Production VPC Network Architecture

```mermaid
graph TB
    subgraph "AWS Cloud - us-east-1"
        IGW[Internet Gateway]

        subgraph "VPC 10.0.0.0/16"
            subgraph "Availability Zone 1a"
                PUB1[Public Subnet<br/>10.0.1.0/24<br/>ALB, NAT Gateway]
                PRIV1[Private App Subnet<br/>10.0.11.0/24<br/>EKS Nodes]
                DATA1[Private Data Subnet<br/>10.0.21.0/24<br/>RDS Primary]
            end

            subgraph "Availability Zone 1b"
                PUB2[Public Subnet<br/>10.0.2.0/24<br/>NAT Gateway]
                PRIV2[Private App Subnet<br/>10.0.12.0/24<br/>EKS Nodes]
                DATA2[Private Data Subnet<br/>10.0.22.0/24<br/>RDS Standby]
            end

            subgraph "Availability Zone 1c"
                PUB3[Public Subnet<br/>10.0.3.0/24<br/>NAT Gateway]
                PRIV3[Private App Subnet<br/>10.0.13.0/24<br/>EKS Nodes]
                DATA3[Private Data Subnet<br/>10.0.23.0/24<br/>Read Replica]
            end

            NAT1[NAT Gateway 1]
            NAT2[NAT Gateway 2]
            NAT3[NAT Gateway 3]
        end
    end

    INTERNET[Internet Users]

    INTERNET -->|HTTPS| IGW
    IGW -->|Route| PUB1
    IGW -->|Route| PUB2
    IGW -->|Route| PUB3

    PUB1 -.->|Hosts| NAT1
    PUB2 -.->|Hosts| NAT2
    PUB3 -.->|Hosts| NAT3

    PRIV1 -->|Internet Access| NAT1
    PRIV2 -->|Internet Access| NAT2
    PRIV3 -->|Internet Access| NAT3

    PRIV1 -.->|DB Access| DATA1
    PRIV2 -.->|DB Access| DATA2
    PRIV3 -.->|DB Access| DATA3

    DATA1 -.->|Sync Replication| DATA2
    DATA1 -.->|Async Replication| DATA3

    style INTERNET fill:#e1f5ff
    style IGW fill:#4caf50
    style NAT1 fill:#ff9800
    style NAT2 fill:#ff9800
    style NAT3 fill:#ff9800
    style PUB1 fill:#b3e5fc
    style PUB2 fill:#b3e5fc
    style PUB3 fill:#b3e5fc
    style PRIV1 fill:#c8e6c9
    style PRIV2 fill:#c8e6c9
    style PRIV3 fill:#c8e6c9
    style DATA1 fill:#ffccbc
    style DATA2 fill:#ffccbc
    style DATA3 fill:#ffccbc
```

## 3. Application Architecture and Data Flow

```mermaid
graph TB
    subgraph "External"
        USER[End Users<br/>Web/Mobile]
        DEV[Developers<br/>Git Push]
    end

    subgraph "Edge & CDN"
        R53[Route 53<br/>DNS]
        CF[CloudFront<br/>CDN - Static Assets]
        WAF[AWS WAF<br/>Web Application Firewall]
    end

    subgraph "Production VPC"
        subgraph "Public Subnets"
            ALB[Application Load Balancer<br/>TLS Termination]
        end

        subgraph "Private App Subnets - EKS Cluster"
            subgraph "EKS Control Plane"
                CP[EKS Master Nodes<br/>Managed by AWS]
            end

            subgraph "EKS Worker Nodes"
                NG1[Node Group: General Purpose<br/>t3.medium x3-10]

                subgraph "Frontend Pods"
                    FE1[React App Pod 1]
                    FE2[React App Pod 2]
                    FE3[React App Pod 3]
                end

                subgraph "Backend Pods"
                    BE1[Flask Backend Pod 1]
                    BE2[Flask Backend Pod 2]
                    BE3[Flask Backend Pod 3]
                end
            end
        end

        subgraph "Private Data Subnets"
            RDS_PRIMARY[RDS PostgreSQL<br/>Primary - Multi-AZ<br/>db.r6g.large]
            RDS_STANDBY[RDS Standby<br/>Auto Failover]
            RDS_REPLICA[Read Replica<br/>Read Scaling]
        end

        subgraph "Security & Secrets"
            SM[Secrets Manager<br/>DB Credentials]
            KMS[KMS<br/>Encryption Keys]
        end
    end

    subgraph "External Services"
        subgraph "CI/CD - GitHub"
            GITHUB[GitHub<br/>Source Code & Actions]
            GH_ACTIONS[GitHub Actions<br/>Build & Deploy]
        end

        subgraph "Container Registry"
            ECR[ECR<br/>Container Registry]
        end
    end

    subgraph "Shared Services Account"
        subgraph "Monitoring"
            CW[CloudWatch<br/>Metrics & Logs]
            PROM[Prometheus<br/>Kubernetes Metrics]
            GRAF[Grafana<br/>Dashboards]
        end
    end

    USER -->|DNS Query| R53
    R53 -->|Resolve| WAF
    WAF -->|Filter| ALB
    USER -->|Static Assets| CF

    ALB -->|Route /api| BE1
    ALB -->|Route /api| BE2
    ALB -->|Route /api| BE3
    ALB -->|Route /| FE1
    ALB -->|Route /| FE2
    ALB -->|Route /| FE3

    BE1 -->|Write| RDS_PRIMARY
    BE2 -->|Write| RDS_PRIMARY
    BE3 -->|Write| RDS_PRIMARY

    BE1 -.->|Read| RDS_REPLICA
    BE2 -.->|Read| RDS_REPLICA
    BE3 -.->|Read| RDS_REPLICA

    RDS_PRIMARY -.->|Sync Replication| RDS_STANDBY
    RDS_PRIMARY -.->|Async Replication| RDS_REPLICA

    BE1 -->|Get Secrets| SM
    BE2 -->|Get Secrets| SM
    BE3 -->|Get Secrets| SM

    SM -->|Decrypt| KMS
    RDS_PRIMARY -->|Encrypt| KMS

    DEV -->|Git Push| GITHUB
    GITHUB -->|Trigger| GH_ACTIONS
    GH_ACTIONS -->|Build & Push| ECR
    ECR -->|Pull Image| NG1

    NG1 -.->|Metrics| PROM
    BE1 -.->|Logs| CW
    BE2 -.->|Logs| CW
    BE3 -.->|Logs| CW
    FE1 -.->|Logs| CW
    FE2 -.->|Logs| CW
    FE3 -.->|Logs| CW
    PROM -.->|Visualize| GRAF

    style USER fill:#e3f2fd
    style DEV fill:#e3f2fd
    style R53 fill:#4caf50
    style CF fill:#4caf50
    style WAF fill:#f44336
    style ALB fill:#2196f3
    style CP fill:#9c27b0
    style FE1 fill:#03a9f4
    style FE2 fill:#03a9f4
    style FE3 fill:#03a9f4
    style BE1 fill:#ff9800
    style BE2 fill:#ff9800
    style BE3 fill:#ff9800
    style RDS_PRIMARY fill:#4caf50
    style RDS_STANDBY fill:#8bc34a
    style RDS_REPLICA fill:#cddc39
    style SM fill:#e91e63
    style KMS fill:#9c27b0
    style ECR fill:#00bcd4
    style GITHUB fill:#4caf50
    style GH_ACTIONS fill:#009688
    style CW fill:#ff5722
    style PROM fill:#673ab7
    style GRAF fill:#3f51b5
```

## 4. CI/CD Pipeline Flow (GitHub Actions)

```mermaid
graph LR
    subgraph "Developer Workflow"
        DEV[Developer]
        GIT[GitHub Repository<br/>Source Code]
    end

    subgraph "GitHub Actions Workflow"
        TRIGGER[Workflow Trigger<br/>push to main]

        subgraph "Build Job"
            CHECKOUT[Checkout Code]
            TEST[Run Unit Tests]
            BUILD[Build Docker Image]
            PUSH[Push to ECR]
        end

        subgraph "Deploy Job"
            APPROVAL{Environment Protection<br/>Manual Approval}
            KUBECONFIG[Configure kubectl]
            DEPLOY[Deploy to EKS<br/>kubectl set image]
            VERIFY[Rollout Status Check]
        end
    end

    subgraph "AWS Services"
        ECR[Amazon ECR<br/>innovate/prod/flask-backend:sha-abc123f<br/>Auto-scans with Enhanced Scanning]
        K8S[EKS Cluster<br/>Production]
        PODS[Running Pods<br/>Updated]
    end

    DEV -->|git push| GIT
    GIT -->|Webhook| TRIGGER
    TRIGGER --> CHECKOUT
    CHECKOUT --> TEST
    TEST -->|Pass| BUILD
    BUILD --> PUSH
    PUSH --> ECR
    ECR -->|Image Ready| APPROVAL
    APPROVAL -->|Approved| KUBECONFIG
    KUBECONFIG --> DEPLOY
    DEPLOY --> K8S
    K8S --> PODS
    PODS --> VERIFY
    VERIFY -->|Success| DEV

    TEST -.->|Fail| DEV
    ECR -.->|Vulnerabilities Found| DEV
    VERIFY -.->|Fail| DEV

    style DEV fill:#e3f2fd
    style GIT fill:#4caf50
    style TRIGGER fill:#2196f3
    style TEST fill:#ff9800
    style BUILD fill:#9c27b0
    style PUSH fill:#00bcd4
    style ECR fill:#009688
    style APPROVAL fill:#ffc107
    style DEPLOY fill:#8bc34a
    style K8S fill:#3f51b5
    style PODS fill:#03a9f4
    style VERIFY fill:#4caf50
```

## 5. Security Architecture Layers

```mermaid
graph TB
    subgraph "Defense in Depth Layers"
        subgraph "Perimeter Security"
            DDOS[AWS Shield<br/>DDoS Protection]
            WAF2[AWS WAF<br/>OWASP Top 10 Rules]
            CF2[CloudFront<br/>Edge Security]
        end

        subgraph "Network Security"
            VPC2[VPC Isolation<br/>10.0.0.0/16]
            SG[Security Groups<br/>Stateful Firewall]
            NACL[Network ACLs<br/>Stateless Firewall]
            PRIV_LINK[VPC Endpoints<br/>PrivateLink]
        end

        subgraph "Compute Security"
            IAM_ROLE[IAM Roles<br/>IRSA for Pods]
            POD_SEC[Pod Security Standards<br/>Restricted]
            NET_POL[Network Policies<br/>Kubernetes Native]
            CONTAINER_SEC[Container Scanning<br/>ECR Enhanced Scanning]
        end

        subgraph "Data Security"
            KMS2[AWS KMS<br/>Encryption Keys]
            SECRETS[Secrets Manager<br/>Credential Rotation]
            RDS_ENC[RDS Encryption<br/>At Rest & In Transit]
            EBS_ENC[EBS Encryption<br/>All Volumes]
        end

        subgraph "Monitoring & Auditing"
            CLOUDTRAIL[CloudTrail<br/>API Audit Logs]
            VPC_FLOW[VPC Flow Logs<br/>Network Traffic Analysis]
            CW_ALARMS[CloudWatch Alarms<br/>Security Metrics]
        end
    end

    INTERNET2[Internet Traffic]

    INTERNET2 --> DDOS
    DDOS --> WAF2
    WAF2 --> CF2
    CF2 --> VPC2
    VPC2 --> SG
    SG --> NACL
    NACL --> PRIV_LINK
    PRIV_LINK --> IAM_ROLE
    IAM_ROLE --> POD_SEC
    POD_SEC --> NET_POL
    NET_POL --> CONTAINER_SEC
    CONTAINER_SEC --> KMS2
    KMS2 --> SECRETS
    SECRETS --> RDS_ENC
    RDS_ENC --> EBS_ENC

    CLOUDTRAIL -.->|Monitors| VPC2
    VPC_FLOW -.->|Analyzes| VPC2
    CW_ALARMS -.->|Alerts on| CLOUDTRAIL
    CW_ALARMS -.->|Alerts on| VPC_FLOW

    style INTERNET2 fill:#e3f2fd
    style DDOS fill:#f44336
    style WAF2 fill:#f44336
    style CF2 fill:#ff9800
    style VPC2 fill:#2196f3
    style SG fill:#03a9f4
    style NACL fill:#00bcd4
    style IAM_ROLE fill:#9c27b0
    style POD_SEC fill:#673ab7
    style NET_POL fill:#3f51b5
    style KMS2 fill:#e91e63
    style SECRETS fill:#ec407a
    style RDS_ENC fill:#4caf50
    style CLOUDTRAIL fill:#ff5722
    style VPC_FLOW fill:#ff9800
    style CW_ALARMS fill:#ff5722
```

## 6. Disaster Recovery Architecture

```mermaid
graph TB
    subgraph "Primary Region - us-east-1"
        PROD_VPC[Production VPC<br/>Active]
        PROD_EKS[EKS Cluster<br/>Running]
        PROD_RDS[RDS Multi-AZ<br/>Primary]
        PROD_ALB[ALB<br/>Active Traffic]
    end

    subgraph "DR Region - us-west-2"
        DR_VPC[DR VPC<br/>Pre-configured]
        DR_EKS[EKS Definition<br/>IaC Ready]
        DR_RDS[RDS<br/>From Snapshot]
        DR_ALB[ALB<br/>Standby]
    end

    subgraph "Global Services"
        R53_HEALTH[Route 53<br/>Health Checks]
        R53_FAILOVER[Route 53<br/>Failover Routing]
    end

    subgraph "Data Replication"
        SNAPSHOT[Automated Snapshots<br/>Daily]
        CROSS_REGION[Cross-Region Copy<br/>us-east-1 → us-west-2]
    end

    USERS2[Global Users]

    USERS2 -->|DNS Query| R53_HEALTH
    R53_HEALTH -->|Healthy| R53_FAILOVER
    R53_FAILOVER -->|Primary| PROD_ALB
    R53_FAILOVER -.->|Failover| DR_ALB

    PROD_ALB --> PROD_EKS
    PROD_EKS --> PROD_RDS

    DR_ALB -.-> DR_EKS
    DR_EKS -.-> DR_RDS

    PROD_RDS -->|Daily| SNAPSHOT
    SNAPSHOT -->|Automated| CROSS_REGION
    CROSS_REGION -.->|Restore| DR_RDS

    PROD_VPC -.->|Network Config| DR_VPC
    PROD_EKS -.->|Terraform State| DR_EKS

    style PROD_VPC fill:#4caf50
    style PROD_EKS fill:#4caf50
    style PROD_RDS fill:#4caf50
    style PROD_ALB fill:#4caf50
    style DR_VPC fill:#ff9800
    style DR_EKS fill:#ff9800
    style DR_RDS fill:#ff9800
    style DR_ALB fill:#ff9800
    style R53_HEALTH fill:#2196f3
    style R53_FAILOVER fill:#2196f3
    style SNAPSHOT fill:#9c27b0
    style CROSS_REGION fill:#673ab7
    style USERS2 fill:#e3f2fd
```

## 7. EKS Cluster Internal Architecture

```mermaid
graph TB
    subgraph "EKS Control Plane - Managed by AWS"
        API[API Server<br/>Multi-AZ]
        ETCD[etcd<br/>Distributed KV Store]
        SCHED[Scheduler]
        CTRL[Controller Manager]
    end

    subgraph "Worker Nodes - Customer Managed"
        subgraph "Node Group 1: General Purpose"
            NODE1[t3.medium<br/>AZ-1a]
            NODE2[t3.medium<br/>AZ-1b]
            NODE3[t3.medium<br/>AZ-1c]
        end

        subgraph "Node Group 2: Compute Optimized"
            NODE4[c6i.xlarge<br/>AZ-1a]
            NODE5[c6i.xlarge<br/>AZ-1b]
        end
    end

    subgraph "Kubernetes Workloads"
        subgraph "Frontend Namespace"
            FE_DEPLOY[React Deployment<br/>replicas: 3]
            FE_SVC[Frontend Service<br/>ClusterIP]
            FE_HPA[HPA<br/>CPU: 70%]
        end

        subgraph "Backend Namespace"
            BE_DEPLOY[Flask Deployment<br/>replicas: 3]
            BE_SVC[Backend Service<br/>ClusterIP]
            BE_HPA[HPA<br/>CPU: 70%, Memory: 80%]
        end

        subgraph "Ingress"
            ALB_CTRL[AWS Load Balancer Controller]
            INGRESS[Ingress Resource<br/>ALB Configuration]
        end

        subgraph "System Components"
            COREDNS[CoreDNS<br/>DNS Resolution]
            METRICS[Metrics Server<br/>Resource Metrics]
            FLUENTBIT[FluentBit<br/>Log Forwarding]
            CLUSTER_AUTO[Cluster Autoscaler<br/>Node Scaling]
        end
    end

    subgraph "Storage"
        EBS_CSI[EBS CSI Driver]
        PVC[Persistent Volume Claims]
    end

    API --> ETCD
    API --> SCHED
    API --> CTRL

    SCHED -->|Schedule Pods| NODE1
    SCHED -->|Schedule Pods| NODE2
    SCHED -->|Schedule Pods| NODE3
    SCHED -->|Schedule Pods| NODE4
    SCHED -->|Schedule Pods| NODE5

    NODE1 -.->|Run| FE_DEPLOY
    NODE2 -.->|Run| FE_DEPLOY
    NODE3 -.->|Run| BE_DEPLOY
    NODE4 -.->|Run| BE_DEPLOY
    NODE5 -.->|Run| BE_DEPLOY

    FE_SVC -->|Route| FE_DEPLOY
    BE_SVC -->|Route| BE_DEPLOY

    FE_HPA -.->|Scale| FE_DEPLOY
    BE_HPA -.->|Scale| BE_DEPLOY

    INGRESS --> ALB_CTRL
    ALB_CTRL -.->|Create| ALB_EXT[External ALB]
    ALB_EXT -->|Route /| FE_SVC
    ALB_EXT -->|Route /api| BE_SVC

    CLUSTER_AUTO -.->|Scale Nodes| NODE1
    CLUSTER_AUTO -.->|Scale Nodes| NODE2
    CLUSTER_AUTO -.->|Scale Nodes| NODE3

    NODE1 -->|Attach| EBS_CSI
    EBS_CSI -->|Provision| PVC

    NODE1 -.->|Logs| FLUENTBIT
    NODE2 -.->|Logs| FLUENTBIT
    NODE3 -.->|Logs| FLUENTBIT
    FLUENTBIT -.->|Forward| CW_LOGS[CloudWatch Logs]

    METRICS -.->|Metrics API| BE_HPA
    METRICS -.->|Metrics API| FE_HPA

    style API fill:#9c27b0
    style ETCD fill:#673ab7
    style NODE1 fill:#4caf50
    style NODE2 fill:#4caf50
    style NODE3 fill:#4caf50
    style NODE4 fill:#8bc34a
    style NODE5 fill:#8bc34a
    style FE_DEPLOY fill:#03a9f4
    style BE_DEPLOY fill:#ff9800
    style ALB_CTRL fill:#2196f3
    style INGRESS fill:#00bcd4
    style CLUSTER_AUTO fill:#e91e63
    style FLUENTBIT fill:#ff5722
    style METRICS fill:#ffc107
```

---

## Diagram Usage Notes

1. **Mermaid Rendering:** These diagrams can be rendered in:
   - GitHub (native support)
   - GitLab (native support)
   - Confluence (via Mermaid plugin)
   - VS Code (Mermaid Preview extension)
   - Online: https://mermaid.live/

2. **Diagram Types:**
   - Graph TB/LR: Top-to-Bottom or Left-to-Right flow diagrams
   - Solid lines (-->): Direct data flow or dependencies
   - Dotted lines (-.->): Monitoring, replication, or indirect relationships

3. **Color Coding:**
   - Green: Active/healthy components
   - Orange: Standby/warning components
   - Blue: Networking components
   - Purple: Control plane/managed services
   - Red: Security components

4. **Updating Diagrams:**
   - When architecture changes, update the relevant diagram
   - Keep diagrams in sync with ARCHITECTURE.md document
   - Version control all diagram changes

5. **Tooling Notes:**
   - **FluentBit (Diagram 7):** Shows automatic log forwarding from EKS to CloudWatch. This is managed by EKS and requires no manual configuration.
   - **GitHub Actions (Diagrams 3, 4):** CI/CD platform replacing AWS CodePipeline/CodeBuild for cost-effectiveness and team familiarity.
   - **Network Policies (Diagram 5):** Uses Kubernetes-native network policies instead of service mesh for appropriate startup scale.

---

===================================================
**Document Version:** 1.0
**Date:** February 2026
**Author:** Geanderson Santos - DevOps Engineer/SRE
===================================================