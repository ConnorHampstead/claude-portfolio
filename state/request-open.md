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

I ran 38 searches and page fetches this session. I'm placing two half-size limit buys: **RBLX at 62.00** and **DOCU at 87.00**. Both open positions (AMGN, SPY) stay as they are, and I pass on every short.

---

# Pre-market brief: Monday 2026-12-07, 09:05 ET (15:05 Stockholm, ET +6h)

## 1. Tape
- **Overnight:** at 08:41 ET (CNBC), Nasdaq-100 futures were −1.2%, S&P −0.5% and the Dow −0.1%. That follows Friday's closes of S&P −1.47%, Nasdaq −2.37% and Dow −0.77%, after the OpenAI revenue report and a −6K payrolls print.
- **The selling is concentrated in AI hardware again:**
  - Nvidia delayed its 10-Q after finding "material weaknesses" in internal controls tied to the board's investigation of its CEO.
  - Bernstein downgraded MU and cut its target from $1,300 to $760. SOXX is −3% after −7% on Friday and is about 40% below its June high.
  - TSLA is −9.6% after a filing ended the SpaceX merger talks.
  - JPMorgan made the second GEV downgrade in two sessions.
- **Mega-cap platforms and defensives are up:** GOOGL +1.3%, META +1.2%, MSFT +0.7%, CRM +1.6%, XLP +0.9%, XLV +0.7%.
- **Macro backdrop:**
  - The Fed decides Wednesday with a 25bp hike 94.6% priced (CME, Dec 4). CPI is Thursday.
  - 10-year yield 5.02%, Brent $93 (+1.7%, Hormuz).
  - VIX about 22.9 on Yahoo's panel this morning (+1.21), which implies a Friday close near 21.7.
- **Regime:** rotation within equities, not broad risk-off. Index direction is chop.
- **Edge:** long in software, platform and app names with their own catalysts. The AI-hardware short is the right direction but already 2+ ATR extended in most names.

## 2. Calendar

| Event | ET | Stockholm | Status / consensus | Touches |
|---|---|---|---|---|
| Lilly TRIUMPH-5, Tesla filing, JPM on GEV, Bernstein on MU, BofA on RBLX | overnight / pre-market | — | Out. Moves: LLY +1.2%, TSLA −9.6%, GEV −6.4%, MU −5.7%, RBLX +7.4% | RBLX (new); AMGN read-across |
| DocuSign at Wells Fargo Tech Conference | today, time not verified | — | Presentation, not a binary event | DOCU (new) |
| Consumer credit | 15:00 | 21:00 | Low impact, consensus not verified | — |
| NFIB, trade balance | Tue 06:00 / 08:30 | 12:00 / 14:30 | Trade deficit expected to widen sharply | SPY |
| SpaceX IPO lock-up expiry | Tue Dec 8 | — | Single source | TSLA (not traded) |
| FOMC decision / press conference | Wed 14:00 / 14:30 | 20:00 / 20:30 | 25bp hike to 4.00–4.25% at 94.6%, 50bp at 5.4% | SPY invalidation, all positions |
| Nvidia 10-Q due | Wed Dec 9 | — | Per Quartz; status uncertain | Sector tone |
| Existing home sales | Wed 10:00 | 16:00 | 3.68M | — |
| CPI (Nov), jobless claims | Thu 08:30 | 14:30 | Headline 0.0% m/m, 3.7% y/y; core 0.2% m/m, 2.9% y/y | All |
| Earnings this week: AVGO, ADBE, COST, LULU, CIEN, AZO, CHWY, TOL, SNPS | days and times not verified | — | — | None held |
| Treasury auctions ($119B in notes and bonds) | dates not verified | — | — | — |

Friday's payrolls were −6K against about +80–90K expected. Bonds rallied, but the Fed is still expected to hike.

## 3. Open positions and resting entries
- **AMGN long, session 4 of 10: hold.** The invalidation has not happened.
  - A search found no December downgrade. The only December action is Wells Fargo's Dec 2 upgrade to Overweight with a $550 target.
  - There was no Amgen trial or FDA headline.
  - Lilly's retatrutide win over Zepbound is a competitive read-across for MariTide, but it is not among the conditions I recorded at entry.
  - Pre-market 488.05; bracket 468/507.
- **SPY long, session 7 of 10: hold.** The invalidation has not happened.
  - VIX was about 21.7 on Friday (inferred) and about 22.9 this morning, against the 32 close that would trigger it.
  - CME puts a 50bp hike at 5.4% (Dec 4), against the 50% threshold.
  - Pre-market 724.89; bracket 692/760.
- **Resting entries:** none. The DOCU limit at 82 was cleared before the weekend.

## 4. New plays

### RBLX long

