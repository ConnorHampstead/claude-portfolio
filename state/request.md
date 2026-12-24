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

## Your last post-open review (2026-12-23)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Wednesday 2026-12-23, 10:05 ET (16:05 Stockholm)

**No new trades and nothing to manage.** The one trade the morning set up for this review was a KBH short. It needed both a weak housing print and KBH below its 52-week low of 37.38. The print qualified but KBH did not: it is trading at 38.91, up on the day. The GILD and VST limit orders stay as they are.

### 1. Since the open

- **New home sales came in far below forecast.** Census reports November at **562k against 650k expected**, down 11.1% on the month and 25.8% on the year. October was revised down from 701k to 632k. I checked this on the Census page itself.
- **Homebuilders ignored it.**
  - XHB, the homebuilder ETF, is +0.3% at 95.11.
  - KBH is at 38.91, +0.5% on the 38.70 prior close. It traded 38.55–39.53, about 3% above the 37.75 it showed pre-market.
- **Indexes opened mixed and turned slightly up.** SPY is +0.2% and QQQ +0.5%.
- **Chips bounced, but SMH is flat.** It opened at 438.33, dipped to 436.88 and is now 443.21 (−0.1%). AVGO is +1.9% and NVDA +0.8%.
- **The chip bill is still undecided.** I found no signing or veto reported today. Trump has said he "just got it", so he has 10 days to sign or veto.
- **Oil is down again:** USO −4.0%.

Compared with the morning brief, the only new fact is the housing print, and the market has rejected it.

### 2. Fills, positions and resting entries

- **Nothing filled and there are no open positions.**
- **GILD limit long at 159.00 (stop 154.40, target 167.00): keep.**
  - Last price is 161.69. Today's low of 161.45 is still above the limit.
  - I found no news today, so the invalidation has not happened.
- **VST limit long at 142.50 (stop 135.30, target 157.50): keep.**
  - Last price is 150.50 (+1.5%), above its 20-day high of 149.78, so the stock is running away from the order rather than pulling back to it.
  - I found no news today beyond the Cogentrix acquisition closing. The level still describes the trade I want.
- **Both orders will be cleared before the Dec 25 holiday anyway.**
- **Daily loss limit:** session P&L is +0.00%, so it has not triggered.

### 3. The morning's plans

1. **KBH short (needed new home sales ≤600k and KBH below 37.38): not triggered.** The first condition is met at 562k. The second is not: KBH is at 38.91, 1.53 above the trigger. A stock that rises on its own earnings miss and then on a −11% sector print is being bought. I'm not shorting into that.
2. **XHB below 94.22: not triggered.** XHB is at 95.11, with a low today of 94.84.
3. **Chip bill: no decision has been announced, so nothing to act on.** The plan of not chasing either way stands.
4. **GILD and VST: no action, as planned.** GILD is under 162, so the "don't chase above 162" line doesn't come into play.

### 4. New plays

None.
- **Biggest movers:**
  - MOS is +4.3% and MRNA −3.9%. I searched both and found no dated reason for either, so neither is a trade.
  - Yahoo's live blog says rare-earth miners are up on the Reuters China report. MP was +8% there, but that is the morning's chase-a-gap pass.
- **Chips:** the bounce in AVGO and NVDA has no new catalyst I could verify. I couldn't confirm the reported $250B SpaceX–Nvidia figure; the reports I did find give $40–51B. The chip bill is still a decision I can't predict.
- **Homebuilders:** the housing print is new information, but the price reaction goes against a short.

### 5. Passing on

I logged both breakdown shorts below as sell stops, so they are scored on the levels I would actually use.

| Idea | Entry | Stop | Target | R | P(target first) | EV |
|---|---|---|---|---|---|---|
| **KBH short** | sell stop 37.30, under the 37.38 low | 39.90 | 32.10 | 2.0R | 0.27 | −0.19R |
| **XHB short** | sell stop 93.90, under the 94.22 20-day low | 96.60 (1.2× its daily range) | 88.50 | 2.0R | 0.28 | −0.16R |

- **Why both probabilities sit under the 34% base rate:**
  - Buyers absorbed the worst news this group could get today: a 562k print, a big downward revision, and KBH's Q1 margin guide of 11.2–12.8%.
  - The seasonally strong Santa window starts tomorrow.
  - KBH is probably trading below book value, so a short squeeze is a real risk.
