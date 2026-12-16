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

## Your last post-open review (2026-12-15)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Tuesday 2026-12-15, 10:05 ET (16:05 Stockholm, ET +6h)

**Summary:** All four conditions the morning set for NET hold, so I'm buying it at the 0.5% tier as planned. The edge is thin: about +0.02R on my own number. LYFT and the BA sell stop stay as they are, and I'm adding no other trades.

### 1. Since the open

**Data:**
- The Empire State index came in at **15.9 against about 10 expected**, up from 7.8. The prices-paid index rose to 58.0 from 45.9.
  - Only StockAnalysis and TokenPost report this, so it rests on thin sourcing.
  - On top of this morning's hot core PPI, it is hawkish at the margin.
- No other figures came out by 10:00 ET.

**The open:**
- The indices opened higher and have already faded:
  - SPY 701.14 → 697.57, flat on the day.
  - DIA −0.3%.
  - QQQ 637.32 → 634.39, still +0.4% and above its 631.80 prior close.
- Leadership is AI infrastructure: ORCL +9.1% (high 109.42), ARM, WDC, MRVL, MU, DLR and CEG.
- Financials are breaking their 20-day lows: XLF, KRE, JPM and BAC.
- PFE went through the morning's shadow sell stop at 27.20 (low 26.79, last 26.93).

**What changed:** the regime call stands. The index fade looks like Monday's, but QQQ has held above its prior close so far.

### 2. Fills, positions and resting entries

**LYFT short (session 6 of 10): keep.**
- Last 14.36, −3.4%, a new low below the 20-day low of 14.63.
- I found no news since Dec 8 that meets the invalidation: no deal, no AV partnership, no guidance raise, no upgrade.
- The bracket stands: stop 16.70, target 13.25.

**BA resting sell stop at 149.81: keep.**
- BA's session high was 153.39, so it never reached the 155.56 cancel level.
- Last 151.73, low 151.08, so the trigger is still below the market.
- None of the invalidations has happened.
- Tonight's Trump–Xi dinner is the known risk, and the 0.5% tier already allows for it.

No entries filled since the morning.

### 3. The morning's plans

**NET long: acted on.** All four conditions hold at 10:05:
1. Last 326.91, inside 318–330.
2. Session low 313.37, above 311.54. The gap was tested and defended.
3. QQQ 634.39, above 631.80.
4. No negative news:
   - No breach confirmed. The CFO called the rumours "zero merit" on Dec 9.
   - No downgrade. Today's notes are all supportive: RBC raised its target to $371 from $350 (this morning's brief wrongly called it a cut), TD Cowen reiterated $375, Stifel backed it, and Piper set $418.

**BA cancel above 155.56: not triggered.**

**LYFT: no action,** as planned.

### 4. New plays

| Field | Value |
|---|---|
| Ticker | NET |
| Direction | Long |
| Catalyst | Cloudflare 8-K (Ex. 99.1), Dec 14 after the close: a seven-year AI compute agreement worth more than $8.6B, including $7.9B of CPU compute, averaging more than $1.2B a year against FY26 revenue guidance of $2.993–2.994B. Dec 15: RBC raised its target to $371, TD Cowen reiterated $375, Baird raised to $425, Piper set $418 (Investing.com) |
| Thesis | The contract is worth about 40% of current revenue every year. The opening range tested the gap at 313.37 and recovered about 13.5 points, the opposite of the Dec 11 and Dec 14 gaps that faded into the close. If the gap holds, the stock should drift back toward the pre-rumour Dec 8 level near 376 and the 389 high |
| Entry | 327.00 buy limit, marketable against last 326.91 |
| Stop | 298.50: under 300, the Dec 11 close (309.36) and today's 313 low. That is 1.08 ATR. Losing it means the whole deal gap is gone |
| Target | 384.00 = 2.0R, below the 20-day high of 389 |
| Risk tier | 0.5%: an 8.5%-ATR name bought against a downtrend tape |
| Time horizon | 3–10 sessions |
| Next earnings | About 2027-02-04 (Earnings Whispers estimate, not confirmed by the company). Not an event trade |
| Conviction | 3 |
| P(target first) | **0.34.** I started from the 33% base rate. The defended gap and today's target raises move it up; the index fade and the hawkish Empire prices paid move it down. Value: 0.34 × 2 − 0.66 = **+0.02R**, which is thin |
| Invalidation | (a) Cloudflare confirms a security breach. (b) The AI contract is cancelled or reduced. (c) A broker downgrades NET's rating after today's open |
| What I'd be wrong about | NET has faded two catalyst gaps in four sessions. Software multiples are compressing while the Fed hikes. At this ATR, a fade to 311 and through it on any broad selloff is ordinary noise |

