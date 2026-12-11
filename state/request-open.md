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

# Pre-market brief: Friday 2026-12-11, 09:05 ET (15:05 Stockholm, ET +6h)

**Summary:** one new trade. It is a long on ABNB as a buy stop at 192.40 at the half tier, on Friday's broker upgrades. The three open positions keep their brackets, and both resting entries stay.

## 1. Tape

- **Thursday was a heavy sell-off.** The S&P 500 fell 2.91% to 7,046.57 and the Nasdaq 100 fell 3.25%. Two things drove it: the quarter-point rate hike on Wednesday plus Warsh saying inflation is "too high", and worries about how AI spending gets financed. The VIX closed about 26.2, roughly +26% on the day.
- **Big banks are now in a bear market.** BAC is 31% off its high.
- **Futures are flat this morning.** At 08:14 ET S&P futures were unchanged, Nasdaq futures +0.24% and Dow futures −0.09%. Chips are bouncing a little (MU +2.9%, AVGO +1.4%).
- **Oil is the big move today.** Brent is about $85.6 (−5%), below $85 at one point for the first time since August. Two events on Dec 10 drove it:
  - The House passed its fourth Iran war-powers resolution, 213–208. Analysts call it mostly symbolic, and the Senate rejected the last one.
  - Israel's parliament approved Gadi Eisenkot's minority government 58–50, ending Netanyahu's time as prime minister.
- **Who moved on oil:** energy is down about 3–4% (XLE −3.0%, XOM and CVX −3.2%), while airlines (UAL +4.9%, AAL +4.9%, DAL +3.9%) and cruise lines (RCL +3.8%) are up.
- **Regime:** risk-off in a downtrend. SPY is 6.2% under its 50-day average and QQQ 8.4%.
- **Edge today:** neither side has one at the index level. The clean single-stock catalysts this morning are on the long side (broker upgrades). On the short side, energy has already gapped about 1.6 ATR, so a short there would be chasing.

## 2. Calendar

| Time ET | Stockholm | Event | Status | Touches |
|---|---|---|---|---|
| 02:00 | 08:00 | UK GDP for October | Released: 0.0% m/m vs +0.1% expected | Ambient |
| — | — | US economic data | **None scheduled today** (financecalendar.com). PPI is not today: BLS has it on Tue Dec 15, 08:30 ET (14:30 Stockholm) | All positions, Tuesday |
| Thu after close | — | COST FQ1 | Comparable sales +11.0% (+7.7% excluding gas and currency). EPS excluding one-offs $4.93, in line. Stock +0.3% pre-market | TGT read-across, muted |
| Thu after close | — | RH Q3 | Reuters: missed, stock −6.9% pre-market. I did not verify the release itself | None |
| Pre-market | — | Analyst moves | **JPMorgan** upgraded ABNB to Overweight (target $225, from $202). Per Investing.com, it also upgraded APP, RBLX and DUOL. **Jefferies** upgraded NET to Buy (target $500, from $315) | ABNB (new) |
| Pre-market | — | WSJ via Investing.com | Nvidia will keep ownership of AI systems it supplies to regional clouds. DELL is down about 5–7% | None |

I did not verify any Fed speakers for today.

## 3. Open positions and resting entries

- **AMGN, long, session 8 of 10.** Last 471.50, stop 468, target 507.
  - **Invalidation: no.** I found no failed Phase 3 or FDA setback, no broker downgrade dated after Dec 2, and nothing new from Wells Fargo.
  - **Hold, bracket unchanged.** It is close to the stop, but the stop exists for that.
- **DOCU, long, session 3.** Last 82.50, stop 81.80, target 97.40.
  - **Invalidation: no.** No guidance cut and no CEO or CFO departure. The only downgrade I found falls in the month to Dec 4, so it is before my cutoff.
  - **Hold.**
- **LYFT, short, session 4.** Last 14.90 (+5.5% on the position), stop 16.70, target 13.25.
  - **Invalidation: no.** I found no deal, no autonomous-vehicle partnership, no upgrade and no guidance raise.
  - **Hold.**
- **TGT short limit at 169.00: keep.** TGT is at 165.00. It has not gone above 171.77, the cancel condition, and I found no new Target news. The harness clears it before the weekend in any case.
- **SNPS long limit at 427.00: keep.** It is at 447.76, and nothing has changed in the thesis. It is cleared tonight as well.

## 4. New plays

