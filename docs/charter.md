# Project Charter

## Problem Statement

If given a production environment on Monday, could you design it, secure it, operate it, detect failures, recover it, explain your decisions and guide other engineers without a senior supervising every decision? This project proves end-to-end production readiness by building, hardening, and operating a real stateful workload across two clouds to one shared standard.

## Users

* **Primary End Users (Security Team):** This is for Security analysts and engineers that will consume aggregated CVE and security advisory feeds through Miniflux.
* **System Operator (Me):** Responsible for provisioning infrastructure, enforcing supply-chain and runtime security, operating GitOps delivery, and executing backup/restore drills.

## Scope

### In Scope

* Deploying **Miniflux (stateless Go app) + PostgreSQL (stateful database)** across **AWS (EKS + RDS)** and **Azure (AKS + Azure Database for PostgreSQL)** using one shared operational standard.
* Local-first validation on `kind` before cloud deployment rollout.
* Pull-based GitOps delivery with **Argo CD** (`dev → staging → prod` with PR approval gates).
* End-to-end supply-chain and runtime security (**Betterleaks, Trivy, Checkov, SBOM, Cosign keyless signing, Kyverno admission policies, NetworkPolicies, and Falco**).
* Automated database backups and verified disaster recovery drills.

### Out of Scope **What we will not build**

| Scope | Decision |
| --- | --- |
| Custom application, custom operator, custom monitoring | No |
| Multi-region active-active | Document the strategy only |
| Service mesh, full SIEM | Defer |
| Azure Firewall always on, Azure Managed Grafana | Firewall only during a gate; self-hosted Grafana |
| Distributed tracing, WAF | Stretch only (Miniflux has no built-in tracing) |

1. **Custom application feature development:** We are deploying and operating upstream Miniflux as-is, not modifying its Go source code or UI.
2. **Active-active multi-region traffic routing:** Both clouds run to one shared standard, without complex cross-cloud DNS load balancing or active-active database replication.
3. **Managed enterprise SIEM / SOAR integrations:** Telemetry and runtime alerts stay scoped to core cluster observability and Falco without building full SOC automation pipelines.
4. **Custom identity provider setup:** We use existing cloud-native workload identities (AWS EKS Pod Identity and Azure Entra Workload Identity) rather than self-hosting Keycloak/Dex.
5. **High-availability multi-AZ production sizing:** Clusters and databases run on lean, cost-capped instance tiers suitable for budget limits rather than full multi-AZ enterprise scale.

## Success Criteria

### Three mandatory gates (no score counts without them)

1. The application actually works on both clouds.
2. Security enforcement actually blocks at least one prohibited deployment, with evidence.
3. A PostgreSQL restore actually succeeds, with data verified.

Acceptance tracker: 61 items

Tick an item only when the implementation, the test result and the reasoning can all be shown. A config file alone is not a tick. Dates are due dates.

### 01. Architecture and design (6)

- [ ] AWS architecture diagram (draft 19 Dec, final 2 Jan)
- [ ] Azure architecture diagram (draft 26 Dec, final 2 Jan)
- [ ] Threat model and attack-surface analysis (draft 10 Dec, final 28 Dec)
- [ ] At least 8 ADRs (5 by 5 Dec, 8+ by 2 Jan)
- [ ] Failure-mode and dependency analysis (31 Dec)
- [ ] Network and trust-boundary diagrams (2 Jan)

### 02. Infrastructure as Code (7)

- [ ] Reusable Terraform modules (19 Dec)
- [ ] Separate dev, staging and prod environments (19 Dec)
- [ ] Remote state and state locking (14 Dec AWS, 21 Dec Azure)
- [ ] Secrets-free Terraform (18 Dec)
- [ ] Terraform plan review and approval in CI (19 Dec)
- [ ] Drift detection (19 Dec)
- [ ] Policy-as-code enforcement (11 Dec)

### 03. Kubernetes engineering (8)

- [ ] Production-conscious EKS deployment (19 Dec)
- [ ] Production-conscious AKS deployment (26 Dec)
- [ ] Namespace and RBAC isolation (10 Dec)
- [ ] Network policies (10 Dec)
- [ ] Pod security restrictions (10 Dec)
- [ ] Resource requests and limits (10 Dec)
- [ ] Probes and disruption budgets (10 Dec)
- [ ] Secure secrets integration (18 Dec AWS, 23 Dec Azure)

