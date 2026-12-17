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

## Your last post-open review (2026-12-16)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Wednesday 2026-12-16
*Written 10:05 ET (16:05 Stockholm, ET +6h). The cash session closes at 16:00 ET (22:00 Stockholm).*

No new trades, closes or order changes. JBL failed the morning's entry test and UNH never reached its trigger. BA and LYFT stay open as they are, and the NET buy limit at 327 stays.

### 1. Since the open

- **The 09:45 PMIs were a large miss.** These are verified from InvestingLive and MLQ.
  - Composite 51.3, down from 53.7 and a 9-month low.
  - Services 51.7 against 54.4 expected; manufacturing 52.2 against 54.0.
  - S&P Global says input-cost inflation sped up.
  - That combination is weak growth with sticky prices, which does not let the Fed off its hiking path.
- **Markets barely reacted.**
  - SPY 689.36 (+0.1%), with a session low of 688.33, still above the 686.75 20-day low. The Dow is negative for the year.
  - TLT −0.6%; the 10-year is about 4.85% and the dollar index 106.4, its highest since March 2025.
  - The chip bounce is holding (SMH +4.2%), but the rest of the market is red: DIA, IWM and 9 of the 11 sector ETFs.
- **Compared with the morning:** the regime and the short-side edge are confirmed. The one new fact is that JBL's gap is being sold.

### 2. Fills, positions and resting entries

- **BA short (session 2 of 10): keep.** It is at 148.19, under its 149.62 20-day low. I found no firm Chinese order from Boeing, the White House or China's commerce ministry since Dec 14; the latest dated order is Xiamen Airlines' 50 jets on Nov 24. I also found no seal validation and no upgrade. The invalidation has not happened, so the bracket (stop 156.10, target 137.23) stands.
- **LYFT short (session 7 of 10): keep.** It is at 13.89, under its 13.98 20-day low. I found no deal, AV partnership, guidance raise, upgrade or MoffettNathanson reversal. The bracket (stop 16.70, target 13.25) stands. Session 10 is Monday Dec 21.
- **NET resting buy limit at 327 (stop 298.50, target 384): keep.** NET opened at 355.74 and has faded to 349.80. The level still describes the trade I want, a pullback into the gap. The harness clears it before the weekend.
- **Fills:** none today.

### 3. The morning's plans

- **JBL long: dropped, because a condition failed.**
  - The plan needed the price above the 09:30 opening print, and above 272. JBL opened at about 287.1 (StockAnalysis and Investing.com agree), hit a high of 293.50 and a low of 266.72, and is now about 272–273.
  - That is 5% under its open. The other three conditions held, but the morning's rule was explicit: under the opening print means pass, because supply is absorbing the news.
  - I found no post-earnings broker actions yet. BofA's $380 target is from Dec 15.
- **UNH breakdown short: not triggered.** UNH opened at 326.94, bottomed at 325.25 and reversed to 336.67, about flat on the day. That is nowhere near 317. I could not find coverage of the investor day that would explain the reversal.
- **BA (close only on a firm order or seal validation):** neither happened, so it is held.
- **NET (no action):** the limit stays at 327.

### 4. New plays

None. I looked at each of today's movers that had a dated reason:

- **PFE short.** This is day 2 of the Dec 15 2027 guidance cut (adjusted EPS $2.70–2.90 against $2.95 consensus), followed today by target cuts from Morgan Stanley and Goldman to $24 and BofA to $27.
  - It has already fallen about 8% in two sessions, roughly 3.4 ATR.
  - HSBC upgraded it to Buy ($35) today, and its yield near 6.7% (from my memory of the dividend, not checked today) draws value buyers.
  - At my own P of 0.28 the value is −0.16R.
- **ACN.** It is down 5.4% into its own earnings at 08:00 ET tomorrow (company release of Dec 1). That is a binary under rule 8, and I have no edge on the print.

### 5. Passing on

- **JBL reclaim long:**
  - Entry: buy stop 288.00, above the open.
  - Stop: 266.00, under the session low.
  - Target: 332.00 (2R).
  - P(target first): 0.30, value −0.10R. Conviction 2.
  - The open was sold hard. This only works if buyers get back above 287.
