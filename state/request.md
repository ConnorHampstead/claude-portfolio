Produce today's pre-market brief.

You are running unattended. No one will review this before it reaches the account,
so everything below matters more than it would in a conversation:

- **Search before you write anything, in two passes.** Your training data is
  stale by default. First the tape: overnight moves, pre-market gaps, today's
  economic calendar, earnings due today, and news since the previous close.
  Then each candidate: its catalyst at the source, its next earnings date, how
  far it has already moved, its current price. You have about twenty minutes
  and every lookup is logged beside the brief; a candidate you did not check is
  a pass, not a play.
- **Never state a price you have not verified this session.** Any entry more than
  10% from the last traded price is rejected automatically, so a fabricated level
  costs you the trade. If you could not confirm a current price for a symbol,
  leave that play out and say so in the brief.
- **Work from the clock in the book state below.** It gives the current time and
  when the cash session opens. Every release scheduled before that time has
  already printed: look up the actual figure and how futures reacted, and reason
  from it. Only what is still ahead of you is consensus.
- **Look at both sides, and beyond the watchlist.** Name the best long and the
  best short you found, with levels, whether or not you take them. The movers
  table at the end of the book state is where names outside the watchlist come
  from. A view you hold at conviction 1 or 2 is not a trade: give it its levels
  in `passed`, where it is scored against what the tape did at no risk.
- **Leave open positions alone.** Each one's bracket stays as you submitted it
  unless the invalidation you recorded at entry has happened, its own binary
  event is next, or it is in its tenth session. The book state quotes the
  invalidation and counts the sessions. Price being near the stop is not a
  reason to close, and no stop is tightened.
- **Anything conditional is an order now, or a note for the review.** The only
  later look today is the post-open review at about 10:05 ET; after it nothing
  runs until tomorrow. A decision that waits on the open or the 10:00 data goes
  in "For the post-open review" with its levels. Anything later is an order now:
  "if it holds X" is a resting limit at X, "if it breaks Y" a stop entry at Y. A
  plan that only lives in the prose never executes.
- **Respect the caps in the book state below.** They count resting entries as if
  filled. Plays are admitted highest conviction first and the rest are dropped,
  so the book state's room figures are what you have to work with.
- **Choose a risk tier, not a size.** Give entry, stop, target and `risk_pct`.
  Share count is derived from your stop and tier against live equity.
- **A change you only describe in prose does not happen.** Closing a position,
  or amending or cancelling a resting entry, must also appear in the `manage`
  array of the JSON block, including on a `no_trade` day. The stops shown in
  the book state below are the live resting orders.

Write the full prose brief as specified, then the JSON block. The prose is the
permanent record of your reasoning and is committed to a public repository, so
write it to be read months from now by someone checking whether your stated
reasoning matched what actually happened. That applies to what you pass on as
much as to what you trade.

Your probability estimates are scored against outcomes, on the bracket as you
submit it. "Your record" in the book state shows how they have held up so far.
Start each estimate from the base rate there and move off it only for reasons
you name: a number chosen to sit just above what the reward:risk needs carries
no information.

## What the record has shown so far

*As of 2026-11-09, 45 closed trades. Merged by the operator from the reviews. The
samples are small: each line is the working assumption, not a settled finding,
and "Your record" in the book state has the current figures.*

- **Managing positions has cost money.** Left alone, the 45 brackets would have
  made about 5R. As managed they made under 2R: moved stops gave up about 2.4R
  over 11 trades and closes by hand about 1.7R over 9. Hence the default of
  leaving the bracket as submitted.
- **Your probabilities have not told good ideas from bad.** Almost all sat
  between 0.30 and 0.47, on average exactly at breakeven for the reward:risk
  stated, and scored no better than saying the base rate every time (about 42%
  of 116 brackets reached target first). Start from the base rate.
- **Small probes did not pay.** Conviction-2 plays averaged -0.15R over 18
  trades and took slots, while the ideas you passed on averaged +0.10R over 80.
  Low-conviction ideas are now scored in the shadow book instead of traded.

