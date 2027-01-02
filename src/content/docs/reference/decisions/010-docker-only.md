---
title: "ADR 010: A setting that runs all jobs in Docker"
description: "Decision: docker_only gives each job a container and never uses the process executor. It is off until an operator turns it on."
sidebar:
  order: 10
---
- Status: accepted
- Date: 2027-01-01

## Context

[ADR 004](/reference/decisions/004-docker-executor/) keeps the process executor
for a job with no `runtime:`. The reason was that the operator trusts the code
in the repository.

That trust does not include the packages that a job installs. A dependency
update can bring code that no person read. As a process, that code runs as the
user of the server, and can read `ci.db` and use a mounted engine socket.

## Decision

- `docker_only` is one setting for the server. With it, a job with no `runtime:`
  uses `default_runtime`.
- If there is no image or no engine, the job fails. There is no fallback to the
  process executor.
- You can save `true` only with `default_runtime` and a reachable engine. While
  it is on, you cannot clear `default_runtime`.
- It is off by default. A default of on causes each job to fail on an install that
  has no Docker engine.

## Consequences

- An install with `docker_only` off keeps the risk. The **Runner** settings
  page shows a warning.
- There is one default image for all repositories. A repository that is not a
  match for it must set `runtime:`.
- The server continues to run `git` for the clone on the host.

## When to revisit

A major release can change the default to on.