- **PFE continuation short:**
  - Entry: sell stop 25.55.
  - Stop: 26.65, above the prior close.
  - Target: 23.35 (2R).
  - P(target first): 0.28. Conviction 2.
  - It is late after a 3.4 ATR move, and the HSBC upgrade cuts against it.
- **ACN short:** earnings are tomorrow before the open, so it is a binary and I set no levels.
- **UNH long on the reversal:** I could not find a dated reason for the bounce from 325 to 337. I won't trade a move I can't explain.

### 6. For tomorrow

- **JBL:** a long is worth reviewing only if JBL holds above today's 266.72 low and gets back above 287. A close under about 260.8 (half the gap filled) kills the idea.
- **Thursday's calendar:**
  - 08:00 ET: ACN reports.
  - 08:30 ET (14:30 Stockholm): Philly Fed, jobless claims and housing starts.
  - During the day: Lutnick testifies to the Senate Banking Committee.
  - After the close: MU reports (two-way risk for SMH and the chip bounce).
- **SPY:** the 686.75 20-day low is still the level for an index short. The morning's shadow sell stop at 685.50 stands as written.
- **LYFT:** its tenth session is Monday Dec 21. Close it then if the bracket hasn't resolved.

**Book state if NET fills:** gross exposure about 25% of equity (cap 150%), net about −13% (cap ±100%). Risk at stake is 1.49% of the 4% cap, with 3 of 8 slots used. The daily loss limit is not triggered: the session is up 0.29%.

```json
{
  "date": "2026-12-16",
  "no_trade": true,
  "session_note": "Flash PMI composite 51.3 vs ~54 (9-month low, input costs up): weak growth with sticky prices, short edge intact. JBL failed the review condition (trading ~272 vs a 287 open, low 266.72), so it was dropped; UNH reversed to 336.67, so the breakdown never triggered. BA and LYFT held (no invalidation), NET 327 limit kept. I would act on a JBL long only if it reclaims 287 while holding 266.72.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "JBL",
      "direction": "long",
      "entry_type": "stop",
      "entry": 288.00,
      "stop": 266.00,
      "targets": [332.00],
      "p_target_first": 0.30,
      "reason": "Morning review condition failed: opened ~287.1, high 293.50, faded to ~272 (low 266.72). Shadow reclaim-of-open trigger; supply absorbing a beat-and-raise gap 3x the implied move. Conviction 2, value -0.10R."
    },
    {
      "ticker": "PFE",
      "direction": "short",
      "entry_type": "stop",
      "entry": 25.55,
      "stop": 26.65,
      "targets": [23.35],
      "p_target_first": 0.28,
      "reason": "Day-2 continuation of the Dec 15 2027 guide (adj EPS $2.70-2.90 vs $2.95) with MS/GS target cuts to $24 on Dec 16, but already ~3.4 ATR down in two sessions, HSBC upgraded to Buy ($35) today, and the dividend yield is ~6.7%. Conviction 2, value -0.16R."
    }
  ]
}
```

