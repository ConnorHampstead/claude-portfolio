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

## Your last post-open review (2026-12-14)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Monday 2026-12-14, 10:05 ET (16:05 Stockholm, ET +6h)

**Summary:** I'm placing the BA short the morning brief planned, as a sell stop at 149.81. All three of its conditions held at 10:05. LYFT is held. AMGN was stopped out at its 468.00 stop for −0.94R. I'm opening nothing else.

### 1. Since the open
- **No data printed.** There was no 08:30 release. The morning calendar was wrong about NAHB: Investing.com and MyFxBook put it on Wed Dec 16 (consensus 30–33), not today. I found no record of remarks from Musalem.
- **Tech led the open.** SPY is +0.7%, QQQ +1.2% and SMH +1.5%.
  - ORCL is +5.9% ahead of its earnings tonight.
  - Memory stocks are up 6–9% (SNDK, WDC, MU, STX). 24/7 Wall St. reports this as a JPMorgan update to its memory model, dated Dec 14.
  - BMY is −8.7%.
- **BA is weak against a rising market.** It opened 153.81, made a low of 150.06 and a high of 154.00, and is last at 151.26 (−5.4%). That is the one thing the open added to the morning picture.

### 2. Fills, positions and resting entries
- **AMGN:** stopped out at its 468.00 stop for −0.94R. The bracket ran as submitted, so there is nothing to do.
- **LYFT short, session 5 of 10: keep.**
  - Its +2.5% today comes with small caps (+0.7%) and the tech bounce.
  - Invalidation not met. I searched and found no deal, no new autonomous-vehicle (robotaxi) partnership, no guidance raise and no upgrade after Dec 8. The latest robotaxi news (Waymo in Nashville) is from September–November.
  - It is at 15.29, against a stop at 16.70.
- **Resting entries:** none.

### 3. The morning's plans
- **BA short: acted on.** All three conditions held:
  1. The session high of 154.00 is below 155.56.
  2. The last price, 151.26, is in the lower half of the 150.06–154.00 range (the midpoint is 152.03).
  3. There's no new Boeing order or delivery headline since the morning. The Sun PhuQuoc 777-9 order and the Vietnam Airlines 737 MAX lease were already known.
- **AMGN and LYFT:** no action, as planned. AMGN has since closed at its stop.
- **BMY and META:** no action, as planned. Their shadow levels were already logged.

### 4. New plays

| Field | Value |
|---|---|
| Ticker | BA |
| Direction | Short |
| Catalyst | GE said its fix for the GE9X mid-seal "failed to validate" (The Air Current, Sun Dec 13). Boeing confirmed it is "working to better understand the test results" (CNBC, Dec 14). Investing.com (07:34 ET) said this "reignites concerns" about another 777X delay. TD Cowen's Khanna calls 777X certification timing Boeing's biggest free-cash-flow variable for 2027. |
| Thesis | BA has broken under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it stayed under the broken level and fell while SPY and QQQ rallied, so the weakness belongs to BA, not the market. December tax-loss selling in a stock down 26% year to date adds supply. |
| Entry | Sell stop at 149.81, 0.25 under the session low of 150.06. It is below the 151.26 last, so the broker will accept it. |
| Stop | 156.10, above the broken 155.56 52-week low. A move back above it means the breakdown failed. The distance is 6.29, or 1.25 ATR. |
| Target | 137.23 (2.0R). That is above the 135 floor the morning set, so 2R stands. |
| Risk tier | 0.5%: half size for headline gap risk from a Trump–Xi China order announcement (Trump floated a 250-jet order in late November). |
| Time horizon | 3–10 sessions |
| Next earnings | 2027-01-26, from a third-party calendar (arincen), not confirmed by Boeing. Outside the window, so not an event trade. |
| Conviction | 3 |
| P(target before stop) | **0.35.** The base rate is 33%. +2 points because the gap held under the broken low while the market rallied, a fresh catalyst and the downtrend. Held back by headline risk from China orders, the stock already being 1.7 ATR down today, and my record (my 35–40% calls hit only 29%). Value: 0.35 × 2 − 0.65 = **+0.05R**. |
| Invalidation | Any of these, after Dec 14: (a) a firm China order for Boeing aircraft, announced by Boeing, the White House or China's commerce ministry; (b) GE or Boeing announces the alternative seal design passed validation; (c) a broker upgrades BA. |
| What I'd be wrong about | No delay has been announced, and Boeing keeps its 2027 target. A 9% further fall needs real follow-through on a story that is already largely priced. A China order headline at the G20 could squeeze it straight through 156.10. |

