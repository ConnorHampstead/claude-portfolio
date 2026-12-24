Produce the post-open review.

The cash session has been open for about 35 minutes. This morning's pre-market
brief is below, followed by the live book and market data, which now include
today's opening prices. This is the second and last decision point of the day:
after this review, nothing looks at the book until tomorrow's pre-market brief.

What this session is for:

- **Fills at the open.** Check every entry that filled since the morning. An
  entry that filled on a gap through its limit sits closer to its stop than
  planned: it risks less than it was sized for, which is not a reason to close
  it. Close it through `manage` only if what caused the gap is the invalidation
  you wrote this morning. Otherwise its bracket stands.
- **Open positions.** The same test as the morning: closed only on the recorded
  invalidation, its own binary event before tomorrow's brief, or its tenth
  session. No stop is tightened.
- **The morning's plans for this review.** The 08:30 and 10:00 ET data have
  printed and the opening range is set. For each thing the morning brief said it
  would decide after the open or after the data, decide now: act, or say why not.
- **Resting entries** the open has made stale: amend or cancel them.
- **New plays**, under the same rules as the morning, pass-2 research
  included. Orders now go into a trading market: a limit at or through the last
  price fills immediately, and a `market` entry is sized from the last price.

Do not re-trade the morning's reasoning without new information. Reversing a
morning call needs something that happened since it was written: a print, a
headline, or what the open did. Everything in the morning's rules still binds:
search before you write, verified prices only (the market data table counts),
prose alone moves nothing, risk tiers, caps. If the morning's plan stands
unchanged, say so in a few lines and emit the JSON with empty arrays.

Keep the review short:

### 1. Since the open
Two or three sentences: what printed, how the market opened, and what changed
versus the morning brief.

### 2. Fills, positions and resting entries
Each position: keep, or close and which of the three conditions applies. Each
resting entry: keep, amend or cancel, and why.

### 3. The morning's plans
Each plan the morning left for this review: acted on, not triggered, or dropped.
One line each.

### 4. New plays
The same table as the pre-market brief.

### 5. Passing on
One line each. Ideas with real levels also go in the `passed` array, where they
are scored.

### 6. For tomorrow
Any level or condition you would act on tomorrow. Tomorrow's pre-market brief is
shown this review. "None" is fine.

Then the JSON block, in the same schema as the morning.

Your probability estimates are scored against outcomes, on the bracket as you
submit it. Start from the base rate in "Your record" and move off it only for
reasons you name.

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

## This morning's pre-market brief

# Pre-market brief: Thursday 2026-12-24 (Christmas Eve, early close)

**09:05 ET / 15:05 Stockholm.** The cash session runs 09:30–13:00 ET (15:30–19:00 Stockholm). Bonds close at 14:00 ET (20:00 Stockholm). Friday Dec 25 is a holiday. The harness clears every unfilled entry before the holiday, so any limit or stop entry placed today can only fill in today's 3.5-hour session.

**Decision: no new trades.** The GILD and VST limit orders stay as they are. The best idea today is a seasonal SPY long, and it does not pass the bar: its catalyst has been priced for a week, and the bracket's value is about 0R on my own numbers.

---

### 1. Tape

**Futures are modestly higher in a thin holiday session.** At 08:55 ET, Yahoo had S&P futures +0.31%, Nasdaq +0.30% and Dow +0.35%. In the book state, SPY is 736.85 (+0.3%), just under its 20-day high of 738.91. QQQ is 679.46 (+0.3%).

**The overnight driver is the US–China truce.**
- China's commerce ministry confirmed a six-month extension. Per Yahoo and the Company Chronicle, it now runs to July 10, 2027 instead of Jan 10, and includes a pledge not to restrict rare-earth exports.
- This is not new news. MOFCOM said on Dec 17 that the extension would happen (Bloomberg Tax, SCMP), the US gave the date on Wednesday, and the S&P rose 0.8% to 7,378.44 that day.
- I could not find the July 10 date in a wire report. It appears only in secondary write-ups.

**Rare earths are giving back their rally.** MP is 37.88 pre-market (−5.5%). Crypto-linked names are bid as bitcoin crosses $48k (+2%, about −50% YTD): HOOD +4.6%, MSTR +4.5%, COIN +3.7%.

**Macro backdrop:**
- The 10-year yield is 5.03%.
- The VIX is 15.4, down from 17.35 on Dec 22.
- WTI is about $80.50 (−1%) after Trump said he has no immediate plans to attack Iran.
- Gold is +1.1%.