| Field | Value |
|---|---|
| Ticker | ABNB |
| Direction | Long |
| Catalyst | Several upgrades on Fri Dec 11 before the open. **JPMorgan** (Anmuth): Overweight from Neutral, target $225 from $202. Confirmed by Seeking Alpha (07:02 ET), Investing.com (04:11), TipRanks/TheFly and Benzinga. **Piper Sandler**: Overweight, target $215 from $180. This one rests on a single source (Investing.com, 07:53) that I could not confirm elsewhere. **Bernstein** target $234, **Guggenheim** started at Buy with $205. A second tailwind: Brent is down 5%. |
| Thesis | ABNB has shown relative strength through the sell-off. Over 5 days it is +1.0% while SPY is −4.8%, and it is up 40% over six months. Its previous close was 5.4% above the 50-day average. The upgrades should push it through the 191.56 20-day high toward the 197.87 52-week high and above it. Drift after an upgrade from JPMorgan's lead internet analyst, in a stock already leading, is the edge. |
| Entry | **Buy stop at 192.40**, above the 191.56 20-day high and above every pre-market print I saw (189.95–191.80). |
| Stop | **184.90.** That is under the 185 round number and just above the 184.07 prior close, which means the upgrade gap has almost fully faded and the breakout has failed. Distance 7.50, or 1.34 ATR. |
| Target | **208.00**, which is +2.08R. It needs a new 52-week high above 197.87. The JPMorgan target is $225. |
| Risk tier | **0.5%.** Conviction is 3, and it is a long breakout bought in a tape with the VIX at 26 the day after a −3% session. |
| Time horizon | 3–10 sessions |
| Next earnings | Feb 16, 2027, from TradingView only, so provisional. Not an event trade. |
| Conviction | 3 |
| P(target before stop) | **0.35.** <br>• **Base rate:** 34%. <br>• **Up:** more than one upgrade, a verified dated catalyst, relative strength and an uptrend, and oil helping travel. <br>• **Down:** a market in a downtrend with high volatility; the 52-week high at 197.87 sits between entry and target; and my 35–40% bucket has realized only 29%. <br>• **Result:** 0.35. Value is 0.35 × 2.08 − 0.65 = **+0.08R**. |
| Invalidation | Any of these: JPMorgan withdraws or reverses the upgrade; Airbnb cuts its Q4 guidance or announces a regulatory action on its core market (for example New York or EU short-term-rental rules) after Dec 11; or any broker downgrades ABNB after Dec 11. |
| What I'd be wrong about | Upgrade gaps in a risk-off tape often fade by the close. A buy stop fills on strength and then sits through the reversal. The weekend is also inside the horizon. |

**Reasoning.** Of the morning's catalysts, this is the only one where the catalyst, the trend and relative strength all point the same way.
- NET and APP have similar upgrades, but they are high-beta AI-linked names in the middle of an AI-financing scare.
- Airlines have only the oil tailwind.

I chose a buy stop rather than a pullback limit because of the record: limits into weakness have filled at the worst moment (ROST, ANET). This way the order fills only if the stock confirms the breakout.

## 5. Both sides

- **Best long: ABNB**, taken as above. Buy stop 192.40, stop 184.90, target 208.00, P 0.35.
- **Best short: XLE, passed.** Limit 60.70, stop 62.10, target 57.90, P 0.30, value −0.10R.
  - **The catalyst is real and dated:** Eisenkot replacing Netanyahu, the House vote, and Brent's lowest level since August.
  - **Why I pass:** XLE has already gapped 1.6 ATR to sit on its 59.55 20-day low. The House resolution is largely symbolic, and analysts note Hormuz shipments are not back to normal. A weekend Iran headline could put the risk premium straight back.
  - **I'd act if** XLE bounces back above 61.50 with Brent still under $87, which would give a better entry against a defined high.

I also looked at JPM, DELL and MSFT as shorts.
- **JPM** is below its 20-day low, but I found no dated catalyst after a −3% day that put banks in a bear market.
- **DELL** has a 10% ATR, which leaves the reward under 1.5R.
- **MSFT** is breaking its 20-day low, but I found no dated catalyst.

## 6. Passing on

- **XLE short:** see section 5.
- **NET long, Jefferies upgrade:** limit 336, stop 309, target 389 (the 20-day high), which is 1.96R. P 0.31, value −0.08R.
  - It is an AI-adjacent name with a 7.7% ATR, in an AI sell-off.
  - Earnings are about Feb 4, 2027 (Earnings Whispers estimate).
- **UAL long, oil:** limit 105, stop 100.40, target 114.80, which is 2.1R. P 0.31, value −0.03R.
  - It depends only on oil, which can reverse on one headline.
  - Airlines are high beta in a risk-off tape.
- **DELL short, Nvidia's change to how it sells AI systems:** limit 318, stop 352, target 268, which is 1.47R. P 0.30. The geometry is poor because of the 33-point ATR.
- **JPM short below the 20-day low:** sell stop 300.80, stop 309.50, target 282, which is 2.16R. P 0.29. There is no fresh catalyst, and it is extended after Thursday.
- **APP long, JPM upgrade:** buy stop 462, stop 430, target 526, which is 2.0R. P 0.30.
  - The upgrade is single-sourced: it appears only in Investing.com's list of JPMorgan picks.
  - The stock is already 32% above its 50-day average.