### 04. DevSecOps pipeline (10)

- [ ] GitHub Actions CI/CD (11 Dec)
- [ ] OIDC authentication for both clouds (14 Dec AWS, 21 Dec Azure)
- [ ] Secret scanning (11 Dec)
- [ ] SAST and dependency scanning (11 Dec)
- [ ] Terraform security scanning (11 Dec)
- [ ] Container vulnerability scanning (11 Dec)
- [ ] SBOM generation (11 Dec)
- [ ] Image signing and verification (17 Dec)
- [ ] Admission policy enforcement (17 Dec)
- [ ] Controlled release and rollback (30 Dec)

### 05. Observability and reliability (8)

- [ ] Prometheus and Grafana dashboards (12 Dec)
- [ ] Application and infrastructure metrics (12 Dec)
- [ ] Centralised logs (12 Dec)
- [ ] Distributed tracing (stretch)
- [ ] Defined SLIs and SLOs (draft 12 Dec, measured 29 Dec)
- [ ] Alerting and error-budget policy (29 Dec)
- [ ] k6 baseline and stress tests (29 Dec)
- [ ] HPA scaling evidence (29 Dec)

### 06. Database and disaster recovery (8)

- [ ] PostgreSQL persistent storage (8 Dec)
- [ ] Automated backups (18 Dec)
- [ ] Independent backup storage (9 Dec local, 18 Dec cloud)
- [ ] Point-in-time recovery where supported (30 Dec)
- [ ] Database restore demonstration (9 Dec local, 30 Dec cloud)
- [ ] Measured RTO and RPO (30 Dec)
- [ ] Data integrity verification (30 Dec)
- [ ] Documented recovery runbook (30 Dec)

### 07. Enterprise operations (8)

- [ ] Incident response runbooks (31 Dec)
- [ ] At least 3 controlled incident simulations (30 Dec)
- [ ] Post-incident reports (31 Dec)
- [ ] Cost analysis for both clouds (26 Dec)
- [ ] Compliance control mapping (31 Dec)
- [ ] Access review and offboarding procedure (31 Dec)
- [ ] Vulnerability remediation policy (31 Dec)
- [ ] Operational handover documentation (2 Jan)

### 08. Technical leadership (6)

- [ ] Engineering standards document (2 Jan)
- [ ] Pull request review examples (built throughout, collected 2 Jan)
- [ ] Security exception process (2 Jan)
- [ ] Architecture review presentation (2 Jan)
- [ ] Technical onboarding guide (2 Jan)
- [ ] Operational ownership and escalation matrix (2 Jan)


## Constraints

* **Timeline:** 5 December 2026 – 10 January 2027 (5 weeks).
* **Compute:** Single laptop with **8 GB RAM allocated to WSL2**.
* **Team Size:** Solo engineer executing design, IaC, security, operations, and documentation.
* **Budget:** Strict cloud spend caps across AWS and Azure credits/free tiers.

## Timeline

* **Start Date:** 5 December 2026
* **Target Completion:** 10 January 2027
* **Execution Order:** Local validation (`kind`) → Cloud 1 completed end-to-end → Cloud 2 replicated to the same standard → Final evidence and recovery verification.

## Top 5 Risks & Mitigations

| # | Risk | Mitigation |
| :--- | :--- | :--- |
| **1** | **Laptop memory exhaustion (8 GB WSL2 cap)** causing `kind` or container builds to OOM-crash. | Pin WSL2 resource limits in `.wslconfig`, run a lean single-node `kind` cluster, and tear down unused containers between test runs. |
| **2** | **Cloud cost overrun** from leaving EKS/AKS clusters or managed Postgres instances running idle. | Set hard billing alerts and budget caps on both AWS and Azure, use minimal node sizes, and destroy cloud stacks cleanly after gate verification. |
| **3** | **Tools incompatible with WSL2 kernels (e.g., Falco)** blocking local progress. | Do not spend days debugging custom WSL2 kernels—validate Falco directly on managed cloud nodes (EKS/AKS) during cloud deployment. |
| **4** | **AWS credit/deadline pressure** squeezing testing and recovery drills at the end of the timeline. | Build a minimum one-week schedule buffer before 10 January and complete Cloud 1 end-to-end before provisioning Cloud 2. |
| **5** | **Multi-cloud configuration drift** from maintaining two sets of Terraform modules. | 

