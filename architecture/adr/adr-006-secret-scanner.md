# ADR-006: Secret Scanning with Betterleaks and GitHub Push Protection

**Status:** Accepted
**Date:** 2026-12-06

## Context

This repository is public and we want to protect our software supply chain from leaked credentials and also need to prevent secrets from entering Git history. we need an automated secret detection, that run locally before commits leaves a laptop and as a required security check in our Pull Requests.


## Options

- Gitleaks: its README stated that "it is feature complete and future releases will only be security updates", so new detection rules and features are no longer added.
- Betterleaks (paired with GitHub Push Protection): This is the actively maintained, MIT-licensed successor that is built by the original Gitleaks author, offering improved false-positive filtering (CEL rules) and ongoing rule updates, layered alongside GitHub Push Protection.
- TruffleHog: is a more modern and flexible secret scanner that can detect secrets in a wider range of file types and formats, and it carries a more comprehensive set of detection rules for a simple pre-commit checks.
- GitHub Push Protection only: This is a GitHub feature that prevents secrets from being pushed to the repository, but it only runs at push times rather than catching custom secrets locally before commit.


## Decision

We will use Betterleaks as our primary secret scanner that runs both as a local pre-commit hook and as a required CI status check on every Pull Request—alongside GitHub Push Protection enabled in repository settings.

## Consequences

- By implementing Betterleak, using a shift-left approach, it can catch secrets early in the development process, before any code even reaches the image build.
- The combination of a local pre-commit checks and CI status checks ensures that secrets are caught at multiple stages of the development lifecycle.