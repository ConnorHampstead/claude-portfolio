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

# Pre-market brief: Tuesday 2026-12-22

Written at 09:05 ET (15:05 Stockholm, ET+6h). The open is at 09:30 ET (15:30 Stockholm).

**Summary:** one new trade, a half-risk Gilead long on a resting limit at 159.00. It follows Monday's FDA approval of its myeloma cell therapy. The VST limit stays as it is. I passed on the chip short that yesterday's plan called for, because the gap has already used up most of the move.

### 1. Tape

**What happened overnight**
- The House passed the export-control package 331-0 on Monday evening, and the bill now goes to Trump. It includes the MATCH Act, which would push allies to block the same chip tools the US blocks.
- AI hardware is gapping down hard:
  - SMH −5.1%, NVDA −5.0%, AMD −5.7%, MRVL −6.5%.
  - Chip-equipment names: LRCX −7.4%, AMAT −6.9%, KLAC −6.7%.
  - Data-centre names: VRT −6.4%.
  - QQQ is 669.25 (−1.3%). Nasdaq futures are down 1.2–1.4% and S&P futures about 0.5%, while Dow futures are flat (DIA +0.0%).

**It is a rotation, not a broad risk-off**
- Defensive sectors are bid: XLP +1.3%, XLV +1.1%, WMT +1.6%, COST +1.3%, JNJ +1.3%.
- Energy is up: XLE +1.5%, XOM +2.0%. Oil rose about 3% after Yemen's Houthis claimed attacks on Saudi Aramco in Riyadh, on Jazan port and on the Uthmaniyah gas plant. Iran's Revolutionary Guards (IRGC) also claimed more tankers had hit mines or caught fire near Hormuz.
- The 10-year yield is about 5.03%. The 2-year is 4.85% and the 30-year 5.39%.
- I couldn't verify the VIX level this session.

**Which side has the edge:** neither, across the board. Relative strength sits on the long side in healthcare and defensives. On the short side the catalyst is real, but the semis have already gapped 1–1.2 ATR. Trump's decision on the bill is also open, and that risk runs both ways.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| Mon evening | — | House passes export-control package 331-0; goes to Trump | Done. Signing status unknown. Unsigned, it becomes law after 10 days if Congress is in session; if Congress adjourns first (it ends Jan 3), the bill dies unsigned (a pocket veto). | Semis (passed shorts), VST (AI-power sympathy) |
| ~07:00–07:30 (inferred) | ~13:00–13:30 | FDA accelerated approval of GILD's Zenddmya (anito-cel), one day before its Dec 23 PDUFA date | Released. GILD was up about 5% pre-market at 07:33 and 160.98 (+3.4%) at 08:49 | **GILD (new)** |
| 04:18 | 10:18 | Elliott discloses a 3.26% stake in Amrize | Released. AMRZ +4.9% to 45.45 per Yahoo's quote, CNBC says nearly +6% | AMRZ (passed) |
| 08:15 | 14:15 | ADP weekly employment | **Couldn't verify the print** | None |
| Pre-market | — | Paychex fiscal Q2 | **Couldn't verify the results**. Not in the movers table | None |
| ~08:23 (13:23 GMT; time zone assumed) | ~14:23 | Houthi claims of attacks on Saudi energy sites | WTI tested $85 (about +$3); Brent $94.04, per a single source (investinglive) | XLE (passed) |
| 10:00 | 16:00 | Conference Board consumer confidence (Dec) | Consensus 101.5–102.0; prior 103.3 | Ambient |
| 10:00 | 16:00 | Richmond Fed manufacturing (Dec) | Prior 3 | Ambient |
| 13:00 (unverified) | 19:00 | 5-year note auction | **Couldn't confirm the schedule** | Ambient, rates |
| 16:30 | 22:30 | API crude stocks | Prior −1.43m bbl | XLE |
| After close | — | KB Home fiscal Q4 | — | None |
| Wed 08:30 | 14:30 | Q3 GDP (third estimate), November durable goods. PCE is also Wednesday (time unverified) | — | Ambient |
| Thu | — | Early close at 13:00 ET (19:00 Stockholm). **Fri Dec 25 closed** | — | The harness clears resting entries before the holiday |

### 3. Open positions and resting entries

There are no open positions.

