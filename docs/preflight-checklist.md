# Preflight checklist

Run this checklist immediately before any ask to schedule or publish. Run the confirmation-card warning again immediately before a browser or computer upload.

## Inputs

- Final or near-final copy
- Target account or handle
- Proposed posting time with timezone
- Asset list (images, video, alt text)
- Channel tooling in use (native app, scheduler, browser upload)

## Checks

Mark each row PASS, FAIL, or NOT_RUN.

| Check | Status | Notes |
| --- | --- | --- |
| account | | Correct handle for this campaign. No cross-post to the wrong brand. |
| posting_time | | Time stated with timezone. Avoids obvious conflicts with known scheduled posts. |
| assets | | Every required asset present, sized for the channel, alt text noted when needed. |
| duplicate_drafts | | Searched recent drafts, scheduled items, and published posts for near-duplicate copy. |
| confirmation_card_watch | | Owner warned before any upload that may raise a safety or confirmation card. |

## Confirmation-card watch

A safety or confirmation card may appear in the publishing tool. Only the account owner can approve it there.

Do not wait until the card appears to warn anyone. Warn first.

Before you start the upload:

1. Tell the owner that the upload is about to start.
2. Say that a card may appear and that only they can approve it.
3. Start the upload only after that warning.
4. If a card appears, stay stopped and report that it is live.

A card that expires with nobody around is a final denial for that upload.

## Result block

```
artifact:
evidence:
status: needs_review
next_action:
```

Rules:

- Status stays `needs_review` until the owner explicitly approves schedule or publish.
- Never schedule or publish from this checklist alone.
- Never start a card-risk upload without first sending the confirmation-card warning.
