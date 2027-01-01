---
title: "Failure webhook"
description: "Send a message to Slack, Discord or a different URL when a job fails."
sidebar:
  order: 9
---
This procedure sends a message to one webhook when a job fails or gets a
timeout. The webhook applies to all the repositories of the server. From 2.6.0.

## Before you start

- In Slack or Discord, make an incoming webhook for the channel, and copy its URL. As an alternative, use a URL that accepts a JSON `POST`.

## Procedure

1. Open **Settings → Notifications**.
2. Paste the URL.
3. Click **Save webhook**.
4. Click **Send a test**.

For the API routes, refer to [Settings](/reference/api/#settings).

## Result

The test message shows in the channel. If it does not arrive, the page shows
the answer of the receiver. After that, each job that fails sends one message
with the repository, the branch, the commit, the step and a link to the
[run page](/use/runs/#the-run-page).

A job that is `skipped` or `cancelled` sends nothing. The server tries one time
only. If the receiver does not answer in 10 seconds, the server writes an error
to its log.

The URL of a chat webhook is a password. The server encrypts it, and the UI
shows only its host.

## The JSON message

Slack gets `text`, and Discord gets `content`. All other receivers get this
body:

```json
{
  "event": "job.failed",
  "text": "acme/api failed on main (1f40e403), step test\nhttps://ci.example.com/runs/304424c8-...",
  "job": "304424c8-a056-480e-b4ed-b939e53b5a77",
  "repo": "acme/api", "ref": "main", "sha": "1f40e4036adb...",
  "conclusion": "failure", "step": "test",
  "url": "https://ci.example.com/runs/304424c8-..."
}
```

`conclusion` is `failure` or `timed_out`. The server leaves out a field that is
empty. The test message has the event `test` and a `text` only.
