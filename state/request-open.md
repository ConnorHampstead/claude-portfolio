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

I'm closing SPY at market under condition 3: it is in session 10 of 10 and has hit neither its 692 stop nor its 760 target. The only new order is a half-size TGT short on a resting 169.00 limit. The other four positions keep their brackets and the SNPS 427 limit stays.

# Pre-market brief: Thursday 2026-12-10, 09:05 ET (15:05 Stockholm, ET +6h)

### 1. Tape
- **Futures:** S&P 500 −0.84%, Nasdaq-100 −1.04% and Dow −1.08% at 08:44 ET (TipRanks). In the Alpaca table SPY is 717.95 (−0.9%), QQQ 645.17 (−1.3%) and SMH −1.7%. All verified.
- **Fed:** it raised rates 25bp yesterday to 4.00–4.25%, unanimously. The projections show at least 50bp more hikes in 2027, and Warsh said he is "not terribly focused" on stocks. The S&P fell as much as −1.4% after the release, then closed +0.01% on a late rally. The 10-year yield ended at 4.96%.
- **This morning:** November CPI matched consensus on every line, and that did not rescue futures.
- **Other pressure:**
  - **AI infrastructure:** Nscale halted construction on its $45B West Virginia campus (tied to Anthropic) because its financing has not closed. Hyperscalers and neocloud names are lower.
  - **Software:** Adobe's fiscal 2027 (FY27) revenue guide missed by about $1B, and software is lower with it.
  - **Retail:** the downgrades are hitting retail: Goldman cut Target and Coty to Sell, and Birkenstock is −18%.
- **Cross-asset:** gold is −2% (GLD 345.72), Brent is about $90.6 on Hormuz shipping attacks, and TLT is +0.3%.
- **Regime:** risk-off inside a downtrend. SPY's prior close was −0.8% under its 20-day average and −3.5% under its 50-day, and QQQ's −5.7% under its 50-day. **The edge today is on the short side.**

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| Wed 14:00 | Wed 20:00 | FOMC | **+25bp to 4.00–4.25%**, unanimous, as expected (pricing was about 92–96%). Dots show at least 50bp more in 2027. S&P flat, 10-year 4.96% | All; SPY invalidation (50bp hike) not met |
| Wed after close | Wed late | AVGO Q4 | Revenue $35.44B vs $34.88B; adjusted EPS $3.91 vs $3.81; Q1 guide $38.7B vs $37.2B; FY27 AI revenue guide raised to $125B from $115B; $20B buyback. Shares +4% after hours, now **+1.9%** (implied move ±7.5%) | Best long (passed) |
| Wed 17:09 | Wed 23:09 | ADBE Q4 | Beat ($6.87B / $6.38). FY27 revenue guide $27.9–28.1B vs $29.05B, and annual recurring revenue (ARR) growth to slow to about 3%. Now **−6.6%** at 194.33 | Shadow short; DOCU read-across |
| 08:30 | 14:30 | Nov CPI | Headline −0.1% m/m and 3.7% y/y; core +0.2% m/m and 2.9% y/y. **All in line.** Futures stayed down about 1% and yields edged higher | All |
| 08:30 | 14:30 | Initial claims | **193K** vs 191K expected (prior 181K); continuing claims 1.661M | All |
| 10:00 | 16:00 | Other 10:00 data | Not verified this session | None known |
| Today, unverified | — | Treasury auction | Couldn't verify the schedule | Ambient |
| 16:05 (after close) | 22:05 | COST Q1 earnings | Options imply ±2.9% | Read-across to TGT; another company's earnings, so ambient under rule 8 |

### 3. Open positions and resting entries
- **SPY, long, 721.96: session 10 of 10. CLOSE under condition 3.**
  - The invalidation was not met. The Fed did 25bp, not 50. The last verified VIX close was 23.26 (Dec 7), against the 32 trigger; I couldn't verify Wednesday's close.
  - Neither 692 nor 760 has traded. It is about −0.5% at 717.95.
  - The ten-session limit applies. A `manage` close is below.
- **AMGN, long, 482.00: session 7. Hold.** Invalidation not met.
  - I found no Phase 3 or FDA setback.
  - The downgrades I found (Goldman to Hold, Roth to Sell) are both dated **Dec 2**, the entry day, not after it. Wells Fargo's upgrade stands.
  - It is at 475.19 pre-market against the 468 stop. Price near the stop is not a reason to close.
- **DOCU, long, 86.94: session 2. Hold.** Invalidation not met.
  - I found no guide cut, no downgrade after Dec 4 and no CEO/CFO departure.
  - It is at 83.06, dragged by Adobe's software read-across. That is sector beta, not a recorded condition.
- **LYFT, short, 15.76: session 3. Hold.** Invalidation not met: I found no deal, no autonomous-vehicle (AV) partnership, no guide raise, no upgrade after Dec 8 and no MoffettNathanson reversal. It is at 15.60.
- **RBLX, long, 62.00: session 4. Hold.** Invalidation not met.
  - The latest rating change I found is Citi's Nov 13 cut to Neutral, which is before Dec 7. I found no bookings, DAU or enforcement news.
  - It is at 69.35, 1.05 from the 70.40 target.