### 5. Passing on

- **XLF short:**
  - Levels: sell stop 53.15, stop 54.50, target 50.45 (2R), P 0.27, value −0.19R.
  - Financials are breaking their 20-day lows, but I have no dated catalyst at its source. The Jefferies estimate cut is from about Dec 1, and the European bank drop is reported only by CNBC. XLF is also already −4.6% in five days, about 2.7 ATR.
- **PFE:** the morning's shadow sell stop has triggered, and the stock is already about 1.7 ATR down on the day. No new levels; chasing it is late.
- **ORCL long:** +9.1%, about 1.6 ATR. Chasing, and the morning's mixed-fundamentals concern still holds.
- **MU:** reports Dec 17, 14:30 MT (confirmed by the preview site), inside the 7-day window.
- **ARM +4.1%:** no dated reason found. BofA cut its target the previous session.
- **ACN −2.6%:** no dated reason found.

### 6. For tomorrow

- **BA:**
  - If the Trump–Xi dinner produces a Boeing order headline, that is invalidation (a). Cancel the sell stop if it is still resting, or close the position if it has filled.
  - If BA trades above 155.56 before filling, cancel the sell stop.
- **XLF:** I would revisit a short only with a dated, sourced bank-specific catalyst.
- **NET:** its bracket stands. It closes early only on invalidation (a), (b) or (c).

**Book state if NET and BA both fill:**
- Gross exposure about 25% of equity (cap 150%); net about −14% (cap ±100%).
- Risk at stake about 1.5% (cap 4%); 3 of 8 slots.
- The daily loss limit is not triggered (session +0.28%).

```json
{
  "date": "2026-12-15",
  "no_trade": false,
  "session_note": "Downtrend regime intact (core PPI +0.4%, Empire 15.9 with prices paid 58, indices fading the open). The morning's NET conditional triggered (326.91, low 313.37 above 311.54, QQQ above 631.80, no negative news), so NET is placed at the 0.5% tier. LYFT held; BA sell stop kept.",
  "plays": [
    {
      "ticker": "NET",
      "direction": "long",
      "entry_type": "limit",
      "entry": 327.00,
      "stop": 298.50,
      "targets": [384.00],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.34,
      "earnings_date": "2027-02-04",
      "event_trade": false,
      "catalyst": "Cloudflare 8-K Dec 14 after the close: 7-yr AI compute deal >$8.6B (>$1.2B ACV vs FY26 revenue ~$2.99B); Dec 15 target raises (RBC 371 from 350, Baird 425, Piper 418, TD Cowen 375 reiterated).",
      "thesis": "The deal is worth about 40% of annual revenue every year. The opening range tested the gap to 313.37 and recovered about 13.5 points, unlike the faded Dec 11/14 gaps. Drift toward the pre-rumour Dec 8 level of ~376 and the 389 high.",
      "invalidation": "Cloudflare confirms a security breach; the AI contract is cancelled or reduced; or a broker downgrades NET's rating after the Dec 15 open.",
      "bear_case": "NET has faded two catalyst gaps in four sessions; software multiples are compressing while the Fed hikes; an 8.5% ATR makes a round trip to 311 and below ordinary noise in a falling tape."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "XLF",
      "direction": "short",
      "entry_type": "stop",
      "entry": 53.15,
      "stop": 54.50,
      "targets": [50.45],
      "p_target_first": 0.27,
      "reason": "Financials breaking 20-day lows (XLF, KRE, JPM, BAC), but no dated source catalyst (Jefferies estimate cut is ~Dec 1; European bank drop via CNBC only), and XLF is already -4.6% in 5 days (~2.7 ATR). Late."
    }
  ]
}
```

