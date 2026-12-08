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

# Pre-market brief: Tuesday 2026-12-08, 09:05 ET (15:05 Stockholm, ET +6h)

I'm opening no new positions today. Nothing in the book changes either: AMGN, RBLX and SPY keep their brackets as submitted and the DOCU 87.00 limit stays resting. None of the recorded invalidations has happened. I found four candidates: two analyst actions (LYFT short, CMCSA long) and two earnings or guidance gaps (TOL, T). On my own numbers all four come out at zero or negative expected value. They go to the shadow book with levels. This brief used about 35 searches and page fetches.

## 1. Tape

**Monday (Dec 7):**
- The S&P 500 fell 1%, the Nasdaq 1.5% and the Dow 0.7%, the S&P's second straight loss. The main indexes hit their lowest levels since late November.
- NVDA fell more than 5% on three items: a board probe, a delayed 10-Q and a shareholder suit over the board bringing back Jensen Huang.
- TSLA fell 10% after merger talks with SpaceX ended.

**This morning:**
- Futures are slightly up (CNBC at 08:58 ET): S&P +0.2%, Nasdaq-100 +0.4%, Dow +0.1%. Chips are leading the bounce (NVDA +1%, MU +2%, AMD +1.5%).
- The VIX is 22.6, down 2.7%. The 10-year yield is 4.99%.
- Brent is $89.3, its fourth down day (Reuters). The USO line in my data table is +1.5%, which conflicts with that.
- The FOMC two-day meeting starts today. Fed funds futures price about 95–96% odds of a 25bp hike to 4.00–4.25% on Wednesday.

**Regime:** a downtrend with defensive rotation. SPY is 4.2% below its 50-day average and QQQ 7.5% below. XLV, XLP, XLU and XLRE all trade above their 50-day averages. Today's bounce is an oversold rally ahead of the Fed decision, not a change of trend. Over several days the edge is mildly short. For today's session I see no edge either way, and nothing I found turns that into a priced setup.

## 2. Calendar

| Time ET / Stockholm | Event | Actual vs consensus / status | Touches |
|---|---|---|---|
| 06:00 / 12:00 | NFIB small-business optimism (Nov) | **95.2** (CNBC) vs 98.4 consensus (Yahoo calendar), prior 97.8. Lowest since Oct 2024 | Background (weak growth) |
| 08:15 / 14:15 | ADP weekly employment | Prior +21k. Actual not verified | — |
| 08:30 / 14:30 | Q3 productivity (revised) / unit labour costs | **+4.9%** vs +4.5% (CNBC; Yahoo had 4.2%). ULC −2.0%. Futures held their gains | SPY (mildly disinflationary) |
| 08:30 / 14:30 | Trade balance (Oct) | Actual not verified | — |
| 08:30 / 14:30 (done) | TOL earnings call (results came Mon after the close) | TOL ~135.40 pre-market, −6.4%. Options had priced ±6.1% | TOL (passed) |
| 08:15 / 14:15 (done) | AT&T CEO at the UBS conference, after Monday evening's guidance update | T −4.9% at 21.86 | T (passed) |
| After close | SNPS, CASY, SAIL, GME, LULU (timing per Yahoo, not individually verified) | — | None held |
| Wed 14:00 / 20:00 | **FOMC decision**; Warsh press conference at 14:30 / 20:30 | About 95% priced for +25bp | SPY (invalidation: >50% odds of 50bp) |
| Wed | NVDA's delayed 10-Q due (Reuters via Investing.com) | — | Reason not to trade NVDA |
| Thu 08:30 / 14:30 | **November CPI** | Consensus not looked up this session | SPY session 10, all positions |
| Thu | Huang at the House Intelligence Committee; AVGO and ADBE report later this week | — | Semis |

## 3. Open positions and resting entries

**AMGN long, session 5 of 10. Invalidation not met. Hold.**
- The most recent Amgen items I found are the Nov 24 Opdivo-biosimilar patent win and the Nov 11 Phase 3 win for dazodalibep. I found nothing on a failed trial or an FDA setback, and no downgrade dated after Dec 2.
- JNJ's 2027 guidance this morning (below) concerns another company. It is not an AMGN invalidation.
- Last 481.25; bracket 468 / 507.

**RBLX long, session 2 of 10. Invalidation not met. Hold.**
- Filled at 62.00, last 64.24.
- I found no broker downgrade dated after Dec 7, no withdrawal of BofA's call, and no negative bookings/DAU or enforcement news. The search returned mostly stale pages, which I note as thin coverage.
- Bracket 57.80 / 70.40.

