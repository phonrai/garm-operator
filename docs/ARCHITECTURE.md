# Architecture

## System Context (phonrai fleet)

The operator turns garm entity management into GitOps: entity CRs live in the `infra-k8s` repo, Flux applies them, the operator reconciles them into the garm server via its REST API. The operator never touches GitHub or the runner VMs itself — that is garm's and the provider's job.

```mermaid
flowchart LR
    GIT[infra-k8s repo - entity CRs]
    FLUX[Flux]
    subgraph CLUSTER[k3s fleet]
        subgraph NSGARM[ns garm]
            OP[garm-operator - this fork]
            GARM[garm server v0.2.1]
            PROV[garm-provider-kubevirt]
        end
        CRS[(Organization, Pool, Image, GithubCredentials, ... CRs)]
        CM[cert-manager - webhook certs]
    end
    GH[GitHub - phonrai org]
    VMS[runner VMs - KubeVirt]
    GIT --> FLUX --> CRS
    OP -- "watch and reconcile" --> CRS
    CM -.-> OP
    OP -- "REST API - jwt login" --> GARM
    GARM -- "exec" --> PROV
    PROV --> VMS
    GARM -- "webhooks and JIT runners" --> GH
```

- Startup gate: the operator refuses to run against a garm server older than `MinVersion` (v0.2.0 in this fork), read from garm's controller-info endpoint.
- ValidatingWebhooks on the CRDs require cert-manager in the cluster.

## CRDs and Controllers

```mermaid
flowchart TD
    subgraph API[api/v1beta1 - storage version]
        EPT[GithubEndpoint]
        CRED[GithubCredentials - references a k8s Secret]
        ORG[Organization]
        REPO[Repository]
        ENT[Enterprise]
        POOL[Pool]
        IMG[Image]
        RUN[Runner - observational]
        GSC[GarmServerConfig]
    end
    CTRL[internal/controller - one reconciler per kind]
    PC[pkg/client - operator-owned garm client interfaces]
    SDK[cloudbase/garm client SDK v0.2.1]
    GARMS[garm server]
    EPT --> CTRL
    CRED --> CTRL
    ORG --> CTRL
    POOL --> CTRL
    CTRL --> PC --> SDK --> GARMS
```

- Dependency chain when authoring CRs: `GithubEndpoint` → `GithubCredentials` (+ its Secret) → entity (`Organization`/`Repository`/`Enterprise`) → `Pool` (references entity + `Image`).
- `v1alpha1` is retained through generated conversion (`api/v1alpha1/*_conversion.go`).
- Controllers call garm ONLY through the interfaces in `pkg/client` (gomock-mocked in tests); the generated SDK never appears in controller code.

## Reconcile Flow (Pool example)

```mermaid
sequenceDiagram
    participant F as Flux
    participant K as Kubernetes API
    participant O as operator reconciler
    participant C as pkg/client
    participant G as garm server
    F->>K: apply Pool CR
    K->>O: watch event
    O->>K: resolve refs - entity CR, Image CR, credentials
    O->>C: create or update pool
    C->>G: REST call with jwt session
    G-->>C: pool object incl ID
    O->>K: write CR status - ID, running state, conditions
    Note over O,G: periodic resync - OPERATOR_SYNC_PERIOD - detects drift in both directions
```

Deletion is mirrored: CR deletion drives pool deletion in garm (finalizers); the `Runner` controller additionally surfaces garm-side runners as CRs on an interval (`OPERATOR_SYNC_RUNNERS_INTERVAL`).

## Fork Boundary

Everything above is upstream behavior. The fork changes ONLY the garm client version (v0.2.1), the Forge type rename it forces, and `MinVersion` — see `docs/PROJECT.md` for the exact delta and `.claude/rules/tooling.md` for the minimal-delta policy that keeps rebasing onto upstream cheap.
