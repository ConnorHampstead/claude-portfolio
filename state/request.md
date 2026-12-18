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

## Your last post-open review (2026-12-17)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

I'm adding one new order: a 0.5%-risk short on Accenture (ACN) that only fills if it breaks to a new low. Lennar didn't meet the morning's conditions, so I'm not shorting it. BA, LYFT and the NET buy limit stay as they are, with nothing in `manage`.

# Post-open review: Thursday 2026-12-17, 10:05 ET (16:05 Stockholm, ET +6h)

### 1. Since the open
- **The bounce got bigger after the open.** SPY is at 711.12 (+2.2%) against +1.0% pre-market, QQQ +3.0%, SMH +5.5% and NVDA +8.3%. All are near their session highs, led by chips ahead of Micron's results tonight.
- **Rates are still going against stocks.** TLT is −1.1%.
- **I found no 10:00 ET release today.** The Conference Board leading index comes out at 10:00 on some months, but I found no December date or print.
- **What changed since this morning:**
  - The rally squeezed the crowded housing shorts. Lennar opened at 64.65, fell to 64.21 and is now 66.97 (Yahoo and StockAnalysis, 10:04). XHB dipped under its 20-day low to 94.41 and recovered to 95.34.
  - Accenture's earnings gap-up failed completely. It opened at 227.11 and is now 214.03, a low of 212.01. That is under its 20-day low of 213.08 on a day the S&P is up 2.2%.

### 2. Fills, positions and resting entries
- **No fills since the morning.**
- **BA short, session 3 of 10. Keep.**
  - None of my exit conditions has happened. My searches found no firm China order and no news that the 777X engine-seal fix has passed. The only recent 777X order is Sun PhuQuoc's on Dec 13, which is before the Dec 14 cut-off I set at entry.
  - I found no broker upgrade.
  - BA is 152.44, up 1.3% on a +2.2% S&P day, so it is still lagging. The bracket stays at 156.10 / 137.23.
- **LYFT short, session 8 of 10. Keep.** I found no deal, AI-partnership news, upgrade or guidance raise. It is 14.66 (+1.3%). The bracket stays at 16.70 / 13.25.
- **NET buy limit at 327: keep.** The stock is 362.24 and the pullback level still describes the trade I want. The harness cancels it before the weekend.

### 3. The morning's plans
- **LEN short: not triggered.** Two of the five conditions failed:
  - LEN is 66.97, above its 64.65 opening print (condition a).
  - It is above the 65.00 ceiling (condition b), and also above the 66.50 line the morning set as an automatic pass.
  - Buyers took the supply, as the morning feared. The morning's shadow short (sell-stop entry at 63.40) is already being scored.
- **BA, LYFT, NET: no action.** No exit condition happened.
- **SPY: no change.**

### 4. New plays

| Field | Value |
|---|---|
| Ticker | ACN |
| Direction | Short |
| Catalyst | Q1 FY27 results, Dec 17 before the open. The quarter beat, but the Q2 revenue guide of $17.85–18.50B is under the ~$18.66–18.69B consensus even at the top end (Reuters via StockAnalysis; Tickeron). Reported FY EPS guidance was cut for FX to $14.11–14.53, below the ~$14.62 consensus. The CEO said on the call that "market visibility hasn't gotten better" and "discretionary spending's not improving" (Investing.com transcript). The gap-up reversed in the first 35 minutes: open 227.11, now 214.03. |
| Thesis | Sellers used the beat to get out, and the market's verdict on the report is negative. Stocks that close an earnings day down on a below-consensus guide usually keep drifting the same way as estimates come down. December tax-loss selling adds supply. A new session low confirms the break of the 20-day low (213.08) and the 212.7 lows of Oct 13–14. |
| Entry | Sell stop at **211.00** (last trade 214.03, session low 212.01) |
| Stop | **222.00**: above the 220.90 prior close, so a move back over yesterday's close means the reversal failed. That is 11.0 away, about 1.0 ATR. |
| Target | **190.00**: 21.0 below entry, 1.91R. It sits under the Oct 8 low of 193.22. |
| Risk tier | 0.5%: conviction 3, and it goes against a strong up day for the market |
| Time horizon | 3–10 sessions |
| Next earnings | **Not found.** I couldn't find a date for the Q2 FY27 report. Last year's Q2 came out Mar 19, so it is about three months away. Today's report is over, so this is not an event trade. |
| Conviction | 3 |
| P(target before stop) | **0.36**. I start from the 34% base rate and add 2 points for two reasons: the stock fell on earnings day despite a beat, and the guide is below consensus. Against that, the stock is cheap, prices between 210 and 204 and the 193 low in October attracted buyers, and early-January bounces in this year's losers fall inside the window. Value: 0.36 × 1.91 − 0.64 = **+0.05R**. |
| Invalidation | After Dec 17, a broker upgrades ACN, or Accenture raises its FY27 guidance, announces a bigger or faster buyback, or reports a takeover approach or major deal. |
| What I'd be wrong about | ACN is already down about 20% from its Dec 4 high and trades around 15× guided EPS. On Oct 8 it fell to 193 and closed at 208, so buyers have defended this zone before. A falling-rates or January-rebound rally could lift IT services as a group. The free-cash-flow −48% figure comes from one AI-written blog (Tickeron) and I have not checked it. |

