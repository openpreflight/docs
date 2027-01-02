---
title: "ADR 008: One dependency cache for each repository"
description: "Decision: an optional directory that the jobs of one repository share. Fork jobs do not read it or write to it."
sidebar:
  order: 8
---
- Status: accepted
- Date: 2027-01-01

## Context

Until 2.6, the server kept nothing between jobs.
[ADR 005](/reference/decisions/005-check-suite-gating/) recorded this as a part of
the shape of the tool. The cost is real. A download of all packages is
frequently the longest step, and on one host the other jobs wait for it.

A cache also has a cost. It is state that one job leaves for the next. Thus a job
can pass or fail because of a different commit.

## Decision

- The cache is off by default, and the operator turns it on for each binding.
- It is one directory for each binding, in `WORKSPACE_DIR`. The server points the
  package managers at it with environment variables. There is no `cache:` key,
  no cache key and no upload step.
- A fork job gets no cache, not to read and not to write. If it could write,
  its files could run in the next trusted job.
- The server keeps downloads, not `node_modules` or other installed trees.
  Package managers verify a download against the lockfile. They do not verify an
  installed tree.
- If a cache is larger than its limit, the server deletes all of it. To delete a
  part, the server must know the format of each package manager.

## Consequences

- All the branches of a repository share the cache. A person with push access can
  change the files that a job on the main branch reads. That person can also read
  the [secrets](/configure/secrets/), thus the cache adds no new trust boundary.
- There are no artifacts. This decision does not change that. A cache can be
  empty at all times, and a job must pass without it.
- A Go job can show `(cached)` for a test that an earlier job ran. This is the
  usual behaviour of `go test`. Use `-count=1` to prevent it.

## When to revisit

If operators ask for a cache for each branch, or for more than one host, this
directory is not sufficient. That is a cache service, and it is out of scope.
