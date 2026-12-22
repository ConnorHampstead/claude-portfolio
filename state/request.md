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

## Your last post-open review (2026-12-21)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Monday 2026-12-21, 10:05 ET (16:05 Stockholm, ET+6h)

No new trades, and the morning plan stands as written. LYFT is closed and the VST limit has not filled.

### 1. Since the open

- **Indexes:** SPY is +0.3% at 729.41. QQQ opened at 679.90 and has faded to 674.12 (−0.4%).
- **Chips:** Chip-equipment names are down about 5% ahead of the House vote: AMAT −5.1%, LRCX −5.0%, KLAC −5.2%, with SMH −2.2%. Japanese equipment names fell overnight (Kokusai −6.6%) on worries that the MATCH Act will force US allies to match the restrictions.
- **Leaders:** Communication services lead (XLC +2.0%, GOOGL +3.8%, META +2.9%).
- **Data:** I couldn't verify the 08:30 Chicago Fed National Activity Index print. Nothing else was due by 10:00.
- **What changed versus the morning:** only that the equipment selloff has deepened. The vote is still expected to pass. Senate Majority Leader Thune called passage a "high probability". One report schedules the House vote for 4 p.m. ET, after this review. That is single-sourced and I couldn't confirm it.

### 2. Fills, positions and resting entries

- **LYFT:** the close went through at +0.74R (+$383) and no orders are left behind. There are no open positions.
- **VST resting limit at 142.50 (stop 135.30, target 157.50): keep.**
  - It opened at 146.49, traded a 144.51–149.20 range and is last at 146.67, so it never reached the limit.
  - No invalidation has appeared. I found no disclosure of the deal's price, no downgrade dated after Dec 21 and no regulator action.
  - The only new analyst item is a BofA target raise to $206 from $201 that names VST its top power pick. I couldn't confirm its date, and it supports the trade in any case.
  - The limit sits 4.17 below the last price (0.73 ATR), which is still a reasonable retest of the breakout. The harness clears it before the holiday if it hasn't filled.

### 3. The morning's plans

- **Confirm the LYFT close:** done.
- **VST limit filled:** it didn't, so there is nothing to manage.
- **VST holding above 145:** it did, apart from one dip to 144.51. As planned, I'm not chasing and the limit stays.
- **Price disclosed below forward PJM prices:** nothing of the kind, so the limit is not cancelled.
- **Chip-tool shorts:** the vote comes after this review, so nothing today. That decision passes to Tuesday's brief, below.
- **Chicago Fed print:** couldn't verify it. It changes no order.

### 4. New plays

None.
- The only fresh information since the morning is the equipment names falling about 0.85 ATR before the vote. Shorting that now means chasing a move into an expected, already-telegraphed outcome.
- The large movers I couldn't explain from a dated source today stay excluded:
  - **RBLX (+7.7%):** the latest upgrades are dated Dec 9–11.
  - **TGT (−4.3%):** the Goldman and Roth Sell calls are from early December.
  - **EBAY (−4.8%), BBY (−4.0%), GM (+3.3%):** no reason found.

### 5. Passing on

- **LRCX short at market 187.23, stop 200.00, target 165.00 (1.74R), P 0.28.**
  - It is already −5% (0.83 ATR) on a bill that has been public since Nov 25.
  - The vote comes after the close and is widely expected to pass.
  - It is a holiday week with the AI rebound still running.
  - EV is −0.23R. Logged.
- **RBLX, TGT, EBAY, BBY, GM:** no dated catalyst I could verify. No levels.
- **DG:** Stifel upgraded it to Buy with a $170 target today. It is not in the data table, I haven't verified its price, and one upgrade is a thin catalyst. No levels.

### 6. For tomorrow

- **Chip-export vote:** check the House result first.
  - **If it passed and ASML/LRCX extend lower on Tuesday:** that shows the bill is being treated as new information. Short ASML below 1,388 with a stop at 1,448, or LRCX below today's 187.36 low with a stop above 200.
  - **If they bounce:** that is sell-the-rumor, buy-the-news, and the shorts are dead.
