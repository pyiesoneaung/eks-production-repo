# EKS Production-Ready Cluster (Terraform + GitHub Actions)

This repository contains a production-ready reference implementation for provisioning an AWS EKS cluster
using **Terraform**, deploying applications via **GitHub Actions**, and using Helm for app packaging.

## Features
- VPC with private/public subnets
- EKS cluster (managed) with node groups
- IAM Roles for Service Accounts (IRSA)
- Cluster autoscaler + HPA example
- Prometheus & Grafana (Helm) monitoring example
- GitHub Actions pipeline for Terraform plan/apply and K8s deployments
- KMS encryption for secrets and S3 state
- Example ALB Ingress setup

## Repo layout
- terraform/         -> Terraform code (VPC, EKS, node groups, IAM)
- k8s/               -> Example Kubernetes manifests
- charts/            -> Helm chart skeletons
- .github/workflows/ -> CI/CD pipeline
- scripts/           -> helper scripts (bootstrap, utils)

## Getting started (high level)
1. Configure AWS credentials in GitHub secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`
2. Configure Terraform state backend (S3 + DynamoDB) variables in GitHub secrets
3. Run GitHub Actions "terraform" workflow to provision infra
4. Use `kubectl` with `aws eks update-kubeconfig` to access the cluster
5. Deploy apps via the `deploy` workflow (Helm or kubectl)

## Disclaimer
This repo is a starter template and **must** be adapted to your organization's security requirements,
tagging policies, and naming conventions before production use.
