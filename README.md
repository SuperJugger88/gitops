# gitops

Desired state of everything running in the Kubernetes cluster, reconciled by Argo CD from a single
App-of-Apps entry point ([`manifests/root-app.yaml`](manifests/root-app.yaml)).

## Layout

- `manifests/` — bootstrap App-of-Apps (`root-app.yaml`), `ClusterSecretStore` (`openbao`), internal PKI
  `ClusterIssuer` + `trust-manager` `Bundle`, shared CloudNativePG cluster (`platform-pg`), `ExternalSecret`s.
- `apps/` — Argo CD `Application`s ordered by `argocd.argoproj.io/sync-wave` (`-3` → `2`).
- `values/<app>/values.yaml` — minimal Helm values per application; upstream defaults stay untouched.
- `policies/` — cluster-wide Kyverno `ValidatingPolicy` manifests synced by `apps/kyverno-policies.yaml`.
- `tests/policies/` — `kyverno-test.yaml` suites and fixture Pods (kept outside `policies/` so Argo CD never syncs test fixtures).

## Stack by Sync Wave

| Wave | Applications | Role |
| --- | --- | --- |
| `-3` | `cilium`, `cert-manager`, `cloudnative-pg` | eBPF CNI / Gateway API / Hubble, TLS controller, shared PostgreSQL operator |
| `-2` | `trust-manager`, `openbao`, `external-secrets`, `kyverno` | Internal CA bundle, Raft HA secrets & PKI, ESO CRDs, policy engine |
| `-1` | `platform-manifests`, `kyverno-policies` | `ClusterSecretStore`, CNPG `platform-pg`, `ExternalSecret`s, active Kyverno policies |
| `0` | `zitadel`, `artifact-keeper`, `argo-cd` | OIDC/SAML SSO IdP, universal artifact & proxy cache registry, self-managed Argo CD |
| `1` | `victoria-metrics`, `victoria-logs`, `victoria-traces`, `opentelemetry-operator`, `opentelemetry-collector`, `vector`, `robusta`, `arc-controller`, `argo-rollouts`, `crossplane` | Full observability + alert enrichment, self-hosted runner controller, progressive delivery, platform API |
| `2` | `dagger-engine`, `arc-runners`, `renovate`, `kargo`, `backstage` | Shared CI engine, ephemeral GitHub runners, dependency bot, stage promotion, IDP portal |

## Verify

```sh
dagger check --env ci   # kubeconform (apps, manifests, policies), kyverno test, Trivy, zizmor, shellcheck
```
