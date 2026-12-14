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

# Pre-market brief: Monday 2026-12-14, 09:05 ET (15:05 Stockholm, ET +6h)

**Summary:** I'm placing no new orders this morning. I'm closing nothing: neither open position's invalidation has happened. The best idea of the day is a Boeing short, and it depends on whether the gap-down holds, so the decision goes to the post-open review with set levels. On my own numbers every other candidate is worth zero or less.

### 1. Tape

**Futures are up a little after two losing weeks.** SPY is at 708.00 (+0.4%), QQQ +0.3% and IWM +0.7%. The S&P lost 3.16% last week and closed Friday at 7,066.

**The backdrop is still a correction under a Fed that is raising rates.**
- The Fed raised rates 25bp last week and projects two more hikes in 2027. Polymarket puts a January hike at 77%.
- The 10-year yield is 4.88%, the dollar index 105.8 and the VIX 23.6.
- AI-financing worries continue: Nscale paused a data-centre project.
- Oil is bouncing about 1% (WTI about $78, Brent about $85.9) after Friday's 6% drop. Copper is −1.6%.

**The pre-market is being driven by single-stock news:**
- **BMY** is −7% to −10% after a Phase 3 stroke-trial failure.
- **BA** is −4.9% after the 777X engine-seal fix failed testing, putting it under its 52-week low.
- **FCX** is −2.8% after a Wells Fargo downgrade.

**Edge today: slightly short.** The cleanest shorts come from single names with fresh bad news in a weak tape. But both obvious ones have already gapped 1.6 to 2.6 ATR, so the edge is in where I enter, not in chasing the open.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| Before 09:05 | Before 15:05 | No 08:30 data today | n/a | n/a |
| 10:00 (usual time, not confirmed) | 16:00 | NAHB housing index | Not verified | Little |
| Time not verified | n/a | St. Louis Fed's Musalem speaks | n/a | All positions |
| All day Dec 14–15 | n/a | G20 summit in Miami; Trump–Xi dinner Tue evening on extending the trade truce (it expires Jan 10) | Analysts expect no big breakthrough | BA (a China Boeing-order headline is the main risk to a short), FCX |
| After close (~16:05) | ~22:05 | Oracle FQ2 earnings | Options imply ±12.6% | AI/tech sentiment; ORCL not traded |
| Tue 08:30 | Tue 14:30 | November PPI; Empire State survey | PPI −0.2% m/m, core +0.2% | All positions |
| Tue | n/a | Anthropic (ANT) lock-up ends: 303M shares become sellable | n/a | AI sentiment |
| Wed 08:30 | Wed 14:30 | November retail sales | 0.0% m/m | LYFT, consumer names |
| Thu | Thu | ECB and BoE decisions; ACN pre-market; MU and NKE after the close | MU implied ±9.8% | AI/semis |
| Fri Dec 18 | n/a | Quarterly options expiry; CCL and DRI earnings | SPY implied ±2.1% through expiry | All positions |

### 3. Open positions and resting entries

There are no resting entries; the ABNB, TGT and SNPS orders were cleared before the weekend.

- **AMGN long, session 9 of 10.** Entry 482.00, last 471.72, stop 468.00, target 507.00.
  - **Invalidation: no.** I searched for Amgen news and broker moves dated after Dec 2 and found none: no failed Phase 3, no FDA setback, no new downgrade, and Wells Fargo hasn't reversed.
  - One aggregator lists Goldman (to Hold) and Roth (to Sell) on Dec 2. That is the entry day, not after it, and it comes from a single source.
  - **Hold.** Being 3.7 points above the stop is what the stop is for. Tomorrow is session 10, so if it's still open, Tuesday's brief closes it under condition 3.
- **LYFT short, session 5 of 10.** Entry 15.76, last 14.98, stop 16.70, target 13.25.
  - **Invalidation: no.** I found no deal, no autonomous-vehicle partnership, no guidance raise, no upgrade and no MoffettNathanson reversal after Dec 8.
  - The news since then supports the short: Wells Fargo cut LYFT to Underweight with a $14 target (Dec 11, via MarketBeat/Defense World), and Arete cut it to Sell with a $7 target.
  - **Hold.**

### 4. New plays

None placed before the open. The reasoning is in sections 5 and 6, and the conditional BA short is in section 7.

### 5. Both sides