**SPY long, session 8 of 10. Invalidation not met. Hold.**
- The VIX is 22.6, far from a close above 32.
- 25bp is about 95% priced (CNBC, Reuters/LSEG), so a 50bp hike is far below the 50% threshold.
- Session 10 is Thursday Dec 10, which is CPI day. That brief closes it under rule 3 if neither bracket leg has hit.
- Last 722.89; bracket 692 / 760.

**DOCU resting limit 87.00 (stop 81.80, target 97.40): keep.**
- The recorded invalidation was a guidance cut by the CFO at Monday's Wells Fargo conference.
- According to the Investing.com transcript summary (Dec 7), CFO Grayson said full-year ARR growth is now expected at 9–9.25%, up from 8%. He also reiterated that identity and access management (IAM) should reach 19–20% of ARR by year-end. That is a reiteration of the raise, not a cut.
- The stock reversed from about 92.5 to a 87.96 close as the Nasdaq fell 1.5%. That is the pullback the limit was built for.
- Last 87.81 pre-market. A gap-down open would fill it at the open price, still 5+ points above the 81.80 stop, which sits mid-way into the Dec 4 earnings gap (pre-earnings close 76.72).

## 4. New plays

None. No candidate cleared all three bars: a catalyst verified at its source, conviction 3 or higher, and a positive value on my own numbers.

## 5. Both sides

**Best short: LYFT, on a breakdown after a Sell downgrade. Passed, conviction 2.**
- **Catalyst:** MoffettNathanson cut LYFT to Sell from Neutral and the target to $13 from $19, citing slowing US trip growth (Investing.com, Dec 8 08:06; CNBC movers). This is a wire report of an analyst note, not a primary document.
- **Levels:**
  - Pre-market 15.92 against a prior close of 16.55, a move of 0.75 ATR.
  - 20-day low 15.65; 52-week low 12.46 (July 2026).
  - Entry: sell stop 15.55, below the 20-day low.
  - Stop 16.70, above the pre-downgrade close (1.35 ATR).
  - Target 13.25 (2.0R), next to the $13 price target.
- **P(target first): 0.33.** I started from the 35% base rate and moved down for two reasons. The target needs a 2.7 ATR move inside ten sessions. LYFT also carries takeover and AV-partnership headline gap risk, which works against a short.
- **Value:** 0.33 × 2 − 0.67 = −0.01R. That is a pass.

**Best long: CMCSA, on a breakout after an upgrade and the spinoff plan. Passed, conviction 2.**
- **Catalyst:** Wolfe upgraded CMCSA to Outperform from Peer Perform on Dec 8, citing the NBCU/Sky separation. The CFO laid out that plan at the UBS conference on Monday, targeting mid-2027 with Form 10 filings underway (Investing.com 05:32; CNBC; MarketBeat).
- **Levels:**
  - Last 25.90 (+2.9%), 1 ATR above the prior close.
  - 20-day range 24.02–26.19; 52-week range 20.48–32.85.
  - Entry: buy stop 26.30. Stop 25.10, where the upgrade gap would be fully erased.
  - Target 28.10 (1.5R).
- **P(target first): 0.34.** CMCSA's ATR is 2.8%. The target needs 2.6 ATR in ten sessions on a slow name. The catalyst plays out over months, not days.
- **Value:** −0.15R. That is a pass.

## 6. Passing on

