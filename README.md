# gitops

Desired state of everything running in the Kubernetes cluster, reconciled by Argo CD. The root `homelab`
`Application` is created and owned by [`iac`](https://github.com/superjugger88/iac) and syncs `appsets/`.

## Layout

- `appsets/platform.yaml` — one `ApplicationSet` for every platform component (32 Helm releases plus the
  manifest directories below), ordered by a single `RollingSync` from wave `-4` to `3`. Each element sets its
  namespace's Pod Security level (`psa`): Talos enforces `baseline` cluster-wide, node agents and the Dagger
  engine need `privileged`.
- `appsets/apps.yaml` — team workloads: one `Application` per `apps/<app>/stages/<stage>/` directory, deployed to
  `apps-<stage>` and promoted between stages by Kargo (project `<app>`).
- `appsets/projects.yaml` — Argo CD `AppProject`s: `default` (root app only), `platform` (cluster-admin by design),
  `apps` (this repository, `apps-*` namespaces, no cluster-scoped resources).
- `manifests/` — `ClusterSecretStore` (`openbao`), internal PKI `ClusterIssuer` + `Bundle`, Cilium `Gateway` +
  `HTTPRoute`s + L2 announcements, CloudNativePG `platform-pg` with Barman Cloud backups, `ExternalSecret`s,
  `apps-dev`/`apps-stage`/`apps-prod` namespaces (`restricted`, default-deny `CiliumNetworkPolicy`: own namespace,
  DNS, Gateway and metrics only; apps ship their other flows), OpenBao Raft snapshot `CronJob`, weekly restore
  drills (`restore-drills.yaml`: the latest OpenBao snapshot into a throwaway OpenBao that must auto-unseal, and
  `platform-pg` recovered into a throwaway CNPG cluster that must become Ready and, checked by psql over the
  network, hold tables in `zitadel`, `backstage` and `artifact_keeper`).
- `crossplane/` — Crossplane S3 provider; `storage/` — RustFS buckets (`cnpg-backups`, `velero`, `openbao-snapshots`,
  `artifact-keeper`) managed through it, never deleted by a prune. Each writer reads its own RustFS user from
  OpenBao `storage/<user>` (`iac`), never the root keys.
- `monitoring/` — VictoriaMetrics scrape targets (including the seal OpenBao outside the cluster, through the
  `openbao/openbao-seal` Service from `iac`), `VMRule` alerts (backups, restore drills, OpenBao and seal host,
  certificate expiry) and SLOs (`slo.yaml`): blackbox probes of Zitadel, Argo CD and Artifact Keeper through the
  Gateway, 99.9% over 30 days, with multi-window burn-rate alerts. Robusta sends alerts to Slack (channel in
  `values/robusta/values.yaml`, bot token in OpenBao `observability/slack`).
- `dashboards/` — Grafana dashboards as code: each JSON becomes a ConfigMap (Kustomize) the Grafana sidecar
  loads into the `Homelab` folder; UI edits are not saved. Datasources are code too
  (`values/victoria-metrics/values.yaml`): VictoriaMetrics (a `VMCluster`: 3 vmstorage, replication factor 2,
  vminsert/vmselect ×2), VictoriaLogs, VictoriaTraces, Alertmanager. The chart's default dashboards and alert
  rules load from pinned commits through Artifact Keeper (`github-raw-remote`), never from the internet.
- `upgrades/` — desired Talos and Kubernetes versions, rolled out node by node by tuppr.
- `ci/` — `git-mirror`: every five minutes pushes the GitHub repositories' branches and tags into GitLab group
  `homelab` (GitLab CE has no pull mirroring; projects and token from `iac`), so their GitLab pipelines run on the
  in-cluster engine and report back to GitHub. Needs egress to `github.com`.
- `catalog-info.yaml` — Backstage system `homelab` and group `platform-admins`; every repository has its own
  `catalog-info.yaml`, registered in `values/backstage/values.yaml`.
- `values/<app>/values.yaml` — minimal Helm values per chart; upstream defaults stay untouched.
- `policies/` — Kyverno policies: no `latest` tags, requests/limits in `apps-*`, offline Cosign signatures
  (public half of the OpenBao transit key `homelab-cosign`, read from the ConfigMap `kyverno/homelab-cosign` that `iac` writes; no Rekor/Fulcio) on
  `ghcr.io/superjugger88/*` and `artifacts.homelab.internal/docker-local/*` images.
- `tests/policies/` — `kyverno-test.yaml` suites and fixture Pods (kept outside `policies/`).

## Stack by Sync Wave

| Wave | Components | Role |
| --- | --- | --- |
| `-4` | `gateway-api-crds` (`v1.7.1`) | Standard Kubernetes Gateway API CRDs before Cilium & cert-manager |
| `-3` | `cilium`, `cert-manager`, `openebs`, `cloudnative-pg` | eBPF CNI + Gateway API + L2 LB + Hubble, TLS PKI, local NVMe StorageClass, PostgreSQL operator |
| `-2` | `trust-manager`, `openbao`, `external-secrets`, `kyverno`, `plugin-barman-cloud` | Internal CA bundle, auto-unsealed Raft HA secrets & PKI, ESO, policy engine, PostgreSQL backup plugin |
| `-1` | `platform-manifests`, `kyverno-policies` | Secret store, Gateway, `platform-pg`, `ExternalSecret`s, workload namespaces, snapshot job, policies |
| `0` | `rustfs`, `zitadel`, `artifact-keeper`, `argo-cd` | S3 object store, OIDC/SAML SSO, proxy cache/registry, self-managed Argo CD |
| `1` | `victoria-metrics`, `victoria-logs`, `victoria-traces`, `opentelemetry-operator`, `opentelemetry-collector`, `vector`, `robusta`, `tetragon`, `external-dns`, `argo-rollouts`, `crossplane`, `keda` | Observability, eBPF runtime security, Gateway DNS sync to Knot (`provision`), progressive delivery, platform API, event-driven pod autoscaling |
| `2` | `dagger-engine`, `gitlab-runner`, `renovate`, `kargo`, `backstage`, `tuppr`, `crossplane-providers`, `monitoring`, `dashboards`, `velero` | CI engine and GitLab runner, dependency bot, promotion, IDP portal, upgrade controller, S3 provider, alerts, cluster backups |
| `3` | `object-storage`, `upgrades` | RustFS buckets, Talos/Kubernetes target versions |

## Add a team app

Put its manifests in `apps/<app>/stages/{dev,stage,prod}/` and create a Kargo `Project` `<app>` with a
`Warehouse` and `Stage`s `dev` → `stage` → `prod`; Kargo then promotes and syncs `<app>-<stage>`.

## Verify

```sh
mise run check          # seconds, local toolchain: kubeconform, kyverno test
dagger check --env ci   # CI gate: kubeconform (appsets, manifests, policies, crossplane, storage, monitoring, upgrades, ci), kyverno test, Trivy, zizmor, shellcheck
```