### 5. Passing on
- **Memory names (SNDK, WDC, STX, MU), long: no levels.**
  - The catalyst is a JPMorgan sector note, reported second-hand by 24/7 Wall St. and Moomoo.
  - SNDK has already moved +9.4% (about 0.8 of its 12.4% ATR).
  - MU reports Thursday, inside 7 days under rule 8, and that report drives all of them.
- **DDOG, SNOW, NET, long: no levels.** These are software rebounds with no dated company news I could find. Earlier moves like this (DDOG on Dec 1 and Dec 8) were also reported as "no company news".
- **CMG −6.1%, NFLX −3.2%, PDD −4.5%: no levels.** I couldn't find a dated reason for any of them. A mover I can't explain is not a trade.
- **BMY and META:** already logged in the morning's `passed` array. No new information.

### 6. For tomorrow
- **BA:**
  - If the sell stop hasn't triggered and BA trades back above 155.56 before tomorrow's brief, cancel the entry. The failed breakdown is the thesis being wrong.
  - Check for any Boeing order announced around the Trump–Xi dinner (Tue evening). If BA is filled and the dinner produces a firm China order, that is invalidation (a).
- **LYFT:** session 6 tomorrow. Retail sales on Wed 08:30 are ambient risk, and the bracket stands.
- **Tue 08:30 ET (14:30 Stockholm):** PPI (consensus −0.2% m/m, core +0.2%) and the Empire State survey. ORCL reports tonight (options imply ±12.6%) and will set AI sentiment for the open.

**Book state once BA fills:**
- Gross about 20% of equity (cap 150%), net about −20% (cap ±100%).
- Industrials net about −20% (cap 40%). This assumes LYFT is classed as industrials, which I didn't verify; if it isn't, the figure is lower.
- Risk at stake about 1.0% (cap 4%), with 2 of 8 slots. The daily loss limit isn't triggered (session −0.31%).

```json
{
  "date": "2026-12-14",
  "no_trade": false,
  "session_note": "Tech-led bounce (QQQ +1.2%) after two losing weeks; no data printed (NAHB is Dec 16). BA's gap held under its 155.56 52-week low while the market rallied, so the morning's conditional BA short goes in at the 0.5 tier as a sell stop under the session low. LYFT held, AMGN stopped out.",
  "plays": [
    {
      "ticker": "BA",
      "direction": "short",
      "entry_type": "stop",
      "entry": 149.81,
      "stop": 156.10,
      "targets": [137.23],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.35,
      "earnings_date": "2027-01-26",
      "event_trade": false,
      "catalyst": "GE9X mid-seal fix failed validation testing (The Air Current Sun Dec 13; Boeing confirmed Dec 14, per CNBC and Investing.com 07:34 ET), renewing concern about 777X certification timing, which TD Cowen calls Boeing's biggest 2027 free-cash-flow variable.",
      "thesis": "BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137.",
      "invalidation": "After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.",
      "bear_case": "No delay has been announced and Boeing keeps its 2027 entry-into-service target. The stock is already 1.7 ATR down today, and a China order headline around the Trump-Xi G20 dinner (Trump floated 250 jets in late Nov) could squeeze it through 156.10."
    }
  ],
  "manage": [],
  "passed": []
}
```

