# Cloud Architecture Design Document
## Innovate Inc. - Web Application Platform

---

## Executive Summary

Innovate Inc.'s cloud infrastructure runs on AWS with a focus on security, scalability, and cost-effectiveness appropriate for startup scale.

**Key Architecture Decisions:**
- **Multi-account strategy** using AWS Organizations for security and operational isolation
- **Multi-AZ VPC architecture** for high availability and fault tolerance
- **Amazon EKS** for container orchestration with managed node groups
- **Amazon RDS PostgreSQL** with Multi-AZ deployment for data persistence
- **GitHub Actions CI/CD** with Amazon ECR for container management

**Technology Stack:**
- Frontend: React (containerized)
- Backend: Flask/Python (containerized)
- Database: PostgreSQL (managed service)
- Container Orchestration: Kubernetes (EKS)

---

## 1. Cloud Environment Structure

### 1.1 Multi-Account Strategy

**5-account architecture** using AWS Organizations:

| Account | Purpose | Workloads |
|---------|---------|-----------|
| **Management** | AWS Organizations root | Billing consolidation, organization policies, account provisioning |
| **Security** | Centralized security services | CloudTrail aggregation, IAM Identity Center, audit logging |
| **Shared Services** | Common infrastructure | ECR repositories, monitoring dashboards, DNS (Route 53) |
| **Production** | Production workloads | Production EKS cluster, production RDS, production VPC |
| **Non-Production** | Development and staging | Dev/Staging EKS clusters, dev/staging RDS, testing environments |

### 1.2 Rationale

**Security:**
- Blast radius containment - compromises isolated to account
- Hard IAM boundaries between environments
- Elevated dev access without production risk

**Operations:**
- Per-environment cost tracking and quotas
- Service limits isolated per account
- Consolidated billing with cost breakdown

**Governance:**
- SCPs enforce organizational guardrails
- Centralized CloudTrail to Security account
- Mandatory resource tagging

### 1.3 Account Management

**AWS Organizations Configuration:**
```
Root (Management Account)
├── Security OU
│   └── Security Account
├── Infrastructure OU
│   └── Shared Services Account
└── Workloads OU
    ├── Production Account
    └── Non-Production Account
```

**Cross-Account Access:**
- **IAM Identity Center** (formerly AWS SSO) for centralized user authentication
- **Cross-account IAM roles** with temporary credentials for service access
- **VPC Peering** or **AWS Transit Gateway** for network connectivity between accounts

**Service Control Policies (SCPs):**
- Prevent disabling CloudTrail in all accounts
- Enforce encryption at rest for all data stores
- Restrict region usage to approved regions (e.g., us-east-1, us-west-2)
- Deny root user access except for emergency break-glass procedures

---

## 2. Network Architecture Design

### 2.1 VPC Architecture

**Production VPC Specification:**
- **VPC CIDR:** 10.0.0.0/16 (65,536 IP addresses)
- **Region:** us-east-1 (primary), us-west-2 (DR)
- **Availability Zones:** 3 AZs for high availability

**Subnet Strategy:**

| Subnet Type | CIDR Blocks | Purpose | Internet Access |
|-------------|-------------|---------|-----------------|
| **Public Subnets** | 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24 | Load balancers, NAT Gateways, Bastion hosts | Direct via Internet Gateway |
| **Private App Subnets** | 10.0.11.0/24, 10.0.12.0/24, 10.0.13.0/24 | EKS worker nodes, application containers | Outbound via NAT Gateway |
| **Private Data Subnets** | 10.0.21.0/24, 10.0.22.0/24, 10.0.23.0/24 | RDS databases, ElastiCache | No direct internet access |
| **Private Reserved** | 10.0.100.0/22 | Future expansion | TBD |

**Non-Production VPC:**
- **VPC CIDR:** 10.1.0.0/16
- Similar subnet structure with fewer AZs (2 AZs acceptable for cost savings)

### 2.2 Network Components