## Your last post-open review (2026-12-02)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Wednesday 2026-12-02, 10:05 ET (16:05 Stockholm)

I'm adding one trade: an AMGN long at half risk, after a Wells Fargo upgrade I've now confirmed at its source. The GTLB long that the morning left for this review did not trigger. The SPY long keeps its bracket.

### 1. Since the open

- **Data:** nothing scheduled printed at 08:30 or 10:00 ET today. ADP (76k against 80k expected) was already known this morning. EIA crude inventories come at 10:30, after this review.
- **Indexes:** SPY opened at 737.95 and is at 740.04 (+0.1%). QQQ is −0.4%, DIA +1.0%, IWM +0.7%.
- **Rotation:** the morning's rotation got sharper.
  - Semis are leading lower. NVDA is −3.7% at 150.69, SMH −1.9%, and AMAT, LRCX, INTC and KLAC are each −2% to −4%. Reports tie the NVDA drop to lawmakers accusing Huang of "willful blindness".
  - Healthcare (XLV +1.9%), financials, energy and industrials are up.
- **What's new since the morning:**
  - GTLB faded its whole gap: it opened around 58.42–58.52 and is now at 51.87.
  - MDB kept falling after the open: it opened at 295.41 and is now at 281.94, −16.1%.
  - The Wells Fargo upgrade of AMGN is now confirmed at its source (CNBC, 07:08 ET), and the stock is holding at a 52-week high.

### 2. Fills, positions and resting entries

- **SPY long, 17 @ 721.96, last 740.04. Session 4 of 10. KEEP, bracket 692 / 760 unchanged.**
  - Invalidation 1, a daily VIX close above 32: **not met.** I couldn't verify VIX today. With SPY up 0.1%, nothing suggests stress anywhere near 32. Flagged as unverified.
  - Invalidation 2, FedWatch above 50% for a 50bp hike: **not met.** Two aggregators (KuCoin and Binance, quoting CME FedWatch) put it at about 9%.
  - SPY has no binary event of its own.
- **Resting entries:** none. Nothing filled since the morning.

### 3. The morning's plans

- **GTLB long: not triggered, dropped.** Two sources agree it is at 51.76–51.87 at 10:05, with a low of 51.64 and an open of 58.42–58.52 (Robinhood, StockAnalysis).
  - Condition (a), last trade 59.00 or higher: failed.
  - Condition (b), opening low 56.50 or higher: failed.
  - The price is also under the 53.90 stop the plan would have used. The morning's warnings proved right: mostly Hold ratings, and the post-Q2 rally faded too.
- **SPY:** nothing to do, as planned.
- **XLE:** unchanged pass. The 63.10 level was never touched (today's low is 63.52), and EIA comes after the review.
- **MDB:** unchanged pass. The 318 short limit is moot now that the stock is at 281.94 (section 5).
- **TLT:** unchanged pass. Payrolls on Friday decides it.

### 4. New plays

| Field | Value |
|---|---|
| Ticker | AMGN |
| Direction | Long |
| Catalyst | Wells Fargo upgraded Amgen to Overweight from Equal Weight and raised its target to $550 from $460 (analyst Mohit Bansal). CNBC timestamps it Dec 2, 07:08 ET. It is confirmed by TipRanks/The Fly and MarketBeat. |
| Thesis | It is a contrarian upgrade: only 13 of 37 analysts rate Amgen a buy, and the consensus target is about $437. Wells models 8% revenue growth a year for 2026–31 against the Street's 4.5%. The stock broke out above its 20-day high (481.21) to a 52-week high (484.07), while healthcare leads the rotation (XLV +1.9%, LLY +2.5%, VRTX +3.3%). Unlike GTLB, the move held through the open: AMGN is at the high of the day at 10:05. |
| Entry | Limit **482.00**. The last trade is 483.73–484.07, so this is a small pullback toward the 481.21 breakout level. |
| Stop | **468.00.** That is under today's low of 471.78 and the 473.58 open. Below it, most of the upgrade move is gone. It sits 14.00 under the entry, 1.17 ATR (ATR 11.98) and 2.9%. |
| Target | **507.00**, +25.00, **1.79R** |
| Risk tier | **0.5%.** Conviction 3. The stock has already moved 1.45 ATR on the catalyst, and a dazodalibep Phase 3 readout is due "by year-end" with no fixed date, which adds gap risk. |
| Time horizon | 3–10 sessions |
| Next earnings | About **2027-02-09**. That comes from one analyst calendar and is unconfirmed; last year Amgen reported on Feb 3. Either way it is far outside the window, so this is **not an event trade**. |
| Conviction | 3 |
| P(target first) | **0.39.** I started from the 36% base rate and a driftless 0.36 for a 1.79R bracket. I moved up 3 points because three things point the same way: a dated catalyst verified at source, a 52-week-high breakout that held after the open, and a sector rotation that is broad today. Value: 0.39 × 1.79 − 0.61 = **+0.09R** |
| Invalidation | Any one of: (a) Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna for myasthenia gravis, MariTide); (b) a broker downgrade of AMGN dated after Dec 2; (c) Wells Fargo withdraws or reverses the upgrade. |
| What I'd be wrong about | Most of an upgrade's effect lands on the day it is published. AMGN is already +3.7%, +43% for the year, and about 11% above the Street's average target. Buying at a 52-week high after a 1.45-ATR day risks being the last buyer. |