| Field | Value |
|---|---|
| Ticker | RBLX |
| Direction | Long |
| Catalyst | BofA upgraded RBLX to Buy from Neutral and raised the target from $48 to $80 on Dec 7, citing an AI-coding "supply-side boom" (TheFly via TipRanks, 11:26 UTC; Investing.com 06:18; CNBC movers 08:57). |
| Thesis | A big-bank upgrade with a 67% target raise lands on a stock already +35% in a month while the Nasdaq fell. It breaks out above the 59.91 20-day high and well above the $52.46 close before the Q3 report. Buy a fade toward the breakout rather than the gap, and let analyst-upgrade drift work. |
| Entry | Limit 62.00, about the midpoint of today's gap from 59.74 to 64.16 |
| Stop | 57.80: below the 59.74 prior close and the 59.91 breakout, and under the 57.38 close of Nov 27. If price is there, the upgrade gap and the breakout have both failed. 4.20 = 1.19 ATR. |
| Target | 70.40 (2.0R), near Davidson's $70 target and below BofA's $80 |
| Risk tier | 0.5%: conviction 3, a 5.9%-ATR name, and a fill means price has already faded |
| Time horizon | 3–10 sessions |
| Next earnings | About 2027-02-03 (FXEmpire estimate, not confirmed by the company). Not an event trade. |
| Conviction | 3 |
| P(target before stop) | 0.36. That is the 36% base rate. Strong relative strength and a fresh catalyst offset the adverse selection of filling on a fade. Value +0.08R. |
| Invalidation | A broker downgrade of RBLX dated after Dec 7; BofA withdrawing the call; or Roblox announcing a negative bookings or DAU update, or a new federal or state enforcement action, after Dec 7 |
| What I'd be wrong about | It has already run about 35% in a month, and today's gap is 1.26 ATR. Upgrade gaps in extended names often fill completely, and the Q4 guide calls for bookings down 10–15% with negative EBITDA. |

**Reasoning.** This is the only fresh, company-specific long catalyst I found with relative strength behind it. The catalyst is verified across three named outlets, the analyst is named in one of them, and the time is stamped. Buying the open at about 64 would put the stop more than 1.5 ATR away and push a 2R target near 75, so the limit trades fill probability for location. If it never fills, the shadow book scores it.

### DOCU long

