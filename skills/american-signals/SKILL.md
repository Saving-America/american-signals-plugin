---
name: american-signals
description: "American Signals: U.S. state and local intelligence — what stands out across the United States by place and subject, kept as signals and stories with the people, places, companies and agencies involved, each linked to its source articles. Use when a question is about recent events in a U.S. state, county or city; decisions by governments, agencies, councils, boards or courts; companies and organizations (openings, closures, layoffs, expansions, contracts, lawsuits, recalls) and listed companies' SEC filings, financials and insider trades; permits, zoning, development, budgets, taxes and rates; outbreaks, storms, crime and other local incidents; or where else something happened and how it spread across states. Triggers: \"what's happening in [city or county]\", \"any news on [company] in [state]\", \"what has [company] filed\", \"did [agency or council] approve…\", \"which states are seeing…\", \"catch me up on [place]\". Not for: places outside the U.S., general knowledge, live market quotes."
---

# American Signals

American Signals is U.S. state and local intelligence: a record of what stands out across the country. A signal is one story told in one
state's news, by topic and day; signals are grouped into stories, linked to the people, places, companies and
agencies involved, and to the articles each was read from.

## Tools

Names may carry a connector prefix.

- `signal_search`: signals by words (`q`), `state`, `topic`, `place`, and dates (`day`, or `start` and `end`). Start here.
  A listed company named in `q`, or its ticker after a dollar sign, adds a `<companies>` card: its SEC facts, the
  actions its latest 8-Ks report, and its `entity_id`.
- `signal_get`: one signal's source articles and related signals.
- `story_get`: every telling of a story, across states and days.
- People, organizations, agencies and companies named in `q` come back in its entities block and `<companies>` card,
  each with an `entity_id`; `place_find` resolves a place. Then `entity_get` and `entity_signals`.
- `entity_get`: who it is, its public records, and `connections` (who and what it is named with most). A listed
  company opens by its `ticker` too. On a listed company also its SEC page, `financials` (its latest year, quarter and
  balance from its own filings, beside the year before), `actions` (each action once, its headline linked to its own articles, and its own
  8-K), `insiders` (its Form 4 trades: who sold or bought, when, how much, and what the form's footnote says of it), its parent and `subsidiaries` (by its
  annual report), `holders` (who reported 5% or more of it) and `stakes` (what it reported 5% or more of), the largest
  20 of each by the holder's latest Schedule 13D or 13G: the percent (the filer's own, and the group's total with who reports it, when they differ), the shares, the day it speaks for, the day
  filed, active or passive, an active holder's stated purpose, and that it now reports under 5% when
  it does. Also `filings` by form, the recent `articles` about it, its `stories`, and `told_in`. A fund or a person we hold as an entity has its
  `stakes` too.
- `company_actions`: actions across listed companies by kind, sector, state, company (its `entity_id` or `ticker`)
  and days, each once.
  `kind`: results, deal, project or contract, cancelled or delayed, job cuts or closures, leadership change,
  lawsuit, probe, regulator decision, local opposition, recall or incident, write-down or overrun, pricing,
  financing, bankruptcy, accounting, listing notice, shareholder rights.
  `sector`, the company's own: Communication Services, Consumer Discretionary, Consumer Staples, Energy,
  Financials, Health Care, Industrials, Materials, Real Estate, Technology, Utilities.
  `state` is one its articles name: an action the news gives no place (results, financing, a listing notice,
  anything with only an 8-K) is under no state, so a state lists the actions placed there, not all of them.
  An action's headline links one of its own articles: cite the action by that page. A row's day is the event's own
  when its article states it, and `first reported` then gives the other; without `first reported` it is the day
  first reported, which can be after the event. `happened in` is the state it happened in, when an article gives
  one. A row's move names the company's sector fund beside the fund's own move. When rows remain, the opening tag
  gives `next_offset`: pass it as `offset` to read on, since a first page is rarely the whole list.
- `insider_trades`: listed companies whose insiders bought or sold, by days, side, role, state or industry, each
  with its trades' Form 4s and the stories our record has about it near the trades. SEC's codes cover the open
  market and private deals alike; a trade's footnote, when it has one, and the form's other lines that day
  often say which it was.
- `signal_counts`: how many stories and signals, by state, topic, subtopic, day, week, month or entity.
- `story_get` names the listed companies a story's articles are about (`companies:`), each with its `entity_id`.
- `day_overview`, `state_overview`: a day across the country, or a state, at a glance.

## Workflow

1. Search the record for the question's place, organization or topic, with dates when the question has them. For
   relative dates such as "last month", compute exact dates from today.
2. Check each match against the question. Search returns its closest matches even when none is about it: a match can
   share words with the question and be about another place, body or action.
3. Open the signals you rely on with `signal_get`. Cite a source article as [title](url) with the url the tool
   returned; show a signal as its headline, linked to its page as the connector's instructions give it.
4. For how far a story spread, use `story_get`; for who is involved, the entities search returns and `entity_get`'s
   `connections`. For how many, `signal_counts`.
   For a listed company, open it with `entity_get` and cite a filing by its SEC link. For a figure (revenue, net
   income, cash, debt), name its period and the filing it is from; debt comes as its parts, as filed.
   For what the listed companies of a sector did (lawsuits, deals, job cuts, contracts), `company_actions` with
   `sector` and `kind`, several of each in one call; `of` says how many match and `offset` reads on.
   For insiders buying or selling across companies, `insider_trades`; a trade is what someone did, and when, not why: read its footnote before calling a purchase
   a bet, since a capital call, a private deal or stock sold the same day is told there.
   For who owns a company or what it owns (a parent, an activist, a large holder, a stake in another listed company),
   `entity_get`'s `holders`, `stakes` and `subsidiaries`: a stake is what a filing reported as of its day,
   and holdings that never reached 5% are not here, so say the day and cite the filing.
5. The record is selective: a signal is what stood out, so it does not hold every article or every local action. When it has nothing
   on the question, say so and use the other sources available in the conversation; keep each fact with its source.