- **AVGO, no levels.** The condition from yesterday's review was not met. It closed at 322.66, under the 323.92 opening level and nowhere near 336.
- **RH and GME, no levels.** For RH I did not verify the release or the volume floor. GME is not on the data table, and its −13.8% on a dilution plan carries meme-stock gap risk.

## 7. For the post-open review

- **If ABNB opened above 192.40** and the buy stop was refused:
  - With SPY above 700, re-enter with a limit at 191.60 (a retest of the 20-day high), stop 184.90, target 208.
  - With SPY below 700, pass.
- **If ABNB trades under 186 by 10:05 before the stop has triggered**, the upgrade gap has faded: cancel the buy stop.
- **TGT:** cancel if it is above 171.77. Otherwise leave it, and it is cleared tonight.
- **XLE:** if it is back above 61.50 by 10:05 with USO under 132, the review may consider a short there at 0.5 (stop 62.90, target 58.90). Otherwise do nothing.

## 8. Book state

- **Exposure if everything fills:** gross about 71% (cap 150%), net about +25% (cap ±100%). No sector is above 15%.
- **Risk and slots:** risk at stake 2.98% (cap 4%), 6 of 8 slots used.

```json
{
  "date": "2026-12-11",
  "no_trade": false,
  "session_note": "Risk-off downtrend (VIX ~26 after Thursday's -2.9% S&P) with flat futures and oil -5% on Eisenkot replacing Netanyahu and the House Iran vote. One half-size long, an ABNB buy stop on several broker upgrades and relative strength. Energy shorts passed because they are already 1.6 ATR down into a weekend headline risk.",
  "plays": [
    {
      "ticker": "ABNB",
      "direction": "long",
      "entry_type": "stop",
      "entry": 192.40,
      "stop": 184.90,
      "targets": [208.00],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.35,
      "earnings_date": "2027-02-16",
      "event_trade": false,
      "catalyst": "Dec 11 pre-market: JPMorgan (Anmuth) upgraded ABNB to Overweight with target $225 from $202 (Seeking Alpha 07:02 ET, Investing.com, TipRanks). Piper Sandler upgraded to Overweight with $215 (Investing.com only). Bernstein target $234, Guggenheim initiated at Buy $205. Brent -5% helps travel.",
      "thesis": "ABNB has led through the sell-off (+1.0% over 5 days vs SPY -4.8%, +40% over 6 months). The upgrades should carry it through the 191.56 20-day high and the 197.87 52-week high. A buy stop makes the fill depend on the breakout confirming.",
      "invalidation": "JPMorgan withdraws or reverses the upgrade; Airbnb cuts Q4 guidance or announces a regulatory action on its core market after Dec 11; or any broker downgrades ABNB after Dec 11.",
      "bear_case": "Upgrade gaps in a risk-off, high-VIX tape often fade by the close, a buy stop fills on strength just before a reversal, and the weekend is inside the horizon."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "XLE",
      "direction": "short",
      "entry_type": "limit",
      "entry": 60.70,
      "stop": 62.10,
      "targets": [57.90],
      "p_target_first": 0.30,
      "reason": "Real dated catalyst (Eisenkot replacing Netanyahu and the House war-powers vote, both Dec 10; Brent below $85) but already gapped 1.6 ATR onto the 59.55 20-day low. The House vote is symbolic, Hormuz is not back to normal, and there is weekend headline risk. Value about -0.10R."
    },
    {
      "ticker": "NET",
      "direction": "long",
      "entry_type": "limit",
      "entry": 336.00,
      "stop": 309.00,
      "targets": [389.00],
      "p_target_first": 0.31,
      "reason": "Jefferies upgrade to Buy with $500 target (Dec 11), but a 7.7% ATR AI-adjacent name in an AI-financing sell-off, and the 20-day high caps the target at about 2R. Value about -0.08R."
    },
    {
      "ticker": "UAL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 105.00,
      "stop": 100.40,
      "targets": [114.80],
      "p_target_first": 0.31,
      "reason": "Oil -5% helps airline costs, but the trade depends on oil alone, which can reverse on one geopolitical headline, and airlines are high beta in a risk-off tape. Value about -0.03R."
    },
    {
      "ticker": "DELL",
      "direction": "short",
      "entry_type": "limit",
      "entry": 318.00,
      "stop": 352.00,
      "targets": [268.00],
      "p_target_first": 0.30,
      "reason": "WSJ report (Dec 11) that Nvidia will keep ownership of AI systems it supplies to regional clouds, but the 10% ATR forces a wide stop and the 20-day low caps the reward at 1.47R."
    },
    {
      "ticker": "JPM",
      "direction": "short",
      "entry_type": "stop",
      "entry": 300.80,
      "stop": 309.50,
      "targets": [282.00],
      "p_target_first": 0.29,
      "reason": "Breaking its 20-day low with banks in a bear market after the rate hike, but no fresh dated catalyst and it is extended after Thursday's -3%."
    },
    {
      "ticker": "APP",
      "direction": "long",
      "entry_type": "stop",
      "entry": 462.00,
      "stop": 430.00,
      "targets": [526.00],
      "p_target_first": 0.30,
      "reason": "The JPM upgrade appears only in Investing.com's list of JPMorgan picks (single source), and the stock is already 32% above its 50-day average with high beta in a risk-off tape."
    }
  ]
}
```

