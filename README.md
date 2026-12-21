# gitops

Desired state of everything running in the Kubernetes cluster, reconciled by Argo CD from a single
bootstrap `Application` ([`manifests/root-app.yaml`](manifests/root-app.yaml)) into progressive-sync `ApplicationSet`s.

## Layout

- `appsets/platform.yaml` — one `ApplicationSet` for every component (30 Helm releases plus the Gateway API CRDs,
  `manifests/` and `policies/`), ordered by a single `RollingSync` from wave `-4` to `2`.
- `manifests/` — bootstrap `root-app.yaml`, `ClusterSecretStore` (`openbao`), internal PKI `ClusterIssuer` + `Bundle`,
  Cilium `Gateway` + `HTTPRoute`s (`gateway.yaml`, zero `ingress-nginx`), shared CloudNativePG (`platform-pg`), `ExternalSecret`s.
- `values/<app>/values.yaml` — minimal Helm values per chart; upstream defaults stay untouched.
- `policies/` — cluster-wide Kyverno `ValidatingPolicy` manifests synced at wave `-1`.
- `tests/policies/` — `kyverno-test.yaml` suites and fixture Pods (kept outside `policies/`).

## Stack by Sync Wave

| Wave | Components | Role |
| --- | --- | --- |
| `-4` | `gateway-api-crds` (`v1.7.1`) | Standard Kubernetes Gateway API CRDs (`Gateway`, `HTTPRoute`, `GRPCRoute`) before Cilium & cert-manager |
| `-3` | `cilium`, `cert-manager`, `openebs`, `cloudnative-pg` | eBPF CNI + Gateway API + L2 LB + Hubble, TLS PKI (`enableGatewayAPI`), local NVMe StorageClass (`openebs-hostpath`), PostgreSQL 17 operator |
| `-2` | `trust-manager`, `openbao`, `external-secrets`, `kyverno` | Internal CA bundle, Raft HA secrets & PKI, ESO CRDs, admission/background policy engine |
| `-1` | `platform-manifests`, `kyverno-policies` | `ClusterSecretStore`, Cilium `Gateway` + `HTTPRoute`s, CNPG `platform-pg`, `ExternalSecret`s, active Kyverno policies |
| `0` | `rustfs`, `zitadel`, `artifact-keeper`, `argo-cd` | Distributed erasure-coded S3 object store (Rust, OTLP-instrumented), OIDC/SAML SSO IdP, S3-backed universal proxy/registry, self-managed Argo CD |
| `1` | `victoria-metrics`, `victoria-logs`, `victoria-traces`, `opentelemetry-operator`, `opentelemetry-collector`, `vector`, `robusta`, `tetragon`, `external-dns`, `arc-controller`, `argo-rollouts`, `crossplane` | Full OTel/Victoria observability + Robusta enrichment, eBPF runtime security, Gateway API DNS sync, runner controller, canary/blue-green delivery, platform API |
| `2` | `dagger-engine`, `arc-runners`, `renovate`, `kargo`, `backstage`, `velero` | Shared CI engine, ephemeral GitHub runners, dependency bot, stage promotion, IDP portal, S3 disaster-recovery backups to RustFS |

## Verify

```sh
dagger check --env ci   # kubeconform (appsets, manifests, policies), kyverno test, Trivy, zizmor, shellcheck
```