- **VST:** the 142.50 limit carries over.
  - **If VST closes above 149.20** (today's high), keep the limit; do not chase.
  - **If it fills,** the bracket stands.
- **Tuesday 10:00 ET (16:00 Stockholm):** Conference Board consumer confidence.

**Book once the resting order fills:** gross 10%, net +10%, utilities +10%. Risk at stake 0.50% of the 4% cap, 1 of 8 slots. Daily loss limit not triggered (session −0.08%).

```json
{
  "date": "2026-12-21",
  "no_trade": true,
  "session_note": "Morning plan unchanged: LYFT closed at session 10 (+0.74R), VST 142.50 limit resting unfilled (low 144.51) with no invalidation; chip-equipment names already -5% into a telegraphed House export-control vote after the close, so no chase. Would act Tuesday on an ASML short below 1,388 (stop 1,448) or LRCX below 187.36 (stop above 200) only if equipment names extend lower after House passage.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "LRCX",
      "direction": "short",
      "entry_type": "market",
      "entry": 187.23,
      "stop": 200.00,
      "targets": [165.00],
      "p_target_first": 0.28,
      "reason": "Chip-equipment selloff (-5.0%, 0.83 ATR) ahead of a House export-control vote that comes after the close and is expected to pass; provisions public since Nov 25, holiday-week AI rebound, sell-the-rumor/buy-the-news risk. EV -0.23R."
    }
  ]
}
```

Sources:
- [TipRanks: Stock market today, Dec 21](https://www.tipranks.com/news/stock-market-today-dec-21-holiday-shortened-week-kicks-off-with-pce-data-ahead)
- [Yahoo Finance: Stock market news for Dec 21, 2026](https://finance.yahoo.com/markets/stocks/articles/stock-market-news-dec-21-083200828.html)
- [HK MoneyClub: Chip stocks fall broadly ahead of House vote](https://www.hkmoneyclub.com/en/2026/12/21/chip-stocks-fall-broadly-ahead-of-house-vote-as-nvidia-rises-2/)
- [Yahoo News: House vote on chip export controls Monday](https://www.yahoo.com/news/politics/articles/house-vote-post-nvidia-chip-100002032.html)
- [InvestingLive: Senate clears China chip curbs, House faces two-thirds vote](https://investinglive.com/news/us-senate-clears-china-chip-curbs-package-house-faces-two-thirds-vote-monday/)
- [Chip Dispatch: Japan chip-gear stocks fall](https://chipdispatch.com/articles/6-6-slide-japan-chip-gear-stocks-price-china-curbs)
- [Vistra 8-K, ex. 99-1 (SEC EDGAR)](https://www.sec.gov/Archives/edgar/data/0001692819/000114036126048913/ef20088225_ex99-1.htm)
- [GuruFocus: Vistra signs 20-year Amazon deal](https://www.gurufocus.com/news/9265593/vistra-vst-signs-20year-deal-to-supply-amazon-1872-mw-nuclear)
- [POWER Magazine: Amazon 20-year Beaver Valley PPA](https://www.powermag.com/vistra-x-energy-confirm-amazon-backed-960-mw-nuclear-smr-plans-at-beaver-valley/)
- [TipRanks/The Fly: BofA raises Vistra target to $206](https://www.tipranks.com/news/the-fly/vistra-price-target-raised-to-206-from-201-at-bofa-thefly-news-2)
- [Yahoo Finance: Morgan Stanley on Vistra](https://finance.yahoo.com/markets/stocks/articles/could-vistra-actually-climb-63-144712997.html)
- [TipRanks: Why is Vistra rising (Oct 5, background only)](https://www.tipranks.com/news/why-is-vistra-stock-vst-rising-today-and-what-analysts-see-next)
- [24/7 Wall St.: Monday's analyst calls, Dec 21](https://247wallst.com/investing/2026/12/21/mondays-biggest-dividend-stock-calls-from-wall-street-nike-darden-dollar-general-and-more)
- [Defense World: Goldman cuts Target to Sell (Dec 11)](https://www.defenseworld.net/2026/12/11/target-nysetgt-stock-bumped-down-to-sell-by-the-goldman-sachs-group.html)
- [Investing.com: Roth/MKM cuts Target to Sell](https://www.investing.com/news/analyst-ratings/target-stock-rating-downgraded-to-sell-by-rothmkm-on-fy27-earnings-risks-93CH-5060498)
- [GuruFocus: Piper Sandler upgrades Roblox](https://www.gurufocus.com/news/9252873/roblox-rblx-stock-is-up-62-today-piper-sandler-upgrade-to-overweight)
- [Chicago Fed: data release calendar](https://www.chicagofed.org/Home/research/data/data-release-calendar)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Tuesday 2026-12-22. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$102,909.89**
- Cash: $102,909.89
- Session P&L so far: +0.00% (new entries are blocked at -3.0%)
- Gross exposure: $10,118 (10% of equity, cap 150%)
- Net exposure: $+10,118 (+10%, cap +/-100%)
- Risk at stake (entry to stop): $511 (0.50% of equity, cap 4.0%) — 3.50% left for new plays
- Slots: 0 open + 1 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| VST | long | 71 | 142.50 | limit | 135.30 | 157.50 | 2026-12-21 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 215 | 62 | 128 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 7 | 43% |
| 30%-35% | 97 | 34% |
| 35%-40% | 106 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 244 brackets reached target first. Your Brier score is 0.223; saying 34% every time scores 0.223.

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
| VST | 145.90 (08:49 sip) | -1.9% | 148.67 | 6.04 (4.1%) | 115.33-149.78 | +14.1% / +10.2% | +16.7% | 4.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 727.73 (08:49 sip) | -0.5% | 731.48 | 12.00 (1.6%) | 685.53-738.91 | +1.9% / -1.0% | +5.2% | 58.3M |
| QQQ | 669.25 (09:03 iex) | -1.3% | 677.99 | 15.24 (2.2%) | 606.68-681.60 | +4.2% / +0.4% | +7.5% | 51.2M |
| IWM | 266.58 (08:49 sip) | -0.4% | 267.59 | 4.46 (1.7%) | 255.45-277.13 | -0.1% / -1.6% | +3.0% | 25.7M |
| DIA | 497.43 (08:49 sip) | +0.0% | 497.38 | 7.33 (1.5%) | 474.51-512.99 | -0.1% / -2.2% | +2.7% | 3.0M |
| TLT | 79.89 (08:59 iex) | -0.1% | 79.98 | 0.66 (0.8%) | 79.30-82.15 | -0.9% / -0.2% | -2.5% | 37.7M |
| GLD | 327.96 (08:49 sip) | -1.0% | 331.29 | 6.99 (2.1%) | 313.96-352.91 | -1.8% / -6.6% | -1.2% | 9.7M |
| USO | 143.45 (08:49 sip) | +4.0% | 137.94 | 3.67 (2.7%) | 126.79-146.56 | +1.2% / -5.8% | +6.5% | 2.5M |
| SMH | 442.03 (08:49 sip) | -5.1% | 465.93 | 20.87 (4.5%) | 392.84-472.68 | +6.0% / -3.7% | +12.6% | 10.6M |
| XLK | 164.39 (08:49 sip) | -2.5% | 168.59 | 4.90 (2.9%) | 148.16-169.67 | +5.3% / -1.1% | +10.2% | 13.8M |
| XLF | 55.23 (08:49 sip) | +0.5% | 54.95 | 0.90 (1.6%) | 52.29-57.34 | -0.7% / -1.8% | +2.8% | 42.0M |
| XLE | 61.43 (09:02 iex) | +1.5% | 60.55 | 1.23 (2.0%) | 56.33-63.81 | +0.1% / -4.4% | +4.6% | 31.0M |
| XLV | 180.02 (08:49 sip) | +1.1% | 178.06 | 2.89 (1.6%) | 172.85-185.79 | -1.4% / -1.5% | +0.2% | 11.8M |
| XLI | 165.59 (08:30 sip) | -0.7% | 166.75 | 3.00 (1.8%) | 156.89-172.47 | +1.1% / +0.5% | +3.2% | 9.0M |
| XLY | 117.64 (08:15 sip) | +0.1% | 117.54 | 2.03 (1.7%) | 112.24-121.54 | +0.3% / +0.8% | +2.1% | 7.8M |
| XLP | 88.43 (08:49 sip) | +1.3% | 87.26 | 1.41 (1.6%) | 86.06-92.81 | -2.6% / -1.7% | -1.0% | 17.6M |
| XLU | 43.02 (08:49 sip) | +0.4% | 42.84 | 0.67 (1.6%) | 41.33-44.54 | -0.3% / +0.3% | +2.5% | 22.8M |
| XLB | 49.00 (08:40 sip) | +0.3% | 48.85 | 0.97 (2.0%) | 46.95-52.53 | -2.4% / -3.6% | +0.3% | 12.3M |
| XLRE | 44.14 (08:40 sip) | +0.5% | 43.94 | 0.58 (1.3%) | 42.10-44.39 | +1.2% / +2.2% | +1.9% | 7.6M |
| XLC | 115.25 (08:10 sip) | +0.0% | 115.23 | 2.41 (2.1%) | 101.08-116.33 | +5.7% / +7.5% | +6.2% | 6.6M |
| KRE | 60.65 (08:30 sip) | -0.1% | 60.70 | 1.40 (2.3%) | 59.42-70.08 | -6.5% / -11.5% | -0.6% | 25.7M |
| XHB | 95.51 (05:30 sip) | +0.6% | 94.93 | 2.29 (2.4%) | 94.22-104.44 | -5.2% / -4.7% | -3.2% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 343.50 (08:55 iex) | +0.4% | 342.01 | 6.85 (2.0%) | 323.20-359.50 | -0.8% / -1.0% | +2.8% | 47.5M |
| MSFT | 460.30 (08:49 sip) | +0.3% | 458.76 | 15.04 (3.3%) | 418.67-509.15 | -0.5% / -8.2% | +7.1% | 29.3M |
| NVDA | 134.37 (09:03 iex) | -5.0% | 141.44 | 7.67 (5.4%) | 118.25-171.23 | +0.9% / -17.8% | +14.4% | 314.0M |
| AMZN | 268.50 (08:49 sip) | -0.4% | 269.62 | 6.93 (2.6%) | 235.96-270.20 | +5.2% / +5.0% | +6.5% | 43.8M |
| GOOGL | 288.07 (08:49 sip) | -0.7% | 290.16 | 9.01 (3.1%) | 259.00-301.45 | +3.4% / -2.0% | +8.8% | 37.5M |
| META | 723.70 (08:49 sip) | +0.2% | 722.49 | 25.91 (3.6%) | 567.32-735.88 | +10.9% / +11.3% | +9.6% | 15.3M |
| TSLA | 388.17 (08:49 sip) | -0.9% | 391.54 | 18.24 (4.7%) | 343.60-430.50 | +2.0% / +2.6% | +8.0% | 36.8M |
| AVGO | 384.45 (08:49 sip) | -3.8% | 399.79 | 17.70 (4.4%) | 277.49-403.00 | +18.7% / +19.4% | +15.1% | 36.4M |
| AMD | 476.00 (08:49 sip) | -5.7% | 504.94 | 31.40 (6.2%) | 370.40-515.64 | +13.4% / +2.6% | +23.6% | 30.0M |
| ORCL | 117.96 (08:49 sip) | -2.5% | 120.98 | 6.42 (5.3%) | 92.27-126.00 | +13.5% / +2.6% | +22.7% | 39.8M |
| NFLX | 63.57 (08:49 sip) | +0.8% | 63.07 | 2.02 (3.2%) | 57.02-63.28 | +5.0% / +0.5% | +6.2% | 42.4M |
| CRM | 155.80 (08:49 sip) | +0.3% | 155.35 | 7.83 (5.0%) | 153.09-199.83 | -12.1% / -24.5% | -5.3% | 10.3M |
| JPM | 305.88 (08:49 sip) | -0.0% | 305.93 | 7.06 (2.3%) | 288.09-329.91 | -1.6% / -6.1% | +4.0% | 8.6M |
| GS | 814.59 (08:45 sip) | -0.7% | 820.70 | 21.27 (2.6%) | 768.19-859.20 | +1.2% / -4.1% | +5.4% | 2.4M |
| BAC | 47.07 (08:49 sip) | +0.4% | 46.90 | 1.07 (2.3%) | 43.55-49.02 | +0.3% / -4.0% | +6.0% | 47.6M |
| XOM | 159.00 (08:49 sip) | +2.0% | 155.90 | 3.35 (2.1%) | 145.68-166.03 | -1.0% / -6.3% | +3.1% | 15.1M |
| CVX | 208.12 (08:49 sip) | +1.9% | 204.29 | 4.29 (2.1%) | 190.45-217.83 | -1.1% / -4.5% | +3.8% | 8.5M |
| LLY | 1,334.00 (08:49 sip) | +1.5% | 1,314.47 | 32.60 (2.5%) | 1,285.35-1,451.26 | -4.6% / -2.8% | -3.6% | 3.2M |
| UNH | 350.45 (08:45 sip) | +0.5% | 348.73 | 9.62 (2.8%) | 317.09-370.14 | +0.0% / -7.4% | +2.6% | 6.8M |
| JNJ | 257.76 (08:49 sip) | +1.3% | 254.43 | 5.56 (2.2%) | 249.91-279.88 | -3.6% / -4.5% | -2.0% | 8.4M |
| WMT | 123.61 (08:49 sip) | +1.6% | 121.66 | 2.39 (2.0%) | 118.28-132.93 | -3.2% / -1.7% | -0.8% | 24.4M |
| COST | 1,044.45 (08:49 sip) | +1.3% | 1,030.56 | 20.07 (1.9%) | 997.06-1,118.45 | -3.3% / +0.1% | -0.6% | 2.5M |
| HD | 329.71 (08:40 sip) | +0.7% | 327.56 | 6.78 (2.1%) | 323.23-363.36 | -5.3% / -2.1% | -3.6% | 4.8M |
| CAT | 561.61 (08:49 sip) | -3.4% | 581.44 | 19.40 (3.3%) | 512.51-604.67 | +3.7% / -5.1% | +9.3% | 3.5M |
| BA | 159.60 (08:49 sip) | -1.0% | 161.18 | 4.88 (3.0%) | 147.97-177.80 | -0.8% / -5.7% | +6.6% | 8.1M |
| DAL | 80.70 (08:49 sip) | -1.8% | 82.21 | 2.80 (3.4%) | 78.04-87.09 | -0.2% / -0.2% | +0.6% | 5.6M |
| UAL | 105.30 (08:49 sip) | -1.1% | 106.51 | 4.45 (4.2%) | 98.68-114.00 | -0.0% / +0.2% | -2.1% | 4.1M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| GILD | 160.98 (08:49 sip) | +3.4% | 155.66 | 3.95 (2.5%) | 151.09-178.76 | -7.0% / -5.2% | -2.0% | 8.2M |
| ETSY | 76.00 (08:25 sip) | +2.3% | 74.30 | 3.61 (4.9%) | 71.01-83.85 | -4.6% / -10.8% | -0.4% | 2.9M |
| FANG | 175.00 (08:20 sip) | +2.3% | 171.13 | 4.91 (2.9%) | 161.19-192.24 | -2.9% / -7.5% | +3.2% | 2.2M |
| OXY | 52.12 (08:49 sip) | +2.2% | 50.98 | 1.25 (2.5%) | 47.66-56.71 | -2.8% / -10.0% | +3.8% | 9.0M |
| COP | 135.23 (08:45 sip) | +2.2% | 132.37 | 3.27 (2.5%) | 122.00-142.80 | -0.7% / -4.3% | +5.7% | 7.1M |
| DVN | 42.94 (08:49 sip) | +2.1% | 42.06 | 1.09 (2.6%) | 39.30-45.31 | +0.2% / -6.5% | +4.7% | 13.5M |
| MPC | 369.25 (08:30 sip) | +1.9% | 362.50 | 12.00 (3.3%) | 329.01-388.13 | +0.7% / -9.5% | +5.3% | 2.9M |
| PSX | 253.20 (08:49 sip) | +1.9% | 248.60 | 7.04 (2.8%) | 226.90-255.91 | +2.1% / -4.0% | +6.1% | 3.6M |
| LRCX | 177.00 (08:49 sip) | -7.4% | 191.13 | 12.06 (6.3%) | 171.21-216.84 | -0.5% / -12.9% | +9.5% | 13.4M |
| AMAT | 295.85 (08:49 sip) | -6.9% | 317.75 | 18.83 (5.9%) | 289.47-352.91 | -0.8% / -11.7% | +6.9% | 8.1M |
| TER | 227.60 (08:49 sip) | -6.8% | 244.31 | 15.50 (6.3%) | 190.91-260.50 | +5.6% / -7.3% | +11.0% | 3.5M |
| SNDK | 85.65 (09:04 iex) | -6.8% | 91.85 | 8.83 (9.6%) | 67.02-106.48 | +2.7% / -22.9% | +6.6% | 115.5M |
| KLAC | 137.13 (08:49 sip) | -6.7% | 147.04 | 8.41 (5.7%) | 122.39-156.90 | +2.8% / -2.3% | +8.7% | 12.3M |
| MRVL | 163.57 (08:49 sip) | -6.5% | 174.90 | 10.42 (6.0%) | 117.80-176.91 | +15.2% / -1.5% | +18.6% | 28.2M |
| VRT | 182.50 (08:49 sip) | -6.4% | 195.08 | 10.88 (5.6%) | 160.03-211.97 | +6.0% / -1.5% | +14.4% | 5.8M |
| ARM | 184.60 (08:49 sip) | -6.4% | 197.20 | 11.94 (6.1%) | 143.55-199.69 | +16.7% / +2.9% | +29.8% | 6.1M |
