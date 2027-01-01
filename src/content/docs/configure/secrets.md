---
title: "Secrets"
description: "Give the jobs of a repository a token or a password as an environment variable, without a value in the repository."
sidebar:
  order: 7
---
This procedure gives a secret, for example a registry token, to the jobs of one
repository. Each secret is an environment variable in all the steps. From 2.6.0.

## Before you start

- [Add the repository](/configure/bindings/).

:::caution
A person who can push a branch can write a pipeline that sends the secret to a
different server. Give a secret to a repository only if you trust all the people
who can push to it.
:::

## Procedure

1. Open **Repos**, and click the repository.
2. In **Secrets**, click **Add a secret**.
3. Type the **Name**, for example `NPM_TOKEN`.
4. Type the **Value**.
5. Click **Save secret**.

To replace a value, save the same name again. To delete a secret, click
**Remove**. For the API routes, refer to [Bindings](/reference/api/#bindings).

## Result

The next job of the repository gets the secret. A pipeline reads it as an
ordinary environment variable:

```yaml
install: npm config set //registry.npmjs.org/:_authToken "$NPM_TOKEN" && npm ci
test: npm test
```

- The server encrypts the value in the database. No page and no API route gives it back.
- The log and the Check Run show `***` in place of the value.
- A [fork pull request](/configure/fork-pull-requests/) does not get the secrets.

The server finds a value in the log only if the step prints it without a
change. It cannot find a value that the step encoded, for example with Base64.

## Names and values

- A name contains letters, digits and underscores, and does not start with a digit.
- The server refuses a name that it sets itself, for example `PATH`, `HOME` or `GITHUB_SHA`.
- The maximum size of a value is 64 KiB.
- The server does not hide a value that is shorter than four characters, to keep the log readable.
