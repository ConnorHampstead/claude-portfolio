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

## Your last post-open review (2026-12-24)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Thursday 2026-12-24, 10:05 ET / 16:05 Stockholm

**Decision: I'm changing nothing.** The condition the morning set for a trade has not happened. Neither resting order filled, and there are no new plays. The daily loss limit has not triggered (session P&L +0.00%).

### 1. Since the open
- **No data today.** Claims and PCE came out Wednesday. The only release left is the Freddie Mac mortgage rate at 12:00 ET / 18:00 Stockholm.
- **The open was a broad, calm move up.** SPY opened at 736.64 and is at 739.32 (+0.7%), just above its 20-day high of 738.91. QQQ is +0.8%, SMH +0.5% and NVDA +1.5%. TLT and USO are slightly down.
- **The chip bill has not moved.** Trump has not signed or vetoed it. His last comments were Wednesday: the bill would "likely cause a large-scale trade war, and worse." Bloomberg reads that as leaning toward a veto, and the deadline is about Jan 1 (Denver Gazette, StockAnalysis).
- **Nothing new since the morning.** Yahoo's and CNBC's live pages have nothing timestamped after the open beyond the pre-market themes: the truce, crypto and XPLR.

### 2. Fills, positions and resting entries
- **No open positions.**
- **GILD limit long, 159.00 / stop 154.40 / target 167.00: did not fill, keep.** Today's low is 162.01, so the order hasn't come close. I found no company news since the Dec 14 FDA acceptance. It can only fill before 13:00 ET today; the harness then clears it before the holiday.
- **VST limit long, 142.50 / stop 135.30 / target 157.50: did not fill, keep.** Today's low is 147.02. The latest company news I found is from Dec 18 (the Texas rules), so nothing new. It is cleared after today.

### 3. The morning's plans
1. **Chip bill → SPY long: not triggered.** There was no veto or no-sign announcement by 10:05. SPY is at 739.32, inside the 741 limit, but the catalyst that would justify it is missing. Buying now would be the seasonal trade I passed on this morning, at a price 2.5 points worse.
2. **GILD gap fill: not triggered.** It didn't fill, so there is no bracket to check.
3. **MP: the pass stands.** StockAnalysis has it at 38.45 at 10:04 ET (−4.1%), with a low of 36.80. It is not below 36, and nothing changes the morning's reason: the trade is still a bet on the chip-bill decision, which may land on a closed day.

### 4. New plays
**None.**
- **Today's movers have no dated catalyst I could find.** DELL +3.1%, SNDK +3.5%, SHOP +2.2% and MRNA −2.6% all came up empty in today's searches.
- **The ones I can explain are already priced or not tradeable.** MSTR and COIN are the crypto bounce the morning already passed on, and XIFR is merger arbitrage.
- **A mover I can't explain is not a trade**, and anything that rests unfilled dies at 13:00 ET.

### 5. Passing on
- **SPY long at market (~739.3):** the same idea the morning logged at 736.85, with no new catalyst and a worse entry. I'm not logging it a second time.
- **META (+1.3%, above its 737 20-day high) and SHOP (above their 20-day highs):** I didn't research either far enough to give verified levels, so neither goes in `passed`.
- **MP short:** the morning's pass and levels stand.

### 6. For tomorrow (next session is Monday Dec 28; Friday is a holiday)
- **SPY long:** a pullback to about 728–729 (the Dec 22 close area) that holds, or a dated chip-bill veto with SPY at or below about 741. That would be 0.5% risk, stop 724, 1R target.
- **If Trump signs the chip bill:** no semis trade on either side on day one. Use SMH's 20-day range of 392.84–472.68 as the frame. The rare-earth premium (MP) probably comes back, so don't short MP into that.
- **VST and GILD:** reset the pullback limits if both ideas still hold. That means VST near its 142–143 pullback zone and GILD at 159, each checked again for news on Monday.

**Book after today's close:** both entries cleared, so 0% gross, 0% net and 0% risk at stake into the holiday. Caps are 150% gross, ±100% net and 4% risk.

