# garm-operator (phonrai fork) — Project Rules

## MANDATORY: Read These First

You MUST ALWAYS read these documents before ANY work:
- **`docs/PROJECT.md`** — what this fork is, pinned versions, config surface, commands, deployment target.
- **`docs/ARCHITECTURE.md`** — CRDs, controllers, how the operator sits between Flux and the garm server.
- **`.claude/rules/tooling.md`** — the language/framework/tooling rules for THIS repo (upstream kubebuilder conventions + the minimal-delta fork policy). It REPLACES the phonrai `go.md` here.

You MUST ALSO follow `agent.md` and `github.md`. It is ABSOLUTELY MANDATORY to pass ALL quality gates (`make build`, `make golangci-lint && make lint`, `make test`) before any work is considered done.

---

## What This Is

Phonrai's fork of **`mercedes-benz/garm-operator`** — the Kubernetes operator that manages garm entities (organizations, repositories, enterprises, pools, images, credentials, endpoints, runners) as CRDs by calling the garm server's REST API. Forked ONLY to support **garm v0.2.x** (upstream pins the v0.1.5 client); see `.claude/rules/tooling.md` §1 for the sacred minimal-delta policy.

It does NOT deploy the garm server (that is a plain Deployment owned by `infra-k8s`, ns `garm`); it manages entities IN a running server, and requires cert-manager (webhooks).

Sibling repos: `infra-k8s` (cluster, garm server, Flux deployment of this operator), `garm-provider-kubevirt` (the external provider garm invokes to create runner VMs).

---

## Commit Convention

Upstream style — `<type>: <short description>`, **NO scope** (keeps the fork's history rebase/merge-friendly with upstream):

```
feat: support garm v0.2.x
```

Branch naming stays phonrai's: `feat/<description-with-dashes>` (github.md).

---

## Fork-Specific Rules — ABSOLUTE

- The minimal-delta policy in `tooling.md` §1 is SACRED: no upstream refactors, no style changes, prefer cherry-picks from the garm author's branches.
- ANY garm dependency bump MUST be validated against a REAL garm server of that version (compile+mocks prove nothing about the wire).
- GARM server credentials (`GARM_SERVER_*`), GitHub PATs/App private keys in Secrets referenced by `GithubCredentials` CRs, and entity webhook secrets MUST NEVER be logged or copied into CR status.
- Deployment on the phonrai fleet is owned by `infra-k8s` (image built into `registry.internal.danielealbano.me/phonrai/`, SOPS-encrypted credentials, Flux). Do NOT add fleet manifests here; upstream's `config/` kustomize + release manifests are the packaging.
