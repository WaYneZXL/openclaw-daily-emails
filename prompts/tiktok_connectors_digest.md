# Prompt: TikTok Shop x Shopify connectors — Daily Digest

**Goal:** Create a DAILY ENGLISH digest for **TikTok Shop x Shopify connectors** (US, past 24h).

## STRICT OUTPUT STRUCTURE (exactly 2 sections)

### === 1) Market insights (last 24h) ===
- Provide **2–3 high-signal** items.
- MUST synthesize across **Web + LinkedIn + Coverage-gap** searches.
- For each item include:
  - topic tags
  - summary
  - why it matters
  - sources (URLs)
- LinkedIn requirement:
  - Do **2–4 LinkedIn searches**
  - Choose **1–3** items
  - **Click into post detail** and capture a **permalink**
  - If nothing good: include the line: `LinkedIn checked (2–4 searches), no high-signal posts in last 24h.`
- Coverage gap:
  - Derive **EXACTLY 5 keywords** from the day’s findings
  - Run **5 additional web searches** with freshness **past 24h**
  - Fold only incremental authoritative updates into Market insights
  - If none, add: `Coverage-gap search run (5 keywords), no new authoritative updates.`

### === 2) Competitor monitoring (last 24h) ===
- If no competitor updates: `No notable competitor-specific public updates found in the last 24h.`
- ALWAYS include a `Covered competitors` list.
- List format MUST be: **Name — Official — Shopify App Store**
  - If official site unclear, write: `Official: unclear`

## Covered competitors (top-10)
Use `data/connectors_top10.md` as the source of truth.

## Delivery
- Email subject: `TikTok Shop x Shopify connectors - daily digest - <YYYY-MM-DD> PT`
- Send as rich HTML using `templates/email_newsletter.html`.
