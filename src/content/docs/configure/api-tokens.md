---
title: "API tokens"
description: "Make a token that lets a script or a different server use the API, without the password of the admin."
sidebar:
  order: 10
---
This procedure makes a token for a script that uses the [API](/reference/api/).
From 2.6.0.

## Procedure

1. Open **Settings → API tokens**.
2. Type a **Name** that tells you which script uses the token.
3. Select the **Access**.
4. Select when the token **Expires**.
5. Click **Create token**.
6. Copy the token. The server does not show it again.

## Result

Send the token in the `Authorization` header:

```bash
curl -H "Authorization: Bearer $OPENPREFLIGHT_TOKEN" https://ci.example.com/api/v1/jobs
```

| Access | What the token can do |
|---|---|
| **Read only** (default) | All `GET` routes, but not the list of tokens |
| **Read and run** | The same, and it can start and re-run jobs. From 2.7.0. |
| **Full access** | All routes, but not the routes for tokens and the password |

:::caution
A token with full access can change the commands that run on your server host.
Use **Read only** if the script does not change data. Use **Read and run** if
it only starts runs.
:::

To connect an AI agent, refer to [AI agents (MCP)](/configure/ai-agents/).

## Revoke a token

In **Settings → API tokens**, click **Revoke**. The token stops immediately. The
list shows when a script last used each token, to a precision of one hour.

A change of the admin password revokes all the tokens. Refer to
[Sessions](/reference/security-model/#sessions).
