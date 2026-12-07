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

## Your last post-open review (2026-12-04)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Friday 2026-12-04, 10:05 ET (16:05 Stockholm)

**Summary:** Nothing changes in the book. AMGN and SPY stay as they are, DOCU's 82 limit did not fill and stays resting, and I add no new plays. VIX is about 20.7 against the 32 that would invalidate SPY, and I found no new Amgen headline.

### 1. Since the open
- **Data:** nothing printed after 08:30. The −6K payrolls figure was already in the morning brief. There was no 10:00 ET release today.
- **The open was weaker than pre-market, mainly in AI names:**

  | | Pre-market | Now |
  |---|---|---|
  | QQQ | about −1.5% | −2.4% |
  | SPY | −0.4% | −1.1%, near its 730.55 low |
  | NVDA | −7.1% | −8.2% |
  | AMD | −4.8% | −9.3% |
  | SMH | −5% | −6.2% |
  | ORCL | −5.3% | −7.4%, under its 98.88–99.34 20-day low |

  ARM has a second problem: a Hunterbrook short report on Dec 3 questions its revenue from SoftBank-linked entities. Yahoo's quote panel showed VIX at 20.65 (+11.8%).
- **Rotation is holding:** the Dow is flat and XLV, XLP and TLT are each above +1%.
- **Application software is up despite the Nasdaq:** CRM +2.8% (Investing.com calls Thursday's −10% an overreaction), WDAY +4.1% and ADSK +3.7%.
- **DOCU went much further than pre-market:** it opened at 87.49, reached 93.33 and trades at 90.21, against 83.72 pre-market.

### 2. Fills, positions and resting entries
- **AMGN long, session 3 of 10: keep.** The invalidation has not happened. I searched again and found no Amgen trial or FDA news, no broker downgrade dated after Dec 2, and no Wells Fargo reversal. The last downgrade I found was Freedom Broker on Nov 6. It trades at 487.21, a new 20-day high, inside the 468/507 bracket.
- **SPY long, session 6 of 10: keep.** The invalidation has not happened. VIX is about 20.7 against the 32 close that would trigger it. A weak payrolls print cannot have pushed the odds of a 50bp hike above 50%. SPY is 730.69, well inside 692/760. The bracket stands.
- **DOCU limit buy at 82.00: keep (unfilled).**
  - It is about 2.3 ATR above the limit.
  - The morning rule was "unfilled and above 86 at 10:05: leave it resting, don't chase." It is 90.21, so the rule applies.
  - The order is cleared before the weekend anyway.

### 3. The morning's plans
- **DOCU:** the "above 86" case applies. The order stays resting and I place nothing new.
- **NVDA:** at 138.24, neither trigger has happened: it is not back above 150.57, and not under 134. No action. The morning's "fail at 147–150" short idea is still for a later session.
- **SPY:** VIX is about 20.7, not near 32. No action.
- **AMGN:** I found no Amgen headline after Dec 2. Hold.

### 4. New plays
None. I checked three candidates. On my own numbers, none has a positive expected value:
- **FTNT long:** the catalyst is verified at source. Scotiabank upgraded it to Sector Outperform on Dec 4 and raised its target from $140 to $240 (MarketBeat and The Fly). The problem is that it is already up about 16% in two sessions, or about 3 ATR. It is now above the $153 consensus target (12 Buy / 23 Hold / 6 Sell), insiders sold about $31M in 90 days, and it has faded from 176.60 to 171.94 in a −2.4% Nasdaq.
- **MSFT short:** OpenAI is its biggest exposure, and it broke its 20-day low to 453.20. The problem is that it is already down 18% from 556.54 in 20 sessions and was −9.6% against its 50-day average before today. Its software peers are bouncing, and I found no Microsoft-specific headline today. One source even had it flat pre-market.
- **ARM short:** it is −10.5% (1.2 ATR) on the OpenAI report plus the short report. That is the same chase the morning rejected for semis. Arm disputes the report, and the claims are not settled.

### 5. Passing on
- **FTNT long:** buy stop 177.00 / stop 167.50 / target 196.00 (2.0R), P 0.32, value −0.04R. I start from the 35% base rate and go below it because the two-day move is already about 3 ATR above consensus targets.
- **MSFT short:** sell stop 452.50 / stop 470.00 / target 417.50 (2.0R), P 0.32, value −0.04R. It is deeply oversold, the software group is bid, and the catalyst is not specific to MSFT.
- **ARM short:** limit 168.00 / stop 185.00 / target 134.00 (2.0R), P 0.30. It is already 1.2 ATR down, and the short-seller claims are disputed and unproven.
- **ORCL short:** it is breaking its 20-day low, but the earnings date is still unconfirmed (Dec 9, 10 or 14 depending on source), which could fall inside rule 8's window. No levels.
- **ZTS long:** +3.8%, but I could not find a dated catalyst. Not a trade.

### 6. For tomorrow (Monday's brief)
- **DOCU:** if Monday's pre-market holds above 86 (about today's 86.21 opening low), consider a fresh limit buy at 86.50–87.00 with a stop under 80 (about 2 ATR, below the 79.84 after-hours print) and a target of 98–100. Re-check its ATR and the software tape first.
- **NVDA:** the short idea stands only if it bounces into 147–150 and fails there.
- **ORCL:** confirm the FQ2 date on Oracle IR. If it is Dec 14 or later, a short below 98.88 can be considered, provided it is closed before the report.
- **FTNT:** if it gives back the Dec 3 gap toward about 160 while 156.58 (the 50-day average) holds, re-evaluate a long with the Scotiabank upgrade as the catalyst.
- **Book:** about 38% gross and net (150% cap), 1.48% of equity at risk (4% cap), 3 of 8 slots used, counting DOCU as if filled.

