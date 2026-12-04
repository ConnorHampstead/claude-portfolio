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

# Pre-market brief: Friday 2026-12-04, 09:05 ET (15:05 Stockholm, ET+6 today)

## 1. Tape

Two things hit overnight:
- **The OpenAI report (verified):** the WSJ reported early Friday that OpenAI ended November at a revenue run rate of about $50B. That is flat for two months and about 20% below its internal Q4 target. The AI complex sold off:

  | Name | Pre-market |
  |---|---|
  | NVDA | −7.1% (139.86) |
  | SMH | −5.0% |
  | AMD | −4.8% |
  | MU | −5.1% |
  | ORCL | −5.3% |
  | ARM | −7.7% |
  | INTC | −5.9% |

  NVDA has a second problem of its own. At Thursday's Senate Banking hearing, Chair Scott said he was willing to subpoena Nvidia's board.
- **Payrolls (verified, BLS):** −6K against about +86–90K expected, with −78K of revisions. Unemployment was 4.0% against 4.1% expected, but only because participation fell to 61.8%. Hourly earnings rose 0.2% m/m and 3.0% y/y.
- **Reaction:** Treasuries rallied. Bloomberg has the 2-year −8bp to ~4.80% and the 10-year −6bp to ~5.03%. TLT is +0.5%.
- **Futures split:** Nasdaq −1.4 to −1.7%, S&P −0.3 to −0.4%, Dow +0.3 to +0.4%, IWM +0.2%. Defensives are bid: XLV +1.3%, XLP +1.1%, XLRE +1.1%, XLU +0.9% (above its 20-day high).

This is a **rotation tape, not a risk-off one**: VIX is about 19.2 (+4%) and SPY is −0.4%. The Fed is still about 90% priced to hike 25bp on Dec 9 (pre-release FedWatch: 87.5% for 25bp, 12.5% for 50bp). The weak jobs print pares hikes after that rather than stopping this one.

**Which side has the edge:** the short side of AI semis is already about 1 ATR into its gap at the open, so the cleaner edge today is long, in names with their own verified catalysts outside AI.

## 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 08:30 (done) | 14:30 | Nov Employment Situation | **−6K** vs ~+86–90K. Unemployment 4.0% vs 4.1%. Hourly earnings +0.2% m/m, 3.0% y/y. Sep/Oct revised −78K. Yields −6–8bp; Nasdaq futures stayed −1.5% (AI), Dow futures green | SPY (positive for rates), DOCU |
| — | — | No other US data today; Fed in pre-FOMC blackout | — | — |
| Mon 12-07 15:00 | 21:00 | Consumer credit (Oct). Day inferred from the Fed's G.19 schedule, not confirmed | — | minor |
| Wed 12-09 14:00 | 20:00 | FOMC decision, SEP and dot plot | ~90% priced for 25bp (to 4.00–4.25%) | SPY, DOCU, everything |
| Wed 12-09 after close | ~22:05 | AVGO FQ4 earnings (confirmed by Broadcom) | — | SMH/NVDA (passed) |
| Thu 12-10 08:30 | 14:30 | Nov CPI (BLS schedule) | — | all |
| Thu 12-10 or Mon 12-14 | — | ORCL FQ2 earnings (**not confirmed**; sources split) | — | ORCL (passed) |
| Tue 12-15 08:30 | 14:30 | Nov PPI (BLS) | — | all |

## 3. Open positions and resting entries

- **SPY long, session 6 of 10: hold.** The invalidation has not happened.
  - VIX is about 19.2 per Yahoo's pre-market snapshot. The test is a daily close above 32.
  - The last FedWatch figure I found for a 50bp hike was 12.5%, from before the payrolls release. A −6K print cuts hike odds, so it cannot have pushed that past 50%. I could not get a FedWatch reading from after the release.
  - SPY 736.19 is inside the 692/760 bracket.
- **AMGN long, session 3 of 10: hold.** The invalidation has not happened.
  - I searched Amgen news and analyst actions and found no failed Phase 3, FDA setback, broker downgrade dated after Dec 2, or Wells Fargo reversal.
  - AMGN is +1.3% pre-market at 483.50, inside its 468/507 bracket, as healthcare leads.
- **CRM resting sell-stop at 168.40: cancel.**
  - Yesterday's review set a rule: cancel if CRM is above 178 pre-market. CRM is 183.06 (08:49 SIP).
  - It closed Thursday at 182.88, after a 10:05 print of 172.54. The software-guidance breakdown failed into the close, and the order no longer describes a live setup.
  - It would be cleared before the weekend anyway. Sent as `manage` close.

