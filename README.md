# Playground: Information Security

Incubator monorepo for prototyping security platforms and practices (secrets management, identity and access, secure supply chain) before graduating mature projects into their own standalone repositories.

It is the hands-on counterpart to the **Information Security** pillar of my Mastery Framework notes.

## Focus Areas

Projects are grouped by the same focus areas used to tag notes in the Information Security category:

| Focus Area | Projects |
| :--- | :--- |
| Encryption & Secrets Management | [`platform_unified_secrets`](./platform_unified_secrets/README.md) |
| Authentication & Authorization | [`platform_unified_secrets`](./platform_unified_secrets/README.md) (keyless GitHub OIDC trust) |
| Secure Coding & Vulnerability Mitigation | — |
| Threat Modeling & Penetration Testing | — |
| Compliance & Auditing | — |

## Repository Layout

```text
playground-information-security/
├── platform_unified_secrets/          # USP: Unified Secrets Platform (backed by Infisical) + keyless GitHub OIDC
│   ├── README.md
│   └── specs/                        # Spec 01 (central reviewer secrets via Infisical OIDC)
└── README.md
```

## Projects

| Project | Backed By | Stack | Docs | Description |
| :--- | :--- | :--- | :--- | :--- |
| [platform_unified_secrets](./platform_unified_secrets/README.md) | Infisical Cloud | OpenTofu (Infisical provider) + GitHub Actions OIDC | [Spec 01](./platform_unified_secrets/specs/01_central_secrets_infisical.md) | **USP (Unified Secrets Platform):** central secret store for `x-ruiz` automation. Reusable workflows log in with GitHub's OIDC token, so caller repositories hold zero secrets. The first consumer is the SDD PR reviewer. |

## Graduated Projects

| Project | Standalone Repository | Graduated | Notes |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

## Graduation Convention

Each project directory is strictly self-contained (zero cross-project relative imports) so it can be extracted into a dedicated repository via `git subtree split` alongside its path-scoped workflows in `.github/workflows/`. Use the `graduate-playground-project` skill when a project is ready.

## Changelog

| Date | Change | Scope / Details |
| :--- | :--- | :--- |
| `2026-11-29` | **Create playground** | New Information Security incubator. Added `platform_unified_secrets` (backed by Infisical) with its Spec 01 draft, moved from `x-ruiz/playground-ai-engineering` PR #17 (formerly `sdd-pr-reviewer` Spec 03). |