```json
{
  "date": "2026-12-04",
  "no_trade": true,
  "session_note": "Open deepened the AI-complex selloff (QQQ -2.4%, NVDA -8%, AMD -9%, SMH -6%, ORCL through 20d low) while defensives and beaten-down app software bid; VIX ~20.7. DOCU limit unfilled at 90 (morning rule: leave it, don't chase); AMGN/SPY invalidations not met. No new play clears positive EV: FTNT upgrade comes after a ~3-ATR two-day run, MSFT/ARM shorts chase extended moves. Would act Monday on DOCU holding >86 (limit 86.5-87, stop <80) or an NVDA bounce failing at 147-150.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "FTNT",
      "direction": "long",
      "entry_type": "stop",
      "entry": 177.00,
      "stop": 167.50,
      "targets": [196.00],
      "p_target_first": 0.32,
      "reason": "Scotiabank upgrade to Sector Outperform, PT 140->240 (Dec 4, MarketBeat/The Fly) on top of Dec 3 UBS-conference +11%; but ~16% / ~3 ATR in two sessions, above $153 consensus PT, heavy insider selling, fading 176.6->171.9 in weak Nasdaq; -0.04R."
    },
    {
      "ticker": "MSFT",
      "direction": "short",
      "entry_type": "stop",
      "entry": 452.50,
      "stop": 470.00,
      "targets": [417.50],
      "p_target_first": 0.32,
      "reason": "Largest OpenAI exposure, breaking 20d low on WSJ OpenAI run-rate stall; but already -18% in 20 sessions and ~-10% vs 50d, software peers bouncing, no MSFT-specific headline today; -0.04R."
    },
    {
      "ticker": "ARM",
      "direction": "short",
      "entry_type": "limit",
      "entry": 168.00,
      "stop": 185.00,
      "targets": [134.00],
      "p_target_first": 0.30,
      "reason": "OpenAI report plus Dec 3 Hunterbrook short report on SoftBank-linked revenue; already -10.5% (1.2 ATR), allegations disputed and unproven; chasing the gap; -0.10R."
    }
  ]
}
```