**Internet Gateway:**
- Single IGW attached to VPC for public subnet internet access

**NAT Gateways:**
- **3 NAT Gateways** (one per AZ) for HA
- Located in public subnets for private subnet outbound access
- Non-prod: Single NAT Gateway for cost savings

**VPC Endpoints:**
- **Gateway Endpoints**: S3, DynamoDB (no data transfer costs)
- **Interface Endpoints**: ECR, ECR DKR, CloudWatch Logs, STS, Secrets Manager
- Reduces NAT Gateway costs, improves security and performance

**Route Tables:**

*Public Subnet Route Table:*
```
Destination        Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxx
```

*Private App Subnet Route Table (per AZ):*
```
Destination        Target
10.0.0.0/16       local
0.0.0.0/0         nat-gateway-az1
```

*Private Data Subnet Route Table:*
```
Destination        Target
10.0.0.0/16       local
```

### 2.3 Security Groups

**Defense in Depth Strategy:**

**ALB Security Group** (`sg-alb-web`):
- Inbound: 443/tcp from 0.0.0.0/0 (HTTPS)
- Inbound: 80/tcp from 0.0.0.0/0 (HTTP - redirect to HTTPS)
- Outbound: All traffic to EKS node security group

**EKS Node Security Group** (`sg-eks-nodes`):
- Inbound: 1025-65535/tcp from ALB security group (NodePort range)
- Inbound: All traffic from itself (inter-node communication)
- Inbound: 443/tcp from EKS control plane security group
- Outbound: All traffic (managed by Kubernetes network policies)

**RDS Security Group** (`sg-rds-postgres`):
- Inbound: 5432/tcp from EKS node security group only
- Outbound: None required
- **No direct internet access**

**Bastion Security Group** (`sg-bastion`):
- Inbound: 22/tcp from corporate IP ranges (VPN/office)
- Outbound: 22/tcp to private subnets only

### 2.4 Network Access Control Lists (NACLs)

**Stateless layer defense:**

**Public Subnet NACL:**
- Inbound: 80/443 from 0.0.0.0/0 (web traffic)
- Inbound: 1024-65535 from 0.0.0.0/0 (ephemeral ports for return traffic)
- Outbound: Allow all

**Private Subnet NACL:**
- Inbound: All traffic from VPC CIDR (10.0.0.0/16)
- Outbound: All traffic to VPC CIDR
- Deny all other traffic

**Database Subnet NACL:**
- Inbound: 5432 from private app subnet CIDRs only
- Outbound: Ephemeral ports to private app subnet CIDRs
- Deny all other traffic

### 2.5 Network Security

**Encryption in Transit:**
- TLS 1.2+ for all external connections
- ALB terminates SSL/TLS with ACM certificates
- Native K8s service mesh within VPC

**DDoS Protection:**
- AWS Shield Standard (default)
- AWS Shield Advanced for production (24/7 DRT)
- AWS WAF on ALB (OWASP Top 10 rules)

**Network Monitoring:**
- VPC Flow Logs to CloudWatch and S3
- CloudWatch metrics for network traffic
- Anomaly detection via log analysis

**DNS:**
- Route 53 with DNSSEC
- Private hosted zones for internal discovery

---

## 3. Compute Platform - Amazon EKS

### 3.1 EKS Cluster Design

**Cluster Configuration:**

**Production Cluster:**
- **Name:** innovate-prod-eks-cluster
- **Kubernetes Version:** 1.28 (latest stable)
- **Endpoint Access:** Private (API server not publicly accessible)
- **Cluster Logging:** API server, audit, authenticator, controller manager, scheduler logs enabled

**Control Plane:**
- Fully managed by AWS (Multi-AZ by default)
- Integrated with AWS IAM for authentication
- RBAC enabled for fine-grained authorization

**Network Configuration:**
- Cluster deployed across 3 private app subnets (one per AZ)
- Service IPv4 CIDR: 172.20.0.0/16 (separate from VPC CIDR)
- CNI Plugin: Amazon VPC CNI (native AWS networking)

