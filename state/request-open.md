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

I'm making no new trades this morning. The BA and LYFT shorts and the NET buy limit at 327 stay exactly as submitted, and the one setup worth acting on, a Lennar short, is left for the 10:05 ET review.

# Pre-market brief: Thursday 2026-12-17
*Written 09:05 ET (15:05 Stockholm, ET +6h today). The cash session runs 09:30–16:00 ET (15:30–22:00 Stockholm).*

### 1. Tape

- **Futures are higher, led by chips.** At 08:31 ET S&P E-minis were +1.09% and Nasdaq-100 E-minis +1.56% (Reuters via Investing.com). On the tape: SPY 703.26 (+1.0%), QQQ +1.5%, SMH +2.9%, NVDA +5.1%.
- **Why chips are up:** Xinhua reported that Trump told Xi the US is willing to export more chips to China. A US official said export policy has not changed, and Bessent capped any sales at H200 level. Micron (MU) reports tonight.
- **The 08:30 data cut both ways.**
  - Jobless claims were 181K against about 195K, and the four-week average is the lowest since 1969. That supports more Fed hikes: CME prices about 80% for a January hike.
  - The Philly Fed fell to 2.3 against about 12, and housing starts and permits both fell.
  - TLT is −0.8% and the 10-year is about 4.95%. SPY has slipped from 705.53 at 07:45 to 703.26 after the data.
- **Regime:** a counter-trend bounce inside a downtrend driven by rising rates. SPY is −3.9% over 5 days and −6.4% against its 50-day average, with VIX about 22.
  - Defensives are red: XLP is near its 20-day low and WMT is under its 20-day low.
  - Rate-sensitive housing is the weak spot: Lennar is −7%, D.R. Horton −2%, HD −1.4%.
- **Edge:** at the index level today leans long (short covering into MU). For single names, the edge is still **short** in rate-sensitive housing, where today has a fresh, sourced fundamental catalyst.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| ~07:00 (released) | 13:00 | Merck/Moderna Phase 2 INTerpath-005 interim result (bladder cancer) | Met the interim disease-free-survival bar. No numbers were released and no formal statistical test was run. MRNA +22–30% pre-market, MRK +5–7% | MRNA/MRK passes |
| 08:00 (released) | 14:00 | ACN Q1 FY27 results | EPS 4.06 vs 3.94; revenue $19.44B vs $19.33B; bookings $21.45B vs $19.95B. Full-year guide kept in local currency, reported EPS cut for FX. Stock +6.5–7.7% pre-market (~235–238) | ACN pass |
| Before the open (released) | — | CTAS, GIS, FDS, KMX results | FDS +6%, KMX +7.5–8%, CTAS +3% | none |
| 08:30 (released) | 14:30 | Initial jobless claims | **181K vs 194–195K**; continuing claims 1.683M (+30K). Economists flag holiday and cyber-attack distortions | macro, rates |
| 08:30 (released) | 14:30 | Philly Fed | **2.3 vs ~12** (Nov 6.3); prices paid 51.3 (−7), new orders 21.5 | macro |
| 08:30 (released) | 14:30 | Housing starts / permits (Nov) | Starts 1.191M (−7.1%; margin of error ±12.6 pts); permits 1.191M (−8.2%) | LEN, HD, XHB |
| During the day (time not verified) | — | Lutnick at Senate Banking (Nvidia export oversight) | Headline risk for NVDA and SMH | none held |
| 11:00 | 17:00 | **LEN earnings call** | Results were released Dec 16 after the close | LEN review condition |
| After 16:00 | after 22:00 | **MU fiscal Q1** | Consensus EPS ~$38.49 on ~$62.3B revenue; options imply a ~10–13.5% move | SMH/chips, NET slightly |

I did not verify a Treasury auction or any Fed speaker for today.

### 3. Open positions and resting entries

- **BA short, session 3 of 10. Invalidation not met: hold.**
  - Evidence: I found no firm China order announced by Boeing, the White House or MOFCOM since Dec 14.
    - The Dec 16 Trump–Xi dinner readouts cover chips, not Boeing.
    - The latest dated China order I found is still Xiamen Airlines on Nov 24.
  - No GE9X seal validation; the Dec 14 failed test is the original catalyst.
  - No broker upgrade found.
  - BA is at 151.21. The bracket stays at 156.10 / 137.23.
