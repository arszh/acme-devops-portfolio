# Acme Tickets DevOps Platform

## Overview

This is the hub repository for a production-like DevOps portfolio project. It models the platform a small SaaS team might build around a ticketing product: AWS infrastructure, EKS, CI/CD, GitOps delivery, and day-two operations.

The project is intentionally split into four repositories because that is how teams usually keep ownership clear:

- `acme-devops-portfolio`: overview, architecture, and demo guide.
- `acme-infra-foundation`: Terraform for AWS networking, IAM, and EKS.
- `acme-delivery-platform`: application CI/CD, Docker image build, Helm chart, and ArgoCD applications.
- `acme-platform-operations`: monitoring, logging, alerting, autoscaling, and runbooks.

## Problem

Small teams often grow into infrastructure without a shared delivery model. Environments drift, deploys rely on manual steps, and observability is added only after something breaks.

This portfolio shows the opposite path: infrastructure is reproducible, delivery is automated, Kubernetes state is owned by Git, and operations tooling is part of the platform from the beginning.

## Architecture

```mermaid
flowchart LR
  dev[Developer] --> gh[GitHub]
  gh --> gha[GitHub Actions]
  gha --> image[Docker Registry]
  gh --> argocd[ArgoCD]
  image --> eks[EKS]
  argocd --> eks
  tf[Terraform] --> aws[AWS]
  aws --> eks
  eks --> app[acme-tickets]
  eks --> obs[Prometheus + Grafana + Loki]
```

The runtime naming is consistent across environments:

- Infrastructure: `acme-platform-dev`, `acme-platform-stage`, `acme-platform-prod`
- Application namespaces and releases: `acme-tickets-dev`, `acme-tickets-stage`, `acme-tickets-prod`

## Repository Map

| Repository | Owns | Main tools |
| --- | --- | --- |
| `acme-infra-foundation` | AWS VPC, public/private subnets, NAT, IAM, EKS node groups, Terraform backend workflow | Terraform, AWS, EKS |
| `acme-delivery-platform` | App image, test/build pipeline, Helm chart, ArgoCD app manifests | Docker, GitHub Actions, Helm, ArgoCD |
| `acme-platform-operations` | Prometheus, Grafana, Loki, alert rules, HPA, runbooks | Kubernetes, Prometheus, Grafana, Loki |

## Demo Flow

1. Bootstrap Terraform state for the target AWS account.
2. Provision `acme-platform-dev` with Terraform.
3. Install ArgoCD in the EKS cluster.
4. Apply the ArgoCD project and application manifests from `acme-delivery-platform`.
5. Push a change to the application. GitHub Actions tests it, builds a Docker image, pushes it, and updates the dev Helm values.
6. ArgoCD reconciles the Helm release into `acme-tickets-dev`.
7. Apply the observability stack from `acme-platform-operations`.
8. Use Grafana and Loki to inspect service metrics, pod health, and logs.

## Setup Instructions

Clone or keep the four repositories as siblings:

```text
acme-devops-portfolio/
acme-infra-foundation/
acme-delivery-platform/
acme-platform-operations/
```

Start with the infrastructure repo, then delivery, then operations:

```bash
cd ../acme-infra-foundation
make bootstrap-backend ENV=dev AWS_REGION=us-east-1
make init ENV=dev AWS_REGION=us-east-1
make plan ENV=dev AWS_REGION=us-east-1

cd ../acme-delivery-platform
make test
make helm-template ENV=dev

cd ../acme-platform-operations
make apply-k8s
```

The AWS apply and Helm install steps are documented in the individual repository READMEs because they depend on account access and an active EKS context.

## CI/CD Explanation

Application delivery is automated in `acme-delivery-platform`. Pull requests run tests. Merges to `main` build and publish a Docker image, then update the dev Helm values file with an immutable image tag. ArgoCD watches Git and reconciles the Kubernetes deployment.

Infrastructure changes are planned through Terraform in `acme-infra-foundation`. For this portfolio, Terraform apply remains a deliberate operator action because EKS and VPC changes are high-impact and can create real AWS cost.

## Local Repository Links

These links work when the four repositories live as sibling directories:

- [Infrastructure foundation](../acme-infra-foundation/README.md)
- [Delivery platform](../acme-delivery-platform/README.md)
- [Platform operations](../acme-platform-operations/README.md)

## Tech Stack

- AWS for cloud infrastructure
- Terraform for provisioning
- Docker for application packaging
- Amazon EKS for Kubernetes
- GitHub Actions for CI/CD
- Helm for Kubernetes packaging
- ArgoCD for GitOps reconciliation
- Prometheus, Grafana, and Loki for observability

## Trade-offs

This project keeps the stack close to what a startup would actually run. It uses managed EKS instead of a local Kubernetes-only demo, keeps Terraform modules small, uses one sample service instead of a microservice maze, and keeps promotion explicit through Git changes.

Secrets, DNS, and certificate automation are represented by documented extension points rather than fake credentials in Git. In a real company those would typically be handled with AWS ACM, External Secrets Operator, Route 53, and a secrets manager.

## Future Improvements

- Add External Secrets Operator backed by AWS Secrets Manager.
- Add cert-manager and Route 53 DNS automation.
- Add progressive delivery with Argo Rollouts.
- Add SLO dashboards and error-budget alerts.
- Add a platform bootstrap workflow that installs ArgoCD after Terraform completes.