- **MOS long and MRNA short:** I couldn't find a dated reason for either move, so I set no levels.
- **SMH, LRCX and DAL:** no new information since the morning, so the morning's passes stand.

### 6. For tomorrow

Thursday Dec 24 closes early at **13:00 ET (19:00 Stockholm)**, and the market is shut on Friday Dec 25.

- **KBH:** if it closes below 37.38 today, short it tomorrow at 0.5% risk. That would mean the market finally accepting the housing data. If it holds above 38.50, drop the homebuilder short idea for this window.
- **Chip bill:** if a veto or signing is announced overnight, don't chase either side at the open. Start again from the new levels, with SMH's 20-day range of 392.84–472.68 as the frame.
- **VST:** if it closes above 150 today, the 142.50 pullback order is unlikely to fill before it is cleared. Re-set it after the holiday rather than chasing.

```json
{
  "date": "2026-12-23",
  "no_trade": true,
  "session_note": "New home sales 562k vs 650k (Oct revised to 632k) but KBH +0.5% at 38.91 and XHB +0.3%, so the KBH short condition (KBH below 37.38) failed; chip bill still undecided. Would short KBH tomorrow only if it closes below 37.38. GILD 159 and VST 142.50 limits rest unchanged.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "KBH",
      "direction": "short",
      "entry_type": "stop",
      "entry": 37.30,
      "stop": 39.90,
      "targets": [32.10],
      "p_target_first": 0.27,
      "reason": "Housing condition met (Census new home sales 562k vs 650k, -11.1% m/m, Oct revised to 632k) but KBH is 38.91, +0.5% and 1.53 above the 37.38 trigger; buyers absorbing the bad news in the Santa window. 2.0R, EV -0.19R."
    },
    {
      "ticker": "XHB",
      "direction": "short",
      "entry_type": "stop",
      "entry": 93.90,
      "stop": 96.60,
      "targets": [88.50],
      "p_target_first": 0.28,
      "reason": "Post-print version of the morning pass: a big housing miss but XHB +0.3% at 95.11, low 94.84, still above the 94.22 20-day low. The tape rejects the bad news. 2.0R, EV -0.16R."
    }
  ]
}
```

