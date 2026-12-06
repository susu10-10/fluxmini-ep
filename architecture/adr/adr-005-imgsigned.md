# ADR-005: Supply Chain Security with Betterleaks, Cosign, and Kyverno

**Status:** Proposed
**Date:** 2026-12-06

## Context

We want to protect our software supply chain from leaked credentials and tampered container images, we also need an automated guardrails that is enforce from the start of the development process through to the cluster admission gate. we also need to prevent secrets from entering Git history, prove our images are from a trusted source CI build without managing static provisioning of the keys.


## Options

- Static key-pair signing (Cosign): it is simple to setup but it requires securely storing, rotating and protecting a long-lived private key.
- Keyless signing (Cosign + OIDC) with Kyverno: Using short-lived OpenID Connect Identity token from GitHub Actions to sign images via Sigstore, without storing long-lived keys, and paired with kyverno for policy enforcement before any deployment run on the pods.


## Decision

We will implelment keyless signing with Cosign and OIDC, and use Kyverno for policy enforcement. We will also scan our repositories for exposed credentials using Betterleaks, sign all container images with Cosign, and verify them with Kyverno before deployment.


## Consequences

Kyverno will reject the pod at admission in Enforce mode, which prevents untrusted or any tampered images from running, which removes the overhead in managing and maintaining the security of the container images.

No long-lived signing keys to rotate and manage. when using OIDC + Fulcio/Rekor

By implementing Betterleak, using a shift-left approach, it can catch secrets early in the development process, before any code even reaches the image build.

Upstream third-party images (such as official PostgreSQL or Miniflux images) must either be mirrored and signed under our pipeline or explicitly handled in Kyverno policy rules so valid infrastructure components are not blocked.