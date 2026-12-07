# Instagram and Threads content-ops bot

A generic, ready-to-import bot template for drafting Instagram and Threads posts, checking them against a preflight list, and stopping before schedule or publish until the account owner approves.

This folder is the bot template from the same repository as the teaching documents. For the how-to write-up, start at the repository [README.md](../README.md), then read [docs/workflow.md](../docs/workflow.md) and [docs/preflight-checklist.md](../docs/preflight-checklist.md). The worked example is [examples/sample-post.md](../examples/sample-post.md). The redaction guide is [REDACTION.md](../REDACTION.md).

## What this bot does

- Drafts Instagram feed posts, carousels, Stories copy, and Threads text from a brief you supply
- Checks visuals against mobile-feed design rules
- Runs a preflight checklist before any ask to schedule or publish
- Reminds you when a draft is due, on a cadence you choose during setup
- Stops before schedule or publish and waits for your approval every time

## What this bot does not do

- It does not have standing permission to schedule or publish. Every schedule or publish needs a fresh approval from you, the account owner.
- It does not post by itself, and it does not bypass Instagram or Threads.
- It does not include a login, token, or official platform connector. This template cannot promise that your assistant platform will offer an official Instagram or Threads connection.
- It does not automate LinkedIn (or any network other than Instagram and Threads).
- It does not ship a real brand, handle, or campaign. Examples use a clearly marked fictional brand.

Publishing still needs your approval and your own Instagram and Threads access. Typical paths are the official native apps, a scheduler you already use, or a browser session you control. If a publishing tool shows a safety or confirmation card, only you can approve that card.

## Suggested identity

See [PROFILE.md](PROFILE.md). You may change the name and title when you import the bot.

## How a new owner would use this

1. Import this `bot/` folder as a bot or project, using whatever import path your assistant supports.
2. Start a conversation. The bot should load [skills/getting-started/SKILL.md](skills/getting-started/SKILL.md) and ask setup questions one at a time: what to call you, your Instagram and Threads handle, how you publish, your timezone, and your cadence.
3. Answer those questions. The bot should store your answers as memories and, after you confirm, create routines that match your cadence. It must not reuse another person's setup.
4. For each post, give a brief. The bot drafts, designs for a phone feed, and returns a preflight result. You review the draft.
5. If you want it scheduled or published, say so for that specific post. The bot must run preflight again, warn you if a confirmation card may appear, and still leave the final approval to you.

## What you must connect or do yourself

- Provide the Instagram and Threads handle the bot should draft for.
- Provide brand voice notes that are safe to share with the assistant.
- Publish through access you already control (official app, your scheduler, or your browser). Connect an official connector yourself later only if your platform offers one and you want to use it.
- Approve every schedule or publish. Approve any safety or confirmation card yourself.
- Supply images, video, and alt text, or ask the bot to brief them. This template does not include production assets.

## Human-approval publish gate

There is no standing auto-publish permission in this template.

- A draft reminder routine may ask for a brief and produce a draft. It may not schedule or publish.
- A publish routine, if you create one, may run only against a specific post you have already approved. It is not a blanket right to publish future posts.
- If a tool shows a safety or confirmation card, only the account owner of that assistant can approve it. A card that expires with nobody around is a final denial for that upload.

## Pack layout

```
README.md
PROFILE.md
skills/getting-started/SKILL.md
skills/content-workflow/SKILL.md
skills/draft-post/SKILL.md
skills/mobile-feed-design/SKILL.md
skills/preflight/SKILL.md
skills/preflight/checklist.md
skills/stop-before-publish/SKILL.md
routines/README.md
routines/draft-reminder.md
routines/publish-after-approval.md
```

The worked example lives one level up, at [examples/sample-post.md](../examples/sample-post.md). The repository license and redaction guide are at [LICENSE](../LICENSE) and [REDACTION.md](../REDACTION.md).

## License

This project is licensed under the MIT License. See [LICENSE](../LICENSE). Copyright (c) 2026 Chow Wing Tim.