The morning passed on AMGN for two reasons. The upgrade was single-sourced (Cramer), and the stock was "a coverage change sitting near the 20-day high". The first reason no longer holds: CNBC carries the note and its timestamp. The second has resolved in the long's favour, because the stock broke out above that high and held it into 10:05. The edge is thin. I'm sizing it at 0.5% and leaving it to the bracket.

### 5. Passing on

| Idea | Levels | P | Value | Why not |
|---|---|---|---|---|
| **MDB short** (best short) | market 281.94, stop 306.00 (above today's high of 304.00), target 239.00, 1.78R | 0.30 | −0.17R | It has fallen 16% on the day, about 2.8 ATR. That is past the roughly 12% move options priced, and it sits at the 20-day low of 281.73. Snowflake reports tonight. I'd be chasing. |
| **GTLB short** | market 51.87, stop 56.00, target 45.00, 1.66R | 0.33 | −0.12R | The gap failed, but this would short a beat-and-raise with accelerating ARR after an 11% intraday drop. The ATR is unverified. |
| **PWR long** | market 686.37, stop 641.00 (under today's low of 644), target 768.00, 1.8R | 0.33 | −0.07R | The only reason I found is management's appearance at the UBS conference today, from one Investing.com report. It is 1 ATR above the prior 20-day high, so I'd be chasing. |
| MRNA | — | — | — | +8.3%, and I found no dated reason for it. A mover I can't explain is not a trade. |
| XLE, SMH, TLT | — | — | — | Nothing new since the morning. The morning's shadow levels stand. |

### 6. For tomorrow

- **Snowflake and Salesforce report tonight.** This matters for MDB and software. If MDB bounces to 300–304 tomorrow and stalls under today's 304 high, consider a short with a 316 stop and a 270 target. If the bounce holds, pass.
- **Thursday:** jobless claims (08:30 ET / 14:30 Stockholm) and ISM Services (10:00 / 16:00), plus Huang's Senate testimony, which touches semis.
- **Unchanged triggers:**
  - TLT short on payrolls of 150k or more with the 10-year closing at 5.10% or higher.
  - XLE limit at 63.10 only with a verified escalation.
- **AMGN:** leave the bracket alone. Close it only on the invalidation in section 4.

### Book state

- **Exposure:** if AMGN fills, gross is about 29% and net about +29% (caps 150% / ±100%). Healthcare is about +17% against the 40% sector cap.
- **Risk at stake:** about 0.99% of the 4.0% cap. 2 of 8 slots used.

```json
{
  "date": "2026-12-02",
  "no_trade": false,
  "session_note": "Rotation intensified after the open: semis -2 to -4% (NVDA -3.7%), healthcare/financials/energy up, SPY flat. GTLB faded its gap to 51.87 (conditions failed, no trade). Adding AMGN long at 0.5% on the Wells Fargo upgrade (CNBC 07:08 ET) with a 52-week-high breakout that held the open; SPY bracket unchanged.",
  "plays": [
    {
      "ticker": "AMGN",
      "direction": "long",
      "entry_type": "limit",
      "entry": 482.00,
      "stop": 468.00,
      "targets": [507.00],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.39,
      "earnings_date": "2027-02-09",
      "event_trade": false,
      "catalyst": "Wells Fargo upgraded AMGN to Overweight from Equal Weight, PT $550 from $460 (Mohit Bansal), CNBC 2026-12-02 07:08 ET; confirmed by TipRanks/The Fly and MarketBeat.",
      "thesis": "Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run.",
      "invalidation": "Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.",
      "bear_case": "Most of an upgrade's reaction lands on day one; AMGN is +3.7% today (1.45 ATR), +43% YTD and about 11% above the ~$437 consensus target, so the late buyer may be buying the top."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "MDB",
      "direction": "short",
      "entry_type": "market",
      "entry": 281.94,
      "stop": 306.00,
      "targets": [239.00],
      "p_target_first": 0.30,
      "reason": "Best short. Extended a further 4.6% after the open to -16.1% (~2.8 ATR, beyond the ~12% implied move), sitting on the 281.73 20-day low with SNOW earnings tonight; chasing, -0.17R."
    },
    {
      "ticker": "GTLB",
      "direction": "short",
      "entry_type": "market",
      "entry": 51.87,
      "stop": 56.00,
      "targets": [45.00],
      "p_target_first": 0.33,
      "reason": "Failed gap (open ~58.4, now 51.87), but shorting a beat-and-raise with accelerating net ARR after an 11% intraday drop with unverified ATR; -0.12R. Morning long conditions (>=59.00, low >=56.50) both failed."
    },
    {
      "ticker": "PWR",
      "direction": "long",
      "entry_type": "market",
      "entry": 686.37,
      "stop": 641.00,
      "targets": [768.00],
      "p_target_first": 0.33,
      "reason": "+5.2% with the only reason found being management's UBS conference appearance today (single Investing.com source); 1 ATR above the prior 20-day high, chasing; -0.07R."
    }
  ]
}
```

Sources:
- [StockAnalysis: GTLB quote, 10:05 ET](https://stockanalysis.com/stocks/gtlb/)
- [Robinhood: GTLB](https://robinhood.com/us/en/stocks/GTLB/)
- [Benzinga: GitLab +30% premarket](https://www.benzinga.com/trading-ideas/movers/26/12/63780271/why-gitlab-shares-are-trading-higher-by-over-30-here-are-20-stocks-moving-premarket)
- [Benzinga: Analysts raise forecasts on GitLab](https://www.benzinga.com/analyst-stock-ratings/price-target/26/12/63782144/these-analysts-boost-their-forecasts-on-gitlab-after-better-than-expected-q3-results)
- [Investing.com: Piper Sandler GitLab target $65](https://www.investing.com/news/analyst-ratings/gitlab-stock-price-target-raised-to-65-by-piper-sandler-on-strong-bookings-93CH-5061428)
- [Investing.com: GitLab, time for profit-taking?](https://uk.investing.com/news/stock-market-news/gitlab-stock-time-for-profittaking-after-a-27-postearnings-rally-93CH-5013838)
- [CNBC: Amgen upgraded by Wells Fargo, target $550](https://www.cnbc.com/2026/12/02/amgen-wells-fargo-upgrade-price-target.html)
- [TipRanks/The Fly: Amgen upgraded to Overweight at Wells Fargo](https://www.tipranks.com/news/the-fly/amgen-upgraded-to-overweight-from-equal-weight-at-wells-fargo-thefly-news)
- [MarketBeat: Amgen upgraded by Wells Fargo, 2026-12-02](https://www.marketbeat.com/instant-alerts/analyst-amgen-nasdaq-amgn-stock-rating-upgraded-by-wells-fargo-company-2026-12-02/)
- [StockAnalysis: AMGN quote, 10:05 ET](https://stockanalysis.com/stocks/amgn/)
- [Yahoo/SG: Amgen earnings analysis and next catalysts](https://sg.finance.yahoo.com/news/amgen-earnings-analysis-questions-answered-175844922.html)
- [SEC: Amgen Q3 2026 8-K](https://www.sec.gov/Archives/edgar/data/0000318154/000031815426000153/amgn-20260930earningsrelea.htm)
- [Amgen Q4 2025 results webcast notice (prior-year timing)](https://investors.amgen.com/news-releases/news-release-details/amgen-announces-webcast-2025-fourth-quarter-and-full-year)
- [Investing.com: Quanta Services at UBS conference](https://ca.investing.com/news/stock-market-news/quanta-services-at-ubs-conference-growth-story-broadens-beyond-ai-93CH-4990994)
- [Business Upturn: US stocks open mixed as Nasdaq falls](https://businessupturn.com/usa/money/us-markets/us-stocks-open-mixed-on-wednesday-as-nasdaq-falls/)
- [piqmarkets: S&P 500 and Nasdaq open lower as AI rebound fizzles](https://piqmarkets.com/story/s-p-500-and-nasdaq-open-lower-as-ai-rebound-fizzles)
- [24/7 Wall St: Stock market at the opening bell, Dec 2](https://247wallst.com/investing/2026/12/02/stock-market-today-dow-sp-500-and-nasdaq-in-focus-at-the-opening-bell-4/)
- [KuCoin: FedWatch 90.9% for 25bp ahead of ADP](https://www.kucoin.com/news/flash/u-s-small-nonfarm-payrolls-adp-data-to-be-released-tonight-at-21-15-25-basis-point-rate-hike-expected-at-90-9)
- [Binance Square: FedWatch 91.2% December hike](https://www.binance.com/en/square/post/394551967772631)
- [Yahoo Finance: Moderna quote and news](https://finance.yahoo.com/quote/MRNA/)
- [Stocktwits: MDB record decline (older)](https://stocktwits.com/news-articles/markets/equity/mdb-stock-sees-biggest-single-day-decline-on-record-wall-street-cuts-price-targets-on-slower-atlas-growth-and-cautious-outlook/cZdekxtRIPK)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Thursday 2026-12-03. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,122.28**
- Cash: $73,348.47
- Session P&L so far: -0.15% (new entries are blocked at -3.0%)
- Gross exposure: $29,774 (29% of equity, cap 150%)
- Net exposure: $+29,774 (+29%, cap +/-100%)
- Risk at stake (entry to stop): $1,013 (0.98% of equity, cap 4.0%) — 3.02% left for new plays
- Slots: 2 open + 0 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 480.51 | -54 (-0.3%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 733.85 | +202 (+1.6%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 2 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 5 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 155 | 50 | 92 | -0.03R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 60 | 42% |
| 35%-40% | 97 | 28% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 36% of 192 brackets reached target first. Your Brier score is 0.232; saying 36% every time scores 0.230. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |
| LOW | short | stop | -0.67R | $-343 | 37% |
| IWM | short | target | +1.67R | $+853 | 36% |
| AMZN | long | stop | -1.20R | $-303 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AMGN | 480.51 (08:49 sip) | -0.4% | 482.40 | 12.70 (2.6%) | 432.75-485.99 | +4.7% / +9.7% | +1.8% | 3.0M |
| SPY | 733.13 (08:49 sip) | -0.8% | 738.86 | 15.59 (2.1%) | 686.75-775.64 | +0.4% / -2.2% | +2.8% | 63.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 733.13 (08:49 sip) | -0.8% | 738.86 | 15.59 (2.1%) | 686.75-775.64 | +0.4% / -2.2% | +2.8% | 63.9M |
| QQQ | 663.02 (09:00 iex) | -0.5% | 666.26 | 21.21 (3.2%) | 606.23-701.45 | +0.9% / -5.0% | +4.4% | 61.8M |
| IWM | 275.06 (08:49 sip) | -0.7% | 276.97 | 5.76 (2.1%) | 256.32-286.17 | +1.4% / +0.2% | +3.7% | 27.8M |
| DIA | 508.18 (08:49 sip) | -0.9% | 512.61 | 8.81 (1.7%) | 479.40-536.00 | +0.5% / -0.3% | +2.6% | 4.0M |
| TLT | 80.14 (09:01 iex) | +0.4% | 79.80 | 0.82 (1.0%) | 78.80-82.48 | -1.0% / +0.4% | -1.7% | 40.5M |
| GLD | 343.80 (08:49 sip) | +2.5% | 335.41 | 8.31 (2.5%) | 313.96-380.18 | -3.7% / -8.3% | +3.1% | 10.9M |
| USO | 141.58 (08:49 sip) | -2.7% | 145.46 | 4.57 (3.1%) | 132.28-154.49 | +2.9% / -2.8% | +7.4% | 4.1M |
| SMH | 453.81 (08:49 sip) | -0.4% | 455.42 | 29.70 (6.5%) | 393.88-522.20 | -1.3% / -14.2% | +6.7% | 13.6M |
| XLK | 163.65 (08:49 sip) | -0.3% | 164.07 | 6.92 (4.2%) | 148.09-180.19 | -0.3% / -9.1% | +4.4% | 16.8M |
| XLF | 56.02 (08:49 sip) | -2.1% | 57.21 | 0.96 (1.7%) | 54.42-60.04 | +0.0% / +2.2% | +2.0% | 41.2M |
| XLE | 62.89 (08:49 sip) | -1.2% | 63.64 | 1.34 (2.1%) | 59.55-65.95 | +2.2% / -1.2% | +5.3% | 35.0M |
| XLV | 183.29 (08:49 sip) | -0.3% | 183.84 | 3.54 (1.9%) | 176.71-192.32 | -0.4% / +3.0% | -0.5% | 13.1M |
| XLI | 170.00 (08:49 sip) | -0.5% | 170.88 | 3.71 (2.2%) | 155.70-172.24 | +3.1% / +2.1% | +5.7% | 9.3M |
| XLY | 120.34 (08:49 sip) | -0.8% | 121.36 | 2.78 (2.3%) | 112.03-122.92 | +2.0% / +5.3% | +3.1% | 9.8M |
| XLP | 91.12 (08:49 sip) | -0.6% | 91.67 | 1.38 (1.5%) | 88.87-93.48 | +0.4% / +4.7% | -0.2% | 21.6M |
| XLU | 44.33 (08:35 sip) | -0.4% | 44.50 | 0.57 (1.3%) | 42.63-44.66 | +2.1% / +5.2% | +2.5% | 24.2M |
| XLB | 51.54 (08:49 sip) | -0.0% | 51.56 | 1.05 (2.0%) | 48.21-54.63 | +0.1% / +1.3% | +2.8% | 12.5M |
| XLRE | 43.66 (04:25 sip) | -0.3% | 43.79 | 0.64 (1.5%) | 42.40-45.34 | -0.3% / +2.6% | +0.8% | 7.8M |
| XLC | 108.78 (08:40 sip) | -1.6% | 110.57 | 2.60 (2.3%) | 99.75-111.35 | +4.0% / +2.6% | +5.9% | 7.1M |
| KRE | 66.98 (08:49 sip) | -2.1% | 68.45 | 1.26 (1.8%) | 68.14-75.80 | -3.6% / -3.4% | -1.9% | 15.4M |
| XHB | no trade today | - | 102.30 | 2.66 (2.6%) | 96.34-108.78 | +0.2% / +3.2% | +1.0% | 2.1M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 348.79 (08:49 sip) | -0.6% | 350.95 | 7.13 (2.0%) | 338.04-360.83 | -0.1% / +2.0% | -0.9% | 47.5M |
| MSFT | 468.10 (08:49 sip) | -1.8% | 476.54 | 15.65 (3.3%) | 468.06-558.07 | -6.4% / -7.9% | -3.9% | 29.8M |
| NVDA | 147.23 (09:05 iex) | -3.0% | 151.72 | 14.15 (9.3%) | 124.30-206.46 | -6.0% / -23.2% | -2.2% | 374.2M |
| AMZN | 258.61 (08:49 sip) | -1.5% | 262.47 | 10.33 (3.9%) | 235.96-275.34 | +0.9% / +2.7% | +4.0% | 50.4M |
| GOOGL | 289.05 (08:49 sip) | -0.9% | 291.63 | 12.54 (4.3%) | 262.73-304.97 | +2.3% / -7.0% | +4.5% | 39.7M |
| META | 634.30 (08:49 sip) | -1.9% | 646.30 | 23.99 (3.7%) | 558.68-655.75 | +4.3% / -3.1% | +9.6% | 16.7M |
| TSLA | 420.85 (09:02 iex) | -0.9% | 424.59 | 19.59 (4.6%) | 338.15-427.86 | +10.3% / +11.5% | +10.4% | 35.8M |
| AVGO | 340.00 (08:49 sip) | -0.1% | 340.36 | 20.74 (6.1%) | 278.00-369.82 | +4.2% / +0.6% | +13.0% | 32.7M |
| AMD | 460.34 (08:49 sip) | +0.6% | 457.75 | 43.91 (9.6%) | 370.40-594.00 | -4.0% / -14.7% | +10.8% | 46.2M |
| ORCL | 105.64 (08:49 sip) | -1.4% | 107.19 | 7.21 (6.7%) | 99.34-130.77 | -6.6% / -15.4% | -2.1% | 34.6M |
| NFLX | 59.12 (08:49 sip) | -1.8% | 60.20 | 1.93 (3.2%) | 56.56-67.49 | -1.9% / -7.8% | +2.3% | 38.4M |
| CRM | 174.75 (08:49 sip) | -9.2% | 192.37 | 8.17 (4.2%) | 179.91-234.36 | -5.3% / -13.5% | -0.5% | 7.7M |
| JPM | 317.70 (08:49 sip) | -2.3% | 325.10 | 7.51 (2.3%) | 309.18-359.80 | -1.6% / -2.4% | +2.5% | 7.3M |
| GS | 828.49 (08:49 sip) | -2.2% | 846.95 | 29.56 (3.5%) | 768.19-928.50 | -1.5% / -3.8% | +5.7% | 2.6M |
| BAC | 46.90 (08:49 sip) | -3.3% | 48.50 | 1.07 (2.2%) | 46.88-53.02 | -1.9% / -5.6% | -0.1% | 35.1M |
| XOM | 160.99 (08:45 sip) | -1.3% | 163.06 | 3.57 (2.2%) | 156.67-173.51 | -0.0% / -3.0% | +3.1% | 15.4M |
| CVX | 213.20 (08:40 sip) | -1.1% | 215.67 | 4.40 (2.0%) | 204.31-221.17 | +2.0% / +0.7% | +3.3% | 8.8M |
| LLY | 1,409.00 (08:49 sip) | -0.1% | 1,410.55 | 38.35 (2.7%) | 1,331.60-1,475.25 | +1.0% / +8.5% | +0.2% | 3.2M |
| UNH | 360.90 (08:49 sip) | +0.5% | 359.25 | 15.94 (4.4%) | 319.13-416.02 | -3.9% / -6.6% | +5.1% | 7.9M |
| JNJ | 267.17 (08:49 sip) | -0.1% | 267.53 | 6.24 (2.3%) | 263.37-288.81 | -2.5% / +0.3% | -3.2% | 8.6M |
| WMT | 125.15 (08:49 sip) | -1.2% | 126.64 | 2.85 (2.2%) | 123.03-133.19 | -1.1% / +5.8% | -4.3% | 26.0M |
| COST | 1,081.60 (08:49 sip) | -0.8% | 1,090.29 | 16.68 (1.5%) | 1,000.40-1,101.30 | +2.3% / +10.3% | -0.1% | 2.7M |
| HD | 352.25 (08:49 sip) | -0.5% | 354.00 | 8.80 (2.5%) | 328.15-361.27 | +1.9% / +10.6% | +0.7% | 5.5M |
| CAT | 591.25 (08:49 sip) | +0.9% | 586.16 | 26.12 (4.5%) | 508.11-613.57 | +3.0% / -13.9% | +8.4% | 3.9M |
| BA | 172.16 (08:49 sip) | -0.4% | 172.90 | 5.13 (3.0%) | 155.56-179.19 | +2.6% / -3.6% | +5.7% | 7.1M |
| DAL | 82.76 (08:49 sip) | +0.1% | 82.71 | 2.87 (3.5%) | 79.64-92.52 | -3.6% / -0.1% | -2.1% | 5.7M |
| UAL | 106.88 (08:35 sip) | -0.1% | 106.99 | 4.67 (4.4%) | 100.28-122.08 | -2.7% / -0.5% | -0.8% | 5.1M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| NET | 357.26 (08:49 sip) | +8.3% | 329.98 | 21.24 (6.4%) | 233.62-338.07 | +11.3% / +4.6% | +14.9% | 4.3M |
| PANW | 437.51 (08:49 sip) | +8.1% | 404.58 | 22.93 (5.7%) | 301.28-411.85 | +16.9% / +10.0% | +14.6% | 8.4M |
| CRWD | 257.28 (09:02 iex) | +7.5% | 239.25 | 15.40 (6.4%) | 194.70-256.73 | +5.8% / -2.0% | +13.5% | 12.3M |
| OKTA | 224.95 (08:55 iex) | +6.9% | 210.34 | 15.64 (7.4%) | 164.18-223.49 | +9.9% / +3.9% | +6.2% | 3.9M |
| ZS | 283.00 (08:49 sip) | +6.8% | 264.94 | 16.73 (6.3%) | 180.47-265.60 | +23.6% / +21.0% | +14.4% | 3.8M |
| BIIB | 275.61 (08:49 sip) | +6.1% | 259.67 | 7.73 (3.0%) | 240.00-269.98 | +2.0% / +6.9% | -3.5% | 1.1M |
| FTNT | 156.58 (08:49 sip) | +5.9% | 147.84 | 6.59 (4.5%) | 118.62-148.65 | +13.2% / -5.8% | +11.6% | 5.2M |
| IBM | 266.04 (08:49 sip) | +5.3% | 252.66 | 7.02 (2.8%) | 222.74-256.81 | +4.7% / +6.6% | +7.2% | 4.4M |
| MSTR | 71.52 (09:02 iex) | -14.8% | 83.97 | 7.96 (9.5%) | 70.37-146.07 | -16.9% / -35.4% | +8.3% | 23.0M |
| DXCM | 74.96 (08:49 sip) | -11.9% | 85.09 | 2.82 (3.3%) | 78.75-90.25 | +2.9% / +2.0% | +0.5% | 3.8M |
| COIN | 97.00 (08:49 sip) | -10.3% | 108.10 | 7.31 (6.8%) | 94.88-153.33 | -9.4% / -29.2% | +5.6% | 8.7M |
| HOOD | 70.05 (09:03 iex) | -7.1% | 75.42 | 4.87 (6.5%) | 61.26-88.79 | +1.8% / -18.1% | +14.9% | 19.6M |
| DG | 127.50 (08:49 sip) | -4.4% | 133.32 | 4.26 (3.2%) | 130.05-144.61 | -1.9% / +2.0% | -3.8% | 2.4M |
| WDAY | 169.90 (08:40 sip) | -3.5% | 176.15 | 7.88 (4.5%) | 169.85-208.74 | -4.8% / -7.6% | -1.7% | 2.4M |
| SOFI | 13.30 (09:00 iex) | -3.5% | 13.78 | 0.74 (5.3%) | 11.95-17.74 | -5.9% / -9.8% | +7.2% | 48.8M |
| ABT | 102.50 (08:49 sip) | -3.4% | 106.08 | 2.83 (2.7%) | 102.00-117.07 | -1.3% / +1.8% | +0.7% | 7.8M |
