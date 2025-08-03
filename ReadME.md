# EKS-2048: Deploying the 2048 Game on AWS EKS with ALB Ingress Controller

## Overview

This project demonstrates how to deploy the classic 2048 game on AWS Elastic Kubernetes Service (EKS) using Fargate for compute and the AWS Application Load Balancer (ALB) Ingress Controller for external access. The guide covers cluster setup, IAM integration, and application deployment.

---

## Table of Contents

- [What is EKS?](#what-is-eks)
- [Architecture](#architecture)
- [Why ALB Ingress Controller?](#why-alb-ingress-controller)
- [Step-by-Step Deployment](#step-by-step-deployment)
- [Results](#results)
- [Screenshots](#screenshots)

---

## What is EKS?

AWS EKS is a managed Kubernetes service. Kubernetes consists of two main components:
- **Data Plane**: Where your workloads run (pods, nodes).
- **Control Plane**: Manages cluster state and orchestration (API server, etcd, scheduler, controllers).

### Master Node (Control Plane) Components
- api-server
- etcd
- scheduler
- controller
- cloud controller manager

---

## Architecture

You can run Kubernetes workloads on:
- **EC2**: Traditional compute instances.
- **Fargate**: AWS serverless compute for containers.

There are two ways to install Kubernetes:
- **On-Premises**
- **Managed Services**: EKS (AWS), AKS (Azure), GKE (Google Cloud)

This project uses EKS with Fargate to deploy the 2048 game, making it accessible via an ALB Ingress Controller.

---

## Why ALB Ingress Controller?

Ingress Controllers route external traffic to services inside your cluster. ALB Ingress Controller offers:
- TLS Termination
- Dynamic Reconfiguration
- Path & Host-based Routing
- Autoscaling
- Logging & Monitoring via CloudWatch

---

## Step-by-Step Deployment

### 1. Create EKS Cluster with Fargate

```bash
eksctl create cluster --name project-2048 --region us-east-1 --fargate
```
*This process takes 10-15 minutes.*

![EKS Dashboard](image.png)

---

### 2. Create Fargate Profile

Isolate workloads by namespace:

```bash
eksctl create fargateprofile --cluster project-2048 --region us-east-1 --name alb-ample-app --namespace project-2048
```

![Fargate Profile](image-1.png)

---

### 3. Deploy Application Manifests

- `deployment.yaml`: Pod specs (image, replicas, ports)
- `service.yaml`: Internal service for pods
- `ingress.yaml`: External routing rules

---

### 4. Associate IAM OIDC Provider

Enable secure AWS resource access for pods:

```bash
eksctl utils associate-iam-oidc-provider --cluster project-2048 --approve
```

![OIDC Association](image-2.png)

---

### 5. Create IAM Policy and Service Account

Download and create IAM policy:

```bash
curl -O https://kubernetes-sigs.github.io/aws-load-balancer-controller/v1.1/examples/iam-policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam-policy.json
```

Create service account with IAM role:

```bash
eksctl create iamserviceaccount \
  --cluster=project-2048 \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::802406433010:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
```

---

### 6. Install ALB Ingress Controller with Helm

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=project-2048 \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=vpc-0c64444768d3f0778
```

---

## Results

ALB Controller is created and configured on AWS. The ALB now routes traffic to your application deployed on Kubernetes.

![ALB Controller Created](image-3.png)

---

## Screenshots

### ALB Serving Traffic to 2048 Game

![2048 Game via ALB](image-4.png)

---