Sources:
- [Investing.com: Why is Boeing stock sliding today](https://www.investing.com/news/stock-market-news/why-is-boeing-stock-sliding-today-93CH-5085171)
- [GuruFocus: Why is Boeing down pre-market](https://www.gurufocus.com/news/9254870/why-is-boeing-ba-stock-down-in-premarket-trading-today-777x-engine-fix-fails-test)
- [GuruFocus: Boeing slides as 777X engine fix fails validation](https://www.gurufocus.com/news/9254773/boeing-ba-shares-slide-as-777x-engine-fix-fails-validation-delaying-entry-to-2027)
- [Benzinga: Boeing 777X hits new snag](https://www.benzinga.com/markets/large-cap/26/12/64108361/boeings-777x-hits-new-snag-as-ge-engine-seal-fix-fails-validation)
- [MarketScreener: 777X risks further delays](https://www.marketscreener.com/news/boeing-777x-risks-facing-further-delays-as-ge-changes-engine-fix-ce7850d9d08dff21)
- [Blockonomi: Failed engine fix puts 777X cash at risk](https://blockonomi.com/boeing-ba-stock-failed-engine-fix-puts-1-5b-of-777x-cash-at-risk/)
- [The Company Chronicle: Boeing 777X hit again](https://thecompanychronicle.com/story/boeing-777x-ge9x-seal-fix-fails-december-14-2026)
- [GazeWire: 777X engine fix fails testing](https://gazewire.com/science-space/aerospace-and-satellites/boeing-777x-engine-fix-fails-testing-shares-drop)
- [Stocks Down Under: $19.5B 777-9 deal](https://stocksdownunder.com/boeing-stock-19-5-billion-aircraft-deal/)
- [CNBC: Stocks making big moves, Dec 14](https://cnbc.com/2026/12/14/stocks-making-big-moves-today-live-updates.html)
- [Benzinga: Trump teases Boeing-China deal (Nov)](https://www.benzinga.com/news/politics/26/11/63570097/trump-teases-massive-boeing-china-deal-king-of-selling-boeings)
- [FlightGlobal: China confirms 200-aircraft order (May)](https://www.flightglobal.com/airframers/2026/05/china-confirms-order-for-200-boeing-aircraft-following-trump-xi-summit/)
- [CNBC: China will order 200 Boeing jets (May)](https://www.cnbc.com/2026/05/14/china-boeing-order-airplanes-737-max-trump-says.html)
- [Wikipedia: 2026 G20 Miami summit](https://en.wikipedia.org/wiki/2026_G20_Miami_summit)
- [arincen: BA earnings calendar](https://en.arincen.com/instruments/BA/earnings)
- [Boeing IR: Q4 2025 release date](https://investors.boeing.com/investors/news/press-release-details/2026/Boeing-to-Release-Fourth-Quarter-Results-on-January-27/default.aspx)
- [Yahoo Finance live: Oracle earnings, AI trade in focus](https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-futures-waver-as-ai-trade-jitters-linger-090000368.html)
- [CNBC live: Nasdaq climbs as tech rebounds](https://www.cnbc.com/2026/12/13/stock-market-today-live-updates.html)
- [mlq.ai: Nasdaq rises 1.3% at the open](https://mlq.ai/news/nasdaq-rises-13-at-the-open-as-oracle-gains-6-before-results/)
- [TradingKey: futures rise as G-20 opens](https://tradingkey.com/analysis/stocks/us-stocks/262347816-stock-us-vix-orcl-ant-tsla-trump-djt-tradingkey)
- [24/7 Wall St.: Micron rising 6% as JPMorgan sees memory returns](https://247wallst.com/investing/2026/12/14/susquehannas-mehdi-hosseini-cut-his-micron-target-to-1750-today-the-stock-is-rising-6-anyway-as-jpmorgan-reportedly-sees-40-plus-memory-returns/)
- [Moomoo: memory chip stocks rise broadly](https://www.moomoo.com/news/post/1007531332/us-market-move-memory-chip-stocks-rise-broadly-sandisk-sndkus)
- [Investing.com: NAHB calendar](https://www.investing.com/economic-calendar/nahb-housing-market-index-218)
- [MyFxBook: NAHB calendar](https://www.myfxbook.com/forex-economic-calendar/category/nahb-housing-market-index)
- [MetaTrader: NAHB calendar](https://www.metatrader.com/en/economic-calendar/united-states/nahb-housing-market-index)
- [Benzinga: Datadog soars as software recovers (Dec 8)](https://www.benzinga.com/trading-ideas/movers/26/12/63968429/datadog-stock-soars-as-industry-recovers-from-mondays-selloff)
- [GuruFocus: Datadog up 8.2% without company news](https://www.gurufocus.com/news/9233140/datadog-ddog-stock-is-up-82-today-without-company-news)
- [Axios: Lyft expands Waymo partnership in Nashville](https://www.axios.com/local/nashville/2026/09/09/lyft-expands-waymo-robotaxi-partnership-nashville)
- [MarketBeat: CMG](https://www.marketbeat.com/stocks/NYSE/CMG/)
- [247wallst: CMG TD Cowen downgrade (Oct)](https://247wallst.com/investing/2026/10/21/chipotle-falls-5-as-td-cowen-downgrades-cuts-target-to-32-mcdonalds-and-yum-brands-slip/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Tuesday 2026-12-15. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,492.56**
- Cash: $111,855.20
- Session P&L so far: -0.05% (new entries are blocked at -3.0%)
- Gross exposure: $20,647 (20% of equity, cap 150%)
- Net exposure: $-20,647 (-20%, cap +/-100%)
- Risk at stake (entry to stop): $1,042 (1.01% of equity, cap 4.0%) — 2.99% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| LYFT | short | 559 | 15.76 | 14.96 | +447 (+5.1%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **LYFT**, opened 2026-12-08 (session 6 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.81 | stop | 156.10 | 137.23 | 2026-12-14 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 197 | 55 | 119 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 86 | 31% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 227 brackets reached target first. Your Brier score is 0.221; saying 33% every time scores 0.221.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| AMGN | long | stop | -0.94R | $-475 | 39% |
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| LYFT | 14.96 (08:35 sip) | +0.7% | 14.86 | 0.81 (5.5%) | 14.63-18.25 | -10.1% / -10.8% | -10.2% | 11.6M |
| BA | 151.79 (08:49 sip) | +0.4% | 151.17 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 701.81 (08:49 sip) | +0.6% | 697.43 | 11.57 (1.7%) | 686.75-749.82 | -3.5% / -6.7% | -3.3% | 60.9M |
| QQQ | 637.04 (08:49 sip) | +0.8% | 631.80 | 16.04 (2.5%) | 606.23-676.49 | -2.6% / -7.9% | -1.9% | 55.8M |
| IWM | 260.94 (08:52 iex) | +0.4% | 259.87 | 4.69 (1.8%) | 255.28-277.13 | -3.2% / -5.0% | -3.9% | 26.8M |
| DIA | 487.20 (08:49 sip) | +0.4% | 485.31 | 7.20 (1.5%) | 479.40-522.50 | -3.3% / -5.3% | -3.8% | 3.3M |
| TLT | 82.05 (08:49 sip) | -0.4% | 82.34 | 0.77 (0.9%) | 78.92-82.48 | +2.1% / +2.9% | +2.1% | 38.6M |
| GLD | 337.74 (08:49 sip) | +0.7% | 335.36 | 7.69 (2.3%) | 313.96-356.53 | -0.9% / -6.6% | -3.2% | 11.0M |
| USO | 128.85 (08:49 sip) | -0.6% | 129.57 | 4.16 (3.2%) | 126.79-146.56 | -5.8% / -12.2% | -4.4% | 3.0M |
| SMH | 418.10 (08:49 sip) | +0.8% | 414.88 | 22.46 (5.4%) | 393.88-479.96 | -5.7% / -17.4% | -2.0% | 11.3M |
| XLK | 154.42 (08:49 sip) | +0.8% | 153.19 | 5.18 (3.4%) | 148.09-169.31 | -4.2% / -12.2% | -2.6% | 15.6M |
| XLF | 53.85 (08:49 sip) | +0.4% | 53.66 | 0.90 (1.7%) | 53.66-58.81 | -4.4% / -4.5% | -4.6% | 42.2M |
| XLE | 57.71 (09:02 iex) | -1.0% | 58.28 | 1.26 (2.2%) | 58.20-64.69 | -5.6% / -9.3% | -6.7% | 30.9M |
| XLV | 179.71 (08:49 sip) | +0.7% | 178.40 | 3.12 (1.7%) | 176.71-191.33 | -2.2% / -1.3% | -3.7% | 12.5M |
| XLI | 163.11 (08:35 sip) | +0.6% | 162.15 | 3.12 (1.9%) | 155.70-173.03 | -1.9% / -2.9% | -2.9% | 9.2M |
| XLY | 116.70 (08:49 sip) | +1.1% | 115.43 | 2.12 (1.8%) | 112.03-121.82 | -2.0% / -0.9% | -1.6% | 8.4M |
| XLP | 89.10 (08:35 sip) | +0.1% | 89.05 | 1.38 (1.6%) | 88.88-93.75 | -2.4% / -0.0% | -3.7% | 19.4M |
| XLU | 42.27 (08:49 sip) | +0.3% | 42.15 | 0.64 (1.5%) | 41.77-44.91 | -3.1% / -1.8% | -4.6% | 23.3M |
| XLB | 49.27 (08:49 sip) | +0.3% | 49.10 | 1.02 (2.1%) | 48.21-52.96 | -3.5% / -4.1% | -5.1% | 12.6M |
| XLRE | 43.73 (08:40 sip) | +0.4% | 43.54 | 0.60 (1.4%) | 42.40-44.78 | -0.3% / +1.0% | -1.5% | 7.6M |
| XLC | 109.44 (08:25 sip) | +0.5% | 108.85 | 2.50 (2.3%) | 99.75-112.22 | +1.2% / +1.3% | -1.0% | 6.7M |
| KRE | 61.74 (08:45 sip) | +0.3% | 61.55 | 1.41 (2.3%) | 61.51-73.02 | -9.2% / -12.0% | -6.3% | 22.7M |
| XHB | no trade today | - | 98.25 | 2.54 (2.6%) | 96.34-104.66 | -2.9% / -1.6% | -3.8% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 331.51 (09:01 iex) | -0.3% | 332.67 | 6.98 (2.1%) | 331.28-359.50 | -4.7% / -3.8% | -4.8% | 42.6M |
| MSFT | 434.88 (09:00 iex) | +1.6% | 428.19 | 14.96 (3.5%) | 427.95-526.93 | -10.3% / -15.8% | -6.6% | 27.7M |
| NVDA | 123.92 (08:49 sip) | +0.2% | 123.62 | 8.42 (6.8%) | 123.54-171.23 | -13.9% / -32.2% | -5.5% | 335.1M |
| AMZN | 257.45 (09:04 iex) | +1.6% | 253.28 | 7.82 (3.1%) | 235.96-274.00 | -1.0% / -1.3% | -0.8% | 43.3M |
| GOOGL | 268.59 (08:49 sip) | +0.7% | 266.59 | 9.58 (3.6%) | 262.07-301.45 | -5.1% / -12.1% | -7.4% | 37.8M |
| META | 672.00 (08:49 sip) | +2.0% | 659.14 | 26.75 (4.1%) | 558.25-692.65 | +4.8% / +1.0% | +1.4% | 15.3M |
| TSLA | 371.94 (08:49 sip) | +2.6% | 362.57 | 19.05 (5.3%) | 343.60-430.50 | -5.3% / -5.1% | -1.5% | 36.0M |
| AVGO | 354.00 (08:49 sip) | +1.7% | 348.12 | 18.14 (5.2%) | 278.00-369.26 | +6.5% / +4.1% | +12.2% | 32.6M |
| AMD | 412.62 (08:58 iex) | +1.0% | 408.50 | 32.44 (7.9%) | 370.40-555.01 | -8.8% / -19.5% | -4.7% | 35.4M |
| ORCL | 103.84 (08:55 iex) | +5.3% | 98.60 | 5.76 (5.8%) | 92.27-123.14 | -6.5% / -18.1% | +4.0% | 32.9M |
| NFLX | 59.34 (08:49 sip) | -0.1% | 59.41 | 2.11 (3.5%) | 56.56-62.98 | -0.4% / -6.7% | +0.7% | 39.1M |
| CRM | 164.99 (08:35 sip) | +0.3% | 164.50 | 8.47 (5.1%) | 163.75-219.20 | -11.5% / -22.8% | -8.7% | 9.5M |
| JPM | 294.58 (08:49 sip) | +0.2% | 294.09 | 7.32 (2.5%) | 292.86-346.52 | -7.3% / -10.7% | -6.6% | 7.8M |
| GS | 782.01 (08:49 sip) | +0.5% | 778.32 | 23.64 (3.0%) | 768.19-903.64 | -5.3% / -9.9% | -2.9% | 2.6M |
| BAC | 44.47 (08:49 sip) | +0.5% | 44.26 | 1.06 (2.4%) | 44.20-50.56 | -6.7% / -10.8% | -4.9% | 42.0M |
| XOM | 149.75 (08:49 sip) | -1.0% | 151.23 | 3.31 (2.2%) | 150.72-170.25 | -5.8% / -9.9% | -6.7% | 13.9M |
| CVX | 195.50 (08:45 sip) | -0.7% | 196.88 | 4.37 (2.2%) | 196.49-218.22 | -6.2% / -8.4% | -7.1% | 8.0M |
| LLY | 1,368.83 (08:49 sip) | +0.4% | 1,363.35 | 36.70 (2.7%) | 1,341.46-1,475.25 | -2.1% / +2.0% | -4.6% | 3.1M |
| UNH | 341.55 (08:45 sip) | +0.5% | 339.82 | 9.52 (2.8%) | 317.09-412.53 | -3.8% / -10.5% | -5.2% | 8.3M |
| JNJ | 260.46 (08:49 sip) | +0.4% | 259.54 | 6.27 (2.4%) | 253.52-288.81 | -3.4% / -2.6% | -3.1% | 8.3M |
| WMT | 122.62 (08:40 sip) | +0.0% | 122.60 | 2.54 (2.1%) | 122.01-132.93 | -3.7% / +0.1% | -2.3% | 23.9M |
| COST | 1,036.57 (08:49 sip) | +0.0% | 1,036.56 | 18.58 (1.8%) | 1,031.00-1,118.45 | -3.9% / +1.8% | -5.5% | 2.6M |
| HD | 341.62 (07:55 sip) | +0.6% | 339.63 | 7.86 (2.3%) | 328.15-363.36 | -2.4% / +2.9% | -3.6% | 4.9M |
| CAT | 537.00 (08:45 sip) | +0.9% | 532.20 | 20.97 (3.9%) | 508.11-604.67 | -4.7% / -16.7% | -5.6% | 3.5M |
| BA | 151.79 (08:49 sip) | +0.4% | 151.17 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |
| DAL | 83.00 (08:49 sip) | +1.6% | 81.72 | 3.00 (3.7%) | 78.04-88.10 | -1.7% / -1.0% | +1.4% | 5.1M |
| UAL | 110.62 (08:49 sip) | +1.6% | 108.84 | 4.76 (4.4%) | 98.68-114.00 | +2.2% / +2.1% | +6.7% | 4.4M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| NET | 327.68 (09:00 iex) | +5.2% | 311.54 | 26.35 (8.5%) | 265.74-389.00 | -2.8% / -1.1% | -14.0% | 5.5M |
| CMCSA | 26.76 (08:49 sip) | +2.5% | 26.11 | 0.90 (3.4%) | 24.29-27.68 | +2.0% / +9.5% | +3.8% | 30.5M |
| MU | 755.58 (08:53 iex) | +2.2% | 739.65 | 61.41 (8.3%) | 548.13-806.34 | +6.2% / -8.9% | +9.1% | 38.7M |
| MRVL | 150.09 (08:49 sip) | +1.7% | 147.51 | 11.12 (7.5%) | 117.80-165.76 | +1.6% / -21.9% | +0.5% | 28.8M |
| DDOG | 179.00 (08:35 sip) | +1.7% | 176.00 | 12.34 (7.0%) | 149.84-198.80 | +1.4% / -18.3% | +0.8% | 5.9M |
| ZS | 257.95 (08:35 sip) | +1.7% | 253.71 | 18.32 (7.2%) | 180.47-309.58 | +3.6% / +9.9% | -7.4% | 4.1M |
| TFC | 41.81 (07:30 sip) | +1.6% | 41.16 | 1.24 (3.0%) | 41.09-50.18 | -11.0% / -12.6% | -10.0% | 7.8M |
| OKTA | 199.32 (08:35 sip) | +1.5% | 196.33 | 17.76 (9.0%) | 166.80-244.99 | -3.8% / -3.4% | -5.9% | 4.2M |
| PINS | 19.03 (08:49 sip) | -2.9% | 19.60 | 1.30 (6.6%) | 16.30-22.34 | +0.8% / -3.3% | -3.3% | 14.3M |
| PFE | 27.39 (09:03 iex) | -2.0% | 27.96 | 0.62 (2.2%) | 27.31-29.40 | -1.1% / -2.6% | -3.3% | 31.0M |
| SPOT | 608.37 (08:30 sip) | -1.8% | 619.63 | 19.11 (3.1%) | 573.13-657.49 | +0.2% / +6.2% | -3.1% | 1.3M |
| WMB | 68.62 (07:45 sip) | -1.4% | 69.60 | 1.92 (2.8%) | 63.56-74.30 | +1.3% / -0.2% | -3.4% | 7.9M |
| VZ | 48.04 (08:49 sip) | -1.0% | 48.54 | 1.05 (2.2%) | 45.08-49.56 | +2.5% / +5.9% | -0.4% | 20.3M |
| COP | 124.00 (08:49 sip) | -1.0% | 125.27 | 3.43 (2.7%) | 125.25-143.55 | -7.7% / -9.6% | -7.9% | 6.8M |
| CF | 107.19 (08:20 sip) | -1.0% | 108.24 | 3.86 (3.6%) | 106.22-125.00 | -7.4% / -8.0% | -8.1% | 1.9M |
| PSX | 232.17 (08:40 sip) | -0.9% | 234.33 | 7.03 (3.0%) | 230.84-262.34 | -4.6% / -10.6% | -6.3% | 3.6M |