- **LYFT short, session 8 of 10. Invalidation not met: hold.**
  - Evidence: no deal, no AV partnership, no guidance raise, no upgrade and no MoffettNathanson reversal.
  - The one fresh item I found points the thesis's way: a Wells Fargo downgrade to Underweight with a $14 target. It is reported as Dec 11, but I am not certain of that date.
  - LYFT is at 14.55. The bracket stays at 16.70 / 13.25.
  - Session 10 is Monday Dec 21; close it then if the bracket hasn't resolved.
- **NET resting buy limit at 327 (stop 298.50, target 384): keep.**
  - Pre-market is 358.50 (+2.9%). The level still describes the trade I want, a pullback into the gap.
  - The harness clears it before the weekend.

### 4. New plays

None placed now. My one real setup is a LEN short, and its best form depends on how the opening gap trades. That resolves by 10:05 ET, so it is set out in section 7 with exact levels.

**The setup (all verified unless marked):**
- **Catalyst.** Lennar's Q4 FY26 results came out Dec 16 after the close:
  - Adjusted EPS $0.79 against ~$1.42.
  - Revenue $7.65B against ~$8.73B.
  - New orders −20%.
  - Home gross margin 12.2%.
  - Guidance: Q1 gross margin ~11% against ~14.5% modelled, Q1 orders ~16,000 against 18,362, and **FY27 deliveries ~70,000 against ~82,000 consensus**.
  - Truist raised the risk of a dividend cut.
  - Sources: Blockonomi, Seeking Alpha and TipRanks. I could not open the company release itself (403), so the figures come from three consistent secondary reports. **Flagged.**
- **Price.** Prior close 69.93. Pre-market 64.44–65.53 across Benzinga, GuruFocus (07:00 ET) and Unusual Whales (07:45 ET).
- **How far it has already moved.** ATR is about 2.85 (4.1%). *Inferred:* I calculated it from StockAnalysis daily bars. The gap is about 1.7 ATR. Before the print LEN had already fallen from 86.79 (Nov 25) to 69.93, about −19%.
- **Why not short it at the open now.**
  - The stock is crowded short: unusual put buying, consensus "Reduce", and BofA and Morgan Stanley targets at 58.
  - It is down 25% in three weeks.
  - The 11:00 ET call is still ahead.
  - That makes the first 30 minutes a likely short-covering window. I want to see the gap accepted below the open before shorting.

### 5. Both sides

- **Best short: LEN**, handed to the review (section 7).
  - Shadow version without confirmation from the open: sell stop 63.40, stop 67.40, target 55.40 (2R). P = 0.33 against a 34% base rate.
  - Moved up for: a fresh guidance reset of about 15%, rates moving against housing, and today's starts/permits data.
  - Moved down by the same amount for: −25% already, crowded positioning, and the call.
  - Value −0.01R, conviction 2.
  - With the open confirming, P rises to 0.36 (value +0.08R), conviction 3.
- **Best long: ACN** (passed).
  - Buy limit 229.50 (about half the gap from 220.90 to ~236), stop 212.50 (under the Dec 16 low of 213.08), target 263.50 (2R, near the Dec 4 high of 265.05).
  - P = 0.30, value −0.10R, conviction 2.
  - The bookings beat is real. But the Q2 revenue guide was below consensus, the FX cut lowered reported EPS, and gap-ups have been sold in this tape (JBL yesterday). ATR is about 11 (4.7%, my calculation).
- **Other shorts I looked at:**
  - HD: below its 20-day low pre-market, but the only catalyst is the LEN read-across, and my last HD short stopped out.
  - XHB: sitting on its 20-day low of 94.63.
  - Staples (XLP, WMT, COST): weakness here is rotation, not a catalyst.

### 6. Passing on

- **LEN blind sell stop (63.40 / 67.40 / 55.40, P 0.33):** the decision moves to the review, for the reasons in section 4.
- **ACN long (229.50 / 212.50 / 263.50, P 0.30):** no value on my numbers, as above.
- **MRNA long, buy stop 276.00 (above the 271.39 20-day high), stop 246.00, target 336.00, P 0.27.**
  - The interim analysis was "administrative", with no hazard ratio and no formal test.
  - The stock is already up about 3 ATR into its 20-day high, and gap risk is extreme.
  - No short either: fading positive biotech data is not a setup.
- **MRK:** I could not verify a current price (search returned only stale quotes), so no levels. The +5–7% for a 50% share of a Phase 2 interim with no numbers looks rich, but I have no verified level.
- **HD short, sell stop 322.00, stop 331.00, target 304.00, P 0.32.** The catalyst is only a read-across, and my last HD short stopped.
- **Chips / NVDA:** I won't chase +5% into the Lutnick hearing and an MU print with a 10–13% implied move.
- **KMX, FDS, MLKN:** day-1 earnings gaps I did not research to pass-2 standard.

