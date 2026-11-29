# Spec 01: USP Secrets Store & GitHub OIDC Trust

| Field | Value |
| :--- | :--- |
| **Status** | `Draft (Pending Approval)` |
| **Owner** | Xavier Ruiz |
| **Component** | `platform-unified-secrets` (OpenTofu, Infisical provider) · Infisical Cloud |
| **Archetype / Tier** | Infrastructure & GitOps Contract · Full Spec (`8 TCs`) |
| **Consumers** | [Reviewer Spec 03: Zero-Secret Callers](https://github.com/x-ruiz/playground-ai-engineering/blob/main/agents/sdd-pr-reviewer/specs/03_zero_secret_callers.md) (first consumer) |

---

## 1. Overview & Design

### TL;DR
Personal GitHub accounts have no shared secret store, so every repository that runs shared automation (starting with the SDD PR reviewer) needs its own copy of each credential. The **Unified Secrets Platform (USP)** stores each secret once in **Infisical** and lets trusted GitHub Actions workflows log in with **GitHub's per-job OIDC token** for short-lived, read-only access. This spec covers the platform side only: the store, the trust rules, the config-as-code, and the contract consumers build against. How each consumer's workflow uses it lives in that consumer's own spec.

### Mental Model (Read This First)
- **The constraint:** A workflow can only use secrets stored in the repository that runs it. A reusable workflow called from another repo runs as that repo, and personal accounts have no shared secret store.
- **Today (interim):** So every consuming repo gets its own copy of each secret: Reviewer Spec 02 `onboard` for the reviewer, `github_actions_secret` in `platform_gcp_org_bootstrap` for the CI App key. That's N copies to track, rotate, and audit.
- **USP:** Secrets live once in Infisical. A workflow proves *who it is* with GitHub's per-job OIDC token, and Infisical hands back short-lived, read-only access only if the token says "an `x-ruiz` repo running this consumer's trusted workflow".
- **One rule to remember:** Repos hold no secrets; trust is granted to *workflows*, and the secret values exist in exactly one place.

### Architecture

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart LR
    subgraph Consumer["1. Consumer Workflow (any x-ruiz repo)"]
        OIDC["GitHub OIDC token\nowner_id · job_workflow_ref"]
        Fetch["Login + fetch\nconsumer's own spec"]
    end

    subgraph USP["2. USP on Infisical Cloud"]
        Identity["Machine identity per consumer\nOIDC auth · bound claims"]
        Store[("Project per consumer\nenv prod · read-only")]
    end

    IaC(["platform-unified-secrets\nOpenTofu · no values"])
    Operator(["Operator\nsets values out-of-band"])

    OIDC ==>|"JWT"| Identity
    Identity ==>|"short-lived token"| Fetch
    Store -->|"declared secrets"| Fetch
    IaC -.->|"identity, project, policy, outputs"| Identity
    Operator -.->|"Infisical UI / CLI"| Store

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7
    classDef guard fill:#3B0764,stroke:#E879F9,stroke-width:2px,stroke-dasharray:5 3,color:#FAF5FF

    class Fetch service
    class OIDC core
    class Identity guard
    class Store store
    class IaC,Operator external

    style Consumer fill:#18181B,stroke:#52525B,stroke-width:1.25px,stroke-dasharray:5 4,color:#A1A1AA
    style USP fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
```

### Key Design Decisions
- **Infisical over GCP Secret Manager or Vault:** A vendor-neutral, open-source secrets platform adds a new industry tool without deepening GCP lock-in; it can be self-hosted later with the same contract.
- **Keyless OIDC trust:** GitHub signs a per-job token naming the repository owner and the exact workflow, so no bootstrap credential is stored anywhere.
- **Trust the workflow, not the repo list:** Binding to the owner ID plus a consumer's workflow ref lets every current and future `x-ruiz` repository use that consumer without infrastructure changes, while other workflows get nothing.
- **Refs, not SHAs:** Only `refs/heads/main` and release tags are trusted, because a raw commit SHA can resolve to a commit that exists only in a fork.
- **One identity and project per consumer:** A consumer can never read another consumer's secrets, and adding a consumer is one declarative entry.
- **Config-as-code without values:** OpenTofu declares identities, projects, and access policy; secret values are set out-of-band and never enter code, plans, or state.

### Alternatives Considered

| Option | Why Not (as the long-term answer) |
| :--- | :--- |
| Per-repo copies (Reviewer Spec 02 `onboard`, bootstrap `github_actions_secret`) | Kept as the **interim** path. Copies multiply with every repo (plus one in tofu state), and the design gets hard to keep track of. |
| GitHub organization secrets | Requires moving repos into an org (URL changes); still repo-list based. |
| Central polling workflow holding the secrets | Callers need nothing, but cron latency (≥5 min, often delayed) and no native per-PR check. |
| GCP Secret Manager via existing WIF | Quickest to wire, but deepens GCP lock-in for non-GCP automation. |

### Done Looks Like
- `tofu apply` provisions the `sdd-pr-reviewer` consumer, and its trusted workflow can log in and read exactly its declared secrets.
- `TC-001`–`TC-008` pass, including every negative trust case.

---

## 2. Scope

### In Scope
- OpenTofu root module in `platform-unified-secrets` managing Infisical projects, environments, machine identities, OIDC auth, and read-only memberships.
- A consumer registry (§4.1) with `sdd-pr-reviewer` as the first entry.
- Published consumer contract outputs (§4.4) and an operator runbook for setting and rotating values.

### Out of Scope (Non-Goals)
- Consumer-side workflow changes (each consumer's own spec, e.g. Reviewer Spec 03).
- Migrating bootstrap's CI App key (a later consumer spec).
- Self-hosting Infisical (deferred; the contract is unchanged if hosting moves).
- Automated rotation schedules (rotation stays a manual update in Infisical).

---

## 3. Functional Requirements

### Trust & Identity

| ID | What | Why | How |
| :--- | :--- | :--- | :--- |
| `REQ-01` | OIDC machine identity per consumer | No stored bootstrap credentials; consumers isolated | Each consumer gets an Infisical identity using OIDC auth against GitHub's issuer |
| `REQ-02` | Owner-bound trust | Only repositories you own qualify | Bound claim on the immutable repository owner ID |
| `REQ-03` | Workflow-bound trust | Other workflows in your repos get nothing | Bound claim on the consumer's declared workflow refs (main or release tags) |
| `REQ-04` | Least-privilege access | A leaked token cannot change secrets or read other consumers' | Read-only membership on the consumer's own project and environment |

### Configuration & Operations

| ID | What | Why | How |
| :--- | :--- | :--- | :--- |
| `REQ-05` | Config-as-code without values | Access policy is reviewable and reproducible | OpenTofu declares §4.2 resources; values never appear in code, plans, or state |
| `REQ-06` | Consumer contract outputs | Consumers configure without guessing IDs | Per-consumer outputs listed in §4.4 |
| `REQ-07` | Single-place rotation | Rotating a secret is one action | Values are updated in Infisical only, via the runbook; no `tofu apply` or consumer change |

---

## 4. Contract & Blueprint

### 4.1 Consumer Registry (Input)

| Consumer | Trusted Workflow Refs | Secrets (Env `prod`, Path `/`) |
| :--- | :--- | :--- |
| `sdd-pr-reviewer` | `x-ruiz/playground-ai-engineering/.github/workflows/sdd-pr-review.yml@refs/heads/main` and `@refs/tags/v*` (graduation adds `x-ruiz/agent-sdd-pr-reviewer`) | `GEMINI_API_KEY`, `SDD_REVIEWER_APP_ID`, `SDD_REVIEWER_APP_PRIVATE_KEY` |

A ref pattern that is not `refs/heads/main` or `refs/tags/*` is rejected at plan time.

### 4.2 Resources Declared per Consumer

| Resource | Setting | Value |
| :--- | :--- | :--- |
| Project | Slug | Consumer name |
| Environment | Slug | `prod` |
| Machine identity | Auth method | OIDC (§4.3) |
| Project membership | Role | Read-only on `prod` path `/` |

### 4.3 OIDC Auth Binding

| Field | Value | Purpose |
| :--- | :--- | :--- |
| Issuer / discovery | `https://token.actions.githubusercontent.com` | GitHub Actions OIDC |
| Audience | Fixed per identity, published in §4.4 | Token minted for Infisical only |
| Claim `repository_owner_id` | `142189345` (`x-ruiz`) | Owner binding, rename-safe |
| Claim `job_workflow_ref` | Consumer's trusted refs (§4.1) | Workflow binding |
| Access token TTL | Minutes, non-renewable beyond the job | Limits leak window |

### 4.4 Consumer Contract (Outputs)

| Output (per consumer) | Example | Consumer Uses It For |
| :--- | :--- | :--- |
| `identity_id` | UUID | OIDC login |
| `oidc_audience` | String | Requesting the GitHub OIDC token |
| `project_slug` | `sdd-pr-reviewer` | Which project to read |
| `environment` | `prod` | Which environment to read |
| `domain` | `https://app.infisical.com` | API endpoint (changes only if self-hosted) |

---

## 5. Invariants & Failure Modes

### Key Invariants
- **Workflow-Scoped Trust:** No job outside a consumer's trusted workflow refs can obtain that consumer's token.
- **Consumer Isolation:** No identity can read another consumer's project.
- **Read-Only Identities:** No identity can create, update, or delete any secret.
- **No Values in Code or State:** Code, plans, and state contain no secret values.
- **One Copy per Value:** Each secret value exists only in Infisical.

### Failure Modes

| Condition | Expected Behavior | Guarantee |
| :--- | :--- | :--- |
| Claims do not match (owner, workflow, or ref) | Infisical denies login | Zero secrets released |
| Untrusted ref pattern in the registry (e.g. a SHA or feature branch) | Validation error | Fails at plan; zero Infisical writes |
| Declared secret has no value yet | Login succeeds; read of that key returns not-found | Consumer surfaces the error (its spec) |
| Infisical API unreachable during apply | Apply fails | No partial trust widening |

---

## 6. Acceptance & Verification (`TC-*`)

| Case | Scenario | Pass Condition |
| :--- | :--- | :--- |
| `TC-001` (`REQ-01`, `REQ-04`) | Trusted workflow at `main` logs in | Reads exactly its declared secrets |
| `TC-002` (`REQ-02`) | Same workflow called from a repo owned by someone else | Login denied |
| `TC-003` (`REQ-03`) | Workflow referenced at a feature branch or raw SHA | Login denied |
| `TC-004` (`REQ-03`) | Another workflow in an `x-ruiz` repo uses the identity | Login denied |
| `TC-005` (`REQ-04`) | Consumer token attempts a write or another consumer's project | Request rejected |
| `TC-006` (`REQ-05`) | Plan and state inspection | Identities, projects, and policies present; no values |
| `TC-007` (`REQ-06`) | `tofu output` after apply | All §4.4 outputs present for each consumer |
| `TC-008` (`REQ-07`) | Value rotated in Infisical only | Next consumer login reads the new value with no apply |
