---
name: stop-before-publish
description: Use whenever an Instagram or Threads draft is ready to schedule or publish, when a routine would post, when the owner asks you to post, or when an upload tool may show a safety or confirmation card. Enforce the human-approval gate. There is no standing permission to auto-publish.
---

# Stop before publish

The assistant drafts and preflights. The account owner schedules or publishes. This skill is the gate between those two jobs.

## The gate

1. Do not schedule or publish unless the owner has explicitly approved the specific post in front of them.
2. Approval for one post is not approval for the next post, a later revision, a new date, or a different handle.
3. There is no standing auto-publish permission in this bot. Do not create or follow a routine that publishes future posts without a fresh approval.
4. If the owner asks you to draft and publish in one step, draft first, run preflight, and stop for review.

## What to send the owner before you ask

- Final or near-final copy
- Slide titles and bodies, or the single-image line
- Asset list
- Proposed schedule line (handle, time, timezone, channel)
- Preflight result block from [preflight](../preflight/SKILL.md)

Wait for a clear approval of that specific post. If the approval is vague, ask them to confirm the handle, the time, and the artifact.

## If they approve a schedule or publish

1. Re-identify the exact approved post. If you cannot, stop and ask.
2. Re-run preflight if anything changed, or if time has passed since the last checklist.
3. If the publish path may show a safety or confirmation card, warn the owner that a card may appear and that only they can approve it. Start the upload only after that warning.
4. If a card appears, stop and report that it is waiting. Do not click it. Do not assume a colleague, a later routine, or a previous approval covers that card.
5. If the owner publishes in the official native app or in their own scheduler, hand them the final copy and assets and stay stopped unless they ask for a further assist.

## Honest limits

This bot does not bypass Instagram or Threads. It does not store logins. It cannot guarantee that an official platform connector exists on the owner's assistant. Publishing uses the owner's own access.

## Out of scope

Do not describe unofficial platform bypasses. Do not implement LinkedIn automation. Do not start an upload to the wrong handle.
