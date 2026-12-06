# ADR-001: Select Miniflux and PostgreSQL for the Application


**Status:** Accepted
**Date:** 2026-12-06

## Context

We want a simple application that can mirror the functionality of a more complex application in a production cloud environment, with little overhead and our lean compute resources.

## Options

- Linkding: A simple bookmarking application, easy to use and maintain, but it requires mounting a local volume for data persistence, which can be a challenge in a containerized environment e.g., horizontal scaling.
- Miniflux: A simple RSS reader, fully stateless, uses Go which is a fast and efficient language, and it is designed to run in ephemeral containers.
- Umami: it is a simple application but it has a larger image and startup, and designed mainly for high-traffic scenarios. like write heavy workloads.

## Decision

we will use Miniflux as the application which is backed by PostgreSQL for persistent storage in this deployment. Miniflux is best suited for our goal as it is lightweight, written in Go, and completely stateless, and does not store any user data or sessions locally, which makes it ideal for ephemeral containers.

## Consequences

Low overhead and easy to maintain. It is lightweight, and disposable, as it allows containers to start, restart and scale without any issues, such as data loss. Although it is heavily dependent on postgres (there is no SQLite support), and one must implement proper database management, networking and backup which aligns with our goal of running a production workload.

