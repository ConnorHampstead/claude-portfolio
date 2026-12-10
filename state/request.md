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

## Your last post-open review (2026-12-09)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Wednesday 2026-12-09, 10:05 ET (16:05 Stockholm, ET +6h)

I'm opening nothing new and changing nothing. The DOCU limit filled at 86.94 and its bracket stands. All other positions keep their brackets, and the SNPS 427.00 limit stays resting. FOMC is at 14:00 ET (20:00 Stockholm), after this review, so the stops carry it.

### 1. Since the open
- **Indices:** they opened mixed and roughly flat, then firmed. SPY is +0.3%, QQQ +0.6%, IWM +0.8%, and SMH +2.2% as chips bounce. TLT is +0.6%, so yields are slightly lower.
- **Wednesday data:** I couldn't verify the 10:00 ET prints (wholesale inventories, and existing home sales per Yahoo's calendar). Neither touches a position.
- **New since the morning:**
  - **MU, +9%:** its buyback window opened today as CHIPS Act restrictions expired. It has a $35.16B authorization (Investing.com, 09:41).
  - **MSFT, −2.7%:** I now have a partial dated explanation. The EU named Azure a Digital Markets Act (DMA) gatekeeper on Dec 8. Microsoft also called for an AI-safety law.
  - **SNPS:** it opened at 449.59, spiked to 467.27, and has faded to 444.45.
  - **Nothing hits a recorded invalidation.** I found no SNPS downgrade.

### 2. Fills, positions and resting entries
- **DOCU, long, filled at 86.94 (session 1). Keep.** It filled on an ordinary intraday dip to the 86.78 low, not a gap. The stop at 81.80 is about 1.1 ATR away and the target is 97.40. Invalidation not met: I found no guide cut, no downgrade after Dec 4 and no CEO/CFO departure. The latest news I found is the Dec 3–4 beat-and-raise coverage.
- **AMGN, long, 483.75 (session 6). Keep.** I found no Phase 3 or FDA setback and no downgrade after Dec 2.
- **LYFT, short, 15.43 (session 2). Keep.** I found no deal, AV partnership, guide raise or upgrade after Dec 8.
- **RBLX, long, 69.22 (session 3). Keep.** It is 1.18 from the 70.40 target. I found no downgrade after Dec 7 and no bookings, DAU or enforcement news.
- **SPY, long, 726.63 (session 9). Keep.** The VIX is about 21.8 against the 32 trigger. The morning's FedWatch check put a 50bp hike at only a slim chance, and I found nothing newer that changes it. Tomorrow is session 10.
- **SNPS limit at 427.00. Keep.** No downgrade is dated after Dec 8: the latest I found are HSBC in Feb 2026 and BofA and Baird in 2025. Stifel reiterated Buy today. The 23-point fade from 467 shows the pullback the limit was placed for is possible.

### 3. The morning's plans
- **SNPS: not triggered, limit kept.** It is 444.45, just under the 445 line, but the plan in both cases was to keep the limit and not chase. No downgrade, so no cancel.
- **DOCU limit: filled at 86.94.** The bracket is live and untouched.
- **LULU: shadow only, no action.** It is 93.83 after an opening range of 91.44–98.00. That is no new information that would reverse the conviction-2 pass.
- **SPY: no action today.** Thursday's brief closes it under condition 3 if neither leg has hit.
- **FOMC: brackets carry it, as planned.**

### 4. New plays
None. The two leads from the open both have negative value on my own numbers:
- **MU long:** the catalyst is real and dated. But the stock is already +9% (0.9 ATR) from a 664 open that was the session low. The buyback start was flagged on the September call, so it was largely known. It reports on Dec 17, so a position could only be held for about five sessions before rule 8 forces it out. At best it is a pullback limit worth about −0.04R.
- **MSFT short:** the designation was announced Tuesday with a six-month compliance window. It costs little in the near term, and the 446 twenty-day low sits only about 1.1 ATR below. Value about −0.14R.