## 4. New plays

### DOCU long

| Field | Value |
|---|---|
| Ticker | DOCU |
| Direction | Long |
| Catalyst | Fiscal Q3 2027 results, released after the close Thu 2026-12-03 (company release on PRNewswire; SEC 8-K Ex-99.1). Revenue $896.9M (+9.6%) vs ~$889M expected. Non-GAAP EPS $1.25 vs $1.18. Record 33.4% non-GAAP operating margin. FY27 revenue guide raised to $3.513–3.515B vs ~$3.505B. Net new contract value was the strongest in about five years (per Citizens). Price targets raised Dec 4 by Citizens ($110), BTIG ($95), Baird ($85), Morgan Stanley ($84), Piper ($82) and Wells ($70), among others |
| Thesis | A clean beat-and-raise, plus evidence that new-business momentum is speeding up (best net new contract value in about 5 years; IAM at 17.4% of ARR, up from 15.1%). The stock is gapping above its 20-day high of 82.66. Post-earnings drift after a positive surprise is the edge. Buying a retest of the breakout area rather than the opening print. |
| Entry | Limit 82.00, just under the 82.66 20-day high. Pre-market is 83.72 (08:49 SIP) |
| Stop | 77.60 (4.40, 1.27 ATR). It sits below the 79.84 after-hours print and leaves less than 0.9 above Thursday's 76.72 pre-report close. A fade to there means the market has rejected the report |
| Target | 91.00, i.e. 9.00 above entry = **2.05R** |
| Risk tier | 0.5%. Conviction 3, and software is under pressure from the AI-disruption trade |
| Time horizon | 3–10 sessions |
| Next earnings | About mid-March 2027. **Not confirmed**: estimated from last year's FQ4 report on 2026-03-17. Not an event trade |
| Conviction | 3 |
| P(target before stop) | **0.36**. Start from the 35% base rate. Up: a source-verified beat-and-raise, a dozen target raises, and a range breakout. Down: software is weak, neutral targets (82–85) sit at the current price, and CPI and FOMC fall in the window. Net +1pt. Value = 0.36 × 2.05 − 0.64 = **+0.10R** |
| Invalidation | DocuSign cuts or withdraws FY27 guidance, or announces a CEO or CFO departure; or a broker downgrade of DOCU dated after Dec 4 |
| What I'd be wrong about | The +9% gap partly just recovers Thursday's −5.4% sympathy drop. Measured from Wednesday's close (~81.1) the gain is about 3%. The sector bid is negative, and the beat is modest: revenue +0.9% vs consensus, guide raised 0.25%. |

**Reasoning.** This is the only candidate today with a company-specific catalyst I could read at its source and no binary event of its own within ten sessions. The setup also gives a reward:risk above 2 with the stop more than 1 ATR away.

**Limit or market:** I chose the limit over a market buy so I'm not paying the ramped opening print (pre-market went from +3.4% early to +9–10%). The cost is that I miss it if the stock never pulls back, which is acceptable.

**Gap-fade fill:** if the open gaps below 82, the order fills there. The shares were sized for the full 4.40 to the stop, so a fill nearer 77.60 risks less in dollars, though it is a weaker start for the thesis.

**Weekend expiry:** the order lives today only, because resting entries are cleared before the weekend.

## 5. Both sides