Sources:
- [Census Bureau: New Residential Sales, November 2026](https://www.census.gov/construction/nrs/current/index.html)
- [mlq.ai: New home sales fall 11.1% to 562,000](https://mlq.ai/news/new-home-sales-fall-111-to-562000-pace-in-november-down-258-on-year/)
- [StockAnalysis KBH quote (10:04 ET)](https://stockanalysis.com/stocks/kbh/)
- [CNBC live updates, Dec 23](https://cnbc.com/2026/12/22/stock-market-today-live-updates.html)
- [Yahoo Finance live blog, Dec 23](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-23-dow-sp-500-nasdaq-090642629.html)
- [CNBC: Trump leaves open whether he'll sign chip bill](https://www.cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html)
- [ABC News: Trump noncommittal on chip bill](https://abcnews.com/Politics/trump-noncommittal-signing-chip-export-control-bill-congress/story?id=139132170)
- [TNW: Trump on Blackwell-only protection](https://thenextweb.com/news/trump-chip-bill-blackwell-trade-war-china-rare-earths)
- [RTHK: Trump ponders veto](https://news.rthk.hk/rthk/en/component/k2/1882551-20261223.htm)
- [Quartz: Trump won't commit to signing](https://qz.com/trump-ai-chip-export-bill-signing-122326)
- [TheStreet Pro: Stock Market Today](https://pro.thestreet.com/stock-market-today)
- [BGR: SpaceX $40B for Nvidia chips](https://www.bgr.com/2281034/spacex-needs-40-billion-for-nvidia-chips/)
- [Vistra investor relations](https://investor.vistracorp.com/stock-information)
- [StreetInsider GILD feed](https://www.streetinsider.com/entities/Twitter/GILD)
- [Quiver Quant: Why Mosaic stock is up (undated)](https://www.quiverquant.com/news/Why+Mosaic+(MOS)+Stock+Is+Up+Today)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Thursday 2026-12-24. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 13:00 ET (19:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$102,909.89**
- Cash: $102,909.89
- Session P&L so far: +0.00% (new entries are blocked at -3.0%)
- Gross exposure: $27,766 (27% of equity, cap 150%)
- Net exposure: $+27,766 (+27%, cap +/-100%)
- Risk at stake (entry to stop): $1,022 (0.99% of equity, cap 4.0%) — 3.01% left for new plays
- Slots: 0 open + 2 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| GILD | long | 111 | 159.00 | limit | 154.40 | 167.00 | 2026-12-22 |
| VST | long | 71 | 142.50 | limit | 135.30 | 157.50 | 2026-12-21 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 216 | 62 | 129 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 8 | 38% |
| 30%-35% | 97 | 34% |
| 35%-40% | 106 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 245 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.223.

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
| GILD | 162.44 (08:20 sip) | +0.3% | 161.97 | 4.19 (2.6%) | 151.09-178.14 | -2.6% / -1.7% | +4.3% | 8.3M |
| VST | 148.60 (08:49 sip) | +0.5% | 147.92 | 6.01 (4.1%) | 115.33-151.73 | +11.3% / +10.0% | +13.7% | 4.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 736.85 (08:49 sip) | +0.3% | 734.44 | 12.18 (1.7%) | 685.53-738.91 | +2.1% / -0.3% | +5.8% | 54.5M |
| QQQ | 679.46 (08:49 sip) | +0.3% | 677.26 | 15.66 (2.3%) | 606.68-681.60 | +3.6% / +0.7% | +6.2% | 47.5M |
| IWM | 267.70 (08:49 sip) | +0.3% | 266.77 | 4.38 (1.6%) | 255.45-277.13 | -0.4% / -1.7% | +3.2% | 24.2M |
| DIA | 502.13 (08:49 sip) | +0.4% | 500.17 | 7.07 (1.4%) | 474.51-512.99 | +0.4% / -1.5% | +4.6% | 2.8M |
| TLT | 79.77 (08:54 iex) | -0.2% | 79.89 | 0.65 (0.8%) | 79.30-82.15 | -0.8% / -0.4% | -1.7% | 35.9M |
| GLD | 333.34 (08:49 sip) | +0.6% | 331.31 | 6.47 (2.0%) | 313.96-352.91 | -1.8% / -6.0% | -1.1% | 9.2M |
| USO | 135.99 (08:49 sip) | -1.1% | 137.47 | 3.89 (2.8%) | 126.79-146.56 | +0.4% / -5.8% | +3.9% | 2.4M |
| SMH | 451.08 (08:49 sip) | -0.1% | 451.68 | 21.39 (4.7%) | 392.84-472.68 | +2.6% / -5.5% | +4.8% | 9.8M |
| XLK | 167.23 (08:30 sip) | +0.3% | 166.81 | 5.00 (3.0%) | 148.16-169.67 | +3.8% / -1.5% | +6.7% | 12.6M |
| XLF | 55.76 (08:45 sip) | +0.4% | 55.52 | 0.81 (1.5%) | 52.29-57.34 | +0.4% / -0.9% | +4.8% | 39.4M |
| XLE | 61.45 (08:45 sip) | -0.1% | 61.54 | 1.23 (2.0%) | 56.33-63.81 | +1.4% / -2.5% | +8.3% | 30.4M |
| XLV | 180.17 (08:40 sip) | +0.2% | 179.76 | 2.71 (1.5%) | 172.85-185.79 | -0.3% / -0.8% | +2.4% | 11.2M |
| XLI | 168.90 (08:49 sip) | +0.2% | 168.57 | 2.87 (1.7%) | 156.89-172.47 | +1.8% / +1.7% | +5.6% | 8.7M |
| XLY | 119.11 (08:40 sip) | +0.6% | 118.39 | 1.95 (1.6%) | 112.24-121.54 | +0.9% / +1.4% | +4.7% | 7.4M |
| XLP | 88.58 (08:49 sip) | +0.2% | 88.37 | 1.35 (1.5%) | 86.06-92.81 | -1.1% / -0.7% | +1.8% | 16.2M |
| XLU | 43.16 (08:49 sip) | -0.4% | 43.35 | 0.63 (1.5%) | 41.33-44.54 | +0.9% / +1.3% | +4.2% | 21.3M |
| XLB | 49.39 (08:49 sip) | +0.2% | 49.31 | 0.93 (1.9%) | 46.95-52.53 | -1.4% / -2.7% | +3.7% | 12.0M |
| XLRE | 44.70 (08:30 sip) | +0.1% | 44.64 | 0.58 (1.3%) | 42.71-44.66 | +2.4% / +3.5% | +3.0% | 7.1M |
| XLC | 116.68 (08:49 sip) | +0.1% | 116.62 | 2.28 (2.0%) | 101.08-116.82 | +5.7% / +8.6% | +7.5% | 6.3M |
| KRE | 61.19 (08:25 sip) | +0.3% | 61.01 | 1.25 (2.0%) | 59.42-70.08 | -4.8% / -10.6% | +1.6% | 25.0M |
| XHB | no trade today | - | 95.48 | 2.20 (2.3%) | 94.22-104.44 | -4.1% / -4.2% | +0.2% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 343.80 (08:56 iex) | +0.4% | 342.43 | 6.67 (1.9%) | 323.20-359.50 | -0.4% / -0.9% | +4.9% | 45.4M |
| MSFT | 464.88 (08:49 sip) | +1.0% | 460.21 | 14.46 (3.1%) | 418.67-500.46 | +0.5% / -7.3% | +9.0% | 28.1M |
| NVDA | 140.06 (08:52 iex) | -0.5% | 140.81 | 7.80 (5.5%) | 118.25-159.72 | +2.1% / -16.5% | +14.2% | 275.8M |
| AMZN | 274.65 (08:49 sip) | +0.5% | 273.24 | 6.46 (2.4%) | 235.96-273.50 | +5.8% / +6.2% | +9.2% | 42.6M |
| GOOGL | 291.39 (08:49 sip) | +0.7% | 289.42 | 8.61 (3.0%) | 259.00-301.45 | +2.8% / -1.4% | +8.8% | 35.7M |
| META | 731.57 (08:49 sip) | +0.2% | 730.22 | 25.08 (3.4%) | 567.32-737.00 | +9.7% / +12.6% | +7.7% | 14.8M |
| TSLA | 397.76 (08:49 sip) | +0.9% | 394.02 | 17.91 (4.5%) | 343.60-430.50 | +2.4% / +3.0% | +8.4% | 35.0M |
| AVGO | 399.88 (08:54 iex) | +0.1% | 399.65 | 19.20 (4.8%) | 277.49-403.00 | +15.7% / +18.8% | +11.0% | 35.0M |
| AMD | 485.25 (08:49 sip) | -0.5% | 487.62 | 32.27 (6.6%) | 370.40-515.64 | +8.3% / +0.1% | +7.3% | 27.0M |
| ORCL | 120.00 (08:49 sip) | +1.9% | 117.82 | 6.22 (5.3%) | 92.27-126.00 | +9.9% / +0.6% | +4.8% | 38.6M |
| NFLX | 65.37 (08:49 sip) | +1.0% | 64.75 | 2.01 (3.1%) | 57.02-64.91 | +6.9% / +3.6% | +8.6% | 41.6M |
| CRM | 154.84 (08:49 sip) | +0.7% | 153.80 | 6.11 (4.0%) | 152.72-199.83 | -11.3% / -24.0% | -1.6% | 10.4M |
| JPM | 310.19 (08:49 sip) | +0.4% | 308.99 | 6.53 (2.1%) | 288.09-329.91 | -0.3% / -4.9% | +5.8% | 8.7M |
| GS | 818.00 (08:49 sip) | +0.3% | 815.61 | 20.55 (2.5%) | 768.19-859.20 | +0.6% / -4.4% | +2.9% | 2.2M |
| BAC | 47.12 (08:49 sip) | +0.5% | 46.89 | 1.00 (2.1%) | 43.55-49.02 | +0.6% / -3.4% | +4.7% | 46.5M |
| XOM | 159.23 (08:45 sip) | +0.0% | 159.18 | 3.38 (2.1%) | 145.68-166.03 | +1.0% / -4.0% | +8.4% | 14.9M |
| CVX | 209.00 (08:10 sip) | +0.2% | 208.50 | 4.20 (2.0%) | 190.45-217.83 | +0.9% / -2.4% | +8.1% | 8.3M |
| LLY | 1,333.00 (08:49 sip) | +0.3% | 1,329.23 | 29.71 (2.2%) | 1,285.35-1,451.26 | -3.1% / -2.2% | -0.1% | 3.1M |
| UNH | 346.73 (08:57 iex) | +0.1% | 346.31 | 9.33 (2.7%) | 325.25-370.14 | -0.9% / -7.8% | +2.2% | 6.2M |
| JNJ | 257.35 (08:35 sip) | +0.5% | 256.17 | 5.31 (2.1%) | 249.91-279.88 | -2.3% / -3.8% | +1.1% | 8.0M |
| WMT | 123.71 (08:49 sip) | +0.3% | 123.35 | 2.32 (1.9%) | 118.28-132.93 | -1.3% / -0.6% | +3.3% | 24.3M |
| COST | 1,047.15 (07:05 sip) | +0.1% | 1,046.57 | 19.07 (1.8%) | 997.06-1,118.45 | -1.5% / +1.2% | +3.3% | 2.4M |
| HD | no trade today | - | 331.41 | 6.49 (2.0%) | 323.23-363.36 | -3.7% / -1.4% | +0.9% | 4.5M |
| CAT | 586.31 (08:40 sip) | -0.0% | 586.40 | 19.43 (3.3%) | 512.51-604.67 | +3.9% / -3.0% | +7.7% | 3.3M |
| BA | 162.35 (08:45 sip) | +0.7% | 161.19 | 4.66 (2.9%) | 147.97-177.80 | -0.7% / -5.1% | +7.1% | 8.0M |
| DAL | 83.88 (08:25 sip) | +0.3% | 83.60 | 2.82 (3.4%) | 78.04-87.09 | +1.7% / +1.3% | +5.3% | 5.6M |
| UAL | 107.97 (08:49 sip) | +0.6% | 107.30 | 4.42 (4.1%) | 98.68-114.00 | +0.9% / +0.9% | +2.4% | 3.9M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| HOOD | 79.23 (08:53 iex) | +4.6% | 75.76 | 3.62 (4.8%) | 61.26-76.36 | +7.4% / -4.3% | +17.3% | 18.8M |
| MSTR | 64.17 (08:49 sip) | +4.5% | 61.41 | 4.69 (7.6%) | 51.65-87.41 | -8.2% / -39.4% | +14.5% | 38.2M |
| COIN | 101.90 (08:49 sip) | +3.7% | 98.23 | 6.28 (6.4%) | 84.70-113.62 | -0.5% / -21.8% | +13.5% | 10.4M |
| NEM | 109.46 (08:40 sip) | +1.5% | 107.80 | 3.47 (3.2%) | 94.24-115.23 | +0.3% / -2.0% | +4.8% | 6.7M |
| JD | 27.33 (08:45 sip) | +1.4% | 26.96 | 0.56 (2.1%) | 24.96-27.57 | +2.3% / +1.8% | +2.7% | 7.7M |
| ENTG | 148.07 (08:49 sip) | +1.3% | 146.22 | 10.53 (7.2%) | 116.58-170.99 | -1.2% / +0.8% | -3.3% | 3.2M |
| SOFI | 13.47 (08:49 sip) | +1.2% | 13.30 | 0.56 (4.2%) | 11.70-14.09 | +2.3% / -7.4% | +11.1% | 54.0M |
| PINS | 20.70 (08:15 sip) | +1.2% | 20.46 | 0.98 (4.8%) | 18.05-22.34 | +0.8% / +1.6% | +7.6% | 14.1M |
| ALB | 81.40 (08:49 sip) | -1.4% | 82.54 | 2.97 (3.6%) | 75.96-86.44 | +1.5% / -6.0% | +6.0% | 2.3M |
| SPOT | 607.71 (08:45 sip) | -0.8% | 612.74 | 18.89 (3.1%) | 578.04-657.49 | -1.6% / +2.7% | +0.0% | 1.3M |
| SNDK | 86.65 (08:49 sip) | -0.8% | 87.31 | 8.21 (9.4%) | 67.02-106.48 | -2.8% / -24.2% | -5.1% | 112.5M |
| TER | 224.80 (08:45 sip) | -0.7% | 226.39 | 15.72 (6.9%) | 190.91-260.50 | -2.2% / -12.0% | -4.8% | 3.3M |
| CSX | 48.80 (07:25 sip) | -0.6% | 49.09 | 1.04 (2.1%) | 46.25-53.31 | -1.3% / -2.2% | +4.8% | 11.1M |
| MRVL | 163.68 (08:49 sip) | -0.5% | 164.58 | 10.57 (6.4%) | 117.80-176.91 | +6.6% / -5.1% | +3.4% | 26.8M |
| CME | 318.01 (08:49 sip) | -0.5% | 319.65 | 4.87 (1.5%) | 304.27-323.17 | +1.3% / +3.8% | +4.1% | 2.0M |
| SLB | 46.15 (07:40 sip) | -0.5% | 46.38 | 1.39 (3.0%) | 41.65-50.16 | -0.4% / -4.7% | +10.7% | 10.7M |
