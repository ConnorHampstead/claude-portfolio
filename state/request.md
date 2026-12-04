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

## Your last post-open review (2026-12-03)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Thursday 2026-12-03, 10:05 ET (16:05 Stockholm)

### 1. Since the open
- **ISM Services** came out at 10:00 ET at **55.8**, against 54.7–54.8 expected and 54.5 prior (ISM release).
  - It looks hawkish: new orders were 61.9 and business activity 59.4.
  - Two parts cut the other way: prices fell to 68.5 from 73.0, and employment contracted to 48.9.
- **The open:** stocks opened lower, then the selling was partly bought. SPY opened at 733.10 and is at 735.86 (−0.4%). QQQ is +0.2% and SMH +1.5%.
- **Since the morning brief:**
  - The cybersecurity rally has grown, from +7–8% pre-market to +11–15% (PANW 465, CRWD 269).
  - Eight big tech firms put out a joint statement backing the NSA's encryption guidance at about 08:47 ET (Yahoo live blog).
  - Biogen's lupus readout explains BIIB's +12%.
  - Nothing has come out that bears on my three names.
- **Changes since the morning call:** the morning favored shorts. Index-level selling has eased, but software is still weak: NOW −5%, HUBS −6%, CRM −10%.

### 2. Fills, positions and resting entries
- **SPY long (session 5 of 10): keep. Neither invalidation has been met.**
  - VIX was 19.70 in Yahoo's live-blog snapshot. The time isn't stated, but it is nowhere near 32.
  - The odds of a 50bp hike are about 6% (FXStreet, Dec 3). I couldn't check FedWatch after the ISM print, but a 55.8 reading with cooling prices doesn't get it from 6% to 50%.
- **AMGN long (session 2 of 10): keep.** I found no Amgen news, downgrade or trial update dated Dec 3. AMGN is at 481.13, inside its 468/507 bracket.
- **CRM resting sell stop at 168.40: keep, under the morning's rule.**
  - The morning said to cancel if CRM traded at 180 or higher before 10:05, or sat above 178 at 10:05. Neither happened: the high is 174.28 and it last traded 172.54.
  - The day's low of 167.88 is below the trigger, yet the order hasn't filled. That low most likely printed pre-market, when the stop isn't live. I'm inferring this; I couldn't check the time of the print.
  - Nine brokers cut their price targets today, including RBC to $200, Baird to $220 and Bernstein to $174 at Underperform. None upgraded, so none of the invalidation conditions has occurred.

### 3. The morning's plans
- **CRM cancel condition:** not triggered. The entry stays live.
- **ISM Services:** 55.8, recorded. The 50bp odds are far below 50%, so SPY needs no action.
- **SPY/VIX check:** VIX about 19.7, not on course for 32. Hold.
- **AMGN news check:** nothing dated after Dec 2. Hold.
- **PANW:** no action. Its shadow limit at 425 is now 40 points below the price, and no new primary-source catalyst has appeared.

### 4. New plays
None.
- **BIIB** was the best long I found, but it has already moved about 4 ATR on a mixed readout.
- On the short side, NOW and MRNA both scored below zero on my own numbers.
- The software-guidance short this tape favors is already working as the resting CRM order.