- **TOL short:**
  - FY26 Q4 EPS was $4.11 against about $4.92 expected. FY27 delivery guidance is 8,500–9,500 against 10,484 delivered in FY26. Orders fell about 15% (company release via GlobeNewswire, Dec 7; Benzinga, Unusual Whales).
  - The gap, about 135.40 against 144.64 (stockanalysis, 09:02), already matches the ±6.1% options implied. It bounced from about 130.5 during the 08:30 call, and the 52-week low of 123.15 caps the target.
  - Shadow levels: sell limit 139.00, stop 147.60 (above Monday's 147.38 high), target 126.10 (1.5R). P 0.30, value −0.25R.
- **T short:**
  - Monday evening's update raised 2026 EBITDA growth to 4% or better. It also pushed the 2.5× leverage target out to 2029 and said fiber ARPU will keep falling (Benzinga/qz).
  - The stock is already down 2 ATR, and its roughly 5% dividend yield draws buyers.
  - Shadow levels: sell stop 21.45, below the 21.52 twenty-day low; stop 22.55; target 19.80 (1.5R). P 0.30, value −0.25R.
- **JNJ short:**
  - The 2027 EPS guide of $10.90–11.10 is below the $11.52–11.55 consensus. Of that, $1.43/share is dilution from the Firefly, Sail and Ollin deals. The company also *raised* its 2026–32 sales CAGR to 7–9% (JNJ release; MarketBeat).
  - The signal is mixed, and the stock is only −1%.
  - Shadow levels: sell stop 262.40, below the 262.61 twenty-day low; stop 270.40; target 250.40 (1.5R). P 0.30, value −0.25R.
- **NVDA, either side:**
  - Its own scheduled items fall inside the horizon: the delayed 10-Q on Wednesday and Huang's House testimony on Thursday. I treat both as company binaries.
  - ATR is 10.1%, and the stock is down 14% over five days, so a short now would be chasing.
- **UBER short:** MoffettNathanson cut it to Neutral, but it already trades below its 63.29 twenty-day low. Shorting here is chasing, and I give no levels.
- **META long:** It is +2.3% above its 659.18 twenty-day high on Monday's Muse EU launch. I found nothing dated today, and two days have already moved 1.5 ATR. No levels.
- **ENTG +4.8% and KKR +2.8%:**
  - The only ENTG item I found was JPMorgan initiating at Neutral with a $155 target, which does not explain a rally.
  - For KKR I found nothing dated today.
  - A mover I can't explain is not a trade.
- **AZO +2.6% after its beat:** about 150k shares of average volume fails the 1M floor. *(Inferred from general knowledge, not looked up this session; the play is excluded either way.)*
- **GEV short:** I did not quote it today. Yesterday's shadow limit at 768 stands, and I am adding nothing.

## 7. For the post-open review

- **DOCU:** if the 87.00 limit fills on the open, leave the bracket alone. If it is unfilled and DOCU is above 90 at 10:05, leave it resting.
- **LYFT (upgrade condition only):**
  - If LYFT is **below 15.65 at 10:05**, has not traded back above 16.20 after the open, and UBER is also below 62.50, the market is acting on the downgrades.
  - In that case the review may short at market at 0.5% risk, with stop 16.70 and target 13.25. Only do it if the fill leaves at least 1.6R to 13.25, which means an entry at or below about 15.40.
  - Otherwise leave it with the shadow stop entry at 15.55.
- **CMCSA:** no action at the review even if it is above 26.19. I revisit it in tomorrow's brief only after a daily close above 26.19.
- **TOL:** no action. A failed bounce into 139–141 can't be judged at 10:05, so the shadow limit stands.
- **SPY:** session 8 today and 10 on Thursday. Thursday's brief closes it under rule 3 if neither leg has hit.

## 8. Book state

- **Exposure:** gross about 45% and net about +45% of equity, with DOCU counted as filled (caps 150% / ±100%). The largest sector is healthcare at about +17% (AMGN), under the 40% cap.
- **Risk:** at stake 1.98% of the 4.0% cap; 4 of 8 slots used. Session P&L +0.01%, nowhere near the −3% block.

```json
{
  "date": "2026-12-08",
  "no_trade": true,
  "session_note": "Downtrend with defensive rotation; pre-FOMC chip bounce (S&P fut +0.2-0.4%, VIX 22.6, 25bp hike ~95% priced). Candidates are analyst actions or guidance gaps already at their implied move (LYFT, CMCSA, TOL, T, JNJ); all at or below zero EV on my numbers. Would act on LYFT below 15.65 at 10:05 with no reclaim of 16.20 and UBER below 62.50 (short, stop 16.70, target 13.25, 0.5%), or a CMCSA daily close above 26.19.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "LYFT",
      "direction": "short",
      "entry_type": "stop",
      "entry": 15.55,
      "stop": 16.70,
      "targets": [13.25],
      "p_target_first": 0.33,
      "reason": "Best short. MoffettNathanson cut to Sell, PT 19->13 (Investing.com Dec 8 08:06; CNBC). Sell stop under the 15.65 20d low, stop above the pre-downgrade close; 2R needs 2.7 ATR in 10 sessions plus takeover/AV headline squeeze risk; EV -0.01R."
    },
    {
      "ticker": "CMCSA",
      "direction": "long",
      "entry_type": "stop",
      "entry": 26.30,
      "stop": 25.10,
      "targets": [28.10],
      "p_target_first": 0.34,
      "reason": "Best long. Wolfe upgrade to Outperform Dec 8 on the NBCU/Sky spinoff (mid-2027, CFO at UBS Dec 7). Breakout above the 26.19 20d high, but a 2.8%-ATR name needs 2.6 ATR in 10 sessions; the catalyst plays out over months; EV -0.15R."
    },
    {
      "ticker": "TOL",
      "direction": "short",
      "entry_type": "limit",
      "entry": 139.00,
      "stop": 147.60,
      "targets": [126.10],
      "p_target_first": 0.30,
      "reason": "FY26 Q4 EPS 4.11 vs ~4.92 and FY27 deliveries 8.5-9.5k vs 10,484 (Dec 7 release). Gap to ~135.4 already matches the +/-6.1% implied move; bounced off ~130.5 during the call; 52w low 123.15 caps the target; EV -0.25R."
    },
    {
      "ticker": "T",
      "direction": "short",
      "entry_type": "stop",
      "entry": 21.45,
      "stop": 22.55,
      "targets": [19.80],
      "p_target_first": 0.30,
      "reason": "Monday-evening update pushed the 2.5x leverage target to 2029 and flagged falling fiber ARPU, despite raising 2026 EBITDA. Already -4.9% (2 ATR) to 21.86 with ~5% yield support; breakdown below the 21.52 20d low is a chase; EV -0.25R."
    },
    {
      "ticker": "JNJ",
      "direction": "short",
      "entry_type": "stop",
      "entry": 262.40,
      "stop": 270.40,
      "targets": [250.40],
      "p_target_first": 0.30,
      "reason": "2027 EPS guide 10.90-11.10 vs ~11.52 consensus, but $1.43/sh is M&A dilution and the 2026-32 sales CAGR was raised to 7-9%. Mixed signal, only -1% pre-market; EV -0.25R."
    }
  ]
}
```

Sources:
- [CNBC: Stock market live updates (Dec 7–8)](https://www.cnbc.com/2026/12/07/stock-market-today-live-updates.html)
- [CNBC: Stocks making the biggest moves Tuesday (Dec 8)](https://www.cnbc.com/2026/12/08/stocks-moving-the-most-today-live-updates.html)
- [Yahoo Finance live: Stock market today, Tue Dec 8](https://finance.yahoo.com/markets/live/stock-market-today-tuesday-dec-8-dow-sp-500-nasdaq-091431911.html)
- [Investing.com/Reuters: Wall St futures edge up as AI firms recover; Fed in focus](https://investing.com/news/economy-news/wall-st-futures-edge-up-as-ai-firms-recover-fed-in-focus-5073098)
- [Quartz: Stock futures rise as Wall Street seeks rebound](https://qz.com/stock-futures-rise-wall-street-rebound-fed-meeting-120826)
- [Unusual Whales: Premarket brief Dec 8 (TOL, AZO)](https://unusualwhales.com/news/premarket-brief-stocks-toll-brothers-autozone-2026-12-08)
- [Investing.com: DocuSign at Wells Fargo TMT Summit transcript summary](https://www.investing.com/news/transcripts/docusign-at-wells-fargo-tmt-summit-iam-drives-growth-93CH-5071629)
- [PR Newswire: Docusign to present at Wells Fargo Technology Conference Dec 7](https://www.prnewswire.com/news-releases/docusign-to-present-at-the-wells-fargo-technology-conference-on-december-7-2026-302957189.html)
- [Fool: Why Docusign stock popped on Friday](https://fool.com/investing/2026/12/04/why-docusign-stock-popped-on-friday)
- [Investing.com: Why is LYFT stock sliding today?](https://www.investing.com/news/stock-market-news/why-is-lyft-stock-sliding-today-93CH-5073551)
- [Investing.com: LYFT earnings calendar](https://www.investing.com/equities/lyft-earnings)
- [Investing.com: LYFT quote / 52-week range](https://www.investing.com/equities/lyft)
- [Investing.com: Why is Comcast stock climbing today?](https://www.investing.com/news/stock-market-news/why-is-comcast-stock-climbing-today-93CH-5072975)
- [MarketBeat: Comcast upgraded by Wolfe Research](https://www.marketbeat.com/instant-alerts/analyst-comcast-nasdaq-cmcsa-stock-rating-upgraded-by-wolfe-research-2026-12-08/)
- [CM Elite: Comcast earnings date (projected late Jan 2027)](https://www.cmelitegroup.com/knowledge-hub/comcast-earnings-date/)
- [Morningstar/Business Wire: Comcast Q3 2026 results](https://www.morningstar.com/news/business-wire/20261022733080/comcast-reports-3rd-quarter-2026-results)
- [JNJ: Enterprise business review 2026 press release](https://www.jnj.com/media-center/press-releases/enterprise-business-review-2026)
- [MarketBeat: JNJ issues FY2027 guidance](https://www.marketbeat.com/instant-alerts/guidance-johnson-johnson-nyse-jnj-issues-fy-2027-earnings-guidance-2026-12-08/)
- [GlobeNewswire: Toll Brothers FY2026 Q4 results](https://www.globenewswire.com/news-release/2026/12/07/3416863/1924/en/toll-brothers-reports-fy-2026-fourth-quarter-results.html)
- [Benzinga: Toll Brothers posts mixed Q4](https://www.benzinga.com/markets/earnings/26/12/63939689/toll-brothers-posts-mixed-q4-results-as-buyer-demand-slows)
- [GuruFocus: TOL falls 9.6% premarket on weak 2027 guidance](https://www.gurufocus.com/news/9244573/toll-brothers-tol-stock-falls-96-premarket-q4-miss-weak-2027-guidance)
- [StockAnalysis: TOL quote (pre-market 135.40 at 09:02)](https://stockanalysis.com/stocks/tol/)
- [Benzinga: Why is AT&T stock trading lower today?](https://www.benzinga.com/trading-ideas/movers/26/12/63944997/att-targets-4-million-customer-additions-in-2026)
- [Quartz: AT&T raising full-year profit forecast](https://qz.com/att-profit-forecast-customer-additions-guidance-120826)
- [GuruFocus: Nvidia slides on board probe, delayed 10-Q and lawsuit](https://www.gurufocus.com/news/9244452/nvidia-nvda-slides-on-board-probe-delayed-10q-and-shareholder-lawsuit)
- [Yahoo Finance: Nvidia's "secret agreement," shareholder lawsuit](https://finance.yahoo.com/technology/article/nvidias-secret-agreement-shareholder-lawsuit-send-stock-lower-211322549.html)
- [MarketBeat: JPMorgan initiates Entegris](https://www.marketbeat.com/instant-alerts/analyst-entegris-nasdaq-entg-now-covered-by-analysts-at-jpmorgan-chase-co-2026-12-08/)
- [Investing.com: Why is Meta stock rallying today?](https://www.investing.com/news/stock-market-news/why-is-meta-platforms-stock-rallying-today-93CH-5071306)
- [RTTNews: Amgen company news](https://www.rttnews.com/companies/7743/amgen-inc-amgn)
- [Finviz: Amgen Q3 2026 results](https://finviz.com/news/414641/amgen-reports-third-quarter-2026-financial-results)
- [StockAnalysis: RBLX](https://stockanalysis.com/stocks/RBLX)
- [Yahoo Finance: KKR quote](https://finance.yahoo.com/quote/KKR/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-08. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,555.58**
- Cash: $65,784.46
- Session P&L so far: +0.31% (new entries are blocked at -3.0%)
- Gross exposure: $46,384 (45% of equity, cap 150%)
- Net exposure: $+46,384 (+45%, cap +/-100%)
- Risk at stake (entry to stop): $2,041 (1.97% of equity, cap 4.0%) — 2.03% left for new plays
- Slots: 3 open + 1 resting entries of 8 — you may add at most 4 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 481.42 | -21 (-0.1%) | +17% | 468.00 | 507.00 |
| RBLX | long | 122 | 62.00 | 66.86 | +592 (+7.8%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 722.57 | +10 (+0.1%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 5 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **RBLX**, opened 2026-12-07 (session 2 of at most 10), submitted with stop 57.8 and target 70.4, P 36%. Thesis: Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap. Invalidation: A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.
- **SPY**, opened 2026-11-27 (session 8 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| DOCU | long | 99 | 87.00 | limit | 81.80 | 97.40 | 2026-12-07 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 172 | 53 | 106 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 73 | 36% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 209 brackets reached target first. Your Brier score is 0.226; saying 34% every time scores 0.226. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 480.99 (10:04 iex) | -0.1% | 481.26 | 479.81 / 477.20-481.62 | 13.19 (2.7%) | 432.75-488.53 | +3.8% / +8.3% | +3.2% | 2.8M |
| RBLX | 66.85 (10:05 iex) | +3.6% | 64.50 | 65.04 / 64.31-67.05 | 3.74 (5.8%) | 43.43-67.25 | +21.8% / +28.8% | +13.8% | 10.0M |
| SPY | 722.71 (10:05 iex) | +0.2% | 721.14 | 722.79 / 722.00-725.77 | 15.06 (2.1%) | 686.75-763.04 | -1.7% / -4.2% | -1.6% | 58.1M |
| DOCU | 90.51 (10:03 iex) | +2.9% | 87.96 | 87.42 / 87.08-91.18 | 4.77 (5.4%) | 74.15-93.34 | +10.9% / +13.7% | +13.7% | 3.0M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 722.71 (10:05 iex) | +0.2% | 721.14 | 722.79 / 722.00-725.77 | 15.06 (2.1%) | 686.75-763.04 | -1.7% / -4.2% | -1.6% | 58.1M |
| QQQ | 647.15 (10:05 iex) | +0.5% | 644.16 | 646.22 / 645.50-652.04 | 20.79 (3.2%) | 606.23-695.57 | -2.3% / -7.5% | -2.1% | 55.2M |
| IWM | 269.57 (10:05 iex) | -0.7% | 271.44 | 271.97 / 269.31-272.08 | 5.49 (2.0%) | 256.32-283.79 | -0.6% / -1.6% | -0.8% | 25.3M |
| DIA | 505.49 (10:04 iex) | +0.2% | 504.42 | 505.62 / 504.93-506.50 | 8.78 (1.7%) | 479.40-526.46 | -0.7% / -1.8% | -0.6% | 3.2M |
| TLT | 80.97 (10:05 iex) | +0.4% | 80.63 | 81.01 / 80.67-81.03 | 0.78 (1.0%) | 78.80-82.48 | +0.3% / +1.3% | -0.7% | 38.0M |
| GLD | 347.34 (10:04 iex) | +0.3% | 346.38 | 346.63 / 345.46-348.19 | 8.42 (2.4%) | 313.96-380.18 | +0.6% / -4.6% | +4.3% | 11.1M |
| USO | 136.33 (10:04 iex) | +0.6% | 135.47 | 136.02 / 135.90-136.81 | 4.47 (3.3%) | 132.28-147.02 | -3.2% / -9.0% | -1.5% | 3.4M |
| SMH | 424.15 (10:05 iex) | +0.2% | 423.32 | 427.66 / 422.82-430.85 | 29.46 (7.0%) | 393.88-516.65 | -7.5% / -18.8% | -5.8% | 12.0M |
| XLK | 158.77 (10:04 iex) | +1.0% | 157.23 | 158.32 / 158.14-160.30 | 6.77 (4.3%) | 148.09-176.49 | -3.9% / -11.9% | -2.9% | 15.5M |
| XLF | 56.27 (10:04 iex) | +0.0% | 56.25 | 56.37 / 56.08-56.40 | 0.99 (1.8%) | 54.42-59.08 | -1.3% / +0.3% | -1.1% | 38.4M |
| XLE | 62.42 (10:04 iex) | -0.1% | 62.49 | 62.62 / 62.38-62.82 | 1.27 (2.0%) | 59.55-64.97 | +0.3% / -3.0% | +0.4% | 29.5M |
| XLV | 185.63 (10:04 iex) | +0.2% | 185.34 | 185.13 / 184.69-185.93 | 3.53 (1.9%) | 176.71-191.33 | +0.6% / +3.3% | +1.1% | 11.9M |
| XLI | 165.44 (10:04 iex) | -0.9% | 166.91 | 167.05 / 165.31-167.45 | 3.69 (2.2%) | 155.70-173.03 | +0.2% / -0.3% | -0.0% | 8.6M |
| XLY | 116.72 (10:04 iex) | -0.5% | 117.33 | 117.04 / 116.37-117.47 | 2.79 (2.4%) | 112.03-122.22 | -1.4% / +1.3% | -2.5% | 8.4M |
| XLP | 92.22 (10:05 iex) | -0.3% | 92.45 | 91.95 / 91.86-92.28 | 1.46 (1.6%) | 89.28-93.75 | +1.1% / +4.9% | +1.4% | 19.5M |
| XLU | 43.84 (10:04 iex) | -0.7% | 44.16 | 43.91 / 43.77-44.10 | 0.60 (1.4%) | 42.63-44.91 | +0.9% / +3.7% | +1.4% | 21.4M |
| XLB | 51.29 (10:04 iex) | -0.8% | 51.72 | 51.73 / 51.22-51.89 | 1.06 (2.0%) | 48.21-53.38 | +0.5% / +1.3% | -0.2% | 11.2M |
| XLRE | 44.03 (10:04 iex) | -0.4% | 44.19 | 44.15 / 43.94-44.24 | 0.65 (1.5%) | 42.40-44.93 | +0.8% / +3.2% | +1.1% | 7.2M |
| XLC | 111.01 (10:04 iex) | +1.0% | 109.91 | 110.57 / 110.38-111.80 | 2.75 (2.5%) | 99.75-111.35 | +2.8% / +2.2% | +0.6% | 6.4M |
| KRE | 65.16 (10:05 iex) | -0.9% | 65.72 | 65.92 / 65.08-66.04 | 1.45 (2.2%) | 65.56-74.08 | -6.2% / -6.9% | -5.3% | 17.5M |
| XHB | 100.33 (10:04 iex) | -1.8% | 102.12 | 101.63 / 100.24-101.71 | 2.65 (2.6%) | 96.34-107.03 | +0.3% / +2.7% | -0.6% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 351.45 (10:05 iex) | +0.6% | 349.46 | 350.63 / 348.16-353.37 | 7.41 (2.1%) | 340.56-360.83 | -0.6% / +1.4% | -1.3% | 41.9M |
| MSFT | 469.07 (10:05 iex) | +2.3% | 458.57 | 461.80 / 460.69-475.06 | 16.28 (3.6%) | 446.13-547.22 | -7.7% / -10.9% | -5.9% | 27.3M |
| NVDA | 131.08 (10:05 iex) | +0.2% | 130.87 | 130.71 / 130.16-132.93 | 13.28 (10.1%) | 124.30-179.63 | -15.1% / -32.0% | -14.1% | 389.5M |
| AMZN | 258.16 (10:05 iex) | +1.1% | 255.26 | 257.13 / 255.66-261.54 | 9.94 (3.9%) | 235.96-275.34 | -1.5% / -0.3% | -1.3% | 44.5M |
| GOOGL | 286.75 (10:05 iex) | -0.3% | 287.75 | 289.62 / 286.23-290.39 | 11.64 (4.0%) | 262.53-304.73 | +0.9% / -7.2% | -2.4% | 36.8M |
| META | 660.17 (10:05 iex) | +1.5% | 650.60 | 659.46 / 655.20-669.08 | 26.16 (4.0%) | 558.68-659.18 | +4.5% / -1.4% | +2.7% | 14.9M |
| TSLA | 356.73 (10:05 iex) | -3.1% | 368.12 | 360.03 / 351.93-362.40 | 21.92 (6.0%) | 344.33-430.50 | -5.8% / -3.7% | -11.0% | 34.1M |
| AVGO | 309.50 (10:05 iex) | -0.2% | 310.22 | 312.39 / 308.98-315.10 | 19.67 (6.3%) | 278.00-369.82 | -5.9% / -7.8% | -4.3% | 30.6M |
| AMD | 419.05 (10:05 iex) | -2.2% | 428.69 | 433.20 / 416.49-433.59 | 42.37 (9.9%) | 370.40-594.00 | -10.4% / -18.6% | +0.2% | 42.0M |
| ORCL | 96.27 (10:04 iex) | +1.6% | 94.80 | 95.28 / 95.28-97.98 | 7.38 (7.8%) | 92.27-130.77 | -15.3% / -23.8% | -14.2% | 29.9M |
| NFLX | 60.12 (10:05 iex) | +1.9% | 58.98 | 58.97 / 58.89-60.67 | 1.88 (3.2%) | 56.56-64.56 | -2.4% / -8.6% | -4.2% | 37.1M |
| CRM | 183.81 (10:04 iex) | +2.0% | 180.21 | 181.42 / 181.03-186.39 | 10.09 (5.6%) | 167.88-220.00 | -8.6% / -17.8% | -6.9% | 8.8M |
| JPM | 312.62 (10:04 iex) | -0.7% | 314.78 | 315.52 / 312.41-315.60 | 7.50 (2.4%) | 309.18-347.20 | -3.7% / -5.2% | -2.3% | 6.6M |
| GS | 801.18 (10:03 iex) | -0.0% | 801.50 | 808.91 / 796.64-809.10 | 29.13 (3.6%) | 768.19-926.99 | -5.7% / -8.3% | -2.9% | 2.5M |
| BAC | 46.60 (10:05 iex) | +0.1% | 46.54 | 46.80 / 46.34-46.81 | 1.10 (2.4%) | 46.36-50.73 | -4.3% / -7.8% | -3.7% | 33.7M |
| XOM | 162.51 (10:04 iex) | +0.2% | 162.15 | 162.12 / 161.76-163.19 | 3.32 (2.0%) | 156.67-170.63 | -0.2% / -3.6% | +0.4% | 14.0M |
| CVX | 212.04 (10:04 iex) | +0.0% | 212.02 | 213.00 / 211.69-213.51 | 4.27 (2.0%) | 204.31-218.22 | +0.3% / -1.2% | +0.0% | 8.2M |
| LLY | 1,437.66 (10:04 iex) | +0.6% | 1,428.54 | 1,429.95 / 1,427.20-1,451.26 | 38.89 (2.7%) | 1,341.46-1,475.25 | +1.8% / +8.7% | +2.5% | 3.1M |
| UNH | 365.18 (10:05 iex) | +1.8% | 358.60 | 362.50 / 361.54-370.14 | 16.03 (4.5%) | 317.09-412.53 | -2.0% / -6.0% | +1.6% | 7.7M |
| JNJ | 268.12 (10:04 iex) | +0.1% | 267.91 | 265.31 / 265.01-270.32 | 5.94 (2.2%) | 262.61-288.81 | -2.0% / +0.5% | -1.1% | 8.2M |
| WMT | 126.05 (10:05 iex) | +0.3% | 125.72 | 125.27 / 124.87-126.19 | 2.91 (2.3%) | 123.27-133.19 | -1.7% / +4.1% | -3.3% | 24.1M |
| COST | 1,090.71 (10:04 iex) | -0.5% | 1,096.73 | 1,091.90 / 1,087.00-1,094.99 | 18.56 (1.7%) | 1,017.16-1,118.45 | +1.9% / +9.5% | +1.6% | 2.5M |
| HD | 349.29 (10:05 iex) | -0.8% | 352.20 | 351.68 / 348.01-352.00 | 9.03 (2.6%) | 328.15-363.36 | +1.1% / +8.7% | -0.2% | 5.0M |
| CAT | 556.21 (10:05 iex) | -1.3% | 563.69 | 568.91 / 555.08-569.40 | 25.08 (4.4%) | 508.11-613.57 | -1.3% / -15.5% | -1.5% | 3.5M |
| BA | 162.70 (10:04 iex) | -1.4% | 164.99 | 165.97 / 162.69-166.34 | 5.17 (3.1%) | 155.56-177.80 | -1.6% / -7.1% | -3.5% | 6.7M |
| DAL | 79.44 (10:05 iex) | -1.5% | 80.61 | 81.69 / 79.48-81.69 | 2.71 (3.4%) | 79.64-92.52 | -5.2% / -2.6% | -3.8% | 5.0M |
| UAL | 101.18 (10:03 iex) | -0.8% | 102.00 | 102.63 / 101.17-103.44 | 4.33 (4.2%) | 100.28-122.08 | -6.4% / -4.8% | -4.5% | 4.6M |

#### Today's biggest movers among 267 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| CHTR | 176.06 (10:04 iex) | +10.0% | 160.02 | 167.39 / 166.67-177.38 | 7.98 (5.0%) | 115.95-161.67 | +13.6% / +30.9% | +6.5% | 3.3M |
| DDOG | 191.04 (10:04 iex) | +9.4% | 174.64 | 175.00 / 175.00-193.65 | 11.80 (6.8%) | 149.84-198.80 | -0.0% / -22.3% | +2.2% | 4.8M |
| OKTA | 225.83 (10:03 iex) | +8.2% | 208.74 | 210.12 / 210.12-230.56 | 18.76 (9.0%) | 166.50-244.99 | +5.3% / +2.5% | -3.5% | 3.9M |
| CMCSA | 26.99 (10:04 iex) | +7.3% | 25.16 | 26.22 / 26.12-27.17 | 0.70 (2.8%) | 24.02-26.19 | +0.1% / +7.9% | -1.7% | 27.0M |
| FTNT | 178.87 (10:05 iex) | +6.2% | 168.39 | 169.77 / 169.77-181.35 | 9.12 (5.4%) | 119.48-182.00 | +22.3% / +7.6% | +16.6% | 5.6M |
| SNOW | 299.88 (10:04 iex) | +6.1% | 282.53 | 287.94 / 285.00-307.19 | 17.95 (6.4%) | 251.08-310.19 | -0.3% / -8.5% | -3.0% | 5.7M |
| ZS | 289.31 (10:04 iex) | +5.6% | 273.85 | 275.00 / 274.60-292.86 | 20.93 (7.6%) | 180.47-309.58 | +20.7% / +22.3% | +5.1% | 4.0M |
| CRWD | 258.68 (10:04 iex) | +5.4% | 245.47 | 247.69 / 246.73-262.68 | 18.18 (7.4%) | 194.70-278.37 | +6.0% / +0.5% | +4.3% | 12.9M |
| W | 92.27 (10:05 iex) | -6.4% | 98.61 | 99.04 / 91.26-99.04 | 5.45 (5.5%) | 90.38-119.75 | -4.8% / -8.0% | +1.5% | 1.9M |
| LYFT | 15.64 (10:05 iex) | -5.5% | 16.55 | 16.38 / 15.64-16.51 | 0.85 (5.2%) | 15.65-18.25 | -2.3% / -0.6% | -5.0% | 10.3M |
| DASH | 171.52 (10:05 iex) | -5.0% | 180.59 | 175.01 / 170.00-176.00 | 7.64 (4.2%) | 151.59-183.35 | +6.6% / +0.8% | +7.4% | 5.0M |
| ALB | 81.65 (10:03 iex) | -3.3% | 84.42 | 84.33 / 81.61-84.39 | 3.39 (4.0%) | 76.34-100.13 | -2.7% / -10.0% | +2.4% | 2.1M |
| T | 22.25 (10:05 iex) | -3.2% | 22.98 | 21.87 / 21.76-22.31 | 0.56 (2.4%) | 21.52-23.48 | +2.1% / +1.6% | -0.5% | 43.0M |
| F | 11.77 (10:04 iex) | -2.8% | 12.11 | 12.06 / 11.75-12.08 | 0.42 (3.5%) | 11.04-12.56 | +2.2% / +1.3% | -1.6% | 52.6M |
| RIVN | 11.52 (10:05 iex) | -2.7% | 11.84 | 11.75 / 11.44-11.80 | 0.62 (5.3%) | 10.28-14.28 | -2.7% / -7.7% | -3.3% | 27.6M |
| MOS | 20.24 (10:05 iex) | -2.7% | 20.81 | 20.84 / 20.14-20.94 | 0.95 (4.6%) | 18.47-23.49 | -0.5% / +4.0% | -0.0% | 7.7M |
