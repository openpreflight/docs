---
title: "ADR 009: API tokens that cannot extend their own access"
description: "Decision: revocable API tokens, read-only by default, that cannot make tokens or change the password."
sidebar:
  order: 9
---
- Status: accepted
- Date: 2027-01-01

## Context

[ADR 002](/reference/decisions/002-authentication/) had one credential for a
script: a session token. It expires after 24 hours without a request and after 7
days at all times. A script must thus hold the admin password to sign in again.
That is a worse secret to keep in a script than a token.

## Decision

- A token is 32 random bytes with the prefix `opf_`. The prefix lets a secret
  scanner find it. SQLite stores its SHA-256 only, as for a session.
- A token is read-only unless the operator selects full access. The default
  expiry is 90 days. The operator can select no expiry.
- There are two levels of access, and no scopes for each route or repository.
  [ADR 011](/reference/decisions/011-mcp/) adds a third level.
  One admin has one server, and a scope list is a role system.
- No token can make or list tokens, or change the password. If a token could, a
  person who stole it could keep access after the operator revokes it.
- A password change revokes all tokens. ADR 002 makes a password change the way
  to remove all access. A person with a stolen session could have made a token.

## Consequences

- After a password change, the operator must make new tokens for the scripts.
  This is inconvenient, and it is on purpose.
- A token with full access can change the commands of a binding, and thus run
  code on the host. It is as powerful as the admin for all other routes.