```json
{
  "date": "2026-12-24",
  "no_trade": true,
  "session_note": "Half-day open +0.7% (SPY 739.32, just over its 20d high) with no new catalyst. Chip bill still unsigned (the review's SPY trigger, a dated veto/no-sign, did not happen), GILD/VST limits unfilled and cleared at the holiday, MP pass stands at 38.45. Would act Monday on an SPY pullback to 728-729 that holds, or on a dated chip-bill veto with SPY <=741.",
  "plays": [],
  "manage": [],
  "passed": []
}
```

Sources:
- [Denver Gazette: Trump signals veto on chip export controls (Dec 23)](https://www.denvergazette.com/2026/12/23/trump-signals-veto-on-chip-export-controls-warns-of-trade-war/)
- [StockAnalysis: Trump calls chip bill a trade-war risk, veto decision due by Jan 1](https://stockanalysis.com/news/trump-chip-export-bill-trade-war-veto/)
- [Radar Digital: S.6088 deadline](https://www.radardigital.ai/en/articles/s6088-trump-deadline-january-1-pocket-veto/)
- [ABC News: Trump noncommittal on signing](https://abcnews.com/Politics/trump-noncommittal-signing-chip-export-control-bill-congress/story?id=139132170)
- [Yahoo Finance live blog, Dec 24](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-24-dow-sp-500-nasdaq-santa-claus-rally-121804405.html)
- [CNBC: biggest movers Thursday, Dec 24](https://www.cnbc.com/2026/12/24/stocks-making-the-biggest-moves-premarket-coin-ant-skhy-and-more-live-updates.html)
- [CNBC: midday movers, Dec 23](https://www.cnbc.com/2026/12/23/stocks-making-the-biggest-moves-wednesday-rare-earth-miners-ai-chipmakers-anthropic-more.html)
- [StockAnalysis: MP quote](https://stockanalysis.com/stocks/mp/)
- [247wallst: MP +13% on retaliation fears (Dec 22)](https://247wallst.com/investing/2026/12/22/the-concern-that-matters-is-beijing-and-that-is-where-rare-earths-come-in-says-dan-ives-mp-materials-just-jumped-13-as-traders-brace-for-china-retaliation/)
- [TIKR: Vistra and the ERCOT cuts (Dec 15)](https://www.tikr.com/blog/vistra-is-down-23-in-2026-texas-just-cut-11-gw-from-its-data-center-line)
- [MarketBeat: Texas data-center rules and Vistra](https://www.marketbeat.com/articles/new-texas-data-center-rules-put-vistras-growth-story-to-the-test/)
- [Gilead: HIV Glasgow 2026](https://www.gilead.com/news/news-details/2026/gilead-to-present-late-breaking-clinical-data-and-real-world-evidence-at-hiv-glasgow)
- [Motley Fool: Shopify (Nov 30)](https://www.fool.com/investing/2026/11/30/why-shopify-stock-is-down-today/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Monday 2026-12-28. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$102,909.89**
- Cash: $102,909.89
- Session P&L so far: +0.00% (new entries are blocked at -3.0%)
- Gross exposure: $0 (0% of equity, cap 150%)
- Net exposure: $+0 (+0%, cap +/-100%)
- Risk at stake (entry to stop): $0 (0.00% of equity, cap 4.0%) — 4.00% left for new plays
- Slots: 0 open + 0 resting entries of 8 — you may add at most 8 more
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 224 | 62 | 134 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 10 | 30% |
| 30%-35% | 98 | 34% |
| 35%-40% | 108 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 250 brackets reached target first. Your Brier score is 0.220; saying 33% every time scores 0.220.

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

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 736.84 (09:01 iex) | -0.5% | 740.23 | 11.65 (1.6%) | 685.53-740.47 | +2.7% / +0.5% | +3.3% | 52.3M |
| QQQ | 674.89 (08:49 sip) | -0.9% | 680.84 | 14.67 (2.2%) | 625.25-683.49 | +3.8% / +1.4% | +2.2% | 44.3M |
| IWM | 266.89 (08:49 sip) | -0.4% | 268.07 | 4.32 (1.6%) | 255.45-277.13 | +0.1% / -1.2% | +1.2% | 23.0M |
| DIA | 502.74 (08:49 sip) | -0.4% | 504.53 | 6.89 (1.4%) | 474.51-512.99 | +1.2% / -0.7% | +3.2% | 2.6M |
| TLT | 79.76 (09:01 iex) | +0.1% | 79.67 | 0.61 (0.8%) | 79.30-82.08 | -1.0% / -0.8% | -0.7% | 34.2M |
| GLD | 328.54 (08:49 sip) | -1.2% | 332.44 | 6.15 (1.9%) | 326.61-352.91 | -1.5% / -5.5% | -2.0% | 8.4M |
| USO | 137.22 (08:49 sip) | +0.9% | 136.02 | 3.72 (2.7%) | 126.79-146.56 | -0.5% / -6.5% | +0.0% | 2.4M |
| SMH | 438.99 (08:49 sip) | -2.2% | 448.65 | 19.73 (4.4%) | 408.33-472.68 | +1.6% / -5.7% | -3.9% | 9.3M |
| XLK | 165.43 (08:49 sip) | -1.3% | 167.56 | 4.61 (2.8%) | 151.71-169.67 | +3.9% / -0.8% | +1.4% | 11.8M |
| XLF | 55.94 (08:30 sip) | -0.3% | 56.10 | 0.79 (1.4%) | 52.29-57.34 | +1.4% / +0.1% | +3.8% | 38.1M |
| XLE | 62.30 (08:49 sip) | +0.4% | 62.08 | 1.23 (2.0%) | 56.33-63.81 | +2.2% / -1.5% | +6.5% | 29.6M |
| XLV | 181.56 (08:49 sip) | +0.0% | 181.48 | 2.57 (1.4%) | 172.85-185.79 | +0.7% / +0.1% | +2.5% | 10.6M |
| XLI | 169.00 (08:40 sip) | -0.4% | 169.66 | 2.85 (1.7%) | 157.79-172.47 | +2.3% / +2.3% | +4.0% | 8.2M |
| XLY | 118.43 (08:45 sip) | -0.5% | 119.01 | 1.87 (1.6%) | 112.24-121.54 | +1.3% / +1.7% | +3.4% | 7.1M |
| XLP | 89.29 (08:45 sip) | +0.3% | 89.01 | 1.26 (1.4%) | 86.06-92.81 | -0.3% / -0.0% | +2.1% | 15.3M |
| XLU | 43.71 (08:20 sip) | +0.1% | 43.69 | 0.61 (1.4%) | 41.33-44.54 | +1.6% / +2.0% | +3.1% | 20.5M |
| XLB | 49.68 (08:35 sip) | -0.1% | 49.73 | 0.91 (1.8%) | 46.95-52.53 | -0.4% / -1.9% | +3.5% | 11.5M |
| XLRE | 45.21 (08:49 sip) | +0.1% | 45.17 | 0.58 (1.3%) | 42.71-45.19 | +3.4% / +4.6% | +3.2% | 6.9M |
| XLC | 117.17 (08:30 sip) | -0.7% | 118.03 | 2.18 (1.8%) | 106.14-118.09 | +6.4% / +9.8% | +6.6% | 6.2M |
| KRE | 61.27 (08:45 sip) | -0.4% | 61.54 | 1.19 (1.9%) | 59.42-70.08 | -3.4% / -9.6% | +1.1% | 24.4M |
| XHB | 95.61 (08:25 sip) | -0.2% | 95.82 | 2.14 (2.2%) | 94.22-104.44 | -3.4% / -3.9% | -0.0% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 348.67 (08:49 sip) | +0.9% | 345.67 | 6.44 (1.9%) | 323.20-359.50 | +0.7% / +0.0% | +5.2% | 43.3M |
| MSFT | 464.55 (08:49 sip) | -0.4% | 466.63 | 13.44 (2.9%) | 418.67-500.46 | +2.2% / -5.8% | +6.2% | 27.2M |
| NVDA | 138.80 (08:49 sip) | -2.1% | 141.83 | 7.06 (5.0%) | 118.25-159.72 | +3.1% / -15.1% | +2.9% | 263.2M |
| AMZN | 273.05 (08:49 sip) | -0.4% | 274.21 | 6.13 (2.2%) | 245.56-275.60 | +5.6% / +6.4% | +5.7% | 40.2M |
| GOOGL | 289.67 (08:49 sip) | -1.1% | 292.91 | 8.11 (2.8%) | 259.00-301.45 | +3.6% / +0.2% | +4.6% | 34.3M |
| META | 732.25 (08:49 sip) | -0.6% | 736.89 | 24.10 (3.3%) | 620.33-744.64 | +9.7% / +13.6% | +4.7% | 14.1M |
| TSLA | 387.57 (08:49 sip) | -1.5% | 393.52 | 17.21 (4.4%) | 343.60-430.50 | +2.1% / +2.8% | +4.7% | 33.9M |
| AVGO | 395.59 (08:49 sip) | -0.7% | 398.38 | 17.32 (4.3%) | 300.20-403.00 | +13.7% / +18.0% | +2.6% | 33.8M |
| AMD | 468.72 (08:49 sip) | -2.6% | 481.10 | 29.77 (6.2%) | 398.59-515.64 | +6.0% / -0.9% | -5.1% | 24.9M |
| ORCL | 116.33 (08:49 sip) | -3.1% | 120.04 | 5.64 (4.7%) | 92.27-126.00 | +11.1% / +2.7% | +0.0% | 37.1M |
| NFLX | 65.50 (08:49 sip) | -0.1% | 65.59 | 1.91 (2.9%) | 57.93-65.75 | +7.7% / +5.1% | +8.4% | 40.3M |
| CRM | 155.60 (08:49 sip) | -0.7% | 156.67 | 5.56 (3.6%) | 152.72-199.83 | -8.6% / -22.0% | -1.6% | 10.2M |
| JPM | 309.65 (08:45 sip) | -0.6% | 311.50 | 6.33 (2.0%) | 288.09-329.91 | +0.6% / -4.0% | +3.5% | 8.4M |
| GS | 811.00 (08:49 sip) | -1.0% | 819.19 | 18.98 (2.3%) | 770.09-859.20 | +0.9% / -3.8% | +0.6% | 2.1M |
| BAC | 47.16 (08:49 sip) | -0.6% | 47.45 | 0.98 (2.1%) | 43.55-49.02 | +1.9% / -2.1% | +2.9% | 45.3M |
| XOM | 161.00 (08:49 sip) | +0.5% | 160.16 | 3.31 (2.1%) | 145.68-166.03 | +1.5% / -3.3% | +6.7% | 14.1M |
| CVX | 211.25 (08:40 sip) | +0.7% | 209.73 | 4.15 (2.0%) | 190.45-217.83 | +1.5% / -1.8% | +6.6% | 8.0M |
| LLY | 1,352.61 (08:49 sip) | +0.2% | 1,349.81 | 27.98 (2.1%) | 1,285.35-1,451.26 | -1.4% / -0.9% | +1.9% | 3.0M |
| UNH | 350.03 (08:45 sip) | -0.1% | 350.35 | 9.20 (2.6%) | 325.25-370.14 | +0.1% / -6.5% | +0.3% | 5.9M |
| JNJ | 258.04 (08:49 sip) | +0.1% | 257.76 | 4.95 (1.9%) | 249.91-276.92 | -1.4% / -3.3% | +1.9% | 7.6M |
| WMT | 125.20 (08:49 sip) | +0.4% | 124.71 | 2.24 (1.8%) | 118.28-132.90 | +0.1% / +0.3% | +3.8% | 23.8M |
| COST | 1,057.25 (08:49 sip) | +0.5% | 1,051.81 | 17.88 (1.7%) | 997.06-1,118.45 | -0.9% / +1.5% | +3.1% | 2.3M |
| HD | 331.55 (08:35 sip) | -0.3% | 332.40 | 6.07 (1.8%) | 323.23-363.36 | -3.0% / -1.3% | +0.7% | 4.2M |
| CAT | 582.00 (08:40 sip) | -1.2% | 588.78 | 18.86 (3.2%) | 528.00-604.67 | +3.9% / -2.1% | +3.4% | 3.2M |
| BA | 161.40 (08:49 sip) | -0.5% | 162.22 | 4.38 (2.7%) | 147.97-177.80 | +0.0% / -4.3% | +6.6% | 7.8M |
| DAL | 82.80 (08:49 sip) | -1.7% | 84.25 | 2.79 (3.3%) | 78.04-87.09 | +2.4% / +1.9% | +5.2% | 5.4M |
| UAL | 105.50 (08:49 sip) | -2.6% | 108.29 | 4.37 (4.0%) | 98.68-114.00 | +1.7% / +1.6% | +2.9% | 3.7M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| DG | 141.87 (08:49 sip) | +1.7% | 139.51 | 3.76 (2.7%) | 126.71-144.21 | +1.3% / +2.9% | -0.7% | 2.9M |
| CCI | 93.00 (07:35 sip) | +1.2% | 91.89 | 1.99 (2.2%) | 81.41-91.89 | +6.6% / +7.8% | +4.3% | 3.1M |
| FANG | 176.71 (08:30 sip) | +1.0% | 174.95 | 4.59 (2.6%) | 161.19-192.24 | -0.5% / -4.8% | +5.1% | 2.0M |
| LMT | 630.79 (08:49 sip) | +1.0% | 624.79 | 12.63 (2.0%) | 570.26-628.76 | +2.6% / +4.7% | +7.2% | 1.1M |
| TMUS | 174.51 (07:15 sip) | +0.9% | 172.89 | 4.67 (2.7%) | 152.37-174.36 | +4.6% / +6.9% | +10.5% | 5.1M |
| FDX | 314.41 (06:35 sip) | +0.9% | 311.50 | 7.31 (2.3%) | 288.44-327.03 | +1.3% / +0.6% | +4.0% | 1.3M |
| CF | 111.74 (08:30 sip) | +0.9% | 110.72 | 3.48 (3.1%) | 104.44-123.35 | -2.5% / -5.1% | +3.4% | 2.1M |
| ABT | 109.00 (08:25 sip) | +0.9% | 108.03 | 2.37 (2.2%) | 100.40-108.88 | +2.7% / +2.0% | +4.2% | 7.0M |
| SMCI | 26.02 (08:49 sip) | -6.0% | 27.68 | 1.57 (5.7%) | 20.76-28.30 | +13.7% / +1.1% | +8.8% | 30.4M |
| RCL | 295.50 (08:49 sip) | -4.5% | 309.44 | 10.35 (3.3%) | 300.55-344.13 | -3.1% / -0.7% | +1.3% | 1.9M |
| MU | 726.49 (09:02 iex) | -4.4% | 760.04 | 55.60 (7.3%) | 607.15-876.83 | +2.2% / -2.1% | -11.6% | 37.8M |
| CCL | 29.17 (08:49 sip) | -4.4% | 30.51 | 0.98 (3.2%) | 27.69-31.77 | +3.7% / +6.1% | +4.0% | 19.4M |
| NCLH | 17.65 (08:49 sip) | -4.3% | 18.45 | 0.71 (3.9%) | 16.61-19.65 | -0.2% / +4.9% | +1.2% | 15.0M |
| ARM | 177.00 (08:49 sip) | -4.2% | 184.79 | 10.95 (5.9%) | 148.69-199.69 | +7.5% / -1.6% | -4.1% | 5.5M |
| SNDK | 83.83 (09:04 iex) | -4.2% | 87.46 | 7.85 (9.0%) | 77.10-106.48 | -3.4% / -22.9% | -9.4% | 108.8M |
| MSTR | 63.21 (08:49 sip) | -4.1% | 65.90 | 4.51 (6.8%) | 51.65-87.41 | -0.5% / -34.0% | +12.1% | 38.3M |