### 7. For the post-open review

**1. LEN short at 0.5% risk, conviction 3, P 0.36.**

Act only if all five conditions hold at ~10:05 ET:
- (a) LEN is below its 09:30 opening print.
- (b) LEN is at or below 65.00.
- (c) The session high is at or below 67.50, so less than half the gap (to ~67.45) has been filled.
- (d) LEN is at or above 61.00. Below that the move (~3 ATR from 69.93) is spent before entry.
- (e) No new broker upgrade or company release before 10:05.

The order:
- Short at market.
- **Stop:** session high + 0.40, but at least entry + 3.00 (about 1 ATR) and no higher than 68.40.
- **Target:** entry − 2 × (stop − entry).
- `earnings_date`: 2027-03-10. This is from a single aggregator, not confirmed by the company. The Dec 16 report has already happened, and the 11:00 ET call is commentary on released numbers, so this is not an event trade.
- **Invalidation:** LEN announces a buyback acceleration or a reaffirmed dividend with raised FY27 deliveries, or a broker upgrades it.

If LEN is above its opening print, or above 66.50, pass. Supply is being absorbed, and the shadow in `passed` stands.

**2. BA, LYFT and NET:** no action unless an invalidation listed above has happened by 10:00.

**3. SPY:** no change. The 686.75 20-day low is about 2.4% away.

### 8. Book state

- **No new orders:** gross ~26% (cap 150%), net ~−14% (cap ±100%), risk at stake 1.50% (cap 4%), 3 of 8 slots. The session is −0.11%, so the daily loss limit is not triggered.
- **If the review adds LEN at 0.5%:** risk ~2.0%, net ~−22%, gross ~34%, 4 of 8 slots. Sector caps are fine: Consumer Discretionary about −8%, Industrials about −20%.

```json
{
  "date": "2026-12-17",
  "no_trade": true,
  "session_note": "Chip-led bounce (ES +1.1%, NQ +1.6%) inside a rate-driven downtrend; claims 181K vs 195K keeps Jan-hike odds ~80%, 10y ~4.95%. Best setup is a LEN short after a Q4 miss and a FY27 delivery guide of 70k vs ~82k, but it is crowded and already -25% in 3 weeks with the call at 11:00 ET, so the review takes it only if at 10:05 LEN is below its opening print, at or below 65.00, has a session high at or below 67.50 and is at or above 61.00. BA/LYFT held (no invalidation), NET 327 limit kept.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "LEN",
      "direction": "short",
      "entry_type": "stop",
      "entry": 63.40,
      "stop": 67.40,
      "targets": [55.40],
      "p_target_first": 0.33,
      "reason": "Blind pre-open version of the best short: Dec 16 Q4 miss (adj EPS 0.79 vs ~1.42, Q1 GM guide ~11% vs 14.5%, FY27 deliveries ~70k vs ~82k). Passed in favour of a review condition because the stock is crowded short, -25% in 3 weeks and has its call at 11:00 ET. Conviction 2, value -0.01R."
    },
    {
      "ticker": "ACN",
      "direction": "long",
      "entry_type": "limit",
      "entry": 229.50,
      "stop": 212.50,
      "targets": [263.50],
      "p_target_first": 0.30,
      "reason": "Best long: Q1 FY27 beat (EPS 4.06 vs 3.94, bookings 21.45B vs 19.95B, LC guide held) but Q2 revenue guide below consensus and FX cut to reported EPS; gap-ups are being sold in this tape (JBL Dec 16). Conviction 2, value -0.10R."
    },
    {
      "ticker": "MRNA",
      "direction": "long",
      "entry_type": "stop",
      "entry": 276.00,
      "stop": 246.00,
      "targets": [336.00],
      "p_target_first": 0.27,
      "reason": "INTerpath-005 Phase 2 interim met its disease-free-survival bar, but it was an administrative look with no numbers released and no formal test. Already ~3 ATR up into its 20-day high, extreme gap risk. Conviction 1."
    },
    {
      "ticker": "HD",
      "direction": "short",
      "entry_type": "stop",
      "entry": 322.00,
      "stop": 331.00,
      "targets": [304.00],
      "p_target_first": 0.32,
      "reason": "Under its 20-day low pre-market on the LEN read-across and Nov starts -7.1%/permits -8.2%, but it has no catalyst of its own and the last HD short stopped out. Conviction 2, value -0.04R."
    }
  ]
}
```