Sources:
- [InvestingLive: US December flash services PMI 51.7 vs 54.4 expected](https://investinglive.com/news/us-december-s-p-global-flash-services-pmi-51-7-vs-54-4-expected/)
- [MLQ: US flash PMI falls to 51.3](https://mlq.ai/news/us-flash-pmi-falls-to-513-as-services-and-factories-miss-forecasts/)
- [ChainCatcher: US December PMI preliminary](https://www.chaincatcher.com/en/article/2313503)
- [StockAnalysis: JBL quote, 10:04 ET](https://stockanalysis.com/stocks/jbl/)
- [Investing.com: JBL quote](https://www.investing.com/equities/jabil-circuit)
- [Tickeron: why JBL is up today](https://tickeron.com/blogs/why-is-jabil-inc-jbl-stock-up-15-47-today-65594/)
- [MarketBeat: BofA $380 target on JBL, Dec 15](https://www.marketbeat.com/instant-alerts/analyst-jabil-nyse-jbl-given-a-38000-price-target-by-bank-of-america-analysts-2026-12-15/)
- [Unusual Whales: premarket brief, Jabil](https://unusualwhales.com/news/premarket-brief-stocks-jabil-heico-nordson-2026-12-16)
- [Yahoo Finance: stock market today live, Dec 16](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-16-dow-sp-500-nasdaq-093640971.html)
- [CNBC: Pfizer 2027 guidance](https://www.cnbc.com/2026/12/15/pfizer-2027-earnings-guidance.html)
- [Investing.com: Morgan Stanley cuts PFE target to $24](https://www.investing.com/news/analyst-ratings/pfizer-stock-price-target-cut-to-24-by-morgan-stanley-on-2027-guidance-93CH-5089455)
- [Investing.com: BofA cuts PFE target to $27](https://www.investing.com/news/analyst-ratings/pfizer-stock-price-target-cut-to-27-by-bofa-on-weak-fy27-outlook-93CH-5089457)
- [TipRanks/The Fly: Goldman cuts PFE target to $24](https://www.tipranks.com/news/the-fly/pfizer-price-target-lowered-to-24-from-28-at-goldman-sachs-thefly-news)
- [24/7 Wall St: Wednesday's analyst calls (Pfizer)](https://247wallst.com/investing/2026/12/16/wednesdays-top-analysts-dividend-stock-calls-from-wall-street-pfizer-general-motors-general-dynamics-and-more/)
- [Accenture newsroom: Q1 FY27 results date](https://newsroom.accenture.com/news/2026/accenture-to-announce-first-quarter-fiscal-2027-results)
- [TradingKey: ACN down on Dec 15](https://www.tradingkey.com/news/market-movers/262350021-market-movers-acn-20261215)
- [SCMP: Chinese airline orders 50 Boeing jets](https://www.scmp.com/economy/china-economy/article/3375665/chinese-airline-places-order-50-boeing-jets-trump-hints-bigger-deal)
- [KOMO: Boeing lands $7.4B China deal](https://komonews.com/news/local/story/boeing-lands-74b-china-deal-its-first-major-order-from-a-chinese-airline-since-2017-bloomberg-737-max-8-china-leeham-apec-summit-president-donald-trump)
- [TIKR: Barclays on Boeing](https://www.tikr.com/blog/boeing-keeps-sliding-why-barclays-sees-54-upside)
- [Finviz: why Lyft stock is down](https://finviz.com/news/167799/why-lyft-lyft-stock-is-down-today)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Thursday 2026-12-17. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,589.70**
- Cash: $124,136.61
- Session P&L so far: -0.11% (new entries are blocked at -3.0%)
- Gross exposure: $26,433 (26% of equity, cap 150%)
- Net exposure: $-14,661 (-14%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.50% of equity, cap 4.0%) — 2.50% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 151.38 | -132 (-1.1%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.55 | +676 (+7.7%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 3 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 8 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| NET | long | 18 | 327.00 | limit | 298.50 | 384.00 | 2026-12-15 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 204 | 59 | 120 | -0.05R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 3 | 100% |
| 30%-35% | 90 | 33% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 232 brackets reached target first. Your Brier score is 0.225; saying 34% every time scores 0.225. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| BA | 151.21 (08:49 sip) | +0.5% | 150.52 | 4.86 (3.2%) | 147.97-177.80 | -7.6% / -13.0% | -7.3% | 7.7M |
| LYFT | 14.55 (08:49 sip) | +0.5% | 14.48 | 0.78 (5.4%) | 13.82-18.25 | -11.0% / -12.7% | -8.1% | 11.6M |
| NET | 358.50 (08:45 sip) | +2.9% | 348.51 | 28.08 (8.1%) | 265.74-389.00 | +6.9% / +10.7% | -0.3% | 6.0M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 703.26 (08:49 sip) | +1.0% | 696.15 | 10.92 (1.6%) | 686.75-741.32 | -3.1% / -6.4% | -3.9% | 60.9M |
| QQQ | 648.62 (08:49 sip) | +1.5% | 638.94 | 14.47 (2.3%) | 606.23-676.49 | -1.1% / -6.2% | -2.3% | 55.5M |
| IWM | 260.22 (09:00 iex) | +0.6% | 258.54 | 4.40 (1.7%) | 255.28-277.13 | -3.2% / -5.1% | -4.7% | 26.7M |
| DIA | 481.62 (08:49 sip) | +0.5% | 479.43 | 6.67 (1.4%) | 475.61-514.18 | -3.8% / -6.2% | -5.5% | 3.3M |
| TLT | 81.02 (08:49 sip) | -0.8% | 81.64 | 0.75 (0.9%) | 79.49-82.48 | +0.8% / +1.7% | +0.7% | 39.3M |
| GLD | 336.60 (08:49 sip) | +0.4% | 335.09 | 7.06 (2.1%) | 313.96-352.91 | -0.6% / -6.2% | -5.0% | 10.9M |
| USO | 135.74 (08:49 sip) | +2.6% | 132.34 | 4.09 (3.1%) | 126.79-146.56 | -3.0% / -9.9% | -3.6% | 2.9M |
| SMH | 444.90 (08:49 sip) | +2.9% | 432.29 | 19.97 (4.6%) | 393.88-479.96 | -0.8% / -12.4% | -0.8% | 11.1M |
| XLK | 159.88 (08:49 sip) | +2.1% | 156.54 | 4.65 (3.0%) | 148.09-169.31 | -1.5% / -9.3% | -2.7% | 15.4M |
| XLF | 53.33 (08:49 sip) | +0.3% | 53.17 | 0.85 (1.6%) | 52.49-57.56 | -4.5% / -5.3% | -5.4% | 44.3M |
| XLE | 57.93 (08:49 sip) | +1.3% | 57.19 | 1.22 (2.1%) | 56.71-64.23 | -6.3% / -10.7% | -9.0% | 32.1M |
| XLV | 177.09 (08:49 sip) | +0.4% | 176.34 | 2.97 (1.7%) | 173.55-186.54 | -2.8% / -2.6% | -4.1% | 12.8M |
| XLI | 161.20 (08:49 sip) | +0.7% | 160.12 | 2.96 (1.8%) | 155.70-173.03 | -2.8% / -3.9% | -5.0% | 9.4M |
| XLY | 113.89 (08:49 sip) | +0.5% | 113.33 | 2.02 (1.8%) | 112.03-121.82 | -3.4% / -2.7% | -2.9% | 8.2M |
| XLP | 87.13 (08:49 sip) | -0.7% | 87.72 | 1.38 (1.6%) | 86.93-93.75 | -3.4% / -1.8% | -4.0% | 19.3M |
| XLU | 41.91 (08:45 sip) | -0.1% | 41.96 | 0.64 (1.5%) | 41.67-44.91 | -3.2% / -2.3% | -4.0% | 23.7M |
| XLB | 48.06 (08:49 sip) | +0.3% | 47.94 | 0.98 (2.0%) | 47.34-52.96 | -5.1% / -6.2% | -7.4% | 12.7M |
| XLRE | 43.66 (08:49 sip) | -0.2% | 43.76 | 0.57 (1.3%) | 42.40-44.78 | +0.3% / +1.2% | -1.0% | 7.6M |
| XLC | 109.20 (08:10 sip) | +0.4% | 108.80 | 2.31 (2.1%) | 99.75-112.22 | +0.9% / +1.3% | -2.3% | 6.7M |
| KRE | 61.05 (08:49 sip) | +0.8% | 60.54 | 1.42 (2.3%) | 59.88-71.25 | -9.2% / -13.0% | -7.1% | 25.3M |
| XHB | 94.80 (08:05 sip) | -0.7% | 95.50 | 2.33 (2.4%) | 94.63-104.66 | -5.2% / -4.3% | -7.9% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 327.70 (08:49 sip) | +0.3% | 326.57 | 6.33 (1.9%) | 323.20-359.50 | -5.8% / -5.5% | -7.3% | 42.9M |
| MSFT | 428.39 (08:52 iex) | +1.4% | 422.29 | 14.27 (3.4%) | 418.67-526.49 | -9.8% / -16.3% | -7.8% | 27.9M |
| NVDA | 129.60 (08:59 iex) | +5.1% | 123.28 | 7.13 (5.8%) | 118.25-171.23 | -12.1% / -30.6% | -7.2% | 329.1M |
| AMZN | 254.39 (09:04 iex) | +1.6% | 250.29 | 7.36 (2.9%) | 235.96-274.00 | -1.9% / -2.4% | -2.8% | 43.3M |
| GOOGL | 270.61 (08:49 sip) | +1.7% | 266.00 | 9.11 (3.4%) | 259.00-301.45 | -4.7% / -11.3% | -5.9% | 37.6M |
| META | 688.15 (08:49 sip) | +1.5% | 677.91 | 25.68 (3.8%) | 558.25-692.65 | +7.0% / +4.3% | +4.2% | 15.4M |
| TSLA | 372.00 (08:49 sip) | +2.3% | 363.56 | 18.16 (5.0%) | 343.60-430.50 | -4.6% / -4.6% | +4.2% | 36.3M |
| AVGO | 366.73 (08:49 sip) | +1.7% | 360.68 | 17.47 (4.8%) | 278.00-369.26 | +9.8% / +8.0% | +14.0% | 33.5M |
| AMD | 468.58 (08:49 sip) | +3.1% | 454.45 | 30.08 (6.6%) | 370.40-555.01 | +3.0% / -8.9% | +3.8% | 34.5M |
| ORCL | 115.98 (08:49 sip) | +3.2% | 112.42 | 6.12 (5.4%) | 92.27-118.70 | +7.2% / -5.6% | +13.2% | 38.4M |
| NFLX | 59.85 (08:49 sip) | +0.4% | 59.60 | 1.98 (3.3%) | 56.56-62.71 | +0.1% / -5.8% | -0.6% | 40.2M |
| CRM | 157.51 (08:49 sip) | +0.8% | 156.33 | 7.83 (5.0%) | 153.09-199.83 | -13.5% / -25.5% | -10.3% | 9.8M |
| JPM | 294.20 (08:49 sip) | +0.7% | 292.01 | 6.94 (2.4%) | 288.09-330.09 | -6.7% / -10.9% | -6.6% | 8.3M |
| GS | 805.00 (08:49 sip) | +1.5% | 792.94 | 21.75 (2.7%) | 768.19-886.25 | -2.4% / -7.8% | -2.9% | 2.5M |
| BAC | 45.16 (08:49 sip) | +0.8% | 44.78 | 1.02 (2.3%) | 43.55-49.15 | -4.6% / -9.1% | -3.6% | 44.8M |
| XOM | 148.40 (08:45 sip) | +1.0% | 146.90 | 3.41 (2.3%) | 145.68-166.96 | -7.3% / -12.1% | -10.0% | 14.4M |
| CVX | 195.30 (08:45 sip) | +1.3% | 192.81 | 4.30 (2.2%) | 190.45-217.83 | -7.1% / -10.1% | -9.2% | 8.3M |
| LLY | 1,330.13 (08:49 sip) | -0.1% | 1,331.11 | 34.15 (2.6%) | 1,320.00-1,451.26 | -3.8% / -1.0% | -5.4% | 3.1M |
| UNH | 337.60 (08:52 iex) | -0.4% | 338.88 | 9.17 (2.7%) | 317.09-385.05 | -2.4% / -10.4% | -5.8% | 8.3M |
| JNJ | 252.88 (08:45 sip) | -0.2% | 253.50 | 5.94 (2.3%) | 251.34-279.88 | -4.8% / -4.9% | -4.9% | 8.5M |
| WMT | 118.55 (08:49 sip) | -0.7% | 119.43 | 2.52 (2.1%) | 119.00-132.93 | -5.6% / -2.9% | -5.2% | 24.2M |
| COST | 1,006.55 (08:49 sip) | -0.7% | 1,013.51 | 19.38 (1.9%) | 997.06-1,118.45 | -5.4% / -0.9% | -6.3% | 2.5M |
| HD | 324.00 (08:45 sip) | -1.4% | 328.54 | 7.20 (2.2%) | 325.59-363.36 | -5.2% / -1.1% | -6.3% | 4.8M |
| CAT | 558.09 (08:49 sip) | +2.5% | 544.63 | 20.29 (3.7%) | 508.11-604.67 | -1.9% / -13.0% | -5.3% | 3.5M |
| BA | 151.21 (08:49 sip) | +0.5% | 150.52 | 4.86 (3.2%) | 147.97-177.80 | -7.6% / -13.0% | -7.3% | 7.7M |
| DAL | 79.40 (08:49 sip) | +0.0% | 79.40 | 2.86 (3.6%) | 78.04-87.09 | -3.8% / -3.7% | -3.3% | 5.3M |
| UAL | 104.60 (08:49 sip) | -0.1% | 104.75 | 4.59 (4.4%) | 98.68-114.00 | -1.5% / -1.6% | -1.5% | 4.2M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| MRNA | 269.77 (08:59 iex) | +22.2% | 220.83 | 16.22 (7.3%) | 189.98-271.39 | -4.4% / -3.0% | -11.8% | 8.7M |
| ARM | 183.51 (08:49 sip) | +7.4% | 170.79 | 11.36 (6.6%) | 143.55-191.65 | +3.3% / -13.1% | +6.0% | 5.8M |
| MSTR | 56.70 (08:49 sip) | +5.7% | 53.63 | 5.85 (10.9%) | 51.65-95.51 | -26.3% / -51.6% | -23.5% | 36.2M |
| VRT | 189.65 (08:49 sip) | +4.7% | 181.13 | 11.57 (6.4%) | 160.03-211.97 | -0.7% / -10.0% | -2.1% | 6.1M |
| HOOD | 67.58 (08:49 sip) | +4.6% | 64.60 | 3.87 (6.0%) | 61.26-75.87 | -5.8% / -21.8% | -13.1% | 19.7M |
| COIN | 90.42 (08:49 sip) | +4.4% | 86.57 | 7.22 (8.3%) | 84.70-115.70 | -14.6% / -35.3% | -19.4% | 10.7M |
| KLAC | 146.89 (08:49 sip) | +4.2% | 140.91 | 8.18 (5.8%) | 122.39-156.90 | -0.2% / -8.1% | -1.9% | 12.2M |
| TER | 247.50 (08:49 sip) | +4.1% | 237.69 | 15.87 (6.7%) | 190.91-260.50 | +4.5% / -12.9% | +3.9% | 3.4M |
| SHOP | 163.53 (09:00 iex) | -2.8% | 168.26 | 8.36 (5.0%) | 122.83-172.05 | +16.0% / +8.7% | +9.2% | 14.0M |
| CCI | 86.51 (08:40 sip) | -1.4% | 87.78 | 2.17 (2.5%) | 79.38-88.38 | +5.0% / +5.2% | +1.9% | 3.0M |
| MCD | 275.53 (08:49 sip) | -1.2% | 279.00 | 4.79 (1.7%) | 265.62-288.88 | -0.1% / +5.4% | -1.2% | 4.4M |
| SPOT | 604.99 (08:30 sip) | -1.2% | 612.50 | 17.55 (2.9%) | 573.13-657.49 | -1.1% / +4.0% | -5.5% | 1.3M |
| TMUS | 152.52 (08:45 sip) | -1.0% | 154.07 | 4.60 (3.0%) | 152.37-174.36 | -6.4% / -4.0% | -5.6% | 5.1M |
| STZ | 136.58 (08:40 sip) | -1.0% | 137.92 | 3.47 (2.5%) | 136.19-149.47 | -3.0% / +0.0% | -5.0% | 1.8M |
| MDLZ | 62.00 (08:49 sip) | -0.9% | 62.59 | 1.32 (2.1%) | 62.18-68.41 | -5.1% / -3.6% | -5.9% | 9.4M |
| CL | 93.40 (08:30 sip) | -0.9% | 94.25 | 1.98 (2.1%) | 93.00-100.50 | -3.8% / -1.7% | -5.2% | 5.5M |
