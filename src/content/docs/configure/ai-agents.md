---
title: "AI agents (MCP)"
description: "Let an agent in Paperclip, Claude Code or a different MCP client start runs and read the results."
sidebar:
  order: 11
---
The server has an endpoint for the Model Context Protocol (MCP) at `/mcp`. With
it, an AI agent can find a run, read its log and start a run. From 2.7.0.

## Before you start

- The agent must be able to open the public URL of your server.
- Make an [API token](/configure/api-tokens/) for the agent. Select **Read only**, or **Read and run** if the agent must start runs.

Do not give an agent a token with **Full access**. The tools do not use it, and
with the API it can change the commands that run on your server.

## Connect Paperclip

1. Open **Apps → Connect an app → Connect your own MCP server**.
2. Paste the **MCP address** from **Settings → API tokens**, for example `https://ci.example.com/mcp`.
3. Click **Change** and select **Key or token**.
4. Paste the token.
5. Click **Check link**.
6. Examine the actions. Paperclip can keep the actions that change data off. If the agent must start runs, set `run_branch` and `rerun` to on.

## Connect Claude Code

```bash
claude mcp add --transport http openpreflight https://ci.example.com/mcp \
  --header "Authorization: Bearer $OPENPREFLIGHT_TOKEN"
```

## Connect a different client

Use the Streamable HTTP transport, the address, and this header:

```text
Authorization: Bearer <token>
```

The endpoint has no OAuth sign-in. A client that accepts only OAuth cannot
connect.

## Tools

| Tool | What it does | Token |
|---|---|---|
| `list_repositories` | Lists the repositories and their filters | All |
| `list_runs` | Lists the runs of a repository or a commit | All |
| `get_run` | Gives the status of a run and the result of each step | All |
| `get_run_log` | Reads the end of a log, 200 lines by default | All |
| `list_deliveries` | Shows why a push did not start a run | All |
| `run_branch` | Starts a run for the newest commit of a branch | **Read and run** |
| `rerun` | Runs the commit of a completed run again | **Read and run** |

With a **Read only** token, the agent does not see the last two tools.

If the commit has a run in progress, `run_branch` and `rerun` return that run.
They do not start a second run.

## Risks

:::caution
A log contains text from the code that ran. If you run
[fork pull requests](/configure/fork-pull-requests/), a stranger can write text
in a log that tells the agent what to do.
:::

- The server tells the agent that a log is data, and marks each run from a fork. An agent can ignore this.
- There are no tools for settings, secrets or tokens.
- An agent can send what it reads to its other tools. Give a token only to an agent that can see all your logs.
- The log of a job hides the [secrets](/configure/secrets/) that you set on the server. It does not hide other private data that a job prints.
- A token applies to all the repositories on the server.

To stop an agent, [revoke its token](/configure/api-tokens/#revoke-a-token).
