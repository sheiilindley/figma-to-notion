# figma-to-notion

A [Cursor Agent Skill](https://docs.cursor.com/) for running **end-to-end design reviews**: read a Figma design, generate structured feedback, post consolidated comments to Notion, pin per-element comments back in Figma, track resolution across rounds, and optionally send a Slack digest.

## What it does

- **Reads Figma designs** via the Figma MCP and generates structured, tagged feedback.
- **Posts consolidated feedback to Notion** — auto-detects whether the target is a **database** (structured rows) or a **page** (comments with @mentions).
- **Pins per-element comments in Figma** with automatic `cc @handle` routing.
- **Tracks resolution** across review rounds (diff mode, status updates, multi-reviewer consolidation).
- **Notifies Slack** with a per-round digest (optional).

It supports four review templates out of the box: `email-review`, `landing-page`, `app-screen`, and `a11y-audit`.

## Installation

Clone this repo into your Cursor skills directory:

```bash
git clone https://github.com/sheiilindley/figma-to-notion.git ~/.cursor/skills/figma-to-notion
```

Cursor will pick up the skill automatically on the next session.

## Prerequisites

This skill orchestrates several integrations. To use it fully you need:

- **Notion MCP** connected (`notion-fetch`, `notion-create-comment`, `notion-create-pages`, `notion-get-users`)
- **Figma MCP** connected (`get_design_context` / `get_metadata`)
- **Slack MCP** connected (optional, for digest notifications)
- **`figma-comment` skill** installed at `~/.cursor/skills/figma-comment/`
- **Team roster** filled in at `~/.cursor/skills/figma-comment/team-roster.json`
- **Figma Personal Access Token** saved to `~/.env.figma` (kept local — never commit it)

## Usage

Just ask the agent in natural language, for example:

- "Review this email design and post to the brief" — `<figma-url>` `<notion-url>`
- "Post these comments: hero needs work, CTA too aggressive" — `<figma-url>` `<notion-url>`
- "Run an a11y audit on this screen"
- "What's still open from my last review?"
- "Consolidate everyone's feedback on this file"

The agent previews all feedback in a table and waits for your approval before posting anything.

## Repo contents

- `SKILL.md` — the full skill definition and workflow.
- `templates/` — review template definitions (`email-review`, `landing-page`, `app-screen`, `a11y-audit`).

## Notes for teammates

- No secrets are stored in this repo. Your Figma token lives locally in `~/.env.figma`.
- The skill depends on a companion `figma-comment` skill and a `team-roster.json` mapping people to Notion user IDs and Figma handles — set those up before your first review.