### 5. Passing on
- **MU long (shadow):**
  - **Levels:** limit 700.00, stop 652.00 (below today's 664 open/low and Monday's ~660 Bernstein-downgrade low), target 796.00 (2.0R).
  - **P = 0.32**, value −0.04R.
  - **Why I pass:** I'd be chasing a scheduled event that was already known. Bernstein cut it to Market Perform with a $760 target on Dec 7. Earnings on Dec 17 cap the hold.
- **MSFT short (shadow):**
  - **Levels:** limit 470.00, stop 486.00 (above the 476.88 prior close plus a buffer, about 1 ATR), target 440.00 (below the 446.13 twenty-day low).
  - **P = 0.30**, value −0.14R.
  - **Why I pass:** the DMA designation (Dec 8) is a slow-burn regulatory cost, and mega-cap drift on that kind of news is weak.
- **ADBE short (−3.7%):** it reports tonight, so rule 8 applies, and I have no thesis on the event. No levels.
- **CMG (+4.4%, above its 20-day high):** I couldn't find a dated reason. No levels.
- **LULU / CHWY:** these stay as the morning's shadow entries. No change.

### 6. For tomorrow
- **SPY, session 10:** Thursday's brief closes it at market under condition 3 if neither 692 nor 760 has hit. November CPI is at 08:30 ET (14:30 Stockholm), before that brief.
- **MU:** from tomorrow, Dec 17 earnings fall within 7 calendar days, so any MU long is an event trade at 0.5% or nothing. No standing plan.
- **SNPS 427 limit:** cancel it only if a downgrade dated after Dec 8, an export-control rule Synopsys calls material, or a guide cut appears. AVGO's report tonight is another company's earnings: ambient risk, not a reason to cancel.
- **MSFT:** I would short only on a fresh dated negative from Microsoft itself (for example a guide or capex disclosure), on a break below 446.13. The DMA designation alone is not enough.

**Book state:** gross about 64% and net about +47% of equity (caps 150% / ±100%), counting SNPS as filled. Technology is about +19% if SNPS fills, against the 40% cap. Risk at stake is 2.95% against the 4% cap, with 6 of 8 slots used. Session P&L is +0.32%, so the −3% block is not in play.

```json
{
  "date": "2026-12-09",
  "no_trade": true,
  "session_note": "Flat-to-firm open ahead of 14:00 ET FOMC, chips bouncing; DOCU limit filled at 86.94 and all brackets stand, SNPS 427 limit kept (no downgrade found). No new plays: MU buyback-window pop is a +9% chase of a pre-announced event with Dec 17 earnings capping the hold, and the MSFT DMA-gatekeeper short has negative value on my numbers. Would act on an SNPS fill at 427 (resting) or a dated Microsoft-specific negative below 446.13.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "MU",
      "direction": "long",
      "entry_type": "limit",
      "entry": 700.00,
      "stop": 652.00,
      "targets": [796.00],
      "p_target_first": 0.32,
      "reason": "Buyback window opened Dec 9 as CHIPS Act restrictions expired ($35.16B authorization, Investing.com 09:41), but the start was pre-announced on the September call, the stock is already +9% (~0.9 ATR) off a 664 open, Bernstein cut to Market Perform/$760 on Dec 7, and Dec 17 earnings cap the hold at ~5 sessions. Value about -0.04R."
    },
    {
      "ticker": "MSFT",
      "direction": "short",
      "entry_type": "limit",
      "entry": 470.00,
      "stop": 486.00,
      "targets": [440.00],
      "p_target_first": 0.30,
      "reason": "EU designated Azure a DMA gatekeeper Dec 8 with a six-month compliance window: a slow regulatory cost, and the 446.13 20-day low is only ~1.1 ATR below, so reward is thin. Value about -0.14R."
    }
  ]
}
```