- **SNPS limit at 427.00: keep.**
  - The cancel conditions were a downgrade dated after Dec 8, a material export rule or a guide cut. I found none.
  - It is at 452.80 pre-market. The harness clears it before the weekend if unfilled.

### 4. New plays

| Field | Value |
|---|---|
| Ticker | TGT |
| Direction | Short |
| Catalyst | Goldman Sachs (Kate McShane) cut TGT to **Sell from Neutral, target $138 from $168**, Thursday Dec 10 (Investing.com 06:50 ET; CNBC 07:01 ET). Reasons: fiscal 2027 laps this year's tax-refund and new-product boost; labor, merchandising and tech costs stay high; apparel and home (about 30% of sales) are soft; 17.3x forward P/E against a 15x 5-year average. It is the **second Sell in 8 days**: Roth cut to Sell with a $142 target on Dec 2. |
| Thesis | TGT is up about 76–81% YTD and closed at 176.84 on Dec 4, its best close since April 2024. It has rolled over to 171.77 (5-day −2.5%) and is 166.00 pre-market (−3.4%). A crowded winner taking a second high-profile Sell in a risk-off tape should keep bleeding toward the 50-day average (about 160) and the 20-day low (156.14). I short a partial gap fill rather than the open. |
| Entry | **Limit (sell) 169.00.** That is about 52% of the 5.77 gap filled, and 3.00 above the 166.00 pre-market print (verified, 08:49 SIP) |
| Stop | **174.60**: 2.83 above the 171.77 prior close. A full gap fill that holds above Wednesday's close means the downgrade has been absorbed. Risk 5.60 = 1.09 ATR (ATR 5.12) |
| Target(s) | **157.80**: below the about 160 50-day average, above the 156.14 20-day low. Reward 11.20 = **2.0R** |
| Risk tier | **0.5%**: a short against a strong YTD uptrend (rule 1), and only conviction 3 |
| Time horizon | 3–8 sessions |
| Next earnings | **About 2027-03-03.** Bullstory lists Mar 3, 2027 after the close and the prior year was Mar 3, 2026, but this is **not confirmed** by Target IR. Either way it is far outside the window, so this is not an event trade |
| Conviction | 3 |
| P(target before stop) | **0.35**. Base rate 34% (213 brackets); a zero-drift walk to a 1.09 / 2.18 ATR bracket gives 33%. Up for a fresh dated Sell from a top-tier broker (the second in 8 days), price already rolling off a multi-year high, and a hawkish-Fed tape. Down because my 35–40% bucket has realized only 29%, the HD and LOW retail shorts both stopped out, and downgrade gaps often fill. Net 0.35. **Value 0.35×2.0 − 0.65 = +0.05R** |
| Invalidation | Any of: Target issues a positive holiday-sales or guidance update after Dec 10; any broker upgrades TGT after Dec 10; Goldman withdraws or reverses the Sell; a takeover or activist approach is announced |
| What I'd be wrong about | This is a momentum leader with real fundamentals: Q3 comps +5.6% and full-year guidance raised Nov 18. Sell-side downgrades of strong-trend names are often bought within days, and holiday-season flows plus a COST print tonight could lift the group. My record on retail shorts (HD, LOW) is two stop-outs. |

The edge is thin (+0.05R) and I size it accordingly: half tier, and a limit that only fills if the stock bounces into the gap. If TGT just keeps falling from the open, I don't get filled and I don't chase. A market entry at about 166 with the same structural stop gives under 1R to the 20-day low, which is negative value. The order goes in now because the bounce can come at any time today, after the 10:05 review.

### 5. Both sides
- **Best short: TGT** (section 4). Limit 169.00, stop 174.60, target 157.80, P 0.35.
- **Best long: AVGO** (passed).
  - **Levels:** limit 314.00 (just under the 316.37 prior close, a full gap fill), stop 294.00 (about 1.05 ATR), target 354.00 (2.0R), P 0.32, value −0.04R.
  - **Catalyst:** genuine and dated, a beat-and-raise with the FY27 AI guide up to $125B and a $20B buyback.
  - **Why I pass:** the stock has given back more than half its after-hours gain (+4% to +1.9%) against a ±7.5% implied move. SMH is −1.7%, and Nscale's financing stall reopens the AI-capex funding question. A muted reaction to a strong print is information. Conviction 2.
  - **Earnings:** next report about early March 2027, not verified.
- **Short side, the others I looked at:** ADBE, QQQ, ENTG, INTC and COIN (below).

