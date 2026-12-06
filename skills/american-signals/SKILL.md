---
name: american-signals
description: "American Signals: U.S. state and local intelligence — what is happening across the United States, read from local, state and national news into signals and stories, with the people, places, companies and agencies involved, each linked to its source articles. Use when a question is about recent or current events in a U.S. state, county or city; decisions by governments, agencies, councils, boards or courts; companies and organizations (openings, closures, layoffs, expansions, contracts, lawsuits, recalls) and listed companies' SEC filings; permits, zoning, development, budgets, taxes and rates; outbreaks, storms, crime and other local incidents; or where else something happened and how it spread across states. Triggers: \"what's happening in [city or county]\", \"any news on [company] in [state]\", \"what has [company] filed\", \"did [agency or council] approve…\", \"which states are seeing…\", \"catch me up on [place]\". Not for: places outside the U.S., general knowledge, prices or market quotes."
---

# American Signals

American Signals keeps a record of what is happening across the United States. A signal is one story told in one
state's news, by topic and day; signals are grouped into stories, linked to the people, places, companies and
agencies involved, and to the articles each was read from.

## Tools

Names may carry a connector prefix.

- `signal_search`: signals by words (`q`), `state`, `topic`, `place`, and dates (`day`, or `start` and `end`). Start here.
  A listed company named in `q` (or a `$TICKER`) adds a `<companies>` card: its SEC facts, the actions its latest
  8-Ks report, and its `entity_id`.
- `signal_get`: one signal's source articles and related signals.
- `story_get`: every telling of a story, across states and days.
- `place_find`, `entity_find`: resolve a place, person, company or agency; then `entity_signals`, `entity_connections`.
- `entity_get` on a listed company: its SEC page, `filed_actions` (each 8-K's actions with its SEC link), `filings` by
  form, the recent `articles` about it, its `stories`, and `told_in` (the states whose news told them).
- `story_get` names the listed companies a story's articles are about (`companies:`), each with its `entity_id`.
- `day_overview`, `state_overview`: a day across the country, or a state, at a glance.

## Workflow

1. Search the record for the question's place, organization or topic, with dates when the question has them. For
   relative dates such as "last month", compute exact dates from today.
2. Check each match against the question. Search returns its closest matches even when none is about it: a match can
   share words with the question and be about another place, body or action.
3. Open the signals you rely on with `signal_get`. Cite a source article as [title](url) with the url the tool
   returned; link a signal as its headline to https://app.americansignals.ai/s/<signal_ref>.
4. For how far a story spread, use `story_get`; for who is involved, `entity_find` and `entity_connections`.
   For a listed company, open it with `entity_get` and cite a filing by its SEC link.
5. The record holds the stories U.S. news covered enough to fire as signals, not every article. When it has nothing
   on the question, say so and use the other sources available in the conversation; keep each fact with its source.