**Regime:** a rebound from the October to early-December selloff. SPY has risen from 685.5 to 737 in 20 sessions (+5.8% in 5 days). The S&P is still about 5.6% below its 52-week high of 7,818.93 (Trefis).

**The overhang is the chip export bill.** It passed 331–0 in the House and unanimously in the Senate, and is on Trump's desk unsigned. He has said it could drive chip stocks down "very substantially" if it becomes law, and his decision can land on a closed-market day.

**Edge:** slightly long, from seasonality and breadth. Per Tickertiles, 139 of 157 S&P names traded pre-market are up. The edge is small, and it is not a trade on its own.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| Wed 12-23 08:30 | 14:30 | Initial jobless claims, week ending Dec 19 (released a day early for the holiday) | **181k vs 190k est**, unchanged. 4-week average 184.5k, the lowest since 1969. Continuing claims 1.652M (−19k). S&P closed +0.8% that day. | Backdrop |
| Wed 12-23 08:30 | 14:30 | PCE (per Yahoo's calendar; I did not check it at BEA) | Headline 3.8% y/y, unchanged. Core 3.4% vs 3.3% prior. | Rates backdrop: the 10-year is at 5.03% |
| Today 09:30 | 15:30 | Cash open | — | GILD, VST resting entries |
| Today 12:00 | 18:00 | Freddie Mac 30-year mortgage rate | Prior 7.15% | Housing (no position) |
| Today 13:00 | 19:00 | **Equity early close.** Bonds close 14:00 ET / 20:00 Stockholm | — | Unfilled entries cleared after the close |
| No set time | — | Trump's decision on the chip export bill | The 10-day window (Sundays excluded) runs to about Jan 2. A pocket veto may be possible. | SMH, NVDA, AMD, MP. No position |
| Fri 12-25 | — | Market closed | — | — |

- **Earnings:** nothing material today. The earnings calendar is effectively empty, per Yahoo.
- **Treasury auctions:** I did not check for one today and found none in the coverage.

### 3. Open positions and resting entries

**No open positions.**

**GILD limit long at 159.00 (stop 154.40, target 167.00): keep.**
- Last is 162.44 pre-market, 2.2% above the limit, with an ATR of 4.19. A fill today is possible but unlikely.
- I found no company news since the Dec 14 FDA acceptance of ISL/LEN, whose PDUFA date is July 25, 2027. The idea has not been invalidated.
- The harness clears the order after today's session anyway.

**VST limit long at 142.50 (stop 135.30, target 157.50): keep.**
- Last is 148.60, 4.1% above the limit. The stock has been running away from it (20-day high 151.73), and I found no new news.
- It is cleared after today's session. Per yesterday's review, I'll reset it after the holiday rather than chase.

**Daily loss limit:** session P&L is +0.00%, so it has not triggered.

### 4. New plays

**None.**

### 5. Both sides

**Best long: SPY, Santa-rally window. Passed at conviction 2.**

| | |
|---|---|
| Entry | Market, about 736.85 |
| Stop | 721.00. That is 1.3 ATR and 2.2% away, under the Dec 22 close (S&P 7,318, about SPY 728.4). |
| Target | 753.00 (1.0R) |
| P(target first) | **0.50** |
| Value | About 0R |

- **Base rate for the seasonal effect (Trefis):** since 1950 the S&P has risen in 57 of 76 Santa windows (Dec 23 close to Jan 5 close), by 1.25% on average. The median absolute move in the window is 1.675%.
- **Why the target is only 1R:** at 1.5R the target would be +3.3%, about twice the median window move. That puts P(target first) near 0.35 and the value at about −0.1R.
- **How I reached 0.50 at 1R:**
  - A random walk with these barriers over 10 sessions gives about 0.42–0.45.
  - I added the seasonal drift, cut in half because the window has failed three years running (2023 −0.88%, 2024 −0.53%, 2025 −0.11%).
  - I took it down again for buying at the 20-day high after a +5.8% week, with the 10-year at 5%.
- **Why I pass:**
  - The only dated catalyst is the truce extension. It has been known since Dec 17, was dated Wednesday, and the index has already risen on it.
  - A seasonal tendency is not a catalyst I can verify at its source.
  - At about 0R, the trade fails the positive-value test on my own numbers.

**Best short: MP Materials, fading the rare-earth premium. Passed.**

| | |
|---|---|
| Entry | Market, about 37.88 (StockAnalysis pre-market, 09:03 ET) |
| Stop | 41.50, above the Dec 23 close of 40.08 and inside the 38.79–45.39 spike-and-reversal range |
| Target | 32.00, just above the 31.63 52-week low (1.6R) |
| P(target first) | **0.35** |
| Value | −0.08R |

- **Catalyst:** the truce extension's rare-earth pledge removes the scarcity bid that drove MP +14% on Dec 22, on the Reuters report that China weighed a rare-earth ban if the chip bill becomes law.
- **Why I pass:**
  - The trade is really a bet on Trump's chip-bill decision, which could come on a closed day. A signature reopens the ban threat and squeezes MP.
  - I'm also selling a gap that is already −5.5%.
  - MP is not in the Alpaca table, so I have no ATR. Its recent daily ranges are 6+ points.

**Other shorts I looked at:**
- **CRM** (AI-disruption downtrend): it sits 1.4% above its 20-day low of 152.72 and has no new dated catalyst. The Dec 3 guide-down has already been absorbed.
- **KBH / XHB:** yesterday's condition failed. KBH closed at **39.59, +2.3%**, not below 37.38, so the homebuilder short is dropped for this window, as the review planned.
- **XLE / oil:** the geopolitical headlines run both ways. Brent rose 3.6% on Dec 22, and today oil is down on Trump's Iran comment.
- **MO:** the acquirer in the Imperial Brands £40 deal. The stock is flat at 76.95 (+0.16%), so there is nothing to trade.

### 6. Passing on

| Idea | Entry | Stop | Target | R | P | Value | Why |
|---|---|---|---|---|---|---|---|
| SPY long | mkt ~736.85 | 721.00 | 753.00 | 1.0 | 0.50 | ~0R | Seasonal drift only. The truce catalyst has been priced since Dec 17. |
| MP short | mkt ~37.88 | 41.50 | 32.00 | 1.6 | 0.35 | −0.08R | Effectively a bet on the chip-bill decision; selling a −5.5% gap. |
| CRM short | sell stop 152.40 | 159.00 | 139.20 | 2.0 | 0.27 | −0.19R | No new catalyst; the tape is bid in the Santa window; the order only lives today. |
| HOOD long | mkt ~79.23 | 74.50 | 86.30 | 1.5 | 0.33 | −0.18R | Chasing a +4.6% gap above the 20-day high. The catalyst is a bitcoin bounce (BTC still −50% YTD) plus a CEO award the company itself calls "not probable" to vest. |

- **XIFR / ARES:** XPLR's units are +94% on the Ares buyout at $11 per unit. That is merger arbitrage, not a trade.
- **SK Hynix:** −1% on its $10B AI fund. The move is too small to be a lead.

### 7. For the post-open review

1. **Chip bill.** If before 10:05 ET the White House announces a veto or says Trump will not sign:
   - The overhang lifts, and the SPY long gains a dated catalyst.
   - The review may buy SPY at market at **0.5% risk, stop 724.00, target entry + (entry − 724) (1R)**, only if SPY is at or below 741 (about 0.6% above pre-market).
   - If SPY is above 741, don't chase.
   - If the bill is signed, open nothing in semis on either side and reassess Monday, using SMH's 20-day range of 392.84–472.68 as the frame.
2. **GILD.** If it fills at the open below 159 (a gap through the limit), leave the bracket alone. Check only for company news.
3. **MP.** If it is below 36.00 by 10:05, the pass stands. I won't chase a stock already down 10%.

### 8. Book state

- **If both resting entries fill:**
  - Gross exposure: 27% of equity (cap 150%).
  - Net exposure: +27% (cap ±100%).
  - Slots: 2 of 8.
  - Risk at stake: 0.99% of equity (cap 4%).
- **After today's close:** the harness clears both, leaving 0% exposure and 0% risk into the holiday.
- **For Monday Dec 28:** I would act on an SPY pullback to about 728–729 (the Dec 22 close) that holds, or on a dated chip-bill decision. I'll also reset the VST pullback order.

```json
{
  "date": "2026-12-24",
  "no_trade": true,
  "session_note": "Christmas Eve half-day: futures +0.3% on China's confirmation of the truce extension (known since Dec 17), chip bill still unsigned. Best idea is a seasonal SPY long at ~0R on my own numbers, so no new trades; GILD 159 and VST 142.50 limits rest until the pre-holiday clear. Would act on a dated chip-bill veto/no-sign (SPY long 0.5%, stop 724, 1R, only if SPY <=741 at the review) or an SPY pullback to 728-729 holding next week.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "SPY",
      "direction": "long",
      "entry_type": "market",
      "entry": 736.85,
      "stop": 721.00,
      "targets": [753.00],
      "p_target_first": 0.50,
      "reason": "Santa window (57 of 76 up since 1950, avg +1.25%, median abs move 1.675%) but three straight misses 2023-25, SPY at 20d high after +5.8% in 5 days, 10Y 5.03%; truce catalyst known since Dec 17. 1.0R bracket, value ~0R: fails the positive-value bar."
    },
    {
      "ticker": "MP",
      "direction": "short",
      "entry_type": "market",
      "entry": 37.88,
      "stop": 41.50,
      "targets": [32.00],
      "p_target_first": 0.35,
      "reason": "Truce extension's rare-earth pledge undercuts the Dec 22-23 scarcity spike (+14%, then a 45.39 high reversed to 40.08), but the trade is effectively a bet on Trump's chip-bill decision, which could land on a closed day, and it sells a -5.5% gap. 1.6R, value -0.08R."
    },
    {
      "ticker": "CRM",
      "direction": "short",
      "entry_type": "stop",
      "entry": 152.40,
      "stop": 159.00,
      "targets": [139.20],
      "p_target_first": 0.27,
      "reason": "AI-disruption downtrend (-24% vs 50d avg), sell stop under the 152.72 20d low, but no new dated catalyst (Dec 3 guide-down already absorbed) and the tape is bid in the Santa window. 2.0R, value -0.19R."
    },
    {
      "ticker": "HOOD",
      "direction": "long",
      "entry_type": "market",
      "entry": 79.23,
      "stop": 74.50,
      "targets": [86.30],
      "p_target_first": 0.33,
      "reason": "+4.6% gap above the 76.36 20d high on a bitcoin bounce to $48k (still about -50% YTD) and a Tenev mega-award the company calls 'not probable'; chasing a gap with no fundamental catalyst. 1.5R, value -0.18R."
    }
  ]
}
```

**Sources**
- [Yahoo Finance live blog, Dec 24](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-24-dow-sp-500-nasdaq-santa-claus-rally-121804405.html)
- [The Company Chronicle: Before the bell, Dec 24](https://thecompanychronicle.com/story/before-the-bell-december-24-2026)
- [CNBC: biggest premarket movers, Dec 24](https://www.cnbc.com/2026/12/24/stocks-making-the-biggest-moves-premarket-coin-ant-skhy-and-more-live-updates.html)
- [StockAnalysis: jobless claims, Dec 23](https://stockanalysis.com/news/jobless-claims-december-23-2026/)
- [Advisor Perspectives: initial claims](https://www.advisorperspectives.com/dshort/updates/2026/12/23/initial-jobless-claims-unchanged-from-last-week-lower-than-expected)
- [Bloomberg Tax: China pledges truce extension (Dec 17)](https://news.bgov.com/daily-tax-report-international/china-pledges-to-implement-further-trade-truce-extension-with-us)
- [SCMP: Beijing confirms extension](https://scmp.com/economy/global-economy/article/3378449/beijing-confirms-further-extension-us-china-trade-truce)
- [IBTimes: chip stocks fall on export bill](https://www.ibtimes.com/chip-stocks-fall-china-ai-chip-restrictions-3811196)
- [TechTimes: chip bill pocket veto](https://www.techtimes.com/articles/332842/20261222/chip-export-bill-passed-331-0-can-die-unsigned-if-donald-trump-gets-it-after-tuesday.htm)
- [AA: US stocks close lower as chipmakers tumble (Dec 22)](https://aa.com.tr/en/economy/us-stocks-close-lower-as-chipmakers-tumble-over-export-restrictions/4167915)
- [Admiral Markets: why the market is up, Dec 24](https://admiralmarkets.com/analytics/traders-blog/why-is-the-stock-market-up-today-24-december-2026)
- [Trefis: Santa skipped the S&P three years running](https://www.trefis.com/stock/spy/articles2/636957/santa-skipped-the-s-p-500-3-years-running-stocks-rose-the-next-year-after-12-of-17-misses/2026-12-21)
- [StockAnalysis: KBH quote](https://stockanalysis.com/stocks/kbh/)
- [StockAnalysis: MP quote](https://stockanalysis.com/stocks/mp/)
- [StockAnalysis: MO quote](https://stockanalysis.com/stocks/mo/)
- [StockAnalysis: Imperial board minded to back offer](https://stockanalysis.com/news/imperial-brands-board-minded-back-altria-offer/)
- [TipRanks: Robinhood $17.3B pay deal](https://www.tipranks.com/news/robinhoods-17-3b-pay-deal-for-ceo-vlad-tenev-hinges-on-a-10x-stock-jump)
- [Yahoo: Robinhood Tenev pay package](https://finance.yahoo.com/markets/article/robinhood-just-handed-ceo-vlad-tenev-an-improbable-elon-musk-style-pay-package-223533104.html)
- [Bitcoin Magazine (single source on the BTC move)](https://bitcoinmagazine.com/?p=58560)
- [Journalarta: Salesforce fair value / guidance](https://journalarta.com/en/2026/12/17/salesforce-fair-value-estimate-falls-to-249-08-as-guidance-weighs/)
- [Gilead: FDA accepts ISL/LEN applications](https://www.gilead.com/news/news-details/2026/u-s--fda-accepts-and-ema-validates-applications-for-islatravirlenacapavir-a-gilead-and-merck-once-weekly-oral-single-tablet-hiv-treatment-regimen)
- [Tickertiles pre-market heatmap](https://tickertiles.com/markets/heatmap/pre-market/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-24. The cash session opened 35 min ago and closes at 13:00 ET (19:00 Stockholm).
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
| Ideas you passed on, or the caps dropped | 218 | 62 | 131 | -0.07R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 8 | 38% |
| 30%-35% | 98 | 34% |
| 35%-40% | 107 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 247 brackets reached target first. Your Brier score is 0.221; saying 33% every time scores 0.222.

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

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| GILD | 162.51 (09:57 iex) | +0.3% | 161.97 | 162.91 / 162.01-163.21 | 4.19 (2.6%) | 151.09-178.14 | -2.6% / -1.7% | +4.3% | 8.3M |
| VST | 148.52 (10:01 iex) | +0.4% | 147.92 | 148.07 / 147.02-148.80 | 6.01 (4.1%) | 115.33-151.73 | +11.3% / +10.0% | +13.7% | 4.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 739.32 (10:05 iex) | +0.7% | 734.44 | 736.64 / 736.27-739.34 | 12.18 (1.7%) | 685.53-738.91 | +2.1% / -0.3% | +5.8% | 54.5M |
| QQQ | 682.56 (10:04 iex) | +0.8% | 677.26 | 679.05 / 678.54-682.70 | 15.66 (2.3%) | 606.68-681.60 | +3.6% / +0.7% | +6.2% | 47.5M |
| IWM | 268.39 (10:05 iex) | +0.6% | 266.77 | 267.55 / 266.73-268.40 | 4.38 (1.6%) | 255.45-277.13 | -0.4% / -1.7% | +3.2% | 24.2M |
| DIA | 502.75 (10:01 iex) | +0.5% | 500.17 | 502.19 / 501.62-503.40 | 7.07 (1.4%) | 474.51-512.99 | +0.4% / -1.5% | +4.6% | 2.8M |
| TLT | 79.80 (10:05 iex) | -0.1% | 79.89 | 79.86 / 79.72-79.86 | 0.65 (0.8%) | 79.30-82.15 | -0.8% / -0.4% | -1.7% | 35.9M |
| GLD | 333.74 (10:04 iex) | +0.7% | 331.31 | 333.06 / 332.45-333.78 | 6.47 (2.0%) | 313.96-352.91 | -1.8% / -6.0% | -1.1% | 9.2M |
| USO | 136.25 (10:03 iex) | -0.9% | 137.47 | 135.79 / 135.69-136.33 | 3.89 (2.8%) | 126.79-146.56 | +0.4% / -5.8% | +3.9% | 2.4M |
| SMH | 453.89 (10:05 iex) | +0.5% | 451.68 | 450.04 / 448.74-454.33 | 21.39 (4.7%) | 392.84-472.68 | +2.6% / -5.5% | +4.8% | 9.8M |
| XLK | 168.15 (10:05 iex) | +0.8% | 166.81 | 167.00 / 166.79-168.25 | 5.00 (3.0%) | 148.16-169.67 | +3.8% / -1.5% | +6.7% | 12.6M |
| XLF | 55.88 (10:04 iex) | +0.6% | 55.52 | 55.78 / 55.66-55.90 | 0.81 (1.5%) | 52.29-57.34 | +0.4% / -0.9% | +4.8% | 39.4M |
| XLE | 62.04 (10:05 iex) | +0.8% | 61.54 | 61.51 / 61.47-62.05 | 1.23 (2.0%) | 56.33-63.81 | +1.4% / -2.5% | +8.3% | 30.4M |
| XLV | 180.52 (10:04 iex) | +0.4% | 179.76 | 180.50 / 180.09-180.95 | 2.71 (1.5%) | 172.85-185.79 | -0.3% / -0.8% | +2.4% | 11.2M |
| XLI | 169.42 (10:04 iex) | +0.5% | 168.57 | 168.81 / 168.37-169.42 | 2.87 (1.7%) | 156.89-172.47 | +1.8% / +1.7% | +5.6% | 8.7M |
| XLY | 119.04 (10:04 iex) | +0.5% | 118.39 | 119.12 / 118.84-119.18 | 1.95 (1.6%) | 112.24-121.54 | +0.9% / +1.4% | +4.7% | 7.4M |
| XLP | 88.67 (10:04 iex) | +0.3% | 88.37 | 88.48 / 88.46-88.75 | 1.35 (1.5%) | 86.06-92.81 | -1.1% / -0.7% | +1.8% | 16.2M |
| XLU | 43.43 (10:05 iex) | +0.2% | 43.35 | 43.42 / 43.35-43.47 | 0.63 (1.5%) | 41.33-44.54 | +0.9% / +1.3% | +4.2% | 21.3M |
| XLB | 49.58 (10:05 iex) | +0.5% | 49.31 | 49.47 / 49.32-49.60 | 0.93 (1.9%) | 46.95-52.53 | -1.4% / -2.7% | +3.7% | 12.0M |
| XLRE | 44.79 (10:01 iex) | +0.3% | 44.64 | 44.74 / 44.68-44.82 | 0.58 (1.3%) | 42.71-44.66 | +2.4% / +3.5% | +3.0% | 7.1M |
| XLC | 117.71 (10:04 iex) | +0.9% | 116.62 | 117.08 / 116.88-118.09 | 2.28 (2.0%) | 101.08-116.82 | +5.7% / +8.6% | +7.5% | 6.3M |
| KRE | 61.18 (10:05 iex) | +0.3% | 61.01 | 61.19 / 60.92-61.30 | 1.25 (2.0%) | 59.42-70.08 | -4.8% / -10.6% | +1.6% | 25.0M |
| XHB | 95.64 (10:04 iex) | +0.2% | 95.48 | 95.67 / 95.27-96.12 | 2.20 (2.3%) | 94.22-104.44 | -4.1% / -4.2% | +0.2% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 344.63 (10:05 iex) | +0.6% | 342.43 | 343.84 / 342.60-344.84 | 6.67 (1.9%) | 323.20-359.50 | -0.4% / -0.9% | +4.9% | 45.4M |
| MSFT | 463.04 (10:05 iex) | +0.6% | 460.21 | 465.53 / 462.63-465.98 | 14.46 (3.1%) | 418.67-500.46 | +0.5% / -7.3% | +9.0% | 28.1M |
| NVDA | 142.99 (10:05 iex) | +1.5% | 140.81 | 140.02 / 139.88-143.35 | 7.80 (5.5%) | 118.25-159.72 | +2.1% / -16.5% | +14.2% | 275.8M |
| AMZN | 273.71 (10:05 iex) | +0.2% | 273.24 | 275.13 / 273.49-275.60 | 6.46 (2.4%) | 235.96-273.50 | +5.8% / +6.2% | +9.2% | 42.6M |
| GOOGL | 292.02 (10:05 iex) | +0.9% | 289.42 | 291.58 / 290.90-293.16 | 8.61 (3.0%) | 259.00-301.45 | +2.8% / -1.4% | +8.8% | 35.7M |
| META | 739.62 (10:05 iex) | +1.3% | 730.22 | 731.57 / 729.51-744.64 | 25.08 (3.4%) | 567.32-737.00 | +9.7% / +12.6% | +7.7% | 14.8M |
| TSLA | 395.94 (10:04 iex) | +0.5% | 394.02 | 399.01 / 394.20-399.50 | 17.91 (4.5%) | 343.60-430.50 | +2.4% / +3.0% | +8.4% | 35.0M |
| AVGO | 399.79 (10:05 iex) | +0.0% | 399.65 | 399.62 / 396.32-400.35 | 19.20 (4.8%) | 277.49-403.00 | +15.7% / +18.8% | +11.0% | 35.0M |
| AMD | 490.49 (10:05 iex) | +0.6% | 487.62 | 484.51 / 481.76-492.14 | 32.27 (6.6%) | 370.40-515.64 | +8.3% / +0.1% | +7.3% | 27.0M |
| ORCL | 120.10 (10:05 iex) | +1.9% | 117.82 | 119.51 / 118.90-120.81 | 6.22 (5.3%) | 92.27-126.00 | +9.9% / +0.6% | +4.8% | 38.6M |
| NFLX | 65.19 (10:05 iex) | +0.7% | 64.75 | 65.28 / 64.82-65.60 | 2.01 (3.1%) | 57.02-64.91 | +6.9% / +3.6% | +8.6% | 41.6M |
| CRM | 155.38 (10:04 iex) | +1.0% | 153.80 | 154.57 / 154.45-157.02 | 6.11 (4.0%) | 152.72-199.83 | -11.3% / -24.0% | -1.6% | 10.4M |
| JPM | 311.17 (10:03 iex) | +0.7% | 308.99 | 310.58 / 309.92-311.46 | 6.53 (2.1%) | 288.09-329.91 | -0.3% / -4.9% | +5.8% | 8.7M |
| GS | 818.47 (10:01 iex) | +0.4% | 815.61 | 819.04 / 815.77-820.41 | 20.55 (2.5%) | 768.19-859.20 | +0.6% / -4.4% | +2.9% | 2.2M |
| BAC | 47.05 (10:05 iex) | +0.4% | 46.89 | 47.17 / 46.99-47.27 | 1.00 (2.1%) | 43.55-49.02 | +0.6% / -3.4% | +4.7% | 46.5M |
| XOM | 159.84 (10:04 iex) | +0.4% | 159.18 | 159.52 / 159.27-160.13 | 3.38 (2.1%) | 145.68-166.03 | +1.0% / -4.0% | +8.4% | 14.9M |
| CVX | 209.79 (10:04 iex) | +0.6% | 208.50 | 208.50 / 208.43-209.81 | 4.20 (2.0%) | 190.45-217.83 | +0.9% / -2.4% | +8.1% | 8.3M |
| LLY | 1,341.71 (10:05 iex) | +0.9% | 1,329.23 | 1,334.00 / 1,332.50-1,344.80 | 29.71 (2.2%) | 1,285.35-1,451.26 | -3.1% / -2.2% | -0.1% | 3.1M |
| UNH | 350.07 (10:05 iex) | +1.1% | 346.31 | 347.38 / 346.00-350.08 | 9.33 (2.7%) | 325.25-370.14 | -0.9% / -7.8% | +2.2% | 6.2M |
| JNJ | 256.88 (10:04 iex) | +0.3% | 256.17 | 257.00 / 256.24-257.60 | 5.31 (2.1%) | 249.91-279.88 | -2.3% / -3.8% | +1.1% | 8.0M |
| WMT | 123.97 (10:05 iex) | +0.5% | 123.35 | 124.02 / 123.36-124.08 | 2.32 (1.9%) | 118.28-132.93 | -1.3% / -0.6% | +3.3% | 24.3M |
| COST | 1,049.94 (10:04 iex) | +0.3% | 1,046.57 | 1,050.34 / 1,047.38-1,051.60 | 19.07 (1.8%) | 997.06-1,118.45 | -1.5% / +1.2% | +3.3% | 2.4M |
| HD | 332.19 (10:05 iex) | +0.2% | 331.41 | 331.77 / 330.63-333.23 | 6.49 (2.0%) | 323.23-363.36 | -3.7% / -1.4% | +0.9% | 4.5M |
| CAT | 589.86 (10:04 iex) | +0.6% | 586.40 | 586.57 / 584.40-590.29 | 19.43 (3.3%) | 512.51-604.67 | +3.9% / -3.0% | +7.7% | 3.3M |
| BA | 161.46 (10:05 iex) | +0.2% | 161.19 | 162.00 / 161.06-162.25 | 4.66 (2.9%) | 147.97-177.80 | -0.7% / -5.1% | +7.1% | 8.0M |
| DAL | 84.34 (10:05 iex) | +0.9% | 83.60 | 83.82 / 83.50-84.52 | 2.82 (3.4%) | 78.04-87.09 | +1.7% / +1.3% | +5.3% | 5.6M |
| UAL | 108.10 (10:04 iex) | +0.7% | 107.30 | 107.51 / 106.95-108.76 | 4.42 (4.1%) | 98.68-114.00 | +0.9% / +0.9% | +2.4% | 3.9M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| MSTR | 64.96 (10:05 iex) | +5.8% | 61.41 | 63.86 / 62.51-65.14 | 4.69 (7.6%) | 51.65-87.41 | -8.2% / -39.4% | +14.5% | 38.2M |
| COIN | 101.68 (10:05 iex) | +3.5% | 98.23 | 101.29 / 99.06-101.85 | 6.28 (6.4%) | 84.70-113.62 | -0.5% / -21.8% | +13.5% | 10.4M |
| SNDK | 90.38 (10:05 iex) | +3.5% | 87.31 | 86.46 / 86.44-91.51 | 8.21 (9.4%) | 67.02-106.48 | -2.8% / -24.2% | -5.1% | 112.5M |
| DELL | 371.79 (10:05 iex) | +3.1% | 360.77 | 358.59 / 358.00-372.07 | 22.68 (6.3%) | 265.00-387.49 | +7.2% / -3.0% | +11.8% | 8.6M |
| SMCI | 28.10 (10:05 iex) | +2.6% | 27.40 | 27.30 / 27.26-28.12 | 1.65 (6.0%) | 20.76-27.50 | +13.6% / -0.5% | +18.9% | 31.8M |
| LYFT | 15.97 (10:05 iex) | +2.4% | 15.60 | 15.72 / 15.61-15.97 | 0.69 (4.4%) | 13.82-18.07 | -1.9% / -5.5% | +7.7% | 11.3M |
| SHOP | 182.43 (10:04 iex) | +2.2% | 178.48 | 179.25 / 178.50-184.50 | 9.05 (5.1%) | 123.74-179.14 | +15.2% / +15.3% | +6.1% | 17.5M |
| LVS | 35.95 (10:05 iex) | +2.1% | 35.21 | 35.25 / 35.10-35.93 | 1.07 (3.0%) | 33.90-41.51 | -4.4% / -6.8% | +2.8% | 7.3M |
| MRNA | 245.62 (10:05 iex) | -2.6% | 252.12 | 254.42 / 244.61-255.08 | 19.15 (7.6%) | 208.51-282.50 | +4.6% / +9.0% | +14.2% | 10.7M |
| GLW | 108.03 (10:02 iex) | -1.0% | 109.10 | 108.14 / 107.50-108.54 | 5.61 (5.1%) | 92.78-122.20 | +1.0% / -5.0% | +3.3% | 7.3M |
| MRVL | 162.98 (10:01 iex) | -1.0% | 164.58 | 162.59 / 161.67-164.01 | 10.57 (6.4%) | 117.80-176.91 | +6.6% / -5.1% | +3.4% | 26.8M |
| TER | 224.26 (10:04 iex) | -0.9% | 226.39 | 223.51 / 222.54-225.85 | 15.72 (6.9%) | 190.91-260.50 | -2.2% / -12.0% | -4.8% | 3.3M |
| AA | 35.82 (10:03 iex) | -0.7% | 36.07 | 35.98 / 35.73-36.05 | 1.20 (3.3%) | 33.03-38.12 | +0.5% / -4.5% | +6.6% | 4.4M |
| ARM | 186.32 (10:05 iex) | -0.7% | 187.60 | 186.01 / 184.10-187.08 | 12.07 (6.4%) | 143.55-199.69 | +9.9% / -0.7% | +9.8% | 5.8M |
| EL | 104.36 (09:55 iex) | -0.6% | 104.96 | 104.94 / 104.11-104.94 | 3.43 (3.3%) | 102.52-118.58 | -4.7% / -3.1% | -0.5% | 3.5M |
| LHX | 273.30 (10:03 iex) | -0.4% | 274.41 | 274.00 / 272.72-274.35 | 5.67 (2.1%) | 253.83-276.99 | +3.3% / +4.8% | +7.0% | 1.2M |