### 6. Passing on
- **ADBE short** (limit 201.00, stop 210.00, target 183.00, P 0.30, −0.10R): the guide miss and Bernstein's downgrade to Market Perform ($215) are real. But the stock is already −12% in two sessions (about 3 ATR), sits at about 7x the FY27 EPS guide ($28.00–28.20), and the target cuts cluster at $180–215, i.e. at the current price. Next earnings about Mar 11, 2027 (unconfirmed). Conviction 2.
- **QQQ short** (limit 652.00, stop 674.00, target 612.00, P 0.31, −0.13R): the tape argues for it, but the 606 twenty-day low caps the reward at 1.8R. I'm also flattening a SPY long today, so I don't want to flip index exposure on the same day.
- **ENTG −4.6%, INTC −3.3%, COIN −2.9%:** for ENTG and INTC I found no dated single-name reason; they look like sector beta. COIN is crypto-beta to the hawkish dots. No levels.
- **BIRK −18%, OXM −21%, CIEN −5.2%:** these are one-day earnings collapses. I'd be chasing gaps of several ATR, and I haven't verified liquidity and ATR from my tables. No levels.
- **BIIB +1.4%:** the lupus-data pop (Dec 3, +18.7%) is a week old and already 16% in. No setup.
- **HCA +1.9%:** I found no dated reason. No levels.

### 7. For the post-open review
- **SPY:** confirm the market close filled. If it didn't, re-send the close.
- **TGT 169 limit:**
  - If TGT has reclaimed and holds above **171.77** by 10:05 without filling (unlikely), cancel it. Absorbing the downgrade that fast breaks the thesis.
  - If it has filled, leave the bracket alone.
  - If it is trading below 164 and unfilled, keep the limit and do not chase lower.
- **DOCU:** Adobe read-across is not an invalidation. Hold unless a DocuSign-specific condition from section 3 appears.
- **SNPS 427:** keep unless a downgrade dated after Dec 8 appears.
- **AVGO:** I'd revisit only if it holds above the 322–325 area through 10:05 while SMH turns green. Even then it would be a limit at 316, not a chase. Otherwise shadow only.

### 8. Book state
- **Exposure, after the SPY close and the TGT short (about 15% notional) filled:** gross about 67% (cap 150%), net about +20% (±100%).
  - Sectors: Health Care +17%, Tech about +19% with SNPS, Consumer Staples −15% (cap 40%).
- **Risk at stake:** about 2.99% (4% cap), dropping from 2.98% minus SPY's 0.49% plus TGT's 0.5%. Slots used: 6 of 8. Session P&L is −0.44%, so the −3% block is not in play.

```json
{
  "date": "2026-12-10",
  "no_trade": false,
  "session_note": "Risk-off tape after a hawkish Fed hike (4.00-4.25%, more in 2027), in-line CPI, Nscale financing halt hitting AI infra and ADBE's guide miss hitting software; futures ~-1%. Closing SPY at session 10, holding the rest, adding one half-size TGT short on a bounce into the Goldman-Sell gap.",
  "plays": [
    {
      "ticker": "TGT",
      "direction": "short",
      "entry_type": "limit",
      "entry": 169.00,
      "stop": 174.60,
      "targets": [157.80],
      "time_horizon": "3-8 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.35,
      "earnings_date": "2027-03-03",
      "event_trade": false,
      "catalyst": "Goldman Sachs cut TGT to Sell from Neutral, PT $138 from $168, Dec 10 ~06:50-07:01 ET (Investing.com, CNBC); second Sell in 8 days after Roth's Dec 2 Sell ($142). Pre-market 166.00 (-3.4%).",
      "thesis": "A crowded +76-81% YTD winner rolling off a multi-year high (176.84 close Dec 4) takes a second high-profile Sell in a risk-off tape. Short a partial gap fill toward the ~160 50-day average and the 156.14 20-day low.",
      "invalidation": "Target issues a positive holiday-sales or guidance update after Dec 10; any broker upgrades TGT after Dec 10; Goldman withdraws or reverses the Sell; or a takeover/activist approach is announced.",
      "bear_case": "Momentum leader with real fundamentals (Q3 comps +5.6%, FY guide raised Nov 18); downgrade gaps in strong-trend names are often bought, COST prints tonight, and my HD/LOW retail shorts both stopped out."
    }
  ],
  "manage": [
    {
      "ticker": "SPY",
      "action": "close",
      "reason": "Condition 3: tenth session of ten; neither the 692 stop nor the 760 target has traded."
    }
  ],
  "passed": [
    {
      "ticker": "AVGO",
      "direction": "long",
      "entry_type": "limit",
      "entry": 314.00,
      "stop": 294.00,
      "targets": [354.00],
      "p_target_first": 0.32,
      "reason": "Real beat-and-raise (Q1 guide $38.7B vs $37.2B, FY27 AI guide $125B, $20B buyback, Dec 9), but the stock gave back half its +4% after-hours gain to +1.9% against a ±7.5% implied move while SMH is -1.7% and Nscale's financing stall revives AI-capex funding fears. Conviction 2, value about -0.04R."
    },
    {
      "ticker": "ADBE",
      "direction": "short",
      "entry_type": "limit",
      "entry": 201.00,
      "stop": 210.00,
      "targets": [183.00],
      "p_target_first": 0.30,
      "reason": "FY27 revenue guide $27.9-28.1B vs $29.05B consensus (Dec 9, 17:09 ET) and Bernstein to Market Perform, but already -12% in two sessions (~3 ATR), at ~7x FY27 EPS guide, with PT cuts clustered at $180-215. Conviction 2, value about -0.10R."
    },
    {
      "ticker": "QQQ",
      "direction": "short",
      "entry_type": "limit",
      "entry": 652.00,
      "stop": 674.00,
      "targets": [612.00],
      "p_target_first": 0.31,
      "reason": "Hawkish dots plus AI-infra financing stress favour the short side, but the 606 20-day low caps reward at 1.8R, and I am closing a SPY long today rather than flipping index exposure. Value about -0.13R."
    }
  ]
}
```

