---
name: opportunity-risk-scan
description: "Scan U.S. places and sectors for opportunities and risks with American Signals: new rules and budgets, contracts and projects, openings and closures, disputes, outbreaks and disasters — what is changing, where, and who it affects. Use when a seller, buyer, investor, operator or advocate asks where demand is rising, what could help or hurt them, or which places are seeing something. Triggers: \"where are … being approved\", \"which counties are cutting …\", \"what could affect [business] in [state]\", \"find openings for [service] in [region]\"."
---

# Opportunity and risk scan

1. Frame the scan: the sector or need, the places, and the window (the asker's, or the last 30 days).
2. Run several `signal_search` queries by `topic`, words and `state` or `place`; one search rarely covers a scan.
   For listed companies, `company_actions` by `sector` and `kind` lists what they did, each action once.
3. For a story that recurs, `story_get` shows where else it was told and when.
4. List each opportunity or risk with its place, date, who acts, and the source article from `signal_get`.
5. Rank by what matters to the asker, keep sourced facts apart from judgement, and say what the record does not cover.
