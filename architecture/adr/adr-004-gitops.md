# ADR-004: GitOps with Argo CD

**Status:** Proposed
**Date:** 2026-12-06

## Context

We need a reliable, and auditable way for our new application changes and manifest updates to safely reach our clusters in various environments (dev → staging → prod). 
Giving external CI credentials to deploy changes into our cluster, poses as a security risk. and might lead to unauthorized access or data breaches and configuration drift.


## Options

- Pull-based GitOps: ArgoCD is an in-cluster controller that continuously watches our git repository and automatically applies changes to the cluster, by ensuring the desired state is always in sync with the git repository.
- Push-based approach: The CI/CD pipeline authenticates directly to each cluster and pushes changes on every build.

## Decision

We will adopt the pull-based GitOps workflow with ArgoCD. ArgoCD runs inside the cluster and watches git and pulls changes in. The changes are then applied automatically to the cluster, and the pipeline never holds the cluster key or secrets. and the cluster is never directly modified by the pipeline.

## Consequences

Cluster credentials stay inside the cluster or a dedicated vault, which reduceds any attack surface or sensitive information getting exposed. 
Changes promoted through the GitOps process are automatically synced through dev/staging (automatically) and production environment (manual approval needed, using a two step process and an optional guardrails of rejecting outside of the approved maintenance hours) via the GitOps workflow.
Creating an additional cluster component for argocd, and sensitive values/secrets cannot be stored in plain text and as such needs a safe vaults for storage and retrieval