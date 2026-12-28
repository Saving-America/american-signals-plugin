---
name: price-after-news
description: "Read what a listed company's shares did after U.S. news about it, with American Signals: the close before the record had the news, the move 1 to 20 trading days after against its sector and the market, and the company's own SEC filings before or after. Use when someone asks how a stock reacted to a story, a contract, a lawsuit, results or a filing, whether the record was ahead of the market, or how a company has traded lately. Triggers: \"how did [company] stock move after [news]\", \"did the market react to [event]\", \"was [news] already priced in\", \"how has [ticker] done this month\"."
---

# Price after news

1. Find the news: `signal_search` for the event (its ticker after a dollar sign, or the company's name, shows its `<companies>` card),
   then `signal_get` on the signal. Its `<market>` lists each company it names or its story reaches.
2. `<market>` can hold two starting points. `from="story"` starts at the close before the record first had the story
   (on `knew`); `from="signal"` starts at this telling's. For "after the news", use the story's start. Take every
   figure of an answer from one line, and name its close ("from the 4 Nov close, $11.70").
3. Each window is the day it ends, the move, then the sector fund's and the market's (SPY, the S&P 500) over the same
   days; name a fund by the ticker the line gives. Every window runs from the starting close, not from the one before; +1 is the first session after that
   close, often the day of the news itself, so date each move by its window's day. Say how far ahead of or behind
   the sector it moved. `pending` has not traded yet: say so, never estimate it.
4. `own 8-Ks:` are the company's own filings within a week. One `before our record` means the company said it first,
   so the record was not ahead of the market: the news was public before we had it. One inside a window (results the
   next day) is other news in the same span: the move is neither the story's nor the filing's alone, so never say a
   filing brought, drove or explained it. `the day our record had it` has no order yet: say both
   happened that day.
5. For the company itself, `entity_get`: `<price>` is its latest close and its last 5 and 20 trading days.
   Each `<action>` is one action however many outlets told it, with its move from the close before the first time our
   record or SEC held it; when its 8-K came first, and for each `<filed>` 8-K, the first window, `filing day`, is the
   day it was filed, not the day after.
   `<financials>` gives a figure to weigh the news against (a fine against the year's revenue and net income), each
   with its period and filing. `<insiders>`, and `insiders` under a company in `<market>`, are its insiders' Form 4
   trades: a sale or a buy is what someone did, and when, not why, and its footnote says when it was a private
   deal. `<holders>` says who holds 5% or more:
   a 13D is an active holder with the purpose it stated, a 13G a passive one, each as of its filing's day.
6. A window says what followed, never why: a filing or a selloff in the same days is something that happened then,
   not a cause the record shows. Two moments make no pattern. Never forecast a price. If a tool says prices are for
   subscribers, say a paid plan shows them.
