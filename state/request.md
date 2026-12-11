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

## Your last post-open review (2026-12-10)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Thursday 2026-12-10, 10:05 ET (16:05 Stockholm, ET +6h)

**No new orders and no changes.** RBLX reached its target (+2.12R) and the SPY close went through (−0.05R). AMGN, DOCU and LYFT keep their brackets. The TGT 169 and SNPS 427 limits stay as they are.

### 1. Since the open
- **Data:** the 08:30 prints were as the morning had them. CPI matched consensus on every line, and claims came in at 193K. I found nothing at 10:00 ET that bears on the book.
- **Open:** stocks opened lower as expected. SPY is −0.9% at 718.38, IWM −1.7%, DIA −1.6%. Industrials (XLI −2.1%, CAT −6.2%) and defensives (XLV −1.6%, XLP −1.6%) are leading the decline, and gold is −2.7%.
- **What changed: AVGO's open.** It was +1.9% pre-market and is now **+6.5% at 336.96** (high 345.54), while SMH is −1.1%. The weak reaction I used to pass on it this morning has reversed. Baird raised its target to $690 and Melius to $420; Rosenblatt cut to $550 because semiconductor valuations are falling across the sector.

### 2. Fills, positions and resting entries
- **SPY:** the close filled (−0.05R, in the closed-trades table).
- **RBLX:** hit its 70.40 target for +2.12R (it last traded 70.97).
- **AMGN, long, 472.63 (stop 468), session 7: keep.**
  - I found no Phase 3 or FDA setback, no downgrade dated after Dec 2, and no change from Wells Fargo.
  - The drop matches the sector: XLV −1.6%, JNJ −2.4%, UNH −2.2%.
