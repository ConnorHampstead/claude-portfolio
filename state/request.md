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

## Your last post-open review (2026-12-22)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Tuesday 2026-12-22, 10:05 ET (16:05 Stockholm)

**Summary:** no orders change. Neither resting limit filled, nothing meets an invalidation, and none of the morning's conditions for this review triggered. The one new fact is a big miss in consumer confidence. It did not move rates and gives me no single-name trade.

### 1. Since the open

**Consumer confidence was much weaker than expected.** The Conference Board index fell to **92.2**, against a consensus of 101.6 and a prior of 102.4. I checked this against the Conference Board's release on PR Newswire, issued at 10:00 ET today.
- Present Situation fell to 119.9 and Expectations to 73.8.
- Views of the labour market drove the drop: "jobs plentiful" fell to 26.3% from 30.1%, and "jobs hard to get" rose to 20.4% from 17.9%.
- 12-month inflation expectations eased to 5.4%.
- I couldn't find the Richmond Fed print.

**The open carried on the morning's moves.**
- **Chips kept falling.** SMH opened at 444.79 and is now 439.78 (−5.6%). AMD opened at 479.29 and is now 464.97 (−7.9%).
- **The broad market is slightly lower.** SPY is −0.7%, sitting at its intraday low; DIA is −0.2%.
- **Defensives and energy are still bid.** XLE is +1.5%, USO +2.9% and XLP +0.8%.
- **Bonds ignored the miss.** TLT is +0.0%.

**What changed versus the morning brief:** only the confidence print.
- There is still no word from the White House on signing or vetoing the export bill.
- TechTimes (07:38 ET) says the bill hasn't formally gone to Trump yet. If it reaches him Wednesday or later, his 10-day window runs past the end of this Congress on Jan 3, so a pocket veto becomes possible. That is risk running both ways, as the morning brief said.

### 2. Fills, positions and resting entries

There are no open positions and nothing filled.

- **GILD limit long at 159.00 (stop 154.40, target 167.00): keep.**
  - The stock opened at 160.03, its low is 160.00 and it is now 161.67, so the limit is 2.67 (0.68 ATR) below the price.
  - The invalidation has not happened. I found no launch delay, REMS restriction or safety communication, and no downgrade dated today. The Wells Fargo downgrade to Equal Weight is from about four days before the approval, so it doesn't count.
  - The analyst notes I found today are mixed rather than negative: Oppenheimer calls the approval the "worst case" for Legend; Evercore and TD Cowen favour Carvykti's durability; Leerink and Guggenheim favour anito-cel's safety.
- **VST limit long at 142.50 (stop 135.30, target 157.50): keep.**
  - It is 146.72, with a low of 145.80. The weakness is still sympathy with the AI-infrastructure selloff.
  - I found no Vistra news dated Dec 22, so the invalidation has not happened.

### 3. The morning's plans

- **GILD:** not filled, and it is below the 162 "don't chase" line. The limit rests as planned.
- **VST:** not filled, and nothing specific to Vistra has appeared. Kept.
- **Semis:**
  - SMH is 439.78. That is not back above 465.93, which would have meant the shorts were dead, and not below 435, the "no bounce" case.
  - There is no veto statement either way.
  - Even below 435 the morning had decided not to chase, so I take nothing.
- **Consumer confidence:** a big miss. The morning said neither outcome changes an order, and none changes.

### 4. New plays

None.
- The confidence miss is a survey print that the rates market ignored (TLT flat). It is not a single-name catalyst.
- The chip names have extended about 1.3 ATR on the bill, with the pocket-veto timing still open.
- I couldn't find a dated reason for the other big drops (CDNS −7%, TER −8.7%, ENTG −7.7%). The CDNS "plummeting" article I found is from July 2026, about a different event.

### 5. Passing on

