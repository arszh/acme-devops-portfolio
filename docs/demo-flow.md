# Demo Flow

This demo is designed to be shown end to end without pretending everything happens on a laptop.

## 1. Provision Infrastructure

From `acme-infra-foundation`:

```bash
make bootstrap-backend ENV=dev AWS_REGION=us-east-1
make init ENV=dev AWS_REGION=us-east-1
make plan ENV=dev AWS_REGION=us-east-1
make apply ENV=dev AWS_REGION=us-east-1
make kubeconfig ENV=dev AWS_REGION=us-east-1
```

That creates the VPC, subnets, NAT, IAM roles, EKS cluster, and managed node group for `acme-platform-dev`.

## 2. Install ArgoCD

Install ArgoCD in the cluster and apply the project and application manifests from `acme-delivery-platform/argocd`.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f acme-delivery-platform/argocd/projects
kubectl apply -f acme-delivery-platform/argocd/applications/acme-tickets-dev.yaml
```

## 3. Deploy the App

Push an application change to the delivery repository. GitHub Actions runs tests, builds the image, pushes it to GitHub Container Registry, and commits a new image tag into `helm/app/values-dev.yaml`.

ArgoCD sees the Git change and syncs `acme-tickets-dev` into the cluster.

## 4. Add Observability

From `acme-platform-operations`, install the observability stack:

```bash
make install ENV=dev
make apply-k8s
```

Grafana will show workload metrics, Prometheus will evaluate alert rules, and Loki will store application logs.

## 5. Show Operations

Useful demo checks:

```bash
kubectl get nodes
kubectl get pods -n acme-tickets-dev
kubectl get applications -n argocd
kubectl get prometheusrules -n monitoring
kubectl get hpa -n acme-tickets-dev
```

Then generate a few requests to `/healthz`, `/tickets`, and `/metrics` on the service and inspect the dashboard.