- **Best long: DOCU**, limit 82.00 / stop 77.60 / target 91.00, P 0.36. Taken.
- **Best short: NVDA**, limit 147.00 (a bounce into half the gap) / stop 160.00 / target 120.00, 2.08R, P 0.32, **value −0.01R**. Passed.
  - The case for it: a stock 23% below its 50-day average, now carrying two fresh negatives (the WSJ OpenAI report and the Senate board-subpoena threat).
  - Why I pass:
    - Pre-market already prices about 0.8 ATR of it.
    - A fill only comes if dip buyers retrace half the gap, which is itself evidence against the short.
    - Headline risk runs both ways (Huang's ties to Trump, possible compliance settlements).
    - ATR is 8.5%.
  - What would make me act: a failed bounce that rejects 147–150 in a later session.
- **Other shorts I looked at:** SMH, ORCL, ARM, MU, INTC and CRM. The reasons are in section 6.

## 6. Passing on

- **NVDA short (147/160/120, P 0.32):** −0.01R. The gap already prices the news, and the headline risk is two-sided.
- **SMH short (limit 456 / stop 487 / target 400, P 0.31):** −0.13R.
  - It is already −5% (0.8 ATR).
  - AVGO, a large component, reports Dec 9 after the close, the same day as FOMC.
  - This would chase a gap after a +11% five-day bounce.
- **ORCL short (limit 106 / stop 114 / target 92, P 0.30):** it is the name most exposed to OpenAI. But its earnings date is unconfirmed (Dec 10 or Dec 14), and Dec 10 would fall inside rule 8's 7 days. I can't place it cleanly.
- **TTD long (limit 16.00 / stop 14.90 / target 18.30, P 0.30):** +13% on a report that YouTube is in "preliminary" talks to open its inventory to outside DSPs. Investing.com doesn't name the outlet and I couldn't find the original. With an unsourced catalyst and a 2.3 ATR move already made, this is a pass.
- **XLU long (limit 44.80 / stop 44.05 / target 46.30, P 0.32):** −0.04R. Falling yields are a real catalyst. But XLU is already at its 20-day high, about 2.3 ATR above its 20-day average, with a hike decision in the window.
- **MU, ARM, INTC, AMD shorts:** same story as SMH, gapped 5–8% on the sector headline. MU's own earnings are probably mid-December (not looked up). No levels given.
- **COST / HD long on lower rates:** both are at their 20-day highs and 10% above their 50-day averages. COST's earnings are probably inside 7 days (not verified), so it is excluded under rule 8.

## 7. For the post-open review

- **DOCU:**
  - **Filled:** leave the bracket alone.
  - **Unfilled, above 86 at 10:05:** leave it resting. It expires before the weekend; do not chase with a new order.
  - **Unfilled and trading 82–83:** no action.
- **NVDA:** if it is back above 150.57 (Thursday's close) by 10:05, the gap has failed. Note it for Monday as a possible long-side shadow idea and take no action. If it is breaking under 134, take no action either: the pass stands rather than chase.
- **SPY:** no action unless VIX is heading for 32. It is about 19 now.
- **AMGN:** check for any Amgen headline after Dec 2. Hold otherwise.

## 8. Book state

- **Exposure:** with CRM cancelled and DOCU counted as filled, gross is about 38% (AMGN +17%, SPY +12%, DOCU about +9%) against the 150% cap. Net is about +38% against ±100%. Technology about +9% and healthcare +17%, both under the 40% sector cap.
- **Risk:** about 1.47% of equity at stake (SPY ~0.82%, AMGN ~0.49%, DOCU 0.50%, less the 0.49% freed by CRM) against the 4.0% cap. 3 of 8 slots used.

```json
{
  "date": "2026-12-04",
  "no_trade": false,
  "session_note": "Rotation tape: WSJ OpenAI run-rate stall hits AI semis (NVDA -7%, SMH -5%) while payrolls -6K vs ~90K pulls yields 6-8bp lower and bids defensives/Dow; VIX ~19. One long with a source-verified beat-and-raise (DOCU) at half risk; semis shorts already ~1 ATR gapped and score <=0 on my numbers; CRM resting short cancelled per yesterday's >178 rule.",
  "plays": [
    {
      "ticker": "DOCU",
      "direction": "long",
      "entry_type": "limit",
      "entry": 82.00,
      "stop": 77.60,
      "targets": [91.00],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.36,
      "earnings_date": "2027-03-16",
      "event_trade": false,
      "catalyst": "FQ3 FY27 results after close 2026-12-03 (company release / SEC Ex-99.1): revenue $896.9M vs ~$889M, non-GAAP EPS $1.25 vs $1.18, FY27 revenue guide raised to $3.513-3.515B; best net new ACV in ~5 years; PT raises Dec 4 from Citizens ($110), BTIG ($95), Baird, MS, Piper, Wells.",
      "thesis": "Clean beat-and-raise with accelerating new-business momentum gapping DOCU above its 82.66 20-day high; post-earnings drift. Buy a retest of the breakout area rather than the ramped opening print.",
      "invalidation": "DocuSign cuts or withdraws FY27 guidance, or announces a CEO/CFO departure; or a broker downgrade of DOCU dated after 2026-12-04.",
      "bear_case": "The +9% gap mostly recovers Thursday's -5.4% sympathy drop (only ~+3% vs Wednesday's close); beat and raise are modest; software is under AI-disruption selling and neutral PTs (82-85) sit at the current price."
    }
  ],
  "manage": [
    {
      "ticker": "CRM",
      "action": "close",
      "reason": "Cancel resting sell-stop: yesterday's review rule (cancel if CRM above 178 pre-market) met at 183.06; Thursday closed 182.88, the breakdown failed. Resting entry, nothing at risk."
    }
  ],
  "passed": [
    {
      "ticker": "NVDA",
      "direction": "short",
      "entry_type": "limit",
      "entry": 147.00,
      "stop": 160.00,
      "targets": [120.00],
      "p_target_first": 0.32,
      "reason": "Best short: WSJ OpenAI run-rate stall plus Dec 3 Senate board-subpoena threat in a stock -23% vs 50d; but -7% pre-market already prices it, fill needs a half gap retrace, two-way headline risk; ~-0.01R."
    },
    {
      "ticker": "SMH",
      "direction": "short",
      "entry_type": "limit",
      "entry": 456.00,
      "stop": 487.00,
      "targets": [400.00],
      "p_target_first": 0.31,
      "reason": "Already -5% (0.8 ATR) on the OpenAI report after +11% 5-day bounce; AVGO earnings Dec 9 after close same day as FOMC; -0.13R."
    },
    {
      "ticker": "ORCL",
      "direction": "short",
      "entry_type": "limit",
      "entry": 106.00,
      "stop": 114.00,
      "targets": [92.00],
      "p_target_first": 0.30,
      "reason": "Most OpenAI-exposed name, but FQ2 earnings date unconfirmed (Dec 10 or Dec 14); Dec 10 would breach rule 8's 7-day window."
    },
    {
      "ticker": "TTD",
      "direction": "long",
      "entry_type": "limit",
      "entry": 16.00,
      "stop": 14.90,
      "targets": [18.30],
      "p_target_first": 0.30,
      "reason": "+13% on an unnamed-outlet report of 'preliminary' YouTube talks to open inventory to outside DSPs; original source not found; 2.3 ATR already moved."
    },
    {
      "ticker": "XLU",
      "direction": "long",
      "entry_type": "limit",
      "entry": 44.80,
      "stop": 44.05,
      "targets": [46.30],
      "p_target_first": 0.32,
      "reason": "Weak payrolls lower yields, defensives bid, but XLU already above its 20d high and ~2.3 ATR over its 20d average with a hike in the window; -0.04R."
    }
  ]
}
```

Sources:
- [BLS Employment Situation, November 2026](https://www.bls.gov/news.release/archives/empsit_12042026.htm)
- [Yahoo Finance live blog, Dec 4](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-4-dow-sp-500-nasdaq-openai-jobs-090432413.html)
- [Bloomberg: Treasuries gain after payrolls drop](https://www.bloomberg.com/news/articles/2026-12-04/treasuries-rise-after-weak-jobs-report-pares-fed-rate-hike-bets)
- [TokenPost: short-term rate futures jump](https://www.tokenpost.com/news/investing/68550)
- [CNBC: S&P futures fall after OpenAI report, jobs loss](https://www.cnbc.com/2026/12/03/stock-market-today-live-updates.html)
- [CNBC: November jobs preview](https://www.cnbc.com/2026/12/03/jobs-report-november-2026-expectation.html)
- [FXStreet: NFP −6K vs +90K](https://www.fxstreet.com/news/us-nonfarm-payrolls-expected-to-rise-in-november-202612040930)
- [Seoul Economic Daily: OpenAI revenue flat](https://en.sedaily.com/market/2026/12/04/openai-revenue-flat-for-second-month-rattling-ai-sentiment)
- [Daily AI Brief: WSJ OpenAI report](https://dailyaibrief.com/news/openai-revenue-stalls-50-billion-below-q4-target-KCocvYEA)
- [StockAnalysis: Huang Senate hearing](https://stockanalysis.com/news/huang-senate-banking-hearing-geopolitics/)
- [Axios: subpoenas of Nvidia board weighed](https://www.axios.com/2026/12/03/jensen-huang-hearing)
- [Binance/CME FedWatch 91.9% 25bp](https://www.binance.com/en/square/post/12-03-2026-cme-fedwatch-91-9-probability-of-a-25-basis-point-fed-hike-in-december-395036525491291)
- [DocuSign Q3 FY27 release (PRNewswire)](https://www.prnewswire.com/news-releases/docusign-announces-third-quarter-fiscal-2027-financial-results-company-increases-fiscal-year-2027-guidance-for-revenue-arr-and-iams-percentage-of-total-arr-302957313.html)
- [DocuSign SEC Ex-99.1](https://www.sec.gov/Archives/edgar/data/1261333/000126133326000108/q327ex-991er.htm)
- [Investing.com: Citizens raises DOCU PT to $110](https://www.investing.com/news/analyst-ratings/docusign-stock-price-target-raised-to-110-by-citizens-on-strong-f3q27-results-93CH-5067003)
- [Blockonomi: DOCU pops pre-market](https://blockonomi.com/docusign-docu-stock-pops-pre-market-after-q3-beat-and-record-profit-margin/)
- [MarketBeat: Baird DOCU $85](https://www.marketbeat.com/instant-alerts/analyst-docusign-nasdaq-docu-given-new-8500-price-target-at-robert-w-baird-2026-12-04/)
- [Investing.com DOCU slides](https://in.investing.com/news/stock-market-news/docusign-q3-fy2027-slides-record-margins-as-ai-platform-gains-traction-93CH-5739105)
- [DocuSign IR: FQ4 FY26 call timing](https://investor.docusign.com/news-and-events/press-releases/news-details/2026/Docusign-Announces-Timing-of-Fourth-Quarter-Fiscal-2026-Earnings-Conference-Call/default.aspx)
- [Investing.com: Why is Trade Desk surging](https://www.investing.com/news/stock-market-news/why-is-trade-desk-stock-surging-today-93CH-5067445)
- [Finviz: Broadcom to report Dec 9](https://finviz.com/news/418980/broadcom-inc-to-announce-fourth-quarter-and-fiscal-year-2026-financial-results-on-wednesday-december-9-2026)
- [IfYouSpent: Oracle earnings preview](https://news.ifyouspent.com/en/news/oracle-earnings-what-to-watch-december-2026)
- [BLS CPI schedule](https://www.bls.gov/schedule/news_release/cpi.htm)
- [Amgen press releases](https://investors.amgen.com/news-and-events/press-releases)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Friday 2026-12-04. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,327.40**
- Cash: $73,348.47
- Session P&L so far: +0.22% (new entries are blocked at -3.0%)
- Gross exposure: $39,573 (38% of equity, cap 150%)
- Net exposure: $+39,573 (+38%, cap +/-100%)
- Risk at stake (entry to stop): $1,528 (1.48% of equity, cap 4.0%) — 2.52% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 487.70 | +205 (+1.2%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 730.69 | +148 (+1.2%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 3 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 6 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| DOCU | long | 117 | 82.00 | limit | 77.60 | 91.00 | 2026-12-04 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 160 | 50 | 97 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 64 | 39% |
| 35%-40% | 98 | 28% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 35% of 197 brackets reached target first. Your Brier score is 0.229; saying 35% every time scores 0.228. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AMGN | 487.21 (10:03 iex) | +2.0% | 477.52 | 484.73 / 482.01-487.79 | 12.91 (2.7%) | 432.75-485.99 | +3.6% / +8.2% | +1.8% | 2.8M |
| SPY | 730.73 (10:05 iex) | -1.1% | 739.18 | 734.11 / 730.55-736.20 | 15.48 (2.1%) | 686.75-765.97 | +0.7% / -2.1% | +3.1% | 62.6M |
| DOCU | 90.21 (10:04 iex) | +17.6% | 76.72 | 87.49 / 86.21-93.33 | 3.47 (4.5%) | 74.15-82.66 | -2.0% / +0.2% | -5.0% | 2.6M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 730.73 (10:05 iex) | -1.1% | 739.18 | 734.11 / 730.55-736.20 | 15.48 (2.1%) | 686.75-765.97 | +0.7% / -2.1% | +3.1% | 62.6M |
| QQQ | 655.82 (10:05 iex) | -2.4% | 672.16 | 660.75 / 656.30-663.93 | 21.02 (3.1%) | 606.23-695.57 | +1.9% / -4.0% | +6.0% | 60.7M |
| IWM | 276.80 (10:05 iex) | +0.0% | 276.71 | 277.01 / 276.83-278.25 | 5.64 (2.0%) | 256.32-284.70 | +1.4% / +0.2% | +2.9% | 27.0M |
| DIA | 511.78 (10:04 iex) | +0.0% | 511.73 | 512.96 / 510.88-513.65 | 8.83 (1.7%) | 479.40-536.00 | +0.6% / -0.4% | +2.1% | 3.8M |
| TLT | 80.71 (10:05 iex) | +1.1% | 79.87 | 80.28 / 80.24-80.75 | 0.76 (1.0%) | 78.80-82.48 | -0.8% / +0.4% | -2.5% | 39.6M |
| GLD | 340.76 (10:05 iex) | -0.6% | 342.82 | 340.45 / 340.38-342.24 | 8.15 (2.4%) | 313.96-380.18 | -1.2% / -6.0% | +4.7% | 11.0M |
| USO | 137.05 (10:04 iex) | -2.2% | 140.18 | 137.58 / 136.85-137.78 | 4.60 (3.3%) | 132.28-149.41 | -0.6% / -6.2% | +0.2% | 3.6M |
| SMH | 440.21 (10:05 iex) | -6.2% | 469.17 | 447.09 / 440.77-447.09 | 29.29 (6.2%) | 393.88-516.65 | +2.0% / -11.1% | +11.1% | 13.3M |
| XLK | 160.89 (10:05 iex) | -3.7% | 167.09 | 162.48 / 161.11-162.98 | 6.82 (4.1%) | 148.09-176.49 | +1.9% / -7.2% | +7.3% | 16.8M |
| XLF | 56.85 (10:05 iex) | +0.4% | 56.60 | 57.12 / 56.75-57.12 | 0.98 (1.7%) | 54.42-60.04 | -0.8% / +1.1% | +0.2% | 40.5M |
| XLE | 62.52 (10:05 iex) | -0.5% | 62.83 | 62.85 / 62.41-62.98 | 1.30 (2.1%) | 59.55-64.97 | +1.0% / -2.4% | +3.2% | 32.7M |
| XLV | 185.27 (10:05 iex) | +1.5% | 182.52 | 184.71 / 184.18-185.85 | 3.53 (1.9%) | 176.71-192.32 | -0.9% / +2.1% | -0.6% | 12.8M |
| XLI | 171.63 (10:05 iex) | -0.4% | 172.30 | 172.30 / 171.48-172.30 | 3.72 (2.2%) | 155.70-173.03 | +3.9% / +2.9% | +5.7% | 9.1M |
| XLY | 120.40 (10:04 iex) | -0.3% | 120.77 | 120.88 / 120.25-121.55 | 2.76 (2.3%) | 112.03-122.91 | +1.6% / +4.6% | +2.8% | 9.2M |
| XLP | 93.34 (10:05 iex) | +1.8% | 91.70 | 92.62 / 92.55-93.35 | 1.39 (1.5%) | 88.87-93.48 | +0.4% / +4.5% | -0.7% | 21.2M |
| XLU | 44.66 (10:04 iex) | +0.0% | 44.65 | 44.84 / 44.55-44.91 | 0.57 (1.3%) | 42.63-44.77 | +2.3% / +5.3% | +2.4% | 23.3M |
| XLB | 52.57 (10:05 iex) | +0.7% | 52.20 | 52.45 / 52.33-52.70 | 1.04 (2.0%) | 48.21-54.63 | +1.5% / +2.5% | +1.9% | 12.0M |
| XLRE | 44.20 (10:04 iex) | +0.7% | 43.89 | 44.27 / 44.14-44.35 | 0.63 (1.4%) | 42.40-45.34 | +0.1% / +2.7% | +0.1% | 7.6M |
| XLC | 109.27 (10:04 iex) | +0.6% | 108.63 | 109.04 / 108.98-110.61 | 2.66 (2.4%) | 99.75-111.35 | +2.0% / +0.9% | +3.1% | 6.8M |
| KRE | 67.08 (10:05 iex) | +0.1% | 67.02 | 67.74 / 66.99-67.93 | 1.37 (2.1%) | 66.01-75.80 | -5.2% / -5.3% | -4.0% | 16.9M |
| XHB | 104.39 (10:04 iex) | +1.3% | 103.04 | 104.00 / 103.56-104.66 | 2.58 (2.5%) | 96.34-108.78 | +1.2% / +3.8% | -0.6% | 2.0M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 348.29 (10:05 iex) | +0.4% | 346.85 | 349.76 / 348.10-350.92 | 7.29 (2.1%) | 338.04-360.83 | -1.2% / +0.7% | -2.5% | 44.7M |
| MSFT | 457.31 (10:05 iex) | -2.1% | 467.11 | 458.28 / 453.20-459.16 | 15.75 (3.4%) | 465.51-556.54 | -7.5% / -9.6% | -4.7% | 28.2M |
| NVDA | 138.24 (10:05 iex) | -8.2% | 150.57 | 140.03 / 138.28-141.18 | 12.81 (8.5%) | 124.30-195.94 | -5.3% / -23.2% | +1.0% | 380.1M |
| AMZN | 254.17 (10:05 iex) | -1.8% | 258.78 | 256.25 / 254.03-259.43 | 10.32 (4.0%) | 235.96-275.34 | -0.4% / +1.2% | +5.9% | 47.5M |
| GOOGL | 286.62 (10:05 iex) | -1.7% | 291.71 | 289.53 / 286.75-294.42 | 12.13 (4.2%) | 262.73-304.97 | +2.3% / -6.7% | +6.8% | 38.5M |
| META | 632.35 (10:05 iex) | +0.8% | 627.51 | 631.98 / 630.86-651.28 | 24.70 (3.9%) | 558.68-655.75 | +1.3% / -5.6% | +2.9% | 15.6M |
| TSLA | 410.32 (10:05 iex) | -3.4% | 424.76 | 420.31 / 410.33-424.57 | 19.34 (4.6%) | 338.15-430.50 | +9.8% / +11.3% | +11.7% | 34.7M |
| AVGO | 317.13 (10:05 iex) | -7.8% | 344.08 | 328.02 / 317.60-328.92 | 19.55 (5.7%) | 278.00-369.82 | +5.0% / +1.8% | +14.4% | 32.3M |
| AMD | 444.97 (10:05 iex) | -9.3% | 490.43 | 464.72 / 443.41-466.00 | 43.48 (8.9%) | 370.40-594.00 | +2.8% / -8.2% | +20.8% | 45.0M |
| ORCL | 99.77 (10:05 iex) | -7.4% | 107.69 | 101.47 / 98.88-102.50 | 7.17 (6.7%) | 99.34-130.77 | -5.5% / -14.5% | +3.7% | 30.3M |
| NFLX | 59.56 (10:05 iex) | -0.4% | 59.78 | 59.98 / 59.50-60.41 | 1.90 (3.2%) | 56.56-67.49 | -2.1% / -8.1% | +0.6% | 37.6M |
| CRM | 187.94 (10:05 iex) | +2.8% | 182.88 | 183.36 / 181.03-189.90 | 9.53 (5.2%) | 167.88-229.38 | -9.0% / -17.4% | -7.3% | 8.7M |
| JPM | 319.80 (10:05 iex) | -0.3% | 320.91 | 321.59 / 319.10-322.51 | 7.73 (2.4%) | 309.18-359.80 | -2.4% / -3.6% | +1.3% | 7.1M |
| GS | 824.23 (10:05 iex) | -2.2% | 842.57 | 838.00 / 825.11-839.85 | 29.46 (3.5%) | 768.19-928.50 | -1.5% / -4.1% | +5.8% | 2.6M |
| BAC | 46.98 (10:05 iex) | -0.4% | 47.17 | 47.31 / 46.69-47.31 | 1.13 (2.4%) | 46.56-52.67 | -3.5% / -7.2% | -2.2% | 34.7M |
| XOM | 161.69 (10:04 iex) | +0.2% | 161.37 | 162.16 / 160.69-162.16 | 3.41 (2.1%) | 156.67-172.58 | -0.9% / -4.0% | +2.1% | 14.7M |
| CVX | 211.59 (10:05 iex) | -0.3% | 212.33 | 213.31 / 211.13-213.31 | 4.35 (2.1%) | 204.31-220.62 | +0.5% / -0.9% | +0.7% | 8.5M |
| LLY | 1,409.20 (10:05 iex) | +1.3% | 1,390.95 | 1,416.07 / 1,397.53-1,427.01 | 38.99 (2.8%) | 1,331.60-1,475.25 | -0.4% / +6.6% | -0.1% | 3.2M |
| UNH | 364.61 (10:05 iex) | +0.5% | 362.97 | 368.60 / 363.67-370.83 | 16.06 (4.4%) | 319.13-415.72 | -2.3% / -5.6% | +4.8% | 7.8M |
| JNJ | 269.59 (10:05 iex) | +2.0% | 264.38 | 269.17 / 266.00-270.09 | 6.19 (2.3%) | 262.61-288.81 | -3.5% / -0.8% | -3.5% | 8.4M |
| WMT | 127.93 (10:05 iex) | +1.5% | 126.04 | 128.03 / 127.02-128.13 | 2.80 (2.2%) | 123.03-133.19 | -1.5% / +5.0% | -4.5% | 25.3M |
| COST | 1,111.51 (10:04 iex) | +1.5% | 1,095.26 | 1,109.41 / 1,104.73-1,112.00 | 17.28 (1.6%) | 1,014.50-1,107.16 | +2.4% / +10.3% | +0.8% | 2.7M |
| HD | 362.10 (10:05 iex) | +2.0% | 354.87 | 358.11 / 357.65-362.40 | 8.50 (2.4%) | 328.15-361.27 | +2.2% / +10.4% | -1.1% | 5.3M |
| CAT | 584.81 (10:05 iex) | -1.9% | 596.11 | 586.95 / 581.07-590.60 | 25.81 (4.3%) | 508.11-613.57 | +4.7% / -11.9% | +9.6% | 3.8M |
| BA | 173.28 (10:02 iex) | -0.2% | 173.57 | 173.75 / 172.38-174.49 | 5.02 (2.9%) | 155.56-177.80 | +3.1% / -2.9% | +5.5% | 6.9M |
| DAL | 83.64 (10:04 iex) | -0.4% | 84.00 | 84.36 / 82.64-84.37 | 2.66 (3.2%) | 79.64-92.52 | -1.8% / +1.4% | +1.3% | 5.4M |
| UAL | 107.70 (10:03 iex) | -1.1% | 108.95 | 109.06 / 106.37-109.10 | 4.39 (4.0%) | 100.28-122.08 | -0.7% / +1.4% | +4.2% | 4.9M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| TTD | 15.90 (10:05 iex) | +7.6% | 14.78 | 16.25 / 15.68-16.28 | 0.84 (5.7%) | 12.55-16.42 | +1.3% / +11.0% | +4.9% | 23.8M |
| FTNT | 171.94 (10:04 iex) | +4.5% | 164.58 | 171.10 / 168.70-176.60 | 7.77 (4.7%) | 118.62-170.31 | +24.3% / +5.1% | +21.9% | 5.4M |
| WDAY | 177.51 (10:05 iex) | +4.1% | 170.55 | 172.47 / 172.47-178.38 | 8.27 (4.9%) | 166.00-208.08 | -7.0% / -10.3% | -5.5% | 2.3M |
| ACN | 259.29 (10:05 iex) | +3.8% | 249.70 | 254.00 / 250.00-260.74 | 10.13 (4.1%) | 216.13-271.76 | +3.3% / +9.0% | +3.8% | 4.6M |
| ZTS | 81.58 (10:05 iex) | +3.8% | 78.59 | 79.29 / 79.16-81.97 | 2.53 (3.2%) | 76.40-88.74 | -3.7% / +0.5% | -4.9% | 4.8M |
| ADSK | 245.86 (10:05 iex) | +3.7% | 237.10 | 240.14 / 239.13-246.97 | 10.79 (4.5%) | 233.01-279.24 | -6.7% / -2.2% | -3.9% | 2.1M |
| HPQ | 32.60 (10:05 iex) | +3.4% | 31.54 | 31.51 / 31.50-32.91 | 1.46 (4.6%) | 27.46-32.49 | +7.3% / +3.4% | +1.3% | 14.9M |
| MNST | 45.19 (10:04 iex) | +3.3% | 43.76 | 44.07 / 44.07-45.24 | 1.13 (2.6%) | 41.76-49.50 | -1.3% / -1.9% | +2.7% | 11.5M |
| ARM | 160.82 (10:05 iex) | -10.5% | 179.63 | 164.77 / 160.07-165.36 | 15.63 (8.7%) | 143.55-207.44 | +1.2% / -19.1% | +11.2% | 6.3M |
| STX | 527.04 (10:05 iex) | -9.4% | 581.69 | 552.37 / 529.44-556.02 | 47.17 (8.1%) | 432.04-614.00 | +12.3% / -11.2% | +23.2% | 5.1M |
| VRT | 187.65 (10:05 iex) | -8.7% | 205.54 | 194.00 / 185.18-196.23 | 15.43 (7.5%) | 160.03-214.37 | +8.0% / -4.0% | +18.6% | 7.4M |
| TER | 233.59 (10:05 iex) | -8.4% | 254.92 | 238.52 / 233.22-240.00 | 20.36 (8.0%) | 190.91-273.05 | +8.6% / -17.0% | +20.2% | 4.0M |
| MPWR | 1,337.84 (10:05 iex) | -8.2% | 1,458.09 | 1,382.73 / 1,337.36-1,386.51 | 106.01 (7.3%) | 1,096.23-1,513.49 | +10.8% / +11.7% | +22.1% | 1.1M |
| ENTG | 158.01 (10:04 iex) | -7.5% | 170.78 | 160.02 / 154.79-161.44 | 12.71 (7.4%) | 116.58-170.99 | +20.5% / +15.2% | +33.0% | 3.7M |
| INTC | 58.38 (10:05 iex) | -7.4% | 63.06 | 59.84 / 58.47-59.84 | 4.46 (7.1%) | 49.16-64.06 | +9.4% / -23.1% | +15.8% | 128.6M |
| LRCX | 195.50 (10:05 iex) | -7.3% | 210.94 | 198.78 / 194.10-200.00 | 16.42 (7.8%) | 171.26-241.22 | +2.0% / -16.6% | +14.2% | 14.5M |
