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

## Your last post-open review (2026-12-28)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Monday 2026-12-28, 10:05 ET / 16:05 Stockholm (ET+6)

**Summary:** I'm changing nothing. Neither of this morning's limit orders has filled, nothing has happened that would cancel either one, and I found no new trade worth adding. Risk at stake stays at 1.0% of equity, and the daily loss limit has not triggered (session P&L +0.00%).

### 1. Since the open

**Market.** The market opened about where futures said it would:
- SPY opened at 736.54 and is now 735.95 (−0.6%). QQQ is −0.9%.
- Chips have recovered most of their pre-market losses. SMH was −2.2% pre-market; it opened at 442.50 and is now 445.34 (−0.7%).
- The 10-year yield eased to about 5.015% and Brent slipped to $90.5 (Euronews).
- The only scheduled data was the 08:30 advance goods-trade and inventories release. I couldn't find the figures, and nothing suggests it moved the tape. The Dallas Fed survey comes out at 10:30, after this review.

**News.** Nothing new on the two stories behind this morning's plays:
- **Cuba:** no Cuban retaliation, no new US strike and no cruise-line itinerary change. Officials say "no further strikes were planned", and Havana has played down any retaliation. American Airlines has cancelled its Cuba flights, but that doesn't affect cruise lines.
- **OpenAI:** I found no response from OpenAI to the FT report, and no correction from the FT.

**What changed since the morning:** the AI sell-off and the cruise-line selloff have both partly reversed since the open.

### 2. Fills, positions and resting entries

- **Open positions:** none.
- **CCL long, limit 28.90 (stop 27.55, target 30.45): keep.** It hasn't filled. It opened at 29.50, its low is 29.33 and it now trades at 29.82, so the gap is fading. None of the three invalidation conditions has happened: no Cuban military action, no further US strikes, no cancelled or rerouted sailings.
- **ORCL short, limit 118.20 (stop 124.30, target 108.40): keep.** It hasn't filled. It opened at 117.10, its high is 117.80 and it now trades at 116.51. There has been no refutation, no funding round and no FT correction. With chips recovering, a bounce into 118.20 is still possible, which is what the limit is waiting for.

### 3. The morning's plans

1. **CCL: not triggered, limit left in place.** There was no escalation headline. CCL trades above 29.60, and the morning's rule for that case was to leave the limit and not chase.
2. **ORCL: not triggered, limit left in place.** There was no refutation, and ORCL never broke below 113.
3. **Data before 10:05:** nothing to act on, as the morning expected.

### 4. New plays

None. I checked each of today's big movers for a dated catalyst and found none I could use:
- **MRNA (−8.1%):** reports call it profit-taking and "sell the news". It is up about 750% this year after the FDA's priority review, and Deutsche Bank's sell call dates from Dec 3. There's no new event today.
- **DLTR (+4.4%), TSLA (−3.1%), SHOP (−4.6%), RIVN (−4.8%):** I found no report dated today for any of them.
- **TER, LRCX and ASML (up 2–3.5%):** this looks like a rebound after their export-bill losses from Dec 21–24. I found no story explaining today's move.
- **NCLH (−4.1%):** the same Cuba trade as CCL (see section 5).

None of these has a catalyst I could verify, so none is a trade.

### 5. Passing on

- **NCLH long:** buy limit 17.40, stop 16.45 (under the 16.61 20-day low), target 18.35. P = 0.47 at 1.0R, so expected value is −0.06R. It's the same Cuba bet as CCL, the stock is more indebted, and at 1:1 it loses money on my own odds.
- **MRNA short:** at market 230.53, stop 251.50 (above the 250.86 prior close), target 209.00 (near the 208.51 20-day low). P = 0.45 at 1.03R, so expected value is −0.09R. It has no dated catalyst, moves 7.4% a day on average, and an unexplained gap is not a setup.

### 6. For tomorrow