### 3.2 Node Groups Strategy

**Multi-Node Group Architecture:**

| Node Group | Instance Type | Capacity | Purpose | Auto-Scaling |
|------------|---------------|----------|---------|--------------|
| **General Purpose** | t3.medium | 3-10 nodes | Frontend and backend apps | Cluster Autoscaler |
| **Compute Optimized** | c6i.xlarge | 0-5 nodes | CPU-intensive workloads | Karpenter (event-driven) |
| **Memory Optimized** | r6i.large | 0-3 nodes | Caching, in-memory processing | Cluster Autoscaler |
| **Spot Instances** | Mixed (t3.large, t3.xlarge) | 0-10 nodes | Non-critical batch jobs | Cluster Autoscaler + Spot |

**Node Group Configuration:**

*General Purpose Node Group:*
```yaml
nodeGroup:
  name: general-purpose-ng
  instanceTypes: [t3.medium]
  minSize: 3
  maxSize: 10
  desiredSize: 3
  diskSize: 100
  amiFamily: AmazonLinux2
  labels:
    workload-type: general
  taints: []
  tags:
    Environment: Production
    ManagedBy: EKS
```

**Launch Template Configuration:**
- IMDSv2 required (metadata service v2 for enhanced security)
- EBS volumes encrypted with AWS KMS
- Systems Manager Session Manager for node access (no SSH keys)
- Custom user data for security hardening

### 3.3 Auto-Scaling Strategy

**Horizontal Pod Autoscaler (HPA):**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: flask-backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: flask-backend
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Cluster Autoscaler:**
- Adjusts node count based on pod requests
- Integrated with AWS ASGs
- 10-minute scale-down delay prevents thrashing

**Karpenter:**
- Event-driven autoscaling, faster scale-up
- Bin-packing optimization for cost savings
- Diverse instance types and Spot support

### 3.4 Containerization Strategy

**Container Image Building:**

**CI/CD Pipeline Flow:**
```
Code Commit → GitHub
     ↓
GitHub Actions Trigger
     ↓
Build Job (GitHub Actions Runner)
     ├─ Run unit tests
     ├─ Build Docker image
     ├─ Scan image (AWS ECR Enhanced Scanning)
     └─ Push to ECR
     ↓
Deploy Job (GitHub Actions Runner)
     ├─ Update Kubernetes manifests
     ├─ Apply manifests via kubectl/Helm
     └─ Verify deployment health
```

**Dockerfile Best Practices:**

*Backend (Flask) Dockerfile:*
```dockerfile
# Multi-stage build for smaller image size
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .

# Non-root user for security
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

ENV PATH=/root/.local/bin:$PATH
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "4", "app:app"]
```

