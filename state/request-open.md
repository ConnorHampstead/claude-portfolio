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

I've finished the research: 22 lookups across the tape, the copper tariff at its White House source, the Iran oil report, Fed minutes, claims, ORCL/OpenAI, CCL, KRE, homebuilders and FCX prices. Writing the brief now.

# Pre-market brief: Thursday 2026-12-31, 09:05 ET / 15:05 Stockholm (ET+6)

**Summary:** No new trades today. I'm holding the ORCL short as submitted and cancelling the CCL limit, because a fill today would most likely come from the Iran/oil risk, which was not part of its thesis. Nothing reaches a positive expected value on my own numbers: the two fresh catalysts already moved prices before the open, and the trend shorts are stretched and crowded. The FCX decision waits for the post-open review.

## 1. Tape

**Yesterday:** stocks fell for a third straight day. The S&P 500 closed −0.84% at 7,331, the Dow lost 0.98% and closed below 50,000, the Russell fell about 1.5%, and 86% of S&P stocks were down. Most of the drop came before the 14:00 ET Fed minutes. The minutes showed nearly all participants expect further gradual hikes, which supports pricing of two to three hikes in 2027. The Fed raised rates to 4.00–4.25% in December.

**Overnight, two new shocks:**
- **Copper tariff.** A White House proclamation dated Dec 30 puts a 15% tariff on refined copper imports from Jan 1, 2027, rising to 30% on Jan 1, 2028.
  - COMEX copper rose as much as 16% to $6.36, then faded to about +8% ($5.93) by the US morning.
  - FCX touched 56.90 pre-market and is now 55.20 (+10.3%).
- **Iran.** The NYT reported that the White House is weighing a new round of strikes on Iran. "No final decision" has been made.
  - Oil is up 4–6%: WTI about $80.6–80.8, Brent about $88.8.
  - The Houthis say they are escalating attacks on Saudi energy sites.
  - Saxo's Ole Hansen says thin holiday trading amplified the move.

**Rates and dollar:** the 10-year is +8bp at 5.13–5.14%, on course for its first year-end close above 5.1% since 2000. The 2-year is 4.81–4.90%. The dollar index is above 107.2, a 22-month high.

**Futures:** about −0.4 to −0.5%. SPY is 727.80 (−0.2% on the IEX print) and TLT is 78.48 (−0.9%), below its 20-day low of 79.14.

**Regime:** risk-off, driven by rates, in a thin last session of the year before a holiday. The short side has the macro edge, but the obvious expressions are already extended or have gapped before the open.