- **CCL:** if it trades above 30.45 without filling, the overreaction has unwound without us, so cancel the limit. Close or cancel at once on any of the three invalidation headlines.
- **ORCL:** if it trades below 108.40 without filling, cancel. Close or cancel at once if OpenAI or the FT refutes or corrects the report.
- **Order expiry:** both orders will be cancelled automatically before the Jan 1 holiday. The FOMC minutes come out Wednesday at 14:00 ET (20:00 Stockholm), which is general market risk, not a reason to act on either order.
- **Book once both fill:** gross about 21% of equity, net about +1%, risk 1.0% against the 4.0% cap, 2 of 8 slots used.

```json
{
  "date": "2026-12-28",
  "no_trade": true,
  "session_note": "Open matched futures (SPY -0.6%, SMH recovering from -2.2% to -0.7%); no Cuba escalation, no OpenAI/FT refutation, so both morning limits (CCL 28.90 long, ORCL 118.20 short) stand unfilled and unchanged. No mover had a verifiable dated catalyst. Would act on: CCL/ORCL invalidation headlines (cancel), or a verified dated catalyst on a large-cap mover.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "NCLH",
      "direction": "long",
      "entry_type": "limit",
      "entry": 17.40,
      "stop": 16.45,
      "targets": [18.35],
      "p_target_first": 0.47,
      "reason": "Same Cuba-overreaction fade as the resting CCL limit, in the more indebted name; 1.0R at 0.47 is negative EV and would double one view."
    },
    {
      "ticker": "MRNA",
      "direction": "short",
      "entry_type": "market",
      "entry": 230.53,
      "stop": 251.50,
      "targets": [209.00],
      "p_target_first": 0.45,
      "reason": "-8% with no dated catalyst (profit-taking after ~750% YTD run per Tickeron/Investing.com); 7.4% ATR gap risk; ~1R at 0.45 is negative EV."
    }
  ]
}
```

