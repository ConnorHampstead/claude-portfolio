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

# Pre-market brief: Wednesday 2026-12-23, 09:05 ET (15:05 Stockholm, ET+6 today)

**Summary:** no new trades today. The two resting limits, GILD at 159.00 and VST at 142.50, stay as they are, and nothing needs managing.
- **Best short:** KB Home (KBH) after a badly weak quarter, but it is already at its 52-week low and the expected value (EV) on my numbers is negative.
- **Best long:** SMH, as a bet that Trump doesn't sign the chip bill. My view of his decision is no better than a coin flip, so it is also negative.
- Each idea I passed on has levels in `passed` so it gets scored.

### 1. Tape

**Futures are flat after the 08:30 data.**
- At 09:03 ET, CNBC had S&P futures flat, Nasdaq-100 −0.2% and the Dow +0.17%.
- Tuesday's close: S&P −0.4%, Nasdaq-100 −1.3%, Philadelphia semiconductor index −4.6%. The equal-weight S&P was only −0.1%, so the selling was narrow.

**The tape is driven by three things:**
- **Rates:** core PCE (the Fed's preferred inflation gauge) is at a 3-year high of 3.4% year on year, a January hike is about 82–85% priced in, and the 10-year yield is around 5.02%.
- **The chip export bill** sitting on Trump's desk. He told the WSJ it would "likely cause a large-scale trade war, and worse" and that "the chip market is crashing!". Asked whether he will sign it, he said "we'll see".
- **China's response:** Reuters reports Beijing is weighing broader rare earth curbs, possibly an outright ban, in reply to the bill. The trade truce runs out on Jan 10.

**Oil and the market regime.**
- Oil fell about 3%: WTI is near $81.5 and Brent near $90.6. The drivers were Trump saying he has no immediate plan to act on Iran, and a surprise API crude inventory build of 2.5M barrels.
- That is despite Iran's navy reporting six tankers hitting mines near Hormuz.
- The regime is rotation and chop in thin holiday trading. The Santa-rally window starts tomorrow, the S&P is +6.2% over five days, and the selling is concentrated in chips and AI hardware.
- **Edge:** slightly long in the broad tape (seasonality, breadth), and short only in chips, depending on how the bill goes. Neither is strong enough to trade on its own.

### 2. Calendar

| Time ET | Stockholm | Release / event | Actual vs consensus; reaction | Touches |
|---|---|---|---|---|
| 07:00 | 13:00 | MBA mortgage applications | **−6.0% w/w** (prior −0.9%); 30-year rate **7.30%** | Homebuilders (KBH, XHB passes) |
| 08:30 | 14:30 | Initial jobless claims | **181k** vs ~188–190k, unchanged; continuing claims 1.652M. Some outlets say cyberattacks hit state systems in 17 states, so read with care | Rates |
| 08:30 | 14:30 | Nov PCE | Headline **+0.1% m/m, 3.8% y/y**, vs 3.7% expected per Yahoo and CNBC. Core **+0.2% m/m, 3.4% y/y** vs 3.3% expected. CNBC printed core m/m as 0.3%, but BEA-sourced reports say 0.2%. Income +0.3%, real spending +0.3%. 10-year moved from 5.024% to about 5.028%, so barely reacted | All; January hike odds |
| 08:30 | 14:30 | Q3 GDP, third estimate | **4.3%**, as expected | none |
| 08:30 | 14:30 | Nov durable goods | **−1.6%** vs −0.7%. Ex-transportation −0.2%, core capital-goods orders **−1.5%** | Industrials |
| 10:00 | 16:00 | Nov new home sales | Consensus **650k** (prior 701k) | KBH/XHB, section 7 |
| 10:30 | 16:30 | EIA crude inventories | API showed +2.5M | Oil, airlines (DAL pass) |
| 11:30 / 13:00 | 17:30 / 19:00 | $28B 2-year FRN reopening, $24B 5-year TIPS reopening | — | Rates |
| no time | — | Trump decision on the chip export bill | Unresolved | SMH/LRCX passes, VST (AI-infrastructure sympathy) |
| Thu 12-24 | — | Early close at **13:00 ET (19:00 Stockholm)**; closed Fri 12-25 | — | Resting entries get cleared before the holiday |

**Earnings:** KB Home reported after Tuesday's close. Nothing of note reports today.

### 3. Open positions and resting entries

There are no open positions.

- **GILD limit long at 159.00 (stop 154.40, target 167.00): keep.**
  - Last price 162.25 (+0.5%), so the limit is 0.76 ATR (average true range) below the market.
  - The invalidation has not happened: today's search found nothing on a launch delay, a REMS restriction, a safety communication or a fresh downgrade.
  - The 162 "don't chase" line from the last review still applies.
- **VST limit long at 142.50 (stop 135.30, target 157.50): keep.**
  - Last price 147.65 (−0.4%).
  - The only Vistra item is its Dec 21 announcement that the Cogentrix acquisition has closed. That was planned, not negative, and the invalidation has not happened.
- **Both entries will be cleared before the Dec 25 holiday.** I am not amending them, because the levels still describe the trades I want.

### 4. New plays

None. No idea cleared my bar: a catalyst verified at its source, conviction of at least 3, and positive EV at a realistic probability.

My record makes the bar concrete:
- 34% of 244 brackets reached target first.
- My stated probabilities scored no better than quoting that 34% every time (Brier 0.223 either way).
- At the base rate, a trade needs about 2R to be worth taking. Every candidate below either falls short of 2R at a sensible stop, or needs a probability I can't justify.

### 5. Both sides

**Best short: KBH at market ~37.75, stop 40.30, target 32.60 (2.0R). P = 0.26, EV −0.21R. Passed.**
- **Catalyst, at source (Q4 release, Dec 22 after the close):**
  - EPS $1.07 vs $1.22 expected; revenue $1.54B vs $1.56B.
  - Net orders −24%; cancellation rate 25%, up from 18%.
  - Housing gross margin 14.1%, down from 17.0%; Q1 gross margin guided to **11.2–12.8%**.
  - Full-year 2027 guidance deferred.
- **Backdrop:** a 7.30% mortgage rate, mortgage applications −6%, and a hike-pricing PCE print.
- **Why I pass:** the market barely cares. KBH is −2.5% pre-market at 37.75, against a 52-week low of 37.38 and a high of 67.57. It is already down 44%.
  - A 2R target means falling another 13.6% in ten sessions, in a seasonally bullish window.
  - At about $2.35B market cap it is far below likely book value, so squeeze risk is real.
- **Runner-up:** the LRCX failed-bounce short at 187. Its EV is closest to zero (−0.07R), but its fill depends on exactly the bounce, most likely a veto headline, that would kill the thesis.

**Best long: SMH at market ~438.18, stop 414.00, target 474.00 (1.48R, just above the 20-day high of 472.68). P = 0.32, EV −0.21R. Passed.**
- **Catalyst:** Trump's WSJ comments on Dec 22 lean against signing, and a pocket veto becomes possible as the 119th Congress ends on Jan 3.
- **Why I pass:**
  - It passed the House 331-0, so a veto is probably overridden.
  - Reuters reports China may retaliate on rare earths whatever Trump decides.
  - I have no edge on what he decides. The pre-market fall in chips after his comments shows the market isn't reading them as a veto either.

### 6. Passing on

| Idea | Levels | P | R / EV | Why not |
|---|---|---|---|---|
| **KBH short** | see section 5 | 0.26 | 2.0R / −0.21R | Catalyst is real but already priced in |
| **XHB short** | sell stop 93.90 (under the 20-day low of 94.22), stop 97.30, target 88.80 | 0.30 | 1.5R / −0.25R | XHB is −0.8% over five days while SPY is +6.2%, real relative weakness. But it is a diluted homebuilder basket at a range floor in the Santa window |
| **KRE short** | market 60.80, stop 63.30, target 56.00 | 0.30 | 1.92R / −0.12R | Regional banks are in a bear market on hikes and a flat curve (2s10s ~17bp). They didn't react to the hot core print (+0.3% pre-market), and there is no fresh catalyst of their own |
| **LRCX failed-bounce short** | limit 187.00, stop 196.50, target 165.00 | 0.28 | 2.32R / −0.07R | Closed 180.08 on Dec 22. A bounce to 187 most likely comes on veto news, which voids the thesis |
| **DAL long** | limit 82.30, stop 77.70 (under the 20-day low of 78.04), target 89.00 | 0.32 | 1.46R / −0.21R | Oil −3% after a roughly 13% five-day run, but Iran reports tankers hit by mines near Hormuz, so oil can turn back up |

Without levels:
- **SMH long:** see section 5.
- **MP Materials long:** I couldn't verify a pre-market price. It closed about +14% Tuesday and is +4–6% pre-market on the Reuters report that China "weighs" curbs, with no decision taken. Buying now would be chasing a gap.
- **HUBG short:** EY declined reappointment as auditor, citing governance concerns (8-K filed Dec 22), and Raymond James downgraded it. It is ~10% lower from $20.54.
  - I couldn't verify its daily volume against the 1M floor.
  - The Nasdaq Hearings Panel decision on its revised extension request is its own binary event, due around the Dec 31 BDO deadline.
- **INTC:** a reported $22B in China AI-accelerator commitments runs straight into the chip bill. Two-sided, so no view.

### 7. For the post-open review

1. **New home sales at 10:00 ET (16:00 Stockholm), consensus 650k.**
   - Act only if the print is **≤600k** *and* KBH is trading **below 37.38**, its 52-week low, at review time.
   - Then: KBH short at market, stop 39.90 (above Tuesday's 38.85 high plus a buffer), target at 2R from the fill, at the 0.5 risk tier (it is small, at its lows and against the season), with P no higher than 0.34.
   - Anything else: do nothing. Do not short XHB below 94.22 on a print that is merely in line.
2. **Chip bill.**
   - If the White House announces a veto or won't-sign decision before the review: do not chase chip longs, and the LRCX failed-bounce plan is void.
   - If it announces a signing: do not chase shorts. SMH is already about −7% in two sessions.
3. **GILD and VST:** no action. Don't chase GILD above 162.

### 8. Book state

- **If both entries fill:** gross ~27% and net ~+27% (caps 150% and ±100%). Risk at stake is $1,022, or 0.99% of the 4% cap, with 2 of 8 slots used.
- **Daily loss limit:** session P&L is +0.00%, so it has not triggered.

```json
{
  "date": "2026-12-23",
  "no_trade": true,
  "session_note": "Flat futures after hot-ish core PCE (3.4% y/y, Jan hike ~82-85% priced), durable goods miss (-1.6%), chip bill unresolved after Trump's WSJ comments; no idea clears ~2R at the 34% base rate. Would act on KBH short only if new home sales <=600k and KBH trades below 37.38 at the review; GILD 159 and VST 142.50 limits rest unchanged.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "KBH",
      "direction": "short",
      "entry_type": "market",
      "entry": 37.75,
      "stop": 40.30,
      "targets": [32.60],
      "p_target_first": 0.26,
      "reason": "Q4 miss Dec 22 (orders -24%, can rate 25%, Q1 GM guide 11.2-12.8%, FY27 guide deferred) but only -2.5% premarket at 52w low 37.38, 44% off high, likely below book; 2R needs -13.6% in Santa window. 2.0R, EV -0.21R."
    },
    {
      "ticker": "XHB",
      "direction": "short",
      "entry_type": "stop",
      "entry": 93.90,
      "stop": 97.30,
      "targets": [88.80],
      "p_target_first": 0.30,
      "reason": "Real relative weakness (5d -0.8% vs SPY +6.2%) with 7.30% mortgage rate and KBH miss, but diluted basket at range floor into seasonal strength. 1.5R, EV -0.25R."
    },
    {
      "ticker": "KRE",
      "direction": "short",
      "entry_type": "market",
      "entry": 60.80,
      "stop": 63.30,
      "targets": [56.00],
      "p_target_first": 0.30,
      "reason": "Bank bear market on hikes/flat curve, but no reaction to today's core PCE (+0.3% premarket) and no fresh own catalyst. 1.92R, EV -0.12R."
    },
    {
      "ticker": "SMH",
      "direction": "long",
      "entry_type": "market",
      "entry": 438.18,
      "stop": 414.00,
      "targets": [474.00],
      "p_target_first": 0.32,
      "reason": "Veto/pocket-veto bet on Trump's Dec 22 WSJ comments; 331-0 passage makes override likely and China rare-earth retaliation is independent; no edge on the binary. 1.48R, EV -0.21R."
    },
    {
      "ticker": "LRCX",
      "direction": "short",
      "entry_type": "limit",
      "entry": 187.00,
      "stop": 196.50,
      "targets": [165.00],
      "p_target_first": 0.28,
      "reason": "Failed-bounce short from prior review; closed 180.08 Dec 22. Fill most likely comes on a veto headline that voids the thesis. 2.32R, EV -0.07R."
    },
    {
      "ticker": "DAL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 82.30,
      "stop": 77.70,
      "targets": [89.00],
      "p_target_first": 0.32,
      "reason": "Oil -3% (Trump no Iran action, API build) after ~13% 5d run, but Iran reports tanker mine strikes near Hormuz; oil two-sided. 1.46R, EV -0.21R."
    }
  ]
}
```

Sources:
- [Yahoo Finance live, Dec 23: PCE hotter than expected](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-23-dow-sp-500-nasdaq-090642629.html)
- [CNBC live updates, updated 9:03 ET Dec 23](https://cnbc.com/2026/12/22/stock-market-today-live-updates.html)
- [Investing.com: Trump on chip-export controls; PCE ahead](https://uk.investing.com/news/economy-news/trump-on-chipexport-controls-pce-data-ahead--whats-moving-markets-5050453)
- [ZeroHedge: Futures edge higher as Trump dithers on chip curbs](https://www.zerohedge.com/markets/futures-edge-higher-trump-dithers-chip-curbs-oil-slides-ahead-pce)
- [StockAnalysis: Q3 GDP unrevised at 4.3%](https://stockanalysis.com/news/us-gdp-third-estimate-q3-2026/)
- [StockAnalysis: Durable goods −1.6% in November](https://stockanalysis.com/news/us-durable-goods-orders-november-2026/)
- [FXStreet: Initial claims unchanged at 181K](https://www.fxstreet.com/news/us-initial-jobless-claims-were-unchanged-at-181k-last-week-202612231352)
- [piqmarkets: Claims and state-system cyberattacks](https://piqmarkets.com/story/us-jobless-claims-hold-at-181-000-as-state-system-cyberattacks-cloud-data)
- [piqmarkets: PCE 0.1% m/m as expected](https://piqmarkets.com/story/us-pce-inflation-slows-to-0-1-in-november-as-expected)
- [Quartz: Treasury yields edge up on PCE](https://qz.com/treasury-yields-pce-inflation-hotter-expected-122326)
- [Investing.com (Reuters): China weighs broader rare earth curbs](https://investing.com/news/stock-market-news/exclusivechina-weighs-broader-rare-earth-export-curbs-in-showdown-over-us-chip-bill-sources-say-5102036)
- [Forbes: China considers rare earth ban as Trump declines to commit](https://www.forbes.com/sites/siladityaray/2026/12/23/china-reportedly-weighs-rare-earth-export-ban-as-trump-expresses-doubts-about-ai-chip-bill/)
- [KB Home Q4 2026 release](https://investor.kbhome.com/company-news/news-releases/press-release-details/2026/KB-HOME-REPORTS-2026-FOURTH-QUARTER-AND-FULL-YEAR-RESULTS/default.aspx)
- [Investing.com: Why is KB Home stock sliding](https://uk.investing.com/news/stock-market-news/why-is-kb-home-stock-sliding-today-93CH-5050468)
- [StockAnalysis KBH quote (pre-market 37.75 at 09:05)](https://stockanalysis.com/stocks/kbh/)
- [GuruFocus: KBH Q4 both miss](https://www.gurufocus.com/news/9268087/kb-home-kbh-q4-revenue-154b-eps-107-both-miss)
- [SEC: Hub Group 8-K (Dec 22, 2026)](https://www.sec.gov/Archives/edgar/data/0000940942/000119312526506924/d191954d8k.htm)
- [Investing.com: Hub Group down 10% after hours, Raymond James downgrade](https://investing.com/news/stock-market-news/hub-group-down-10-in-after-hours-as-raymond-james-flags-accounting-uncertainty-5102178)
- [Quartz: Bank stocks enter bear market](https://qz.com/bank-stocks-bear-market-record-losing-streak-121626)
- [GuruFocus: LRCX falls 7% as chip export controls advance](https://www.gurufocus.com/news/9268060/lrcx-stock-falls-7-as-new-chip-export-controls-advance)
- [Yahoo Finance LRCX quote](https://finance.yahoo.com/quote/LRCX/)
- [TIKR: Vistra down 23% in 2026](https://www.tikr.com/blog/vistra-is-down-23-in-2026-texas-just-cut-11-gw-from-its-data-center-line)
- [Vistra investor news](https://investor.vistracorp.com/news-events)
- [Daily Trade Alert: Analyst upgrades/downgrades 12/23](https://dailytradealert.com/2026/12/23/analyst-upgrades-and-downgrades-for-wednesday-12-23/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Wednesday 2026-12-23. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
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

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| GILD | 161.69 (10:05 iex) | +0.1% | 161.51 | 161.57 / 161.45-162.93 | 4.28 (2.7%) | 151.09-178.76 | -3.3% / -1.8% | +4.6% | 8.4M |
| VST | 150.50 (10:04 iex) | +1.5% | 148.22 | 148.22 / 147.50-150.76 | 5.96 (4.0%) | 115.33-149.78 | +12.7% / +10.0% | +14.7% | 4.8M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 730.38 (10:05 iex) | +0.2% | 728.70 | 728.51 / 726.94-731.57 | 12.17 (1.7%) | 685.53-738.91 | +1.4% / -1.2% | +6.2% | 56.0M |
| QQQ | 672.43 (10:05 iex) | +0.5% | 669.19 | 668.00 / 666.39-673.66 | 15.71 (2.3%) | 606.68-681.60 | +2.7% / -0.7% | +7.0% | 48.9M |
| IWM | 265.55 (10:05 iex) | -0.0% | 265.58 | 265.82 / 265.54-266.71 | 4.45 (1.7%) | 255.45-277.13 | -0.8% / -2.2% | +3.5% | 25.0M |
| DIA | 499.02 (10:00 iex) | +0.4% | 497.12 | 498.37 / 497.50-499.24 | 7.20 (1.4%) | 474.51-512.99 | -0.2% / -2.2% | +4.3% | 2.9M |
| TLT | 79.77 (10:03 iex) | -0.1% | 79.88 | 79.98 / 79.75-80.06 | 0.66 (0.8%) | 79.30-82.15 | -0.9% / -0.4% | -2.6% | 36.2M |
| GLD | 327.21 (10:04 iex) | -0.7% | 329.68 | 327.52 / 327.21-328.83 | 6.83 (2.1%) | 313.96-352.91 | -2.2% / -6.8% | -2.8% | 9.4M |
| USO | 136.83 (10:03 iex) | -4.0% | 142.59 | 137.45 / 136.83-137.58 | 3.82 (2.7%) | 126.79-146.56 | +4.2% / -2.5% | +11.9% | 2.4M |
| SMH | 443.21 (10:05 iex) | -0.1% | 443.85 | 438.33 / 436.88-445.03 | 21.63 (4.9%) | 392.84-472.68 | +1.1% / -7.7% | +8.7% | 10.2M |
| XLK | 165.15 (10:05 iex) | +0.2% | 164.74 | 163.88 / 163.24-165.56 | 5.06 (3.1%) | 148.16-169.67 | +2.8% / -3.0% | +8.5% | 13.2M |
| XLF | 55.44 (10:05 iex) | +0.3% | 55.25 | 55.53 / 55.35-55.56 | 0.87 (1.6%) | 52.29-57.34 | -0.2% / -1.3% | +5.0% | 40.3M |
| XLE | 61.46 (10:05 iex) | +0.0% | 61.45 | 60.97 / 60.89-61.58 | 1.23 (2.0%) | 56.33-63.81 | +1.4% / -2.8% | +8.6% | 30.8M |
| XLV | 178.99 (10:05 iex) | +0.3% | 178.54 | 179.52 / 178.89-180.11 | 2.79 (1.6%) | 172.85-185.79 | -1.1% / -1.3% | +1.9% | 11.6M |
| XLI | 167.09 (10:05 iex) | +0.4% | 166.44 | 166.56 / 166.52-167.55 | 2.90 (1.7%) | 156.89-172.47 | +0.8% / +0.4% | +4.9% | 8.8M |
| XLY | 117.86 (10:04 iex) | -0.2% | 118.08 | 118.32 / 117.67-118.37 | 2.01 (1.7%) | 112.24-121.54 | +0.7% / +1.2% | +4.1% | 7.5M |
| XLP | 88.35 (10:05 iex) | +0.4% | 87.96 | 88.42 / 88.16-88.47 | 1.40 (1.6%) | 86.06-92.81 | -1.7% / -1.0% | +1.1% | 16.9M |
| XLU | 43.31 (10:05 iex) | +0.5% | 43.09 | 43.28 / 43.16-43.31 | 0.64 (1.5%) | 41.33-44.54 | +0.3% / +0.8% | +3.7% | 21.7M |
| XLB | 49.13 (10:05 iex) | +0.5% | 48.89 | 49.10 / 49.01-49.36 | 0.95 (1.9%) | 46.95-52.53 | -2.3% / -3.5% | +2.7% | 12.2M |
| XLRE | 44.41 (10:05 iex) | +0.4% | 44.24 | 44.37 / 44.30-44.42 | 0.58 (1.3%) | 42.10-44.39 | +1.7% / +2.8% | +2.7% | 7.3M |
| XLC | 116.59 (10:05 iex) | +0.3% | 116.23 | 116.57 / 116.21-116.82 | 2.38 (2.1%) | 101.08-116.33 | +5.9% / +8.4% | +8.0% | 6.4M |
| KRE | 60.80 (10:05 iex) | +0.3% | 60.61 | 60.80 / 60.60-60.99 | 1.39 (2.3%) | 59.42-70.08 | -6.1% / -11.4% | +1.4% | 25.3M |
| XHB | 95.11 (10:01 iex) | +0.3% | 94.82 | 95.07 / 94.84-95.45 | 2.25 (2.4%) | 94.22-104.44 | -5.1% / -4.8% | -0.8% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 341.94 (10:05 iex) | +0.1% | 341.54 | 342.53 / 340.38-342.96 | 6.99 (2.0%) | 323.20-359.50 | -0.9% / -1.1% | +4.2% | 46.2M |
| MSFT | 458.13 (10:05 iex) | -0.2% | 458.91 | 458.59 / 454.92-460.32 | 14.84 (3.2%) | 418.67-501.82 | -0.1% / -7.9% | +8.7% | 28.7M |
| NVDA | 136.04 (10:05 iex) | +0.8% | 134.93 | 133.90 / 133.61-136.58 | 7.69 (5.7%) | 118.25-159.72 | -2.7% / -20.8% | +13.2% | 285.2M |
| AMZN | 272.21 (10:05 iex) | -0.2% | 272.83 | 273.10 / 271.23-273.20 | 6.73 (2.5%) | 235.96-273.02 | +6.1% / +6.2% | +8.8% | 43.1M |
| GOOGL | 289.46 (10:05 iex) | -0.2% | 289.92 | 289.69 / 287.22-290.25 | 8.61 (3.0%) | 259.00-301.45 | +3.1% / -1.7% | +10.4% | 36.4M |
| META | 732.02 (10:05 iex) | -0.0% | 732.04 | 735.02 / 728.25-737.00 | 25.58 (3.5%) | 567.32-735.88 | +11.2% / +12.8% | +11.3% | 15.0M |
| TSLA | 386.45 (10:05 iex) | -1.5% | 392.16 | 391.54 / 386.07-391.90 | 18.10 (4.6%) | 343.60-430.50 | +2.0% / +2.6% | +7.1% | 35.4M |
| AVGO | 396.50 (10:05 iex) | +1.9% | 388.94 | 385.18 / 384.00-397.91 | 18.57 (4.8%) | 277.49-403.00 | +14.2% / +15.9% | +11.3% | 35.7M |
| AMD | 477.12 (10:05 iex) | +0.3% | 475.64 | 469.44 / 467.40-480.00 | 33.14 (7.0%) | 370.40-515.64 | +6.6% / -2.9% | +14.4% | 28.5M |
| ORCL | 117.89 (10:05 iex) | -0.1% | 118.06 | 117.15 / 115.61-118.50 | 6.41 (5.4%) | 92.27-126.00 | +10.5% / +0.4% | +9.0% | 39.0M |
| NFLX | 64.20 (10:05 iex) | +1.6% | 63.20 | 63.48 / 63.40-64.27 | 2.00 (3.2%) | 57.02-64.24 | +4.8% / +0.9% | +7.9% | 41.7M |
| CRM | 154.16 (10:05 iex) | -0.3% | 154.69 | 154.80 / 153.60-155.23 | 7.70 (5.0%) | 152.72-199.83 | -11.8% / -24.2% | -3.7% | 10.4M |
| JPM | 307.88 (10:04 iex) | +0.1% | 307.50 | 308.50 / 307.00-308.74 | 6.90 (2.2%) | 288.09-329.91 | -0.9% / -5.5% | +5.9% | 8.7M |
| GS | 812.21 (10:01 iex) | +0.1% | 811.48 | 815.30 / 808.43-817.00 | 20.97 (2.6%) | 768.19-859.20 | +0.1% / -5.0% | +4.9% | 2.3M |
| BAC | 46.66 (10:05 iex) | +0.3% | 46.53 | 46.84 / 46.52-46.92 | 1.08 (2.3%) | 43.55-49.02 | -0.3% / -4.4% | +5.2% | 47.4M |
| XOM | 158.62 (10:05 iex) | -0.0% | 158.67 | 157.82 / 157.28-158.92 | 3.36 (2.1%) | 145.68-166.03 | +0.7% / -4.5% | +8.2% | 15.1M |
| CVX | 208.30 (10:03 iex) | +0.0% | 208.29 | 206.79 / 206.66-208.91 | 4.32 (2.1%) | 190.45-217.83 | +0.8% / -2.6% | +8.8% | 8.4M |
| LLY | 1,321.99 (10:05 iex) | +0.0% | 1,321.72 | 1,329.41 / 1,320.96-1,332.23 | 31.71 (2.4%) | 1,285.35-1,451.26 | -3.9% / -2.5% | -1.9% | 3.1M |
| UNH | 348.06 (10:05 iex) | +1.1% | 344.11 | 344.56 / 343.52-349.11 | 9.49 (2.8%) | 325.25-370.14 | -1.5% / -8.5% | +1.9% | 6.4M |
| JNJ | 254.51 (10:05 iex) | +0.0% | 254.42 | 256.07 / 254.59-256.40 | 5.52 (2.2%) | 249.91-279.88 | -3.4% / -4.4% | -0.5% | 8.1M |
| WMT | 122.89 (10:04 iex) | -0.0% | 122.94 | 123.46 / 122.70-123.50 | 2.37 (1.9%) | 118.28-132.93 | -1.9% / -0.8% | +2.1% | 24.4M |
| COST | 1,050.47 (10:04 iex) | +0.3% | 1,047.70 | 1,051.73 / 1,048.62-1,052.38 | 20.21 (1.9%) | 997.06-1,118.45 | -1.6% / +1.5% | +3.5% | 2.5M |
| HD | 331.34 (10:04 iex) | +0.3% | 330.44 | 332.17 / 330.44-332.54 | 6.62 (2.0%) | 323.23-363.36 | -4.3% / -1.5% | +0.0% | 4.6M |
| CAT | 576.63 (10:04 iex) | +0.4% | 574.32 | 572.00 / 569.80-577.44 | 19.55 (3.4%) | 512.51-604.67 | +2.2% / -5.6% | +8.7% | 3.4M |
| BA | 160.93 (10:01 iex) | -0.1% | 161.02 | 161.91 / 160.39-162.18 | 4.68 (2.9%) | 147.97-177.80 | -0.8% / -5.5% | +7.2% | 8.0M |
| DAL | 83.03 (10:04 iex) | +0.9% | 82.29 | 83.45 / 82.66-83.59 | 2.85 (3.5%) | 78.04-87.09 | +0.0% / -0.2% | +2.4% | 5.6M |
| UAL | 105.74 (10:03 iex) | +0.7% | 105.01 | 106.99 / 104.78-107.33 | 4.47 (4.3%) | 98.68-114.00 | -1.3% / -1.2% | -2.8% | 4.0M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| MOS | 22.70 (10:05 iex) | +4.3% | 21.76 | 21.89 / 21.88-23.13 | 0.88 (4.0%) | 18.76-22.39 | +3.9% / +8.2% | +4.4% | 12.7M |
| CLF | 13.35 (10:05 iex) | +3.3% | 12.92 | 13.00 / 12.96-13.58 | 0.67 (5.2%) | 9.88-12.97 | +13.0% / +5.2% | +27.0% | 18.8M |
| SMCI | 26.74 (10:05 iex) | +2.9% | 25.98 | 25.84 / 25.77-27.00 | 1.62 (6.2%) | 20.76-26.77 | +8.8% / -6.4% | +23.2% | 32.6M |
| ANET | 231.83 (10:05 iex) | +2.4% | 226.30 | 224.05 / 223.88-232.22 | 10.79 (4.8%) | 154.51-231.83 | +15.3% / +20.4% | +18.8% | 7.9M |
| HPE | 49.65 (10:05 iex) | +2.3% | 48.53 | 48.16 / 47.96-49.78 | 2.49 (5.1%) | 36.91-49.07 | +8.0% / -2.0% | +13.8% | 20.8M |
| HUM | 431.60 (10:04 iex) | +2.1% | 422.90 | 425.00 / 422.00-432.04 | 16.23 (3.8%) | 381.55-443.07 | +0.5% / +0.6% | +1.4% | 1.4M |
| NUE | 273.83 (10:04 iex) | +1.6% | 269.43 | 269.51 / 269.50-275.52 | 8.59 (3.2%) | 236.76-274.30 | +4.4% / +4.3% | +11.8% | 1.6M |
| DIS | 134.29 (10:05 iex) | +1.6% | 132.15 | 133.48 / 133.00-134.60 | 2.53 (1.9%) | 118.29-133.35 | +2.4% / +10.2% | +2.7% | 13.4M |
| MRNA | 239.67 (10:05 iex) | -3.9% | 249.31 | 248.71 / 239.53-252.09 | 19.49 (7.8%) | 208.51-282.50 | +4.0% / +8.1% | +14.0% | 10.9M |
| MSTR | 59.75 (10:05 iex) | -2.9% | 61.51 | 60.90 / 58.46-61.15 | 5.50 (8.9%) | 51.65-87.41 | -9.2% / -40.4% | +8.4% | 37.9M |
| TTD | 15.00 (10:05 iex) | -2.8% | 15.43 | 15.40 / 15.01-15.44 | 0.85 (5.5%) | 13.50-16.28 | +4.7% / +10.1% | +9.0% | 15.5M |
| EBAY | 98.79 (10:05 iex) | -2.3% | 101.13 | 100.42 / 98.73-100.83 | 3.62 (3.6%) | 96.00-118.25 | -4.6% / -11.6% | +0.9% | 5.6M |
| TER | 219.70 (10:04 iex) | -1.9% | 223.92 | 219.17 / 218.64-222.97 | 16.39 (7.3%) | 190.91-260.50 | -3.0% / -14.0% | +2.8% | 3.4M |
| AMAT | 294.36 (10:05 iex) | -1.9% | 299.94 | 295.90 / 292.28-297.00 | 19.25 (6.4%) | 289.47-350.12 | -5.6% / -15.7% | +3.4% | 7.8M |
| ETSY | 73.67 (10:05 iex) | -1.7% | 74.92 | 75.37 / 73.64-75.37 | 3.61 (4.8%) | 71.01-83.85 | -3.5% / -10.0% | +4.4% | 2.8M |
| BX | 112.41 (10:05 iex) | -1.6% | 114.26 | 113.74 / 112.25-114.24 | 3.76 (3.3%) | 106.88-126.67 | -2.3% / -1.7% | +5.1% | 4.6M |