*Frontend (React) Dockerfile:*
```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**Container Registry:**

**Amazon Elastic Container Registry (ECR):**
- **Private repositories** per application component
- **Repository naming:** `innovate/<environment>/<component>`
  - Example: `innovate/prod/flask-backend`, `innovate/prod/react-frontend`
- **Image tagging strategy:**
  - Semantic versioning: `v1.2.3`
  - Git commit SHA: `abc123f`
  - Environment tags: `latest`, `staging`, `production`

**ECR Security:**
- **Image scanning:** Automatic on push (ECR Enhanced Scanning with AWS Inspector)
- **Encryption at rest:** AWS KMS encryption
- **Access control:** IAM policies for push/pull permissions
- **Lifecycle policies:** Retain last 10 images, delete untagged images after 7 days

**Image Scanning:**
```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 production images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["prod"],
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
```

### 3.5 Deployment Pipeline

**CI/CD Platform: GitHub Actions**

**Rationale:**
- Native GitHub integration, zero learning curve
- 2,000 free minutes/month for private repos
- Extensive marketplace (AWS/Docker/K8s actions)
- Built-in secrets management

**Alternative:** AWS CodePipeline - more AWS-native but higher management overhead

**GitHub Actions Workflow Example:**

`.github/workflows/deploy-production.yml`
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: innovate/prod/flask-backend
  EKS_CLUSTER_NAME: innovate-prod-eks-cluster

jobs:
  build-and-push:
    name: Build and Push Docker Image
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Extract metadata for Docker
        id: meta
        run: |
          echo "tags=${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}" >> $GITHUB_OUTPUT
          echo "latest=${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:latest" >> $GITHUB_OUTPUT

      - name: Build Docker image
        run: |
          docker build -t ${{ steps.meta.outputs.tags }} .
          docker tag ${{ steps.meta.outputs.tags }} ${{ steps.meta.outputs.latest }}

      - name: Run unit tests
        run: |
          docker run --rm ${{ steps.meta.outputs.tags }} python -m pytest tests/

      - name: Push Docker image to ECR
        run: |
          docker push ${{ steps.meta.outputs.tags }}
          docker push ${{ steps.meta.outputs.latest }}

      # ECR Enhanced Scanning runs automatically on push
      - name: Wait for ECR scan results
        run: |
          echo "ECR Enhanced Scanning initiated automatically"
          echo "Check AWS Console for vulnerability findings"

  deploy-to-eks:
    name: Deploy to EKS
    runs-on: ubuntu-latest
    needs: build-and-push
    environment: production

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --name ${{ env.EKS_CLUSTER_NAME }} --region ${{ env.AWS_REGION }}

      - name: Update Kubernetes deployment
        run: |
          kubectl set image deployment/flask-backend \
            flask-backend=${{ needs.build-and-push.outputs.image-tag }} \
            -n production

      - name: Wait for rollout
        run: |
          kubectl rollout status deployment/flask-backend -n production --timeout=5m

      - name: Verify deployment
        run: |
          kubectl get pods -n production -l app=flask-backend
          kubectl get deployment flask-backend -n production
```

**Workflow Stages:**

1. **Build and Push:**
   - Checkout code
   - Configure AWS credentials (GitHub Secrets)
   - Login to ECR
   - Build Docker image (tagged with Git SHA)
   - Run unit tests in container
   - Push to ECR (triggers automatic vulnerability scanning)

2. **Deploy to EKS:**
   - Manual approval required (GitHub Environment protection)
   - Configure kubeconfig
   - Update K8s deployment with new image
   - Wait for rollout
   - Verify pod health

**Deployment Strategy:**
- **Rolling updates** for zero-downtime deployments
- **Readiness and liveness probes** to ensure healthy pods
- **Blue/Green deployments** for major releases (using separate deployments + service selector updates)

**Kubernetes Deployment Manifest Example:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-backend
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: flask-backend
  template:
    metadata:
      labels:
        app: flask-backend
        version: v1
    spec:
      serviceAccountName: flask-backend-sa
      securityContext:
        fsGroup: 1000
      containers:
      - name: flask-backend
        image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/innovate/prod/flask-backend:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: connection-string
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: 500m
            memory: 1Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
      imagePullSecrets:
      - name: ecr-registry-secret