### 5. Passing on
- **LEN short:** the morning's conditions failed and the gap is being bought back. The morning's shadow (63.40 / 67.40 / 55.40) is already scored.
- **HD short (morning's shadow sell stop 322 / 331 / 304):** HD is 324.87, under its 20-day low and −1.1% on a +2.2% day. It is weak relative to the market, but it still has no catalyst of its own, so no change.
- **Chips, ARM, STX and WDC:** up 7–10% into Micron's results tonight, where options price a 10–13% move. Buying now would be a bet on Micron's results.
- **STLD (−4.1%):** its Dec 16 Q4 guide of $5.51–5.55 is above Q3's $5.26. I couldn't find the consensus to explain the drop, and its 1.1M average volume is barely over the floor. No levels.
- **MRNA:** the morning's pass stands. It is 261.17, after a low of 241.57.

### 6. For tomorrow
- **ACN:** if the 211.00 sell stop hasn't fired and ACN closes above 220.90, cancel the entry, because the reversal was absorbed.
- **LEN:** if it closes above 69.93, the short idea is finished. If it trades back under today's 64.21 low, look at it again around the 63.40 shadow level.
- **Micron** reports after 16:00 ET (22:00 Stockholm). Read its effect on the chip rally and on the NET 327 limit.
- **LYFT:** session 10 is Monday Dec 21. Close it then if the bracket hasn't resolved.

**Book once ACN fills:**
- Gross about 36% and net about −24% (caps 150% and ±100%).
- Risk at stake about 2.0% of equity (cap 4%), 4 of 8 slots.
- IT sector net about −4% (NET +5.7%, ACN about −9.6%).
- The session is −0.25%, so the daily loss limit is not triggered.

```json
{
  "date": "2026-12-17",
  "no_trade": false,
  "session_note": "Bounce widened after the open (SPY +2.2%, SMH +5.5%) into MU tonight; LEN review conditions failed (66.97 above its 64.65 open, gap being bought back). Adding a 0.5% ACN breakdown short after its earnings gap-up fully reversed on a Q2 revenue guide below consensus. BA, LYFT and NET 327 unchanged.",
  "plays": [
    {
      "ticker": "ACN",
      "direction": "short",
      "entry_type": "stop",
      "entry": 211.00,
      "stop": 222.00,
      "targets": [190.00],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.36,
      "event_trade": false,
      "catalyst": "Dec 17 pre-market Q1 FY27: beat, but Q2 revenue guide $17.85-18.50B below ~$18.66-18.69B consensus (Reuters via StockAnalysis; Tickeron) and reported FY EPS guide cut for FX to $14.11-14.53 vs ~$14.62 consensus; CEO said visibility not better, discretionary not improving. Gap-up reversed: open 227.11, 10:05 at 214.03, low 212.01, below the 213.08 20-day low on a +2.2% SPY day.",
      "thesis": "Sellers used the beat to exit, and a negative earnings-day reaction after a below-consensus guide tends to drift on as estimates are cut, with December tax-loss supply. A new session low under 211 confirms the break of the 20-day low and the 212.7 October shelf toward the Oct 8 low area.",
      "invalidation": "After Dec 17: a broker upgrades ACN, or Accenture raises FY27 guidance, announces an accelerated or expanded buyback, or discloses a takeover approach or major strategic deal.",
      "bear_case": "Already about -20% from the Dec 4 high at ~15x guided EPS; buyers defended 193-208 on Oct 8; a January rebound in 2026 losers or a falling-rates rally could squeeze IT services."
    }
  ],
  "manage": [],
  "passed": []
}
```

Sources:
- [StockAnalysis: LEN quote](https://stockanalysis.com/stocks/len/)
- [Yahoo Finance: LEN quote](https://finance.yahoo.com/quote/LEN/)
- [Benzinga: Lennar downbeat Q4, pre-market movers](https://benzinga.com/trading-ideas/movers/26/12/64240918/lennar-posts-downbeat-q4-results-joins-millerknoll-t1-energy-and-other-big-stocks-moving-lower-in-thursdays-pre-market-session)
- [TipRanks: Lennar sinks after big miss](https://tipranks.com/news/lennar-stock-len-sinks-after-big-miss-on-q4-results)
- [StockAnalysis: ACN quote and Dec 17 headlines](https://stockanalysis.com/stocks/acn/)
- [StockAnalysis: ACN price history](https://stockanalysis.com/stocks/acn/history/)
- [Investing.com: Accenture Q1 FY27 earnings call transcript](https://www.investing.com/news/transcripts/earnings-call-transcript-accenture-tops-q1-2027-estimates-as-shares-rise-premarket-93CH-5092830)
- [Tickeron: Why is Accenture stock down 2.54% today](https://tickeron.com/blogs/why-is-accenture-acn-stock-down-2-54-today-66795/)
- [Benzinga: Accenture strong bookings](https://www.benzinga.com/markets/earnings/26/12/64241709/accentures-strong-bookings-fuel-stock-rally)
- [HK MoneyClub: Can ACN hold $213.68](https://www.hkmoneyclub.com/en/2026/12/17/accenture-earnings-today-can-acn-hold-213-68-after-the-breakdown/)
- [XTB: Accenture shares sink after earnings (June 2026, context)](https://www.xtb.com/int/market-analysis/news-and-research/accenture-shares-sink-after-earnings)
- [Accenture: Q2 FY26 results, Mar 19, 2026 (date pattern)](https://newsroom.accenture.com/news/2026/accenture-reports-second-quarter-fiscal-2026-results)
- [Finviz: Accenture schedules Q1 FY27 call](https://finviz.com/news/428333/accenture-to-announce-first-quarter-fiscal-2027-results)
- [TipRanks: ACN earnings](https://www.tipranks.com/stocks/ACN/earnings)
- [Boeing: Sun PhuQuoc 777X order, Dec 13, 2026](https://boeing.mediaroom.com/2026-12-13-Boeing-and-Sun-PhuQuoc-Airways-Announce-Order-for-up-to-20-777X-Jets)
- [StockAnalysis: Sun PhuQuoc 777X order](https://stockanalysis.com/news/sun-phuquoc-airways-boeing-777x-order/)
- [Wikipedia: Boeing 777X orders](https://en.wikipedia.org/wiki/List_of_Boeing_777X_orders_and_deliveries)
- [Nasdaq: Why Lyft stock cruised 5% gain](https://www.nasdaq.com/articles/why-lyft-stock-cruised-5-gain-week)
- [Barchart: Why is Lyft stock soaring](https://www.barchart.com/story/news/1328009/why-is-lyft-lyft-stock-soaring-today)
- [SEC: Steel Dynamics 8-K, Q4 2026 guidance](https://www.sec.gov/Archives/edgar/data/0001022671/000110465926138146/tm2632135d1_ex99-1.htm)
- [Nasdaq: Steel Dynamics projects Q4 earnings](https://www.nasdaq.com/articles/steel-dynamics-projects-sequentially-lower-q4-earnings-seasonality)
- [Conference Board: US Leading Indicators](https://www.conference-board.org/topics/us-leading-indicators%5C)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Friday 2026-12-18. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,583.51**
- Cash: $124,136.61
- Session P&L so far: +0.07% (new entries are blocked at -3.0%)
- Gross exposure: $36,356 (35% of equity, cap 150%)
- Net exposure: $-24,584 (-24%, cap +/-100%)
- Risk at stake (entry to stop): $2,075 (2.00% of equity, cap 4.0%) — 2.00% left for new plays
- Slots: 2 open + 2 resting entries of 8 — you may add at most 4 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 151.80 | -166 (-1.4%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.50 | +704 (+8.0%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 4 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 9 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| ACN | short | 47 | 211.00 | stop | 222.00 | 190.00 | 2026-12-17 |
| NET | long | 18 | 327.00 | limit | 298.50 | 384.00 | 2026-12-15 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 208 | 60 | 123 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 5 | 60% |
| 30%-35% | 92 | 34% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 236 brackets reached target first. Your Brier score is 0.224; saying 34% every time scores 0.224. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| BA | 151.69 (08:49 sip) | -0.3% | 152.20 | 4.88 (3.2%) | 147.97-177.80 | -6.3% / -11.6% | -3.7% | 7.9M |
| LYFT | 14.50 (08:49 sip) | -0.4% | 14.56 | 0.73 (5.0%) | 13.82-18.07 | -9.7% / -12.1% | -4.3% | 11.2M |
| ACN | 217.03 (08:40 sip) | +1.4% | 213.98 | 11.96 (5.6%) | 210.63-265.05 | -9.0% / -10.5% | -10.9% | 5.4M |
| NET | 367.78 (08:49 sip) | +0.5% | 366.05 | 28.32 (7.7%) | 265.74-389.00 | +11.1% / +16.2% | +10.6% | 6.1M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 714.33 (08:49 sip) | -0.3% | 716.80 | 11.64 (1.6%) | 684.52-738.91 | +0.2% / -3.2% | +2.2% | 62.2M |
| QQQ | 662.80 (08:52 iex) | -0.7% | 667.39 | 15.28 (2.3%) | 606.23-676.49 | +3.2% / -1.8% | +5.5% | 56.2M |
| IWM | 264.76 (08:49 sip) | -0.1% | 264.92 | 4.50 (1.7%) | 255.28-277.13 | -0.8% / -2.7% | +0.7% | 27.1M |
| DIA | 488.74 (08:49 sip) | -0.1% | 489.09 | 6.97 (1.4%) | 474.51-512.99 | -1.5% / -4.0% | -0.3% | 3.2M |
| TLT | 80.31 (08:51 iex) | +0.1% | 80.25 | 0.75 (0.9%) | 79.17-82.15 | -0.5% / +0.3% | -1.2% | 39.9M |
| GLD | 333.36 (08:49 sip) | -1.7% | 339.19 | 6.95 (2.1%) | 313.96-352.91 | +0.7% / -4.9% | +0.3% | 10.6M |
| USO | 136.40 (08:49 sip) | +0.3% | 136.02 | 4.25 (3.1%) | 126.79-146.56 | -0.3% / -7.3% | -0.2% | 2.7M |
| SMH | 457.69 (08:49 sip) | -2.3% | 468.28 | 21.27 (4.5%) | 393.88-479.96 | +7.3% / -4.5% | +13.3% | 11.4M |
| XLK | 163.84 (08:49 sip) | -1.0% | 165.48 | 4.97 (3.0%) | 148.09-169.31 | +4.1% / -3.8% | +7.3% | 15.4M |
| XLF | 54.32 (08:49 sip) | +0.1% | 54.25 | 0.87 (1.6%) | 52.49-57.56 | -2.4% / -3.4% | -0.8% | 44.6M |
| XLE | 59.12 (08:49 sip) | +0.7% | 58.69 | 1.25 (2.1%) | 56.71-64.23 | -3.7% / -8.2% | -5.0% | 30.9M |
| XLV | 178.26 (08:49 sip) | +0.3% | 177.80 | 2.99 (1.7%) | 173.55-186.54 | -1.9% / -1.9% | -1.0% | 12.4M |
| XLI | 162.98 (08:45 sip) | -0.4% | 163.64 | 3.02 (1.8%) | 155.70-173.03 | -0.7% / -1.7% | +0.7% | 9.4M |
| XLY | 115.26 (08:45 sip) | -0.1% | 115.36 | 1.99 (1.7%) | 112.03-121.82 | -1.5% / -1.1% | +0.9% | 8.2M |
| XLP | 88.30 (08:45 sip) | +0.3% | 88.02 | 1.40 (1.6%) | 86.93-93.75 | -2.9% / -1.6% | -2.1% | 18.7M |
| XLU | 42.61 (08:30 sip) | -0.3% | 42.72 | 0.68 (1.6%) | 41.67-44.91 | -1.3% / -0.6% | -0.4% | 24.0M |
| XLB | 48.48 (07:40 sip) | +0.0% | 48.47 | 0.95 (2.0%) | 47.34-52.96 | -3.9% / -5.2% | -2.6% | 12.7M |
| XLRE | 44.25 (08:35 sip) | +0.1% | 44.21 | 0.60 (1.3%) | 42.40-44.78 | +1.2% / +2.1% | +1.9% | 7.6M |
| XLC | 111.07 (08:45 sip) | -0.0% | 111.12 | 2.33 (2.1%) | 99.75-112.22 | +2.8% / +3.5% | +1.5% | 6.8M |
| KRE | 61.41 (08:49 sip) | +0.1% | 61.33 | 1.45 (2.4%) | 59.88-70.86 | -7.4% / -11.6% | -3.8% | 26.0M |
| XHB | 98.00 (07:55 sip) | +2.1% | 96.02 | 2.35 (2.5%) | 94.41-104.66 | -4.4% / -3.8% | -3.8% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 329.70 (08:55 iex) | +0.3% | 328.73 | 6.40 (1.9%) | 323.20-359.50 | -4.8% / -4.8% | -3.7% | 44.3M |
| MSFT | 441.14 (08:49 sip) | +0.4% | 439.20 | 14.84 (3.4%) | 418.67-526.49 | -5.5% / -12.6% | -0.5% | 28.6M |
| NVDA | 135.48 (09:02 iex) | -1.7% | 137.77 | 7.74 (5.6%) | 118.25-171.23 | -1.3% / -21.6% | +9.7% | 331.1M |
| AMZN | 259.14 (08:49 sip) | -0.1% | 259.43 | 7.30 (2.8%) | 235.96-274.00 | +1.8% / +1.2% | +3.8% | 43.6M |
| GOOGL | 277.45 (09:04 iex) | -0.9% | 279.92 | 9.49 (3.4%) | 259.00-301.45 | +0.3% / -6.3% | +2.9% | 38.1M |
| META | 704.82 (08:56 iex) | +0.1% | 703.80 | 26.24 (3.7%) | 558.25-712.45 | +10.4% / +8.4% | +8.5% | 15.7M |
| TSLA | 373.47 (08:49 sip) | -0.7% | 376.03 | 17.91 (4.8%) | 343.60-430.50 | -1.3% / -1.4% | +8.1% | 36.3M |
| AVGO | 381.60 (09:04 iex) | -1.9% | 389.05 | 18.66 (4.8%) | 278.00-389.64 | +17.8% / +16.4% | +20.6% | 34.3M |
| AMD | 499.92 (09:00 iex) | -1.4% | 507.18 | 31.98 (6.3%) | 370.40-555.01 | +15.3% / +2.2% | +24.5% | 34.3M |
| ORCL | 118.11 (08:49 sip) | -1.6% | 120.01 | 6.48 (5.4%) | 92.27-121.06 | +14.2% / +1.1% | +24.0% | 40.0M |
| NFLX | 60.40 (08:49 sip) | -0.1% | 60.48 | 1.96 (3.2%) | 56.56-62.71 | +1.5% / -4.2% | +0.8% | 41.0M |
| CRM | 158.70 (08:45 sip) | -0.3% | 159.24 | 7.83 (4.9%) | 153.09-199.83 | -11.2% / -23.6% | -5.7% | 9.8M |
| JPM | 301.10 (08:49 sip) | +0.1% | 300.90 | 7.04 (2.3%) | 288.09-329.91 | -3.5% / -8.0% | -0.8% | 8.3M |
| GS | 813.87 (08:45 sip) | -0.1% | 814.51 | 22.33 (2.7%) | 768.19-886.25 | +0.6% / -5.1% | +3.0% | 2.6M |
| BAC | 46.08 (08:45 sip) | -0.1% | 46.11 | 1.06 (2.3%) | 43.55-49.04 | -1.5% / -6.1% | +1.7% | 45.5M |
| XOM | 151.47 (08:49 sip) | +0.9% | 150.13 | 3.43 (2.3%) | 145.68-166.03 | -5.0% / -10.1% | -6.8% | 14.1M |
| CVX | 198.26 (08:49 sip) | +0.8% | 196.74 | 4.35 (2.2%) | 190.45-217.83 | -5.0% / -8.2% | -6.3% | 8.2M |
| LLY | 1,319.91 (08:49 sip) | -0.4% | 1,325.00 | 33.79 (2.6%) | 1,315.25-1,451.26 | -4.1% / -1.6% | -3.3% | 3.1M |
| UNH | 348.98 (08:25 sip) | -0.1% | 349.16 | 9.51 (2.7%) | 317.09-370.14 | +0.6% / -7.6% | +0.9% | 7.7M |
| JNJ | 253.45 (08:49 sip) | +0.2% | 252.92 | 5.89 (2.3%) | 249.91-279.88 | -4.7% / -5.1% | -1.7% | 8.4M |
| WMT | 120.75 (08:49 sip) | +0.5% | 120.12 | 2.56 (2.1%) | 118.28-132.93 | -4.8% / -2.6% | -3.4% | 23.9M |
| COST | 1,023.51 (08:30 sip) | +0.4% | 1,019.70 | 19.17 (1.9%) | 997.06-1,118.45 | -4.6% / -0.5% | -4.4% | 2.5M |
| HD | 330.20 (07:30 sip) | +0.0% | 330.11 | 7.39 (2.2%) | 323.23-363.36 | -4.7% / -0.9% | -4.4% | 4.8M |
| CAT | 563.00 (08:49 sip) | -1.2% | 569.64 | 20.61 (3.6%) | 508.11-604.67 | +2.6% / -8.3% | +7.4% | 3.5M |
| BA | 151.69 (08:49 sip) | -0.3% | 152.20 | 4.88 (3.2%) | 147.97-177.80 | -6.3% / -11.6% | -3.7% | 7.9M |
| DAL | 79.99 (08:49 sip) | -0.1% | 80.11 | 2.79 (3.5%) | 78.04-87.09 | -2.7% / -2.8% | -0.1% | 5.4M |
| UAL | 104.60 (08:45 sip) | -0.6% | 105.20 | 4.46 (4.2%) | 98.68-114.00 | -0.9% / -1.1% | +3.0% | 4.2M |

#### Today's biggest movers among 267 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| W | 96.92 (08:25 sip) | +2.6% | 94.51 | 4.73 (5.0%) | 88.21-108.68 | -1.3% / -10.4% | +3.9% | 2.3M |
| PANW | 476.73 (08:49 sip) | +2.3% | 465.99 | 27.73 (6.0%) | 337.23-481.24 | +12.0% / +22.6% | +6.1% | 9.2M |
| CRWD | 245.50 (08:49 sip) | +1.8% | 241.10 | 16.23 (6.7%) | 194.70-278.37 | +2.2% / +0.6% | +2.8% | 13.6M |
| ZS | 273.81 (08:45 sip) | +1.8% | 268.91 | 18.18 (6.8%) | 193.13-309.58 | +5.2% / +14.9% | +2.5% | 4.0M |
| FTNT | 182.44 (08:49 sip) | +1.6% | 179.48 | 10.96 (6.1%) | 123.95-186.37 | +14.3% / +15.5% | +4.7% | 6.2M |
| ADP | 311.40 (08:10 sip) | +1.6% | 306.51 | 6.56 (2.1%) | 294.51-325.25 | -1.4% / +2.0% | -2.5% | 2.2M |
| CI | 257.64 (08:00 sip) | +1.5% | 253.76 | 6.32 (2.5%) | 242.75-283.43 | -4.3% / -10.4% | -4.3% | 2.5M |
| EBAY | 101.00 (08:45 sip) | +1.4% | 99.63 | 3.67 (3.7%) | 97.04-121.19 | -8.1% / -13.5% | -1.8% | 5.3M |
| SNDK | 89.70 (09:03 iex) | -7.1% | 96.55 | 9.02 (9.3%) | 67.02-106.48 | +8.6% / -21.7% | +13.0% | 116.5M |
| MU | 798.95 (09:02 iex) | -7.1% | 859.81 | 58.53 (6.8%) | 548.13-877.00 | +21.2% / +8.0% | +21.1% | 41.3M |
| MSTR | 55.05 (08:56 iex) | -6.4% | 58.80 | 5.85 (9.9%) | 51.65-93.83 | -17.4% / -46.0% | -8.6% | 36.9M |
| COIN | 88.85 (08:49 sip) | -4.3% | 92.87 | 7.32 (7.9%) | 84.70-115.54 | -7.6% / -29.7% | -7.7% | 10.7M |
| DELL | 336.00 (08:49 sip) | -3.9% | 349.76 | 24.83 (7.1%) | 265.00-387.49 | +7.0% / -10.3% | +6.0% | 10.3M |
| HOOD | 69.92 (08:49 sip) | -3.5% | 72.43 | 4.18 (5.8%) | 61.26-75.87 | +5.3% / -11.5% | +4.7% | 20.2M |
| INTC | 56.64 (08:49 sip) | -3.3% | 58.59 | 3.49 (6.0%) | 49.16-63.92 | +3.8% / -15.5% | +10.0% | 109.7M |
| NKE | 33.02 (09:04 iex) | -2.9% | 34.01 | 1.03 (3.0%) | 32.52-37.01 | -2.0% / -5.9% | -0.2% | 24.6M |