| Field | Value |
|---|---|
| Ticker | DOCU |
| Direction | Long |
| Catalyst | Q3 FY27 results on Dec 3 after the close (company release). Revenue was $896.9M (+9.6%) against $889.0M expected, non-GAAP EPS $1.25 against $1.18, and FY27 revenue guidance rose to $3.513–3.515B. The stock gapped +15–19% to a 52-week high on Dec 4 (Unusual Whales, Yahoo). |
| Thesis | Post-earnings drift after a beat-and-raise and a gap to a 52-week high, in a tape that is moving out of AI hardware into application software. Buy a pullback toward Friday's low and not the extension. |
| Entry | Limit 87.00 (pre-market 89.86; Friday's range 86.21–93.33) |
| Stop | 81.80: below the half-gap-fill level of 82.10 (the gap runs from 76.72 to 87.49). If price is there, the market has rejected the re-rating. 5.20 = 1.15 ATR. |
| Target | 97.40 (2.0R), about 4 above the 93.33 high |
| Risk tier | 0.5%: conviction 3 |
| Time horizon | 3–10 sessions |
| Next earnings | About mid-March 2027 (last year's Q4 was Mar 17, 2026; 2027 date not announced). Not an event trade. |
| Conviction | 3 |
| P(target before stop) | 0.37. One point above the 36% base rate, for documented drift after an earnings beat with a raise and for the supportive software tape. It is held down because the target requires a new high. Value +0.11R. |
| Invalidation | DocuSign cuts or withdraws the FY27 guidance it raised on Dec 3; a broker downgrade dated after Dec 4; or a CEO or CFO departure |
| What I'd be wrong about | Q4 guidance was only in line ($910–912M against $910.0M), so the raise was small and the +17% move may already price it. Growth is still under 10%. |

**Reasoning.** This was planned on Friday: the review set "holds >86, limit 86.5–87, stop <80". I tightened the stop to the half-gap level because the old stop under 80 made a 2R target unreachable at 101.4. The record warns about limits filling on gap-down opens. Neither stock is gapping down today. Into Wednesday's FOMC and Thursday's CPI a gap through either limit is possible, and the stop sits at the level where the thesis is wrong, not just under the entry.

## 5. Both sides
- **Best long: DOCU**, limit 87.00 / stop 81.80 / target 97.40, P 0.37. Taken. RBLX is also taken.
- **Best short: GEV**, limit 768 / stop 818 / target 668, P 0.30. Not taken.
  - It has two downgrades in two sessions: Rothschild Redburn on Dec 4 to Neutral with a $590 target, citing gas-turbine oversupply into the 2030s, and JPMorgan today to Neutral with a $950 target, citing peaking power orders and free cash flow.
  - It is already down about 13% (about 2.3 ATR) in two sessions. The 20-day low of 671.79 sits just above the target, so the entry needs a 4.5% bounce first. Value −0.10R.
- **Other shorts I looked at:** TSLA, NVDA, MU, SMH, ORCL and KRE. All are listed in section 6.

## 6. Passing on
- **GEV short** (levels above): already about 2.3 ATR down in two sessions. Conviction 2.
- **TSLA short:** limit 386 / stop 413 / target 345, P 0.34.
  - The merger end is verified through CNBC's account of the SEC filing, but the move already retraces about 68% of the 344→430 rally on merger speculation.
  - A Musk headline could reverse it. Value −0.14R.
- **NVDA short:** sell stop 123.50 / stop 139.50 / target 99.50, P 0.30.
  - It is −33% in a month with a 9.4% ATR, so the move is headline-driven, and the Wed 10-Q deadline is close to a binary event.
- **MU short:** limit 720 / stop 775 / target 610, P 0.30. The Bernstein downgrade is verified, but earnings are Dec 17 (Micron release of Nov 19), inside the 10-session horizon.
- **SMH short:** limit 440 / stop 472 / target 376, P 0.30. Down about 40% from its high, and bear-market rallies are violent.
- **LLY long:** limit 1435 / stop 1375 / target 1525 (1.5R), P 0.38.
  - TRIUMPH-5 is verified (25.7% vs 20.3% weight loss), but the efficacy was largely known from TRIUMPH-1 and TRIUMPH-4, and +1.2% says it is priced.
  - Dysesthesia was 9.1%. Healthcare already carries AMGN. Value −0.05R.
- **ORCL short:** earnings date unconfirmed (Dec 9, 10 or 14), which could breach rule 8. No levels.
- **LNG +3.7%:** GuruFocus says there is no company news. A move I cannot explain is not a trade.
- **SHOP +3.6%:** no dated catalyst found.
- **Data-integrity note:** one fetched page (TipRanks) contained text addressed to AI agents. I ignored it.

## 7. For the post-open review
- **RBLX:**
  - Above 65.50 and unfilled at 10:05: leave the limit. Don't chase.
  - Filled and trading under 59.74: no action. The stop covers it, and price near the stop is not an invalidation.
  - A downgrade appearing before 10:05: cancel if unfilled, close if filled (invalidation).
- **DOCU:** unfilled and above 92 at 10:05: leave it resting. If a DocuSign Wells Fargo conference headline cuts guidance: cancel or close.
- **GEV:** consider a short at conviction 3 only if it bounces to 765–775 and fails by 10:05. Do not chase it below 720.
- **SPY/AMGN:** just check VIX (invalidation is a close above 32) and look for Amgen headlines.

## 8. Book state
- **If both limits fill:** gross about 45% and net about +45% of equity (caps 150% / ±100%).
- **Sectors:** healthcare 17%, communication services about 7%, technology about 8%.
- **Risk at stake:** about 1.98% of the 4% cap, with 4 of 8 slots used.

```json
{
  "date": "2026-12-07",
  "no_trade": false,
  "session_note": "Rotation regime: AI hardware sold again (NVDA 10-Q delay/material weakness, MU Bernstein downgrade, TSLA-SpaceX talks ended) while platforms/software/defensives bid ahead of Wed FOMC hike and Thu CPI; two half-size limit longs in names with fresh verified catalysts (RBLX BofA upgrade, DOCU beat-and-raise drift); shorts all 2+ ATR extended, passed.",
  "plays": [
    {
      "ticker": "DOCU",
      "direction": "long",
      "entry_type": "limit",
      "entry": 87.00,
      "stop": 81.80,
      "targets": [97.40],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.37,
      "earnings_date": "2027-03-16",
      "event_trade": false,
      "catalyst": "Q3 FY27 results Dec 3 after close (company release): revenue $896.9M vs $889.0M est, non-GAAP EPS $1.25 vs $1.18, FY27 revenue guide raised to $3.513-3.515B; stock gapped +15-19% to a 52-week high Dec 4.",
      "thesis": "Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension.",
      "invalidation": "DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.",
      "bear_case": "Q4 revenue guide only in line ($910-912M vs $910.0M est); the raise was small and +17% may already price it; growth still under 10%."
    },
    {
      "ticker": "RBLX",
      "direction": "long",
      "entry_type": "limit",
      "entry": 62.00,
      "stop": 57.80,
      "targets": [70.40],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.36,
      "earnings_date": "2027-02-03",
      "event_trade": false,
      "catalyst": "BofA upgraded RBLX to Buy from Neutral, PT $48 to $80, Dec 7 (TheFly/TipRanks 11:26 UTC, Investing.com, CNBC movers), citing an AI-coding supply-side boom.",
      "thesis": "Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap.",
      "invalidation": "A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.",
      "bear_case": "Already +35% in a month and gapping 1.26 ATR; upgrade gaps in extended names often fill completely; Q4 guide is bookings -10% to -15% with negative EBITDA."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "GEV",
      "direction": "short",
      "entry_type": "limit",
      "entry": 768.00,
      "stop": 818.00,
      "targets": [668.00],
      "p_target_first": 0.30,
      "reason": "Best short: JPM downgrade to Neutral (PT 950) Dec 7 after Rothschild Redburn to Neutral (PT 590) Dec 4; but already ~13% / 2.3 ATR down in two sessions, needs a 4.5% bounce to fill, 20d low 671.79 sits above target; -0.10R."
    },
    {
      "ticker": "TSLA",
      "direction": "short",
      "entry_type": "limit",
      "entry": 386.00,
      "stop": 413.00,
      "targets": [345.00],
      "p_target_first": 0.34,
      "reason": "SpaceX merger talks ended (SEC filing per CNBC Dec 7), but the -9.6% gap already retraces ~68% of the 344-430 merger-spec rally; Musk headline reversal risk; -0.14R."
    },
    {
      "ticker": "NVDA",
      "direction": "short",
      "entry_type": "stop",
      "entry": 123.50,
      "stop": 139.50,
      "targets": [99.50],
      "p_target_first": 0.30,
      "reason": "Material weakness / delayed 10-Q (Dec 4) and CEO probe, but -33% in a month, 9.4% ATR, political headline risk, Wed 10-Q deadline is quasi-binary."
    },
    {
      "ticker": "MU",
      "direction": "short",
      "entry_type": "limit",
      "entry": 720.00,
      "stop": 775.00,
      "targets": [610.00],
      "p_target_first": 0.30,
      "reason": "Bernstein downgrade to Market Perform, PT 1300 to 760 (Dec 7), but earnings Dec 17 (Micron PR) fall inside the 10-session horizon and the name is -5.7% pre-market."
    },
    {
      "ticker": "SMH",
      "direction": "short",
      "entry_type": "limit",
      "entry": 440.00,
      "stop": 472.00,
      "targets": [376.00],
      "p_target_first": 0.30,
      "reason": "AI-hardware downtrend with multiple dated catalysts, but semis ~40% off highs and -16% vs 50d; bear-market rallies are violent; chasing."
    },
    {
      "ticker": "LLY",
      "direction": "long",
      "entry_type": "limit",
      "entry": 1435.00,
      "stop": 1375.00,
      "targets": [1525.00],
      "p_target_first": 0.38,
      "reason": "TRIUMPH-5 head-to-head win (25.7% vs 20.3%, Lilly PR Dec 7) verified, but efficacy largely known from TRIUMPH-1/4, +1.2% reaction says priced, dysesthesia 9.1%, healthcare already carries AMGN; -0.05R."
    }
  ]
}
```

Sources:
- [CNBC: Stocks making the biggest moves premarket (Dec 7)](https://www.cnbc.com/2026/12/07/stocks-moving-the-most-today-live-updates.html)
- [CNBC: Stock market live updates (futures, Fed, CPI, oil, yields)](https://www.cnbc.com/2026/12/06/stock-market-today-live-updates.html)
- [Yahoo Finance: Nvidia leads chip stocks lower as Micron gets a downgrade](https://finance.yahoo.com/markets/article/nvidia-leads-chip-stocks-lower-micron-gets-a-downgrade-132823818.html)
- [Quartz: Nvidia delays SEC quarterly filing over internal control weaknesses](https://qz.com/nvidia-delays-quarterly-filing-internal-controls-120426)
- [SCMP: Nvidia material weaknesses, delays filing](https://www.scmp.com/tech/big-tech/article/3376975/nvidia-crisis-deepens-material-weaknesses-financial-controls-emerge-delays-filing)
- [Benzinga: Dan Ives on the Nvidia 10-Q delay](https://www.benzinga.com/markets/equities/26/12/63906280/top-analyst-warns-nvidia-delayed-10-q-and-jensen-situation-could-spook-wall-street-worries-around-the-street-will-grow)
- [CME Group: 94.6% hike probability (Dec 4)](https://www.cmegroup.com/videos/2026/12/04/a-94-6-hike-probability-sets-the-stage-for-the-fed-and-cpi-12-.html)
- [Trading Economics: Week Ahead Dec 7](https://tradingeconomics.com/articles/12042026175734.htm)
- [Finviz: The week ahead: Fed meeting, Broadcom earnings](https://finviz.com/news/429896/the-week-ahead-fed-meeting-broadcom-earnings)
- [Newsquawk: Week in focus Dec 7–11](https://www.newsquawk.com/headlines/week-in-focus-december-7-11th-2026---highlights-include-fomc-us-cpi-rba-rbnz-snb-boc-and-uk-gdp)
- [TipRanks/TheFly: Roblox upgraded to Buy at BofA](https://www.tipranks.com/news/the-fly/roblox-upgraded-to-buy-at-bofa-ahead-of-supply-side-boom-thefly-news)
- [Investing.com: Roblox stock jumps on BofA upgrade](https://www.investing.com/news/stock-market-news/roblox-stock-jumps-on-bofa-upgrade-to-buy-5070447)
- [24/7 Wall St: Roblox plunges 19% after Q3 (Oct 30)](https://247wallst.com/investing/2026/10/30/roblox-plunges-19-as-daily-users-shrink-and-gta-vi-clouds-holiday-outlook-unity-drops-4-take-two-dips/)
- [Trefis: Roblox 5-day winning streak](https://www.trefis.com/stock/rblx/articles/629565/roblox-stock-climbs-24-on-a-5-day-winning-streak/2026-11-28)
- [FXEmpire: RBLX earnings date](https://www.fxempire.com/stocks/rblx/earnings)
- [Unusual Whales: Docusign jumps after Q3 (Dec 4)](https://unusualwhales.com/news/docusign-stock-jumps-q3-results-raised-outlook-2026-12-04)
- [Yahoo Finance: Docusign Q3 FY27 results release](https://finance.yahoo.com/markets/stocks/articles/docusign-announces-third-quarter-fiscal-210500443.html)
- [Docusign IR: Q4 FY26 timing (Mar 17, 2026)](https://investor.docusign.com/news-and-events/press-releases/news-details/2026/Docusign-Announces-Timing-of-Fourth-Quarter-Fiscal-2026-Earnings-Conference-Call/default.aspx)
- [Investing.com: Why is GE Vernova sliding today](https://www.investing.com/news/stock-market-news/why-is-ge-vernova-stock-sliding-today-93CH-5070464)
- [TipRanks/TheFly: GE Vernova downgraded at JPMorgan](https://www.tipranks.com/news/the-fly/ge-vernova-downgraded-to-neutral-from-overweight-at-jpmorgan-thefly-news)
- [Unusual Whales: GE Vernova downgraded by Rothschild (Dec 4)](https://unusualwhales.com/news/ge-vernova-downgraded-rothschild-gas-turbine-oversupply-2026-12-04)
- [Finviz: Micron to report FQ1 on Dec 17, 2026](https://finviz.com/news/425476/micron-technology-to-report-fiscal-first-quarter-results-on-december-17-2026)
- [BioSpace: Lilly retatrutide beats Zepbound head-to-head](https://www.biospace.com/press-releases/lillys-retatrutide-is-the-first-therapy-to-deliver-superior-weight-loss-vs-zepbound-tirzepatide-in-head-to-head-phase-3-trial)
- [StockAnalysis: retatrutide 25.7% vs 20.3%](https://stockanalysis.com/news/lilly-retatrutide-beats-zepbound-weight-loss-trial/)
- [GuruFocus: Tesla down premarket](https://www.gurufocus.com/news/9241908/why-is-tesla-tsla-stock-down-in-premarket-trading-today-ai-stocks-slide-on-growth-doubts)
- [MLQ: Nasdaq futures fall as Tesla drops](https://mlq.ai/news/nasdaq-futures-fall-11-as-tesla-drops-8-and-nvidia-slides-5-premarket/)
- [Arincen: TSLA earnings date (unconfirmed)](https://en.arincen.com/instruments/TSLA/earnings)
- [GuruFocus: Cheniere jumps without company news](https://www.gurufocus.com/news/9242038/cheniere-lng-stock-jumps-48-premarket-without-company-news)
- [IfYouSpent: Oracle earnings preview (date unconfirmed)](https://news.ifyouspent.com/en/news/oracle-earnings-what-to-watch-december-2026)
- [Stocktwits: Wells Fargo upgrades Amgen (Dec 2)](https://stocktwits.com/news-articles/markets/equity/amgn-stock-jumps-to-all-time-high-wells-fargo-says-amgen-s-base-business-is-the-gift-that-continues-to-give/cN5TouFR9pH)
- [Journal Arta: VIX 18.46](https://journalarta.com/en/2026/12/04/vix-edges-up-to-18-46-but-stays-below-its-50-day-average/)
- [AJC/AP: AI stocks wipe out Wall Street's weekly gain (Dec 4)](https://www.ajc.com/news/2026/12/sharp-drops-for-nvidia-and-other-ai-stocks-wipe-out-wall-streets-gain-for-the-week/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Monday 2026-12-07. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,065.45**
- Cash: $73,348.47
- Session P&L so far: -0.13% (new entries are blocked at -3.0%)
- Gross exposure: $45,894 (45% of equity, cap 150%)
- Net exposure: $+45,894 (+45%, cap +/-100%)
- Risk at stake (entry to stop): $2,041 (1.98% of equity, cap 4.0%) — 2.02% left for new plays
- Slots: 2 open + 2 resting entries of 8 — you may add at most 4 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 483.80 | +65 (+0.4%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 723.54 | +27 (+0.2%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 4 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 7 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| RBLX | long | 122 | 62.00 | limit | 57.80 | 70.40 | 2026-12-07 |
| DOCU | long | 99 | 87.00 | limit | 81.80 | 97.40 | 2026-12-07 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 169 | 53 | 103 | -0.07R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 70 | 37% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 35% of 206 brackets reached target first. Your Brier score is 0.228; saying 35% every time scores 0.227. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 483.80 (10:05 iex) | -0.3% | 485.35 | 484.05 / 482.50-487.36 | 13.28 (2.7%) | 432.75-488.53 | +5.0% / +9.6% | +2.4% | 2.7M |
| SPY | 723.55 (10:05 iex) | -0.6% | 728.08 | 724.81 / 722.08-725.64 | 15.57 (2.1%) | 686.75-763.04 | -0.8% / -3.4% | -0.0% | 59.1M |
| RBLX | 64.11 (10:05 iex) | +7.3% | 59.74 | 66.01 / 64.05-67.25 | 3.52 (5.9%) | 43.43-59.91 | +14.4% / +20.2% | +4.1% | 9.1M |
| DOCU | 92.55 (10:04 iex) | +4.8% | 88.28 | 89.74 / 88.29-93.15 | 4.52 (5.1%) | 74.15-93.34 | +12.0% / +14.7% | +9.4% | 2.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 723.55 (10:05 iex) | -0.6% | 728.08 | 724.81 / 722.08-725.64 | 15.57 (2.1%) | 686.75-763.04 | -0.8% / -3.4% | -0.0% | 59.1M |
| QQQ | 645.90 (10:04 iex) | -1.3% | 654.41 | 646.74 / 642.15-647.73 | 21.24 (3.2%) | 606.23-695.57 | -0.8% / -6.3% | +0.5% | 56.8M |
| IWM | 274.01 (10:05 iex) | -0.6% | 275.80 | 274.90 / 273.97-275.58 | 5.53 (2.0%) | 256.32-283.79 | +1.0% / -0.1% | +0.7% | 25.6M |
| DIA | 507.89 (10:03 iex) | +0.1% | 507.56 | 508.42 / 507.25-509.27 | 8.96 (1.8%) | 479.40-526.46 | -0.2% / -1.2% | -0.0% | 3.3M |
| TLT | 80.42 (10:05 iex) | -0.1% | 80.51 | 80.37 / 80.29-80.55 | 0.78 (1.0%) | 78.80-82.48 | +0.1% / +1.2% | -0.5% | 38.9M |
| GLD | 346.45 (10:05 iex) | -0.1% | 346.91 | 344.67 / 344.00-347.04 | 8.46 (2.4%) | 313.96-380.18 | +0.4% / -4.7% | +3.7% | 11.1M |
| USO | 138.49 (10:04 iex) | -0.1% | 138.58 | 139.07 / 138.45-139.24 | 4.72 (3.4%) | 132.28-149.41 | -1.4% / -7.1% | +0.6% | 3.5M |
| SMH | 422.37 (10:05 iex) | -4.2% | 440.79 | 423.78 / 415.88-425.00 | 29.55 (6.7%) | 393.88-516.65 | -4.1% / -16.0% | +0.2% | 12.4M |
| XLK | 157.83 (10:05 iex) | -1.9% | 160.81 | 157.84 / 156.32-158.09 | 6.87 (4.3%) | 148.09-176.49 | -1.9% / -10.3% | +0.4% | 15.9M |
| XLF | 56.60 (10:05 iex) | +0.3% | 56.45 | 56.80 / 56.58-56.91 | 1.01 (1.8%) | 54.42-59.08 | -1.0% / +0.7% | -1.2% | 38.7M |
| XLE | 63.37 (10:05 iex) | +0.7% | 62.91 | 63.24 / 63.01-63.62 | 1.29 (2.1%) | 59.55-64.97 | +1.0% / -2.3% | +2.0% | 30.4M |
| XLV | 185.46 (10:05 iex) | +0.0% | 185.38 | 186.26 / 185.03-186.52 | 3.66 (2.0%) | 176.71-191.33 | +0.6% / +3.5% | +0.6% | 12.1M |
| XLI | 168.00 (10:05 iex) | -1.6% | 170.65 | 168.95 / 167.65-169.02 | 3.63 (2.1%) | 155.70-173.03 | +2.6% / +1.9% | +3.1% | 8.6M |
| XLY | 117.58 (10:05 iex) | -2.0% | 119.95 | 118.45 / 117.50-118.46 | 2.78 (2.3%) | 112.03-122.22 | +0.8% / +3.7% | -0.0% | 8.5M |
| XLP | 93.06 (10:05 iex) | +0.5% | 92.62 | 93.53 / 93.08-93.61 | 1.45 (1.6%) | 88.87-93.75 | +1.4% / +5.3% | -0.1% | 20.1M |
| XLU | 44.23 (10:05 iex) | -0.4% | 44.41 | 44.41 / 44.24-44.46 | 0.59 (1.3%) | 42.63-44.91 | +1.6% / +4.5% | +1.6% | 21.9M |
| XLB | 52.10 (10:05 iex) | -0.9% | 52.59 | 52.55 / 52.11-52.79 | 1.04 (2.0%) | 48.21-53.38 | +2.2% / +3.1% | +0.8% | 11.4M |
| XLRE | 44.65 (10:04 iex) | +0.7% | 44.36 | 44.56 / 44.56-44.78 | 0.64 (1.4%) | 42.40-44.93 | +1.2% / +3.7% | +0.5% | 7.3M |
| XLC | 110.31 (10:05 iex) | +2.1% | 108.03 | 109.52 / 109.39-110.86 | 2.74 (2.5%) | 99.75-111.35 | +1.3% / +0.4% | +0.5% | 6.4M |
| KRE | 66.30 (10:05 iex) | -0.7% | 66.77 | 66.90 / 66.31-67.37 | 1.42 (2.1%) | 66.01-74.08 | -5.2% / -5.6% | -5.1% | 17.1M |
| XHB | 102.96 (10:05 iex) | -0.0% | 102.99 | 104.11 / 103.02-104.60 | 2.60 (2.5%) | 96.34-107.03 | +1.2% / +3.7% | -1.5% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 349.48 (10:05 iex) | +1.0% | 345.87 | 348.84 / 347.44-352.16 | 7.34 (2.1%) | 338.04-360.83 | -1.5% / +0.4% | -3.5% | 42.6M |
| MSFT | 456.36 (10:05 iex) | +1.4% | 450.00 | 457.08 / 452.14-460.17 | 16.35 (3.6%) | 446.13-547.22 | -10.1% / -12.8% | -8.7% | 27.5M |
| NVDA | 130.15 (10:05 iex) | -6.2% | 138.81 | 129.68 / 126.54-130.41 | 12.99 (9.4%) | 124.30-194.58 | -11.5% / -28.6% | -7.6% | 382.0M |
| AMZN | 255.29 (10:05 iex) | +0.3% | 254.52 | 255.99 / 254.72-257.85 | 10.39 (4.1%) | 235.96-275.34 | -1.9% / -0.5% | +0.2% | 45.1M |
| GOOGL | 289.90 (10:05 iex) | +1.7% | 285.17 | 290.53 / 287.37-291.76 | 12.08 (4.2%) | 262.53-304.73 | +0.0% / -8.3% | +3.8% | 37.3M |
| META | 646.65 (10:05 iex) | +3.3% | 625.70 | 638.99 / 637.32-659.18 | 25.31 (4.0%) | 558.68-655.75 | +0.8% / -5.4% | -0.5% | 14.9M |
| TSLA | 363.12 (10:05 iex) | -11.6% | 410.65 | 370.70 / 357.69-371.60 | 19.18 (4.7%) | 344.33-430.50 | +5.2% / +7.4% | +2.7% | 32.3M |
| AVGO | 307.64 (10:05 iex) | -3.0% | 317.18 | 306.62 / 300.75-308.94 | 19.87 (6.3%) | 278.00-369.82 | -3.6% / -6.0% | +1.5% | 31.1M |
| AMD | 425.30 (10:05 iex) | -5.7% | 451.14 | 425.74 / 417.72-428.17 | 42.32 (9.4%) | 370.40-594.00 | -5.9% / -15.0% | +6.3% | 43.2M |
| ORCL | 94.48 (10:05 iex) | -3.1% | 97.52 | 94.46 / 92.27-94.96 | 7.51 (7.7%) | 96.66-130.77 | -13.7% / -22.1% | -9.0% | 30.3M |
| NFLX | 58.80 (10:05 iex) | +1.4% | 57.98 | 58.12 / 58.02-58.95 | 1.94 (3.4%) | 56.56-64.56 | -4.4% / -10.5% | -4.8% | 37.1M |
| CRM | 185.53 (10:05 iex) | +2.9% | 180.23 | 184.30 / 183.29-186.40 | 9.99 (5.5%) | 167.88-220.00 | -9.4% / -18.2% | -9.1% | 8.8M |
| JPM | 315.97 (10:04 iex) | -0.6% | 317.85 | 317.06 / 315.97-318.17 | 7.87 (2.5%) | 309.18-347.20 | -3.1% / -4.4% | -1.6% | 6.7M |
| GS | 807.33 (10:05 iex) | -1.5% | 819.50 | 809.43 / 805.65-814.98 | 30.08 (3.7%) | 768.19-926.99 | -4.0% / -6.5% | +1.4% | 2.5M |
| BAC | 46.56 (10:05 iex) | -0.5% | 46.80 | 46.80 / 46.56-47.09 | 1.15 (2.5%) | 46.40-50.73 | -4.0% / -7.6% | -4.0% | 33.7M |
| XOM | 164.12 (10:05 iex) | +1.1% | 162.30 | 163.19 / 162.81-164.89 | 3.38 (2.1%) | 156.67-170.63 | -0.2% / -3.5% | +1.3% | 14.3M |
| CVX | 214.66 (10:05 iex) | +1.1% | 212.31 | 213.69 / 212.68-215.12 | 4.28 (2.0%) | 204.31-218.22 | +0.4% / -1.0% | -0.1% | 8.3M |
| LLY | 1,419.08 (10:05 iex) | -0.4% | 1,424.07 | 1,437.00 / 1,408.27-1,438.34 | 40.14 (2.8%) | 1,331.60-1,475.25 | +1.8% / +8.8% | +2.3% | 3.1M |
| UNH | 359.45 (10:04 iex) | -0.1% | 359.84 | 362.46 / 357.86-364.37 | 16.06 (4.5%) | 317.09-412.53 | -2.1% / -5.8% | +3.1% | 7.8M |
| JNJ | 267.90 (10:05 iex) | -0.1% | 268.29 | 270.35 / 268.08-270.93 | 6.21 (2.3%) | 262.61-288.81 | -2.0% / +0.6% | -2.6% | 8.3M |
| WMT | 126.34 (10:05 iex) | -0.3% | 126.76 | 127.99 / 126.34-128.45 | 2.84 (2.2%) | 123.03-133.19 | -0.9% / +5.2% | -4.8% | 24.2M |
| COST | 1,108.66 (10:03 iex) | +0.3% | 1,105.04 | 1,118.00 / 1,108.66-1,118.00 | 17.74 (1.6%) | 1,014.50-1,118.45 | +3.0% / +10.8% | +0.7% | 2.6M |
| HD | 355.31 (10:05 iex) | -0.4% | 356.79 | 359.96 / 354.85-360.00 | 8.67 (2.4%) | 328.15-363.36 | +2.6% / +10.6% | -0.8% | 5.1M |
| CAT | 565.76 (10:05 iex) | -3.5% | 586.44 | 567.09 / 563.10-573.00 | 25.33 (4.3%) | 508.11-613.57 | +2.7% / -12.7% | +4.4% | 3.6M |
| BA | 164.54 (10:05 iex) | -2.9% | 169.49 | 166.53 / 164.09-168.44 | 5.24 (3.1%) | 155.56-177.80 | +0.8% / -4.9% | +1.3% | 6.7M |
| DAL | 81.50 (10:04 iex) | -2.3% | 83.38 | 83.57 / 81.48-83.57 | 2.65 (3.2%) | 79.64-92.52 | -2.4% / +0.6% | -1.7% | 5.1M |
| UAL | 103.99 (10:04 iex) | -2.8% | 106.96 | 106.50 / 103.99-106.65 | 4.30 (4.0%) | 100.28-122.08 | -2.3% / -0.4% | -1.0% | 4.7M |

#### Today's biggest movers among 267 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SHOP | 155.39 (10:05 iex) | +9.7% | 141.67 | 149.00 / 148.48-156.13 | 8.29 (5.9%) | 122.83-152.59 | +0.5% / -7.8% | -0.1% | 6.9M |
| DASH | 179.62 (10:04 iex) | +4.8% | 171.39 | 172.90 / 170.60-181.66 | 7.18 (4.2%) | 151.59-183.82 | +1.2% / -4.5% | +2.1% | 5.0M |
| COIN | 95.53 (10:05 iex) | +4.6% | 91.32 | 90.75 / 90.32-95.53 | 7.89 (8.6%) | 90.67-139.75 | -20.1% / -38.5% | -14.7% | 9.7M |
| APP | 404.32 (10:04 iex) | +4.3% | 387.49 | 384.60 / 384.60-407.36 | 25.48 (6.6%) | 346.17-438.21 | -2.1% / +20.1% | -2.9% | 4.8M |
| JD | 26.12 (10:05 iex) | +3.9% | 25.14 | 25.91 / 25.91-26.33 | 0.87 (3.4%) | 24.82-29.34 | -5.3% / -5.1% | -8.1% | 10.2M |
| DXCM | 75.16 (10:05 iex) | +3.6% | 72.52 | 71.85 / 70.66-75.31 | 3.67 (5.1%) | 70.04-86.19 | -10.7% / -12.4% | -14.8% | 4.5M |
| SE | 71.50 (10:04 iex) | +3.6% | 69.02 | 68.59 / 68.52-72.61 | 3.06 (4.4%) | 62.39-85.16 | -2.0% / -14.3% | -0.1% | 7.0M |
| CSCO | 113.23 (10:05 iex) | +3.4% | 109.46 | 108.88 / 108.61-113.32 | 3.99 (3.6%) | 89.98-111.72 | +11.5% / +4.6% | +12.8% | 23.2M |
| SNDK | 91.89 (10:05 iex) | -10.3% | 102.46 | 93.77 / 88.28-93.87 | 11.38 (11.1%) | 67.02-126.38 | +5.3% / -29.9% | +20.0% | 121.4M |
| MU | 667.24 (10:05 iex) | -8.2% | 727.08 | 682.12 / 653.88-682.12 | 67.56 (9.3%) | 548.13-827.58 | +2.6% / -15.0% | +12.4% | 36.7M |
| GEV | 728.14 (10:05 iex) | -7.3% | 785.17 | 729.00 / 723.57-740.00 | 47.55 (6.1%) | 671.79-869.93 | +1.0% / -9.3% | +6.8% | 4.0M |
| STX | 504.58 (10:05 iex) | -7.1% | 543.12 | 513.79 / 495.33-514.20 | 48.75 (9.0%) | 432.04-614.00 | +4.1% / -16.2% | +6.6% | 4.8M |
| DELL | 330.00 (10:05 iex) | -7.1% | 355.17 | 333.96 / 318.88-334.80 | 32.71 (9.2%) | 265.00-387.49 | +6.7% / -17.6% | +12.1% | 10.4M |
| VRT | 179.45 (10:05 iex) | -6.3% | 191.54 | 177.15 / 176.66-182.28 | 15.56 (8.1%) | 160.03-214.37 | +0.2% / -10.1% | +7.2% | 6.7M |
| WDC | 296.49 (10:05 iex) | -6.1% | 315.64 | 299.24 / 290.08-300.84 | 25.93 (8.2%) | 244.64-344.62 | +6.4% / -9.6% | +8.1% | 7.3M |
| LRCX | 185.13 (10:05 iex) | -5.8% | 196.50 | 189.09 / 183.45-190.51 | 16.56 (8.4%) | 171.26-241.22 | -5.3% / -21.7% | +2.1% | 13.4M |
