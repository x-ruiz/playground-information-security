# platform_unified_secrets (USP)

The **Unified Secrets Platform (USP)** is the central secrets platform for `x-ruiz` automation, **backed by Infisical**, using **keyless GitHub Actions OIDC** trust.

Personal GitHub accounts have no organization-level secret store, so every repository that runs shared automation (starting with the SDD PR reviewer) would otherwise need its own copy of each credential. This project holds those secrets once in Infisical and declares the access model as code. Reusable workflows exchange their per-job GitHub OIDC token for a short-lived, read-only Infisical token, so caller repositories store nothing.

## Status

| Item | State |
| :--- | :--- |
| Spec | [Spec 01: Central Reviewer Secrets via Infisical OIDC](./specs/01_central_secrets_infisical.md), `Draft (Pending Approval)` |
| Implementation | Not started (no development before the spec is approved) |
| Acronym | `USP` (prefix for future workflows and release tags, e.g. `usp-*.yml`, `usp-vX.Y.Z`) |
| Graduation target | `x-ruiz/platform_unified_secrets` |

## Scope at a Glance

- **Infisical resources as code** (Spec 01 §4.2): project `sdd-pr-reviewer`, environment `prod`, an OIDC machine identity, and read-only project membership. No secret values ever appear in code, plans, or state.
- **Trust binding** (Spec 01 §4.3): only jobs from repositories owned by `x-ruiz`, running the reviewer workflow at `main` or a release tag, can log in.
- **Consumers:** the reusable `sdd-pr-review.yml` workflow in [`x-ruiz/playground-ai-engineering`](https://github.com/x-ruiz/playground-ai-engineering). Its workflow and onboarding changes are specified in Spec 01 and land in that repository.

## Layout

```text
platform_unified_secrets/
├── README.md
└── specs/
    └── 01_central_secrets_infisical.md
```

Implementation directories (for example the OpenTofu stack) are added only once Spec 01 is approved.

## Changelog

| Date | Change | Scope / Details |
| :--- | :--- | :--- |
| `2026-11-29` | **Project created** | Spec 01 moved here from `x-ruiz/playground-ai-engineering` PR #17, where it was `sdd-pr-reviewer` Spec 03. |
