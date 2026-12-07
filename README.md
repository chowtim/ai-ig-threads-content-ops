# AI Instagram and Threads content ops

Teach an AI assistant to draft Instagram and Threads posts, run a preflight review, and stop before publish. A human must approve every schedule or publish action.

This repository includes both teaching documents and a ready-to-use bot template. The teaching files explain the process. The `bot/` folder is a generic template you can import into an assistant, then complete setup yourself. Neither part ships a login, a live prompt, or a real brand.

## What this covers

- Content cadence for Instagram and Threads only
- Draft review and a preflight checklist
- Scheduled publishing with human approval on every post
- Mobile-feed design rules for carousels and captions
- A ready-to-import bot template in `bot/`, including getting-started questions and proposed routines

## What this does not cover

- LinkedIn like, comment, or connect automation
- Token theft, login theft, or unofficial platform bypasses
- An official Instagram or Threads connector, or a promise that your assistant platform will offer one
- Standing permission to schedule or publish. The template drafts and runs preflight only. Every schedule or publish needs a fresh approval from the new account owner
- Real brand names, handles, offer prices, or employer identity
- Full private prompt text from a live assistant

Publishing still needs the account owner's approval and their own Instagram and Threads access. Typical paths are the official native apps, a scheduler they already use, or a browser session they control. If a publishing tool shows a safety or confirmation card, only the account owner can approve that card.

## Who this is for

Operators who already use an AI assistant for drafting and want a reusable, public-safe process. You should be comfortable editing Markdown and pasting drafts into a native social app or scheduler. If you import the bot template, you will answer setup questions yourself; the template does not reuse another person's handle or cadence.

## Quick start

Teaching path (read and adapt the process):

1. Read [docs/workflow.md](docs/workflow.md) for the end-to-end process.
2. Copy [docs/preflight-checklist.md](docs/preflight-checklist.md) into your run notes before each post.
3. Adapt [examples/sample-post.md](examples/sample-post.md) for your fictional or public brand. The sample is fictional and is not a default identity.
4. Read [REDACTION.md](REDACTION.md) before you publish this repository or any fork.

Bot-template path (import and set up):

1. Read [bot/README.md](bot/README.md) and [bot/PROFILE.md](bot/PROFILE.md).
2. Import the `bot/` folder as a bot or project, using whatever import path your assistant supports.
3. Start a conversation. The bot should load [bot/skills/getting-started/SKILL.md](bot/skills/getting-started/SKILL.md) and ask setup questions one at a time.
4. Approve every schedule or publish yourself. The template has no standing auto-publish permission.

## Repository layout

```
LICENSE
README.md
REDACTION.md
.gitignore
docs/workflow.md
docs/preflight-checklist.md
examples/sample-post.md
bot/README.md
bot/PROFILE.md
bot/skills/getting-started/SKILL.md
bot/skills/content-workflow/SKILL.md
bot/skills/draft-post/SKILL.md
bot/skills/mobile-feed-design/SKILL.md
bot/skills/preflight/SKILL.md
bot/skills/preflight/checklist.md
bot/skills/stop-before-publish/SKILL.md
bot/routines/README.md
bot/routines/draft-reminder.md
bot/routines/publish-after-approval.md
```

Teaching docs stay under `docs/`. The worked example stays under `examples/`. The importable bot template lives only under `bot/`. The teaching preflight write-up in `docs/preflight-checklist.md` is the longer how-to, including confirmation-card warnings. The fill-in form the bot uses is `bot/skills/preflight/checklist.md`.

## Core rules

1. The assistant drafts. The account owner schedules or publishes.
2. Preflight must pass before any upload starts.
3. If a publishing tool shows a safety or confirmation card, only the account owner can approve it. Warn the owner before you start an upload that may raise that card. A card that expires with nobody around is a final denial for that upload.
4. Design for a phone feed. Put long copy in the caption, not as a text wall on the image.
5. A draft reminder may ask for a brief and produce a draft. It may not schedule or publish. A publish routine, if created, may run only against a specific post the owner has already approved.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE). Copyright (c) 2026 Chow Wing Tim.
