---
title: "ADR 007: Manual runs take a branch only"
description: "Decision: a person can run the newest commit of a branch without a push. The server does not accept a SHA, a tag or a pull request ref."
sidebar:
  order: 7
---
- Status: accepted
- Date: 2027-01-01

## Context

[ADR 005](/reference/decisions/005-check-suite-gating/) starts a job from a check
suite only. It asks for a new decision before a trigger without a suite, because
such a trigger can have no commit status to write to.

Operators want such a trigger. After you add a repository or change a binding,
the only way to get a first result is a push. An empty commit for this purpose
is noise in the history.

## Decision

`POST /api/v1/bindings/{id}/run` queues a job for the newest commit of a branch.
**Run now** on the repository page does the same.

- The input is a branch, or nothing for the default branch. The server asks
  GitHub for the branch by name and refuses all other refs.
- The job gets a Check Run, as all jobs do. GitHub adds it to the check suite of
  the App for that commit, and makes the suite if it is not there. Thus there is
  always a commit status to write to, which was the concern in ADR 005.
- The branch list and the path filter of the binding do not apply. They tell the
  server which pushes to answer. A person asked for this job by name.
- The limit of one live job for each commit applies. If the commit has one, the
  answer is `already queued` with that job. This is different from **Re-run**,
  which supersedes the live job. A second click must not cancel the first.
- An older job on the same branch is superseded, as it is after a push.

## Why a branch only

GitHub keeps the objects of a repository and its forks together. The API of the
parent repository returns a commit that exists only in a fork. It also resolves
`refs/pull/N/head`.

Thus a route that accepts a SHA can run a commit from a fork as trusted code.
That code gets the secrets of the repository, and can run as a process on the
server host.
[ADR 004](/reference/decisions/004-docker-executor/) prevents exactly that. Only a person with push access can move a branch.

## Consequences

- The [dry run](/configure/dry-run/) accepts a SHA, because it runs no code from
  the commit. The two routes stay different on purpose.
- A person who wants a job for an older commit must push a branch to it.
- A schedule (cron) is not a part of this decision. It can use the same route
  with an [API token](/configure/api-tokens/), from a scheduler that exists.