Sources:
- [Yahoo Finance live blog, Dec 9 2026](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-9-dow-sp-500-nasdaq-091741216.html)
- [Finwire: Dow Jones opens lower as Wall Street awaits Fed decision; Nvidia, crypto stocks rise](https://finwire.io/news/stock-markets-news/dow-jones-opens-lower-as-wall-street-awaits-fed-decision-nvidia-crypto-stocks-rise)
- [Benzinga: futures fall ahead of Fed decision, SNPS in focus](https://www.benzinga.com/markets/equities/26/12/63983966/stock-market-today-dow-jones-sp-500-futures-fall-ahead-of-fed-rate-decision-mod-snps-casy-in-focus)
- [BigGo Finance: chip stocks before the Fed call, Nvidia filing clock](https://finance.biggo.com/news/58087340-e12c-442e-a3af-279f8a1db268)
- [Benzinga: Why is Synopsys stock soaring Wednesday?](https://www.benzinga.com/trading-ideas/movers/26/12/63983784/synopsys-rides-ai-chip-boom-to-record-14-billion-backlog)
- [Yahoo Finance: Synopsys surges on Q4 beat](https://finance.yahoo.com/markets/stocks/articles/synopsys-surges-6-7-strong-214223267.html)
- [TipRanks/TheFly: Rosenblatt downgrades Synopsys (older)](https://www.tipranks.com/news/the-fly/rosenblatt-downgrades-synopsys-on-weaker-than-expected-results-thefly)
- [FMP: HSBC downgrades Synopsys (Feb 20, 2026)](https://site.financialmodelingprep.com/market-news/hsbc-downgrades-synopsys-citing-transition-year-and-limited-nearterm-catalysts)
- [Investing.com: Why is Micron Technology stock surging today? (Dec 9)](https://www.investing.com/news/stock-market-news/why-is-micron-technology-stock-surging-today-93CH-5076811)
- [Stocktwits: Bernstein slashes Micron rating](https://stocktwits.com/news-articles/markets/equity/bernstein-slashes-micron-rating-sees-limited-upside-from-new-buybacks-price-increases/cN5WfFMR9tU)
- [Motley Fool: Why Micron stock just dropped (Dec 7)](https://fool.com/investing/2026/12/07/why-micron-stock-just-dropped)
- [The Next Web: Nvidia misses 10-Q deadline after finding material weaknesses](https://thenextweb.com/news/nvidia-material-weaknesses-10-q-delay-puri-board-investigation)
- [TradingView/Invezz: Microsoft stock falls 2% (Dec 4)](https://www.tradingview.com/news/invezz:84446c3bc094b:0-microsoft-stock-falls-2-here-s-why/)
- [StockAnalysis: EU designates AWS, Azure cloud gatekeepers](https://stockanalysis.com/news/eu-designates-aws-azure-cloud-gatekeepers/)
- [Trend and Ticker: AWS and Azure named EU cloud gatekeepers (Dec 9)](https://trendandticker.com/news/technology/2026-12-09/amazon-amzn-microsoft-msft-aws-azure-eu-cloud-gatekeepers)
- [Thurrott: EU designates AWS and Azure as gatekeepers](https://www.thurrott.com/cloud/344643/eu-commission-designates-aws-and-azure-as-gatekeepers-under-the-digital-markets-act)
- [Finviz: DocuSign Q3 FY27 results, guidance raised](https://finviz.com/news/429938/docusign-announces-third-quarter-fiscal-2027-financial-results-company-increases-fiscal-year-2027-guidance-for-revenue-arr-and-iams-percentage-of-total-arr)
- [Stocktwits: DOCU biggest one-day gain, analyst target hikes](https://stocktwits.com/news-articles/markets/equity/docu-stock-eyes-biggest-one-day-gain-in-two-years-raised-outlook-sparks-wave-of-analyst-target-hikes/cN5I2ERR9sg)
- [Amgen press releases](https://investors.amgen.com/news-and-events/press-releases)
- [Benzinga: LYFT quote page](https://www.benzinga.com/quote/LYFT?getReport=1)
- [StockAnalysis: RBLX](https://stockanalysis.com/stocks/rblx)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Thursday 2026-12-10. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,286.06**
- Cash: $65,986.47
- Session P&L so far: -0.44% (new entries are blocked at -3.0%)
- Gross exposure: $65,842 (64% of equity, cap 150%)
- Net exposure: $+48,402 (+47%, cap +/-100%)
- Risk at stake (entry to stop): $3,081 (2.98% of equity, cap 4.0%) — 1.02% left for new plays
- Slots: 5 open + 1 resting entries of 8 — you may add at most 2 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 476.30 | -205 (-1.2%) | +17% | 468.00 | 507.00 |
| DOCU | long | 99 | 86.94 | 83.06 | -384 (-4.5%) | +8% | 81.80 | 97.40 |
| LYFT | short | 559 | 15.76 | 15.60 | +89 (+1.0%) | -8% | 16.70 | 13.25 |
| RBLX | long | 122 | 62.00 | 69.20 | +878 (+11.6%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 718.11 | -65 (-0.5%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 7 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **DOCU**, opened 2026-12-09 (session 2 of at most 10), submitted with stop 81.8 and target 97.4, P 37%. Thesis: Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension. Invalidation: DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.
- **LYFT**, opened 2026-12-08 (session 3 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.
- **RBLX**, opened 2026-12-07 (session 4 of at most 10), submitted with stop 57.8 and target 70.4, P 36%. Thesis: Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap. Invalidation: A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.
- **SPY**, opened 2026-11-27 (session 10 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 180 | 53 | 110 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 77 | 34% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 213 brackets reached target first. Your Brier score is 0.224; saying 34% every time scores 0.224.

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
| AMGN | 475.19 (08:45 sip) | -1.4% | 481.92 | 12.51 (2.6%) | 432.75-488.53 | +3.5% / +7.8% | -0.1% | 2.7M |
| DOCU | 83.06 (08:30 sip) | -1.5% | 84.32 | 4.88 (5.8%) | 74.15-93.34 | +5.1% / +7.9% | +4.0% | 3.1M |
| LYFT | 15.60 (07:20 sip) | -1.0% | 15.76 | 0.86 (5.5%) | 14.96-18.25 | -6.3% / -5.4% | -9.5% | 11.0M |
| RBLX | 69.35 (08:45 sip) | -1.0% | 70.04 | 3.84 (5.5%) | 43.43-70.12 | +27.9% / +36.8% | +20.8% | 10.3M |
| SPY | 717.95 (08:58 iex) | -0.9% | 724.75 | 14.94 (2.1%) | 686.75-763.04 | -0.8% / -3.5% | -1.9% | 57.6M |
| SNPS | 452.80 (08:45 sip) | -1.0% | 457.33 | 22.43 (4.9%) | 388.69-470.21 | +6.5% / +0.8% | +7.0% | 1.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 717.95 (08:58 iex) | -0.9% | 724.75 | 14.94 (2.1%) | 686.75-763.04 | -0.8% / -3.5% | -1.9% | 57.6M |
| QQQ | 645.17 (08:49 sip) | -1.3% | 653.69 | 20.49 (3.1%) | 606.23-695.57 | -0.4% / -5.7% | -1.9% | 54.4M |
| IWM | 269.69 (09:05 iex) | -1.0% | 272.44 | 5.37 (2.0%) | 256.32-283.72 | +0.2% / -1.1% | -1.6% | 25.0M |
| DIA | 501.25 (08:49 sip) | -1.3% | 507.60 | 8.48 (1.7%) | 479.40-526.46 | +0.2% / -1.1% | -1.0% | 3.1M |
| TLT | 81.31 (08:56 iex) | +0.3% | 81.07 | 0.82 (1.0%) | 78.80-82.48 | +0.9% / +1.7% | +1.6% | 37.6M |
| GLD | 345.72 (08:49 sip) | -2.0% | 352.71 | 8.43 (2.4%) | 313.96-369.38 | +3.3% / -2.5% | +5.2% | 11.3M |
| USO | 137.69 (08:49 sip) | +0.3% | 137.22 | 4.21 (3.1%) | 132.28-147.02 | -1.6% / -7.6% | -5.7% | 3.1M |
| SMH | 428.16 (09:01 iex) | -1.7% | 435.76 | 28.79 (6.6%) | 393.88-516.65 | -3.6% / -15.2% | -4.3% | 11.5M |
| XLK | 158.64 (08:49 sip) | -1.4% | 160.87 | 6.58 (4.1%) | 148.09-176.49 | -1.1% / -9.2% | -2.0% | 15.2M |
| XLF | 55.76 (08:49 sip) | -0.8% | 56.20 | 0.98 (1.7%) | 54.42-59.08 | -1.0% / +0.1% | -1.8% | 39.0M |
| XLE | 62.62 (08:49 sip) | -0.3% | 62.82 | 1.13 (1.8%) | 59.55-64.97 | +0.7% / -2.5% | -1.3% | 28.0M |
| XLV | 182.46 (08:49 sip) | -0.7% | 183.81 | 3.29 (1.8%) | 176.71-191.33 | -0.0% / +2.2% | -0.0% | 12.0M |
| XLI | 166.97 (08:45 sip) | -1.0% | 168.58 | 3.67 (2.2%) | 155.70-173.03 | +1.3% / +0.7% | -1.3% | 8.7M |
| XLY | 116.04 (08:49 sip) | -0.6% | 116.71 | 2.68 (2.3%) | 112.03-122.22 | -1.6% / +0.5% | -3.8% | 8.3M |
| XLP | 90.96 (08:49 sip) | -0.5% | 91.39 | 1.44 (1.6%) | 89.28-93.75 | -0.2% / +3.2% | -0.3% | 19.3M |
| XLU | 43.60 (08:40 sip) | -0.3% | 43.72 | 0.59 (1.4%) | 42.63-44.91 | -0.1% / +2.3% | -1.8% | 21.6M |
| XLB | 51.70 (08:25 sip) | -0.2% | 51.78 | 1.06 (2.1%) | 48.21-53.20 | +0.9% / +1.3% | +0.4% | 11.6M |
| XLRE | 44.09 (08:40 sip) | -0.2% | 44.20 | 0.63 (1.4%) | 42.40-44.78 | +0.9% / +2.9% | +0.9% | 7.1M |
| XLC | 110.87 (08:45 sip) | -0.4% | 111.34 | 2.83 (2.5%) | 99.75-112.22 | +3.7% / +3.5% | +0.7% | 6.4M |
| KRE | 64.68 (08:49 sip) | -0.7% | 65.15 | 1.50 (2.3%) | 64.26-73.11 | -6.0% / -7.5% | -4.8% | 19.9M |
| XHB | 103.64 (08:25 sip) | -0.1% | 103.70 | 2.51 (2.4%) | 96.34-104.66 | +2.1% / +4.1% | +1.4% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 348.58 (09:04 iex) | -1.0% | 352.27 | 7.54 (2.1%) | 340.56-360.83 | +0.1% / +2.0% | +0.4% | 41.5M |
| MSFT | 452.85 (08:51 iex) | -1.1% | 457.89 | 17.13 (3.7%) | 446.13-533.73 | -6.5% / -10.8% | -3.9% | 27.4M |
| NVDA | 132.21 (09:05 iex) | -0.5% | 132.82 | 12.76 (9.6%) | 124.30-177.26 | -11.4% / -29.6% | -12.5% | 370.2M |
| AMZN | 254.04 (08:53 iex) | -1.4% | 257.55 | 9.71 (3.8%) | 235.96-274.87 | -0.2% / +0.5% | -1.9% | 42.9M |
| GOOGL | 279.95 (08:57 iex) | -0.9% | 282.54 | 11.81 (4.2%) | 262.53-304.73 | -0.8% / -8.2% | -3.0% | 36.7M |
| META | 654.69 (08:49 sip) | +0.5% | 651.17 | 27.39 (4.2%) | 558.68-669.30 | +4.3% / -0.9% | +0.8% | 14.7M |
| TSLA | 350.60 (08:49 sip) | +0.5% | 349.02 | 22.86 (6.5%) | 344.33-430.50 | -10.2% / -8.7% | -17.8% | 35.1M |
| AVGO | 322.49 (09:04 iex) | +1.9% | 316.37 | 18.99 (6.0%) | 278.00-369.82 | -3.7% / -5.6% | -7.0% | 30.4M |
| AMD | 426.08 (08:49 sip) | -2.7% | 437.85 | 40.51 (9.3%) | 370.40-594.00 | -6.8% / -15.7% | -4.3% | 39.3M |
| ORCL | 98.26 (08:52 iex) | -1.1% | 99.35 | 7.07 (7.1%) | 92.27-130.77 | -9.6% / -19.2% | -7.3% | 30.4M |
| NFLX | 59.33 (08:55 iex) | -1.0% | 59.94 | 1.94 (3.2%) | 56.56-64.56 | -0.2% / -6.5% | -0.4% | 36.8M |
| CRM | 171.97 (08:49 sip) | -1.6% | 174.77 | 9.15 (5.2%) | 167.88-220.00 | -9.8% / -19.5% | -9.1% | 8.7M |
| JPM | 309.09 (08:49 sip) | -1.2% | 312.69 | 7.56 (2.4%) | 305.38-347.20 | -3.5% / -5.5% | -3.8% | 6.9M |
| GS | 806.00 (08:49 sip) | -1.3% | 816.21 | 29.04 (3.6%) | 768.19-926.99 | -3.0% / -6.2% | -3.6% | 2.5M |
| BAC | 46.06 (08:49 sip) | -0.8% | 46.44 | 1.11 (2.4%) | 45.95-50.71 | -3.7% / -7.4% | -3.6% | 36.9M |
| XOM | 163.00 (08:49 sip) | -0.2% | 163.31 | 2.91 (1.8%) | 156.67-170.63 | +0.5% / -2.9% | +0.2% | 13.6M |
| CVX | 211.65 (08:40 sip) | -0.3% | 212.37 | 3.74 (1.8%) | 205.34-218.22 | +0.3% / -1.2% | -1.5% | 7.8M |
| LLY | 1,402.04 (08:49 sip) | -0.4% | 1,407.69 | 37.40 (2.7%) | 1,341.46-1,475.25 | +0.4% / +6.4% | -0.2% | 2.9M |
| UNH | 355.93 (08:49 sip) | -1.0% | 359.68 | 12.32 (3.4%) | 317.09-412.53 | -0.7% / -5.6% | +0.8% | 7.8M |
| JNJ | 265.00 (08:40 sip) | -0.6% | 266.58 | 5.92 (2.2%) | 262.61-288.81 | -2.1% / +0.0% | -0.4% | 8.1M |
| WMT | 124.97 (08:49 sip) | -1.0% | 126.22 | 2.87 (2.3%) | 123.27-133.19 | -1.4% / +3.9% | -0.3% | 23.6M |
| COST | 1,072.56 (08:49 sip) | -0.8% | 1,081.25 | 18.08 (1.7%) | 1,042.07-1,118.45 | +0.0% / +7.2% | -0.8% | 2.5M |
| HD | 348.60 (08:40 sip) | -0.6% | 350.62 | 8.12 (2.3%) | 328.15-363.36 | +0.7% / +7.4% | -1.0% | 4.9M |
| CAT | 560.00 (08:49 sip) | -2.6% | 574.87 | 24.14 (4.2%) | 508.11-613.57 | +1.0% / -12.5% | -1.9% | 3.3M |
| BA | 161.06 (08:49 sip) | -0.8% | 162.40 | 5.38 (3.3%) | 155.56-177.80 | -2.6% / -8.1% | -6.1% | 6.5M |
| DAL | 81.03 (08:49 sip) | -1.4% | 82.14 | 2.90 (3.5%) | 78.04-92.10 | -2.2% / -0.6% | -0.7% | 5.0M |
| UAL | 105.00 (08:49 sip) | -1.2% | 106.32 | 4.56 (4.3%) | 98.68-119.79 | -0.9% / -0.5% | -0.6% | 4.5M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| HCA | 484.90 (08:00 sip) | +1.9% | 476.05 | 15.57 (3.3%) | 448.83-516.35 | -1.3% / +1.1% | +4.2% | 1.3M |
| RIVN | 11.01 (08:49 sip) | +1.9% | 10.81 | 0.70 (6.4%) | 10.28-13.82 | -9.3% / -14.8% | -12.0% | 29.6M |
| NET | 356.00 (08:49 sip) | +1.8% | 349.60 | 25.32 (7.2%) | 265.74-389.00 | +9.3% / +10.3% | +5.9% | 4.4M |
| BIIB | 306.50 (08:20 sip) | +1.4% | 302.15 | 12.39 (4.1%) | 243.58-310.84 | +13.1% / +20.8% | +16.4% | 1.4M |
| SNOW | 295.00 (08:49 sip) | +0.9% | 292.24 | 18.54 (6.3%) | 251.08-310.19 | +3.0% / -4.9% | -2.2% | 5.7M |
| JD | 26.79 (08:49 sip) | +0.9% | 26.54 | 0.77 (2.9%) | 24.82-28.05 | +1.4% / +0.2% | +3.8% | 10.0M |
| OKTA | 210.25 (08:49 sip) | +0.8% | 208.56 | 19.00 (9.1%) | 166.80-244.99 | +3.2% / +2.1% | -0.8% | 4.0M |
| FTNT | 177.22 (08:49 sip) | +0.8% | 175.81 | 10.12 (5.8%) | 120.50-186.37 | +22.6% / +12.2% | +18.9% | 5.8M |
| ADBE | 194.33 (09:02 iex) | -6.6% | 208.10 | 8.93 (4.3%) | 206.65-251.34 | -8.4% / -12.7% | -6.6% | 4.4M |
| ENTG | 140.63 (07:50 sip) | -4.6% | 147.39 | 12.75 (8.7%) | 116.58-170.99 | +1.3% / -0.6% | -4.1% | 3.2M |
| MSTR | 67.01 (08:49 sip) | -4.4% | 70.10 | 7.80 (11.1%) | 60.95-124.14 | -18.0% / -42.0% | -16.5% | 33.0M |
| TGT | 166.00 (08:49 sip) | -3.4% | 171.77 | 5.12 (3.0%) | 156.14-180.86 | +1.4% / +7.3% | -2.5% | 4.6M |
| INTC | 55.65 (08:49 sip) | -3.3% | 57.55 | 4.47 (7.8%) | 49.16-64.06 | -0.3% / -25.2% | -4.9% | 111.4M |
| SNDK | 90.67 (09:00 iex) | -2.9% | 93.42 | 11.39 (12.2%) | 67.02-126.38 | -1.5% / -32.6% | +3.7% | 119.5M |
| AMAT | 316.50 (08:49 sip) | -2.9% | 325.98 | 24.72 (7.6%) | 289.47-404.10 | -3.7% / -17.3% | -1.6% | 8.1M |
| COIN | 104.28 (09:02 iex) | -2.9% | 107.39 | 8.14 (7.6%) | 90.32-138.86 | -1.8% / -24.9% | -0.7% | 10.5M |