### 5. Passing on
- **BIIB long: limit 284 / stop 270 / target 310, 1.86R, P 0.33, value −0.06R.**
  - Biogen said on Dec 3 that litifilimab met the Phase 3 AMETHYST endpoint in cutaneous lupus but missed both TOPAZ trials in systemic lupus (BioSpace; Stifel called it "a mixed bag").
  - The stock is +12% at 291.54, about 4 ATR above yesterday's close and above its 52-week high. Buying here chases a binary that has already been priced.
  - Next earnings are likely early February 2027 (an estimate from last year's Feb 6 report; not confirmed).
- **NOW short: sell stop 83.80 / stop 89.50 / target 74.00, 1.72R, P 0.33, value −0.10R.** It has broken its 86.85 20-day low, but only in sympathy with CRM. I found no dated news of NOW's own.
- **MRNA short: sell stop 234.50 / stop 253.50 / target 205, 1.55R, P 0.32, value −0.18R.**
  - Deutsche Bank cut it to Sell with a $175 target this morning (Seeking Alpha/TipRanks).
  - One analyst call after an 11% five-day run is not enough, and it has already fallen about 1 ATR.
- **DXCM (−16%):** GuruFocus finds no company news, filing or analyst action behind the move. I can't explain it, so it's not a trade.
- **Cybersecurity fade (PANW/CRWD/ZS):** they are 2–3 ATR above their prior 20-day highs, but I found no reversal signal or catalyst. I won't short a policy-driven rally that is still extending.
- **NVDA:** I'm not trading it into the company's own events: Huang's Senate testimony and the DOJ subpoenas.

### 6. For tomorrow
- **Payrolls** are Friday at 08:30 ET (14:30 Stockholm), with about 86–90K expected.
- **CRM:** if the entry has filled, leave the bracket alone. If it hasn't filled and CRM is above 178 pre-market, cancel it because the gap is filling. Resting entries are cleared before the weekend anyway, so tomorrow's brief decides whether to put it back in next week.
- **SPY and AMGN:** hold unless an invalidation shows up.
- **Book:** gross is 36% and net +22% (caps 150% / ±100%). Risk at stake is 1.47% of the 4.0% cap with CRM counted as filled. 3 of 8 slots are used.

```json
{
  "date": "2026-12-03",
  "no_trade": true,
  "session_note": "ISM services 55.8 vs ~54.7 (hot activity, cooling prices, employment 48.9); opening selloff partly bought, cyber extending +11-15%, software still weak. Morning plan stands: CRM sell stop 168.40 kept (high 174.28, under the 178 cancel line), SPY/AMGN invalidations not met. No new play cleared zero value; I would act on a CRM fill via the resting order, or tomorrow on a dated company-specific catalyst in software at a non-extended level.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "BIIB",
      "direction": "long",
      "entry_type": "limit",
      "entry": 284.00,
      "stop": 270.00,
      "targets": [310.00],
      "p_target_first": 0.33,
      "reason": "Dec 3 litifilimab readout (AMETHYST CLE met, TOPAZ-1/2 SLE missed; BioSpace) already priced: +12% / ~4 ATR above prior close, mixed binary; -0.06R."
    },
    {
      "ticker": "NOW",
      "direction": "short",
      "entry_type": "stop",
      "entry": 83.80,
      "stop": 89.50,
      "targets": [74.00],
      "p_target_first": 0.33,
      "reason": "Break of 86.85 20-day low in sympathy with CRM's guide; no dated catalyst of its own; -0.10R."
    },
    {
      "ticker": "MRNA",
      "direction": "short",
      "entry_type": "stop",
      "entry": 234.50,
      "stop": 253.50,
      "targets": [205.00],
      "p_target_first": 0.32,
      "reason": "Deutsche Bank cut to Sell (PT $175) Dec 3 after an 11% 5-day run; a single analyst call, already ~1 ATR down; -0.18R."
    }
  ]
}
```

Sources:
- [PRNewswire: November 2026 ISM Services PMI 55.8%](https://www.prnewswire.com/news-releases/services-pmi-at-55-8-november-2026-ism-services-pmi-report-302955892.html)
- [Yahoo Finance live blog, Dec 3](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-3-dow-sp-500-nasdaq-crypto-encryption-135336408.html)
- [FXStreet: XRP / Fed odds, Dec 3](https://fxstreet.com/cryptocurrencies/news/ripple-forecast-xrp-plunges-below-100-amid-fears-of-ai-weakening-cryptography-202612031301)
- [MoneyMorning: The Fed is not about to shock you with 50bp](https://moneymorning.com/2026/12/02/fed-not-shocking-50-basis-points-december-2026)
- [Investing.com: RBC cuts CRM target to $200](https://www.investing.com/news/analyst-ratings/salesforce-stock-price-target-cut-to-200-from-250-by-rbc-capital-on-crpo-guide-93CH-5064771)
- [Investing.com: Baird cuts CRM target to $220](https://www.investing.com/news/analyst-ratings/baird-cuts-salesforce-stock-price-target-to-220-from-300-on-weak-q4-guidance-93CH-5063995)
- [MarketBeat: UBS cuts CRM target](https://www.marketbeat.com/instant-alerts/analyst-salesforce-nyse-crm-stock-price-target-cut-by-ubs-group-2026-12-03/)
- [BioSpace: Biogen lupus results mixed](https://biospace.com/drug-development/biogens-lupus-bet-offers-mixed-results-but-could-still-secure-1b-market-opportunity)
- [Seeking Alpha: Biogen gains 11% on litifilimab](https://seekingalpha.com/news/4679179-biogen-gains-11-percent-as-mixed-litifilimab-trial-results-lift-shares-above-52-week-high)
- [Benzinga: BIIB earnings](https://www.benzinga.com/stock/BIIB/earnings)
- [Seeking Alpha: Moderna cut to Sell at Deutsche Bank](https://seekingalpha.com/news/4679158-moderna-stock-cut-sell-deutsche-bank?feed_item_type=news)
- [TipRanks/The Fly: Deutsche cuts Moderna to Sell](https://www.tipranks.com/news/the-fly/deutsche-cuts-moderna-to-sell-sees-no-realistic-scenario-for-upside-thefly-news)
- [GuruFocus: Dexcom slides without company news](https://www.gurufocus.com/news/9237515/dexcom-dxcm-stock-slides-101-premarket-without-company-news)
- [Investing.com: Why is DexCom tumbling](https://in.investing.com/news/stock-market-news/why-is-dexcom-stock-tumbling-today-93CH-5738072)
- [ABC News: Nvidia subpoenaed by DOJ](https://abcnews.com/Politics/nvidia-subpoenaed-justice-department-part-investigation-alleged-china/story?id=138602407)
- [Fox Business: Huang Senate testimony](https://www.foxbusiness.com/business-leaders/nvidia-ceo-faces-fresh-questions-over-chip-diversion-ahead-senate-testimony)
- [Blockchain.News: AMD Dec 3](https://blockchain.news/news/20261203-price-prediction-amd-record-q3-growth-meets-a-technically)
- [Invezz: Why are Meta, Microsoft, Alphabet, Amazon falling](https://invezz.com/news/2026/12/03/why-are-meta-microsoft-alphabet-and-amazon-stocks-falling/)
- [JournalArta: ServiceNow closes at 90.04](https://journalarta.com/en/2026/12/03/servicenow-shares-close-at-90-04-as-three-session-decline-continues/)
- [Yahoo Finance: VIX](https://finance.yahoo.com/quote/^VIX/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Friday 2026-12-04. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,248.71**
- Cash: $73,348.47
- Session P&L so far: +0.14% (new entries are blocked at -3.0%)
- Gross exposure: $36,973 (36% of equity, cap 150%)
- Net exposure: $+22,827 (+22%, cap +/-100%)
- Risk at stake (entry to stop): $1,522 (1.47% of equity, cap 4.0%) — 2.53% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 483.05 | +38 (+0.2%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 735.91 | +237 (+1.9%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 3 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 6 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| CRM | short | 42 | 168.40 | stop | 180.50 | 147.00 | 2026-12-03 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 158 | 50 | 95 | -0.05R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 62 | 40% |
| 35%-40% | 98 | 28% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 35% of 195 brackets reached target first. Your Brier score is 0.230; saying 35% every time scores 0.229. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 483.50 (08:40 sip) | +1.3% | 477.52 | 12.91 (2.7%) | 432.75-485.99 | +3.6% / +8.2% | +1.8% | 2.8M |
| SPY | 736.19 (08:58 iex) | -0.4% | 739.18 | 15.48 (2.1%) | 686.75-765.97 | +0.7% / -2.1% | +3.1% | 62.6M |
| CRM | 183.06 (08:49 sip) | +0.1% | 182.88 | 9.53 (5.2%) | 167.88-229.38 | -9.0% / -17.4% | -7.3% | 8.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 736.19 (08:58 iex) | -0.4% | 739.18 | 15.48 (2.1%) | 686.75-765.97 | +0.7% / -2.1% | +3.1% | 62.6M |
| QQQ | 662.14 (08:49 sip) | -1.5% | 672.16 | 21.02 (3.1%) | 606.23-695.57 | +1.9% / -4.0% | +6.0% | 60.7M |
| IWM | 277.14 (08:49 sip) | +0.2% | 276.71 | 5.64 (2.0%) | 256.32-284.70 | +1.4% / +0.2% | +2.9% | 27.0M |
| DIA | 513.75 (08:49 sip) | +0.4% | 511.73 | 8.83 (1.7%) | 479.40-536.00 | +0.6% / -0.4% | +2.1% | 3.8M |
| TLT | 80.25 (09:04 iex) | +0.5% | 79.87 | 0.76 (1.0%) | 78.80-82.48 | -0.8% / +0.4% | -2.5% | 39.6M |
| GLD | 339.32 (08:49 sip) | -1.0% | 342.82 | 8.15 (2.4%) | 313.96-380.18 | -1.2% / -6.0% | +4.7% | 11.0M |
| USO | 137.01 (08:49 sip) | -2.3% | 140.18 | 4.60 (3.3%) | 132.28-149.41 | -0.6% / -6.2% | +0.2% | 3.6M |
| SMH | 445.87 (09:03 iex) | -5.0% | 469.17 | 29.29 (6.2%) | 393.88-516.65 | +2.0% / -11.1% | +11.1% | 13.3M |
| XLK | 163.01 (08:49 sip) | -2.4% | 167.09 | 6.82 (4.1%) | 148.09-176.49 | +1.9% / -7.2% | +7.3% | 16.8M |
| XLF | 57.27 (08:49 sip) | +1.2% | 56.60 | 0.98 (1.7%) | 54.42-60.04 | -0.8% / +1.1% | +0.2% | 40.5M |
| XLE | 62.95 (08:49 sip) | +0.2% | 62.83 | 1.30 (2.1%) | 59.55-64.97 | +1.0% / -2.4% | +3.2% | 32.7M |
| XLV | 184.84 (08:49 sip) | +1.3% | 182.52 | 3.53 (1.9%) | 176.71-192.32 | -0.9% / +2.1% | -0.6% | 12.8M |
| XLI | 172.13 (08:45 sip) | -0.1% | 172.30 | 3.72 (2.2%) | 155.70-173.03 | +3.9% / +2.9% | +5.7% | 9.1M |
| XLY | 121.11 (08:45 sip) | +0.3% | 120.77 | 2.76 (2.3%) | 112.03-122.91 | +1.6% / +4.6% | +2.8% | 9.2M |
| XLP | 92.70 (08:45 sip) | +1.1% | 91.70 | 1.39 (1.5%) | 88.87-93.48 | +0.4% / +4.5% | -0.7% | 21.2M |
| XLU | 45.05 (08:49 sip) | +0.9% | 44.65 | 0.57 (1.3%) | 42.63-44.77 | +2.3% / +5.3% | +2.4% | 23.3M |
| XLB | 52.47 (08:35 sip) | +0.5% | 52.20 | 1.04 (2.0%) | 48.21-54.63 | +1.5% / +2.5% | +1.9% | 12.0M |
| XLRE | 44.37 (08:40 sip) | +1.1% | 43.89 | 0.63 (1.4%) | 42.40-45.34 | +0.1% / +2.7% | +0.1% | 7.6M |
| XLC | 109.26 (08:35 sip) | +0.6% | 108.63 | 2.66 (2.4%) | 99.75-111.35 | +2.0% / +0.9% | +3.1% | 6.8M |
| KRE | 67.69 (08:49 sip) | +1.0% | 67.02 | 1.37 (2.1%) | 66.01-75.80 | -5.2% / -5.3% | -4.0% | 16.9M |
| XHB | 103.50 (08:35 sip) | +0.4% | 103.04 | 2.58 (2.5%) | 96.34-108.78 | +1.2% / +3.8% | -0.6% | 2.0M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 349.43 (09:04 iex) | +0.7% | 346.85 | 7.29 (2.1%) | 338.04-360.83 | -1.2% / +0.7% | -2.5% | 44.7M |
| MSFT | 457.44 (09:01 iex) | -2.1% | 467.11 | 15.75 (3.4%) | 465.51-556.54 | -7.5% / -9.6% | -4.7% | 28.2M |
| NVDA | 139.86 (09:01 iex) | -7.1% | 150.57 | 12.81 (8.5%) | 124.30-195.94 | -5.3% / -23.2% | +1.0% | 380.1M |
| AMZN | 257.33 (09:00 iex) | -0.6% | 258.78 | 10.32 (4.0%) | 235.96-275.34 | -0.4% / +1.2% | +5.9% | 47.5M |
| GOOGL | 290.70 (08:49 sip) | -0.3% | 291.71 | 12.13 (4.2%) | 262.73-304.97 | +2.3% / -6.7% | +6.8% | 38.5M |
| META | 633.50 (08:51 iex) | +1.0% | 627.51 | 24.70 (3.9%) | 558.68-655.75 | +1.3% / -5.6% | +2.9% | 15.6M |
| TSLA | 419.27 (09:03 iex) | -1.3% | 424.76 | 19.34 (4.6%) | 338.15-430.50 | +9.8% / +11.3% | +11.7% | 34.7M |
| AVGO | 328.32 (09:01 iex) | -4.6% | 344.08 | 19.55 (5.7%) | 278.00-369.82 | +5.0% / +1.8% | +14.4% | 32.3M |
| AMD | 467.00 (08:49 sip) | -4.8% | 490.43 | 43.48 (8.9%) | 370.40-594.00 | +2.8% / -8.2% | +20.8% | 45.0M |
| ORCL | 102.00 (08:49 sip) | -5.3% | 107.69 | 7.17 (6.7%) | 99.34-130.77 | -5.5% / -14.5% | +3.7% | 30.3M |
| NFLX | 60.08 (08:49 sip) | +0.5% | 59.78 | 1.90 (3.2%) | 56.56-67.49 | -2.1% / -8.1% | +0.6% | 37.6M |
| CRM | 183.06 (08:49 sip) | +0.1% | 182.88 | 9.53 (5.2%) | 167.88-229.38 | -9.0% / -17.4% | -7.3% | 8.7M |
| JPM | 322.98 (08:49 sip) | +0.6% | 320.91 | 7.73 (2.4%) | 309.18-359.80 | -2.4% / -3.6% | +1.3% | 7.1M |
| GS | 846.00 (08:49 sip) | +0.4% | 842.57 | 29.46 (3.5%) | 768.19-928.50 | -1.5% / -4.1% | +5.8% | 2.6M |
| BAC | 47.50 (08:49 sip) | +0.7% | 47.17 | 1.13 (2.4%) | 46.56-52.67 | -3.5% / -7.2% | -2.2% | 34.7M |
| XOM | 162.17 (08:45 sip) | +0.5% | 161.37 | 3.41 (2.1%) | 156.67-172.58 | -0.9% / -4.0% | +2.1% | 14.7M |
| CVX | 213.27 (08:49 sip) | +0.4% | 212.33 | 4.35 (2.1%) | 204.31-220.62 | +0.5% / -0.9% | +0.7% | 8.5M |
| LLY | 1,419.80 (08:49 sip) | +2.1% | 1,390.95 | 38.99 (2.8%) | 1,331.60-1,475.25 | -0.4% / +6.6% | -0.1% | 3.2M |
| UNH | 367.50 (08:49 sip) | +1.2% | 362.97 | 16.06 (4.4%) | 319.13-415.72 | -2.3% / -5.6% | +4.8% | 7.8M |
| JNJ | 268.51 (08:49 sip) | +1.6% | 264.38 | 6.19 (2.3%) | 262.61-288.81 | -3.5% / -0.8% | -3.5% | 8.4M |
| WMT | 127.27 (08:49 sip) | +1.0% | 126.04 | 2.80 (2.2%) | 123.03-133.19 | -1.5% / +5.0% | -4.5% | 25.3M |
| COST | 1,103.82 (08:49 sip) | +0.8% | 1,095.26 | 17.28 (1.6%) | 1,014.50-1,107.16 | +2.4% / +10.3% | +0.8% | 2.7M |
| HD | 360.05 (08:49 sip) | +1.5% | 354.87 | 8.50 (2.4%) | 328.15-361.27 | +2.2% / +10.4% | -1.1% | 5.3M |
| CAT | 586.00 (08:49 sip) | -1.7% | 596.11 | 25.81 (4.3%) | 508.11-613.57 | +4.7% / -11.9% | +9.6% | 3.8M |
| BA | 174.35 (08:49 sip) | +0.4% | 173.57 | 5.02 (2.9%) | 155.56-177.80 | +3.1% / -2.9% | +5.5% | 6.9M |
| DAL | 84.51 (08:49 sip) | +0.6% | 84.00 | 2.66 (3.2%) | 79.64-92.52 | -1.8% / +1.4% | +1.3% | 5.4M |
| UAL | 110.00 (08:45 sip) | +1.0% | 108.95 | 4.39 (4.0%) | 100.28-122.08 | -0.7% / +1.4% | +4.2% | 4.9M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| TTD | 16.70 (08:55 iex) | +13.0% | 14.78 | 0.84 (5.7%) | 12.55-16.42 | +1.3% / +11.0% | +4.9% | 23.8M |
| DOCU | 83.72 (08:49 sip) | +9.1% | 76.72 | 3.47 (4.5%) | 74.15-82.66 | -2.0% / +0.2% | -5.0% | 2.6M |
| AON | 342.17 (08:49 sip) | +2.2% | 334.87 | 7.30 (2.2%) | 326.57-351.34 | -1.0% / +8.0% | -3.6% | 1.0M |
| CHTR | 154.00 (08:40 sip) | +2.0% | 150.97 | 7.14 (4.7%) | 110.58-156.56 | +9.8% / +25.1% | +2.5% | 3.5M |
| FTNT | 167.87 (08:49 sip) | +2.0% | 164.58 | 7.77 (4.7%) | 118.62-170.31 | +24.3% / +5.1% | +21.9% | 5.4M |
| BX | 126.50 (08:49 sip) | +2.0% | 124.05 | 3.99 (3.2%) | 110.45-127.67 | +3.9% / +7.1% | +4.3% | 4.5M |
| HCA | 471.01 (08:40 sip) | +2.0% | 461.93 | 16.61 (3.6%) | 448.83-521.48 | -5.5% / -1.2% | -5.9% | 1.3M |
| AZN | 189.87 (08:49 sip) | +1.9% | 186.27 | 3.68 (2.0%) | 174.03-192.65 | +1.7% / +7.3% | +1.1% | 2.1M |
| ARM | 165.80 (08:49 sip) | -7.7% | 179.63 | 15.63 (8.7%) | 143.55-207.44 | +1.2% / -19.1% | +11.2% | 6.3M |
| INTC | 59.31 (09:00 iex) | -5.9% | 63.06 | 4.46 (7.1%) | 49.16-64.06 | +9.4% / -23.1% | +15.8% | 128.6M |
| SMCI | 24.55 (08:59 iex) | -5.3% | 25.93 | 1.94 (7.5%) | 21.02-31.19 | +1.6% / -20.6% | +11.2% | 44.3M |
| TER | 241.50 (08:49 sip) | -5.3% | 254.92 | 20.36 (8.0%) | 190.91-273.05 | +8.6% / -17.0% | +20.2% | 4.0M |
| MRVL | 153.07 (08:49 sip) | -5.2% | 161.45 | 13.73 (8.5%) | 117.80-174.53 | +10.0% / -21.2% | +23.3% | 33.2M |
| MU | 722.59 (09:04 iex) | -5.1% | 761.10 | 67.04 (8.8%) | 548.13-827.58 | +7.9% / -11.7% | +26.6% | 38.8M |
| KLAC | 147.01 (08:49 sip) | -4.7% | 154.29 | 11.00 (7.1%) | 122.39-164.08 | +6.5% / -5.6% | +15.0% | 14.5M |
| ENTG | 162.80 (08:45 sip) | -4.7% | 170.78 | 12.71 (7.4%) | 116.58-170.99 | +20.5% / +15.2% | +33.0% | 3.7M |