```

---

## 4. Database Architecture - Amazon RDS PostgreSQL

### 4.1 Service Selection

**Amazon RDS for PostgreSQL**

**Rationale:**
- Fully managed (patching, backups, HA)
- Multi-AZ with sub-2-minute failover
- Point-in-time recovery (35-day retention)
- Encryption at rest (KMS) and in transit (TLS)
- Performance Insights for query analysis

**Alternatives:**
- **Aurora PostgreSQL** - Better at >10TB scale, higher cost
- **Self-managed EC2** - More control, significant ops burden

**Migration path:** Move to Aurora when DB >5TB or global features needed

### 4.2 RDS Configuration

**Production Database Specification:**

| Parameter | Value | Justification |
|-----------|-------|---------------|
| **Engine** | PostgreSQL 15.x | Latest stable version with performance improvements |
| **Instance Class** | db.r6g.large | 2 vCPUs, 16 GB RAM (start), ARM-based Graviton2 (cost savings) |
| **Storage** | 500 GB gp3 (General Purpose SSD) | IOPS: 12,000, Throughput: 500 MB/s, scalable |
| **Multi-AZ** | Enabled | Automatic failover for 99.95% availability |
| **Deployment** | Multi-AZ DB instance | Synchronous replication to standby in different AZ |
| **Read Replicas** | 2 (same region) | Offload read traffic, analytics queries |
| **Parameter Group** | Custom | Optimized for application workload |
| **Subnet Group** | private-data-subnets | Isolated in database subnets (3 AZs) |

**Database Endpoint Configuration:**
- **Writer Endpoint:** `innovate-prod-db.cluster-xxxxx.us-east-1.rds.amazonaws.com`
- **Reader Endpoint:** `innovate-prod-db-ro.cluster-xxxxx.us-east-1.rds.amazonaws.com`
- **Application Connection:** Use writer endpoint for writes, reader endpoint for read-heavy queries

**Connection Pooling:**
- **RDS Proxy** for Lambda and high-connection apps
  - Connection pooling, IAM auth, reduced DB stress
  - Max connections: 1000, borrow timeout: 120s

### 4.3 Backup Strategy

**Automated Backups:**
- **Backup Window:** 03:00-04:00 UTC (lowest traffic period)
- **Retention Period:** 35 days (maximum for RDS)
- **Backup Type:** Automated snapshots (full + transaction logs)
- **Point-in-Time Recovery (PITR):** Any second within retention period

**Manual Snapshots:**
- **Pre-deployment snapshots:** Before major schema changes or application updates
- **Monthly archival snapshots:** Long-term retention beyond 35 days
- **Cross-region snapshot copy:** To DR region (us-west-2) for disaster recovery
- **Retention:** Indefinite (until manually deleted)

**Snapshot Management:**
```bash
# Automated snapshot lifecycle
aws rds create-db-snapshot \
  --db-instance-identifier innovate-prod-db \
  --db-snapshot-identifier innovate-prod-$(date +%Y%m%d-%H%M%S)

# Copy snapshot to DR region
aws rds copy-db-snapshot \
  --source-db-snapshot-identifier arn:aws:rds:us-east-1:xxx:snapshot:innovate-prod-xxx \
  --target-db-snapshot-identifier innovate-prod-dr-xxx \
  --source-region us-east-1 \
  --region us-west-2 \
  --kms-key-id arn:aws:kms:us-west-2:xxx:key/xxx
```

**Backup Testing:**
- Monthly restore tests to non-prod
- RTO: <1 hour
- RPO: <5 minutes (PITR)

### 4.4 High Availability Design

**Multi-AZ Deployment Architecture:**

```
Primary Database (AZ-1a)
    ├─ Instance: db.r6g.large
    ├─ Storage: 500 GB gp3 (synchronously replicated)
    └─ Connections: Application writes
         ↓ (Synchronous replication)
Standby Database (AZ-1b)
    ├─ Instance: db.r6g.large (same configuration)
    ├─ Storage: 500 GB gp3 (replica)
    └─ Connections: None (standby only, activated on failover)
```

**Failover:**
- RDS detects primary failure, promotes standby
- Failover time: 60-120 seconds (DNS propagation)
- Triggers: AZ outage, instance/storage/network failure
- App impact: Brief interruption (requires retry logic)

**Connection Resilience:**

*Application Connection String:*
```python
# PostgreSQL connection with retry logic
import psycopg2
from psycopg2 import pool

db_pool = psycopg2.pool.SimpleConnectionPool(
    minconn=5,
    maxconn=20,
    host='innovate-prod-db.cluster-xxxxx.us-east-1.rds.amazonaws.com',
    database='innovate_db',
    user='app_user',
    password='<from_secrets_manager>',
    sslmode='require',
    connect_timeout=10,
    options='-c statement_timeout=30000'
)