Sources:
- [CNBC: Neoclouds, chip stocks plunge on WSJ OpenAI report (Dec 4)](https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html)
- [Yahoo Finance: OpenAI revenue worries rattle AI trade (Dec 4, VIX panel)](https://finance.yahoo.com/markets/article/openai-revenue-worries-rattles-ai-trade-chips-and-neocloud-stocks-tumble-132809991.html)
- [Investing.com: Why is Salesforce stock rallying today (Dec 4)](https://www.investing.com/news/stock-market-news/why-is-salesforce-stock-rallying-today-93CH-5067581)
- [Tickeron: Why is ARM down today (Hunterbrook report)](https://tickeron.com/blogs/why-is-arm-holdings-arm-stock-down-9-94-today-53631/)
- [Unusual Whales: Fortinet jumps after UBS conference (Dec 3)](https://unusualwhales.com/news/why-fortinet-stock-is-up-today-ubs-conference-2026-12-03)
- [MarketBeat: Fortinet raised to Sector Outperform at Scotiabank (Dec 4)](https://www.marketbeat.com/instant-alerts/analyst-fortinet-nasdaq-ftnt-stock-rating-raised-to-sector-outperform-at-scotiabank-2026-12-04/)
- [TipRanks/The Fly: Scotiabank upgrades Fortinet](https://www.tipranks.com/news/the-fly/scotiabank-upgrades-fortinet-to-outperform-on-higher-security-budgets-thefly-news)
- [GuruFocus: Scotiabank upgrades FTNT, PT $240](https://www.gurufocus.com/news/9240027/scotiabank-upgrades-fortinet-ftnt-to-outperform-lifts-price-target-to-240)
- [FX Leaders: Microsoft, Amazon dip as OpenAI revenue stalls (Dec 4)](https://www.fxleaders.com/news/2026/12/04/microsoft-amazon-dip-as-openai-revenue-stalls-rattling-investors/)
- [24/7 Wall St: OpenAI's big whiff rattles tech stocks (Dec 4)](https://247wallst.com/investing/2026/12/04/stock-market-today-openais-big-whiff-rattles-tech-stocks/)
- [Trading Economics: Microsoft shares hit 7-week low (Nov 17)](https://tradingeconomics.com/msft:us/news/601964)
- [IfYouSpent: Oracle earnings preview (date unconfirmed)](https://news.ifyouspent.com/en/news/oracle-earnings-what-to-watch-december-2026)
- [MarketBeat: Amgen cut to Hold at Freedom Broker (Nov 6)](https://www.marketbeat.com/instant-alerts/analyst-amgen-nasdaq-amgn-cut-to-hold-at-freedom-broker-2026-11-06/)
- [Amgen investor press releases](https://investors.amgen.com/news-and-events/press-releases)
- [Fool: Why Salesforce stock fell (Dec 3)](https://fool.com/investing/2026/12/03/why-salesforce-stock-fell-today)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Monday 2026-12-07. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,318.82**
- Cash: $73,348.47
- Session P&L so far: +0.12% (new entries are blocked at -3.0%)
- Gross exposure: $29,970 (29% of equity, cap 150%)
- Net exposure: $+29,970 (+29%, cap +/-100%)
- Risk at stake (entry to stop): $1,013 (0.98% of equity, cap 4.0%) — 3.02% left for new plays
- Slots: 2 open + 0 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 490.04 | +289 (+1.7%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 725.23 | +56 (+0.5%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 4 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 7 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 163 | 52 | 98 | -0.05R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 65 | 38% |
| 35%-40% | 100 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 36% of 200 brackets reached target first. Your Brier score is 0.230; saying 36% every time scores 0.229. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 488.05 (08:49 sip) | +0.6% | 485.35 | 13.28 (2.7%) | 432.75-488.53 | +5.0% / +9.6% | +2.4% | 2.7M |
| SPY | 724.89 (08:49 sip) | -0.4% | 728.08 | 15.57 (2.1%) | 686.75-763.04 | -0.8% / -3.4% | -0.0% | 59.1M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 724.89 (08:49 sip) | -0.4% | 728.08 | 15.57 (2.1%) | 686.75-763.04 | -0.8% / -3.4% | -0.0% | 59.1M |
| QQQ | 646.85 (08:49 sip) | -1.2% | 654.41 | 21.24 (3.2%) | 606.23-695.57 | -0.8% / -6.3% | +0.5% | 56.8M |
| IWM | 275.10 (09:05 iex) | -0.3% | 275.80 | 5.53 (2.0%) | 256.32-283.79 | +1.0% / -0.1% | +0.7% | 25.6M |
| DIA | 507.66 (08:49 sip) | +0.0% | 507.56 | 8.96 (1.8%) | 479.40-526.46 | -0.2% / -1.2% | -0.0% | 3.3M |
| TLT | 80.47 (08:52 iex) | -0.0% | 80.51 | 0.78 (1.0%) | 78.80-82.48 | +0.1% / +1.2% | -0.5% | 38.9M |
| GLD | 345.00 (08:49 sip) | -0.6% | 346.91 | 8.46 (2.4%) | 313.96-380.18 | +0.4% / -4.7% | +3.7% | 11.1M |
| USO | 138.91 (08:49 sip) | +0.2% | 138.58 | 4.72 (3.4%) | 132.28-149.41 | -1.4% / -7.1% | +0.6% | 3.5M |
| SMH | 424.60 (08:49 sip) | -3.7% | 440.79 | 29.55 (6.7%) | 393.88-516.65 | -4.1% / -16.0% | +0.2% | 12.4M |
| XLK | 157.89 (08:49 sip) | -1.8% | 160.81 | 6.87 (4.3%) | 148.09-176.49 | -1.9% / -10.3% | +0.4% | 15.9M |
| XLF | 56.62 (08:45 sip) | +0.3% | 56.45 | 1.01 (1.8%) | 54.42-59.08 | -1.0% / +0.7% | -1.2% | 38.7M |
| XLE | 63.26 (08:49 sip) | +0.6% | 62.91 | 1.29 (2.1%) | 59.55-64.97 | +1.0% / -2.3% | +2.0% | 30.4M |
| XLV | 186.65 (08:40 sip) | +0.7% | 185.38 | 3.66 (2.0%) | 176.71-191.33 | +0.6% / +3.5% | +0.6% | 12.1M |
| XLI | 169.56 (08:10 sip) | -0.6% | 170.65 | 3.63 (2.1%) | 155.70-173.03 | +2.6% / +1.9% | +3.1% | 8.6M |
| XLY | 118.40 (08:49 sip) | -1.3% | 119.95 | 2.78 (2.3%) | 112.03-122.22 | +0.8% / +3.7% | -0.0% | 8.5M |
| XLP | 93.45 (08:49 sip) | +0.9% | 92.62 | 1.45 (1.6%) | 88.87-93.75 | +1.4% / +5.3% | -0.1% | 20.1M |
| XLU | 44.53 (08:45 sip) | +0.3% | 44.41 | 0.59 (1.3%) | 42.63-44.91 | +1.6% / +4.5% | +1.6% | 21.9M |
| XLB | 52.67 (08:49 sip) | +0.2% | 52.59 | 1.04 (2.0%) | 48.21-53.38 | +2.2% / +3.1% | +0.8% | 11.4M |
| XLRE | 44.47 (08:30 sip) | +0.2% | 44.36 | 0.64 (1.4%) | 42.40-44.93 | +1.2% / +3.7% | +0.5% | 7.3M |
| XLC | 109.00 (08:49 sip) | +0.9% | 108.03 | 2.74 (2.5%) | 99.75-111.35 | +1.3% / +0.4% | +0.5% | 6.4M |
| KRE | 66.82 (08:49 sip) | +0.1% | 66.77 | 1.42 (2.1%) | 66.01-74.08 | -5.2% / -5.6% | -5.1% | 17.1M |
| XHB | 105.00 (07:25 sip) | +1.9% | 102.99 | 2.60 (2.5%) | 96.34-107.03 | +1.2% / +3.7% | -1.5% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 347.76 (09:02 iex) | +0.5% | 345.87 | 7.34 (2.1%) | 338.04-360.83 | -1.5% / +0.4% | -3.5% | 42.6M |
| MSFT | 453.33 (09:03 iex) | +0.7% | 450.00 | 16.35 (3.6%) | 446.13-547.22 | -10.1% / -12.8% | -8.7% | 27.5M |
| NVDA | 130.70 (08:58 iex) | -5.8% | 138.81 | 12.99 (9.4%) | 124.30-194.58 | -11.5% / -28.6% | -7.6% | 382.0M |
| AMZN | 255.10 (08:58 iex) | +0.2% | 254.52 | 10.39 (4.1%) | 235.96-275.34 | -1.9% / -0.5% | +0.2% | 45.1M |
| GOOGL | 288.89 (09:00 iex) | +1.3% | 285.17 | 12.08 (4.2%) | 262.53-304.73 | +0.0% / -8.3% | +3.8% | 37.3M |
| META | 633.00 (08:49 sip) | +1.2% | 625.70 | 25.31 (4.0%) | 558.68-655.75 | +0.8% / -5.4% | -0.5% | 14.9M |
| TSLA | 371.28 (09:01 iex) | -9.6% | 410.65 | 19.18 (4.7%) | 344.33-430.50 | +5.2% / +7.4% | +2.7% | 32.3M |
| AVGO | 308.01 (08:49 sip) | -2.9% | 317.18 | 19.87 (6.3%) | 278.00-369.82 | -3.6% / -6.0% | +1.5% | 31.1M |
| AMD | 425.25 (09:04 iex) | -5.7% | 451.14 | 42.32 (9.4%) | 370.40-594.00 | -5.9% / -15.0% | +6.3% | 43.2M |
| ORCL | 94.51 (08:49 sip) | -3.1% | 97.52 | 7.51 (7.7%) | 96.66-130.77 | -13.7% / -22.1% | -9.0% | 30.3M |
| NFLX | 58.06 (08:49 sip) | +0.1% | 57.98 | 1.94 (3.4%) | 56.56-64.56 | -4.4% / -10.5% | -4.8% | 37.1M |
| CRM | 183.03 (08:49 sip) | +1.6% | 180.23 | 9.99 (5.5%) | 167.88-220.00 | -9.4% / -18.2% | -9.1% | 8.8M |
| JPM | 317.50 (08:35 sip) | -0.1% | 317.85 | 7.87 (2.5%) | 309.18-347.20 | -3.1% / -4.4% | -1.6% | 6.7M |
| GS | 810.01 (08:40 sip) | -1.2% | 819.50 | 30.08 (3.7%) | 768.19-926.99 | -4.0% / -6.5% | +1.4% | 2.5M |
| BAC | 46.74 (08:49 sip) | -0.1% | 46.80 | 1.15 (2.5%) | 46.40-50.73 | -4.0% / -7.6% | -4.0% | 33.7M |
| XOM | 163.45 (08:49 sip) | +0.7% | 162.30 | 3.38 (2.1%) | 156.67-170.63 | -0.2% / -3.5% | +1.3% | 14.3M |
| CVX | 213.94 (08:45 sip) | +0.8% | 212.31 | 4.28 (2.0%) | 204.31-218.22 | +0.4% / -1.0% | -0.1% | 8.3M |
| LLY | 1,440.55 (08:49 sip) | +1.2% | 1,424.07 | 40.14 (2.8%) | 1,331.60-1,475.25 | +1.8% / +8.8% | +2.3% | 3.1M |
| UNH | 362.29 (08:49 sip) | +0.7% | 359.84 | 16.06 (4.5%) | 317.09-412.53 | -2.1% / -5.8% | +3.1% | 7.8M |
| JNJ | 270.45 (08:49 sip) | +0.8% | 268.29 | 6.21 (2.3%) | 262.61-288.81 | -2.0% / +0.6% | -2.6% | 8.3M |
| WMT | 128.09 (08:49 sip) | +1.1% | 126.76 | 2.84 (2.2%) | 123.03-133.19 | -0.9% / +5.2% | -4.8% | 24.2M |
| COST | 1,115.25 (08:49 sip) | +0.9% | 1,105.04 | 17.74 (1.6%) | 1,014.50-1,118.45 | +3.0% / +10.8% | +0.7% | 2.6M |
| HD | 357.99 (08:00 sip) | +0.3% | 356.79 | 8.67 (2.4%) | 328.15-363.36 | +2.6% / +10.6% | -0.8% | 5.1M |
| CAT | 570.20 (08:49 sip) | -2.8% | 586.44 | 25.33 (4.3%) | 508.11-613.57 | +2.7% / -12.7% | +4.4% | 3.6M |
| BA | 167.77 (08:49 sip) | -1.0% | 169.49 | 5.24 (3.1%) | 155.56-177.80 | +0.8% / -4.9% | +1.3% | 6.7M |
| DAL | 83.13 (08:49 sip) | -0.3% | 83.38 | 2.65 (3.2%) | 79.64-92.52 | -2.4% / +0.6% | -1.7% | 5.1M |
| UAL | 107.15 (08:35 sip) | +0.2% | 106.96 | 4.30 (4.0%) | 100.28-122.08 | -2.3% / -0.4% | -1.0% | 4.7M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| RBLX | 64.16 (08:49 sip) | +7.4% | 59.74 | 3.52 (5.9%) | 43.43-59.91 | +14.4% / +20.2% | +4.1% | 9.1M |
| LNG | 336.60 (08:49 sip) | +3.7% | 324.61 | 7.28 (2.2%) | 273.56-329.94 | +6.8% / +10.8% | +6.4% | 1.9M |
| SHOP | 146.84 (08:49 sip) | +3.6% | 141.67 | 8.29 (5.9%) | 122.83-152.59 | +0.5% / -7.8% | -0.1% | 6.9M |
| JD | 25.88 (08:49 sip) | +2.9% | 25.14 | 0.87 (3.4%) | 24.82-29.34 | -5.3% / -5.1% | -8.1% | 10.2M |
| BIDU | 63.64 (08:49 sip) | +1.9% | 62.47 | 2.91 (4.7%) | 60.12-82.53 | -10.8% / -19.0% | -1.6% | 2.9M |
| ELV | 396.06 (07:45 sip) | +1.8% | 388.96 | 15.62 (4.0%) | 372.96-445.43 | -3.7% / -5.1% | -0.6% | 1.5M |
| DOCU | 89.86 (08:40 sip) | +1.8% | 88.28 | 4.52 (5.1%) | 74.15-93.34 | +12.0% / +14.7% | +9.4% | 2.9M |
| CCI | 87.40 (08:40 sip) | +1.7% | 85.90 | 2.56 (3.0%) | 80.38-91.55 | +0.4% / +5.5% | +2.0% | 3.3M |
| SNDK | 94.32 (08:49 sip) | -7.9% | 102.46 | 11.38 (11.1%) | 67.02-126.38 | +5.3% / -29.9% | +20.0% | 121.4M |
| GEV | 735.23 (08:49 sip) | -6.4% | 785.17 | 47.55 (6.1%) | 671.79-869.93 | +1.0% / -9.3% | +6.8% | 4.0M |
| MU | 685.79 (09:05 iex) | -5.7% | 727.08 | 67.56 (9.3%) | 548.13-827.58 | +2.6% / -15.0% | +12.4% | 36.7M |
| DELL | 335.86 (09:00 iex) | -5.4% | 355.17 | 32.71 (9.2%) | 265.00-387.49 | +6.7% / -17.6% | +12.1% | 10.4M |
| VRT | 181.36 (08:58 iex) | -5.3% | 191.54 | 15.56 (8.1%) | 160.03-214.37 | +0.2% / -10.1% | +7.2% | 6.7M |
| WDC | 299.00 (08:49 sip) | -5.3% | 315.64 | 25.93 (8.2%) | 244.64-344.62 | +6.4% / -9.6% | +8.1% | 7.3M |
| STX | 514.80 (08:49 sip) | -5.2% | 543.12 | 48.75 (9.0%) | 432.04-614.00 | +4.1% / -16.2% | +6.6% | 4.8M |
| MRVL | 144.18 (08:49 sip) | -5.1% | 151.91 | 13.61 (9.0%) | 117.80-174.53 | +2.8% / -25.0% | +8.1% | 31.3M |
