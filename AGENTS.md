# AGENTS.md

Desired Kubernetes cluster state, reconciled by Argo CD (`manifests/root-app.yaml` → `apps/`).

- Workloads run here via Helm charts (`apps/<name>.yaml` + `values/<name>/values.yaml`).
  Stateful API configuration (Zitadel OIDC/SAML clients, OpenBao mounts/PKI/policies, GitHub variables)
  belongs in `iac` (Pulumi), never as imperative Jobs or plaintext secrets here.
- Secrets enter the cluster only via `ExternalSecret`s backed by `ClusterSecretStore` `openbao`.
- Cluster-enforced Kyverno policies live in `policies/*.yaml`; Kyverno CLI tests and fixture resources
  live in `tests/policies/<name>/` so Argo CD never applies test fixtures to the cluster.
- Verify before committing: `dagger check --env ci`.