**VST resting limit long at 142.50 (stop 135.30, target 157.50): keep.**
- **Invalidation:** not met. The conditions recorded at entry were a deal price disclosed below forward PJM prices, a downgrade dated after Dec 21, or regulator action. A search for Vistra news found nothing dated Dec 22.
- **Price:** VST is 145.90 pre-market (−1.9%). It is falling with the AI-infrastructure group (VRT −6.4%, ETN −4%), on reports that the bill also closes a loophole that let Chinese companies use US AI data centres. That is sympathy selling, not news about Vistra.
- **The limit:** it sits 3.40 below the last price (0.56 ATR). A weak open could fill it, which is the breakout retest the order was placed for.
- **If unfilled:** it is cleared before Friday's holiday.

### 4. New plays

#### GILD long

| Field | Value |
|---|---|
| Ticker | GILD |
| Direction | Long |
| Catalyst | FDA accelerated approval of ZENDDMYA (anito-cel) for multiple myeloma after three or more prior lines of therapy. Gilead/Kite press release (Business Wire via BioSpace), Dec 22, 2026, one day before the Dec 23 PDUFA date. BMO reiterated Outperform with a $184 target (Investing.com, 08:15). |
| Thesis | GILD fell about 12.7% from its November peak, from about 178.76 to a 20-day low of 151.09. The drivers were doubts about anito-cel against Carvykti after the ASH data, the Biktarvy Medicare price (known since Oct 29) and insider sales. The approval removes the last binary on the drug the company paid $7.8B for, in a session when money is rotating into healthcare (XLV +1.1%). The aim is a recovery toward the 20-day average, about 167.4. |
| Entry | **Limit 159.00.** That retraces about 37% of the 5.32 gap from the 155.66 close to the 160.98 pre-market. |
| Stop | **154.40**, 1.26 below the pre-approval close. Giving back the whole gap and more means the market has rejected the approval as a re-rating. Risk is 4.60 (1.16 ATR). |
| Target | **167.00**, just under the 20-day average (about 167.4). 8.00 / 4.60 = **1.74R** |
| Risk tier | **0.5%**. Conviction 3, the stock is fading pre-market, and the label is less favourable than the published data. |
| Time horizon | 2–7 sessions. The order is cleared before the Dec 25 holiday if unfilled. |
| Next earnings | **About 2027-02-08.** This comes from FXEmpire only and the company hasn't confirmed it; last year's Q4 report was Feb 10. Not an event trade. The JPM Healthcare conference in mid-January falls outside the 10-session window. |
| Conviction | 3 |
| P(target before stop) | **0.40.** A random walk with these distances gives 0.365, and my record's base rate is 0.34. I moved up for a verified, dated catalyst that removes a binary, an oversold starting point, relative strength in the sector and analyst targets of $184–198. I moved down for the pre-market fade from +5% to +3.4%, and because a limit only fills on weakness. EV = 0.40 × 1.74 − 0.60 = **+0.10R**. |
| Invalidation | Any of these, dated Dec 22 or later: a launch delay, a REMS or manufacturing restriction, or an FDA safety communication on Zenddmya; or a sell-side downgrade of GILD that cites the anito-cel label. |
| What I'd be wrong about | The approval was expected, and only its timing was a surprise. BMO says the label shows "modestly less favorable" efficacy and safety. It is approved after three prior lines, while Carvykti is approved after one, so the commercial case the market doubted at ASH has not changed. The fade from +5% to +3.4% before the open is sell-the-news in progress. |

**Reasoning.** The catalyst is verified at the press release and comes with a dated analyst note. The stock arrives at it near the bottom of a month-long selloff, on a day when the tape is rotating into healthcare.
- **Why a limit:** I won't pay 161. At 161 the reward is about 1.1R against a stop that still has to sit under the gap. A limit at 159 gives 1.74R.
- **The fill risk:** a limit fills on weakness, so it can fill near the stop, as ROST's did. The stop is therefore at the level where the thesis is wrong, below the pre-news close, not simply under the entry.
- **The tier:** half risk, because the edge over the base rate is a few points, not a lot.

### 5. Both sides

**Best long: GILD**, limit 159.00, stop 154.40, target 167.00, P 0.40. Taken, in section 4.

