---
name: whats-new
description: Use when the member asks "What's new in OtterBudget?", "What changed in the app this week?" or "What did version 2.60.0 change?" Lists the app's changes by version.
---

# What's new

Tell the member what changed in the OtterBudget app, from one read. Read only: this skill saves nothing. Give no change, detail, commit, commit id or GitHub link that `list_whats_new` did not return.

## When it applies

- The ask is for what is new or what changed in OtterBudget or the app, or what a version brought, such as "What's new in OtterBudget?", "What changed in the app this week?" or "What did version 2.60.0 change?" or "Any new features?". Answer it.
- The ask is about changes in the member's own portfolio, watchlist or spending, or about what is new in another product such as Claude. Do not answer it with this skill; use the hand-off below for the portfolio.
- The OtterBudget tools are not available to you, or the connection is not valid. Answer "OtterBudget is not connected. In claude.ai, Desktop or Cowork, open the plugin's Connectors tab and choose Connect. In Claude Code, run /mcp and choose Authenticate." and give no entry.
- This skill has no scope refusal: `list_whats_new` answers every valid connection, whatever its scopes.

## Inputs

One call to `list_whats_new`. It returns `appVersion`, `entries` (newest first, each with `version`, `date` as YYYY-MM-DD and `lines`) and `more`.

- The ask names no version and no period: call it with no argument. It returns the 10 newest entries.
- The ask names a period ("this week", "since Monday", "in September"): pass the period's first day as `since`, its last day as `until` (today for a period that has not ended), both as YYYY-MM-DD in Bucharest time, and `limit` 100. A week starts on Monday.
- The ask names a version: pass it as `version`.

## The answer

Give the entries in the order returned. Each entry gives:

1. Its version.
2. Its day, written as "28 Oct 2026".
3. Its lines, as the tool returned them.

When `more` is true, end the answer with "Older versions are on the What's new page." and the page's address, https://otterbudget.vercel.app/whats-new.

When no entry matches, answer in one sentence and nothing else: "No version 9.9.9 is listed." for a version, with the asked version, or "No version between 26 Oct 2026 and 28 Oct 2026." for a period, with the period's first and last day.

## How an answer shows

- Sentence and table: when the answer gives figures or records, open with one sentence that answers the ask, then give them in a Markdown table. A refusal, a question and an answer with no row are sentences only.
- One chart: where your client can draw a chart in the chat, and the answer compares 3 or more figures of one kind, draw the one chart that the Shows line names, unasked, from the table's figures only. Keep the table. Draw no second chart. A summary before a write, a plan and a list whose rows mix flags of different kinds compare no figures and get no chart.
- A dashboard only on ask: when the member asks for a dashboard, or for a page or a report of the answer, and your client can make an artifact, build one page from the same figures, with the parts that the Shows line names. Share or publish it nowhere beyond the member's own private link. Build none unasked. Where your client cannot make one, answer as above and say in one sentence that this client shows no page.
- The same figures: a chart or a dashboard shows no figure the table lacks, and keeps each figure's currency code, its sign, its marks (Stale, Estimate, No price, Incomplete) and the "Prices as of" and "Rates as of" lines.
- One currency per axis: a chart never puts two currencies on one axis. When the figures are in several currencies, chart the rows of the currency with the most rows and name that currency under the chart.

Shows: a table with one row per version: the version, its day and its lines as the tool returned them. No chart.

## Hand-offs

- Changes in the member's own portfolio: `portfolio-briefing`.
