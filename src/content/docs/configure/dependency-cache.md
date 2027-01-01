---
title: "Dependency cache"
description: "Keep the packages that a job downloads, for the next jobs of the same repository."
sidebar:
  order: 8
---
This procedure lets the jobs of one repository keep the packages that they
download. Without it, each job downloads all its packages again. The cache is
off by default. From 2.6.0.

## Before you start

- [Add the repository](/configure/bindings/).
- Make sure that `WORKSPACE_DIR` is a volume. The cache is in this directory, and without a volume, a new container starts with an empty one.

:::caution
All the branches of a repository use the same cache. A person who can push a
branch can change the files that a later job finds in it. Turn on the cache only
if you trust all the people who can push to the repository.
:::

## Procedure

1. Open **Repos**, click the repository, and click **Edit**.
2. Set **Dependency cache**.
3. Click **Save binding**.

With the API, set `cache` to `true` in the
[binding fields](/reference/configuration/#binding-fields).

## Result

These tools use the cache, and you do not change the pipeline:

| Tool | What it keeps |
|---|---|
| npm, Yarn 1, pip | Downloaded packages |
| Go | Downloaded modules, build results and test results |
| A tool that reads `XDG_CACHE_HOME` | The files that it writes there |

For other tools, `CI_CACHE_DIR` gives the directory. Example for pnpm:

```yaml
runtime: node:24
install: corepack enable && pnpm install --frozen-lockfile --store-dir "$CI_CACHE_DIR/pnpm"
test: pnpm test
```

Two jobs of the repository can use the directory at the same time. Write to it
only with a tool that can do that.

A [fork pull request](/configure/fork-pull-requests/) does not read the cache
and does not write to it. The reason is in
[ADR 008](/reference/decisions/008-dependency-cache/).

## Size

When no other job uses the cache, the server measures it at the end of a job. If the cache is larger than
`repo_cache_mb`, the server deletes all of it, and the job log tells you. The
next job then starts with an empty cache. Change the limit in
**Settings → Runner**.

## Clear the cache

On the page of the repository, click **Clear** next to **Dependency cache**. If
a job uses the cache, the server deletes it when that job ends.

The server also deletes the cache when you remove the binding. If you turn off
the cache, the server deletes the files in the next hour.
