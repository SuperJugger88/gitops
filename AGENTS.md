# AGENTS.md

Desired Kubernetes cluster state, reconciled by Argo CD (root `homelab` Application, owned by `iac` → `appsets/`).

- Platform components are list elements of `appsets/platform.yaml` (one `RollingSync`, never a second platform set)
  with minimal Helm values in `values/<name>/values.yaml`; every element sets `psa` for its namespace.
  Team workloads live in `apps/<app>/stages/<stage>/` (`appsets/apps.yaml`, project `apps`), promoted by Kargo.
- Resources whose CRDs come from a chart go in a later wave than that chart; a wave waits until the previous one is healthy.
  Do not add standalone `Application` files or retired `ingress-nginx` resources: north-south HTTP/gRPC traffic enters
  through Cilium Gateway API (`manifests/gateway.yaml` + Zitadel native `HTTPRoute`/`GRPCRoute`).
- Stateful API configuration (Zitadel OIDC/SAML clients, OpenBao mounts/PKI/policies, GitHub variables)
  belongs in `iac` (Pulumi Go), never as imperative Jobs or plaintext secrets here.
- Secrets enter the cluster only via `ExternalSecret`s backed by `ClusterSecretStore` `openbao`.
- Cluster-enforced Kyverno policies live in `policies/*.yaml`; Kyverno CLI tests and fixture resources
  live in `tests/policies/<name>/` so Argo CD never applies test fixtures to the cluster.
- Verify before committing: `mise run check` (seconds); CI runs the full gate, `dagger check --env ci`.
