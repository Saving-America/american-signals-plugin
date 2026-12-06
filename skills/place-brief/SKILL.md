---
name: place-brief
description: "Brief a U.S. place with American Signals: what has happened recently in a state, county or city — decisions, projects, companies, incidents and disputes — each dated and sourced. Use when someone asks what is going on in a place, is about to work, sell, build, invest or move there, or wants a catch-up before a meeting. Triggers: \"catch me up on [county]\", \"what's new in [city] this month\", \"anything I should know about [town] before…\", \"what's going on in [state] with [topic]\"."
---

# Place brief

1. Resolve the place with `place_find`; for a whole state, start from `state_overview`.
2. Run `signal_search` with the `place` (or `state`) and a date window: the asker's, or the last 30 days. Add `topic`
   or words for the asker's interest, and run a few searches rather than one.
3. Keep only signals about this place. Group them by theme: government decisions, development and permits,
   companies and jobs, safety and incidents, disputes and courts.
4. For each item: what happened, the date, who acted, and the source article from `signal_get`.
5. Close with what it means for the asker, kept apart from the sourced facts, and what the record does not cover.