- **AMD short** at market 465, stop 506 (above Monday's 504.94 close), target 420, P 0.33, 1.10R, EV −0.31R. It has fallen 1.27 ATR after a 5-day run of +23.6%. A veto headline would squeeze it.
- **LRCX breakdown short**, sell stop 170.90 (under the 20-day low of 171.21), stop 186.00, target 150.00, P 0.32, 1.38R, EV −0.24R. It is already past Trefis's 7.6% median drawdown after past export rules, and a break lower makes the location worse.
- **TLT long**, limit 79.90, stop 79.15 (under the 20-day low of 79.30), target 81.40, P 0.30, 2.0R, EV −0.10R. The miss was driven by labour, but bonds didn't react with the 10-year near 5.03%. Wednesday's GDP and PCE matter more.
- **LEGN short:** it was −13% pre-market on the Zenddmya approval. It is a gap I would be chasing, and I didn't verify its price. No levels.

### 6. For tomorrow

- **LRCX short on a failed bounce:** if it bounces to 186–188 and fails, short with the stop above 196 (the morning's plan). This is void if the White House signals a veto or that it won't sign, or if SMH closes back above 465.93.
- **GILD and VST limits:** both rest unchanged. The harness clears them before the Dec 25 holiday. Thursday closes early, at 13:00 ET (19:00 Stockholm).
- **Wednesday's data:** at 08:30 ET (14:30 Stockholm), Q3 GDP (third estimate) and November durable goods. PCE is also Wednesday; I haven't verified its time.

**Book state:** if both entries fill, gross is about 27% and net about +27% (caps 150% and ±100%). Risk at stake is $1,022, or 0.99% of the 4% cap, with 2 of 8 slots used. Session P&L is +0.00%, so the daily loss limit has not triggered.

```json
{
  "date": "2026-12-22",
  "no_trade": true,
  "session_note": "Open extended the chip/AI-hardware selloff (SMH -5.6%, AMD -7.9%) with defensives/energy bid; Conference Board confidence missed badly (92.2 vs 101.6, labor-driven) but TLT flat. No fills; GILD 159 and VST 142.50 limits rest unchanged, no invalidations. Would act on an LRCX failed bounce to 186-188 (stop >196) tomorrow absent a veto signal.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "AMD",
      "direction": "short",
      "entry_type": "market",
      "entry": 465.00,
      "stop": 506.00,
      "targets": [420.00],
      "p_target_first": 0.33,
      "reason": "Export-bill catalyst real but AMD already -7.9% (1.27 ATR) after +23.6% 5d run; signing/pocket-veto uncertainty can squeeze it. 1.10R, EV -0.31R."
    },
    {
      "ticker": "LRCX",
      "direction": "short",
      "entry_type": "stop",
      "entry": 170.90,
      "stop": 186.00,
      "targets": [150.00],
      "p_target_first": 0.32,
      "reason": "Breakdown under the 171.21 20d low would be continuation, but LRCX is already past the 7.6% median export-rule drawdown (Trefis) and the bill's fate is open. 1.38R, EV -0.24R."
    },
    {
      "ticker": "TLT",
      "direction": "long",
      "entry_type": "limit",
      "entry": 79.90,
      "stop": 79.15,
      "targets": [81.40],
      "p_target_first": 0.30,
      "reason": "Dec consumer confidence 92.2 vs 101.6 on weaker labor views, but TLT did not react (+0.0%); 10y ~5.03% and Wed GDP/PCE matter more. 2.0R, EV -0.10R."
    }
  ]
}
```

Sources:
- [PR Newswire: US Consumer Confidence Retreated in December (Conference Board, Dec 22, 2026)](https://www.prnewswire.com/news-releases/us-consumer-confidence-retreated-in-december-302973651.html)
- [Investing.com: CB Consumer Confidence calendar](https://www.investing.com/economic-calendar/cb-consumer-confidence-48)
- [Yahoo Finance live: Stock market today, Dec 22](https://finance.yahoo.com/markets/live/stock-market-today-tuesday-december-22-dow-sp-500-nasdaq-chip-stocks-090406995.html)
- [StockTitan: Stock Market Today Live, Dec 22, 2026](https://www.stocktitan.net/articles/stock-market-today-live-december-22-2026)
- [TechTimes: Chip export bill can die unsigned (Dec 22, 07:38 ET)](https://www.techtimes.com/articles/332842/20261222/chip-export-bill-passed-331-0-can-die-unsigned-if-donald-trump-gets-it-after-tuesday.htm)
- [Nacionale: Will Trump sign the chip export bill?](https://www.nacionale.com/en/articles/will-trump-sign-chip-export-control-bill-house-passes-331-0-nvidia-what-happens-next)
- [StockAnalysis: Nvidia, AMD fall premarket as House sends chip curbs to Trump](https://stockanalysis.com/news/chip-stocks-fall-house-export-bill/)
- [Benzinga: AMD stock falls as export bill reaches Trump's desk](https://www.benzinga.com/markets/tech/26/12/64372128/amd-stock-falls-whats-at-stake-as-ai-chip-export-bill-reaches-trumps-desk)
- [Fierce Biotech: Gilead CAR-T data divide analysts](https://www.fiercebiotech.com/biotech/gileads-car-t-data-divide-analysts-carvykti-showdown-looms)
- [Freedom 96.9: Gilead shares rise as FDA approves CAR-T](https://www.freedom969.com/business/gilead-shares-rise-as-fda-approves-new-car-t-therapy-for-blood-cancer)
- [Finexus: Wells Fargo downgrade of Gilead](https://api.finexus.net/api/news/earnings/139222/html)
- [Vistra investor news](https://investor.vistracorp.com/news-events)
- [Investing.com: Why is Cadence stock plummeting (dated July 2026, not today)](https://in.investing.com/news/stock-market-news/why-is-cadence-design-systems-stock-plummeting-today-93CH-5502062?ampMode=1)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Wednesday 2026-12-23. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$102,909.89**
- Cash: $102,909.89
- Session P&L so far: +0.00% (new entries are blocked at -3.0%)
- Gross exposure: $27,766 (27% of equity, cap 150%)
- Net exposure: $+27,766 (+27%, cap +/-100%)
- Risk at stake (entry to stop): $1,022 (0.99% of equity, cap 4.0%) — 3.01% left for new plays
- Slots: 0 open + 2 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| GILD | long | 111 | 159.00 | limit | 154.40 | 167.00 | 2026-12-22 |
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
| GILD | 162.25 (08:35 sip) | +0.5% | 161.51 | 4.28 (2.7%) | 151.09-178.76 | -3.3% / -1.8% | +4.6% | 8.4M |
| VST | 147.65 (08:49 sip) | -0.4% | 148.22 | 5.96 (4.0%) | 115.33-149.78 | +12.7% / +10.0% | +14.7% | 4.8M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 728.85 (09:03 iex) | +0.0% | 728.70 | 12.17 (1.7%) | 685.53-738.91 | +1.4% / -1.2% | +6.2% | 56.0M |
| QQQ | 667.61 (08:49 sip) | -0.2% | 669.19 | 15.71 (2.3%) | 606.68-681.60 | +2.7% / -0.7% | +7.0% | 48.9M |
| IWM | 265.88 (08:49 sip) | +0.1% | 265.58 | 4.45 (1.7%) | 255.45-277.13 | -0.8% / -2.2% | +3.5% | 25.0M |
| DIA | 498.17 (08:49 sip) | +0.2% | 497.12 | 7.20 (1.4%) | 474.51-512.99 | -0.2% / -2.2% | +4.3% | 2.9M |
| TLT | 79.87 (08:55 iex) | -0.0% | 79.88 | 0.66 (0.8%) | 79.30-82.15 | -0.9% / -0.4% | -2.6% | 36.2M |
| GLD | 328.19 (08:49 sip) | -0.5% | 329.68 | 6.83 (2.1%) | 313.96-352.91 | -2.2% / -6.8% | -2.8% | 9.4M |
| USO | 138.50 (08:49 sip) | -2.9% | 142.59 | 3.82 (2.7%) | 126.79-146.56 | +4.2% / -2.5% | +11.9% | 2.4M |
| SMH | 438.18 (08:49 sip) | -1.3% | 443.85 | 21.63 (4.9%) | 392.84-472.68 | +1.1% / -7.7% | +8.7% | 10.2M |
| XLK | 163.85 (08:49 sip) | -0.5% | 164.74 | 5.06 (3.1%) | 148.16-169.67 | +2.8% / -3.0% | +8.5% | 13.2M |
| XLF | 55.47 (08:49 sip) | +0.4% | 55.25 | 0.87 (1.6%) | 52.29-57.34 | -0.2% / -1.3% | +5.0% | 40.3M |
| XLE | 60.89 (09:05 iex) | -0.9% | 61.45 | 1.23 (2.0%) | 56.33-63.81 | +1.4% / -2.8% | +8.6% | 30.8M |
| XLV | 179.23 (08:56 iex) | +0.4% | 178.54 | 2.79 (1.6%) | 172.85-185.79 | -1.1% / -1.3% | +1.9% | 11.6M |
| XLI | 166.97 (08:20 sip) | +0.3% | 166.44 | 2.90 (1.7%) | 156.89-172.47 | +0.8% / +0.4% | +4.9% | 8.8M |
| XLY | 118.30 (08:45 sip) | +0.2% | 118.08 | 2.01 (1.7%) | 112.24-121.54 | +0.7% / +1.2% | +4.1% | 7.5M |
| XLP | 88.37 (08:45 sip) | +0.5% | 87.96 | 1.40 (1.6%) | 86.06-92.81 | -1.7% / -1.0% | +1.1% | 16.9M |
| XLU | 43.21 (08:40 sip) | +0.3% | 43.09 | 0.64 (1.5%) | 41.33-44.54 | +0.3% / +0.8% | +3.7% | 21.7M |
| XLB | 49.06 (08:49 sip) | +0.3% | 48.89 | 0.95 (1.9%) | 46.95-52.53 | -2.3% / -3.5% | +2.7% | 12.2M |
| XLRE | 44.36 (07:40 sip) | +0.3% | 44.24 | 0.58 (1.3%) | 42.10-44.39 | +1.7% / +2.8% | +2.7% | 7.3M |
| XLC | 116.25 (07:55 sip) | +0.0% | 116.23 | 2.38 (2.1%) | 101.08-116.33 | +5.9% / +8.4% | +8.0% | 6.4M |
| KRE | 60.80 (08:30 sip) | +0.3% | 60.61 | 1.39 (2.3%) | 59.42-70.08 | -6.1% / -11.4% | +1.4% | 25.3M |
| XHB | no trade today | - | 94.82 | 2.25 (2.4%) | 94.22-104.44 | -5.1% / -4.8% | -0.8% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 342.32 (08:49 sip) | +0.2% | 341.54 | 6.99 (2.0%) | 323.20-359.50 | -0.9% / -1.1% | +4.2% | 46.2M |
| MSFT | 458.40 (08:49 sip) | -0.1% | 458.91 | 14.84 (3.2%) | 418.67-501.82 | -0.1% / -7.9% | +8.7% | 28.7M |
| NVDA | 134.39 (09:01 iex) | -0.4% | 134.93 | 7.69 (5.7%) | 118.25-159.72 | -2.7% / -20.8% | +13.2% | 285.2M |
| AMZN | 273.35 (09:04 iex) | +0.2% | 272.83 | 6.73 (2.5%) | 235.96-273.02 | +6.1% / +6.2% | +8.8% | 43.1M |
| GOOGL | 290.59 (08:49 sip) | +0.2% | 289.92 | 8.61 (3.0%) | 259.00-301.45 | +3.1% / -1.7% | +10.4% | 36.4M |
| META | 732.04 (08:49 sip) | +0.0% | 732.04 | 25.58 (3.5%) | 567.32-735.88 | +11.2% / +12.8% | +11.3% | 15.0M |
| TSLA | 390.06 (08:49 sip) | -0.5% | 392.16 | 18.10 (4.6%) | 343.60-430.50 | +2.0% / +2.6% | +7.1% | 35.4M |
| AVGO | 384.00 (08:49 sip) | -1.3% | 388.94 | 18.57 (4.8%) | 277.49-403.00 | +14.2% / +15.9% | +11.3% | 35.7M |
| AMD | 468.27 (08:58 iex) | -1.5% | 475.64 | 33.14 (7.0%) | 370.40-515.64 | +6.6% / -2.9% | +14.4% | 28.5M |
| ORCL | 117.06 (08:49 sip) | -0.8% | 118.06 | 6.41 (5.4%) | 92.27-126.00 | +10.5% / +0.4% | +9.0% | 39.0M |
| NFLX | 63.39 (08:49 sip) | +0.3% | 63.20 | 2.00 (3.2%) | 57.02-64.24 | +4.8% / +0.9% | +7.9% | 41.7M |
| CRM | 155.34 (08:49 sip) | +0.4% | 154.69 | 7.70 (5.0%) | 152.72-199.83 | -11.8% / -24.2% | -3.7% | 10.4M |
| JPM | 308.11 (08:49 sip) | +0.2% | 307.50 | 6.90 (2.2%) | 288.09-329.91 | -0.9% / -5.5% | +5.9% | 8.7M |
| GS | 814.07 (08:49 sip) | +0.3% | 811.48 | 20.97 (2.6%) | 768.19-859.20 | +0.1% / -5.0% | +4.9% | 2.3M |
| BAC | 46.66 (08:49 sip) | +0.3% | 46.53 | 1.08 (2.3%) | 43.55-49.02 | -0.3% / -4.4% | +5.2% | 47.4M |
| XOM | 157.31 (08:45 sip) | -0.9% | 158.67 | 3.36 (2.1%) | 145.68-166.03 | +0.7% / -4.5% | +8.2% | 15.1M |
| CVX | 206.28 (08:49 sip) | -1.0% | 208.29 | 4.32 (2.1%) | 190.45-217.83 | +0.8% / -2.6% | +8.8% | 8.4M |
| LLY | 1,327.47 (08:49 sip) | +0.4% | 1,321.72 | 31.71 (2.4%) | 1,285.35-1,451.26 | -3.9% / -2.5% | -1.9% | 3.1M |
| UNH | 345.29 (08:49 sip) | +0.3% | 344.11 | 9.49 (2.8%) | 325.25-370.14 | -1.5% / -8.5% | +1.9% | 6.4M |
| JNJ | 255.91 (08:49 sip) | +0.6% | 254.42 | 5.52 (2.2%) | 249.91-279.88 | -3.4% / -4.4% | -0.5% | 8.1M |
| WMT | 123.64 (08:49 sip) | +0.6% | 122.94 | 2.37 (1.9%) | 118.28-132.93 | -1.9% / -0.8% | +2.1% | 24.4M |
| COST | 1,053.00 (08:35 sip) | +0.5% | 1,047.70 | 20.21 (1.9%) | 997.06-1,118.45 | -1.6% / +1.5% | +3.5% | 2.5M |
| HD | 331.99 (08:49 sip) | +0.5% | 330.44 | 6.62 (2.0%) | 323.23-363.36 | -4.3% / -1.5% | +0.0% | 4.6M |
| CAT | 567.00 (08:49 sip) | -1.3% | 574.32 | 19.55 (3.4%) | 512.51-604.67 | +2.2% / -5.6% | +8.7% | 3.4M |
| BA | 162.00 (08:49 sip) | +0.6% | 161.02 | 4.68 (2.9%) | 147.97-177.80 | -0.8% / -5.5% | +7.2% | 8.0M |
| DAL | 83.54 (08:49 sip) | +1.5% | 82.29 | 2.85 (3.5%) | 78.04-87.09 | +0.0% / -0.2% | +2.4% | 5.6M |
| UAL | 106.80 (08:45 sip) | +1.7% | 105.01 | 4.47 (4.3%) | 98.68-114.00 | -1.3% / -1.2% | -2.8% | 4.0M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| ALB | 84.30 (08:40 sip) | +1.7% | 82.91 | 3.05 (3.7%) | 75.96-86.44 | +2.1% / -5.9% | +8.5% | 2.3M |
| AAL | 12.20 (08:49 sip) | +1.4% | 12.03 | 0.52 (4.3%) | 11.22-13.07 | -2.4% / -4.4% | -3.6% | 56.9M |
| RCL | 312.50 (08:40 sip) | +1.2% | 308.81 | 11.01 (3.6%) | 302.01-345.81 | -4.0% / -0.9% | -0.2% | 2.0M |
| NCLH | 18.61 (08:45 sip) | +1.1% | 18.40 | 0.74 (4.0%) | 16.34-19.65 | +0.3% / +5.4% | +3.7% | 15.5M |
| LUV | 41.92 (08:15 sip) | +1.1% | 41.45 | 1.76 (4.2%) | 40.43-47.49 | -5.7% / -4.8% | -1.7% | 5.1M |
| CCL | 30.86 (08:49 sip) | +1.0% | 30.54 | 1.00 (3.3%) | 27.07-31.77 | +4.6% / +6.8% | +7.9% | 19.7M |
| DHR | 239.50 (08:35 sip) | +1.0% | 237.03 | 5.36 (2.3%) | 219.82-240.01 | +3.4% / +3.3% | +7.0% | 3.2M |
| ZTS | 83.60 (08:49 sip) | +1.0% | 82.76 | 2.60 (3.1%) | 75.50-85.22 | +2.4% / +2.4% | +6.6% | 5.1M |
| TSM | 339.02 (09:01 iex) | -2.3% | 347.09 | 14.17 (4.1%) | 317.30-380.93 | -0.1% / -8.4% | +9.4% | 14.2M |
| DELL | 340.65 (08:49 sip) | -2.3% | 348.72 | 23.38 (6.7%) | 265.00-387.49 | +4.6% / -7.3% | +16.9% | 9.5M |
| MRVL | 157.98 (08:49 sip) | -2.2% | 161.53 | 10.86 (6.7%) | 117.80-176.91 | +5.8% / -8.0% | +8.3% | 27.6M |
| ON | 66.59 (08:49 sip) | -2.2% | 68.06 | 3.68 (5.4%) | 57.48-72.78 | +2.9% / -1.6% | +12.3% | 9.6M |
| INTC | 55.87 (08:49 sip) | -1.8% | 56.87 | 3.49 (6.1%) | 49.16-63.92 | +0.0% / -14.6% | +10.8% | 100.2M |
| STX | 578.00 (08:49 sip) | -1.7% | 588.19 | 40.09 (6.8%) | 431.48-634.00 | +7.6% / +2.5% | +15.3% | 4.0M |
| KLAC | 136.00 (08:49 sip) | -1.7% | 138.40 | 8.73 (6.3%) | 122.39-156.90 | -3.0% / -7.4% | +4.3% | 12.0M |
| MCHP | 65.00 (08:49 sip) | -1.7% | 66.14 | 3.24 (4.9%) | 53.42-66.94 | +8.4% / +0.8% | +16.5% | 16.9M |
