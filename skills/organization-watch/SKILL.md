---
name: organization-watch
description: "Track a company, agency, school district, utility or other organization across U.S. states and localities with American Signals: openings, closures, layoffs, expansions, contracts, lawsuits, permits, recalls, leadership changes, and who it is connected to. Use when someone asks what a named organization has been doing, where it is active, or what risks and openings it brings. Triggers: \"what's [company] doing in [state]\", \"any news on [agency]\", \"is [company] expanding or cutting\", \"who does [organization] work with\", \"who owns [company]\"."
---

# Organization watch

1. Find the organization with `signal_search` by its name (add `state` when given): it comes back in the entities block,
   or as a `<companies>` card for a listed company (also by its ticker after a dollar sign), with its `entity_id`. Open it with `entity_get` to
   confirm it is the one meant; a listed company's holds its financials, its actions with SEC links, its insiders' Form 4
   trades, its parent and subsidiaries, who holds 5% or more of it and what it holds, the recent articles about it, its
   stories, and `told_in`.
2. `entity_signals` for its signals in the window; also `signal_search` with its name, since not every mention is linked.
3. `entity_get`'s `connections` for the people, places and organizations it appears with most.
4. Summarize by place and date: what it did, where, and the source article for each from `signal_get`; a filing by its SEC link.
5. Separate what the sources say from your reading of risks and openings, and say what the record does not cover.