Sources:
- [Yahoo Finance: Dow slips, S&P 500 and Nasdaq eke out gains as Fed signals more hikes in 2027 (Dec 9)](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-9-dow-sp-500-nasdaq-091741216.html)
- [CNBC: S&P 500 ends flat as Fed forecast for more hikes puts traders on edge](https://www.cnbc.com/2026/12/08/stock-market-today-live-updates.html)
- [Bloomberg: Fed rate decision live coverage (Dec 9)](https://www.bloomberg.com/news/live-blog/2026-12-09/fed-rate-decision-and-warsh-press-conference-live-updates)
- [Business Post: Warsh signals Fed won't rush to rescue stock market](https://www.businesspost.ie/markets/warsh-signals-fed-wont-rush-to-rescue-stock-market-after-rate-hike/)
- [CNBC: CPI inflation report November 2026](https://www.cnbc.com/2026/12/10/cpi-inflation-report-november-2026.html)
- [Morningstar: November CPI shows inflation at 3.7%](https://www.morningstar.com/economy/november-cpi-report-shows-inflation-37-annual-rate)
- [TipRanks: Stock futures under pressure as investors digest November CPI](https://www.tipranks.com/news/stock-futures-under-pressure-as-investors-digest-november-cpi-data)
- [StockAnalysis: US jobless claims rise to 193,000](https://stockanalysis.com/news/jobless-claims-december-10-2026/)
- [FXStreet: US initial jobless claims rose to 193K](https://www.fxstreet.com/news/us-initial-jobless-claims-rose-to-193k-last-week-202612101336)
- [Unusual Whales: premarket brief Dec 10 (ADBE, CIEN, AVGO, COST timing)](https://unusualwhales.com/news/premarket-brief-stocks-futures-adobe-ciena-2026-12-10)
- [Yahoo Finance: Premarket movers: Birkenstock, Oxford sink; neocloud stocks slide (Dec 10, 08:04 ET)](https://finance.yahoo.com/markets/stocks/articles/premarket-movers-birkenstock-oxford-industries-130453191.html)
- [Yahoo Finance: Nscale funding squeeze halts work on giant US data center](https://finance.yahoo.com/technology/ai/articles/nscale-funding-squeeze-halts-giant-040414614.html)
- [Quartz: Nasdaq 100 futures fall as Nscale pauses Anthropic data center](https://qz.com/nscale-pauses-anthropic-data-center-nasdaq-futures-121026)
- [CNBC: Target shares have been stellar this year. Goldman says it's time to sell](https://www.cnbc.com/2026/12/10/target-goldman-sachs-sell-rating.html)
- [Investing.com: Goldman Sachs cuts Target to Sell on tough comparisons, competition](https://www.investing.com/news/stock-market-news/goldman-sachs-cuts-target-to-sell-on-tough-comparisons-competition-5078980)
- [Investing.com: Goldman Sachs downgrades Target to Sell on cost concerns](https://www.investing.com/news/analyst-ratings/goldman-sachs-downgrades-target-stock-rating-to-sell-on-cost-concerns-93CH-5078671)
- [Stocktwits: Roth downgrades TGT (Dec 2)](https://stocktwits.com/news-articles/markets/equity/tgt-stock-gets-a-downgrade-from-roth-capital-firm-warns-of-competitive-risks-from-decision-to-not-fully-reinvest-tariff-refunds/cN5T0GLR9pa)
- [247 Wall St: Target stock up 87% this year (Dec 5)](https://247wallst.com/investing/2026/12/05/target-stock-is-up-87-this-year-time-to-take-profits/)
- [Target: Q3 2026 earnings](https://corporate.target.com/news-features/article/2026/11/q3-2026-earnings)
- [Bullstory: TGT upcoming earnings (Mar 3, 2027, unconfirmed)](https://bullstory.io/en/stocks/tgt/earnings/2027-q4)
- [StockAnalysis: Adobe falls after hours as FY2027 forecast misses by $1B](https://stockanalysis.com/news/adbe-q4-fy2026-earnings-weak-outlook)
- [TipRanks: Adobe falls after Q4, what analysts think](https://www.tipranks.com/news/adobe-stock-adbe-falls-after-q4-earnings-heres-what-analysts-think)
- [Stocktwits: Bernstein says ADBE stuck with few catalysts](https://stocktwits.com/news-articles/markets/equity/adbe-stock-stuck-with-few-possible-catalysts-says-bernstein-analysts-cut-targets-amid-slowing-arr-growth/cN5Nc21R9x0)
- [days.to: Adobe earnings 2027 (unconfirmed)](https://days.to/when-is/adobe-earnings/2027)
- [CNBC: Broadcom beats and issues strong guidance as AI chip sales soar 245%](https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html)
- [Morningstar/PR Newswire: Broadcom Q4 FY2026 results](https://www.morningstar.com/news/pr-newswire/20261209ny15424/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026-financial-results-and-quarterly-dividend)
- [Journal Arta: VIX surges to 23.26 (Dec 7)](https://journalarta.com/en/2026/12/08/vix-surges-7-34-to-23-26-pressing-against-its-20-day-average/)
- [Cboe: Week of 12/7/2026, hedging demand ahead of Fed](https://www.cboe.com/insights/posts/week-of-12-7-2026-hedging-demand-picks-up-ahead-of-fed-decision/)
- [The Cerbat Gem: Amgen weekly ratings updates (Dec 7)](https://www.thecerbatgem.com/2026/12/07/amgen-amgn-investment-analysts-weekly-ratings-updates.html)
- [Sirius Investors: AMGN analyst ratings](https://www.siriusinvestors.com/stock/AMGN/analyst-recommendations)
- [TIKR: Citi downgraded Roblox (Nov 13)](https://www.tikr.com/blog/citi-downgraded-roblox-and-its-not-about-valuation-its-55-target-now-implies-5-downside)
- [Stocktwits: DOCU biggest one-day gain, analyst target hikes](https://stocktwits.com/news-articles/markets/equity/docu-stock-eyes-biggest-one-day-gain-in-two-years-raised-outlook-sparks-wave-of-analyst-target-hikes/cN5I2ERR9sg)
- [Trefis: What just happened to Biogen stock (Dec 4)](https://www.trefis.com/stock/biib/articles/631456/what-just-happened-to-biogen-stock/2026-12-04)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-10. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,585.87**
- Cash: $86,883.62
- Session P&L so far: -0.15% (new entries are blocked at -3.0%)
- Gross exposure: $60,402 (58% of equity, cap 150%)
- Net exposure: $+12,256 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $2,574 (2.48% of equity, cap 4.0%) — 1.52% left for new plays
- Slots: 3 open + 2 resting entries of 8 — you may add at most 3 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 472.50 | -342 (-2.0%) | +16% | 468.00 | 507.00 |
| DOCU | long | 99 | 86.94 | 83.00 | -390 (-4.5%) | +8% | 81.80 | 97.40 |
| LYFT | short | 559 | 15.76 | 15.25 | +285 (+3.2%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 7 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **DOCU**, opened 2026-12-09 (session 2 of at most 10), submitted with stop 81.8 and target 97.4, P 37%. Thesis: Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension. Invalidation: DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.
- **LYFT**, opened 2026-12-08 (session 3 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| TGT | short | 92 | 169.00 | limit | 174.60 | 157.80 | 2026-12-10 |
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

55 closed trades: 18W / 37L, total +3.57R, net $+4,050 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 55 | 20 | 31 | +0.06R |
| The same trades, bracket left alone | 54 | | | +0.09R |
| Ideas you passed on, or the caps dropped | 181 | 53 | 111 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 78 | 33% |
| 35%-40% | 102 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 215 brackets reached target first. Your Brier score is 0.224; saying 34% every time scores 0.224.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |
| LOW | short | stop | -0.67R | $-343 | 37% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AMGN | 472.63 (10:05 iex) | -1.9% | 481.92 | 473.68 / 471.59-480.10 | 12.51 (2.6%) | 432.75-488.53 | +3.5% / +7.8% | -0.1% | 2.7M |
| DOCU | 83.26 (10:00 iex) | -1.3% | 84.32 | 83.70 / 82.95-84.72 | 4.88 (5.8%) | 74.15-93.34 | +5.1% / +7.9% | +4.0% | 3.1M |
| LYFT | 15.27 (10:04 iex) | -3.1% | 15.76 | 15.63 / 15.25-15.73 | 0.86 (5.5%) | 14.96-18.25 | -6.3% / -5.4% | -9.5% | 11.0M |
| TGT | 165.50 (10:04 iex) | -3.7% | 171.77 | 166.00 / 165.21-168.00 | 5.12 (3.0%) | 156.14-180.86 | +1.4% / +7.3% | -2.5% | 4.6M |
| SNPS | 456.00 (10:04 iex) | -0.3% | 457.33 | 453.35 / 444.40-460.99 | 22.43 (4.9%) | 388.69-470.21 | +6.5% / +0.8% | +7.0% | 1.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 718.38 (10:05 iex) | -0.9% | 724.75 | 717.96 / 717.85-725.58 | 14.94 (2.1%) | 686.75-763.04 | -0.8% / -3.5% | -1.9% | 57.6M |
| QQQ | 650.43 (10:05 iex) | -0.5% | 653.69 | 646.71 / 646.56-657.37 | 20.49 (3.1%) | 606.23-695.57 | -0.4% / -5.7% | -1.9% | 54.4M |
| IWM | 267.86 (10:05 iex) | -1.7% | 272.44 | 269.70 / 267.83-270.51 | 5.37 (2.0%) | 256.32-283.72 | +0.2% / -1.1% | -1.6% | 25.0M |
| DIA | 499.30 (10:03 iex) | -1.6% | 507.60 | 501.62 / 499.30-505.13 | 8.48 (1.7%) | 479.40-526.46 | +0.2% / -1.1% | -1.0% | 3.1M |
| TLT | 81.18 (10:05 iex) | +0.1% | 81.07 | 81.13 / 80.86-81.17 | 0.82 (1.0%) | 78.80-82.48 | +0.9% / +1.7% | +1.6% | 37.6M |
| GLD | 343.17 (10:05 iex) | -2.7% | 352.71 | 346.72 / 343.07-347.56 | 8.43 (2.4%) | 313.96-369.38 | +3.3% / -2.5% | +5.2% | 11.3M |
| USO | 137.63 (10:05 iex) | +0.3% | 137.22 | 138.16 / 137.80-138.67 | 4.21 (3.1%) | 132.28-147.02 | -1.6% / -7.6% | -5.7% | 3.1M |
| SMH | 431.02 (10:05 iex) | -1.1% | 435.76 | 428.28 / 427.33-438.98 | 28.79 (6.6%) | 393.88-516.65 | -3.6% / -15.2% | -4.3% | 11.5M |
| XLK | 160.05 (10:05 iex) | -0.5% | 160.87 | 158.80 / 158.80-162.06 | 6.58 (4.1%) | 148.09-176.49 | -1.1% / -9.2% | -2.0% | 15.2M |
| XLF | 55.63 (10:05 iex) | -1.0% | 56.20 | 55.73 / 55.66-56.27 | 0.98 (1.7%) | 54.42-59.08 | -1.0% / +0.1% | -1.8% | 39.0M |
| XLE | 62.10 (10:05 iex) | -1.1% | 62.82 | 62.68 / 62.08-62.89 | 1.13 (1.8%) | 59.55-64.97 | +0.7% / -2.5% | -1.3% | 28.0M |
| XLV | 180.80 (10:05 iex) | -1.6% | 183.81 | 182.25 / 180.63-183.35 | 3.29 (1.8%) | 176.71-191.33 | -0.0% / +2.2% | -0.0% | 12.0M |
| XLI | 164.97 (10:05 iex) | -2.1% | 168.58 | 166.42 / 165.03-166.92 | 3.67 (2.2%) | 155.70-173.03 | +1.3% / +0.7% | -1.3% | 8.7M |
| XLY | 115.72 (10:05 iex) | -0.8% | 116.71 | 115.81 / 115.54-116.70 | 2.68 (2.3%) | 112.03-122.22 | -1.6% / +0.5% | -3.8% | 8.3M |
| XLP | 89.94 (10:05 iex) | -1.6% | 91.39 | 90.56 / 89.94-90.97 | 1.44 (1.6%) | 89.28-93.75 | -0.2% / +3.2% | -0.3% | 19.3M |
| XLU | 43.14 (10:05 iex) | -1.3% | 43.72 | 43.40 / 43.12-43.52 | 0.59 (1.4%) | 42.63-44.91 | -0.1% / +2.3% | -1.8% | 21.6M |
| XLB | 50.58 (10:05 iex) | -2.3% | 51.78 | 50.99 / 50.58-51.22 | 1.06 (2.1%) | 48.21-53.20 | +0.9% / +1.3% | +0.4% | 11.6M |
| XLRE | 43.72 (10:04 iex) | -1.1% | 44.20 | 44.01 / 43.72-44.15 | 0.63 (1.4%) | 42.40-44.78 | +0.9% / +2.9% | +0.9% | 7.1M |
| XLC | 111.18 (10:05 iex) | -0.1% | 111.34 | 111.07 / 110.72-111.98 | 2.83 (2.5%) | 99.75-112.22 | +3.7% / +3.5% | +0.7% | 6.4M |
| KRE | 64.69 (10:05 iex) | -0.7% | 65.15 | 64.61 / 64.45-65.04 | 1.50 (2.3%) | 64.26-73.11 | -6.0% / -7.5% | -4.8% | 19.9M |
| XHB | 101.25 (10:04 iex) | -2.4% | 103.70 | 102.51 / 101.20-102.75 | 2.51 (2.4%) | 96.34-104.66 | +2.1% / +4.1% | +1.4% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 349.70 (10:05 iex) | -0.7% | 352.27 | 348.20 / 346.90-351.78 | 7.54 (2.1%) | 340.56-360.83 | +0.1% / +2.0% | +0.4% | 41.5M |
| MSFT | 456.74 (10:05 iex) | -0.3% | 457.89 | 452.72 / 452.72-463.36 | 17.13 (3.7%) | 446.13-533.73 | -6.5% / -10.8% | -3.9% | 27.4M |
| NVDA | 130.02 (10:05 iex) | -2.1% | 132.82 | 130.74 / 129.83-132.89 | 12.76 (9.6%) | 124.30-177.26 | -11.4% / -29.6% | -12.5% | 370.2M |
| AMZN | 255.77 (10:05 iex) | -0.7% | 257.55 | 254.77 / 253.69-258.53 | 9.71 (3.8%) | 235.96-274.87 | -0.2% / +0.5% | -1.9% | 42.9M |
| GOOGL | 279.32 (10:05 iex) | -1.1% | 282.54 | 279.37 / 277.70-282.29 | 11.81 (4.2%) | 262.53-304.73 | -0.8% / -8.2% | -3.0% | 36.7M |
| META | 664.70 (10:05 iex) | +2.1% | 651.17 | 656.61 / 654.50-673.42 | 27.39 (4.2%) | 558.68-669.30 | +4.3% / -0.9% | +0.8% | 14.7M |
| TSLA | 357.49 (10:05 iex) | +2.4% | 349.02 | 349.35 / 348.86-362.36 | 22.86 (6.5%) | 344.33-430.50 | -10.2% / -8.7% | -17.8% | 35.1M |
| AVGO | 336.96 (10:05 iex) | +6.5% | 316.37 | 323.92 / 323.32-345.54 | 18.99 (6.0%) | 278.00-369.82 | -3.7% / -5.6% | -7.0% | 30.4M |
| AMD | 435.60 (10:05 iex) | -0.5% | 437.85 | 430.04 / 427.75-446.50 | 40.51 (9.3%) | 370.40-594.00 | -6.8% / -15.7% | -4.3% | 39.3M |
| ORCL | 101.42 (10:05 iex) | +2.1% | 99.35 | 99.07 / 99.00-103.84 | 7.07 (7.1%) | 92.27-130.77 | -9.6% / -19.2% | -7.3% | 30.4M |
| NFLX | 60.75 (10:05 iex) | +1.4% | 59.94 | 59.61 / 59.21-61.26 | 1.94 (3.2%) | 56.56-64.56 | -0.2% / -6.5% | -0.4% | 36.8M |
| CRM | 172.47 (10:05 iex) | -1.3% | 174.77 | 172.40 / 171.62-174.43 | 9.15 (5.2%) | 167.88-220.00 | -9.8% / -19.5% | -9.1% | 8.7M |
| JPM | 310.69 (10:04 iex) | -0.6% | 312.69 | 310.00 / 309.02-315.30 | 7.56 (2.4%) | 305.38-347.20 | -3.5% / -5.5% | -3.8% | 6.9M |
| GS | 811.43 (10:03 iex) | -0.6% | 816.21 | 803.50 / 803.00-824.82 | 29.04 (3.6%) | 768.19-926.99 | -3.0% / -6.2% | -3.6% | 2.5M |
| BAC | 46.32 (10:05 iex) | -0.3% | 46.44 | 45.90 / 45.81-46.91 | 1.11 (2.4%) | 45.95-50.71 | -3.7% / -7.4% | -3.6% | 36.9M |
| XOM | 161.81 (10:05 iex) | -0.9% | 163.31 | 162.80 / 161.69-163.64 | 2.91 (1.8%) | 156.67-170.63 | +0.5% / -2.9% | +0.2% | 13.6M |
| CVX | 210.51 (10:05 iex) | -0.9% | 212.37 | 212.27 / 210.31-213.34 | 3.74 (1.8%) | 205.34-218.22 | +0.3% / -1.2% | -1.5% | 7.8M |
| LLY | 1,388.44 (10:05 iex) | -1.4% | 1,407.69 | 1,396.50 / 1,383.61-1,413.88 | 37.40 (2.7%) | 1,341.46-1,475.25 | +0.4% / +6.4% | -0.2% | 2.9M |
| UNH | 351.65 (10:05 iex) | -2.2% | 359.68 | 358.30 / 351.12-359.23 | 12.32 (3.4%) | 317.09-412.53 | -0.7% / -5.6% | +0.8% | 7.8M |
| JNJ | 260.06 (10:05 iex) | -2.4% | 266.58 | 264.31 / 260.14-265.40 | 5.92 (2.2%) | 262.61-288.81 | -2.1% / +0.0% | -0.4% | 8.1M |
| WMT | 123.87 (10:05 iex) | -1.9% | 126.22 | 124.91 / 123.92-125.69 | 2.87 (2.3%) | 123.27-133.19 | -1.4% / +3.9% | -0.3% | 23.6M |
| COST | 1,072.52 (10:03 iex) | -0.8% | 1,081.25 | 1,073.00 / 1,072.19-1,082.97 | 18.08 (1.7%) | 1,042.07-1,118.45 | +0.0% / +7.2% | -0.8% | 2.5M |
| HD | 342.71 (10:05 iex) | -2.3% | 350.62 | 349.25 / 342.33-349.25 | 8.12 (2.3%) | 328.15-363.36 | +0.7% / +7.4% | -1.0% | 4.9M |
| CAT | 539.27 (10:05 iex) | -6.2% | 574.87 | 551.50 / 537.67-555.89 | 24.14 (4.2%) | 508.11-613.57 | +1.0% / -12.5% | -1.9% | 3.3M |
| BA | 158.33 (10:05 iex) | -2.5% | 162.40 | 160.75 / 158.26-160.87 | 5.38 (3.3%) | 155.56-177.80 | -2.6% / -8.1% | -6.1% | 6.5M |
| DAL | 81.85 (10:04 iex) | -0.4% | 82.14 | 80.97 / 80.72-82.21 | 2.90 (3.5%) | 78.04-92.10 | -2.2% / -0.6% | -0.7% | 5.0M |
| UAL | 105.67 (10:04 iex) | -0.6% | 106.32 | 104.88 / 104.01-106.22 | 4.56 (4.3%) | 98.68-119.79 | -0.9% / -0.5% | -0.6% | 4.5M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SNOW | 304.85 (10:05 iex) | +4.3% | 292.24 | 294.65 / 293.10-310.03 | 18.54 (6.3%) | 251.08-310.19 | +3.0% / -4.9% | -2.2% | 5.7M |
| MU | 760.80 (10:05 iex) | +2.9% | 739.08 | 725.50 / 725.17-776.73 | 69.10 (9.3%) | 548.13-827.58 | +4.8% / -11.3% | +2.7% | 36.8M |
| APP | 449.02 (10:05 iex) | +2.8% | 437.00 | 435.83 / 431.50-454.15 | 28.13 (6.4%) | 346.17-444.53 | +9.5% / +32.7% | +3.5% | 4.7M |
| RIVN | 11.11 (10:05 iex) | +2.7% | 10.81 | 10.95 / 10.79-11.38 | 0.70 (6.4%) | 10.28-13.82 | -9.3% / -14.8% | -12.0% | 29.6M |
| RBLX | 70.97 (10:05 iex) | +1.3% | 70.04 | 69.99 / 69.83-71.76 | 3.84 (5.5%) | 43.43-70.12 | +27.9% / +36.8% | +20.8% | 10.3M |
| DDOG | 186.51 (10:04 iex) | +0.9% | 184.83 | 183.95 / 183.32-188.52 | 12.30 (6.7%) | 149.84-198.80 | +5.3% / -16.6% | -1.7% | 4.9M |
| ANET | 196.65 (10:05 iex) | +0.8% | 195.00 | 193.25 / 192.35-201.74 | 12.23 (6.3%) | 154.51-212.16 | +3.6% / +3.4% | -2.0% | 8.1M |
| AAL | 12.20 (10:05 iex) | +0.8% | 12.10 | 11.89 / 11.82-12.21 | 0.54 (4.5%) | 11.22-14.18 | -4.4% / -4.8% | -2.8% | 60.2M |
| MSTR | 66.50 (10:05 iex) | -5.1% | 70.10 | 67.73 / 66.37-69.13 | 7.80 (11.1%) | 60.95-124.14 | -18.0% / -42.0% | -16.5% | 33.0M |
| ENTG | 139.83 (10:05 iex) | -5.1% | 147.39 | 143.09 / 139.87-144.61 | 12.75 (8.7%) | 116.58-170.99 | +1.3% / -0.6% | -4.1% | 3.2M |
| ETSY | 76.91 (10:03 iex) | -4.8% | 80.76 | 80.05 / 76.91-80.37 | 3.70 (4.6%) | 76.04-90.02 | -1.5% / -2.8% | -0.7% | 2.8M |
| LULU | 94.97 (10:05 iex) | -4.7% | 99.64 | 97.52 / 94.78-99.00 | 4.65 (4.7%) | 91.44-112.81 | -4.2% / -2.5% | -4.1% | 3.6M |
| DKNG | 17.01 (10:05 iex) | -4.4% | 17.80 | 17.54 / 16.92-17.54 | 0.96 (5.4%) | 15.43-19.90 | +0.7% / -7.1% | +3.9% | 12.7M |
| ALB | 78.23 (10:04 iex) | -4.4% | 81.84 | 79.99 / 78.23-81.51 | 3.48 (4.3%) | 76.34-97.21 | -3.8% / -11.7% | -2.2% | 2.1M |
| BX | 113.97 (10:04 iex) | -4.2% | 118.93 | 116.85 / 113.95-117.22 | 4.29 (3.6%) | 110.45-126.67 | -0.2% / +2.3% | -2.9% | 3.9M |
| NEM | 109.96 (10:05 iex) | -4.0% | 114.58 | 112.65 / 110.01-113.30 | 4.45 (3.9%) | 93.66-120.12 | +6.4% / +2.3% | +5.8% | 7.4M |
