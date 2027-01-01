---
title: "Webhook deliveries"
description: "Find out why a push did not start a job. The server keeps a log of the webhooks that GitHub sent."
sidebar:
  order: 6
---
This procedure finds the reason when a push does not start a job. The server
keeps a log of the webhooks from GitHub, and its answer to each one. From 2.6.0.

## Procedure

1. Open **GitHub Apps**, and click **Webhook deliveries**.
2. Find the delivery for the repository.
3. Read the result in the table below.

| What you see | Cause | Correction |
|---|---|---|
| **Started a run** | The server made a job. | Click the row to open the run page. |
| **Already running** | The commit has a job that is not complete. | No correction is necessary. |
| **Ignored**, `no enabled binding` | The repository has no active binding. | [Add the repository](/configure/bindings/). |
| **Ignored**, `not in this binding's branch list` | `branches` does not contain the branch. | Change the [binding fields](/reference/configuration/#binding-fields). |
| **Ignored**, `not actionable` or `not handled` | The event does not start a job. GitHub sends some of these for each job. | No correction is necessary. |
| **Server error** | The server could not complete the work. | Read the server log. Then click **Redeliver** on GitHub. |
| A warning about refused deliveries | The signature is not correct. | Make sure that the webhook secret is the same on the GitHub App and on the server. |
| No delivery | GitHub did not send a webhook, or it did not get to the server. | Read **Recent Deliveries** in the settings of the GitHub App. Refer to [Networking](/deploy/networking/). |

## What the server keeps

The server keeps the delivery id, the event, the repository and the answer. It
does not keep the payload. GitHub shows the payload for the same delivery id.

The log contains the newest 2000 deliveries, and none that are older than
`log_retention_days`. The server counts the refused deliveries, but does not
write them to the database. The count starts again when the server starts, or
when the GitHub App sends a delivery with a correct signature.

With the API, use `GET /api/v1/deliveries`. Refer to
[GitHub Apps](/reference/api/#github-apps).
