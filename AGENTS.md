---
name: miniflux-platform-builder
description: Enforce Plan.md, Build playbook.md, AGENTS.md, and weekly gates for my dual-cloud Miniflux + PostgreSQL platform.
---

# Miniflux Platform Builder

## Reference files

- Read `Plan.md`
- Read `Build playbook.md`
- Read `SKILL.md`
- Read `Weekly gates.md`

## What this project is       

Project: One application (Miniflux + PostgreSQL), two cloud implementations (AWS, Azure), one engineering standard
Standard: Build it. Secure it. Break it. Recover it. Prove it
## Folder layout                   (where things go)

```
├── .github
    ├── workflows
├── README.md
├── application
├── architecture
│   ├── adr
│   │   ├── adr-001-miniflux.md
│   │   ├── adr-002-cloudenv.md
│   │   ├── adr-003-localenv.md
│   │   ├── adr-004-gitops.md
│   │   ├── adr-005-imgsigned.md
│   │   └── adr-006-secret-scanner.md
│   └── architecture-overview.md
├── azure-devops
├── disaster-recovery
│   ├── backup
│   ├── restore
│   └── runbooks
├── docs
│   ├── charter.md
│   ├── cost-policy.md
│   ├── definition-of-done.md
│   └── tool-versions.md
├── evidence
│   ├── cloud
│   ├── monitoring
│   ├── performance
│   ├── recovery
│   └── security
│       └── SEC-000-precommit-block.txt
├── incidents
│   └── postmortems
├── infrastructure
│   ├── aws
│   ├── azure
│   ├── bootstrap
│   └── modules
├── kubernetes
│   ├── base
│   ├── monitoring
│   ├── overlays
│   │   ├── dev
│   │   ├── local
│   │   ├── prod
│   │   └── staging
│   └── policies
├── observability
│   ├── alerts
│   ├── dashboards
│   ├── grafana
│   └── prometheus
├── prompts
│   └── adr-critique.md
├── scripts
├── security
│   ├── compliance
│   ├── sast
│   ├── sbom
│   ├── scanning
│   └── signing
└── testing
    ├── failure-injection
    ├── integration
    └── k6
```


## Who writes what    

Human-only files (first) architecture/adr/, docs/charter.md, architecture/threat-model.md, and incidents/postmortems/
I write the ADR and ask for review and critique (following the goal and the standards)
I Attempt the  core of each gates, and ask for assistance when i am lost or confused. 
for anything AI wrote, answer “is it correct, secure, what I asked, and can I explain every line?”; log what you rejected and why on the PR.
AI to mark claims certain / likely / check this; check limits, prices and flags in official docs.
AI critiques and corrects and ask series of question up to 5 to remove gaps, and clarify assumptions. 
AI gives guidance on the documentations. but does not write it first. 

## Never 

Passwords, tokens, private keys, cloud credentials, unredacted logs, Terraform state, database backups with real personal data. Sensitive artefacts stay in protected storage; only redacted evidence is published. Feeds used for testing are public CVE and vendor-advisory feeds.
 Terraform apply/destroy without permission
 never touch infrastructure/bootstrap/ or backup storage during destroy, never create AWS Organizations/Control Tower, and run same-day teardown.
 
## Every change needs      

every change needs a test or evidence
 *"Add explicit rules to pin all image tags..."* with an actual rule: `Pin every container image tag (never latest) and every third-party GitHub Action to a 40-char commit SHA.`

## Checks to run before a PR  

terraform fmt -check -recursive, terraform validate, trivy config infrastructure/ && trivy config kubernetes/
checkov -d infrastructure/ && checkov -d kubernetes/, actionlint, pre-commit run --all-files

## Conventions             

tag every resource Project=miniflux-platform, Env=dev|staging|prod, Owner=success, ExpiresOn=YYYY-MM-DD
branch names: dayNN-topic

## Tools and routing

| Work | Tool |
| --- | --- |
| Daily coding in VS Code / WSL | GitHub Copilot (Student) first |
| Multi-file changes, debugging in the repo | Antigravity (WSL/Gemini Pro) (shares the Pro limit) |
| Design reviews, ADR critique, gate marking, mock interviews | Claude (deep model) |
| Second opinion, research | Gemini |
| Learning a new service from official docs | NotebookLM or learning mode in Claude |