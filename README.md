# Technical Portfolio

Two separate DevOps projects demonstrating infrastructure automation and cloud architecture design expertise.

## Projects Overview

This repository contains two **independent** projects:

1. **`terraform/`** - Technical implementation: EKS cluster automation with Karpenter
2. **`architecture/`** - Architecture design: Complete cloud infrastructure blueprint for startup

> **Note:** These are separate assignments with different goals and scope. They are not related or dependent on each other.

---

## Project 1: Terraform - EKS with Karpenter

### Goal

Automate AWS EKS cluster setup with Karpenter, utilizing Graviton and Spot instances for cost-optimized Kubernetes infrastructure.

### Challenge Description

Build initial Kubernetes infrastructure for a growing startup on AWS. Leverage Karpenter autoscaling with Graviton and Spot instances for better price/performance.

**Requirements:**
- Terraform code deploying EKS cluster (latest version) into dedicated VPC
- Karpenter with node pools supporting both x86_64 and ARM64 instances
- Documentation for developers to deploy workloads on specific architectures

### Deliverables

**Location:** `terraform/`

- Terraform IaC for EKS cluster and VPC
- Karpenter NodePool configurations (x86 and ARM64)
- Example deployments demonstrating architecture selection
- Complete README with deployment instructions

### Key Features

- **EKS 1.31** in dedicated VPC across 3 AZs
- **Karpenter v1.0.1** for dynamic node provisioning
- **Multi-architecture support:** x86_64 and ARM64/Graviton
- **Spot instances** for ~70% cost savings
- **Automatic consolidation** for cost optimization
- **Production-ready security:** IMDSv2, encrypted EBS, IRSA

### Quick Start

```bash
cd terraform/
terraform init
terraform apply
kubectl apply -f karpenter-config/
kubectl apply -f examples/
```

**Documentation:** [terraform/README.md](terraform/README.md)

---

## Project 2: Architecture - Cloud Design for "Innovate Inc."

### Goal

Design robust, scalable, secure, and cost-effective cloud architecture for a startup web application with anticipated rapid growth.

### Challenge Description

"Innovate Inc." is a startup developing a web application and seeking cloud infrastructure design expertise. They need architecture for their Flask/Python backend, React frontend, and PostgreSQL database, with plans to scale from hundreds to millions of users.

**Requirements:**
- Cloud environment structure (multi-account strategy)
- Network design and security
- Kubernetes compute platform architecture
- Database HA and disaster recovery strategy

### Application Specifications

- **Type:** Web application with REST API backend and SPA frontend
- **Stack:** Backend (Python/Flask), Frontend (React), Database (PostgreSQL)
- **Traffic:** Initial - hundreds of users/day, Target - millions of users
- **Data:** Sensitive user data requiring strong security
- **Deployment:** CI/CD with continuous delivery

### Deliverables

**Location:** `architecture/`

- Architecture design document (ARCHITECTURE.md)
- High-level architecture diagram
- Multi-account AWS strategy
- Network design (VPC, subnets, security)
- EKS compute platform design
- RDS PostgreSQL with HA/DR strategy
- Security and compliance architecture
- Cost optimization analysis

### Key Design Decisions

- **Multi-account AWS Organizations** (5 accounts for isolation)
- **Multi-AZ VPC** with public/private/data subnet tiers
- **Amazon EKS** for container orchestration
- **Amazon RDS PostgreSQL Multi-AZ** for database
- **GitHub Actions CI/CD** with Amazon ECR
- **Karpenter** for cost-optimized node autoscaling
- **Pilot Light DR** in secondary region
- **Defense in depth** security architecture

### Estimated Production Cost

~$730/month for complete stack (EKS, RDS, ALB, 3 NAT gateways, monitoring)

**Documentation:** [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md)

---

## Repository Structure

```
.
├── README.md              # This file
│
├── terraform/             # Project 1: EKS Infrastructure Automation
│   ├── *.tf               # Terraform configuration files
│   ├── karpenter-config/  # NodePool and EC2NodeClass manifests
│   ├── examples/          # Sample deployments (x86, ARM64, multi-arch)
│   ├── docs/              # Technical documentation
│   └── README.md          # Deployment guide
│
└── architecture/          # Project 2: Cloud Architecture Design
    ├── ARCHITECTURE.md    # Complete architecture document
    └── diagrams/          # Architecture diagrams
```

---

## Technical Stack

### Project 1 (Terraform)
- Terraform >= 1.5
- AWS CLI v2+
- kubectl (EKS 1.31)
- Helm v3.12+
- Karpenter v1.0.1

### Project 2 (Architecture)
- AWS Organizations
- Amazon EKS 1.31
- Amazon RDS PostgreSQL
- GitHub Actions
- CloudWatch + Prometheus/Grafana

---

===================================================
**Document Version:** 1.0
**Date:** February 2026
**Author:** Geanderson Santos - DevOps Engineer/SRE
===================================================