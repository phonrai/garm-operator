# Language / Framework / Tooling Rules — garm-operator fork — ABSOLUTE RULES

This repository is a FORK of `mercedes-benz/garm-operator` (kubebuilder project). The upstream codebase and its conventions are the reference — NOT the phonrai `go.md` house style. These rules are **STRICT and NON-NEGOTIABLE**.

## 1) Minimal-Delta Fork Policy — SACRED, ABSOLUTE

- The ONLY reason this fork exists: upstream pins `github.com/cloudbase/garm v0.1.5`; we need **v0.2.x**. The fork is retired or rebased the moment `cloudbase/garm-operator` ships 0.2.x support.
- You MUST keep the delta vs upstream MINIMAL and rebase-friendly. NEVER refactor upstream code for style, naming, or "improvement". NEVER reorganize packages. NEVER swap upstream tooling.
- Prefer cherry-picking the garm author's MIT-licensed branches (`gabriel-samfira/garm-operator`, e.g. `phase1/update-garm-deps`, `phase6/template-support`) over reimplementing the same change.
- Phonrai-ADDITIVE files (`.claude/`, `docs/PROJECT.md`, `docs/ARCHITECTURE.md`, new CRDs/controllers we need) are fine — they never conflict on rebase.
- Any change that widens the delta beyond the above MUST be discussed with the user FIRST.

## 2) Upstream Conventions Govern — ABSOLUTE

- **Language**: Go, version pinned by `go.mod` (upstream's choice — do not bump independently).
- **Framework**: kubebuilder / controller-runtime. Controllers reconcile CRDs (`api/v1beta1`, with `api/v1alpha1` conversion). ValidatingWebhooks require cert-manager in the target cluster.
- **Generated code is generated**: `zz_generated.*.go`, conversion functions, and `pkg/client/mock/` come from `make generate` (controller-gen, conversion-gen, mockgen). You MUST NEVER hand-edit generated files; change the source and regenerate. CRD manifests come from `make manifests`.
- **Linting**: upstream's `.golangci.yaml` is the config. Do NOT import phonrai lint styles. No suppressions without explicit user approval (agent.md rule stands).
- **Testing**: upstream pattern — controller tests with controller-runtime fake client + gomock mocks of `pkg/client` interfaces; `make test` (downloads envtest assets). Table-driven in upstream's style. Do NOT introduce testcontainers here.
- **Commits**: upstream convention `<type>: <short description>` — NO scope (keeps history mergeable with upstream). Types: feat, fix, chore, docs, test, refactor.
- **garm client boundary**: controllers use the interfaces in `pkg/client` (mocked in tests); the generated garm SDK is never called directly from controllers.

## 3) garm Version Coupling — ABSOLUTE

- `pkg/version/version.go` `MinVersion` MUST match the minimum garm server this fork actually supports (currently `v0.2.0`); its tests pin the floor.
- Any `github.com/cloudbase/garm` bump MUST: update the Forge-renamed symbols if upstream renames again, keep `go build ./... && go vet ./... && go test ./...` green, AND be validated against a REAL garm server of that version before deploy (the gomock suite proves compile-compat only, NOT wire-compat).

## 4) Quality Gates

- Build: `make build` (runs manifests+generate+fmt+vet)
- Lint: `make golangci-lint && make lint`
- Tests: `make test`
- All three MUST be green before any work is considered done. Fix ANY failure including pre-existing ones.
