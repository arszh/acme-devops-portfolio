# Architecture

Acme Tickets uses a split ownership model:

- `acme-infra-foundation` creates the AWS substrate.
- `acme-delivery-platform` builds and deploys the application.
- `acme-platform-operations` owns observability and reliability controls.

## Control Plane Flow

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant GitHub as GitHub
  participant Actions as GitHub Actions
  participant Registry as Docker Registry
  participant Argo as ArgoCD
  participant EKS as EKS Cluster

  Dev->>GitHub: Push application change
  GitHub->>Actions: Run test and image workflow
  Actions->>Registry: Push acme-tickets image
  Actions->>GitHub: Commit Helm value with image tag
  Argo->>GitHub: Poll desired state
  Argo->>EKS: Sync Helm release
  EKS->>Registry: Pull image
```

## Runtime Layout

```mermaid
flowchart TB
  subgraph aws[AWS account]
    subgraph vpc[acme-platform-env VPC]
      public[Public subnets]
      private[Private subnets]
      nat[NAT Gateway]
      public --> nat
      nat --> private

      subgraph eks[acme-platform-env EKS]
        app[acme-tickets-env namespace]
        mon[monitoring namespace]
        argo[argocd namespace]
        app --> prom[Prometheus scrape]
        app --> loki[Loki logs]
        prom --> graf[Grafana]
        loki --> graf
      end
    end
  end
```

## Environment Boundaries

Each environment has its own Terraform state and EKS cluster. That keeps destructive testing isolated and makes the production path explicit.

| Environment | Cluster | App namespace | Typical use |
| --- | --- | --- | --- |
| dev | `acme-platform-dev` | `acme-tickets-dev` | Fast integration and platform experiments |
| stage | `acme-platform-stage` | `acme-tickets-stage` | Release validation |
| prod | `acme-platform-prod` | `acme-tickets-prod` | Stable production-like runtime |

## Why This Shape

The platform is intentionally not a one-repo demo. Infrastructure and delivery change at different speeds, and operations code has a different owner than application code in many teams. The split makes review scope clearer while still keeping names, labels, and environment behavior consistent.