Sources:
- [Investing.com/Reuters: US stock futures inch lower after AI, rate-hike bets drive sell-off (Dec 11)](https://www.investing.com/news/economy-news/us-stock-futures-inch-lower-after-ai-ratehike-bets-drive-selloff-5081520)
- [Investing.com: Airline stocks rise as oil prices slide on easing Middle East tensions](https://www.investing.com/news/stock-market-news/airline-stocks-rise-as-oil-prices-slide-on-easing-middle-east-tensions-5081849)
- [Bloomberg: Energy stocks slide, airlines rally as growth concerns hit oil](https://bloomberg.com/news/articles/2026-12-11/energy-stocks-slide-airlines-rally-as-growth-concerns-hit-oil)
- [Tradingpedia: Crude drops as shifting Iran war risks hit premium (Dec 11)](https://www.tradingpedia.com/2026/12/11/crude-drops-as-shifting-iran-war-risks-hit-premium/)
- [The Private Banker: Brent below $85 for the first time since August](https://leprivatebanker.com/2026/12/11/brent-falls-below-85-for-the-first-time-since-august-as-iran-de-escalation-bets-and-a-tech-rout-hit-oil/)
- [CBS News: House passes Iran war powers resolution](https://www.cbsnews.com/news/house-war-powers-iran-resolution-vote/)
- [Nacionale: Does the House vote end the Iran war?](https://www.nacionale.com/en/articles/does-house-vote-end-iran-war-war-powers-resolution-213-208-what-happens-next-senate)
- [Times of Israel: Eisenkot sworn in as prime minister](https://www.timesofisrael.com/gadi-eisenkot-sworn-in-as-israels-15th-prime-minister-ending-netanyahu-era)
- [NBC News: Eisenkot wins Knesset vote](https://www.nbcnews.com/world/middle-east/gadi-eisenkot-key-vote-israels-new-leader-netanyahu-rcna612331)
- [Portfolio Terminal: Stock market close Dec 10, 2026](https://portfolio-terminal.com/markets/stock-market-close/december-10-2026)
- [Portfolio Terminal: VIX close Dec 10](https://portfolio-terminal.com/markets/vix)
- [Stockcircle: Big bank stocks fall into a bear market](https://stockcircle.com/feed/america-s-big-bank-stocks-just-fell-into-a-bear-market-as-the-dow-dropped-1-587-47e490c7)
- [FinanceCalendar: economic indicators Dec 11, 2026](https://www.financecalendar.com/events/category/economic-indicators/day/2026-12-11/)
- [FedRateCalc: next PPI report Dec 15, 2026](https://fedratecalc.com/ppi-release-date/)
- [BLS: Producer Price Index](https://www.bls.gov/ppi/)
- [Costco Q1 FY2027 results (investor relations)](https://investor.costco.com/news/news-details/2026/Costco-Wholesale-Corporation-Reports-First-Quarter-Fiscal-Year-2027-Operating-Results/default.aspx)
- [StockAnalysis: Costco Q1 comparable sales +11%, EPS](https://stockanalysis.com/news/costco-q1-fy2027-earnings/)
- [Yahoo/Investing.com: Dell falls as Nvidia changes AI server sales model](https://finance.yahoo.com/technology/ai/articles/dell-falls-nvidia-changes-ai-132252952.html)
- [Benzinga: Why is Dell stock falling Friday](https://www.benzinga.com/trading-ideas/movers/26/12/64066434/why-is-dell-technologies-stock-falling-friday)
- [Seeking Alpha: Airbnb rallies after JPMorgan turns bullish](https://seekingalpha.com/news/4681566-airbnb-rallies-after-jpmorgan-turns-bullish-on-the-2027-setup)
- [Investing.com: Airbnb upgraded by JPMorgan](https://www.investing.com/news/analyst-ratings/airbnb-stock-rating-upgraded-by-jpmorgan-on-ai-growth-2027-outlook-93CH-5081374)
- [Investing.com: Why is Airbnb stock rallying today](https://www.investing.com/news/stock-market-news/why-is-airbnb-stock-rallying-today-93CH-5081941)
- [TipRanks/TheFly: Airbnb upgraded to Overweight at JPMorgan](https://www.tipranks.com/news/the-fly/airbnb-upgraded-to-overweight-from-neutral-at-jpmorgan-thefly-news)
- [Investing.com: JPMorgan's top internet picks for 2027](https://www.investing.com/news/stock-market-news/these-are-jpmorgans-top-internet-picks-for-2027-5081839)
- [TradingView: ABNB (next earnings Feb 16, 2027)](https://www.tradingview.com/symbols/NASDAQ-ABNB/)
- [Investing.com: Jefferies upgrades Cloudflare to Buy, $500 target](https://www.investing.com/news/analyst-ratings/jefferies-upgrades-cloudflare-stock-rating-to-buy-lifts-price-target-to-500-93CH-5081133)
- [Earnings Whispers: NET](https://www.earningswhispers.com/stocks/NET)
- [AAII: Why DocuSign stock is down (Dec 5)](https://www.aaii.com/investingideas/article/570121-why-docusign-inc8217s-docu-stock-is-down-564)
- [TradingKey: JPM down 3.04% on Dec 10](https://www.tradingkey.com/news/market-movers/262344652-market-movers-jpm-20261210)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Friday 2026-12-11. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,751.79**
- Cash: $94,978.82
- Session P&L so far: +0.15% (new entries are blocked at -3.0%)
- Gross exposure: $65,256 (63% of equity, cap 150%)
- Net exposure: $+17,603 (+17%, cap +/-100%)
- Risk at stake (entry to stop): $2,583 (2.49% of equity, cap 4.0%) — 1.51% left for new plays
- Slots: 2 open + 3 resting entries of 8 — you may add at most 3 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 473.66 | -300 (-1.7%) | +16% | 468.00 | 507.00 |
| LYFT | short | 559 | 15.76 | 14.81 | +530 (+6.0%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 8 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **LYFT**, opened 2026-12-08 (session 4 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| ABNB | long | 69 | 192.40 | stop | 184.90 | 208.00 | 2026-12-11 |
| TGT | short | 92 | 169.00 | limit | 174.60 | 157.80 | 2026-12-10 |
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

56 closed trades: 18W / 38L, total +2.58R, net $+3,539 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 56 | 20 | 32 | +0.05R |
| The same trades, bracket left alone | 56 | | | +0.06R |
| Ideas you passed on, or the caps dropped | 189 | 54 | 115 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 81 | 32% |
| 35%-40% | 104 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 221 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.223.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AMGN | 473.97 (10:02 iex) | +0.5% | 471.67 | 473.25 / 470.88-474.59 | 12.74 (2.7%) | 432.75-488.53 | +1.3% / +5.3% | -1.2% | 2.7M |
| LYFT | 14.79 (10:05 iex) | -2.8% | 15.22 | 14.96 / 14.63-15.15 | 0.86 (5.6%) | 14.96-18.25 | -8.9% / -8.7% | -10.6% | 11.1M |
| ABNB | 188.84 (10:03 iex) | +2.6% | 184.07 | 189.11 / 186.61-189.89 | 5.61 (3.0%) | 166.00-191.56 | +2.0% / +5.4% | +1.0% | 4.7M |
| TGT | 166.60 (10:04 iex) | +1.0% | 164.99 | 165.33 / 164.55-167.18 | 5.30 (3.2%) | 156.14-180.86 | -2.7% / +2.9% | -6.2% | 4.7M |
| SNPS | 435.49 (10:05 iex) | -1.6% | 442.37 | 439.71 / 430.70-442.71 | 22.26 (5.0%) | 388.69-469.07 | +3.3% / -2.5% | +3.9% | 1.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 703.24 (10:05 iex) | -0.0% | 703.50 | 702.88 / 701.87-706.20 | 14.84 (2.1%) | 686.75-763.04 | -3.4% / -6.2% | -4.8% | 59.1M |
| QQQ | 634.25 (10:05 iex) | +0.3% | 632.60 | 633.65 / 631.78-636.58 | 20.03 (3.2%) | 606.23-694.56 | -3.2% / -8.4% | -5.9% | 55.1M |
| IWM | 263.15 (10:05 iex) | -0.4% | 264.13 | 263.87 / 262.35-264.65 | 5.41 (2.0%) | 256.32-282.20 | -2.6% / -4.1% | -4.5% | 25.8M |
| DIA | 491.93 (10:04 iex) | +0.1% | 491.58 | 490.77 / 490.70-492.95 | 8.66 (1.8%) | 479.40-526.46 | -2.7% / -4.2% | -3.9% | 3.2M |
| TLT | 82.04 (10:05 iex) | +0.6% | 81.55 | 81.87 / 81.72-82.02 | 0.83 (1.0%) | 78.80-82.48 | +1.4% / +2.1% | +2.1% | 38.7M |
| GLD | 338.39 (10:05 iex) | +0.1% | 338.14 | 341.40 / 337.49-341.62 | 9.04 (2.7%) | 313.96-357.76 | -0.6% / -6.3% | -1.4% | 11.6M |
| USO | 127.19 (10:04 iex) | -6.7% | 136.33 | 129.39 / 127.11-129.39 | 4.14 (3.0%) | 132.28-147.02 | -2.0% / -8.1% | -2.7% | 3.0M |
| SMH | 417.06 (10:05 iex) | +0.9% | 413.49 | 416.95 / 413.12-420.07 | 28.31 (6.8%) | 393.88-509.80 | -7.5% / -19.0% | -11.9% | 11.2M |
| XLK | 154.28 (10:05 iex) | +0.1% | 154.20 | 154.22 / 153.46-155.12 | 6.53 (4.2%) | 148.09-175.46 | -4.6% / -12.5% | -7.7% | 15.3M |
| XLF | 54.54 (10:05 iex) | -0.2% | 54.67 | 54.39 / 54.36-54.72 | 1.00 (1.8%) | 54.42-59.08 | -3.4% / -2.7% | -3.4% | 40.3M |
| XLE | 58.98 (10:05 iex) | -4.6% | 61.79 | 59.64 / 58.86-59.75 | 1.14 (1.8%) | 59.55-64.97 | -0.8% / -4.1% | -1.7% | 28.3M |
| XLV | 180.03 (10:05 iex) | +0.2% | 179.64 | 179.80 / 179.41-180.42 | 3.30 (1.8%) | 176.71-191.33 | -2.0% / -0.3% | -1.6% | 12.1M |
| XLI | 163.54 (10:05 iex) | +0.7% | 162.46 | 162.95 / 162.82-163.78 | 3.75 (2.3%) | 155.70-173.03 | -2.1% / -2.9% | -5.7% | 9.1M |
| XLY | 115.74 (10:05 iex) | +1.2% | 114.36 | 115.07 / 114.95-116.17 | 2.58 (2.3%) | 112.03-122.22 | -3.3% / -1.6% | -5.3% | 8.4M |
| XLP | 90.27 (10:05 iex) | +0.4% | 89.91 | 90.10 / 90.05-90.73 | 1.43 (1.6%) | 89.28-93.75 | -1.7% / +1.3% | -2.0% | 19.6M |
| XLU | 42.66 (10:04 iex) | -0.5% | 42.88 | 43.13 / 42.66-43.20 | 0.59 (1.4%) | 42.63-44.91 | -1.9% / +0.1% | -4.0% | 22.0M |
| XLB | 50.12 (10:05 iex) | +0.7% | 49.75 | 49.97 / 49.97-50.40 | 1.13 (2.3%) | 48.21-53.20 | -2.7% / -2.7% | -4.7% | 12.3M |
| XLRE | 43.66 (10:05 iex) | +0.7% | 43.37 | 43.50 / 43.47-43.77 | 0.64 (1.5%) | 42.40-44.78 | -0.9% / +0.9% | -1.2% | 7.3M |
| XLC | 110.04 (10:05 iex) | +0.5% | 109.53 | 110.20 / 109.55-110.56 | 2.72 (2.5%) | 99.75-112.22 | +2.0% / +1.9% | +0.8% | 6.5M |
| KRE | 62.85 (10:05 iex) | -1.4% | 63.75 | 63.35 / 62.60-63.53 | 1.45 (2.3%) | 63.66-73.11 | -7.4% / -9.3% | -4.9% | 20.6M |
| XHB | 101.96 (10:05 iex) | +2.2% | 99.78 | 100.68 / 100.68-102.19 | 2.58 (2.6%) | 96.34-104.66 | -1.6% / +0.1% | -3.2% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 340.09 (10:05 iex) | -0.4% | 341.43 | 341.42 / 339.90-342.35 | 7.73 (2.3%) | 340.56-360.83 | -2.8% / -1.2% | -1.6% | 41.7M |
| MSFT | 438.33 (10:05 iex) | -0.7% | 441.60 | 436.99 / 435.70-440.71 | 16.73 (3.8%) | 440.65-528.64 | -9.1% / -13.7% | -5.5% | 27.2M |
| NVDA | 125.09 (10:05 iex) | -0.4% | 125.57 | 125.34 / 123.88-126.48 | 12.43 (9.9%) | 124.30-171.23 | -14.9% / -32.7% | -16.6% | 366.7M |
| AMZN | 251.65 (10:05 iex) | +0.7% | 249.89 | 251.19 / 250.65-253.94 | 9.14 (3.7%) | 235.96-274.00 | -2.9% / -2.5% | -3.4% | 42.8M |
| GOOGL | 264.53 (10:05 iex) | -2.7% | 271.98 | 266.22 / 262.13-269.40 | 11.02 (4.1%) | 262.53-304.73 | -4.2% / -11.2% | -6.7% | 37.2M |
| META | 669.58 (10:05 iex) | +3.1% | 649.34 | 668.05 / 660.53-677.44 | 27.13 (4.2%) | 558.68-673.42 | +3.9% / -0.9% | +3.5% | 14.7M |
| TSLA | 346.97 (10:04 iex) | -0.3% | 347.87 | 346.00 / 345.33-352.95 | 22.42 (6.4%) | 344.33-430.50 | -10.0% / -9.0% | -18.1% | 35.3M |
| AVGO | 334.31 (10:05 iex) | +3.6% | 322.66 | 329.77 / 329.50-338.00 | 19.35 (6.0%) | 278.00-369.82 | -1.5% / -3.5% | -6.2% | 31.6M |
| AMD | 409.00 (10:04 iex) | +0.4% | 407.45 | 408.31 / 402.69-414.32 | 37.50 (9.2%) | 370.40-594.00 | -11.9% / -21.0% | -16.9% | 38.3M |
| ORCL | 97.56 (10:05 iex) | +0.8% | 96.76 | 96.01 / 95.35-98.44 | 7.01 (7.2%) | 92.27-129.06 | -10.7% / -20.8% | -10.1% | 30.2M |
| NFLX | 59.97 (10:05 iex) | -0.0% | 59.99 | 59.38 / 58.81-60.34 | 1.92 (3.2%) | 56.56-64.30 | +0.3% / -6.1% | +0.4% | 37.1M |
| CRM | 166.85 (10:05 iex) | -1.5% | 169.42 | 167.03 / 165.71-167.69 | 8.79 (5.2%) | 166.85-220.00 | -11.4% / -21.6% | -7.4% | 9.0M |
| JPM | 303.65 (10:05 iex) | +0.2% | 303.18 | 301.35 / 301.00-304.06 | 7.66 (2.5%) | 303.02-347.20 | -5.8% / -8.3% | -5.5% | 7.1M |
| GS | 793.94 (10:04 iex) | +0.4% | 790.64 | 788.00 / 785.79-794.62 | 28.15 (3.6%) | 768.19-925.52 | -5.3% / -8.9% | -6.2% | 2.5M |
| BAC | 45.43 (10:05 iex) | +0.2% | 45.32 | 45.08 / 45.03-45.49 | 1.13 (2.5%) | 45.25-50.71 | -5.6% / -9.3% | -3.9% | 38.4M |
| XOM | 153.00 (10:05 iex) | -5.0% | 161.01 | 154.57 / 152.69-154.75 | 2.92 (1.8%) | 156.67-170.63 | -0.8% / -4.3% | -0.2% | 13.5M |
| CVX | 199.32 (10:05 iex) | -5.1% | 210.08 | 201.33 / 199.06-202.16 | 3.82 (1.8%) | 205.34-218.22 | -0.8% / -2.4% | -1.1% | 7.9M |
| LLY | 1,376.59 (10:05 iex) | +0.5% | 1,369.98 | 1,368.00 / 1,361.00-1,379.39 | 38.02 (2.8%) | 1,341.46-1,475.25 | -2.1% / +3.2% | -1.5% | 3.0M |
| UNH | 342.47 (10:05 iex) | -1.0% | 346.02 | 345.50 / 342.84-346.25 | 11.26 (3.3%) | 317.09-412.53 | -3.7% / -9.1% | -4.1% | 8.0M |
| JNJ | 259.13 (10:05 iex) | +0.8% | 257.19 | 257.58 / 257.04-259.59 | 6.05 (2.4%) | 256.70-288.81 | -5.1% / -3.4% | -2.7% | 8.3M |
| WMT | 125.69 (10:05 iex) | +1.1% | 124.37 | 124.91 / 124.34-126.52 | 2.77 (2.2%) | 123.03-132.93 | -2.6% / +2.2% | -1.1% | 23.6M |
| COST | 1,055.98 (10:04 iex) | -1.0% | 1,066.32 | 1,070.55 / 1,053.19-1,072.98 | 18.64 (1.7%) | 1,053.55-1,118.45 | -1.4% / +5.3% | -2.6% | 2.5M |
| HD | 348.25 (10:05 iex) | +0.9% | 345.15 | 347.86 / 346.32-350.08 | 8.20 (2.4%) | 328.15-363.36 | -0.9% / +5.3% | -2.7% | 5.0M |
| CAT | 530.39 (10:05 iex) | +0.0% | 530.20 | 533.05 / 528.40-536.94 | 24.99 (4.7%) | 508.11-613.57 | -6.2% / -18.6% | -11.1% | 3.4M |
| BA | 160.63 (10:05 iex) | +1.6% | 158.04 | 159.18 / 158.81-160.79 | 5.37 (3.4%) | 155.56-177.80 | -4.8% / -10.2% | -8.9% | 6.6M |
| DAL | 84.39 (10:04 iex) | +5.3% | 80.16 | 83.50 / 83.06-84.83 | 2.94 (3.7%) | 78.04-91.04 | -3.9% / -2.9% | -4.6% | 4.9M |
| UAL | 109.88 (10:05 iex) | +7.6% | 102.15 | 107.88 / 106.97-110.19 | 4.71 (4.6%) | 98.68-117.30 | -4.1% / -4.2% | -6.2% | 4.4M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| LUV | 43.92 (10:05 iex) | +7.3% | 40.94 | 42.89 / 42.65-44.17 | 1.72 (4.2%) | 40.61-47.70 | -10.0% / -6.3% | -13.1% | 4.6M |
| AAL | 12.68 (10:05 iex) | +7.2% | 11.82 | 12.45 / 12.26-12.69 | 0.56 (4.7%) | 11.22-13.96 | -5.8% / -6.7% | -5.8% | 61.4M |
| BIDU | 65.45 (10:04 iex) | +6.3% | 61.57 | 64.22 / 63.90-65.91 | 2.52 (4.1%) | 60.12-78.70 | -7.4% / -18.2% | -6.1% | 3.0M |
| RIVN | 11.54 (10:05 iex) | +4.8% | 11.01 | 11.03 / 11.03-11.57 | 0.68 (6.2%) | 10.28-13.33 | -6.6% / -12.7% | -9.8% | 30.6M |
| CVNA | 77.64 (10:04 iex) | +4.5% | 74.27 | 76.09 / 76.08-77.70 | 3.66 (4.9%) | 62.81-79.00 | +4.4% / +10.5% | +4.5% | 7.9M |
| LULU | 98.22 (10:04 iex) | +4.3% | 94.18 | 95.12 / 94.78-98.30 | 4.72 (5.0%) | 91.44-112.81 | -8.8% / -7.8% | -8.7% | 3.8M |
| SHOP | 152.36 (10:05 iex) | +4.2% | 146.20 | 146.74 / 146.55-152.74 | 8.72 (6.0%) | 122.83-157.27 | +3.6% / -5.1% | +3.7% | 7.7M |
| RBLX | 72.47 (10:04 iex) | +4.0% | 69.66 | 72.23 / 71.01-73.61 | 3.74 (5.4%) | 43.43-71.84 | +25.3% / +34.6% | +22.0% | 10.5M |
| DELL | 305.28 (10:05 iex) | -7.5% | 329.99 | 302.49 / 295.01-311.66 | 33.17 (10.1%) | 265.00-387.49 | -0.6% / -20.4% | -12.3% | 10.2M |
| HAL | 28.48 (10:05 iex) | -5.8% | 30.23 | 29.03 / 28.44-29.13 | 0.96 (3.2%) | 30.04-33.62 | -4.6% / -7.2% | -4.2% | 8.9M |
| MSTR | 60.75 (10:04 iex) | -5.6% | 64.33 | 63.88 / 60.50-64.00 | 7.72 (12.0%) | 60.95-119.65 | -22.1% / -46.0% | -9.3% | 34.0M |
| EOG | 139.92 (10:04 iex) | -5.4% | 147.93 | 140.74 / 138.91-141.12 | 3.36 (2.3%) | 144.83-158.40 | -1.9% / -2.7% | -1.2% | 3.6M |
| PSX | 233.15 (10:04 iex) | -5.2% | 246.03 | 237.85 / 233.15-239.40 | 6.74 (2.7%) | 230.84-265.16 | -0.9% / -6.6% | -2.1% | 3.2M |
| OXY | 49.95 (10:05 iex) | -5.0% | 52.58 | 50.58 / 49.90-50.58 | 1.21 (2.3%) | 52.28-58.73 | -3.9% / -9.2% | -3.9% | 9.3M |
| COP | 128.59 (10:04 iex) | -4.9% | 135.20 | 129.04 / 127.51-129.94 | 3.12 (2.3%) | 131.76-143.55 | -1.4% / -2.4% | -1.7% | 6.3M |
| VLO | 328.44 (10:04 iex) | -4.8% | 345.05 | 335.00 / 328.20-336.52 | 11.05 (3.2%) | 314.01-379.28 | -0.7% / -9.9% | -3.3% | 2.5M |
