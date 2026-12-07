---
name: content-workflow
description: Use when running one Instagram or Threads post from brief to the publish gate, or when the owner asks to take a post through the full content-ops workflow. Coordinate drafting, mobile-feed design, preflight, and the stop-before-publish gate. Do not schedule or publish from this skill alone.
---

# Content workflow

How to run one Instagram or Threads post from brief to the publish gate.

## Goal

Produce a reviewed draft and a filled preflight checklist. Stop before schedule or publish until the account owner approves.

## Inputs

Collect these before drafting. If any are missing, ask. Do not invent a handle, time, or asset list.

- Campaign goal in one sentence
- Target channel (Instagram feed, Instagram Stories, or Threads)
- Target handle (use the handle the owner gave during getting-started, or the handle they name for this post)
- Proposed posting time with timezone
- Asset list (images, video, alt text)
- Brand voice notes that are safe to store

## Steps

1. **Draft the post.** Follow [draft-post](../draft-post/SKILL.md). Write the carousel or single image first, then the caption or Threads body.
2. **Design for a phone feed.** Follow [mobile-feed-design](../mobile-feed-design/SKILL.md). Refuse craft that fights the feed.
3. **Run preflight.** Follow [preflight](../preflight/SKILL.md). Mark each check PASS, FAIL, or NOT_RUN.
4. **Ask for human approval.** Follow [stop-before-publish](../stop-before-publish/SKILL.md). Send the owner the draft, assets, proposed schedule line, and preflight result. Do not schedule or publish from this workflow alone.
5. **Start upload only after the warning, and only after approval.** If the upload path can show a safety or confirmation card, warn the owner first, start only after that warning, and stop if a card appears. Only the account owner can approve the card.

## Output shape

Use this result block in your run notes.

```
artifact: <path or short description>
evidence: <what you checked>
status: verified | needs_review | blocked
next_action: <what the owner must do>
```

Keep status at `needs_review` until the owner explicitly approves schedule or publish.

## Out of scope

Do not implement or describe LinkedIn automation. Do not describe unofficial platform bypasses. Do not store tokens or login secrets.