**Best short: BA.** Not placed now; the post-open review decides.
- **Catalyst (verified across several outlets):**
  - The Air Current reported on Sunday that GE Aerospace's fix for the GE9X mid-seal failed validation testing. Boeing confirmed that the results "failed to validate" the design.
  - GE is switching to an alternative design it had been developing in parallel. That design still has to be validated.
  - Boeing keeps its 2027 entry-into-service target, but analysts question the timing of the long-range twin-engine (ETOPS) testing stage and whether certification can finish in 2027.
  - Also reported today: about 2,500 job cuts and a securities class action. Against that, Vietnam ordered up to 20 777-9s.
- **Price:** last 152.05 (IEX, 08:58), −4.9%. That is 1.56 ATR under Friday's close of 159.87 and below the 155.56 52-week/20-day low.
- **Next earnings:** about Jan 26, 2027. This is inferred from last year's Jan 27 report, is not confirmed, and is outside the window.
- **Levels:** sell stop 149.80, stop 156.10 (back above the broken 52-week low means the breakdown failed), target 137.20 (2.0R).
- **P = 0.34**, starting from the 33% base rate:
  - For: a fresh, dated catalyst; a downtrend; a correction tape; December tax-loss selling in a large loser.
  - Against: Boeing hasn't announced a delay; the gap is already 1.6 ATR; a Monday bounce bid; and the Trump–Xi dinner Tuesday, where Boeing orders have been on the agenda before (May).
  - Value: 0.34 × 2 − 0.66 = **+0.02R**. That is noise, so I won't place it blind before the open. The opening range will show whether the gap holds (section 7).

**Best long: META.** Passed.
- **Catalyst:**
  - Friday it closed at 686.82, +5.9% on 22.3M shares against a 16.9M average. That is its highest close since the Oct 21 earnings.
  - The drivers were JPMorgan's 2027 internet top-pick list (Dec 11) and early adoption of its Muse AI agent: more than 10M signups and No. 1 on the App Store in 26 of 27 EU countries.
  - Friday's close is above 673.42, which was the condition Friday's review set for considering a Monday buy stop.
- **Price:** last 683.50 (−0.5%).
- **Next earnings:** Jan 27, 2027, inferred by Wall Street Horizon and Walnut Invest, not confirmed.
- **Levels:** buy stop 689.50 (above Friday's 688.00 high), stop 657.90 (below Friday's 660.53 low, where the breakout day is undone), target 752.70 (2.0R).
- **P = 0.33** (the base rate):
  - For: it's the market's relative-strength leader, and the breakout came on volume.
  - Against: it's 9.4% above its 20-day average, the catalyst is three days old and priced, and AI-capex worries hit exactly its negative-free-cash-flow story in a market being cut by rate hikes.
  - Value: **−0.01R**. Pass.

### 6. Passing on

