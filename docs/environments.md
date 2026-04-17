# Environments

The platform supports `dev`, `stage`, and `prod`. All three use the same modules and manifests, with environment-specific sizing and promotion controls.

## Naming

Names follow `acme-{service}-{env}`:

- `acme-platform-dev`
- `acme-platform-stage`
- `acme-platform-prod`
- `acme-tickets-dev`
- `acme-tickets-stage`
- `acme-tickets-prod`

Resource-specific suffixes are used only when the provider requires unique resource names, for example `acme-platform-dev-private-a`.

## Promotion

The default flow promotes by changing Git:

1. CI updates `values-dev.yaml` after a successful image build on `main`.
2. A release candidate tag is promoted to `stage` by changing `values-stage.yaml`.
3. A reviewed production change updates `values-prod.yaml`.

This keeps the desired state auditable and avoids hidden deployment state inside CI.

## Sizing

`dev` keeps cost low. `stage` is close to production behavior with modest capacity. `prod` has larger node groups and stricter replica settings. The values are intentionally easy to change because teams usually tune them after watching real traffic.
