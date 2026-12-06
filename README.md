# Multi-Cloud GitOps Platform (Miniflux + PostgreSQL)


## Architecture Decision Records (ADRs)

Every major technical choice in this project is documented in `docs/adr/`:

| ADR | Title | Status | Summary |
| :--- | :--- | :--- | :--- |
| **[ADR-001](docs/adr/001-select-miniflux-postgres.md)** | Select Miniflux and PostgreSQL for the Application | Accepted | Chose a lightweight, stateless Go app + strict PostgreSQL backend over Linkding and Umami. |
| **[ADR-002](docs/adr/002-shared-multi-cloud-standard.md)** | Use One Shared Standard Across Two Cloud Environments | Accepted | Enforced a single portable deployment standard across both clouds to simplify operations. |
| **[ADR-003](docs/adr/003-deploy-locally-first.md)** | Deploy Locally First Before Any Cloud Environment | Accepted | Validated app and DB wiring locally to cut troubleshooting time and cloud costs. |
| **[ADR-004](docs/adr/004-gitops-with-argo-cd.md)** | GitOps Delivery with Argo CD | Proposed | Adopted pull-based GitOps (`dev → staging → prod`) with approval gates for production. |
| **[ADR-005](docs/adr/005-supply-chain-security.md)** | Supply Chain Security with Betterleaks, Cosign, and Kyverno | Proposed | Added pre-commit/CI secret scanning, keyless OIDC image signing, and admission verification. |

---

## Local-First Quickstart

Before promoting changes to any cloud environment ([ADR-003](docs/adr/003-deploy-locally-first.md)), verify the stack locally:

1. **Run secret scanning with Betterleaks:**
   ```bash
   betterleaks detect --source .
   ```
2. **Start the local environment** (e.g., via Docker Compose or local Kubernetes such as `kind` / `k3d`):
   ```bash
   # Example: spin up local stack and run DB migrations
   docker compose up -d
   ```
3. **Verify health & persistence:**
   * Confirm Miniflux boots cleanly, connects to PostgreSQL, and runs migrations (`RUN_MIGRATIONS=1`).
   * Restart the Miniflux container and verify user accounts and feeds persist in PostgreSQL.

---

## Environment Promotion & Security Flow

1. **Code & Secret Check:** Commits are scanned with **Betterleaks** to catch accidental credentials early.
2. **Build & Keyless Sign:** CI builds container artifacts and signs them via **Cosign** using short-lived OIDC identities—no long-lived private signing keys stored in CI.
3. **GitOps Sync (`dev → staging → prod`):** **Argo CD** watches the Git repository and reconciles changes into both cloud clusters without external CI holding cluster credentials. Production changes require PR approval before syncing.
4. **Admission Enforcement:** **Kyverno** intercepts pod creation requests in the cluster and rejects any image that fails signature verification.
