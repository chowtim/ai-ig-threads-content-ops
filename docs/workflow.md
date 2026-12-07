# Content workflow

How to run one Instagram or Threads post from brief to publish gate.

## Goal

Produce a reviewed draft and a filled preflight checklist. Stop before schedule or publish until the account owner approves.

## Inputs

Collect these before drafting.

- Campaign goal in one sentence
- Target channel (Instagram feed, Instagram Stories, or Threads)
- Target handle
- Proposed posting time with timezone
- Asset list (images, video, alt text)
- Brand voice notes that are safe to publish

## Steps

### 1. Draft the post

Write the carousel or single image first. Then write the caption.

For a carousel:

1. Make the cover slide the hook only.
2. Put one idea on each middle slide.
3. Put a soft call to action on the final slide only.
4. Keep disclaimer text off the main image or as a micro footer.

For the caption or Threads body:

1. Put long explanation in text, not on the image.
2. Keep one primary language unless the brand rules say otherwise.
3. End with a soft ask, not a hard sell stacked on the cover.

### 2. Design for mobile feed readability

Apply these checks to every visual.

- One idea per slide
- Cover is the hook only
- Soft call to action on the final slide
- No text wall on the image
- Hierarchy that a reader can scan in under three seconds on a phone

Refuse craft that fights the feed. Avoid nested cards, decorative giant letters, and equal-weight text soup.

### 3. Run preflight

Open [preflight-checklist.md](preflight-checklist.md). Mark each check PASS, FAIL, or NOT_RUN.

Required checks:

1. Correct account or handle
2. Posting time with timezone
3. Every required asset present
4. Near-duplicate search against recent drafts and published posts
5. Warning before any upload that may need a confirmation card

### 4. Ask for human approval

Send the owner:

- Final or near-final copy
- Slide titles and bodies
- Asset list
- Proposed schedule line (handle, time, timezone, channel)
- Preflight result block

Do not schedule or publish from this workflow alone.

### 5. Start upload only after the warning

If the upload path can show a safety or confirmation card:

1. Warn the owner that a card may appear and that only they can approve it.
2. Start the upload after that warning.
3. Stop if a card appears. Report that it is waiting. Do not assume anyone else saw it.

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

Do not implement or describe LinkedIn automation. Do not describe unofficial platform bypasses. Do not store tokens or login secrets in this repository.