Sources:
- [Cloudflare 8-K Ex. 99.1 (SEC)](https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000063/net8k12142026exhibit991.htm)
- [Investing.com: RBC raises NET target to $371](https://www.investing.com/news/analyst-ratings/cloudflare-stock-price-target-raised-to-371-by-rbc-capital-on-ai-deal-93CH-5087577)
- [Investing.com: TD Cowen reiterates NET Buy](https://www.investing.com/news/analyst-ratings/cloudflare-stock-buy-rating-reiterated-by-td-cowen-on-86b-ai-deal-93CH-5087680)
- [Investing.com: Stifel backs NET](https://www.investing.com/news/analyst-ratings/cloudflare-stock-backed-by-stifel-after-record-86b-ai-deal-93CH-5087608)
- [KuCoin/Benzinga: NET pre-market](https://kucoin.com/news/flash/cloudflare-stock-rises-on-8-6b-ai-agreement-and-revised-earnings-guidance)
- [Yahoo: Cloudflare CFO dismisses breach rumours](https://finance.yahoo.com/technology/ai/articles/cloudflare-cfo-dismisses-breach-rumors-091208985.html)
- [GuruFocus: NET denies breach rumours](https://www.gurufocus.com/news/9248304/cloudflare-net-denies-breach-rumors-as-shares-trade-near-52week-highs)
- [Cybernews: Cloudflare hack rumours denied](https://cybernews.com/security/cloudflare-breach-outage-rumors/)
- [StockAnalysis: Empire State rises to 15.9 in December](https://stockanalysis.com/news/empire-state-manufacturing-index-december-2026/)
- [TokenPost: NY manufacturing index tops forecast](https://tokenpost.com/news/investing/75578)
- [CNBC live updates, Dec 14–15](https://www.cnbc.com/2026/12/14/stock-market-today-live-updates.html)
- [Investing.com: Jefferies cuts US big bank earnings forecasts](https://www.investing.com/news/stock-market-news/ai-boom-losing-steam-jefferies-cuts-us-big-bank-earnings-forecasts-5058713)
- [Zacks: JPMorgan 2027 expenses (Dec 10)](https://zacks.com/stock/news/3043882/jpmorgan-targets-2027-growth-amid-rising-expenses-whats-ahead)
- [TokenPost: ARM after BofA target cut](https://tokenpost.com/news/investing/75288)
- [Micron earnings preview, Dec 2026](https://news.ifyouspent.com/en/news/micron-earnings-what-to-watch-december-2026)
- [Aviation A2Z: 777X GE9X problem](https://aviationa2z.com/index.php/2026/09/18/boeing-777x-hit-by-new-ge9x-problem/)
- [Finviz: Why Lyft stock is down today](https://finviz.com/news/167799/why-lyft-lyft-stock-is-down-today)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Wednesday 2026-12-16. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,948.75**
- Cash: $124,136.61
- Session P&L so far: +0.01% (new entries are blocked at -3.0%)
- Gross exposure: $26,074 (25% of equity, cap 150%)
- Net exposure: $-14,302 (-14%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.50% of equity, cap 4.0%) — 2.50% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 149.80 | -2 (-0.0%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.14 | +905 (+10.3%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 2 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 7 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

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
| Ideas you passed on, or the caps dropped | 199 | 56 | 119 | -0.08R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 87 | 32% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 228 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.222.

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
| BA | 150.10 (08:49 sip) | -0.0% | 150.17 | 5.12 (3.4%) | 149.62-177.80 | -8.2% / -13.6% | -8.4% | 7.4M |
| LYFT | 14.13 (08:40 sip) | +0.1% | 14.11 | 0.84 (5.9%) | 13.98-18.25 | -13.9% / -15.1% | -8.4% | 11.6M |
| NET | 346.33 (08:49 sip) | +0.8% | 343.54 | 28.33 (8.2%) | 265.74-389.00 | +6.4% / +9.1% | -8.6% | 5.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 692.61 (08:49 sip) | +0.6% | 688.57 | 11.81 (1.7%) | 686.75-741.32 | -4.3% / -7.7% | -4.9% | 61.3M |
| QQQ | 634.85 (08:49 sip) | +1.3% | 626.53 | 15.54 (2.5%) | 606.23-676.49 | -3.2% / -8.4% | -3.6% | 55.8M |
| IWM | 257.50 (08:49 sip) | +0.4% | 256.57 | 4.75 (1.9%) | 255.28-277.13 | -4.1% / -6.0% | -4.8% | 26.8M |
| DIA | 477.49 (08:49 sip) | -0.0% | 477.56 | 7.31 (1.5%) | 477.44-514.18 | -4.5% / -6.7% | -5.9% | 3.3M |
| TLT | 81.69 (09:04 iex) | -0.8% | 82.33 | 0.76 (0.9%) | 78.92-82.48 | +1.8% / +2.7% | +2.4% | 38.7M |
| GLD | 333.81 (08:49 sip) | -1.6% | 339.13 | 7.53 (2.2%) | 313.96-356.53 | +0.4% / -5.3% | -1.6% | 10.8M |
| USO | 130.86 (08:49 sip) | +2.7% | 127.39 | 4.04 (3.2%) | 126.79-146.56 | -6.9% / -13.5% | -7.1% | 2.9M |
| SMH | 424.35 (08:49 sip) | +3.6% | 409.58 | 20.42 (5.0%) | 393.88-479.96 | -6.3% / -17.7% | -3.2% | 11.1M |
| XLK | 155.04 (08:49 sip) | +2.0% | 152.00 | 4.88 (3.2%) | 148.09-169.31 | -4.5% / -12.4% | -4.7% | 15.5M |
| XLF | 52.79 (08:49 sip) | -0.0% | 52.81 | 0.89 (1.7%) | 52.79-58.03 | -5.5% / -6.0% | -6.3% | 44.2M |
| XLE | 57.40 (08:49 sip) | +0.8% | 56.96 | 1.29 (2.3%) | 56.85-64.57 | -7.2% / -11.2% | -9.1% | 31.9M |
| XLV | 174.50 (08:35 sip) | -0.8% | 175.89 | 2.94 (1.7%) | 175.75-187.21 | -3.3% / -2.7% | -5.0% | 12.8M |
| XLI | 160.01 (08:20 sip) | +0.5% | 159.19 | 3.23 (2.0%) | 155.70-173.03 | -3.5% / -4.6% | -4.5% | 9.2M |
| XLY | 114.59 (04:45 sip) | +0.8% | 113.66 | 2.23 (2.0%) | 112.03-121.82 | -3.3% / -2.4% | -3.0% | 8.2M |
| XLP | 87.40 (08:45 sip) | -0.6% | 87.90 | 1.35 (1.5%) | 87.86-93.75 | -3.4% / -1.5% | -4.4% | 19.3M |
| XLU | 41.85 (08:49 sip) | -0.1% | 41.89 | 0.64 (1.5%) | 41.77-44.91 | -3.5% / -2.5% | -4.2% | 23.8M |
| XLB | no trade today | - | 48.00 | 1.05 (2.2%) | 47.99-52.96 | -5.3% / -6.2% | -6.1% | 12.6M |
| XLRE | 43.57 (07:50 sip) | +0.1% | 43.51 | 0.58 (1.3%) | 42.40-44.78 | -0.3% / +0.8% | -1.3% | 7.6M |
| XLC | 108.19 (07:00 sip) | +0.2% | 108.01 | 2.48 (2.3%) | 99.75-112.22 | +0.4% / +0.5% | -3.4% | 6.7M |
| KRE | 60.39 (08:49 sip) | +0.2% | 60.24 | 1.44 (2.4%) | 60.21-72.25 | -10.3% / -13.6% | -8.2% | 23.9M |
| XHB | 96.06 (08:30 sip) | +0.3% | 95.81 | 2.56 (2.7%) | 95.75-104.66 | -5.0% / -4.0% | -5.2% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 327.80 (08:49 sip) | +0.0% | 327.68 | 6.78 (2.1%) | 327.63-359.50 | -5.8% / -5.2% | -7.4% | 42.0M |
| MSFT | 425.28 (09:03 iex) | +0.7% | 422.28 | 15.06 (3.6%) | 421.42-526.49 | -10.6% / -16.6% | -11.4% | 27.7M |
| NVDA | 121.50 (09:05 iex) | +1.9% | 119.22 | 7.70 (6.5%) | 119.11-171.23 | -15.9% / -33.8% | -8.2% | 333.8M |
| AMZN | 251.43 (09:00 iex) | +0.2% | 250.87 | 8.08 (3.2%) | 235.96-274.00 | -1.8% / -2.2% | -3.3% | 42.7M |
| GOOGL | 263.85 (09:00 iex) | +0.5% | 262.57 | 9.72 (3.7%) | 262.07-301.45 | -6.2% / -13.0% | -7.7% | 37.5M |
| META | 668.50 (09:00 iex) | +1.6% | 657.72 | 27.09 (4.1%) | 558.25-692.65 | +4.3% / +1.0% | -0.4% | 15.4M |
| TSLA | 371.32 (08:49 sip) | +1.4% | 366.18 | 19.18 (5.2%) | 343.60-430.50 | -4.1% / -4.0% | +0.4% | 36.1M |
| AVGO | 363.36 (09:02 iex) | +3.8% | 349.95 | 17.81 (5.1%) | 278.00-369.26 | +6.8% / +4.7% | +12.1% | 32.9M |
| AMD | 442.82 (08:49 sip) | +6.5% | 415.79 | 29.95 (7.2%) | 370.40-555.01 | -6.3% / -17.3% | -0.8% | 34.8M |
| ORCL | 111.28 (08:49 sip) | +2.7% | 108.32 | 6.20 (5.7%) | 92.27-120.90 | +3.2% / -9.5% | +11.5% | 36.8M |
| NFLX | 58.46 (08:49 sip) | -0.2% | 58.57 | 2.07 (3.5%) | 56.56-62.71 | -1.6% / -7.7% | -1.5% | 39.4M |
| CRM | 158.33 (08:49 sip) | -1.7% | 161.10 | 8.12 (5.0%) | 159.56-211.00 | -12.1% / -23.9% | -12.1% | 9.7M |
| JPM | 291.33 (08:49 sip) | +0.3% | 290.41 | 7.28 (2.5%) | 289.28-336.89 | -7.8% / -11.6% | -6.8% | 8.2M |
| GS | 780.00 (08:49 sip) | +0.8% | 773.76 | 22.38 (2.9%) | 768.19-887.79 | -5.2% / -10.2% | -4.0% | 2.5M |
| BAC | 44.22 (08:49 sip) | +0.0% | 44.21 | 1.05 (2.4%) | 43.62-49.82 | -6.2% / -10.6% | -5.0% | 43.5M |
| XOM | 147.66 (08:49 sip) | +0.7% | 146.63 | 3.48 (2.4%) | 146.43-169.47 | -8.1% / -12.5% | -9.9% | 14.0M |
| CVX | 192.99 (08:45 sip) | +0.8% | 191.42 | 4.45 (2.3%) | 191.32-217.83 | -8.3% / -10.8% | -9.9% | 8.2M |
| LLY | 1,333.33 (08:49 sip) | -1.1% | 1,347.48 | 35.21 (2.6%) | 1,341.46-1,451.26 | -2.9% / +0.5% | -5.4% | 3.0M |
| UNH | 325.85 (08:49 sip) | -3.5% | 337.76 | 8.78 (2.6%) | 317.09-397.43 | -3.4% / -10.9% | -6.6% | 8.4M |
| JNJ | 253.41 (08:49 sip) | -0.9% | 255.67 | 6.03 (2.4%) | 253.52-280.32 | -4.4% / -4.1% | -4.5% | 8.4M |
| WMT | 119.40 (08:49 sip) | -0.8% | 120.36 | 2.55 (2.1%) | 120.20-132.93 | -5.2% / -2.0% | -4.5% | 24.0M |
| COST | 1,005.00 (08:49 sip) | -0.7% | 1,011.81 | 18.60 (1.8%) | 1,011.64-1,118.45 | -5.9% / -0.9% | -6.8% | 2.6M |
| HD | 328.00 (08:15 sip) | -0.7% | 330.34 | 7.75 (2.3%) | 328.15-363.36 | -4.8% / -0.3% | -5.2% | 4.8M |
| CAT | 548.50 (08:49 sip) | +3.8% | 528.50 | 20.82 (3.9%) | 508.11-604.67 | -5.0% / -16.5% | -6.2% | 3.4M |
| BA | 150.10 (08:49 sip) | -0.0% | 150.17 | 5.12 (3.4%) | 149.62-177.80 | -8.2% / -13.6% | -8.4% | 7.4M |
| DAL | 79.76 (08:45 sip) | -0.8% | 80.37 | 3.11 (3.9%) | 78.04-87.09 | -2.9% / -2.6% | +1.2% | 5.2M |
| UAL | 107.95 (08:49 sip) | -0.1% | 108.03 | 4.82 (4.5%) | 98.68-114.00 | +1.5% / +1.4% | +6.9% | 4.3M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| STLD | 220.36 (08:35 sip) | +7.2% | 205.60 | 8.12 (3.9%) | 203.66-233.54 | -6.0% / -11.1% | -7.5% | 1.0M |
| ARM | 166.10 (08:49 sip) | +6.2% | 156.44 | 11.56 (7.4%) | 143.55-191.65 | -5.7% / -21.5% | +2.0% | 5.7M |
| TER | 231.17 (08:40 sip) | +6.1% | 217.92 | 15.86 (7.3%) | 190.91-260.50 | -4.1% / -21.3% | -1.6% | 3.3M |
| KLAC | 140.75 (08:49 sip) | +6.1% | 132.71 | 8.28 (6.2%) | 122.39-156.90 | -6.1% / -14.0% | -5.0% | 12.5M |
| STX | 540.00 (08:49 sip) | +5.7% | 510.69 | 39.27 (7.7%) | 432.04-614.00 | -2.3% / -13.9% | -0.6% | 4.0M |
| LRCX | 180.26 (08:49 sip) | +5.2% | 171.27 | 12.31 (7.2%) | 171.21-221.60 | -11.7% / -25.6% | -9.4% | 13.0M |
| MU | 782.10 (09:02 iex) | +5.2% | 743.26 | 57.94 (7.8%) | 548.13-806.34 | +6.6% / -7.8% | +11.7% | 39.5M |
| MRVL | 156.52 (08:49 sip) | +4.9% | 149.16 | 10.45 (7.0%) | 117.80-165.76 | +2.6% / -20.0% | +1.6% | 28.6M |
| TTD | 13.59 (08:49 sip) | -4.0% | 14.15 | 0.85 (6.0%) | 13.29-16.28 | -3.1% / +3.1% | -7.8% | 16.7M |
| MSTR | 55.44 (08:49 sip) | -2.3% | 56.76 | 6.25 (11.0%) | 56.59-103.76 | -24.2% / -49.7% | -11.9% | 35.2M |
| NEM | 100.84 (08:49 sip) | -2.1% | 103.05 | 4.17 (4.0%) | 93.66-115.23 | -2.9% / -7.4% | -7.5% | 7.4M |
| CB | 343.00 (08:35 sip) | -1.8% | 349.11 | 6.00 (1.7%) | 348.97-382.54 | -5.8% / -3.8% | -7.6% | 1.9M |
| AZN | 174.25 (08:40 sip) | -1.7% | 177.31 | 3.37 (1.9%) | 174.03-191.07 | -3.0% / -0.0% | -5.8% | 2.0M |
| DIS | 126.62 (09:04 iex) | -1.6% | 128.72 | 2.52 (2.0%) | 115.23-133.35 | +1.8% / +9.5% | -2.5% | 13.3M |
| CNC | 57.93 (08:30 sip) | -1.6% | 58.88 | 2.56 (4.4%) | 58.24-74.11 | -8.2% / -12.4% | -4.3% | 5.2M |
| COIN | 88.89 (08:49 sip) | -1.6% | 90.30 | 7.50 (8.3%) | 88.85-121.61 | -12.2% / -33.5% | -8.5% | 10.7M |