# Retry logic for transient failures
def execute_with_retry(query, max_retries=3):
    for attempt in range(max_retries):
        try:
            conn = db_pool.getconn()
            cursor = conn.cursor()
            cursor.execute(query)
            conn.commit()
            return cursor.fetchall()
        except psycopg2.OperationalError as e:
            if attempt < max_retries - 1:
                time.sleep(2 ** attempt)  # Exponential backoff
                continue
            else:
                raise
        finally:
            db_pool.putconn(conn)
```

**Read Replicas:**
- 2 replicas in different AZs (us-east-1a, us-east-1c)
- Async replication, <1s lag typically
- Use cases: Reporting, analytics, search indexing
- Load balancing: App-level or Route 53 weighted routing

### 4.5 Disaster Recovery

**Strategy:** Pilot Light in us-west-2

**Components:**

1. **Cross-Region Snapshots:**
   - Daily automated copies to us-west-2
   - Lambda-driven automation
   - 35-day retention

2. **Activation Process:**

   **Normal State:**
   ```
   us-east-1 (Primary)
   ├─ Production EKS (active)
   ├─ RDS Multi-AZ (active)
   └─ ALB (active)

   us-west-2 (DR - Pilot Light)
   ├─ VPC/subnets (pre-configured)
   ├─ RDS snapshots (daily)
   └─ EKS definition (IaC)
   ```

   **Activation:**
   ```
   1. Restore RDS from snapshot (15-30 min)
   2. Deploy EKS from Terraform (20 min)
   3. Deploy containers from ECR (5 min)
   4. Update Route 53 DNS (5 min)
   5. Verify health (10 min)

   RTO: ~60 minutes
   RPO: <24 hours (last snapshot)
   ```

3. **Future: Active DR Database**
   - Cross-region read replica in us-west-2
   - RPO <30 seconds, faster RTO
   - Higher cost (24/7 RDS instance)
   - Implement when SLAs justify cost

**Testing:**
- Quarterly DR drills (full restore + app testing)
- Annual full failover test (production cutover)

**Data Recovery Scenarios:**

| Scenario | Recovery Method | RTO | RPO |
|----------|-----------------|-----|-----|
| Accidental data deletion | Point-in-time restore to new instance | 30 min | < 5 min |
| Database corruption | Restore from automated backup | 30 min | < 5 min |
| AZ failure | Automatic Multi-AZ failover | 2 min | 0 (synchronous replication) |
| Regional disaster | DR region activation | 60 min | < 24 hours (snapshot-based) |
| Ransomware/malicious attack | Restore from snapshot (pre-attack) | 30 min | Depends on detection time |

**Security and Encryption:**
- **Encryption at Rest:** AWS KMS customer-managed keys (CMK)
- **Encryption in Transit:** SSL/TLS enforced for all database connections
- **Key Management:** Separate KMS keys per environment and region
- **Secrets Management:** AWS Secrets Manager for database credentials with automatic rotation

**Monitoring and Alerting:**
- **CloudWatch Metrics:** CPU, memory, IOPS, replication lag, connection count
- **CloudWatch Alarms:**
  - CPU > 80% for 5 minutes
  - Free storage < 10%
  - Replication lag > 10 seconds
  - Failed connection attempts > 100/5min
- **Performance Insights:** Enabled for query performance analysis
- **Enhanced Monitoring:** 1-second granularity metrics (OS-level)

---

## 5. Security Architecture

### 5.1 Identity and Access Management

**Strategy:**
- **IAM Identity Center** - Centralized auth with MFA
- **Service Roles** - EC2 instance profiles, ECS task roles
- **Cross-Account Roles** - AssumeRole for CI/CD
- **IRSA** - K8s pods assume IAM roles via OIDC

**Least Privilege:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    }
  ]
}
```

### 5.2 Data Protection

**Encryption:**
- **At Rest:** EBS, RDS, S3 encrypted with KMS CMKs
- **In Transit:** TLS 1.2+ for all communications
- **Keys:** Per-environment KMS keys, automatic rotation