Sources:
- [StockAnalysis: Cruise and airline stocks fall after Cuba strike](https://stockanalysis.com/news/cruise-airline-stocks-fall-cuba-strike/)
- [The Walking Cruiser: US strikes Cuba, is your cruise affected?](https://www.thewalkingcruiser.com/post/us-strikes-cuba-caribbean-cruises)
- [The Company Chronicle: Royal Caribbean and Carnival sink on Cuba strike](https://thecompanychronicle.com/story/cruise-stocks-fall-cuba-strike-december-28-2026)
- [NBC live updates: US launches 'precision' strike against Cuba](https://www.nbcnews.com/world/cuba/live-blog/live-updates-us-launches-precision-strike-cuba-trump-rcna616709)
- [CNBC: Trump says US launched a 'precision strike' against Cuba](https://www.cnbc.com/2026/12/28/cuba-precision-strike-trump-missile.html)
- [PBS: Trump says US has launched strikes on Cuba](https://www.pbs.org/newshour/politics/trump-says-u-s-has-launched-strikes-on-cuba-after-months-of-rising-tensions)
- [Euronews: Wall Street slips and dollar rises after US strikes on Cuba](https://www.euronews.com/2026/12/28/wall-street-slips-and-dollar-rises-after-us-strikes-on-cuba)
- [CNBC live updates, Dec 28](https://www.cnbc.com/2026/12/27/stock-market-today-live-updates.html)
- [Yahoo Finance live blog, Dec 28](https://finance.yahoo.com/markets/live/stock-market-today-monday-december-28-dow-sp-500-nasdaq-cuba-strike-143308358.html)
- [Yahoo/FT: OpenAI revenue growth slows as Q4 misses targets](https://ca.finance.yahoo.com/news/openai-revenue-growth-slows-q4-055012277.html)
- [Seeking Alpha: OpenAI misses internal Q4 revenue targets](https://seekingalpha.com/news/4686772-openai-misses-internal-q4-revenue-targets-as-growth-slows-ahead-of-ipo---report)
- [24/7 Wall St.: Nebius and CoreWeave fall 4% on OpenAI report](https://247wallst.com/investing/2026/12/28/nebius-and-coreweave-fall-4-as-openai-reportedly-misses-its-internal-fourth-quarter-target-and-burns-billions-in-cash/)
- [FinanceFeeds: Oracle says OpenAI contract fully funded (Nov 23; not new)](https://financefeeds.com/orcl-stock-openai-contract-fully-funded/)
- [Tickeron: Why is MRNA down today](https://tickeron.com/blogs/why-is-moderna-mrna-stock-down-7-76-today-79458/)
- [Investing.com: Why is Moderna stock sliding today](https://uk.investing.com/news/stock-market-news/why-is-moderna-stock-sliding-today-93CH-5052743)
- [Kalkine: Chip-equipment makers and the export bill](https://kalkine.com/news/technology/why-chip-equipment-makers-are-bearing-the-brunt-of-the-export-bill)
- [CTOL: Congress passes chip export controls](https://www.ctol.digital/news/us-chip-export-controls-s6088-semiconductor-stocks-china-retaliation/)
- [FX Leaders: Tesla struggles below $400](https://www.fxleaders.com/news/2026/12/28/tesla-stock-forecast-tsla-struggles-below-400-as-fsd-and-sales-improve/)
- [Journal Arta: Dollar Tree gains 1.04% (Dec 23)](https://journalarta.com/en/2026/12/23/dollar-tree-gains-1-04-as-revenue-growth-outruns-profit/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Tuesday 2026-12-29. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$102,909.89**
- Cash: $102,909.89
- Session P&L so far: +0.00% (new entries are blocked at -3.0%)
- Gross exposure: $20,940 (20% of equity, cap 150%)
- Net exposure: $+1,082 (+1%, cap +/-100%)
- Risk at stake (entry to stop): $1,027 (1.00% of equity, cap 4.0%) — 3.00% left for new plays
- Slots: 0 open + 2 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.20 | limit | 124.30 | 108.40 | 2026-12-28 |
| CCL | long | 381 | 28.90 | limit | 27.55 | 30.45 | 2026-12-28 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 226 | 62 | 135 | -0.07R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 10 | 30% |
| 30%-35% | 99 | 33% |
| 35%-40% | 108 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 251 brackets reached target first. Your Brier score is 0.219; saying 33% every time scores 0.220.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| LYFT | short | close | +0.74R | $+383 | 33% |
| BA | short | stop | -1.00R | $-519 | 35% |
| AMGN | long | stop | -0.94R | $-475 | 39% |
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| ORCL | 117.87 (08:49 sip) | +0.1% | 117.71 | 5.60 (4.8%) | 92.27-126.00 | +8.4% / +1.0% | -2.3% | 37.1M |
| CCL | 29.85 (08:49 sip) | -0.2% | 29.92 | 1.00 (3.4%) | 28.02-31.77 | +1.4% / +3.8% | -4.3% | 19.8M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 738.35 (08:49 sip) | -0.0% | 738.58 | 11.39 (1.5%) | 685.53-740.47 | +2.4% / +0.4% | +1.5% | 52.1M |
| QQQ | 676.95 (08:49 sip) | -0.3% | 678.67 | 14.35 (2.1%) | 625.25-683.49 | +3.2% / +1.2% | +0.3% | 43.9M |
| IWM | 266.79 (08:49 sip) | -0.2% | 267.21 | 4.09 (1.5%) | 255.45-277.13 | -0.1% / -1.5% | +0.1% | 22.8M |
| DIA | 503.45 (08:45 sip) | -0.1% | 504.08 | 6.65 (1.3%) | 474.51-512.99 | +1.2% / -0.7% | +1.8% | 2.6M |
| TLT | 79.36 (08:49 sip) | -0.4% | 79.67 | 0.61 (0.8%) | 79.30-82.08 | -0.9% / -0.8% | -0.8% | 33.4M |
| GLD | 329.12 (08:49 sip) | +0.0% | 329.02 | 6.19 (1.9%) | 326.61-352.91 | -2.5% / -6.2% | -1.5% | 8.4M |
| USO | 134.89 (08:45 sip) | -0.5% | 135.50 | 3.62 (2.7%) | 126.79-146.56 | -0.8% / -6.6% | -0.8% | 2.4M |
| SMH | 447.74 (08:49 sip) | -0.9% | 451.71 | 18.90 (4.2%) | 408.18-472.50 | +2.2% / -4.6% | -3.7% | 9.2M |
| XLK | 167.04 (08:40 sip) | -0.2% | 167.34 | 4.45 (2.7%) | 151.71-169.67 | +3.5% / -0.6% | -0.4% | 11.8M |
| XLF | 56.03 (08:20 sip) | +0.1% | 55.98 | 0.76 (1.4%) | 52.29-57.34 | +1.3% / -0.1% | +2.3% | 37.9M |
| XLE | 62.56 (08:45 sip) | +0.4% | 62.30 | 1.18 (1.9%) | 56.33-63.81 | +2.4% / -1.0% | +4.4% | 29.4M |
| XLV | 181.24 (08:40 sip) | -0.1% | 181.35 | 2.50 (1.4%) | 172.85-185.79 | +0.6% / -0.1% | +2.3% | 10.6M |
| XLI | 169.37 (08:45 sip) | -0.2% | 169.66 | 2.59 (1.5%) | 157.79-172.47 | +2.1% / +2.3% | +2.6% | 8.1M |
| XLY | 118.49 (07:05 sip) | -0.0% | 118.51 | 1.75 (1.5%) | 112.24-121.54 | +1.0% / +1.2% | +0.9% | 7.0M |
| XLP | 89.18 (08:00 sip) | -0.1% | 89.29 | 1.20 (1.3%) | 86.06-92.81 | +0.2% / +0.2% | +1.2% | 15.1M |
| XLU | 43.69 (07:05 sip) | +0.1% | 43.63 | 0.60 (1.4%) | 41.33-44.54 | +1.4% / +1.7% | +2.4% | 20.3M |
| XLB | 49.96 (08:49 sip) | +0.2% | 49.87 | 0.85 (1.7%) | 46.95-52.53 | +0.0% / -1.6% | +2.7% | 11.3M |
| XLRE | 45.15 (08:10 sip) | -0.1% | 45.18 | 0.55 (1.2%) | 42.71-45.29 | +3.3% / +4.4% | +3.0% | 6.8M |
| XLC | 116.93 (08:40 sip) | -0.1% | 117.00 | 2.09 (1.8%) | 106.66-118.09 | +5.0% / +8.7% | +3.0% | 6.3M |
| KRE | 61.49 (08:25 sip) | +0.0% | 61.48 | 1.09 (1.8%) | 59.42-70.08 | -2.9% / -9.5% | +1.3% | 24.6M |
| XHB | no trade today | - | 95.73 | 2.01 (2.1%) | 94.22-104.44 | -3.1% / -4.0% | -0.0% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 344.10 (08:49 sip) | +0.1% | 343.76 | 6.33 (1.8%) | 323.20-359.44 | +0.3% / -0.5% | +1.8% | 43.3M |
| MSFT | 465.48 (08:49 sip) | +0.4% | 463.73 | 13.10 (2.8%) | 418.67-495.90 | +1.9% / -6.1% | +2.6% | 27.1M |
| NVDA | 142.13 (09:04 iex) | +0.2% | 141.85 | 6.51 (4.6%) | 118.25-159.72 | +3.4% / -14.3% | +0.4% | 260.9M |
| AMZN | 273.42 (08:49 sip) | -0.2% | 274.04 | 6.08 (2.2%) | 245.56-275.60 | +5.1% / +6.2% | +3.7% | 39.9M |
| GOOGL | 290.02 (08:49 sip) | -0.0% | 290.16 | 8.05 (2.8%) | 259.00-301.45 | +2.4% / -0.4% | +2.7% | 34.0M |
| META | 728.03 (08:49 sip) | -0.1% | 729.11 | 22.77 (3.1%) | 621.33-744.64 | +7.7% / +12.5% | +2.3% | 14.0M |
| TSLA | 384.55 (08:49 sip) | -0.3% | 385.83 | 14.41 (3.7%) | 343.60-430.50 | +0.3% / +0.6% | -1.9% | 33.7M |
| AVGO | 401.25 (08:49 sip) | -0.7% | 404.12 | 16.93 (4.2%) | 300.20-404.65 | +13.8% / +19.3% | +3.5% | 33.7M |
| AMD | 478.20 (08:53 iex) | -1.2% | 484.13 | 28.72 (5.9%) | 402.69-515.64 | +6.0% / +0.1% | -5.6% | 24.5M |
| ORCL | 117.87 (08:49 sip) | +0.1% | 117.71 | 5.60 (4.8%) | 92.27-126.00 | +8.4% / +1.0% | -2.3% | 37.1M |
| NFLX | 64.42 (08:49 sip) | -0.3% | 64.60 | 1.91 (3.0%) | 57.93-65.75 | +5.8% / +3.8% | +5.0% | 40.5M |
| CRM | 157.20 (08:49 sip) | +0.7% | 156.03 | 5.26 (3.4%) | 152.72-197.34 | -7.8% / -21.6% | -1.0% | 10.4M |
| JPM | 311.85 (08:49 sip) | +0.1% | 311.42 | 6.14 (2.0%) | 288.09-329.91 | +0.7% / -3.9% | +2.4% | 8.4M |
| GS | 816.00 (08:49 sip) | -0.2% | 817.37 | 18.19 (2.2%) | 770.09-859.20 | +0.6% / -3.9% | -0.7% | 2.1M |
| BAC | 47.26 (08:49 sip) | +0.1% | 47.23 | 0.96 (2.0%) | 43.55-49.02 | +1.6% / -2.4% | +1.4% | 45.2M |
| XOM | 161.95 (08:49 sip) | +0.3% | 161.40 | 3.20 (2.0%) | 145.68-166.03 | +2.3% / -2.4% | +4.6% | 14.2M |
| CVX | 214.00 (08:49 sip) | +0.4% | 213.21 | 4.18 (2.0%) | 190.45-217.83 | +3.2% / -0.1% | +6.3% | 8.1M |
| LLY | 1,343.99 (08:49 sip) | -0.2% | 1,346.24 | 26.77 (2.0%) | 1,285.35-1,451.26 | -1.5% / -1.3% | +2.4% | 3.0M |
| UNH | 355.00 (08:49 sip) | -0.1% | 355.21 | 9.08 (2.6%) | 325.25-370.14 | +1.4% / -4.9% | +2.3% | 6.0M |
| JNJ | 258.89 (08:40 sip) | -0.1% | 259.13 | 4.88 (1.9%) | 249.91-276.59 | -0.6% / -2.8% | +2.0% | 7.7M |
| WMT | 124.18 (08:49 sip) | -0.1% | 124.33 | 2.13 (1.7%) | 118.28-132.74 | +0.1% / -0.1% | +2.1% | 24.2M |
| COST | 1,050.01 (08:35 sip) | -0.3% | 1,053.08 | 16.78 (1.6%) | 997.06-1,118.45 | -0.6% / +1.4% | +1.2% | 2.3M |
| HD | 329.47 (07:00 sip) | -0.6% | 331.55 | 5.62 (1.7%) | 323.23-363.36 | -2.9% / -1.7% | -0.2% | 4.1M |
| CAT | 584.00 (08:49 sip) | -0.4% | 586.31 | 17.28 (2.9%) | 528.00-604.67 | +3.3% / -2.0% | +2.7% | 3.2M |
| BA | 161.65 (08:49 sip) | -0.1% | 161.74 | 4.11 (2.5%) | 147.97-177.80 | -0.1% / -4.3% | +3.5% | 7.9M |
| DAL | 83.25 (08:35 sip) | -0.4% | 83.58 | 2.65 (3.2%) | 78.04-87.09 | +1.7% / +1.0% | +2.4% | 5.5M |
| UAL | 107.71 (08:49 sip) | -0.4% | 108.10 | 4.18 (3.9%) | 98.68-114.00 | +1.5% / +1.3% | +1.2% | 3.7M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| YUM | 169.56 (08:40 sip) | +2.3% | 165.72 | 3.05 (1.8%) | 161.98-171.65 | -0.5% / +2.9% | +0.0% | 1.9M |
| OKTA | 235.60 (08:45 sip) | +2.0% | 230.97 | 11.78 (5.1%) | 190.00-244.99 | +7.0% / +13.4% | +3.2% | 3.8M |
| CRWD | 263.68 (08:49 sip) | +1.7% | 259.28 | 11.87 (4.6%) | 221.01-278.37 | +5.0% / +8.4% | +1.6% | 11.0M |
| ZS | 294.50 (08:49 sip) | +1.6% | 289.85 | 12.91 (4.5%) | 244.50-309.58 | +5.3% / +20.0% | +1.9% | 2.4M |
| NOW | 80.68 (08:49 sip) | +1.3% | 79.62 | 2.90 (3.6%) | 74.24-92.30 | -2.8% / -21.7% | +0.2% | 19.3M |
| HCA | 519.83 (08:49 sip) | +1.2% | 513.82 | 12.52 (2.4%) | 448.10-518.98 | +6.4% / +6.7% | +4.8% | 1.3M |
| NET | 398.00 (08:49 sip) | +1.1% | 393.82 | 22.79 (5.8%) | 303.64-400.31 | +9.4% / +22.6% | +5.1% | 6.1M |
| FTNT | 204.80 (08:45 sip) | +1.0% | 202.79 | 8.99 (4.4%) | 140.42-204.50 | +14.8% / +29.7% | +6.8% | 6.5M |
| DG | 141.12 (08:40 sip) | -2.3% | 144.42 | 3.89 (2.7%) | 126.71-145.08 | +4.6% / +6.4% | +2.3% | 2.9M |
| TER | 223.68 (08:45 sip) | -1.9% | 228.06 | 14.51 (6.4%) | 209.00-260.50 | -1.8% / -9.6% | -7.1% | 3.2M |
| SNDK | 86.15 (09:01 iex) | -1.8% | 87.70 | 7.23 (8.2%) | 82.11-106.48 | -3.2% / -21.4% | -5.0% | 107.6M |
| INTC | 57.46 (08:49 sip) | -1.7% | 58.44 | 3.10 (5.3%) | 51.27-63.92 | +2.2% / -8.9% | -0.6% | 91.9M |
| KLAC | 139.43 (08:49 sip) | -1.6% | 141.76 | 7.83 (5.5%) | 132.65-156.90 | -1.1% / -3.7% | -7.2% | 10.8M |
| LRCX | 183.03 (08:49 sip) | -1.6% | 185.93 | 10.61 (5.7%) | 171.21-214.38 | -1.8% / -11.7% | -5.7% | 12.1M |
| PINS | 20.20 (08:35 sip) | -1.5% | 20.51 | 0.85 (4.2%) | 18.53-22.34 | +0.8% / +2.2% | +3.7% | 13.1M |
| AMAT | 299.45 (08:49 sip) | -1.5% | 303.99 | 17.12 (5.6%) | 289.95-350.12 | -3.6% / -12.4% | -7.4% | 7.3M |
