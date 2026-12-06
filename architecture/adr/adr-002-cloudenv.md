# ADR-002: Use One Shared Standard on two Cloud Environments

**Status:** Accepted
**Date:** 2026-12-06

## Context

We want to deploy and operate our application across two different cloud enviroments (AWS and Azure). without a common standard, we would face challenges in maintaining consistency and managing the applications effectively, as each environment will drift towards their own cloud-specific patterns.

## Options

- cloud-native per environment: Each environment will be optimized for its specific cloud provider, this can allow one to have vendor-specific features and capabilities, but might increase the operational overhead, and create configuration drift.
- One shared standards across both clouds: This approach will ensure that both environments are defined using a single, portable deployment and configuration standard (e.g., Kubernetes manifests, Terraform configurations) applied consistently.

## Decision

We will use one shared standard across both cloud environments to ensure consistency and simplify management.

## Consequences

Consistent operations across both cloud environments, such as the deployment, secrets injections, and troubleshooting.
We lose vendor-specific features due the choice for a shared standard.
