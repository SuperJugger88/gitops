# AGENTS.md

Desired Kubernetes cluster state, reconciled by Argo CD (`manifests/root-app.yaml` → `appsets/`).

- Workloads are declared through one Argo CD `ApplicationSet` (`appsets/platform.yaml`; add a list element, never a second set)
  with progressive `RollingSync` waves and minimal Helm values in `values/<name>/values.yaml`.
  Do not add standalone `Application` files or retired `ingress-nginx` resources: north-south HTTP/gRPC traffic enters
  through Cilium Gateway API (`manifests/gateway.yaml` + Zitadel native `HTTPRoute`/`GRPCRoute`).
- Stateful API configuration (Zitadel OIDC/SAML clients, OpenBao mounts/PKI/policies, GitHub variables)
  belongs in `iac` (Pulumi Go), never as imperative Jobs or plaintext secrets here.
- Secrets enter the cluster only via `ExternalSecret`s backed by `ClusterSecretStore` `openbao`.
- Cluster-enforced Kyverno policies live in `policies/*.yaml`; Kyverno CLI tests and fixture resources
  live in `tests/policies/<name>/` so Argo CD never applies test fixtures to the cluster.
- Verify before committing: `dagger check --env ci`.
