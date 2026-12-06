# ADR-006: Secret Scanner with Betterleaks

**Status:** Accepted
**Date:** 2026-12-06

## Context

We want to protect our software supply chain from leaked credentials and also need to prevent secrets from entering Git history.


## Options

- gitleaks: predessor of betterleaks, it is the preferred and mostly used, but it no longer maintained
- Betterleaks: is it the successor to gitleaks, and it actively maintained with better performance and features.


## Decision

We will use Betterleaks, to scan our repositories for exposed credentials.


## Consequences


By implementing Betterleak, using a shift-left approach, it can catch secrets early in the development process, before any code even reaches the image build.
