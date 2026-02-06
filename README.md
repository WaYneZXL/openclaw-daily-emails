# OpenClaw Daily Digest Kit (repo template)

This repo is a **copyable starter kit** to build an automated daily digest system using **OpenClaw**.

It’s designed around a “2-section digest” pattern (Market Insights + Competitor Monitoring) and an **email-first** delivery.

> This repo intentionally contains **no secrets** (no OAuth tokens, no API keys).

## What’s inside

- `prompts/`
  - Prompt templates you can paste into OpenClaw cron payloads
- `data/`
  - Competitor lists (source-of-truth) with **Name — Official — App Store** links
- `templates/`
  - Simple rich HTML email template (newsletter/card style)
- `cron/`
  - Example cron job payloads / structure

## Prereqs

- A machine to run OpenClaw (this setup was built on a **Mac mini** running 24/7).
- An LLM configured for the agent (e.g. **OpenAI Codex**).
- Web retrieval configured (e.g. Brave Search API key).
- An email sending path:
  - either via your own SMTP/Gmail integration, or
  - via a small script that uses Gmail API with `gmail.send` scope.

## How to use

1) Copy/clone this repo.
2) Pick a prompt in `prompts/` and customize:
   - topic scope
   - competitor list
   - delivery target (email)
3) Add a cron job in OpenClaw using the example in `cron/`.
4) Verify output format matches your spec.

## Design principles

- **Strict structure** → makes it skimmable and comparable day-to-day.
- **Source-cited** → links are always attached to each claim.
- **LinkedIn intel** (when required) → search, click into post detail, capture permalink.
- **Coverage gap step** → derive 5 keywords from the day’s findings, do 5 extra searches (past 24h).

## Notes

- If you want the agent to operate Google services (Gmail/Calendar) *without manual scripting*, consider exposing them as **OpenClaw Agent Tools** via a plugin (read-only by default, upgrade scopes explicitly).
