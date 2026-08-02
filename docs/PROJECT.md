# garm-operator (phonrai fork) — Project Reference

## Purpose

Kubernetes operator managing [garm](https://github.com/cloudbase/garm) entities as CRDs: apply an `Organization`/`Pool`/... custom resource, the operator calls the garm server's REST API to make it real and writes status back. This fork exists solely to speak **garm v0.2.x** (upstream: v0.1.5); minimal-delta policy in `.claude/rules/tooling.md`.

Upstream: `mercedes-benz/garm-operator` (mid-transfer to the cloudbase org; fork retired/rebased when upstream ships 0.2.x).

## Fork Delta (keep it this small)

| Change | Files |
|---|---|
| `github.com/cloudbase/garm` v0.1.5 → **v0.2.1** | `go.mod`/`go.sum` |
| Forge rename (`params.GithubCredentials`/`GithubEndpoint`/`GithubAuthType*` → `params.Forge*`; garm 0.2.x renamed with no aliases) | `api/v1beta1/githubcredentials_types.go`, `internal/controller/github{credentials,endpoint}_controller{,_test}.go` |
| `MinVersion` v0.1.5 → **v0.2.0** (+ test floor) | `pkg/version/` |
| Phonrai rules/docs (additive) | `.claude/`, `docs/PROJECT.md`, `docs/ARCHITECTURE.md` |

`params.GithubPAT`/`params.GithubApp`, all garm client method names, and the auth flow are unchanged upstream — no other code changes.

## CRDs (`garm-operator.mercedes-benz.com`, storage version v1beta1; v1alpha1 kept via conversion)

`Enterprise`, `Organization`, `Repository`, `Pool`, `Image`, `GithubEndpoint`, `GithubCredentials`, `Runner`, `GarmServerConfig`.

Notes: `GithubCredentials` references a Kubernetes Secret holding the PAT or App private key. `Runner` is observational (created from garm state; deleting one deletes the runner in garm). ValidatingWebhooks ⇒ **cert-manager is a prerequisite** in the target cluster.

## Configuration (koanf: flags + env + optional YAML)

Env prefixes `GARM_` and `OPERATOR_`; the parsed set includes `GARM_SERVER_URL`, `GARM_SERVER_USERNAME`, `GARM_SERVER_PASSWORD`, `OPERATOR_METRICS_BIND_ADDRESS`, `OPERATOR_HEALTH_PROBE_BIND_ADDRESS`, `OPERATOR_LEADER_ELECTION`, `OPERATOR_SYNC_PERIOD`, `OPERATOR_WATCH_NAMESPACE`, `OPERATOR_SYNC_RUNNERS_INTERVAL` (full list: `docs/config/configuration-parsing.md`). Startup enforces the garm server version ≥ `MinVersion` via the controller-info endpoint.

## Commands (kubebuilder Makefile; tools auto-download to `bin/`)

| Action | Command |
|---|---|
| Build (manifests+generate+fmt+vet) | `make build` |
| Regenerate CRDs/conversions/mocks | `make manifests generate` |
| Lint | `make golangci-lint && make lint` |
| Tests (fake client + gomock; envtest assets auto-fetched) | `make test` |
| Container image | `make docker-build IMG=<ref>` |
| Release manifests (garm-operator-all.yaml) | `make release-manifests` |

## Phonrai Deployment (owned by `infra-k8s`, not this repo)

- Image built from this fork into `registry.internal.danielealbano.me/phonrai/garm-operator:<tag>`.
- Deployed by Flux into ns `garm` next to the garm v0.2.1 server (`http://garm.garm.svc.cluster.local:9997`); credentials via SOPS-encrypted Secret; cert-manager already on the cluster.
- Wire-compat validation against the live garm v0.2.1 is MANDATORY after any garm bump (see tooling.md §3).
