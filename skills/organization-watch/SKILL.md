---
name: organization-watch
description: "Track a company, agency, school district, utility or other organization across U.S. local and state news with American Signals: openings, closures, layoffs, expansions, contracts, lawsuits, permits, recalls, leadership changes, and who it is connected to. Use when someone asks what a named organization has been doing, where it is active, or what risks and openings it brings. Triggers: \"what's [company] doing in [state]\", \"any news on [agency]\", \"is [company] expanding or cutting\", \"who does [organization] work with\"."
---

# Organization watch

1. Resolve the organization with `entity_find` (add `state` when given), then `entity_get` to confirm it is the one meant.
   A listed company also shows as a `<companies>` card in `signal_search` (by name or `$TICKER`), with its `entity_id`;
   its `entity_get` holds its 8-K actions with SEC links, the recent articles about it, its stories, and `told_in`.
2. `entity_signals` for its signals in the window; also `signal_search` with its name, since not every mention is linked.
3. `entity_connections` for the people, places and organizations it appears with.
4. Summarize by place and date: what it did, where, and the source article for each from `signal_get`; a filing by its SEC link.
5. Separate what the sources say from your reading of risks and openings, and say what the record does not cover.
