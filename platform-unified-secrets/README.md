# platform-unified-secrets (USP)

The **Unified Secrets Platform (USP)** is the central secrets platform for `x-ruiz` automation, **backed by Infisical**, using **keyless GitHub Actions OIDC** trust.

Personal GitHub accounts have no organization-level secret store, so every repository that runs shared automation (starting with the SDD PR reviewer) would otherwise need its own copy of each credential. This project holds those secrets once in Infisical and declares the access model as code. Reusable workflows exchange their per-job GitHub OIDC token for a short-lived, read-only Infisical token, so caller repositories store nothing.

## Status

| Item | State |
| :--- | :--- |
| Spec | [Spec 01: USP Secrets Store & GitHub OIDC Trust](./specs/01_secrets_store_and_oidc_trust.md), `Draft (Pending Approval)` |
| Implementation | Not started (no development before the spec is approved) |
| Acronym | `USP` (prefix for future workflows and release tags, e.g. `usp-*.yml`, `usp-vX.Y.Z`) |
| Graduation target | `x-ruiz/platform-unified-secrets` |

## Scope at a Glance

- **One identity and project per consumer, as code** (Spec 01 §4.1–4.2): an OIDC machine identity with read-only access to that consumer's project. No secret values ever appear in code, plans, or state.
- **Trust binding** (Spec 01 §4.3): only jobs from repositories owned by `x-ruiz`, running a consumer's trusted workflow at `main` or a release tag, can log in.
- **Consumer contract** (Spec 01 §4.4): per-consumer outputs (`identity_id`, `oidc_audience`, `project_slug`, `environment`, `domain`) that consumer workflows plug in.
- **Consumers:** `sdd-pr-reviewer` first. Its workflow side is [Reviewer Spec 03: Zero-Secret Callers](https://github.com/x-ruiz/playground-ai-engineering/blob/main/agents/sdd-pr-reviewer/specs/03_zero_secret_callers.md), in its own repository.

## Layout

```text
platform-unified-secrets/
├── README.md
└── specs/
    └── 01_secrets_store_and_oidc_trust.md
```

Implementation directories (for example the OpenTofu stack) are added only once Spec 01 is approved.

## Changelog

| Date | Change | Scope / Details |
| :--- | :--- | :--- |
| `2026-11-29` | **Project created** | Spec 01 moved here from `x-ruiz/playground-ai-engineering` PR #17, where it was `sdd-pr-reviewer` Spec 03. |
