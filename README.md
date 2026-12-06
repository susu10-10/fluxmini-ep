# Multi-Cloud GitOps Platform (Miniflux + PostgreSQL)

## What This Is

This project is a security team’s CVE and advisory feed reader built on Miniflux and PostgreSQL. It runs across both AWS and Azure using one shared deployment, GitOps, and supply-chain security standard (see [Project Charter](docs/charter.md) and [Architecture Decision Records](architecture/adr/)).

## Architecture

> **Placeholder:** Architecture diagram and component breakdown will be added here once the core deployment manifests and multi-cloud overlays are finalized.


## Architecture Decision Records (ADRs)

Every major technical choice in this project is documented in `architecture/adr/`:

| ADR | Title | Status | Summary |
| :--- | :--- | :--- | :--- |
| **[ADR-001](architecture/adr/001-select-miniflux-postgres.md)** | Select Miniflux and PostgreSQL for the Application | Accepted | Chose a lightweight, stateless Go app + strict PostgreSQL backend over Linkding and Umami. |
| **[ADR-002](architecture/adr/002-shared-multi-cloud-standard.md)** | Use One Shared Standard Across Two Cloud Environments | Accepted | Enforced a single portable deployment standard across both clouds to simplify operations. |
| **[ADR-003](architecture/adr/003-deploy-locally-first.md)** | Deploy Locally First Before Any Cloud Environment | Accepted | Validated app and DB wiring locally to cut troubleshooting time and cloud costs. |
| **[ADR-004](architecture/adr/004-gitops-with-argo-cd.md)** | GitOps Delivery with Argo CD | Proposed | Adopted pull-based GitOps (`dev → staging → prod`) with approval gates for production. |
| **[ADR-005](architecture/adr/005-supply-chain-security.md)** | Supply Chain Security with Betterleaks, Cosign, and Kyverno | Proposed | Added pre-commit/CI secret scanning, keyless OIDC image signing, and admission verification. |

---

## Local-First Quickstart

[Placeholder: Quickstart instructions for setting up the local development environment]


## Evidence Index

> **Placeholder:** Links to verification logs, admission policy test outputs, signed image digests, backup/restore proofs, and deployment screenshots will be indexed here as each gate is completed.

## What Is Not Built

Scope boundaries, deferred features, and items intentionally excluded from this build are documented in **[Project Charter](docs/charter.md)**