**Data Classification:**
- **Sensitive:** PII, auth tokens (RDS encrypted)
- **Secrets:** AWS Secrets Manager (runtime injection)
- **Config:** Parameter Store (encrypted)

### 5.3 Network Security

**Defense Layers:**
1. **Perimeter** - WAF, Shield, CloudFront
2. **Network** - Security groups, NACLs, VPC isolation
3. **Application** - K8s Network Policies, pod security
4. **Data** - Encryption, access controls, audit logs

**WAF Rules:**
- OWASP Top 10 managed rules
- SQL injection, XSS protection
- Rate limit: 2000 req/5min per IP
- Geo-blocking

### 5.4 Compliance and Auditing

**CloudTrail:**
- Organization trail in Security account
- All API calls to S3 (90-day CloudWatch, 7-year S3)
- Log integrity validation
- Monthly anomaly reviews

**Security Monitoring:**
- **VPC Flow Logs** - Network traffic to CloudWatch
- **ECR Enhanced Scanning** - Automatic on push
- **CloudWatch Alarms** - Security thresholds
- **Trusted Advisor** - Weekly checks
- **Manual Reviews** - Quarterly audits and pentests

AWS-native services cover basics. Add GuardDuty/Security Hub/Config later for ML threat detection and compliance automation.

---

## 6. Monitoring and Observability

**Monitoring Stack:**

**AWS Services:**
- **CloudWatch** - Logs, metrics, dashboards, alarms
- **CloudWatch Logs** - Container logs (automatic from EKS)
- **CloudWatch Logs Insights** - Log queries and analysis

**In-Cluster:**
- **Prometheus** - K8s metrics collection
- **Grafana** - Visualization dashboards

**Logging:**
- EKS forwards container logs to CloudWatch automatically
- Apps log to stdout/stderr
- Retention: 30 days (operational), 90 days (audit)

CloudWatch handles AWS services, Prometheus/Grafana for K8s metrics. Add X-Ray/OpenTelemetry when microservices complexity requires distributed tracing.

**Key Metrics:**
| Layer | Metrics | Alert Threshold |
|-------|---------|-----------------|
| Application | Request rate, error rate, latency (p50, p95, p99) | Error rate > 5%, p99 latency > 2s |
| Kubernetes | Pod restarts, node status, resource utilization | Pod restart > 5/hour, node NotReady > 5 min |
| Database | Connection count, CPU, IOPS, replication lag | CPU > 80%, lag > 10s |
| Network | ALB response time, target health, 5xx errors | 5xx rate > 1%, unhealthy targets > 0 |

**Alerting:**
- SNS topics: Critical, warning, info
- PagerDuty integration for on-call
- Escalation: L1 (5min) → L2 (15min) → L3 (30min)

---

## 7. Cost Optimization

**Cost Reduction Strategies:**

1. **Compute:**
   - Spot instances for non-critical workloads (up to 70% savings)
   - Right-sizing EKS nodes with Karpenter
   - Reserved instances for baseline capacity (1-year term, ~40% savings)

2. **Storage:**
   - S3 Intelligent-Tiering for logs
   - EBS gp3 instead of io1 (20% cost reduction)
   - Snapshot lifecycle policies

3. **Network:**
   - VPC endpoints to avoid NAT Gateway data transfer costs
   - CloudFront for static content (reduce ALB/origin costs)

4. **Database:**
   - Start with db.r6g.large (Graviton2 for 20% savings vs Intel)
   - Read replicas only when needed
   - Consider Aurora Serverless v2 for dev/staging (pay per ACU)

**Estimated Monthly Costs (Production):**
| Service | Configuration | Estimated Cost |
|---------|---------------|----------------|
| EKS Control Plane | 1 cluster | $73 |
| EC2 (EKS nodes) | 3x t3.medium (on-demand) | ~$95 |
| RDS PostgreSQL | db.r6g.large Multi-AZ | ~$380 |
| Application Load Balancer | 1 ALB | ~$25 |
| NAT Gateway | 3 NAT Gateways + data transfer | ~$100 |
| ECR | 50 GB storage | ~$5 |
| CloudWatch Logs | 10 GB/month | ~$5 |
| Data Transfer | 500 GB/month | ~$45 |
| **Total (approximate)** | | **~$730/month** |