- **DOCU, long, 83.26 (stop 81.80), session 2: keep.** I found no guidance cut, no downgrade after Dec 4 and no CEO or CFO departure. The pressure is Adobe's read-across to software, which is not one of my recorded conditions.
- **LYFT, short, 15.27 (+3.2%), session 3: keep.** I found no deal, no autonomous-vehicle partnership, no guidance raise and no upgrade.
- **TGT short limit at 169.00: keep.**
  - It has traded 165.21 to 168.00 and has not filled. It is at 165.50, neither above 171.77 (cancel) nor below 164 (keep, don't chase).
  - CNBC and TipRanks confirm Goldman's Sell. I found no upgrade and no update from Target.
- **SNPS long limit at 427.00: keep.** It is at 456.00, and I found no downgrade after Dec 8.

### 3. The morning's plans
- **SPY:** confirm the close. Done.
- **TGT:** keep. None of the conditions applies.
- **DOCU and SNPS:** hold and keep. No new conditions.
- **AVGO: dropped.** The morning needed two things: AVGO holding 322–325 *and* SMH turning green. SMH is −1.1%, so the second half failed. The plan's entry, a limit at 316, is now 6% below the market. I re-priced it on the new open below and it still comes out at about zero, so it is in the shadow book.

### 4. New plays
None.

### 5. Passing on
- **AVGO long, re-priced on the open.**
  - **Levels:** limit 329 (a pullback toward the 323.92 open), stop 310 (below the 316.37 prior close, so a full gap fill invalidates it; 1.0 ATR), target 367 (2.0R, just under the 369.82 20-day high). P 0.33, value −0.01R.
  - **Why I pass:** the catalyst is real and the stock is showing strength against weak semis. But a limit only fills if the move fades, the fills I'd get are skewed toward that. SMH is 15% under its 50-day average, and Nscale's stalled financing is still hanging over AI spending. My 35–40% bucket has realized 29%.
  - **Earnings:** about early March 2027, not verified.
- **CAT short.**
  - **Levels:** limit 551 (opening level), stop 576 (above the 574.87 prior close), target 509 (above the 508.11 20-day low). That is 1.68R, P 0.32, value −0.14R.
  - **Catalyst is thin:** Barclays *kept* Equal Weight today and questioned how much of the AI data-center story is priced in (Investing.com, 10 Dec). Wells Fargo's Underweight is from Dec 7.
  - **Already extended:** it has fallen 1.5 ATR today, and the reward to the 20-day low is under 2R.
- **LULU short, no levels.** Earnings were Dec 8: Q4 guide $3.0–3.1B against $3.3B consensus, and it is exiting footwear. It was 88.71 pre-market on Dec 9, then reversed to close at 99.64, and is −4.7% today. The structure is unclear two days after the print.
- **BX −4.2%, ETSY −4.8%:** I found no dated reason for today's move. No levels.

### 6. For tomorrow
- **TGT 169 limit:** it carries into Friday, and the harness clears it before the weekend.
- **COST** reports tonight at 16:05 ET (22:05 Stockholm), with an implied move of ±2.9%. That is read-across for TGT, ambient risk under rule 8. If COST's comps lift retail and TGT is back above 171.77 before it fills, cancel the limit.
- **AVGO:** worth another look only if it closes above 336 and holds the 323 opening low through tomorrow's open, *and* SMH is no longer falling. Then a limit at 329, stop 310, target 367.
- **Book after this review:** gross 58% (cap 150%), net +12% (±100%), risk at stake 2.48% (cap 4%), 5 of 8 slots. Session P&L is −0.15%, so the −3% block is not in play.

```json
{
  "date": "2026-12-10",
  "no_trade": true,
  "session_note": "Risk-off open after in-line CPI and Wednesday's hike (SPY -0.9%, industrials and defensives weakest). All brackets left as submitted, TGT 169 and SNPS 427 kept. AVGO's +6.5% open does not meet the morning condition (SMH still -1.1%), and a re-priced pullback long is about zero value. I'd act on AVGO only if it holds 323 into tomorrow with SMH turning up.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "AVGO",
      "direction": "long",
      "entry_type": "limit",
      "entry": 329.00,
      "stop": 310.00,
      "targets": [367.00],
      "p_target_first": 0.33,
      "reason": "Real beat-and-raise (FY27 AI guide $125B; Baird PT $690, Melius $420 on Dec 10) and the open turned +1.9% pre-market into +6.5%. But SMH is -1.1% and 15% under its 50-day average, and a pullback limit only fills if the move fades. Value about -0.01R."
    },
    {
      "ticker": "CAT",
      "direction": "short",
      "entry_type": "limit",
      "entry": 551.00,
      "stop": 576.00,
      "targets": [509.00],
      "p_target_first": 0.32,
      "reason": "Thin catalyst: Barclays kept Equal Weight on Dec 10 and questioned the data-center story; the Wells Fargo Underweight is from Dec 7. Already -6.2% (1.5 ATR), and the target is capped by the 508 20-day low at 1.68R. Value about -0.14R."
    }
  ]
}
```

Sources:
- [CNBC: Stocks making the biggest moves Thursday: Broadcom, Adobe, Target (Dec 10)](https://www.cnbc.com/2026/12/10/stocks-moving-the-most-today-live-updates.html)
- [CNBC: Target shares have been stellar this year. Goldman says it's time to sell](https://www.cnbc.com/2026/12/10/target-goldman-sachs-sell-rating.html)
- [TipRanks: Target stock falls as top analyst downgrades to Sell](https://www.tipranks.com/news/target-stock-tgt-falls-as-top-analyst-downgrades-to-sell-heres-why)
- [Investing.com: Why is Caterpillar stock sliding today (Dec 10)](https://uk.investing.com/news/stock-market-news/why-is-caterpillar-stock-sliding-today-93CH-5030388)
- [TIKR: GE Vernova sinks 7% on JPMorgan downgrade (Dec 7)](https://www.tikr.com/blog/ge-vernova-sinks-7-on-jpmorgan-downgrade-analyst-flags-peaking-power-orders-and-fcf)
- [Investing.com: Baird raises Broadcom price target to $690](https://investing.com/news/analyst-ratings/baird-raises-broadcom-stock-price-target-to-690-on-ai-growth-93CH-5079106)
- [Investing.com: Melius raises Broadcom price target to $420](https://www.investing.com/news/analyst-ratings/broadcom-stock-price-target-raised-to-420-by-melius-on-ai-demand-93CH-5078869)
- [Investing.com: BMO holds Broadcom target at $575](https://www.investing.com/news/analyst-ratings/broadcom-stock-target-held-at-575-by-bmo-on-ai-revenue-raise-93CH-5078285)
- [Yahoo Finance: Broadcom beats forecasts and lifts AI outlook](https://finance.yahoo.com/technology/ai/articles/broadcom-beats-forecasts-lifts-ai-132600963.html)
- [SEC: Broadcom 8-K, Q4 FY2026](https://www.sec.gov/Archives/edgar/data/0001730168/000173016826000089/avgo-11012026x8kxex99.htm)
- [Investing.com: Why is Lululemon stock tumbling today (Dec 9)](https://investing.com/news/stock-market-news/why-is-lululemon-stock-tumbling-today-93CH-5075683)
- [Finviz: Lululemon announces Q3 FY2026 earnings call](https://finviz.com/news/426616/lululemon-athletica-inc-announces-third-quarter-fiscal-2026-earnings-conference-call)
- [Invezz: Dow Jones opens lower as inflation data fuels Fed rate hike bets (Dec 10)](https://invezz.com/news/2026/12/10/dow-jones-opens-lower-as-inflation-data-fuels-fed-rate-hike-bets-ai-stocks-retreat/)
- [Kalkine: US stock futures fall after CPI, Nscale delay hits tech](https://kalkine.com/news/general-news/us-stock-futures-fall-after-cpi-as-dow-slides-554-points-nscale-delay-hits-tech)
- [TD Economics: upcoming calendar (Dec 4)](https://economics.td.com/domains/economics.td.com/documents/reports/bottom-line/tables/2026-12-04/upcoming.htm)
- [FinanceCalendar: earnings Dec 10, 2026 (CIEN, COST)](https://www.financecalendar.com/events/category/earnings-season/day/2026-12-10/)
- [AAII: Why DocuSign stock is down (Dec 5)](https://www.aaii.com/investingideas/article/570121-why-docusign-inc8217s-docu-stock-is-down-564)
- [Webull/Barchart: Synopsys earnings Dec 8](https://www.webull.com/news/16041894372836352)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Friday 2026-12-11. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,696.05**
- Cash: $86,883.17
- Session P&L so far: +0.09% (new entries are blocked at -3.0%)
- Gross exposure: $60,121 (58% of equity, cap 150%)
- Net exposure: $+12,367 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $2,574 (2.48% of equity, cap 4.0%) — 1.52% left for new plays
- Slots: 3 open + 2 resting entries of 8 — you may add at most 3 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 471.50 | -378 (-2.2%) | +16% | 468.00 | 507.00 |
| DOCU | long | 99 | 86.94 | 82.50 | -439 (-5.1%) | +8% | 81.80 | 97.40 |
| LYFT | short | 559 | 15.76 | 14.90 | +480 (+5.5%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 8 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **DOCU**, opened 2026-12-09 (session 3 of at most 10), submitted with stop 81.8 and target 97.4, P 37%. Thesis: Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension. Invalidation: DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.
- **LYFT**, opened 2026-12-08 (session 4 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| TGT | short | 92 | 169.00 | limit | 174.60 | 157.80 | 2026-12-10 |
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

55 closed trades: 18W / 37L, total +3.57R, net $+4,050 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 55 | 20 | 31 | +0.06R |
| The same trades, bracket left alone | 55 | | | +0.08R |
| Ideas you passed on, or the caps dropped | 186 | 53 | 113 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 79 | 33% |
| 35%-40% | 103 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 217 brackets reached target first. Your Brier score is 0.223; saying 34% every time scores 0.223.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |
| LOW | short | stop | -0.67R | $-343 | 37% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AMGN | 471.50 (08:40 sip) | -0.0% | 471.67 | 12.74 (2.7%) | 432.75-488.53 | +1.3% / +5.3% | -1.2% | 2.7M |
| DOCU | 82.50 (07:55 sip) | -0.9% | 83.27 | 4.74 (5.7%) | 74.15-93.34 | +3.6% / +6.1% | +8.5% | 3.2M |
| LYFT | 14.90 (08:49 sip) | -2.1% | 15.22 | 0.86 (5.6%) | 14.96-18.25 | -8.9% / -8.7% | -10.6% | 11.1M |
| TGT | 165.00 (08:05 sip) | +0.0% | 164.99 | 5.30 (3.2%) | 156.14-180.86 | -2.7% / +2.9% | -6.2% | 4.7M |
| SNPS | 447.76 (07:15 sip) | +1.2% | 442.37 | 22.26 (5.0%) | 388.69-469.07 | +3.3% / -2.5% | +3.9% | 1.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 703.34 (08:49 sip) | -0.0% | 703.50 | 14.84 (2.1%) | 686.75-763.04 | -3.4% / -6.2% | -4.8% | 59.1M |
| QQQ | 633.42 (08:49 sip) | +0.1% | 632.60 | 20.03 (3.2%) | 606.23-694.56 | -3.2% / -8.4% | -5.9% | 55.1M |
| IWM | 264.06 (08:49 sip) | -0.0% | 264.13 | 5.41 (2.0%) | 256.32-282.20 | -2.6% / -4.1% | -4.5% | 25.8M |
| DIA | 491.19 (08:49 sip) | -0.1% | 491.58 | 8.66 (1.8%) | 479.40-526.46 | -2.7% / -4.2% | -3.9% | 3.2M |
| TLT | 81.59 (08:49 sip) | +0.0% | 81.55 | 0.83 (1.0%) | 78.80-82.48 | +1.4% / +2.1% | +2.1% | 38.7M |
| GLD | 340.93 (08:49 sip) | +0.8% | 338.14 | 9.04 (2.7%) | 313.96-357.76 | -0.6% / -6.3% | -1.4% | 11.6M |
| USO | 130.04 (08:49 sip) | -4.6% | 136.33 | 4.14 (3.0%) | 132.28-147.02 | -2.0% / -8.1% | -2.7% | 3.0M |
| SMH | 415.94 (08:49 sip) | +0.6% | 413.49 | 28.31 (6.8%) | 393.88-509.80 | -7.5% / -19.0% | -11.9% | 11.2M |
| XLK | 154.31 (08:49 sip) | +0.1% | 154.20 | 6.53 (4.2%) | 148.09-175.46 | -4.6% / -12.5% | -7.7% | 15.3M |
| XLF | 54.66 (08:45 sip) | -0.0% | 54.67 | 1.00 (1.8%) | 54.42-59.08 | -3.4% / -2.7% | -3.4% | 40.3M |
| XLE | 59.93 (08:49 sip) | -3.0% | 61.79 | 1.14 (1.8%) | 59.55-64.97 | -0.8% / -4.1% | -1.7% | 28.3M |
| XLV | 180.00 (08:40 sip) | +0.2% | 179.64 | 3.30 (1.8%) | 176.71-191.33 | -2.0% / -0.3% | -1.6% | 12.1M |
| XLI | 163.06 (08:45 sip) | +0.4% | 162.46 | 3.75 (2.3%) | 155.70-173.03 | -2.1% / -2.9% | -5.7% | 9.1M |
| XLY | 115.05 (08:05 sip) | +0.6% | 114.36 | 2.58 (2.3%) | 112.03-122.22 | -3.3% / -1.6% | -5.3% | 8.4M |
| XLP | 90.10 (08:49 sip) | +0.2% | 89.91 | 1.43 (1.6%) | 89.28-93.75 | -1.7% / +1.3% | -2.0% | 19.6M |
| XLU | 43.17 (08:49 sip) | +0.7% | 42.88 | 0.59 (1.4%) | 42.63-44.91 | -1.9% / +0.1% | -4.0% | 22.0M |
| XLB | 49.90 (08:30 sip) | +0.3% | 49.75 | 1.13 (2.3%) | 48.21-53.20 | -2.7% / -2.7% | -4.7% | 12.3M |
| XLRE | 43.42 (08:49 sip) | +0.1% | 43.37 | 0.64 (1.5%) | 42.40-44.78 | -0.9% / +0.9% | -1.2% | 7.3M |
| XLC | 109.87 (08:45 sip) | +0.3% | 109.53 | 2.72 (2.5%) | 99.75-112.22 | +2.0% / +1.9% | +0.8% | 6.5M |
| KRE | 63.17 (08:49 sip) | -0.9% | 63.75 | 1.45 (2.3%) | 63.66-73.11 | -7.4% / -9.3% | -4.9% | 20.6M |
| XHB | no trade today | - | 99.78 | 2.58 (2.6%) | 96.34-104.66 | -1.6% / +0.1% | -3.2% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 341.20 (09:00 iex) | -0.1% | 341.43 | 7.73 (2.3%) | 340.56-360.83 | -2.8% / -1.2% | -1.6% | 41.7M |
| MSFT | 438.50 (09:04 iex) | -0.7% | 441.60 | 16.73 (3.8%) | 440.65-528.64 | -9.1% / -13.7% | -5.5% | 27.2M |
| NVDA | 126.02 (09:04 iex) | +0.4% | 125.57 | 12.43 (9.9%) | 124.30-171.23 | -14.9% / -32.7% | -16.6% | 366.7M |
| AMZN | 250.70 (09:02 iex) | +0.3% | 249.89 | 9.14 (3.7%) | 235.96-274.00 | -2.9% / -2.5% | -3.4% | 42.8M |
| GOOGL | 266.11 (08:49 sip) | -2.2% | 271.98 | 11.02 (4.1%) | 262.53-304.73 | -4.2% / -11.2% | -6.7% | 37.2M |
| META | 657.40 (08:49 sip) | +1.2% | 649.34 | 27.13 (4.2%) | 558.68-673.42 | +3.9% / -0.9% | +3.5% | 14.7M |
| TSLA | 346.00 (08:59 iex) | -0.5% | 347.87 | 22.42 (6.4%) | 344.33-430.50 | -10.0% / -9.0% | -18.1% | 35.3M |
| AVGO | 327.12 (09:01 iex) | +1.4% | 322.66 | 19.35 (6.0%) | 278.00-369.82 | -1.5% / -3.5% | -6.2% | 31.6M |
| AMD | 410.20 (08:49 sip) | +0.7% | 407.45 | 37.50 (9.2%) | 370.40-594.00 | -11.9% / -21.0% | -16.9% | 38.3M |
| ORCL | 96.77 (08:49 sip) | +0.0% | 96.76 | 7.01 (7.2%) | 92.27-129.06 | -10.7% / -20.8% | -10.1% | 30.2M |
| NFLX | 59.51 (08:49 sip) | -0.8% | 59.99 | 1.92 (3.2%) | 56.56-64.30 | +0.3% / -6.1% | +0.4% | 37.1M |
| CRM | 168.76 (08:49 sip) | -0.4% | 169.42 | 8.79 (5.2%) | 166.85-220.00 | -11.4% / -21.6% | -7.4% | 9.0M |
| JPM | 302.60 (08:45 sip) | -0.2% | 303.18 | 7.66 (2.5%) | 303.02-347.20 | -5.8% / -8.3% | -5.5% | 7.1M |
| GS | 791.49 (08:49 sip) | +0.1% | 790.64 | 28.15 (3.6%) | 768.19-925.52 | -5.3% / -8.9% | -6.2% | 2.5M |
| BAC | 45.07 (08:49 sip) | -0.6% | 45.32 | 1.13 (2.5%) | 45.25-50.71 | -5.6% / -9.3% | -3.9% | 38.4M |
| XOM | 155.83 (08:49 sip) | -3.2% | 161.01 | 2.92 (1.8%) | 156.67-170.63 | -0.8% / -4.3% | -0.2% | 13.5M |
| CVX | 203.45 (08:49 sip) | -3.2% | 210.08 | 3.82 (1.8%) | 205.34-218.22 | -0.8% / -2.4% | -1.1% | 7.9M |
| LLY | 1,367.00 (08:49 sip) | -0.2% | 1,369.98 | 38.02 (2.8%) | 1,341.46-1,475.25 | -2.1% / +3.2% | -1.5% | 3.0M |
| UNH | 346.00 (08:49 sip) | -0.0% | 346.02 | 11.26 (3.3%) | 317.09-412.53 | -3.7% / -9.1% | -4.1% | 8.0M |
| JNJ | 257.50 (08:45 sip) | +0.1% | 257.19 | 6.05 (2.4%) | 256.70-288.81 | -5.1% / -3.4% | -2.7% | 8.3M |
| WMT | 124.66 (08:49 sip) | +0.2% | 124.37 | 2.77 (2.2%) | 123.03-132.93 | -2.6% / +2.2% | -1.1% | 23.6M |
| COST | 1,070.00 (08:49 sip) | +0.3% | 1,066.32 | 18.64 (1.7%) | 1,053.55-1,118.45 | -1.4% / +5.3% | -2.6% | 2.5M |
| HD | 347.59 (08:49 sip) | +0.7% | 345.15 | 8.20 (2.4%) | 328.15-363.36 | -0.9% / +5.3% | -2.7% | 5.0M |
| CAT | 532.22 (08:49 sip) | +0.4% | 530.20 | 24.99 (4.7%) | 508.11-613.57 | -6.2% / -18.6% | -11.1% | 3.4M |
| BA | 158.55 (08:45 sip) | +0.3% | 158.04 | 5.37 (3.4%) | 155.56-177.80 | -4.8% / -10.2% | -8.9% | 6.6M |
| DAL | 83.28 (08:49 sip) | +3.9% | 80.16 | 2.94 (3.7%) | 78.04-91.04 | -3.9% / -2.9% | -4.6% | 4.9M |
| UAL | 107.20 (08:49 sip) | +4.9% | 102.15 | 4.71 (4.6%) | 98.68-117.30 | -4.1% / -4.2% | -6.2% | 4.4M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAL | 12.40 (08:49 sip) | +4.9% | 11.82 | 0.56 (4.7%) | 11.22-13.96 | -5.8% / -6.7% | -5.8% | 61.4M |
| NET | 345.00 (08:49 sip) | +4.3% | 330.87 | 25.51 (7.7%) | 265.74-389.00 | +3.2% / +4.5% | -11.4% | 4.4M |
| BIDU | 64.14 (08:57 iex) | +4.2% | 61.57 | 2.52 (4.1%) | 60.12-78.70 | -7.4% / -18.2% | -6.1% | 3.0M |
| APP | 456.00 (08:49 sip) | +4.0% | 438.37 | 28.03 (6.4%) | 346.17-454.80 | +9.4% / +31.9% | +9.4% | 4.8M |
| RCL | 338.99 (08:49 sip) | +3.8% | 326.47 | 10.72 (3.3%) | 295.21-337.29 | +1.9% / +6.7% | -2.0% | 1.5M |
| NCLH | 19.42 (08:49 sip) | +3.6% | 18.74 | 0.83 (4.4%) | 15.94-19.60 | +4.6% / +10.8% | -2.1% | 15.4M |
| JD | 27.32 (08:49 sip) | +3.6% | 26.38 | 0.75 (2.8%) | 24.82-27.93 | +1.0% / -0.4% | +4.3% | 9.8M |
| ABNB | 190.45 (08:30 sip) | +3.5% | 184.07 | 5.61 (3.0%) | 166.00-191.56 | +2.0% / +5.4% | +1.0% | 4.7M |
| DELL | 308.15 (08:49 sip) | -6.6% | 329.99 | 33.17 (10.1%) | 265.00-387.49 | -0.6% / -20.4% | -12.3% | 10.2M |
| DVN | 41.28 (08:45 sip) | -4.2% | 43.08 | 1.13 (2.6%) | 40.69-46.76 | -0.6% / -7.1% | -0.8% | 12.3M |
| OXY | 50.56 (08:49 sip) | -3.8% | 52.58 | 1.21 (2.3%) | 52.28-58.73 | -3.9% / -9.2% | -3.9% | 9.3M |
| EOG | 142.50 (08:35 sip) | -3.7% | 147.93 | 3.36 (2.3%) | 144.83-158.40 | -1.9% / -2.7% | -1.2% | 3.6M |
| COP | 130.75 (08:45 sip) | -3.3% | 135.20 | 3.12 (2.3%) | 131.76-143.55 | -1.4% / -2.4% | -1.7% | 6.3M |
| VLO | 333.70 (08:49 sip) | -3.3% | 345.05 | 11.05 (3.2%) | 314.01-379.28 | -0.7% / -9.9% | -3.3% | 2.5M |
| MPC | 347.00 (08:40 sip) | -3.1% | 358.23 | 12.56 (3.5%) | 337.98-417.83 | -4.3% / -13.2% | -4.7% | 2.3M |
| PSX | 238.80 (08:49 sip) | -2.9% | 246.03 | 6.74 (2.7%) | 230.84-265.16 | -0.9% / -6.6% | -2.1% | 3.2M |
