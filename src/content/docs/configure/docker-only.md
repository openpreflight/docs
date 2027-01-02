---
title: "Docker for all jobs"
description: "Keep all jobs off the server. A job with no runtime gets the default Docker image, and no job runs as a process on the server."
sidebar:
  order: 7
---
This procedure puts each job in a Docker container. Without it, a job with no
`runtime:` runs as a process on the server. From 2.6.0.

Do this procedure on each server that has a Docker engine.

## Why to do this

A process on the server runs as the user of the server. The code of the job,
or a package that it installs, can then do these things:

- Read `ci.db` and the files in the workspaces of other jobs.
- Use the Docker engine, if its socket is mounted. Access to the engine gives
  control of the host.

A container gets only the checkout, and the cache of the repository if it is
on. Refer to
[Executors and the trust boundary](/reference/security-model/#executors-and-the-trust-boundary).

## Before you start

- Make sure that the server can connect to a Docker engine. Refer to
  [Docker engine access](/deploy/deployment/#docker-engine-access).
- Select a default image that can run the repositories with no `runtime:`. For
  Node.js projects, use `node:24`.

## Procedure

1. Open **Settings → Runner**.
2. In **Default Docker runtime**, type the image.
3. Set **Run every job in Docker** to on.
4. Click **Save changes**.

With the API, send `PATCH /api/v1/settings` with `docker_only` set to `true`
and `default_runtime` set to the image.

The server refuses the change in these conditions:

| Condition | Message |
|---|---|
| `default_runtime` is empty | `default_runtime is required to run every job in Docker` |
| The server cannot connect to a Docker engine | `running every job in Docker requires a working Docker engine` |

## Result

The change applies to each job that starts after it. A job in progress does
not change.

- A job with a `runtime:` key uses that image, as before.
- A job with no `runtime:` uses `default_runtime`. On the
  [run page](/use/runs/), the origin of `runtime` is then
  `settings (default_runtime, because docker_only is on)`.
- If the server cannot connect to the engine, the job fails. It does not run on
  the server.

To examine the image for a commit before a job runs, use the
[dry run](/configure/dry-run/). If a repository is not a Node.js project, set
`runtime:` in its [pipeline file](/configure/pipelines/).