**Scaling Cost Projections:**
- **10x traffic growth:** ~$2,500/month (horizontal scaling, larger RDS instance)
- **100x traffic growth:** ~$15,000/month (Aurora PostgreSQL, multiple AZs, CDN)

---

## 8. Operational Excellence

**Infrastructure as Code:**
- **Terraform:** All infrastructure defined as code
- **Version Control:** GitLab/GitHub with branch protection
- **Deployment:** Automated via CI/CD with approval gates for production

**Runbooks:**
- Incident response procedures (database failover, scaling events)
- Disaster recovery activation steps
- Routine maintenance tasks (patching, backups verification)

**Change Management:**
- All infrastructure changes via pull requests
- Peer review required for production changes
- Automated testing in non-production environments

---

## 9. Migration and Rollout Plan

**Phase 1: Foundation (Weeks 1-2)**
- Set up AWS Organizations and accounts
- Deploy VPCs and networking
- Configure IAM Identity Center

**Phase 2: Shared Services (Week 3)**
- Deploy CI/CD pipeline infrastructure
- Set up ECR repositories
- Configure centralized logging and monitoring

**Phase 3: Non-Production Environment (Weeks 4-5)**
- Deploy non-prod EKS cluster
- Deploy non-prod RDS instance
- Test application deployment

**Phase 4: Production Environment (Weeks 6-7)**
- Deploy production EKS cluster
- Deploy production RDS Multi-AZ
- Application migration and cutover

**Phase 5: Optimization (Weeks 8-12)**
- Performance tuning
- Cost optimization
- DR testing and validation

---

## 10. Appendix

### 10.1 Assumptions
- Single AWS region deployment initially (us-east-1)
- Public-facing web application
- PostgreSQL database size < 1TB initially
- Team size: 5-10 engineers

### 10.2 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Regional outage | High | Implement DR region (us-west-2) with automated failover |
| Cost overruns | Medium | Implement cost monitoring, budgets, and alerts |
| Security breach | High | Defense in depth, regular security audits, VPC Flow Logs monitoring |
| Data loss | High | Multi-AZ, automated backups, cross-region snapshot copies |

### 10.3 Future Enhancements

**Service Mesh (Istio/Linkerd)**
- **Trigger:** >10 microservices needing advanced traffic control
- **Gains:** mTLS, circuit breaking, advanced routing
- **Current:** Native K8s services sufficient

**GitOps (ArgoCD/Flux)**
- **Trigger:** Multiple teams, frequent deploys, drift concerns
- **Gains:** Git as source of truth, automated drift detection
- **Current:** GitHub Actions + kubectl handles deployment needs

**Distributed Tracing (X-Ray/OpenTelemetry)**
- **Trigger:** Complex microservices, performance troubleshooting
- **Gains:** End-to-end request flows, bottleneck ID
- **Current:** CloudWatch + Prometheus adequate for current architecture

**Advanced Security (GuardDuty/Security Hub/Config)**
- **Trigger:** Compliance mandates or security team capacity
- **Gains:** ML threat detection, centralized posture management, automated remediation
- **Current:** CloudTrail + VPC Flow Logs + ECR scanning covers basics

**Multi-Region Active-Active**
- **Trigger:** Global user base, 99.99%+ availability requirement
- **Current:** Pilot light DR in us-west-2

**Aurora PostgreSQL**
- **Trigger:** DB >5TB or need serverless/global database features
- **Current:** RDS PostgreSQL handles current scale

---

===================================================
**Document Version:** 1.0
**Date:** February 2026
**Author:** Geanderson Santos - DevOps Engineer/SRE
===================================================