## 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| Wed 14:00 | Wed 20:00 | FOMC minutes (Dec) | Released. Nearly all expect further gradual hikes. Stocks closed −0.84%; yields up again today | ORCL (beta), TLT pass |
| 08:30 | 14:30 | Initial jobless claims (w/e Dec 26) | **188K vs 190K est.**, prior revised to 182K. Continuing claims 1.637M. No visible reaction; yields were already higher on oil | none directly |
| overnight | overnight | Copper Sec. 232 proclamation (dated Dec 30), effective Jan 1 | 15% now, 30% from 2028. Commerce to propose derivative products "in coming weeks" | FCX pass / review |
| overnight | overnight | NYT: White House weighing new Iran strikes | Unconfirmed decision; oil +4–6% | CCL (cancelled), XLE/UAL passes |
| likely 14:00 | 20:00 | Bond market early close (customary on Dec 31; I didn't verify it for this year) | | TLT |
| Fri Jan 1 | | US markets closed | The harness clears resting entries tonight | all |

## 3. Open positions and resting entries

**ORCL short, 118.33 (stop 124.30, target 108.40). Session 3 of 10. Last 112.62. Hold.**
- **Invalidation not met.** I found no OpenAI refutation with figures; the latest reporting I found is from Dec 29–30 and centres on the reported $15.7B Broadcom chip-financing arrangement and OpenAI's Q4 cash burn.
- The latest funding round I can find is still the March 31, 2026 round at $852B. Nothing at or above $1.25T has been announced.
- I found no FT correction.
- Oracle has no binary event of its own before Monday's session (its next earnings are about mid-March).
- The bracket stays as submitted.

**CCL long limit 28.90 (stop 27.55, target 30.45): cancel.**
- CCL is 29.65 pre-market (−1.9%), weighed down by the oil spike.
- To fill today it would need a −4.4% day. The likeliest route to that is the Iran strikes actually happening and oil jumping again. That is a fresh fuel-cost and geopolitical driver that wasn't part of the Cuba-pullback thesis; in March 2026, CCL fell 10.7% in a day on Gulf escalation.
- If it filled, it would fill in exactly the scenario where a bounce to 30.45 is least likely. The level no longer describes the trade I want.
- The harness clears the order tonight anyway, so this only removes today's fill risk. I'm logging it in `passed` so the cancellation is scored.

## 4. New plays

None. No candidate reached a probability above the base rate that I could defend (section 6).

## 5. Both sides

**Best long: FCX (copper tariff).**
- **Catalyst:** the White House fact sheet and proclamation, dated Dec 30.
- **Thesis:** FCX's US cathode sells at COMEX prices, so a structural 15% (then 30%) premium over LME is direct margin.
- **Earnings:** Jan 27, 2027 per Investing.com; Jan 22 was last year's pattern. Either way it's outside rule 8.
- **Already moved:** +10.3% at 55.20, about 3.2 ATR, above its 20-day high of 54.75. Investing.com showed 54.88 at 08:34. COMEX copper has already given back half its overnight spike (+16% → +8%) in thin trade.
- **Levels:** market about 55.20, stop 51.90 (below the gap midpoint of about 52.6, roughly 2 ATR), target 61.80 (2R).
- **P = 0.30, so EV −0.10R. Passed.** It goes to the review with conditions (section 7).

**Best short: TLT (rates breakout).**
- **Catalyst:** the hawkish minutes (Dec 30) plus the oil-driven rise in yields today. The 10-year is at 5.14%.
- **Yesterday's condition was met:** TLT closed at 79.17, below 79.27.
- **The 78.95 sell stop is pre-empted:** pre-market is already 78.48.
- **Levels:** market about 78.48, stop 79.30 (above the prior close and the 20-day low; 1% away, which is the minimum for the 0.5% tier), target 76.84 (2R).
- **P = 0.32, so EV −0.04R.** Yesterday I said it needed P above 0.34.
  - The gap is already 1.3 ATR.
  - Today's leg rests on an unconfirmed Iran report that could flip into a flight to safety.
  - Yields at 25-year highs draw buyers at the start of the year.
- **Passed.**

## 6. Passing on

- **FCX long:** as above. A gap of more than 3 ATR on a thin holiday tape, with the underlying copper already fading. P 0.30, EV −0.10R.
- **TLT short:** as above. EV −0.04R.
- **XLE long (Iran oil):** limit 62.90 / stop 61.20 / target 66.30, P 0.30, EV −0.10R.
  - It rests on a single-sourced NYT report of a decision not yet made, and on a holiday premium.
  - EIA showed a 5M-barrel build against an expected draw.
  - XLE is already at its 20-day high of 63.81.
- **UAL short (fuel):** market 106.91 / stop 111.00 / target 98.70, P 0.30, EV −0.10R.
  - It's the same headline coin-flip in reverse.
  - I didn't verify the earnings date this session; mid-January is typical, which would be outside 7 days.
- **KRE short:** sell stop 59.30 / stop 61.40 / target 55.10, P 0.28, EV −0.16R.
  - It has fallen 11–12 days straight and is at a 20-year low against the S&P.
  - Reported short interest is 137–202% of shares outstanding. The sources disagree on the figure, but either way the trade is crowded and squeeze risk is high.
- **XHB short:** sell stop 92.40 / stop 95.40 / target 86.40, P 0.28, EV −0.16R.
  - The mortgage-rate story is right, but XHB is already −11% from its 20-day high in 20 sessions, at the 20-day low.
- **CCL long limit (cancelled):** 28.90 / 27.55 / 30.45, P 0.40, EV −0.14R. It would fill into the oil and Iran risk.
- **SPY / QQQ short:** broad tape is weak, but SPY is still +1.2% above its 20-day average. A stop above the 20-day high gives about 2R to a −4% target at roughly base-rate P. No edge.

## 7. For the post-open review

- **FCX:**
  - **If** at 10:00 ET it is at or above 54.75 (old 20-day high), has held above its first-30-minute low, and COMEX copper is still at or above +7%: buy at market, stop 51.90, target about 2R (≈61.6–62), **only if** the review can justify P ≥ 0.36 (for example, analyst upgrades citing the COMEX premium).
  - **If** it is below 54.75, or copper is under +6%: do nothing. No fade short either; I'm not fighting an enacted policy.
- **TLT:** no action unless it has reversed above 79.17 (then the breakdown failed; note it for Monday) or is at or below 78.00 with the 10-year at or above 5.18% (still pass; extended).
- **ORCL:** hold unless one of the three recorded invalidations has happened.
- **Daily loss limit:** check the session P&L against −3%. Currently +0.07%.
- **For Monday Jan 4:** re-look at FCX only on a pullback that holds above 54.75 in the first sessions of tariff enforcement. Re-look at CCL only if oil gives back today's spike and CCL is at or below 29.00 with no Iran strike.

## 8. Book state

- **Exposure:** after cancelling CCL, gross is about 9% and net about −9% of equity (caps 150% / ±100%).
- **Risk and slots:** about 0.49% of equity at stake (cap 4%), with 1 of 8 slots used.

```json
{
  "date": "2026-12-31",
  "no_trade": true,
  "session_note": "Risk-off/rates-led thin year-end tape (10Y 5.14% after hawkish minutes, oil +5% on unconfirmed NYT Iran-strike report, copper tariff gap). Fresh catalysts already priced pre-market (FCX +3 ATR, copper fading), trend shorts extended/crowded; nothing above base-rate P. Would act: FCX holding >=54.75 at 10:00 with COMEX >=+7% and P>=0.36 (review), or a TLT setup with P>0.34 at 2R.",
  "plays": [],
  "manage": [
    {
      "ticker": "CCL",
      "action": "close",
      "reason": "Cancel resting entry: a fill at 28.90 today would most likely come on an Iran strike/oil spike (new fuel-cost driver outside the Cuba-pullback thesis); level no longer describes the trade wanted. Harness clears it tonight anyway."
    }
  ],
  "passed": [
    {
      "ticker": "FCX",
      "direction": "long",
      "entry_type": "market",
      "entry": 55.20,
      "stop": 51.90,
      "targets": [61.80],
      "p_target_first": 0.30,
      "reason": "Verified catalyst (WH proclamation Dec 30, 15% refined-copper tariff from Jan 1), but +10.3% gap is ~3.2 ATR and COMEX copper already faded from +16% to +8% in thin trade. EV -0.10R. Deferred to review with conditions."
    },
    {
      "ticker": "TLT",
      "direction": "short",
      "entry_type": "market",
      "entry": 78.48,
      "stop": 79.30,
      "targets": [76.84],
      "p_target_first": 0.32,
      "reason": "Hawkish minutes + 10Y 5.14%; my 78.95 trigger was pre-empted by a 1.3-ATR pre-market gap on an unconfirmed Iran headline that could flip to flight-to-safety. P below the 0.34 needed at 2R. EV -0.04R."
    },
    {
      "ticker": "XLE",
      "direction": "long",
      "entry_type": "limit",
      "entry": 62.90,
      "stop": 61.20,
      "targets": [66.30],
      "p_target_first": 0.30,
      "reason": "Oil +5% on single-sourced NYT report of a strike decision not yet made, amplified by thin holiday trade; EIA build; XLE at 20d high. EV -0.10R."
    },
    {
      "ticker": "UAL",
      "direction": "short",
      "entry_type": "market",
      "entry": 106.91,
      "stop": 111.00,
      "targets": [98.70],
      "p_target_first": 0.30,
      "reason": "Fuel-cost short on the same unconfirmed Iran headline; coin-flip on whether strikes happen. Earnings date not verified this session. EV -0.10R."
    },
    {
      "ticker": "KRE",
      "direction": "short",
      "entry_type": "stop",
      "entry": 59.30,
      "stop": 61.40,
      "targets": [55.10],
      "p_target_first": 0.28,
      "reason": "Rates/flat-curve story right but 11-12 straight down days, 20-year relative low, reported short interest 137-202% of shares: crowded, squeeze risk. EV -0.16R."
    },
    {
      "ticker": "XHB",
      "direction": "short",
      "entry_type": "stop",
      "entry": 92.40,
      "stop": 95.40,
      "targets": [86.40],
      "p_target_first": 0.28,
      "reason": "Mortgage rates ~7.2-7.45% with 10Y at 25-year high, but already -11% from 20d high in 20 sessions; breakdown entry is extended. EV -0.16R."
    },
    {
      "ticker": "CCL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 28.90,
      "stop": 27.55,
      "targets": [30.45],
      "p_target_first": 0.40,
      "reason": "Cancelled resting entry: fill would come on Iran/oil escalation, a new adverse driver outside the Cuba-pullback thesis. Scored here for the record. EV -0.14R."
    }
  ]
}
```

Sources:
- [White House fact sheet: copper refining tariff (Dec 30, 2026)](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-donald-j-trump-addresses-national-security-risks-by-protecting-the-american-copper-refining-industry/)
- [White House proclamation: copper imports](https://www.whitehouse.gov/presidential-actions/2026/12/further-strengthening-actions-taken-to-adjust-imports-of-copper-into-the-united-states/)
- [Benzinga via NewsBreak: FCX, SCCO rally on copper tariff](https://www.newsbreak.com/benzinga-520061/5100398429544-trump-imposes-15-tariff-on-refined-copper-imports-rate-set-to-double-in-2028-freeport-mcmoran-southern-copper-rally-overnight)
- [SMM: COMEX/LME/SHFE copper surge](https://news.metal.com/newscontent/U4DYJN5I4YEZ2XSUXN4WABQ5IEJMS46HWSJ3VCA-will-tariffs-rewrite-coppers-yearly-chart-comex-lme-and-shfe-copper-all-surge-on-the-last-trading-day)
- [TradingKey: futures slide, copper miners surge](https://www.tradingkey.com/analysis/stocks/us-stocks/262366644-us-equity-futures-slide-copper-tariffs-effect-domestic-miners-surge-tradingkey)
- [Investing.com: FCX quote (pre-market 54.88 at 08:34; earnings Jan 27, 2027)](https://www.investing.com/equities/freeport-mcm)
- [GuruFocus: FCX premarket on copper tariff](https://www.gurufocus.com/news/9276689/why-is-freeportmcmoran-fcx-stock-up-in-premarket-trading-today-trumps-copper-tariff)
- [Irish Times: oil jumps 5% on Iran strike report](https://www.irishtimes.com/business/markets/2026/12/31/oil-prices-jump-5-amid-reports-us-is-weighing-new-iran-strikes/)
- [Invezz: oil +6% on Iran report](https://invezz.com/news/2026/12/31/oil-prices-jump-6-after-report-says-trump-seriously-weighing-fresh-iran-strikes/)
- [CNBC: 10-year above 5.1% as oil rallies](https://cnbc.com/2026/12/31/treasury-yields-iran-war.html)
- [investingLive: Morning Kickstart Dec 31](https://investinglive.com/technical-analysis/morning-kickstart-stocks-under-pressure-as-2026-winds-down-copper-and-bitcoin-surge/)
- [investingLive: initial claims 188K vs 190K](https://investinglive.com/news/us-initial-jobless-claims-188k-vs-190k-estimate/)
- [The Company Chronicle: claims 188K, continuing 1.637M](https://thecompanychronicle.com/story/jobless-claims-188000-continuing-1637000-december-31-2026)
- [Yahoo live blog Dec 30: Fed minutes, multiple 2027 hikes](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-30-dow-sp-500-nasdaq-123530806.html)
- [investingLive: Americas wrap Dec 30, hawkish minutes](https://investinglive.com/news/investinglive-americas-fx-news-wrap-30-dec-it-s-a-wrap-hawkish-fed-minutes-add-to-stock-market-woes/)
- [FinanceInTime: third straight loss before minutes](https://financeintime.com/news/2026/12/30/wall-street-was-already-falling-for-a-third-day-when-the-fed-minutes-arrived)
- [Benzinga: Oracle/Broadcom $15.7B financing](https://www.benzinga.com/markets/tech/26/12/64509674/oracle-stock-slips-as-reported-15-7-billion-broadcom-deal-highlights-openai-exposure)
- [FX Leaders: Oracle AI debt, Dec 29](https://www.fxleaders.com/news/2026/12/29/investors-weigh-on-oracles-massive-ai-debt-and-cash-flow-while-orcl-stock-tests-115/)
- [Yahoo: OpenAI $852B round (Mar 2026)](https://finance.yahoo.com/sectors/technology/article/openai-valued-at-852-billion-in-latest-funding-round-ahead-of-ipo-213943098.html)
- [24/7 Wall St: regional banks' worst month since 2023](https://247wallst.com/investing/2026/12/30/regional-bank-stocks-are-having-their-worst-month-since-the-2023-banking-crisis/)
- [Kalkine: KRE record losing streak](https://kalkine.com/news/financial/why-did-the-regional-bank-etf-kre-fall-for-a-record-11-straight-sessions-shedding-125)
- [Gator Capital: December bank selloff](https://gatorcapital.substack.com/p/december-selloff-in-bank-stocks-doesnt)
- [HeyTheo: mortgage rates December 2026](https://heytheo.io/blog/mortgage-rates-december-2026-fed-hike-homebuilders)
- [Kalkine: homebuilders and 2027 mortgage rates](https://kalkine.com/news/real-estate/will-home-sales-fall-again-in-2027-with-mortgage-rates-near-7-what-it-means-for-homebuilders-nysearcaxhb)
- [Yahoo/Fool: Carnival sank on Gulf war (Mar 2026)](https://www.fool.com/investing/2026/03/02/why-carnival-corporation-stock-sank-today/)
- [Swissinfo/Bloomberg: oil jolt weighs on stocks and bonds](https://www.swissinfo.ch/eng/oil-jolt-weighs-on-stocks-and-bonds-into-year-end:-markets-wrap/92616744)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-31. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,446.43**
- Cash: $112,849.39
- Session P&L so far: +0.12% (new entries are blocked at -3.0%)
- Gross exposure: $9,406 (9% of equity, cap 150%)
- Net exposure: $-9,406 (-9%, cap +/-100%)
- Risk at stake (entry to stop): $501 (0.48% of equity, cap 4.0%) — 3.52% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.33 | 111.97 | +534 (+5.4%) | -9% | 124.30 | 108.40 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **ORCL**, opened 2026-12-29 (session 3 of at most 10), submitted with stop 124.3 and target 108.4, P 40%. Thesis: ORCL ran about 30% in two weeks (92 to 126) after its Dec 14 results, partly on the funding worry easing. A report that its largest customer is missing targets hits the backlog-funding question directly; a half-gap bounce should fail and give back part of the post-earnings extension toward 108. Invalidation: OpenAI publicly refutes the report with figures (e.g. Q4 revenue met plan), an OpenAI funding round is announced closing at or above $1.25T, or the FT corrects or retracts the story.

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 228 | 62 | 137 | -0.08R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 10 | 30% |
| 30%-35% | 100 | 33% |
| 35%-40% | 108 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 6 | 17% |
| 50%-60% | 1 | 100% |

Base rate: 32% of 253 brackets reached target first. Your Brier score is 0.219; saying 32% every time scores 0.219.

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
| ORCL | 111.93 (10:05 iex) | -1.3% | 113.42 | 112.87 / 111.67-113.76 | 5.72 (5.0%) | 92.27-126.00 | +4.0% / -2.2% | -3.9% | 36.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 726.55 (10:05 iex) | -0.4% | 729.61 | 728.31 / 724.81-729.18 | 11.01 (1.5%) | 685.53-740.47 | +1.2% / -0.7% | +0.1% | 51.2M |
| QQQ | 666.03 (10:05 iex) | -0.5% | 669.63 | 668.31 / 664.06-669.53 | 14.10 (2.1%) | 625.25-683.49 | +1.7% / +0.1% | +0.1% | 41.7M |
| IWM | 260.23 (10:05 iex) | -0.8% | 262.45 | 261.71 / 259.85-262.24 | 4.04 (1.5%) | 255.45-277.13 | -1.6% / -3.2% | -1.2% | 22.3M |
| DIA | 496.18 (10:02 iex) | -0.5% | 498.80 | 497.05 / 495.29-497.64 | 6.32 (1.3%) | 474.51-512.99 | +0.2% / -1.6% | +0.3% | 2.6M |
| TLT | 78.37 (10:05 iex) | -1.0% | 79.17 | 78.27 / 78.16-78.39 | 0.53 (0.7%) | 79.14-82.08 | -1.4% / -1.4% | -0.9% | 31.1M |
| GLD | 328.77 (10:05 iex) | +2.0% | 322.23 | 327.99 / 327.10-328.82 | 5.69 (1.8%) | 321.58-352.91 | -4.3% / -7.5% | -2.3% | 8.1M |
| USO | 137.40 (10:04 iex) | +5.4% | 130.31 | 136.17 / 136.10-137.44 | 3.80 (2.9%) | 126.79-146.56 | -4.0% / -9.5% | -8.6% | 2.3M |
| SMH | 434.02 (10:04 iex) | -0.7% | 437.14 | 435.06 / 432.39-437.60 | 18.52 (4.2%) | 408.18-472.50 | -0.7% / -6.9% | -1.5% | 8.7M |
| XLK | 164.58 (10:04 iex) | -0.4% | 165.25 | 164.73 / 163.80-165.29 | 4.34 (2.6%) | 151.71-169.67 | +2.0% / -1.4% | +0.3% | 11.2M |
| XLF | 55.18 (10:05 iex) | -0.5% | 55.43 | 55.34 / 55.10-55.41 | 0.70 (1.3%) | 52.29-57.34 | +0.5% / -1.2% | +0.3% | 36.3M |
| XLE | 63.02 (10:05 iex) | +0.6% | 62.67 | 63.31 / 62.81-63.40 | 1.17 (1.9%) | 56.33-63.81 | +2.9% / -0.2% | +2.0% | 29.1M |
| XLV | 180.35 (10:04 iex) | -0.2% | 180.70 | 180.24 / 180.13-180.59 | 2.45 (1.4%) | 172.85-185.79 | +0.3% / -0.5% | +1.2% | 9.9M |
| XLI | 166.21 (10:05 iex) | -1.0% | 167.89 | 167.15 / 165.98-167.37 | 2.48 (1.5%) | 157.79-172.47 | +1.0% / +1.1% | +0.9% | 7.6M |
| XLY | 116.74 (10:05 iex) | -0.8% | 117.68 | 117.29 / 116.36-117.51 | 1.69 (1.4%) | 112.24-121.54 | +0.5% / +0.4% | -0.3% | 6.4M |
| XLP | 87.97 (10:04 iex) | -0.2% | 88.10 | 88.00 / 87.78-88.10 | 1.18 (1.3%) | 86.06-92.81 | -1.0% / -1.2% | +0.2% | 13.7M |
| XLU | 42.95 (10:03 iex) | -0.1% | 43.00 | 42.94 / 42.83-42.98 | 0.59 (1.4%) | 41.33-44.54 | -0.0% / +0.1% | -0.2% | 19.7M |
| XLB | 49.26 (10:04 iex) | +0.3% | 49.13 | 49.45 / 49.19-49.53 | 0.79 (1.6%) | 46.95-52.53 | -1.1% / -3.0% | +0.5% | 10.9M |
| XLRE | 44.09 (10:05 iex) | -0.5% | 44.29 | 44.09 / 43.98-44.16 | 0.55 (1.2%) | 42.71-45.29 | +0.9% / +2.1% | +0.1% | 6.4M |
| XLC | 113.93 (10:05 iex) | -0.5% | 114.50 | 114.04 / 113.58-114.27 | 2.01 (1.8%) | 106.66-118.09 | +2.2% / +6.2% | -1.5% | 6.2M |
| KRE | 59.57 (10:05 iex) | -0.9% | 60.10 | 59.95 / 59.42-60.12 | 1.01 (1.7%) | 59.42-68.84 | -3.8% / -11.1% | -0.8% | 24.1M |
| XHB | 92.02 (10:05 iex) | -1.6% | 93.52 | 92.78 / 91.87-93.32 | 1.89 (2.0%) | 93.38-104.44 | -4.6% / -6.2% | -1.4% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 338.75 (10:05 iex) | -0.4% | 339.98 | 339.98 / 337.05-340.23 | 6.07 (1.8%) | 323.20-354.70 | -0.5% / -1.6% | -0.5% | 40.7M |
| MSFT | 459.43 (10:05 iex) | -0.6% | 462.17 | 461.39 / 458.46-462.60 | 11.16 (2.4%) | 418.67-478.22 | +2.0% / -5.9% | +0.7% | 24.7M |
| NVDA | 136.26 (10:05 iex) | -0.3% | 136.67 | 135.44 / 135.18-136.63 | 6.45 (4.7%) | 118.25-153.43 | +0.8% / -15.9% | +1.3% | 249.9M |
| AMZN | 269.73 (10:05 iex) | -0.8% | 271.84 | 271.65 / 268.65-271.97 | 5.71 (2.1%) | 245.56-275.60 | +3.8% / +5.1% | -0.4% | 36.9M |
| GOOGL | 280.90 (10:05 iex) | -0.4% | 282.05 | 280.50 / 280.32-281.88 | 7.93 (2.8%) | 259.00-299.70 | -0.0% / -2.4% | -2.7% | 30.6M |
| META | 700.49 (10:05 iex) | -0.7% | 705.19 | 704.09 / 696.11-705.05 | 22.11 (3.1%) | 621.97-744.64 | +3.1% / +8.7% | -3.7% | 13.2M |
| TSLA | 388.16 (10:05 iex) | +0.2% | 387.54 | 387.44 / 384.56-391.66 | 13.13 (3.4%) | 343.60-430.50 | +1.6% / +0.8% | -1.2% | 31.3M |
| AVGO | 391.02 (10:05 iex) | -0.7% | 393.69 | 391.18 / 388.33-391.58 | 16.84 (4.3%) | 300.20-405.65 | +9.0% / +15.3% | +1.2% | 32.1M |
| AMD | 466.84 (10:05 iex) | -1.3% | 473.05 | 469.51 / 464.00-473.77 | 27.73 (5.9%) | 402.69-515.64 | +2.9% / -1.8% | -0.5% | 22.7M |
| ORCL | 111.93 (10:05 iex) | -1.3% | 113.42 | 112.87 / 111.67-113.76 | 5.72 (5.0%) | 92.27-126.00 | +4.0% / -2.2% | -3.9% | 36.3M |
| NFLX | 61.75 (10:05 iex) | -0.9% | 62.28 | 62.08 / 61.61-62.20 | 1.85 (3.0%) | 57.93-65.75 | +1.7% / +0.6% | -1.5% | 39.6M |
| CRM | 152.56 (10:03 iex) | -0.3% | 152.95 | 152.70 / 152.12-153.07 | 4.76 (3.1%) | 152.72-196.02 | -7.5% / -21.8% | -1.1% | 10.2M |
| JPM | 306.42 (10:00 iex) | -0.6% | 308.22 | 307.58 / 306.05-307.77 | 5.35 (1.7%) | 288.09-329.91 | +0.1% / -4.5% | +0.2% | 8.2M |
| GS | 799.78 (10:05 iex) | -0.4% | 803.22 | 797.78 / 795.67-802.40 | 17.06 (2.1%) | 770.09-859.20 | -0.8% / -5.3% | -1.0% | 1.9M |
| BAC | 46.47 (10:05 iex) | -0.5% | 46.70 | 46.55 / 46.38-46.67 | 0.88 (1.9%) | 43.55-49.02 | +0.7% / -3.2% | +0.4% | 42.4M |
| XOM | 162.69 (10:05 iex) | +0.5% | 161.81 | 163.59 / 162.02-163.59 | 3.17 (2.0%) | 145.68-165.60 | +2.5% / -1.8% | +2.0% | 13.2M |
| CVX | 214.48 (10:05 iex) | +0.6% | 213.12 | 215.06 / 213.27-215.39 | 4.16 (2.0%) | 190.45-217.83 | +3.0% / +0.0% | +2.3% | 7.5M |
| LLY | 1,336.30 (10:04 iex) | -0.2% | 1,339.25 | 1,336.93 / 1,334.65-1,345.26 | 25.74 (1.9%) | 1,285.35-1,451.26 | -1.8% / -2.1% | +1.3% | 2.6M |
| UNH | 349.70 (10:05 iex) | +0.1% | 349.50 | 348.50 / 348.12-351.00 | 8.30 (2.4%) | 325.25-370.14 | -0.2% / -6.0% | +1.6% | 5.6M |
| JNJ | 257.89 (10:05 iex) | -0.0% | 257.93 | 257.55 / 256.90-258.01 | 4.52 (1.8%) | 249.91-271.12 | -0.7% / -3.3% | +1.4% | 6.8M |
| WMT | 123.45 (10:05 iex) | +0.1% | 123.30 | 123.50 / 123.02-123.61 | 2.02 (1.6%) | 118.28-128.49 | -0.3% / -1.1% | +0.3% | 21.8M |
| COST | 1,053.56 (09:56 iex) | -0.0% | 1,053.83 | 1,055.21 / 1,051.56-1,055.42 | 16.06 (1.5%) | 997.06-1,118.45 | -0.3% / +1.1% | +0.6% | 2.1M |
| HD | 318.56 (10:02 iex) | -1.8% | 324.49 | 322.00 / 317.10-322.97 | 5.67 (1.7%) | 323.23-363.36 | -4.2% / -4.1% | -1.8% | 3.8M |
| CAT | 571.08 (10:00 iex) | -0.5% | 574.12 | 573.50 / 569.03-575.82 | 16.37 (2.9%) | 528.00-604.67 | +1.1% / -3.1% | -0.0% | 2.8M |
| BA | 158.96 (10:05 iex) | -1.0% | 160.59 | 159.43 / 158.80-160.00 | 3.65 (2.3%) | 147.97-177.80 | -0.1% / -4.3% | -0.3% | 7.7M |
| DAL | 81.80 (10:05 iex) | -3.2% | 84.47 | 82.60 / 81.20-82.68 | 2.40 (2.8%) | 78.04-87.09 | +2.7% / +1.6% | +2.6% | 5.4M |
| UAL | 105.24 (10:05 iex) | -4.3% | 109.94 | 106.32 / 104.69-106.91 | 3.85 (3.5%) | 98.68-114.00 | +3.0% / +2.5% | +4.7% | 3.5M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| FCX | 57.03 (10:05 iex) | +14.0% | 50.03 | 55.80 / 55.50-57.50 | 1.60 (3.2%) | 47.10-54.75 | -2.5% / -10.2% | -1.5% | 12.1M |
| MSTR | 67.03 (10:05 iex) | +7.4% | 62.42 | 66.22 / 66.00-67.67 | 4.23 (6.8%) | 51.65-86.36 | -1.4% / -34.4% | +1.5% | 37.6M |
| COIN | 97.25 (10:05 iex) | +4.2% | 93.30 | 96.68 / 95.75-98.71 | 5.23 (5.6%) | 84.70-111.72 | -3.8% / -21.8% | -3.9% | 9.9M |
| DDOG | 207.57 (10:05 iex) | +2.5% | 202.44 | 204.21 / 203.41-210.96 | 10.44 (5.2%) | 163.21-209.75 | +6.8% / +2.0% | +3.0% | 5.4M |
| AA | 35.23 (10:05 iex) | +2.4% | 34.40 | 35.47 / 35.01-35.79 | 1.11 (3.2%) | 33.27-38.12 | -3.8% / -7.9% | -4.7% | 4.3M |
| SNOW | 314.24 (10:04 iex) | +2.4% | 306.89 | 308.80 / 308.26-316.11 | 12.43 (4.0%) | 262.36-317.99 | +5.7% / +4.6% | +4.2% | 6.3M |
| MPC | 383.95 (10:04 iex) | +2.1% | 376.13 | 382.00 / 380.64-385.25 | 10.80 (2.9%) | 329.01-386.64 | +3.8% / -3.0% | +2.4% | 2.6M |
| VLO | 382.67 (10:04 iex) | +2.0% | 375.14 | 380.00 / 378.27-384.17 | 10.97 (2.9%) | 322.63-378.51 | +6.2% / +3.4% | +2.6% | 2.6M |
| NCLH | 17.20 (10:05 iex) | -4.3% | 17.97 | 17.54 / 17.17-17.59 | 0.72 (4.0%) | 17.34-19.65 | -2.8% / +1.3% | -2.3% | 15.0M |
| AAL | 11.86 (10:05 iex) | -4.2% | 12.37 | 12.07 / 11.86-12.11 | 0.43 (3.5%) | 11.22-13.07 | +1.2% / -1.9% | +2.8% | 48.9M |
| CCL | 29.17 (10:05 iex) | -3.5% | 30.23 | 29.65 / 29.04-29.73 | 0.95 (3.2%) | 28.02-31.77 | +2.1% / +4.3% | -1.0% | 19.2M |
| LUV | 42.37 (10:04 iex) | -3.2% | 43.76 | 42.58 / 42.15-42.99 | 1.52 (3.5%) | 40.43-47.49 | +1.2% / -0.4% | +5.6% | 5.1M |
| CARR | 47.83 (10:05 iex) | -3.2% | 49.40 | 48.80 / 47.62-48.92 | 1.33 (2.7%) | 47.27-57.16 | -4.0% / -6.8% | -0.9% | 8.1M |
| W | 91.13 (10:05 iex) | -2.9% | 93.87 | 92.48 / 91.11-92.54 | 4.22 (4.5%) | 88.21-101.91 | -1.7% / -9.5% | -4.0% | 2.1M |
| SNAP | 5.75 (10:05 iex) | -2.5% | 5.90 | 5.83 / 5.75-5.88 | 0.27 (4.6%) | 5.09-6.03 | +6.3% / +7.0% | +0.3% | 27.9M |
| AFRM | 64.45 (10:02 iex) | -2.5% | 66.08 | 65.46 / 64.13-65.79 | 2.62 (4.0%) | 60.13-70.97 | +0.4% / -0.5% | -0.8% | 4.0M |