- **BA short:** the levels in section 5. The decision goes to the review.
- **META long:** levels in section 5. Value −0.01R.
- **BMY short.**
  - Levels: sell stop 53.80, stop 57.00, target 47.40, P 0.26.
  - The catalyst is real: the company said the LIBREXIA-STROKE trial of milvexian (with J&J) missed its primary endpoint (Dec 14; STAT, CNBC, stockanalysis).
  - But at 55.50 it's already 2.65 ATR below Friday's close, and the reported pre-market low was about 54.00 at 07:22. The atrial-fibrillation trial still reads out in Q1 2027, so not all the drug's value is gone. Any sensible stop sits more than 1.9 ATR away.
  - Value −0.22R. Next earnings are around early February 2027 (inferred from last year's Feb 5; not confirmed).
- **FCX short.**
  - Levels: sell stop 48.70, stop 51.80, target 44.05 (1.5R), P 0.36.
  - Catalyst verified: Wells Fargo (Tanners) cut it to Equal Weight and its target to $50 from $79 on Dec 14, citing a copper forecast well below consensus and more supply in 2027.
  - But the new $50 target is roughly where it trades now (49.60), so the analyst isn't calling for further downside. Value −0.10R.
- **ABNB long.**
  - Levels: buy stop 191.20, stop 184.90, target 203.80, P 0.31.
  - Friday's plan condition was met: it closed at 189.61, with a low of 186.61 that stayed above 186. But the JPMorgan upgrade is three days old, and I couldn't verify a pre-market price or ATR today. Value −0.07R.
- **RBLX long:** no levels. The JPMorgan and Piper upgrades are dated Dec 11, not today, and the stock is 26% above its 20-day average. It would be a chase.
- **HPQ short:** no levels. CNBC's line says JPMorgan cut it to Underweight, but I couldn't find the note itself, and the stock is already −9% over five days and near its 20-day low. Single source.
- **GE short:** no levels. It's the engine maker, but it's in an uptrend (4.9% above its 20-day average), and the cost of the seal redesign is small next to GE's size.
- **CRWD, ZS, PANW:** no fresh catalyst. Their moves are deal digestion (the CRWD–ZS all-stock deal) plus the Burry short stories from Dec 9.
- **ORCL:** its own earnings tonight. A binary event, not traded.

### 7. For the post-open review

- **BA short, at conviction 3 and the 0.5 tier** (half size for headline gap risk: the Trump–Xi dinner and possible order news). Act only if all three hold at 10:05:
  1. The session high so far is below 155.56.
  2. The last price is in the lower half of the 09:30–10:05 range.
  3. There's no new Boeing order or delivery-schedule headline.

  If they hold, place a sell stop 0.25 below the session low with the stop at 156.10 and the target at 2R from the entry, at P about 0.35. Check that 2R doesn't fall below about 135; if it does, use 1.5R and P 0.40. If BA is back above 155.56 by 10:05, no trade.
- **AMGN and LYFT:** no action at the review. AMGN is closed in Tuesday's brief (session 10) if still open.
- **BMY and META:** no action. Their shadow levels are logged, and neither needs a review decision.

### 8. Book state

- **Unchanged:** gross 24% of equity (cap 150%), net +8% (cap ±100%). Risk at stake is 0.99% (cap 4%), with 2 of 8 slots used. The daily loss limit isn't triggered (session −0.05%).
- **If the review places BA at 0.5%:** risk rises to about 1.49% and slots to 3 of 8. Net exposure falls to about −4% at roughly 12% short notional.

```json
{
  "date": "2026-12-14",
  "no_trade": true,
  "session_note": "Correction tape under a Fed raising rates (VIX 23.6, 10y 4.88%), futures +0.3% bounce, pre-market driven by single-name news (BMY trial miss, BA 777X engine-fix failure, FCX downgrade). Every candidate is worth zero or less on my own numbers before the open, so nothing is placed. I would act at the post-open review on a BA short (0.5 tier) if its 09:30-10:05 high stays under the 155.56 52-week low and it is in the lower half of its opening range: sell stop 0.25 under the session low, stop 156.10, target 2R.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "BA",
      "direction": "short",
      "entry_type": "stop",
      "entry": 149.80,
      "stop": 156.10,
      "targets": [137.20],
      "p_target_first": 0.34,
      "reason": "GE9X mid-seal fix failed validation (Air Current Sun Dec 13, Boeing confirmed Dec 14), adding uncertainty to 777X certification; BA -4.9% pre-market to 152.05, under its 155.56 52-week low. Value +0.02R before the open: Boeing keeps its 2027 target, the gap is already 1.6 ATR, and the Trump-Xi dinner Tue is order-headline risk. The post-open review places it only if the gap holds under 155.56."
    },
    {
      "ticker": "META",
      "direction": "long",
      "entry_type": "stop",
      "entry": 689.50,
      "stop": 657.90,
      "targets": [752.70],
      "p_target_first": 0.33,
      "reason": "Friday close 686.82 (+5.9%, 1.3x volume) above the 673.42 20-day high on the JPMorgan top-pick list (Dec 11) and Muse adoption. The catalyst is three days old, the stock is 9.4% above its 20-day average, and AI-capex worries in a market cut by rate hikes hit its free-cash-flow story. Value -0.01R."
    },
    {
      "ticker": "BMY",
      "direction": "short",
      "entry_type": "stop",
      "entry": 53.80,
      "stop": 57.00,
      "targets": [47.40],
      "p_target_first": 0.26,
      "reason": "Milvexian LIBREXIA-STROKE Phase 3 missed its primary endpoint (company, Dec 14). Already 2.65 ATR down pre-market at 55.50, and the AF trial still reads out in Q1 2027. Any sensible stop is more than 1.9 ATR away, so this is chasing. Value -0.22R."
    },
    {
      "ticker": "FCX",
      "direction": "short",
      "entry_type": "stop",
      "entry": 48.70,
      "stop": 51.80,
      "targets": [44.05],
      "p_target_first": 0.36,
      "reason": "Wells Fargo cut it to Equal Weight with a $50 target, from $79 (Dec 14), on a copper forecast well below consensus. The new $50 target is about where it trades (49.60), so the analyst isn't calling for more downside, and it's a downgrade to Equal Weight, not Underweight. Value -0.10R."
    },
    {
      "ticker": "ABNB",
      "direction": "long",
      "entry_type": "stop",
      "entry": 191.20,
      "stop": 184.90,
      "targets": [203.80],
      "p_target_first": 0.31,
      "reason": "Friday's plan condition was met (close 189.61, low 186.61 held above 186, no downgrade found), but the JPMorgan upgrade is three days old, the 52-week high of 197.87 caps the path, and I couldn't verify today's pre-market price or ATR. Value -0.07R."
    }
  ]
}
```

Sources:
- [Swingfolio: US pre-market, Dec 14 2026](https://swingfolio.com/daily/us/2026-12-14/morning)
- [KELO/Reuters: US stock futures rise as AI shares claw back some losses](https://kelo.com/2026/12/14/us-stock-futures-muted-as-ai-stocks-steady-after-selloff/)
- [TipRanks: Stock Market Today, Dec. 14](https://www.tipranks.com/news/stock-market-today-dec-14-markets-struggle-for-direction-after-last-weeks-losses)
- [Unusual Whales: Week ahead, PPI, retail sales, Fed hike odds, Oracle, Micron](https://unusualwhales.com/news/week-ahead-november-ppi-retail-sales-fed-hike-odds-oracle-micron-2026-12-13)
- [Investing.com: Economic week ahead](https://www.investing.com/analysis/economic-week-ahead-ppi-retail-sales-and-global-rate-decisions-in-focus-200693463)
- [CNBC: Stocks making big moves today, Dec 14](https://cnbc.com/2026/12/14/stocks-making-big-moves-today-live-updates.html)
- [STAT: BMS/J&J blood thinner fails another key trial](https://www.statnews.com/2026/12/14/bristol-myers-squibb-blood-thinner-trial/)
- [Stockanalysis: Bristol Myers drops on milvexian stroke trial failure](https://stockanalysis.com/news/bristol-myers-jnj-milvexian-stroke-trial-fails/)
- [GuruFocus: Why is BMY down pre-market](https://www.gurufocus.com/news/9254626/why-is-bristol-myers-bmy-stock-down-in-premarket-trading-today-stroke-trial-misses-goal)
- [Investing.com: BMS sinks 8% after Phase 3 failure](https://www.investing.com/news/stock-market-news/bristol-myers-squibb-sinks-8-after-phase-3-stroke-drug-trial-failure-5085087)
- [Investing.com: Why is Boeing stock sliding today](https://www.investing.com/news/stock-market-news/why-is-boeing-stock-sliding-today-93CH-5085171)
- [Investing.com: Boeing, GE fall as 777X engine fix fails testing](https://za.investing.com/news/stock-market-news/boeing-ge-aerospace-fall-as-777x-engine-fix-fails-testing-4627293)
- [The Company Chronicle: Boeing 777X hit again](https://thecompanychronicle.com/story/boeing-777x-ge9x-seal-fix-fails-december-14-2026)
- [Bloomberg: GE pivots to new 777X engine seal fix (headline only, paywalled)](https://www.bloomberg.com/news/articles/2026-12-14/ge-pivots-to-new-boeing-777x-engine-seal-fix-after-durability-test-failure)
- [Benzinga: Boeing 777X hits new snag (headline only, 403)](https://www.benzinga.com/markets/large-cap/26/12/64108361/boeings-777x-hits-new-snag-as-ge-engine-seal-fix-fails-validation)
- [Boeing IR: Q4 2025 results release date (prior-year timing)](https://investors.boeing.com/investors/news/press-release-details/2026/Boeing-to-Release-Fourth-Quarter-Results-on-January-27/default.aspx)
- [Business Wire: BMS Q4 2025 report date (prior-year timing)](https://www.businesswire.com/news/home/20251218142122/en/Bristol-Myers-Squibb-to-Report-Results-for-Fourth-Quarter-2025-on-February-5-2026)
- [Particle: G20 opens in Miami as Trump and Xi meet](https://particle.news/story/g20-opens-in-miami-as-trump-and-xi-meet-to-weigh-extension-of-us-china-trade-truce)
- [Investing.com: Freeport-McMoRan rating cut by Wells Fargo](https://www.investing.com/news/analyst-ratings/freeportmcmoran-stock-rating-cut-by-wells-fargo-on-supply-outlook-93CH-5084904)
- [MarketBeat: FCX downgraded by Wells Fargo to Equal Weight](https://www.marketbeat.com/instant-alerts/analyst-freeport-mcmoran-nyse-fcx-downgraded-by-wells-fargo-company-to-equal-weight-2026-12-14/)
- [HeyGoTrade: Meta rises 5.9% to $687.34 (Dec 11)](https://www.heygotrade.com/en/news/meta-meta-stock-news-december-14-2026/)
- [Wall Street Horizon: Meta earnings calendar](https://www.wallstreethorizon.com/meta-earnings-calendar)
- [Walnut Invest: Meta earnings](https://walnutinvest.com/stocks/meta/earnings)
- [TradingKey: Airbnb closed up 3.01% on Dec 11](https://www.tradingkey.com/news/market-movers/262346291-market-movers-abnb-20261211)
- [TIKR: Roblox rises as Piper Sandler and JPMorgan upgrade](https://www.tikr.com/blog/roblox-rises-3-as-piper-sandler-and-jpmorgan-upgrade-on-2027-bookings-rebound)
- [Defense World: Lyft downgraded by Wells Fargo](https://defenseworld.net/2026/12/13/lyft-nasdaqlyft-stock-gets-downgrade-from-wells-fargo-company.html)
- [The Lincolnian Online: Lyft cut to Underweight by Wells Fargo](https://www.thelincolnianonline.com/2026/12/12/lyft-nasdaqlyft-stock-bumped-down-to-underweight-by-wells-fargo-company.html)
- [Sirius Investors: AMGN analyst ratings](https://www.siriusinvestors.com/stock/AMGN/analyst-recommendations)
- [The Cerbat Gem: Amgen weekly ratings updates (Dec 7)](https://www.thecerbatgem.com/2026/12/07/amgen-amgn-investment-analysts-weekly-ratings-updates.html)
- [RTTNews: Amgen company news](https://www.rttnews.com/companies/7743/amgen-inc-amgn)
- [Webull: PANW, CRWD fall on Burry short report](https://www.webull.com/news/16018792911086592)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Monday 2026-12-14. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,316.84**
- Cash: $111,855.56
- Session P&L so far: -0.31% (new entries are blocked at -3.0%)
- Gross exposure: $8,539 (8% of equity, cap 150%)
- Net exposure: $-8,539 (-8%, cap +/-100%)
- Risk at stake (entry to stop): $526 (0.51% of equity, cap 4.0%) — 3.49% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| LYFT | short | 559 | 15.76 | 15.28 | +271 (+3.1%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **LYFT**, opened 2026-12-08 (session 5 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 194 | 54 | 118 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 84 | 31% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 225 brackets reached target first. Your Brier score is 0.220; saying 33% every time scores 0.221.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| AMGN | long | stop | -0.94R | $-475 | 39% |
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| LYFT | 15.29 (10:05 iex) | +2.5% | 14.92 | 15.02 / 14.92-15.38 | 0.82 (5.5%) | 14.63-18.25 | -10.3% / -10.5% | -11.3% | 11.4M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 710.19 (10:05 iex) | +0.7% | 705.29 | 707.55 / 706.74-711.64 | 13.28 (1.9%) | 686.75-760.12 | -2.8% / -5.8% | -3.1% | 60.3M |
| QQQ | 648.51 (10:05 iex) | +1.2% | 640.57 | 641.58 / 641.01-650.16 | 18.23 (2.8%) | 606.23-688.75 | -1.7% / -7.0% | -2.1% | 55.9M |
| IWM | 264.98 (10:05 iex) | +0.7% | 263.25 | 265.05 / 264.27-265.99 | 5.02 (1.9%) | 256.32-279.17 | -2.6% / -4.3% | -4.6% | 26.1M |
| DIA | 490.97 (10:03 iex) | +0.2% | 490.21 | 491.85 / 489.47-491.91 | 7.90 (1.6%) | 479.40-524.41 | -2.7% / -4.4% | -3.4% | 3.3M |
| TLT | 81.83 (10:04 iex) | +0.1% | 81.78 | 82.12 / 81.76-82.16 | 0.77 (0.9%) | 78.80-82.48 | +1.6% / +2.3% | +1.6% | 38.5M |
| GLD | 336.98 (10:05 iex) | -1.1% | 340.79 | 338.54 / 336.92-338.86 | 8.33 (2.4%) | 313.96-357.32 | +0.4% / -5.3% | -1.8% | 11.3M |
| USO | 130.61 (09:58 iex) | +1.4% | 128.87 | 130.03 / 129.82-131.05 | 4.49 (3.5%) | 126.79-147.02 | -6.8% / -12.9% | -7.0% | 2.9M |
| SMH | 433.50 (10:05 iex) | +1.5% | 427.03 | 426.03 / 425.50-435.69 | 25.91 (6.1%) | 393.88-500.27 | -3.7% / -15.7% | -3.1% | 11.3M |
| XLK | 158.55 (10:05 iex) | +1.6% | 156.07 | 156.10 / 155.90-159.12 | 5.90 (3.8%) | 148.09-173.65 | -2.9% / -11.1% | -2.9% | 15.5M |
| XLF | 54.42 (10:04 iex) | +0.2% | 54.31 | 54.52 / 54.37-54.61 | 0.93 (1.7%) | 54.28-58.81 | -3.7% / -3.3% | -3.8% | 41.3M |
| XLE | 59.10 (10:05 iex) | +0.5% | 58.82 | 59.05 / 58.90-59.26 | 1.27 (2.2%) | 58.74-64.97 | -5.2% / -8.6% | -6.5% | 30.1M |
| XLV | 178.86 (10:05 iex) | -0.3% | 179.46 | 179.43 / 178.01-179.80 | 3.18 (1.8%) | 176.71-191.33 | -1.9% / -0.5% | -3.2% | 12.2M |
| XLI | 163.34 (10:05 iex) | -0.1% | 163.53 | 163.92 / 163.02-164.11 | 3.45 (2.1%) | 155.70-173.03 | -1.3% / -2.2% | -4.2% | 9.1M |
| XLY | 116.39 (10:04 iex) | +1.0% | 115.27 | 116.40 / 115.85-116.67 | 2.39 (2.1%) | 112.03-121.82 | -2.3% / -0.9% | -3.9% | 8.4M |
| XLP | 89.33 (10:05 iex) | +0.1% | 89.28 | 89.91 / 88.88-90.00 | 1.39 (1.6%) | 89.27-93.75 | -2.3% / +0.4% | -3.6% | 19.7M |
| XLU | 42.21 (10:05 iex) | +1.0% | 41.81 | 42.04 / 41.93-42.23 | 0.64 (1.5%) | 41.77-44.91 | -4.1% / -2.5% | -5.9% | 22.5M |
| XLB | 49.76 (10:04 iex) | -0.2% | 49.86 | 49.95 / 49.59-50.01 | 1.07 (2.1%) | 48.21-52.96 | -2.3% / -2.6% | -5.2% | 12.4M |
| XLRE | 43.95 (10:03 iex) | +0.9% | 43.57 | 44.00 / 43.72-44.01 | 0.61 (1.4%) | 42.40-44.78 | -0.3% / +1.2% | -1.8% | 7.5M |
| XLC | 111.15 (10:04 iex) | +0.2% | 110.98 | 111.57 / 110.88-111.78 | 2.58 (2.3%) | 99.75-112.22 | +3.2% / +3.2% | +2.7% | 6.8M |
| KRE | 63.06 (10:05 iex) | +0.8% | 62.54 | 63.10 / 62.91-63.36 | 1.39 (2.2%) | 62.51-73.02 | -8.5% / -10.8% | -6.3% | 21.8M |
| XHB | 100.10 (10:04 iex) | -0.6% | 100.66 | 101.40 / 99.81-101.77 | 2.53 (2.5%) | 96.34-104.66 | -0.7% / +0.9% | -2.3% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 339.57 (10:05 iex) | +0.3% | 338.65 | 339.78 / 337.52-340.45 | 7.04 (2.1%) | 338.15-360.83 | -3.3% / -2.1% | -2.1% | 42.2M |
| MSFT | 439.95 (10:05 iex) | +0.0% | 439.91 | 440.01 / 437.26-443.05 | 15.64 (3.6%) | 435.70-526.93 | -8.7% / -13.8% | -2.2% | 27.6M |
| NVDA | 127.95 (10:05 iex) | +0.3% | 127.53 | 127.31 / 126.88-129.67 | 11.26 (8.8%) | 123.88-171.23 | -12.4% / -30.9% | -8.1% | 342.8M |
| AMZN | 255.65 (10:05 iex) | +1.3% | 252.39 | 253.19 / 250.74-256.18 | 8.53 (3.4%) | 235.96-274.00 | -1.6% / -1.6% | -0.8% | 42.9M |
| GOOGL | 273.11 (10:05 iex) | +1.6% | 268.85 | 269.79 / 269.18-275.28 | 10.37 (3.9%) | 262.07-304.73 | -4.8% / -11.8% | -5.7% | 37.6M |
| META | 685.74 (10:05 iex) | -0.2% | 686.82 | 687.11 / 678.41-692.65 | 27.19 (4.0%) | 558.25-687.47 | +9.4% / +5.0% | +9.9% | 15.3M |
| TSLA | 365.22 (10:05 iex) | +4.6% | 349.17 | 357.22 / 355.50-370.58 | 20.94 (6.0%) | 343.60-430.50 | -9.1% / -8.6% | -15.0% | 35.4M |
| AVGO | 362.22 (10:05 iex) | +3.3% | 350.80 | 353.01 / 351.71-366.17 | 18.28 (5.2%) | 278.00-369.26 | +7.4% / +4.8% | +10.6% | 32.4M |
| AMD | 436.89 (10:05 iex) | +4.0% | 420.28 | 417.26 / 415.31-437.07 | 34.02 (8.1%) | 370.40-571.14 | -7.5% / -17.9% | -6.8% | 36.8M |
| ORCL | 102.88 (10:05 iex) | +5.9% | 97.18 | 99.57 / 99.50-103.50 | 6.56 (6.7%) | 92.27-128.00 | -9.0% / -19.9% | -0.3% | 30.6M |
| NFLX | 59.92 (10:05 iex) | -3.2% | 61.89 | 62.16 / 59.89-62.27 | 2.00 (3.2%) | 56.56-63.95 | +3.5% / -3.0% | +6.7% | 38.6M |
| CRM | 166.91 (10:05 iex) | +1.4% | 164.55 | 166.00 / 164.93-168.88 | 8.50 (5.2%) | 163.75-220.00 | -12.7% / -23.3% | -8.7% | 9.3M |
| JPM | 301.56 (10:05 iex) | -0.4% | 302.90 | 304.10 / 300.89-304.75 | 7.27 (2.4%) | 301.00-346.80 | -5.3% / -8.2% | -4.7% | 7.3M |
| GS | 795.73 (10:03 iex) | +0.4% | 792.53 | 795.00 / 793.13-800.18 | 25.19 (3.2%) | 768.19-918.06 | -4.4% / -8.5% | -3.3% | 2.6M |
| BAC | 45.30 (10:05 iex) | -0.1% | 45.33 | 45.52 / 45.17-45.63 | 1.06 (2.3%) | 45.03-50.71 | -5.1% / -9.0% | -3.1% | 40.0M |
| XOM | 153.34 (10:04 iex) | +0.5% | 152.54 | 153.00 / 152.48-153.66 | 3.34 (2.2%) | 152.26-170.63 | -5.5% / -9.2% | -6.0% | 13.8M |
| CVX | 199.27 (10:05 iex) | +0.4% | 198.47 | 198.75 / 198.75-200.08 | 4.38 (2.2%) | 198.08-218.22 | -5.9% / -7.7% | -6.5% | 8.0M |
| LLY | 1,360.43 (10:04 iex) | -1.0% | 1,374.86 | 1,368.95 / 1,356.54-1,374.89 | 37.88 (2.8%) | 1,341.46-1,475.25 | -1.6% / +3.2% | -3.5% | 3.0M |
| UNH | 342.41 (10:05 iex) | +0.2% | 341.69 | 343.99 / 339.50-343.99 | 10.51 (3.1%) | 317.09-412.53 | -4.1% / -10.1% | -5.0% | 8.2M |
| JNJ | 258.23 (10:05 iex) | -0.1% | 258.48 | 256.06 / 253.52-258.31 | 6.02 (2.3%) | 256.70-288.81 | -4.2% / -3.0% | -3.7% | 8.2M |
| WMT | 122.98 (10:05 iex) | -1.0% | 124.17 | 124.49 / 122.47-124.89 | 2.63 (2.1%) | 123.03-132.93 | -2.7% / +1.7% | -1.8% | 23.7M |
| COST | 1,040.86 (10:05 iex) | -0.8% | 1,048.88 | 1,049.93 / 1,031.00-1,050.00 | 18.41 (1.8%) | 1,048.02-1,118.45 | -2.9% / +3.3% | -5.1% | 2.6M |
| HD | 343.77 (10:04 iex) | -0.7% | 346.02 | 348.04 / 342.24-348.52 | 7.87 (2.3%) | 328.15-363.36 | -0.6% / +5.2% | -3.0% | 5.0M |
| CAT | 539.02 (10:05 iex) | +1.7% | 530.00 | 530.77 / 530.35-539.86 | 23.39 (4.4%) | 508.11-611.93 | -5.6% / -17.9% | -9.6% | 3.4M |
| BA | 151.26 (10:05 iex) | -5.4% | 159.87 | 153.81 / 150.06-154.00 | 5.02 (3.1%) | 155.56-177.80 | -3.3% / -8.9% | -5.7% | 6.7M |
| DAL | 83.63 (10:04 iex) | -2.3% | 85.58 | 85.11 / 83.41-85.61 | 3.07 (3.6%) | 78.04-88.10 | +2.7% / +3.6% | +2.6% | 5.1M |
| UAL | 111.26 (10:05 iex) | -1.7% | 113.19 | 113.50 / 111.01-114.00 | 5.00 (4.4%) | 98.68-113.78 | +6.2% / +6.1% | +5.8% | 4.5M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SNDK | 93.61 (10:05 iex) | +9.4% | 85.59 | 86.72 / 86.62-94.39 | 10.61 (12.4%) | 67.02-117.44 | -6.4% / -35.7% | -16.5% | 117.0M |
| DDOG | 179.78 (10:05 iex) | +8.7% | 165.35 | 165.56 / 165.35-182.00 | 12.15 (7.3%) | 149.84-198.80 | -5.0% / -23.9% | -11.4% | 5.8M |
| WDC | 326.57 (10:05 iex) | +7.5% | 303.89 | 304.15 / 304.15-327.26 | 24.71 (8.1%) | 244.64-344.62 | +1.6% / -9.0% | -3.7% | 6.4M |
| SNOW | 282.39 (10:05 iex) | +6.6% | 265.00 | 267.00 / 267.00-285.30 | 18.70 (7.1%) | 251.08-310.24 | -5.7% / -13.0% | -9.6% | 6.9M |
| MRVL | 158.01 (10:05 iex) | +6.2% | 148.86 | 151.93 / 151.44-160.00 | 12.19 (8.2%) | 117.80-165.76 | +2.2% / -22.2% | -2.0% | 28.9M |
| NET | 328.39 (10:05 iex) | +6.1% | 309.43 | 312.24 / 311.55-335.00 | 26.55 (8.6%) | 265.74-389.00 | -3.3% / -2.0% | -19.4% | 5.3M |
| MU | 802.50 (10:05 iex) | +6.0% | 756.75 | 764.71 / 761.75-805.99 | 65.56 (8.7%) | 548.13-796.18 | +8.4% / -7.6% | +4.1% | 38.0M |
| STX | 539.28 (10:04 iex) | +5.8% | 509.54 | 506.84 / 506.08-539.28 | 44.76 (8.8%) | 432.04-614.00 | -2.4% / -16.0% | -6.2% | 4.0M |
| BMY | 54.70 (10:05 iex) | -8.7% | 59.90 | 55.44 / 53.40-55.58 | 1.66 (2.8%) | 57.88-65.54 | -2.9% / -2.2% | -7.7% | 12.0M |
| CMG | 37.59 (10:05 iex) | -6.1% | 40.01 | 38.83 / 37.54-39.20 | 1.22 (3.0%) | 34.83-41.03 | +6.5% / +17.8% | +3.5% | 14.0M |
| PDD | 87.41 (10:05 iex) | -4.5% | 91.52 | 89.49 / 87.20-89.55 | 3.02 (3.3%) | 76.88-93.03 | +7.1% / +11.5% | +9.0% | 9.2M |
| BBY | 94.00 (10:04 iex) | -3.6% | 97.54 | 98.24 / 93.51-99.00 | 3.60 (3.7%) | 96.00-107.54 | -3.9% / -0.0% | -7.6% | 3.3M |
| EBAY | 102.35 (10:05 iex) | -3.1% | 105.62 | 105.01 / 102.29-105.06 | 3.89 (3.7%) | 100.56-122.05 | -5.9% / -8.6% | -2.2% | 5.1M |
| TTWO | 224.95 (10:04 iex) | -3.0% | 231.96 | 231.25 / 224.90-231.54 | 10.48 (4.5%) | 200.01-244.81 | +2.7% / +8.4% | -0.2% | 5.1M |
| NEM | 105.00 (10:04 iex) | -2.9% | 108.16 | 106.59 / 104.78-106.59 | 4.44 (4.1%) | 93.66-115.23 | +1.1% / -3.2% | -5.5% | 7.4M |
| GILD | 161.40 (10:05 iex) | -2.9% | 166.23 | 164.92 / 159.00-165.35 | 3.95 (2.4%) | 164.80-179.68 | -3.2% / +1.5% | -5.0% | 6.6M |