Sources:
- [Reuters via Investing.com: Wall St futures rise as chips extend rally; Micron results awaited](https://www.investing.com/news/economy-news/wall-st-futures-rise-as-chips-extend-rally-micron-results-awaited-5092050)
- [CNBC: Stocks making the biggest moves premarket, Dec 17](https://cnbc.com/2026/12/17/stocks-moving-the-most-today-live-updates.html)
- [Unusual Whales: premarket brief, Accenture and Lennar](https://unusualwhales.com/news/premarket-brief-stocks-accenture-lennar-2026-12-17)
- [TipRanks: US stocks rise ahead of housing starts, claims, Philly Fed, Micron](https://www.tipranks.com/news/u-s-stocks-rise-ahead-of-housing-starts-jobless-claims-philly-fed-data-and-micron-earnings-today)
- [Invezz: Nasdaq 100 futures jump, 5 things to know](https://invezz.com/news/2026/12/17/nasdaq-100-futures-jump-460-points-5-things-to-know-before-wall-street-opens/)
- [Investing.com/Reuters: US weekly jobless claims lowest in more than 57 years](https://www.investing.com/news/economic-indicators/us-weekly-jobless-claims-lowest-in-more-than-57-years-5092711)
- [StockAnalysis: jobless claims Dec 17](https://stockanalysis.com/news/jobless-claims-december-17-2026/)
- [FXStreet: initial claims 181K vs 194K](https://www.fxstreet.com/news/united-states-weekly-initial-jobless-claims-decline-to-181k-vs-194k-expected-202612171333)
- [InvestingLive: Philadelphia Fed 2.3 vs 12.0](https://investinglive.com/news/philadelphia-fed-business-index-for-december-2-3-vs-12-0-estimate/)
- [Philadelphia Fed MBOS December 2026](https://www.philadelphiafed.org/surveys-and-data/regional-economic-analysis/mbos-2026-12)
- [The Company Chronicle: November permits drop 8.2%](https://thecompanychronicle.com/story/housing-permits-november-2026-1-191-million-apartments-drop)
- [EconoTimes: November starts and permits 1.191M](https://econotimes.com/U-S-Housing-Starts-and-Permits-Each-Record-1-191-Million-Rate-in-November-1787682)
- [CNBC: Trump tells Xi US willing to export more chips](https://www.cnbc.com/2026/12/16/us-export-more-chips-china.html)
- [ABC News: no change in chip policy](https://abcnews.com/Politics/trump-tells-xi-us-export-chips-china-chinese/story?id=138974735)
- [Cryptobriefing: Lutnick faces Senate questions](https://cryptobriefing.com/lutnick-senate-nvidia-chip-exports-china/)
- [Blockonomi: Lennar drops 8% after Q4 miss](https://blockonomi.com/lennar-len-stock-drops-8-after-q4-miss-and-weak-margin-outlook/)
- [GuruFocus: why Lennar is down premarket](https://www.gurufocus.com/news/9261383/why-is-lennar-len-stock-down-in-premarket-trading-today-q4-miss-weak-2027-outlook)
- [Seeking Alpha: biggest stock movers Thursday](https://seekingalpha.com/news/4683723-biggest-stock-movers-thursday)
- [TipRanks: Lennar sinks after big miss](https://www.tipranks.com/news/lennar-stock-len-sinks-after-big-miss-on-q4-results)
- [TipRanks/The Fly: Truist concerned Lennar dividend may be cut](https://www.tipranks.com/news/the-fly/truist-concerned-that-lennar-dividend-may-be-cut-thefly-news)
- [TipRanks/The Fly: BofA cuts Lennar target to $58](https://www.tipranks.com/news/the-fly/lennar-price-target-lowered-to-58-from-65-at-bofa-thefly-news)
- [Defense World: unusual put buying in Lennar](https://www.defenseworld.net/2026/12/17/lennar-nyselen-stock-sees-unusually-high-put-option-buying.html)
- [Finviz: Lennar Q4 call on Dec 17 at 11:00 ET](https://finviz.com/news/429409/lennar-corporation-to-broadcast-its-fourth-quarter-2026-earnings-call-on-december-17-2026)
- [Bullstory: Lennar Q1 2027 date](https://bullstory.io/en/stocks/len/earnings/2027-q1)
- [StockAnalysis: LEN price history](https://stockanalysis.com/stocks/len/history/)
- [StockAnalysis: ACN price history](https://stockanalysis.com/stocks/acn/history/)
- [Startup Fortune: Accenture beats on bookings, holds outlook](https://startupfortune.com/accenture-beats-on-bookings-and-holds-its-2027-outlook-as-shares-jump-premarket/)
- [Accenture Q1 FY27 earnings release](https://investor.accenture.com/~/media/Files/A/accenture-v4/investors/earnings-reports/2027/q1-fy27-accenture-earnings-news-release.pdf)
- [StockAnalysis: Moderna jumps 30% premarket on bladder trial](https://stockanalysis.com/news/moderna-merck-cancer-vaccine-bladder-cancer-trial/)
- [Yahoo Finance: Merck and Moderna announce INTerpath-005](https://finance.yahoo.com/healthcare/articles/merck-moderna-announce-phase-2-114500833.html)
- [Fierce Biotech: Merck, Moderna hail encouraging step](https://www.fiercebiotech.com/biotech/merck-moderna-hail-encouraging-step-mrna-vaccines-expansion-bladder-cancer)
- [TipRanks: Micron implied move](https://www.tipranks.com/news/4238650-2)
- [FinanceFeeds: MU options price a 13.5% move](https://financefeeds.com/micron-mu-stock-757-sunday-options-price-13-5-percent-results-move-bull-777-bear-705/)
- [GuruFocus: Boeing 777X engine fix fails test](https://gurufocus.com/news/9254870/why-is-boeing-ba-stock-down-in-premarket-trading-today-777x-engine-fix-fails-test)
- [Stocktwits: Wells Fargo downgrades Lyft](https://stocktwits.com/news-articles/markets/equity/uber-stock-nears-two-year-low-as-wells-fargo-warns-of-waymo-tesla-competition-downgrades-lyft/cN58eKQR9y9)
- [AAII: Lyft stock](https://www.aaii.com/investingideas/article/575165-why-lyft-inc8217s-lyft-stock-is-up-539)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-17. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,439.21**
- Cash: $124,136.61
- Session P&L so far: -0.25% (new entries are blocked at -3.0%)
- Gross exposure: $26,583 (26% of equity, cap 150%)
- Net exposure: $-14,811 (-14%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.51% of equity, cap 4.0%) — 2.49% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 152.44 | -218 (-1.8%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.66 | +612 (+6.9%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 3 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 8 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| NET | long | 18 | 327.00 | limit | 298.50 | 384.00 | 2026-12-15 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 206 | 60 | 121 | -0.05R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 4 | 75% |
| 30%-35% | 91 | 34% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 234 brackets reached target first. Your Brier score is 0.225; saying 34% every time scores 0.225. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| BA | 152.44 (10:05 iex) | +1.3% | 150.52 | 150.80 / 150.00-152.84 | 4.86 (3.2%) | 147.97-177.80 | -7.6% / -13.0% | -7.3% | 7.7M |
| LYFT | 14.66 (10:05 iex) | +1.3% | 14.48 | 14.62 / 14.37-14.70 | 0.78 (5.4%) | 13.82-18.25 | -11.0% / -12.7% | -8.1% | 11.6M |
| NET | 362.24 (10:03 iex) | +3.9% | 348.51 | 358.27 / 353.85-366.36 | 28.08 (8.1%) | 265.74-389.00 | +6.9% / +10.7% | -0.3% | 6.0M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 711.12 (10:05 iex) | +2.2% | 696.15 | 704.91 / 704.86-711.53 | 10.92 (1.6%) | 686.75-741.32 | -3.1% / -6.4% | -3.9% | 60.9M |
| QQQ | 657.94 (10:05 iex) | +3.0% | 638.94 | 650.66 / 650.19-658.23 | 14.47 (2.3%) | 606.23-676.49 | -1.1% / -6.2% | -2.3% | 55.5M |
| IWM | 262.85 (10:05 iex) | +1.7% | 258.54 | 260.53 / 260.26-262.89 | 4.40 (1.7%) | 255.28-277.13 | -3.2% / -5.1% | -4.7% | 26.7M |
| DIA | 484.67 (10:00 iex) | +1.1% | 479.43 | 481.57 / 481.57-485.02 | 6.67 (1.4%) | 475.61-514.18 | -3.8% / -6.2% | -5.5% | 3.3M |
| TLT | 80.73 (10:05 iex) | -1.1% | 81.64 | 80.92 / 80.66-80.98 | 0.75 (0.9%) | 79.49-82.48 | +0.8% / +1.7% | +0.7% | 39.3M |
| GLD | 335.37 (10:04 iex) | +0.1% | 335.09 | 335.74 / 335.32-336.62 | 7.06 (2.1%) | 313.96-352.91 | -0.6% / -6.2% | -5.0% | 10.9M |
| USO | 135.67 (10:04 iex) | +2.5% | 132.34 | 135.84 / 135.61-136.12 | 4.09 (3.1%) | 126.79-146.56 | -3.0% / -9.9% | -3.6% | 2.9M |
| SMH | 456.18 (10:04 iex) | +5.5% | 432.29 | 447.93 / 447.86-457.09 | 19.97 (4.6%) | 393.88-479.96 | -0.8% / -12.4% | -0.8% | 11.1M |
| XLK | 162.38 (10:05 iex) | +3.7% | 156.54 | 160.66 / 160.50-162.51 | 4.65 (3.0%) | 148.09-169.31 | -1.5% / -9.3% | -2.7% | 15.4M |
| XLF | 53.70 (10:05 iex) | +1.0% | 53.17 | 53.38 / 53.34-53.74 | 0.85 (1.6%) | 52.49-57.56 | -4.5% / -5.3% | -5.4% | 44.3M |
| XLE | 58.13 (10:04 iex) | +1.6% | 57.19 | 57.91 / 57.71-58.35 | 1.22 (2.1%) | 56.71-64.23 | -6.3% / -10.7% | -9.0% | 32.1M |
| XLV | 176.47 (10:05 iex) | +0.1% | 176.34 | 176.82 / 175.98-177.17 | 2.97 (1.7%) | 173.55-186.54 | -2.8% / -2.6% | -4.1% | 12.8M |
| XLI | 162.99 (10:05 iex) | +1.8% | 160.12 | 161.22 / 161.19-162.93 | 2.96 (1.8%) | 155.70-173.03 | -2.8% / -3.9% | -5.0% | 9.4M |
| XLY | 114.83 (10:04 iex) | +1.3% | 113.33 | 113.92 / 113.81-115.03 | 2.02 (1.8%) | 112.03-121.82 | -3.4% / -2.7% | -2.9% | 8.2M |
| XLP | 87.54 (10:05 iex) | -0.2% | 87.72 | 87.05 / 87.02-87.81 | 1.38 (1.6%) | 86.93-93.75 | -3.4% / -1.8% | -4.0% | 19.3M |
| XLU | 42.50 (10:04 iex) | +1.3% | 41.96 | 42.05 / 41.98-42.51 | 0.64 (1.5%) | 41.67-44.91 | -3.2% / -2.3% | -4.0% | 23.7M |
| XLB | 48.11 (10:04 iex) | +0.4% | 47.94 | 48.05 / 47.90-48.14 | 0.98 (2.0%) | 47.34-52.96 | -5.1% / -6.2% | -7.4% | 12.7M |
| XLRE | 44.08 (10:04 iex) | +0.7% | 43.76 | 43.52 / 43.52-44.12 | 0.57 (1.3%) | 42.40-44.78 | +0.3% / +1.2% | -1.0% | 7.6M |
| XLC | 110.30 (10:05 iex) | +1.4% | 108.80 | 109.56 / 109.28-110.58 | 2.31 (2.1%) | 99.75-112.22 | +0.9% / +1.3% | -2.3% | 6.7M |
| KRE | 61.38 (10:05 iex) | +1.4% | 60.54 | 60.95 / 60.87-61.49 | 1.42 (2.3%) | 59.88-71.25 | -9.2% / -13.0% | -7.1% | 25.3M |
| XHB | 95.34 (10:03 iex) | -0.2% | 95.50 | 94.68 / 94.41-95.34 | 2.33 (2.4%) | 94.63-104.66 | -5.2% / -4.3% | -7.9% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 327.07 (10:05 iex) | +0.2% | 326.57 | 326.20 / 324.96-327.60 | 6.33 (1.9%) | 323.20-359.50 | -5.8% / -5.5% | -7.3% | 42.9M |
| MSFT | 436.19 (10:05 iex) | +3.3% | 422.29 | 430.96 / 430.91-437.02 | 14.27 (3.4%) | 418.67-526.49 | -9.8% / -16.3% | -7.8% | 27.9M |
| NVDA | 133.56 (10:05 iex) | +8.3% | 123.28 | 130.40 / 130.35-135.08 | 7.13 (5.8%) | 118.25-171.23 | -12.1% / -30.6% | -7.2% | 329.1M |
| AMZN | 258.09 (10:05 iex) | +3.1% | 250.29 | 254.80 / 253.87-257.65 | 7.36 (2.9%) | 235.96-274.00 | -1.9% / -2.4% | -2.8% | 43.3M |
| GOOGL | 275.38 (10:05 iex) | +3.5% | 266.00 | 270.94 / 270.91-276.21 | 9.11 (3.4%) | 259.00-301.45 | -4.7% / -11.3% | -5.9% | 37.6M |
| META | 706.63 (10:04 iex) | +4.2% | 677.91 | 692.03 / 687.50-712.02 | 25.68 (3.8%) | 558.25-692.65 | +7.0% / +4.3% | +4.2% | 15.4M |
| TSLA | 378.82 (10:05 iex) | +4.2% | 363.56 | 373.05 / 371.08-381.02 | 18.16 (5.0%) | 343.60-430.50 | -4.6% / -4.6% | +4.2% | 36.3M |
| AVGO | 381.13 (10:05 iex) | +5.7% | 360.68 | 369.94 / 368.00-382.71 | 17.47 (4.8%) | 278.00-369.26 | +9.8% / +8.0% | +14.0% | 33.5M |
| AMD | 486.21 (10:05 iex) | +7.0% | 454.45 | 472.99 / 471.92-487.80 | 30.08 (6.6%) | 370.40-555.01 | +3.0% / -8.9% | +3.8% | 34.5M |
| ORCL | 119.13 (10:05 iex) | +6.0% | 112.42 | 116.84 / 116.49-119.75 | 6.12 (5.4%) | 92.27-118.70 | +7.2% / -5.6% | +13.2% | 38.4M |
| NFLX | 59.56 (10:05 iex) | -0.1% | 59.60 | 59.88 / 59.41-60.09 | 1.98 (3.3%) | 56.56-62.71 | +0.1% / -5.8% | -0.6% | 40.2M |
| CRM | 157.81 (10:04 iex) | +0.9% | 156.33 | 157.16 / 155.82-158.35 | 7.83 (5.0%) | 153.09-199.83 | -13.5% / -25.5% | -10.3% | 9.8M |
| JPM | 296.35 (10:04 iex) | +1.5% | 292.01 | 295.06 / 293.83-296.62 | 6.94 (2.4%) | 288.09-330.09 | -6.7% / -10.9% | -6.6% | 8.3M |
| GS | 811.39 (10:05 iex) | +2.3% | 792.94 | 808.99 / 804.06-813.62 | 21.75 (2.7%) | 768.19-886.25 | -2.4% / -7.8% | -2.9% | 2.5M |
| BAC | 45.20 (10:05 iex) | +0.9% | 44.78 | 45.30 / 45.06-45.43 | 1.02 (2.3%) | 43.55-49.15 | -4.6% / -9.1% | -3.6% | 44.8M |
| XOM | 148.85 (10:05 iex) | +1.3% | 146.90 | 148.66 / 148.03-150.02 | 3.41 (2.3%) | 145.68-166.96 | -7.3% / -12.1% | -10.0% | 14.4M |
| CVX | 195.17 (10:04 iex) | +1.2% | 192.81 | 195.22 / 194.45-196.28 | 4.30 (2.2%) | 190.45-217.83 | -7.1% / -10.1% | -9.2% | 8.3M |
| LLY | 1,320.26 (10:05 iex) | -0.8% | 1,331.11 | 1,320.18 / 1,316.01-1,330.00 | 34.15 (2.6%) | 1,320.00-1,451.26 | -3.8% / -1.0% | -5.4% | 3.1M |
| UNH | 342.72 (10:05 iex) | +1.1% | 338.88 | 338.08 / 337.17-342.40 | 9.17 (2.7%) | 317.09-385.05 | -2.4% / -10.4% | -5.8% | 8.3M |
| JNJ | 250.16 (10:05 iex) | -1.3% | 253.50 | 252.52 / 250.31-252.69 | 5.94 (2.3%) | 251.34-279.88 | -4.8% / -4.9% | -4.9% | 8.5M |
| WMT | 118.98 (10:05 iex) | -0.4% | 119.43 | 118.36 / 118.28-119.06 | 2.52 (2.1%) | 119.00-132.93 | -5.6% / -2.9% | -5.2% | 24.2M |
| COST | 1,013.31 (10:04 iex) | -0.0% | 1,013.51 | 1,010.24 / 1,008.34-1,015.37 | 19.38 (1.9%) | 997.06-1,118.45 | -5.4% / -0.9% | -6.3% | 2.5M |
| HD | 324.87 (10:05 iex) | -1.1% | 328.54 | 324.93 / 323.23-327.76 | 7.20 (2.2%) | 325.59-363.36 | -5.2% / -1.1% | -6.3% | 4.8M |
| CAT | 564.57 (10:05 iex) | +3.7% | 544.63 | 558.55 / 558.00-564.56 | 20.29 (3.7%) | 508.11-604.67 | -1.9% / -13.0% | -5.3% | 3.5M |
| BA | 152.44 (10:05 iex) | +1.3% | 150.52 | 150.80 / 150.00-152.84 | 4.86 (3.2%) | 147.97-177.80 | -7.6% / -13.0% | -7.3% | 7.7M |
| DAL | 79.44 (10:05 iex) | +0.1% | 79.40 | 79.12 / 78.73-79.53 | 2.86 (3.6%) | 78.04-87.09 | -3.8% / -3.7% | -3.3% | 5.3M |
| UAL | 104.81 (10:04 iex) | +0.1% | 104.75 | 104.07 / 103.80-105.13 | 4.59 (4.4%) | 98.68-114.00 | -1.5% / -1.6% | -1.5% | 4.2M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| MRNA | 261.17 (10:05 iex) | +18.3% | 220.83 | 262.20 / 241.57-262.50 | 16.22 (7.3%) | 189.98-271.39 | -4.4% / -3.0% | -11.8% | 8.7M |
| ARM | 188.66 (10:05 iex) | +10.5% | 170.79 | 181.90 / 181.22-191.10 | 11.36 (6.6%) | 143.55-191.65 | +3.3% / -13.1% | +6.0% | 5.8M |
| HOOD | 70.41 (10:05 iex) | +9.0% | 64.60 | 67.44 / 67.02-70.39 | 3.87 (6.0%) | 61.26-75.87 | -5.8% / -21.8% | -13.1% | 19.7M |
| MSTR | 58.45 (10:04 iex) | +9.0% | 53.63 | 56.70 / 56.42-58.74 | 5.85 (10.9%) | 51.65-95.51 | -26.3% / -51.6% | -23.5% | 36.2M |
| STX | 616.39 (10:04 iex) | +8.6% | 567.56 | 605.50 / 604.37-623.05 | 39.88 (7.0%) | 432.04-614.00 | +7.9% / -3.5% | +5.5% | 4.0M |
| VRT | 194.34 (10:05 iex) | +7.3% | 181.13 | 190.75 / 190.23-194.41 | 11.57 (6.4%) | 160.03-211.97 | -0.7% / -10.0% | -2.1% | 6.1M |
| DELL | 346.17 (10:04 iex) | +7.3% | 322.70 | 337.40 / 336.50-348.10 | 24.23 (7.5%) | 265.00-387.49 | -0.7% / -18.2% | -8.8% | 10.3M |
| WDC | 372.81 (10:05 iex) | +7.2% | 347.80 | 366.64 / 366.27-376.00 | 22.88 (6.6%) | 244.64-348.88 | +14.1% / +6.0% | +10.4% | 6.7M |
| STLD | 200.64 (10:04 iex) | -4.1% | 209.19 | 208.30 / 198.00-208.62 | 7.77 (3.7%) | 203.66-233.54 | -4.0% / -9.3% | -7.1% | 1.1M |
| ACN | 214.03 (10:05 iex) | -3.1% | 220.90 | 227.11 / 212.01-227.11 | 11.12 (5.0%) | 213.08-265.05 | -6.3% / -7.5% | -9.4% | 5.1M |
| SPOT | 595.48 (10:04 iex) | -2.8% | 612.50 | 600.00 / 591.09-601.90 | 17.55 (2.9%) | 573.13-657.49 | -1.1% / +4.0% | -5.5% | 1.3M |
| DOCU | 78.87 (10:04 iex) | -2.5% | 80.90 | 80.00 / 78.43-81.25 | 4.61 (5.7%) | 74.15-93.34 | +0.3% / +1.9% | -4.1% | 3.2M |
| APP | 437.69 (10:05 iex) | -2.3% | 448.21 | 456.65 / 435.58-458.30 | 26.87 (6.0%) | 346.17-463.00 | +9.9% / +29.8% | +2.6% | 5.1M |
| CMCSA | 25.00 (10:04 iex) | -2.3% | 25.59 | 25.13 / 25.00-25.30 | 0.93 (3.6%) | 24.29-27.68 | -0.1% / +6.5% | -5.8% | 30.3M |
| CMG | 34.67 (10:05 iex) | -2.2% | 35.46 | 34.66 / 34.15-34.93 | 1.44 (4.0%) | 35.08-41.03 | -6.0% / +3.4% | -13.1% | 15.7M |
| ETSY | 72.74 (10:05 iex) | -2.0% | 74.21 | 74.27 / 72.51-74.27 | 3.71 (5.0%) | 71.01-86.92 | -5.8% / -10.9% | -8.1% | 2.9M |