**Best short: LRCX**, short at market around 177.00, stop 192.50 (above Monday's 191.13 close), target 158.00, P 0.30. That is 1.23R and EV −0.33R. **Passed.**
- Yesterday's condition was met: the bill passed and the names are extending lower. The location is not. LRCX is 10% below its Dec 18 close of 197.18.
- Trefis counts 16 past export-rule episodes. The median low within three months was 7.6% below the pre-rule close, and LRCX has already gone past that before the open.
- The name is 56% off its June high, and Trump has not said whether he will sign.
- Yesterday's stop-entry trigger at 187.36 was crossed in pre-market. Entering 10 points lower with a stop above 192 leaves too little reward.

I also looked at these shorts: NVDA, SMH, ETN, COHR, MRVL, FMC and ASML. They are covered in section 6.

### 6. Passing on

- **LRCX short:** as in section 5. Logged.
- **NVDA short**, market 134.37, stop 143.00, target 120.00, P 0.30, EV −0.20R. It is the name the bill hits most directly, but it gapped −5% (0.9 ATR), is already about 22% below its 50-day average, and a pocket veto or a signing statement could squeeze it. Logged.
- **AMRZ long**, limit 44.80, stop 42.90, target 48.50, P 0.30, EV −0.12R. The Elliott 3.26% stake is verified through Reuters-sourced reports. The jump on the announcement usually is the move, and I have no ATR or 20-day range. The prior close of about 43.33 is worked out from Yahoo's quote (45.45, +2.12). Logged with that caveat.
- **XLE long**, limit 61.00, stop 59.50, target 63.80, P 0.32, EV −0.08R. The Houthi attack claims on Saudi sites come from a single source so far. Oil spikes of 4% on Dec 1 and Dec 17 both faded, and XLE is still 4.4% below its 50-day average. Logged.
- **ETN, COHR, MRVL, FMC, MP:** the catalysts are real: the data-centre loophole, FMC suspending its dividend with a guide below consensus, and the rare-earth names rising after the bill passed. Most aren't in the data table and I didn't verify their prices. No levels.
- **ASML:** yesterday's level was "below 1,388". I couldn't get a US quote this session. No levels.
- **Anthropic:** it appears among the pre-market decliners after joining the Nasdaq 100. I exclude it on conflict-of-interest grounds, since this desk runs on an Anthropic model.
- **PAYX:** reports today, but I couldn't verify the results.

### 7. For the post-open review

- **GILD:**
  - **If the limit fills**, the bracket stands, even if the open gaps it close to the stop.
  - **If it is unfilled and GILD is above 162 at 10:05**, don't chase; the limit rests until the holiday clears it.
  - **If an FDA or company item, or a downgrade, matching the invalidation appears by 10:05**, cancel the unfilled limit, or close if it has filled.
- **VST:** if it fills, the bracket stands. If the AI-power selloff takes VST through 140 before 10:05 because of something specific to Vistra (a deal-price disclosure or a downgrade), cancel the limit. Otherwise keep it.
- **Semis:**
  - **If SMH gets back above 465.93 (Monday's close) by 10:05**, or the White House says it will veto or not sign, this is buy-the-news and the shorts are dead.
  - **If SMH is below 435 at 10:05 and still has no bounce**, still no chase at this location. Tomorrow's brief can take an LRCX short on a failed bounce to 186–188, with the stop above 196.
- **Consumer confidence at 10:00 ET (16:00 Stockholm):** consensus is about 101.6. Neither outcome changes an order.

### 8. Book state

- **If both resting entries fill:** gross about 27% (cap 150%), net about +27% (cap ±100%). By sector, healthcare is about +17% and utilities about +10% (cap 40%).
- **Risk at stake:** about $1,026, or 1.0% of equity (cap 4.0%). Slots used: 2 of 8. The daily loss limit has not triggered (session +0.00%).

```json
{
  "date": "2026-12-22",
  "no_trade": false,
  "session_note": "Rotation, not broad risk-off: chip/AI-hardware gapping 5-7% after House passed export-control package 331-0 (Trump signature unknown), defensives and energy bid, 10y ~5.03%. One half-risk long: GILD on a 159.00 limit after Dec 22 FDA accelerated approval of anito-cel; chip shorts passed on location (gap already past historical median export-rule drawdown). VST limit kept.",
  "plays": [
    {
      "ticker": "GILD",
      "direction": "long",
      "entry_type": "limit",
      "entry": 159.00,
      "stop": 154.40,
      "targets": [167.00],
      "time_horizon": "2-7 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.40,
      "earnings_date": "2027-02-08",
      "event_trade": false,
      "catalyst": "FDA accelerated approval of ZENDDMYA (anito-cel) for 4L+ relapsed/refractory multiple myeloma, Gilead/Kite press release Dec 22 2026, one day ahead of the Dec 23 PDUFA date; BMO reiterated Outperform $184 (Dec 22 08:15).",
      "thesis": "GILD fell ~12.7% from its November peak toward its 20d low (151.09) on anito-cel competitive doubts, Biktarvy Medicare pricing and insider sales. The approval removes the last binary on the $7.8B Arcellx asset on a day of rotation into healthcare; a pullback fill at 159 targets a recovery to just under the 20d average (~167.4).",
      "invalidation": "A launch delay, REMS or manufacturing restriction, or an FDA safety communication on Zenddmya, or a sell-side downgrade of GILD citing the anito-cel label, dated Dec 22 2026 or later.",
      "bear_case": "Approval was expected and only the timing surprised; BMO says the label shows modestly less favorable efficacy/safety than published data, 4L+ label vs Carvykti's 2L, and pre-market already faded from ~+5% to +3.4%: sell-the-news in progress."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "LRCX",
      "direction": "short",
      "entry_type": "market",
      "entry": 177.00,
      "stop": 192.50,
      "targets": [158.00],
      "p_target_first": 0.30,
      "reason": "Yesterday's condition met (bill passed, extending lower) but the location isn't: -7.4% pre-market, 10% below Dec 18 pre-vote close vs a 7.6% historical median export-rule drawdown (Trefis), 56% off June high, Trump signature/pocket veto open. 1.23R, EV -0.33R."
    },
    {
      "ticker": "NVDA",
      "direction": "short",
      "entry_type": "market",
      "entry": 134.37,
      "stop": 143.00,
      "targets": [120.00],
      "p_target_first": 0.30,
      "reason": "Directly targeted by the export-control package but already -5% pre-market (0.9 ATR) and ~22% under its 50d average; signing uncertainty cuts both ways. EV -0.20R."
    },
    {
      "ticker": "AMRZ",
      "direction": "long",
      "entry_type": "limit",
      "entry": 44.80,
      "stop": 42.90,
      "targets": [48.50],
      "p_target_first": 0.30,
      "reason": "Elliott 3.26% stake disclosed Dec 22 (Reuters-sourced); the jump on the announcement is usually the move. Prior close ~43.33 worked out from Yahoo's quote; no ATR or range verified. EV -0.12R."
    },
    {
      "ticker": "XLE",
      "direction": "long",
      "entry_type": "limit",
      "entry": 61.00,
      "stop": 59.50,
      "targets": [63.80],
      "p_target_first": 0.32,
      "reason": "Oil +3% on single-sourced Houthi claims of attacks on Saudi energy sites; Dec 1 and Dec 17 oil spikes faded and XLE remains 4.4% under its 50d average. EV -0.08R."
    }
  ]
}
```

Sources:
- [CNBC: Chip stocks fall after House passes bill tightening AI export controls (Dec 22)](https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html)
- [CNBC live updates (Dec 21–22)](https://cnbc.com/2026/12/21/stock-market-today-live-updates.html)
- [CNBC: Stocks making the biggest moves premarket Tuesday](https://cnbc.com/2026/12/22/stocks-making-the-biggest-moves-premarket-tuesday-nvidia-amd-qualcomm-fmc-amrize.html)
- [Yahoo Finance: Nvidia, ASML ADRs drop premarket; Gilead jumps](https://finance.yahoo.com/markets/stocks/articles/nvidia-asml-adrs-drop-premarket-133727367.html)
- [TipRanks: Stock Market Today, Dec. 22](https://www.tipranks.com/news/stock-market-today-dec-22-futures-waver-as-house-advances-bill-to-curb-chinas-ai-chip-access)
- [ABC News: House passes chip export control package](https://abcnews.com/Politics/house-vote-senate-passed-chip-export-control-package/story?id=139093252)
- [The Next Web: 331-0 vote](https://thenextweb.com/news/house-passes-ai-chip-export-controls-331-0-trump)
- [Trefis: Chip limits reach Trump; Lam gets 34% from China (Dec 22)](https://www.trefis.com/stock/lrcx/articles/637363/trump-decides-on-chip-limits-lam-gets-34-from-china/2026-12-22)
- [BioSpace: FDA approves ZENDDMYA (Gilead/Kite release)](https://www.biospace.com/press-releases/fda-approves-zenddmya-anitocabtagene-autoleucel-or-anito-cel-a-single-infusion-car-t-cell-therapy-for-relapsed-or-refractory-multiple-myeloma)
- [Investing.com: BMO reiterates on Zendmaya approval](https://www.investing.com/news/analyst-ratings/gilead-sciences-stock-rating-reiterated-by-bmo-capital-on-zendmaya-fda-approval-93CH-5100234)
- [Investing.com: Why is Gilead stock surging today](https://www.investing.com/news/stock-market-news/why-is-gilead-sciences-stock-surging-today-93CH-5100118)
- [Money365: Gilead lower on Medicare price cut (Dec 16)](https://www.money365.market/news/latest/gilead-sciences-stock-lower-wednesday-as-medicare-price-cut-on-62b90532)
- [TradingKey: GILD Dec 14 move](https://www.tradingkey.com/news/market-movers/262348205-market-movers-gild-20261214)
- [Lifesciencedaily: anito-cel PDUFA timing](https://lifesciencedaily.news/anito-cel-approval-fda-decision-gilead-car-t/)
- [FXEmpire: GILD earnings date](https://www.fxempire.com/stocks/gild/earnings)
- [Yahoo Finance: Amrize shares up after Elliott](https://finance.yahoo.com/markets/stocks/articles/amrize-shares-4-elliott-sees-091826554.html)
- [GuruFocus: Elliott builds stake in Amrize](https://www.gurufocus.com/news/9267407/elliott-builds-stake-in-amrize-amrz-shares-rise)
- [InvestingLive: Oil jumps as Houthis attack Saudi energy](https://investinglive.com/commodities/oil-prices-jump-as-houthis-attack-saudi-energy-and-iran-renews-shipping-attacks/)
- [FinScans: Iran claims two more tankers hit mines](https://finscans.com/news/2026/12/22/oil-prices-rally-as-iran-claims-two-more-tankers-hit-mines)
- [FXStreet: WTI and Saudi exports](https://www.fxstreet.com/news/wti-falls-below-8150-as-traders-weigh-rising-saudi-exports-middle-east-shipping-attacks-202612220545)
- [XTB: Economic calendar Dec 22, 2026](https://www.xtb.com/int/market-analysis/news-and-research/economic-calendar-uk-gdp-revised-down-us-consumer-confidence-data-22-12-2026)
- [ZeroHedge: Key events this holiday-shortened week](https://www.zerohedge.com/markets/key-events-holiday-shortened-week-core-pce-gdp-and-durable-goods)
- [Morningstar/PR Newswire: ADP preliminary estimate (Nov 28)](https://www.morningstar.com/news/pr-newswire/20261215ny20327/adp-national-employment-report-preliminary-estimate-for-november-28-2026)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-22. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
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
| GILD | 161.67 (10:05 iex) | +3.9% | 155.66 | 160.03 / 160.00-162.96 | 3.95 (2.5%) | 151.09-178.76 | -7.0% / -5.2% | -2.0% | 8.2M |
| VST | 146.72 (10:04 iex) | -1.3% | 148.67 | 147.28 / 145.80-147.50 | 6.04 (4.1%) | 115.33-149.78 | +14.1% / +10.2% | +16.7% | 4.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 726.22 (10:05 iex) | -0.7% | 731.48 | 728.89 / 726.24-728.96 | 12.00 (1.6%) | 685.53-738.91 | +1.9% / -1.0% | +5.2% | 58.3M |
| QQQ | 666.32 (10:05 iex) | -1.7% | 677.99 | 670.20 / 666.08-670.27 | 15.24 (2.2%) | 606.68-681.60 | +4.2% / +0.4% | +7.5% | 51.2M |
| IWM | 265.48 (10:05 iex) | -0.8% | 267.59 | 266.96 / 265.52-267.21 | 4.46 (1.7%) | 255.45-277.13 | -0.1% / -1.6% | +3.0% | 25.7M |
| DIA | 496.57 (10:01 iex) | -0.2% | 497.38 | 497.89 / 496.57-498.32 | 7.33 (1.5%) | 474.51-512.99 | -0.1% / -2.2% | +2.7% | 3.0M |
| TLT | 80.01 (10:04 iex) | +0.0% | 79.98 | 79.96 / 79.95-80.09 | 0.66 (0.8%) | 79.30-82.15 | -0.9% / -0.2% | -2.5% | 37.7M |
| GLD | 330.59 (10:05 iex) | -0.2% | 331.29 | 329.20 / 328.87-331.67 | 6.99 (2.1%) | 313.96-352.91 | -1.8% / -6.6% | -1.2% | 9.7M |
| USO | 142.00 (10:00 iex) | +2.9% | 137.94 | 142.13 / 141.43-142.13 | 3.67 (2.7%) | 126.79-146.56 | +1.2% / -5.8% | +6.5% | 2.5M |
| SMH | 439.78 (10:05 iex) | -5.6% | 465.93 | 444.79 / 439.56-445.26 | 20.87 (4.5%) | 392.84-472.68 | +6.0% / -3.7% | +12.6% | 10.6M |
| XLK | 163.87 (10:04 iex) | -2.8% | 168.59 | 164.99 / 163.85-165.02 | 4.90 (2.9%) | 148.16-169.67 | +5.3% / -1.1% | +10.2% | 13.8M |
| XLF | 55.03 (10:05 iex) | +0.1% | 54.95 | 55.22 / 55.05-55.28 | 0.90 (1.6%) | 52.29-57.34 | -0.7% / -1.8% | +2.8% | 42.0M |
| XLE | 61.43 (10:05 iex) | +1.5% | 60.55 | 61.46 / 61.13-61.56 | 1.23 (2.0%) | 56.33-63.81 | +0.1% / -4.4% | +4.6% | 31.0M |
| XLV | 178.97 (10:04 iex) | +0.5% | 178.06 | 179.98 / 178.94-180.88 | 2.89 (1.6%) | 172.85-185.79 | -1.4% / -1.5% | +0.2% | 11.8M |
| XLI | 165.87 (10:05 iex) | -0.5% | 166.75 | 165.95 / 165.85-166.39 | 3.00 (1.8%) | 156.89-172.47 | +1.1% / +0.5% | +3.2% | 9.0M |
| XLY | 117.39 (10:05 iex) | -0.1% | 117.54 | 117.94 / 117.44-118.01 | 2.03 (1.7%) | 112.24-121.54 | +0.3% / +0.8% | +2.1% | 7.8M |
| XLP | 87.94 (10:05 iex) | +0.8% | 87.26 | 88.29 / 87.95-88.55 | 1.41 (1.6%) | 86.06-92.81 | -2.6% / -1.7% | -1.0% | 17.6M |
| XLU | 43.05 (10:05 iex) | +0.5% | 42.84 | 43.02 / 42.92-43.15 | 0.67 (1.6%) | 41.33-44.54 | -0.3% / +0.3% | +2.5% | 22.8M |
| XLB | 48.87 (10:04 iex) | +0.0% | 48.85 | 48.97 / 48.76-49.12 | 0.97 (2.0%) | 46.95-52.53 | -2.4% / -3.6% | +0.3% | 12.3M |
| XLRE | 44.03 (10:05 iex) | +0.2% | 43.94 | 44.16 / 44.04-44.19 | 0.58 (1.3%) | 42.10-44.39 | +1.2% / +2.2% | +1.9% | 7.6M |
| XLC | 115.58 (10:04 iex) | +0.3% | 115.23 | 115.68 / 115.34-115.90 | 2.41 (2.1%) | 101.08-116.33 | +5.7% / +7.5% | +6.2% | 6.6M |
| KRE | 60.31 (10:05 iex) | -0.6% | 60.70 | 60.79 / 60.23-60.96 | 1.40 (2.3%) | 59.42-70.08 | -6.5% / -11.5% | -0.6% | 25.7M |
| XHB | 94.64 (10:05 iex) | -0.3% | 94.93 | 94.88 / 94.39-95.28 | 2.29 (2.4%) | 94.22-104.44 | -5.2% / -4.7% | -3.2% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 343.25 (10:05 iex) | +0.4% | 342.01 | 345.04 / 342.58-345.62 | 6.85 (2.0%) | 323.20-359.50 | -0.8% / -1.0% | +2.8% | 47.5M |
| MSFT | 459.37 (10:05 iex) | +0.1% | 458.76 | 460.12 / 456.83-460.68 | 15.04 (3.3%) | 418.67-509.15 | -0.5% / -8.2% | +7.1% | 29.3M |
| NVDA | 135.50 (10:05 iex) | -4.2% | 141.44 | 134.90 / 133.89-136.44 | 7.67 (5.4%) | 118.25-171.23 | +0.9% / -17.8% | +14.4% | 314.0M |
| AMZN | 270.44 (10:05 iex) | +0.3% | 269.62 | 270.67 / 269.88-271.65 | 6.93 (2.6%) | 235.96-270.20 | +5.2% / +5.0% | +6.5% | 43.8M |
| GOOGL | 288.26 (10:05 iex) | -0.7% | 290.16 | 287.63 / 286.78-288.68 | 9.01 (3.1%) | 259.00-301.45 | +3.4% / -2.0% | +8.8% | 37.5M |
| META | 726.47 (10:05 iex) | +0.6% | 722.49 | 729.84 / 725.08-730.69 | 25.91 (3.6%) | 567.32-735.88 | +10.9% / +11.3% | +9.6% | 15.3M |
| TSLA | 388.75 (10:05 iex) | -0.7% | 391.54 | 387.29 / 382.68-390.44 | 18.24 (4.7%) | 343.60-430.50 | +2.0% / +2.6% | +8.0% | 36.8M |
| AVGO | 380.71 (10:05 iex) | -4.8% | 399.79 | 385.35 / 379.96-388.06 | 17.70 (4.4%) | 277.49-403.00 | +18.7% / +19.4% | +15.1% | 36.4M |
| AMD | 464.97 (10:05 iex) | -7.9% | 504.94 | 479.29 / 464.19-479.75 | 31.40 (6.2%) | 370.40-515.64 | +13.4% / +2.6% | +23.6% | 30.0M |
| ORCL | 117.42 (10:04 iex) | -2.9% | 120.98 | 117.75 / 116.42-118.10 | 6.42 (5.3%) | 92.27-126.00 | +13.5% / +2.6% | +22.7% | 39.8M |
| NFLX | 63.35 (10:05 iex) | +0.4% | 63.07 | 63.33 / 63.28-64.24 | 2.02 (3.2%) | 57.02-63.28 | +5.0% / +0.5% | +6.2% | 42.4M |
| CRM | 154.66 (10:05 iex) | -0.4% | 155.35 | 155.47 / 154.43-156.44 | 7.83 (5.0%) | 153.09-199.83 | -12.1% / -24.5% | -5.3% | 10.3M |
| JPM | 304.85 (10:04 iex) | -0.4% | 305.93 | 306.41 / 304.60-306.68 | 7.06 (2.3%) | 288.09-329.91 | -1.6% / -6.1% | +4.0% | 8.6M |
| GS | 808.06 (10:05 iex) | -1.5% | 820.70 | 811.40 / 807.79-814.49 | 21.27 (2.6%) | 768.19-859.20 | +1.2% / -4.1% | +5.4% | 2.4M |
| BAC | 46.64 (10:05 iex) | -0.6% | 46.90 | 46.96 / 46.62-47.17 | 1.07 (2.3%) | 43.55-49.02 | +0.3% / -4.0% | +6.0% | 47.6M |
| XOM | 158.76 (10:05 iex) | +1.8% | 155.90 | 158.69 / 157.74-159.19 | 3.35 (2.1%) | 145.68-166.03 | -1.0% / -6.3% | +3.1% | 15.1M |
| CVX | 208.00 (10:05 iex) | +1.8% | 204.29 | 206.03 / 206.03-208.56 | 4.29 (2.1%) | 190.45-217.83 | -1.1% / -4.5% | +3.8% | 8.5M |
| LLY | 1,317.58 (10:04 iex) | +0.2% | 1,314.47 | 1,332.82 / 1,312.52-1,346.50 | 32.60 (2.5%) | 1,285.35-1,451.26 | -4.6% / -2.8% | -3.6% | 3.2M |
| UNH | 347.20 (10:05 iex) | -0.4% | 348.73 | 351.48 / 346.14-352.14 | 9.62 (2.8%) | 317.09-370.14 | +0.0% / -7.4% | +2.6% | 6.8M |
| JNJ | 256.30 (10:05 iex) | +0.7% | 254.43 | 257.20 / 256.07-258.90 | 5.56 (2.2%) | 249.91-279.88 | -3.6% / -4.5% | -2.0% | 8.4M |
| WMT | 122.62 (10:05 iex) | +0.8% | 121.66 | 123.27 / 122.17-123.72 | 2.39 (2.0%) | 118.28-132.93 | -3.2% / -1.7% | -0.8% | 24.4M |
| COST | 1,043.34 (10:02 iex) | +1.2% | 1,030.56 | 1,046.28 / 1,040.30-1,049.51 | 20.07 (1.9%) | 997.06-1,118.45 | -3.3% / +0.1% | -0.6% | 2.5M |
| HD | 327.31 (10:01 iex) | -0.1% | 327.56 | 329.98 / 327.29-330.48 | 6.78 (2.1%) | 323.23-363.36 | -5.3% / -2.1% | -3.6% | 4.8M |
| CAT | 568.37 (10:05 iex) | -2.2% | 581.44 | 568.00 / 563.42-573.03 | 19.40 (3.3%) | 512.51-604.67 | +3.7% / -5.1% | +9.3% | 3.5M |
| BA | 159.99 (10:05 iex) | -0.7% | 161.18 | 160.72 / 159.71-161.40 | 4.88 (3.0%) | 147.97-177.80 | -0.8% / -5.7% | +6.6% | 8.1M |
| DAL | 80.71 (10:05 iex) | -1.8% | 82.21 | 81.26 / 80.52-81.41 | 2.80 (3.4%) | 78.04-87.09 | -0.2% / -0.2% | +0.6% | 5.6M |
| UAL | 103.72 (10:05 iex) | -2.6% | 106.51 | 104.87 / 103.36-105.00 | 4.45 (4.2%) | 98.68-114.00 | -0.0% / +0.2% | -2.1% | 4.1M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| COP | 135.57 (10:05 iex) | +2.4% | 132.37 | 134.34 / 134.03-136.06 | 3.27 (2.5%) | 122.00-142.80 | -0.7% / -4.3% | +5.7% | 7.1M |
| OXY | 52.20 (10:05 iex) | +2.4% | 50.98 | 51.77 / 51.66-52.41 | 1.25 (2.5%) | 47.66-56.71 | -2.8% / -10.0% | +3.8% | 9.0M |
| EOG | 146.96 (10:01 iex) | +2.4% | 143.57 | 145.72 / 145.08-147.05 | 3.46 (2.4%) | 133.80-156.45 | -1.5% / -5.1% | +3.7% | 4.1M |
| SPOT | 625.48 (10:03 iex) | +2.3% | 611.14 | 615.37 / 611.70-626.00 | 19.16 (3.1%) | 573.13-657.49 | -1.5% / +3.0% | -1.4% | 1.3M |
| DVN | 43.03 (10:05 iex) | +2.3% | 42.06 | 42.76 / 42.60-43.09 | 1.09 (2.6%) | 39.30-45.31 | +0.2% / -6.5% | +4.7% | 13.5M |
| FANG | 175.00 (10:05 iex) | +2.3% | 171.13 | 174.90 / 173.18-175.61 | 4.91 (2.9%) | 161.19-192.24 | -2.9% / -7.5% | +3.2% | 2.2M |
| HSY | 171.62 (10:03 iex) | +2.2% | 167.93 | 170.50 / 169.75-172.10 | 5.35 (3.2%) | 164.67-184.50 | -4.8% / -2.5% | -5.8% | 2.1M |
| ETSY | 75.83 (10:02 iex) | +2.1% | 74.30 | 74.24 / 74.24-76.07 | 3.61 (4.9%) | 71.01-83.85 | -4.6% / -10.8% | -0.4% | 2.9M |
| TER | 223.06 (10:04 iex) | -8.7% | 244.31 | 228.78 / 222.79-230.00 | 15.50 (6.3%) | 190.91-260.50 | +5.6% / -7.3% | +11.0% | 3.5M |
| MRVL | 159.88 (10:05 iex) | -8.6% | 174.90 | 164.35 / 159.78-164.62 | 10.42 (6.0%) | 117.80-176.91 | +15.2% / -1.5% | +18.6% | 28.2M |
| ENTG | 144.77 (10:01 iex) | -7.7% | 156.83 | 146.67 / 143.17-147.00 | 10.91 (7.0%) | 116.58-170.99 | +6.7% / +7.7% | +18.2% | 3.2M |
| LRCX | 177.06 (10:05 iex) | -7.4% | 191.13 | 178.08 / 175.51-178.93 | 12.06 (6.3%) | 171.21-216.84 | -0.5% / -12.9% | +9.5% | 13.4M |
| AMAT | 294.82 (10:05 iex) | -7.2% | 317.75 | 297.21 / 292.87-298.89 | 18.83 (5.9%) | 289.47-352.91 | -0.8% / -11.7% | +6.9% | 8.1M |
| CDNS | 299.89 (10:04 iex) | -7.0% | 322.41 | 314.62 / 299.77-315.00 | 12.63 (3.9%) | 278.09-329.64 | +5.4% / +1.9% | +5.5% | 2.4M |
| KLAC | 136.80 (10:05 iex) | -7.0% | 147.04 | 139.23 / 136.40-139.47 | 8.41 (5.7%) | 122.39-156.90 | +2.8% / -2.3% | +8.7% | 12.3M |
| SNDK | 85.65 (10:05 iex) | -6.8% | 91.85 | 85.25 / 83.67-86.24 | 8.83 (9.6%) | 67.02-106.48 | +2.7% / -22.9% | +6.6% | 115.5M |
