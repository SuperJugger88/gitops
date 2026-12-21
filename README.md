# gitops

Desired state of everything that runs in the cluster, reconciled by Argo CD.

- `apps/` — Argo CD `Application`s: a chart plus its values from this repository (`$values` source).
- `values/<app>/values.yaml` — Helm values per application.
- `manifests/` — plain manifests that no chart covers.
- `policies/<policy>/` — Kyverno policies, each with a `kyverno-test.yaml` and the resources it must admit or deny.

`dagger check` runs the ci-flow preset: kubeconform on `apps/`, every Kyverno policy test, Trivy, zizmor, shellcheck.

## Prerequisites in the cluster

- Argo CD Helm repositories registered with `enableOCI: true`: `registry.dagger.io` (`dagger-helm`) and
  `ghcr.io/renovatebot/charts` (`renovate`).
- ConfigMap `internal-ca` (key `ca.crt`) in `dagger`, e.g. from trust-manager.
- Secret `renovate-env` in `renovate`, e.g. an External Secret from OpenBao.

`repoURL: https://github.com/superjugger88/gitops.git` in `apps/` is this repository's URL.

Tools: `mise.toml` for the team; ops hosts get theirs from `provision/environments/ops` (Flox).
