# Quick Deployment Guide

Condensed deployment instructions. See [terraform/README.md] for detailed documentation.

## Prerequisites

- [ ] AWS CLI configured
- [ ] Terraform >= 1.6
- [ ] kubectl
- [ ] helm
- [ ] AWS permissions for EC2, VPC, EKS, IAM, SQS
- [ ] EC2 Spot service-linked role: `aws iam create-service-linked-role --aws-service-name spot.amazonaws.com`

## Deploy

```bash
cd terraform/
terraform init
terraform apply  # Completes in 15-20 minutes
```

## Configure Access

```bash
aws eks update-kubeconfig --region us-east-1 --name innovate-dev
kubectl get nodes
```

## Deploy Karpenter NodePools

**REQUIRED STEP:** Apply Karpenter CRDs after controller is running.

```bash
kubectl apply -f karpenter-config/
kubectl get nodepools
```

## Test

```bash
kubectl apply -f examples/deployment-x86.yaml
kubectl apply -f examples/deployment-arm64.yaml
kubectl logs -f -n karpenter -l app.kubernetes.io/name=karpenter
```

## Architecture Targeting

**Force x86:**
```yaml
nodeSelector:
  kubernetes.io/arch: amd64
```

**Force ARM64:**
```yaml
nodeSelector:
  kubernetes.io/arch: arm64
```

**Cost-optimized (Karpenter chooses):**
```yaml
# Omit nodeSelector; requires multi-arch images
```

## Common Commands

```bash
# View nodes by architecture
kubectl get nodes -L kubernetes.io/arch,nodepool

# Scale deployment
kubectl scale deployment <name> --replicas=5

# Karpenter logs
kubectl logs -f -n karpenter -l app.kubernetes.io/name=karpenter

# Restart Karpenter
kubectl rollout restart deployment karpenter -n karpenter
```

## Cleanup

```bash
kubectl delete nodepools --all
kubectl get nodes -w
terraform destroy
```

---

===================================================
**Document Version:** 1.0
**Date:** February 2026
**Author:** Geanderson Santos - DevOps Engineer/SRE
===================================================