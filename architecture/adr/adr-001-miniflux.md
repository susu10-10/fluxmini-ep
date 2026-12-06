# ADR-001: Select Miniflux and PostgreSQL for the Application


**Status:** Accepted
**Date:** 2026-12-06

## Context

We want a simple application that can mirror the functionality of a more complex application in a production cloud environment, with little overhead and our lean compute resources. Most importantly we need to ensure that the PostgreSQL backup and restore is successful and verfied with no data loss. 

## Options

- Linkding: A simple bookmarking application, easy to use and maintain, but it requires mounting a local volume for data persistence, which can be a challenge in a containerized environment when they restart. whcih can cause issues with data loss during restarts or scaling, and require additional external, shared storage.
- Miniflux: A Lightweight RSS feed reader, it stores all user data in the database, noting is stored locally, uses Go which is a fast and efficient language, and it is designed to run in ephemeral containers.
- Umami: it is a web analytics application but it has a larger image and startup, and designed mainly for high-traffic scenarios (where it receive high incoming traffic). like write heavy workloads. and it is not suitable for what we are trying to build, as this would require quite a number of active user testing it.
- a simple demo app: A basic web application, but lacking the features of a full-featured application, making it difficult to prove a production readiness.

## Decision

we will use Miniflux as the application which is backed by PostgreSQL for persistent storage in this deployment. Miniflux is best suited for our goal as it is lightweight, written in Go, and completely stateless, and does not store any user data or sessions locally, which makes it ideal for ephemeral containers.

## Consequences

Low overhead and easy to maintain. It is lightweight, and disposable, as it allows containers to start, restart and scale without any issues, such as data loss. Although it is heavily dependent on postgres (there is no SQLite support), and one must implement proper database management, networking and backup which aligns with our goal of running a production workload.
whilst lightweight, you must run the web part and the feed scheduler separately. If you scale the web pods while each one also runs the scheduler, every feed gets polled several times. You'll build exactly this split on Tuesday.
