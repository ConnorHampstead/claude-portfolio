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

# Pre-market brief: Tuesday 2026-12-01, 09:05 ET (15:05 Stockholm)

No new trades today. The SPY long keeps its original bracket because neither invalidation has happened. Every candidate I checked was already about 1 ATR into its move, rested on a thin source, sat next to an earnings report tonight, or came out at zero or below on my own numbers.

## 1. Tape

- **Futures are modestly higher.** At about 08:45–09:04 ET, S&P futures were +0.5%, Nasdaq-100 +0.6–0.9% and Dow +0.1% (CNBC, FXEmpire, Newsquawk).
- **November was a losing month.** The S&P fell 3.1%, its third straight monthly loss, and the Nasdaq fell 3.8%.
- **Monday was the bounce.** The S&P rose 0.65%. VIX closed at 21.96 (one source says 21.68), down from 35.89 at the Nov 20 peak.
- **Rates are the counterweight.** The 10-year is up about 8bp to 5.008%, back above 5% for the first time since Nov 20 (CNBC, about 08:04 ET). TLT is −1.0%. A 25bp Fed hike on Dec 9 is fully priced, with about a 5% chance of 50bp. The dollar is near its highest level since March 2025.
- **Oil is firm.** Brent is $92.1 (+1.9%) on Saudi–Houthi hostilities and Hormuz threats.
- **Inside the market:**
  - AI and semis lead. NVDA is +4.2% on a Semafor report about a possible government stake, plus product news. SMH is +2.4%.
  - Crypto beta is bid. Bitcoin is about $61.2k (+3%), MSTR +7.2% and COIN +7.4%.
  - Cybersecurity is soft. RBRK is about −17% to −20% on its guide. PANW, ZS and NET are about −3%.
  - Staples keep lagging. XLP is −0.5% and WMT −0.8%.

**Regime:** a bear-market rally inside a hawkish, rising-yield backdrop, rotating rather than trending. **Edge:** a slight long tilt in beta near-term, since VIX is falling and breadth was positive yesterday. A 10-year above 5% before ISM caps it. I already hold that view through SPY, so I don't need to add it again.

## 2. Calendar

Stockholm is ET+6 today, per the book state.

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 05:00 (released) | 11:00 | Euro-zone flash HICP, Nov | **3.7%** vs 3.9% poll (prior 4.0%). An ECB hike is still nearly fully priced, and European stocks opened +0.6% | SPY (indirect) |
| Mon evening (released) | — | China official manufacturing PMI | **49.4** (contraction). The RatingDog PMI was 51.6 against 52.0 | none |
| 09:45 | 15:45 | S&P Global US Manufacturing PMI (final) | Consensus 54.5, prior 54.9 | SPY |
| 10:00 | 16:00 | **ISM Manufacturing, Nov** | Consensus 55.0–55.2 (prior 55.5). Prices paid 71.0 (prior 75.2), new orders 54.9, employment 52.3 | SPY, TLT idea |
| 10:00 | 16:00 | JOLTS, Oct | Consensus 7.46–7.49M (prior 7.52M) | SPY |
| 10:00 | 16:00 | Construction spending | Prior −1.9% m/m | — |
| Time not verified | — | Fed Vice Chair Bowman at House Financial Services (supervision; text already out). Jensen Huang's closed-door House interview | — | NVDA (not traded) |
| 16:30 | 22:30 | API crude inventories | — | — |
| After close | After 22:00 | **CRWD** earnings (company-confirmed; call at 17:00 ET / 23:00 Stockholm). MRVL, OKTA and NTAP per Newsquawk, not separately confirmed | Cyber group (not traded) |
| Wed–Fri | | Dec 2: Nvidia's general counsel testifies. Dec 3: public Senate hearing on Nvidia. **Dec 4: November payrolls.** Dec 8–9: FOMC (25bp hike priced) | SPY |

## 3. Open positions and resting entries

**SPY long, 17 @ 721.96 (last 736.30), session 3 of 10. Hold, bracket unchanged (692 / 760).**
- **Invalidation 1, a daily VIX close above 32: not met.** Monday's VIX close was 21.96 (21.68 in one source).
- **Invalidation 2, FedWatch above 50% for a 50bp December hike: not met.** About 5% for 50bp per CME FedWatch, as cited by CNBC this morning.
- **Binary event:** none (it's an ETF). It is not in its tenth session.
- **Live orders:** both legs are live, so no repair is needed.

**Resting entries:** none.

## 4. New plays

None. No candidate cleared all three bars together: a catalyst verified at its source, conviction of 3 or more, and a positive value at a probability anchored on my 37% base rate.

## 5. Both sides

**Best long: MSTR, after its MSCI exit.**
- **Catalyst:** MSCI dropped Strategy at Monday's close, so the forced index selling is finished. Strategy had once estimated about $2.8B of shares could be forced onto the market. Source: Bitcoin Magazine, Dec 1. Bitcoin is about $61.2k at 07:15 ET.
- **Price:** 85.30 pre-market (+7.2%, about 0.7 ATR on an ATR of 7.99).
- **Levels I'd use:** a limit at 81.00 (toward Monday's 79.55 close), stop 69.90 (below the 20-day low of 70.37), target 105 (about the 20-day average of 105.9). That is 2.16R.
- **P(target first): 0.30.** I started from the 37% base rate and moved down for three reasons:
  - A fill at 81 means the gap is being sold.
  - Spot bitcoin ETFs have nine straight days of outflows and a record $6.2B out in November.
  - Strategy keeps selling MSTR shares to fund bitcoin buys.
- **Value:** 0.30 × 2.16 − 0.70 ≈ −0.05R. Conviction 2. **Passed.**
- **Next earnings:** about 2027-02-04. That is a projection, not confirmed by the company.

**Best short: AMZN, on the $13B convertible note.**
- **Catalyst, verified at the source:** Amazon's own press release (Dec 1) proposes $13B of convertible senior notes due January 2030, plus a $2B option, with capped calls. The hedge selling and the "AI capex is draining cash" story put pressure on the stock.
- **Price:** 254.31 pre-market (−1.7%).
- **Levels:** market 254.31, stop 266.00 (above the 258.74 prior close, about 1.15 ATR), target 236.50 (the 20-day low is 235.96). That is 1.52R.
- **P(target first): 0.33.** I moved below the base rate because:
  - The release itself says the capped-call counterparties expect to buy stock around pricing, which offsets the arbitrage hedge selling.
  - Announcement-day drops on large convertibles tend to partly reverse rather than drift.
- **Value:** 0.33 × 1.52 − 0.67 ≈ −0.17R. **Passed.**
- **Next earnings:** I couldn't verify the date. It is normally late January or early February, outside the 10-session window.

On the short side I also looked at the cyber group, TLT and staples. See section 6.

## 6. Passing on

- **MSTR long and AMZN short:** as in section 5. Both have levels in `passed`.
- **ZS short (it had run +33.7% over five sessions): no levels.** The run is CrowdStrike's agreed acquisition of Zscaler, announced in ZS's Nov 23 GlobeNewswire release. ZS now trades on the deal spread, and its Dec 2 call was cancelled. It is not a directional short.
- **PANW, NET and the cyber group short: no levels.**
  - The "maxed out on capacity" remark is attributed to CrowdStrike's CEO only through a Polymarket post on X, reported by Newsquawk. It is single-sourced, and whether it is bullish or bearish is ambiguous.
  - CRWD's own earnings land tonight and will move the whole group.
  - CRWD itself is excluded under rule 8 (its report is tonight).
- **HOOD long, limit 70.50 / stop 64.50 / target 82, P 0.33, ≈ −0.04R.**
  - The WSJ report (via CNBC) only dates a weekend-trading launch already announced on Sept 29.
  - The +6.9% (about 1 ATR) is mostly crypto beta.
- **STX long, limit 545 / stop 495 / target 640, P 0.33, ≈ −0.04R.** This is the pullback level from yesterday's review. The stock is now 582 pre-market (+3.3%), so the idea only works on a deep fill, and a deep fill is itself a weak sign.
- **TLT short, market 80.37 / stop 81.95 / target 78.00, P 0.33, ≈ −0.17R.** The 10-year at 5.0% is still below September's 5.21% high. TLT is mid-range in its 20-day band (78.80–82.48), and ISM at 10:00 can push either way. It goes to the review instead (section 7).
- **NVDA, either direction: no levels.**
  - Huang resigned as CEO on Nov 12 (8-K). Today's +4.2% rests on a Semafor report about a possible government stake.
  - The Dec 3 public Senate hearing is the company's own scheduled event, and I treat it in the spirit of rule 8.
  - The ATR is 9.6%.
- **MRVL (+4.1%) and OKTA: no levels.** Both report tonight, and I have no event thesis.
- **RBRK short after the gap: no levels.** I couldn't verify the price or ATR in the market data, and the source on the cause is mixed: a beat and raise, but a Q4 guide below Q3.
- **CPRT (−4%): no levels.** I couldn't verify the quarter's release; the only source for EPS of 0.35 has inconsistent dates.
- **BE (+6–9%, the SpaceX fuel-cell report via Bloomberg): no levels.** This is the second day of the move, and the stock isn't in my data table, so I have no verified ATR.
- **WMT and staples short: no levels.** Still no dated catalyst, same as yesterday.

## 7. For the post-open review

- **ISM Manufacturing and JOLTS (10:00 ET / 16:00 Stockholm).**
  - **Hot case:** ISM prices paid at or above 75 (consensus 71), the 10-year at or above 5.06%, and TLT trading below 80.00. Then a TLT short at 0.5% risk is admissible: entry at market (about 79.9–80.0), stop 81.40, target 77.80 (about 1.45–1.5R). Take it only if the review can justify P ≥ 0.42. Otherwise put it in `passed`.
  - **Soft case** (prices paid ≤ 68): no new action. SPY is already long.
- **SPY:** leave the bracket. Neither invalidation can be met before the close, because the VIX test is on the daily close.
- **MSTR:** if it fades to 81 or lower in the first 30 minutes while bitcoin holds above $60k, the review can recheck the section 5 levels. Act only if the fade comes with a recovery off the low and the review's P supports a positive value. Otherwise nothing.
- **Cyber group:** nothing until CRWD reports tonight. Tomorrow's brief should look at PANW and NET after the report, with levels.

## 8. Book state

- **Exposure:** gross 12% / net +12% of equity (caps 150% / ±100%). One of 8 slots used, no resting entries.
- **Risk at stake:** 0.49% of equity (cap 4.0%). No change, since no orders are placed today.

```json
{
  "date": "2026-12-01",
  "no_trade": true,
  "session_note": "Bear-market rally vs hawkish rates (10y back above 5.0%, Dec 9 hike priced); AI/crypto bid, cyber and staples weak. SPY long held, invalidations unmet (VIX close 21.96, ~5% odds of 50bp). No new plays: movers already ~1 ATR in (HOOD, MSTR, COIN, BE), cyber event-adjacent tonight (CRWD) or deal-pinned (ZS), AMZN convert short negative value. Would act on TLT short only if ISM prices >=75 with 10y >=5.06% and TLT <80, or on MSTR only on a held fade to 81.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "MSTR",
      "direction": "long",
      "entry_type": "limit",
      "entry": 81.00,
      "stop": 69.90,
      "targets": [105.00],
      "p_target_first": 0.30,
      "reason": "Post-MSCI-deletion bounce (forced selling ended at Nov 30 close, Bitcoin Magazine Dec 1); but bitcoin ETF outflows 9 straight days, Strategy selling MSTR to fund BTC, 10% ATR; a fill at 81 means the gap is being sold. ~-0.05R, conviction 2."
    },
    {
      "ticker": "AMZN",
      "direction": "short",
      "entry_type": "market",
      "entry": 254.31,
      "stop": 266.00,
      "targets": [236.50],
      "p_target_first": 0.33,
      "reason": "Best short: $13B convertible notes due 2030 (Amazon press release Dec 1) brings hedge selling plus the AI-capex cash-drain story; capped-call counterparties buy stock around pricing and these drops tend to partly reverse. 1.52R at P 0.33 is ~-0.17R."
    },
    {
      "ticker": "HOOD",
      "direction": "long",
      "entry_type": "limit",
      "entry": 70.50,
      "stop": 64.50,
      "targets": [82.00],
      "p_target_first": 0.33,
      "reason": "The WSJ report (via CNBC) only dates a weekend-trading launch announced Sept 29; +6.9% (~1 ATR) is mostly crypto beta. Partial gap-fill limit is ~-0.04R."
    },
    {
      "ticker": "STX",
      "direction": "long",
      "entry_type": "limit",
      "entry": 545.00,
      "stop": 495.00,
      "targets": [640.00],
      "p_target_first": 0.33,
      "reason": "Pullback level from the Nov 30 review after the MS upgrade; now 582 pre-market (+3.3%), so it needs a deep fill that itself weakens the case. ~-0.04R."
    },
    {
      "ticker": "TLT",
      "direction": "short",
      "entry_type": "market",
      "entry": 80.37,
      "stop": 81.95,
      "targets": [78.00],
      "p_target_first": 0.33,
      "reason": "10y +8bp to 5.008% ahead of ISM, but still below Sept's 5.21% high and TLT is mid-range in its 20d band; ISM can push either way. ~-0.17R before the data; left to the review on a hot prices-paid print."
    }
  ]
}
```

Sources:
- [CNBC live updates, Dec 1, 2026 (futures, 10y 5.008%, FedWatch, oil, EZ HICP, China PMI)](https://cnbc.com/2026/11/30/stock-market-today-live-updates.html)
- [CNBC: Stocks making the biggest moves premarket, Dec 1](https://www.cnbc.com/2026/12/01/stocks-moving-the-most-today-live-updates.html)
- [Newsquawk: Daily US Equity Opening News, Dec 1 (data consensus, earnings, single stocks)](https://www.newsquawk.com/headlines/daily-us-equity-opening-news-nvda-ceo-faces-the-house-be-to-power-spcx-ai-data-centre)
- [FXEmpire: Futures rise ahead of ISM Manufacturing PMI and JOLTS (consensus, times)](https://www.fxempire.com/forecasts/article/nasdaq-100-and-sp500-futures-rise-ahead-of-ism-manufacturing-pmi-and-jolts-1648788)
- [Investing.com: Premarket movers, Nvidia, AMD, Broadcom rise; Rubrik plunges](https://za.investing.com/news/stock-market-news/premarket-movers-nvidia-amd-broadcom-rise-rubrik-plunges-20-4603303)
- [TechFlow: US pre-market futures, MSTR +9%](https://www.techflowpost.com/en-US/newsletter/147683/us-premarket-index-futures-rally-nasdaq-0-9-mstr-9)
- [Benzinga: Rubrik, Reformation movers (403, not read)](https://www.benzinga.com/trading-ideas/movers/26/12/63738886/rubrik-reformation-and-other-big-stocks-moving-lower-in-tuesdays-pre-market-session)
- [mlq.ai: US futures edge up; Rubrik sinks (403, not read)](https://mlq.ai/news/us-futures-edge-up-after-novembers-loss-rubrik-sinks-16-premarket/)
- [The Company Chronicle: Stocks close Nov 30, VIX falls to 22](https://thecompanychronicle.com/story/stocks-close-sp500-up-0-6-percent-nasdaq-1-4-percent-vix-falls-to-22-november-30-2026)
- [Kalkine: Why the VIX eased below 22](https://kalkine.com/news/general-news/why-the-vix-eased-below-22-as-wall-street-closed-out-november)
- [Amazon press release: proposed $13B convertible senior notes (Dec 1, 2026)](https://press.aboutamazon.com/2026/12/amazon-com-inc-announces-proposed-offering-of-13-billion-convertible-senior-notes)
- [Investing.com: Amazon plans $13B convertible notes offering](https://www.investing.com/news/company-news/amazon-plans-13b-convertible-notes-offering-due-2030-93CH-5058191)
- [CrowdStrike IR: Date of fiscal Q3 2027 results (Dec 1, after close)](https://ir.crowdstrike.com/news-releases/news-release-details/crowdstrike-announces-date-fiscal-third-quarter-2027-financial)
- [Polymarket on X: CrowdStrike CEO "maxed out" claim (single-source)](https://x.com/Polymarket/status/2127527972772937806)
- [GlobeNewswire: Zscaler Q1 FY27 results / agreement to be acquired by CrowdStrike (Nov 23, 2026)](https://www.globenewswire.com/news-release/2026/11/23/3408129/0/en/zscaler-announces-first-quarter-fiscal-year-2027-financial-results.html)
- [GlobeNewswire: Zscaler to host Q1 FY27 call (Nov 5, 2026)](https://www.globenewswire.com/news-release/2026/11/05/3396397/0/en/zscaler-to-host-first-quarter-fiscal-year-2027-earnings-conference-call.html)
- [Bitcoin Magazine: Bitcoin near $61,000 as Strategy jumps after MSCI exit](https://bitcoinmagazine.com/markets/bitcoin-price-61000-strategy-msci)
- [GuruFocus: Strategy and Coinbase rally as bitcoin reclaims $61,000](https://www.gurufocus.com/news/9232007/strategy-and-coinbase-rally-as-bitcoin-reclaims-61000)
- [NextEarningsDate: Strategy projected earnings date](https://www.nextearningsdate.com/strategy.html)
- [The Block: Robinhood perps and weekend stock trading (Sept 29, 2026)](https://theblock.co/news/business/2026-09-29-robinhood-perps-trading-417242)
- [Nvidia 8-K: CEO transition](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvidiaannouncesceotransiti.htm)
- [SF Standard: Nvidia CEO Jensen Huang resigns (Nov 12, 2026)](https://sfstandard.com/2026/11/12/nvidia-ceo-jensen-huang-resigns/)
- [SCMP: US Congress widens Nvidia probe](https://www.scmp.com/news/china/diplomacy/article/3374412/us-congress-widens-nvidia-probe-seeking-testimony-jensen-huang-and-trump-officials)
- [BabyPips: 10y at 5.21% on Sept 28, 2026](https://www.babypips.com/news/headline-us-treasury-yields-september-28-2026-selloff-iran-fed-hike)
- [Gulf News: Brent, Hormuz talks, Saudi strikes on Houthis (Sept 2026 context)](https://gulfnews.com/business/energy/brent-at-10570-as-gulf-states-halt-hormuz-talks-saudi-arabia-strikes-houthis-1.500674663)
- [AAII: Copart Q1 earnings (inconsistent dating)](https://www.aaii.com/investingideas/article/541066-what-you-need-to-know-about-copart-incs-q1-earnings)
- [TIKR: Rubrik fell 12% after beating (prior quarter context)](https://www.tikr.com/blog/rubrik-stock-fell-12-after-beating-earnings-heres-why-the-market-wasnt-satisfied)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-01. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,222.34**
- Cash: $90,700.48
- Session P&L so far: +0.06% (new entries are blocked at -3.0%)
- Gross exposure: $12,522 (12% of equity, cap 150%)
- Net exposure: $+12,522 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $509 (0.49% of equity, cap 4.0%) — 3.51% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| SPY | long | 17 | 721.96 | 736.58 | +249 (+2.0%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **SPY**, opened 2026-11-27 (session 3 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 146 | 49 | 85 | -0.01R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 1 | 100% |
| 30%-35% | 58 | 43% |
| 35%-40% | 92 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 37% of 184 brackets reached target first. Your Brier score is 0.235; saying 37% every time scores 0.233. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| SPY | 736.48 (10:05 iex) | +0.5% | 732.92 | 735.58 / 734.42-738.55 | 16.20 (2.2%) | 686.75-775.64 | -0.6% / -3.1% | +6.2% | 64.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 736.48 (10:05 iex) | +0.5% | 732.92 | 735.58 / 734.42-738.55 | 16.20 (2.2%) | 686.75-775.64 | -0.6% / -3.1% | +6.2% | 64.3M |
| QQQ | 663.24 (10:04 iex) | +0.8% | 658.15 | 661.35 / 659.50-666.65 | 22.20 (3.4%) | 606.23-701.45 | -0.6% / -6.6% | +8.2% | 62.0M |
| IWM | 273.45 (10:04 iex) | -0.1% | 273.60 | 274.20 / 273.32-274.95 | 5.78 (2.1%) | 256.32-286.17 | +0.0% / -1.1% | +6.6% | 27.9M |
| DIA | 508.40 (10:04 iex) | +0.2% | 507.43 | 508.41 / 507.36-509.20 | 8.81 (1.7%) | 479.40-536.00 | -0.6% / -1.3% | +5.5% | 4.1M |
| TLT | 80.28 (10:05 iex) | -1.1% | 81.18 | 80.50 / 80.30-80.58 | 0.83 (1.0%) | 78.80-82.48 | +0.6% / +2.0% | +0.1% | 39.5M |
| GLD | 332.80 (10:05 iex) | +0.2% | 332.15 | 333.17 / 332.26-334.61 | 8.69 (2.6%) | 313.96-380.18 | -5.4% / -9.8% | +2.9% | 10.8M |
| USO | 144.00 (10:05 iex) | +4.8% | 137.47 | 142.25 / 142.20-144.15 | 4.41 (3.2%) | 132.28-159.86 | -3.6% / -8.2% | -1.5% | 4.4M |
| SMH | 458.11 (10:05 iex) | +2.0% | 449.22 | 458.93 / 454.01-463.49 | 30.69 (6.8%) | 393.88-532.76 | -3.8% / -16.2% | +12.3% | 13.6M |
| XLK | 163.53 (10:04 iex) | +1.0% | 161.85 | 163.48 / 162.42-164.69 | 7.29 (4.5%) | 148.09-180.89 | -2.2% / -11.0% | +8.6% | 16.8M |
| XLF | 57.16 (10:05 iex) | +0.5% | 56.87 | 57.14 / 57.02-57.27 | 0.96 (1.7%) | 54.42-60.04 | -0.6% / +1.8% | +4.2% | 42.2M |
| XLE | 63.08 (10:05 iex) | +1.4% | 62.22 | 63.25 / 63.05-63.90 | 1.36 (2.2%) | 59.55-69.14 | -0.6% / -3.3% | +2.8% | 36.6M |
| XLV | 183.57 (10:05 iex) | +0.1% | 183.30 | 183.66 / 183.30-184.51 | 3.31 (1.8%) | 176.71-192.32 | -0.8% / +3.0% | +3.4% | 13.0M |
| XLI | 167.85 (10:04 iex) | +0.5% | 166.95 | 167.78 / 167.52-168.29 | 3.64 (2.2%) | 155.70-172.40 | +0.7% / -0.3% | +6.8% | 9.6M |
| XLY | 120.12 (10:05 iex) | -0.1% | 120.29 | 119.72 / 119.36-120.39 | 2.71 (2.3%) | 112.03-122.92 | +1.4% / +4.7% | +7.0% | 9.9M |
| XLP | 90.90 (10:04 iex) | -0.3% | 91.21 | 90.96 / 90.73-91.30 | 1.38 (1.5%) | 88.87-93.48 | +0.0% / +4.6% | +0.8% | 21.9M |
| XLU | 43.62 (10:05 iex) | +0.1% | 43.56 | 43.65 / 43.58-43.80 | 0.53 (1.2%) | 42.63-44.40 | +0.1% / +3.3% | +2.0% | 24.9M |
| XLB | 51.60 (10:05 iex) | -0.5% | 51.84 | 51.88 / 51.60-52.03 | 1.04 (2.0%) | 48.21-54.63 | +0.3% / +2.0% | +7.2% | 13.1M |
| XLRE | 43.40 (10:05 iex) | -0.7% | 43.69 | 43.80 / 43.38-43.87 | 0.62 (1.4%) | 42.40-45.34 | -0.5% / +2.4% | +2.9% | 7.8M |
| XLC | 110.31 (10:04 iex) | +1.0% | 109.26 | 109.21 / 109.00-110.39 | 2.53 (2.3%) | 99.75-109.55 | +3.7% / +1.2% | +9.2% | 7.6M |
| KRE | 69.17 (10:04 iex) | -0.4% | 69.42 | 69.47 / 69.06-69.65 | 1.26 (1.8%) | 68.14-75.80 | -2.9% / -2.2% | +1.6% | 15.5M |
| XHB | 102.27 (10:04 iex) | -0.5% | 102.75 | 102.46 / 101.64-103.04 | 2.81 (2.7%) | 96.34-108.78 | +0.6% / +3.8% | +6.4% | 2.2M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 350.74 (10:05 iex) | -0.9% | 354.00 | 350.82 / 348.45-351.72 | 7.58 (2.1%) | 325.08-360.83 | +1.3% / +3.0% | +3.3% | 50.4M |
| MSFT | 481.01 (10:05 iex) | -1.3% | 487.20 | 484.30 / 478.99-484.92 | 16.34 (3.4%) | 477.39-558.07 | -5.0% / -6.0% | +0.6% | 29.6M |
| NVDA | 157.79 (10:05 iex) | +3.4% | 152.55 | 157.03 / 155.83-159.97 | 14.65 (9.6%) | 124.50-209.98 | -8.5% / -24.1% | +21.5% | 363.0M |
| AMZN | 256.43 (10:05 iex) | -0.9% | 258.74 | 254.20 / 251.11-257.60 | 10.19 (3.9%) | 235.96-275.34 | +0.0% / +1.4% | +4.8% | 49.6M |
| GOOGL | 298.61 (10:05 iex) | +1.2% | 295.16 | 294.69 / 294.55-299.75 | 12.42 (4.2%) | 262.73-304.97 | +4.2% / -6.5% | +11.3% | 40.0M |
| META | 644.73 (10:04 iex) | +1.8% | 633.47 | 634.25 / 632.00-647.29 | 23.54 (3.7%) | 558.68-648.45 | +2.8% / -5.6% | +13.0% | 17.0M |
| TSLA | 417.01 (10:04 iex) | +0.8% | 413.73 | 417.85 / 413.13-420.98 | 19.61 (4.7%) | 338.15-417.00 | +8.1% / +9.2% | +19.6% | 36.3M |
| AVGO | 335.50 (10:05 iex) | +3.5% | 324.30 | 332.50 / 330.00-337.75 | 21.61 (6.7%) | 278.00-369.82 | -0.3% / -4.4% | +6.5% | 32.4M |
| AMD | 444.18 (10:04 iex) | +3.8% | 427.78 | 438.97 / 434.68-451.07 | 46.72 (10.9%) | 370.40-594.00 | -10.6% / -21.3% | +0.8% | 46.9M |
| ORCL | 109.92 (10:05 iex) | -0.5% | 110.44 | 111.68 / 109.03-112.39 | 7.78 (7.0%) | 99.34-130.77 | -4.9% / -14.0% | +9.1% | 39.2M |
| NFLX | 61.42 (10:05 iex) | -0.3% | 61.58 | 61.04 / 60.88-61.59 | 1.96 (3.2%) | 56.56-67.49 | -0.0% / -6.3% | +8.5% | 39.0M |
| CRM | 193.39 (10:05 iex) | -0.1% | 193.56 | 191.43 / 190.32-194.38 | 8.19 (4.2%) | 179.91-234.36 | -6.1% / -13.6% | +7.2% | 7.3M |
| JPM | 324.49 (10:04 iex) | +0.7% | 322.31 | 324.94 / 323.95-325.88 | 7.38 (2.3%) | 309.18-359.80 | -2.9% / -3.5% | +3.8% | 7.4M |
| GS | 838.55 (10:04 iex) | +1.0% | 830.53 | 839.28 / 833.00-842.50 | 29.71 (3.6%) | 772.74-934.00 | -4.5% / -6.7% | +5.0% | 2.5M |
| BAC | 49.15 (10:05 iex) | +1.0% | 48.64 | 49.15 / 48.97-49.27 | 1.04 (2.1%) | 46.88-53.02 | -1.8% / -5.9% | +3.4% | 36.2M |
| XOM | 162.78 (10:04 iex) | +0.8% | 161.50 | 164.49 / 162.62-166.03 | 3.50 (2.2%) | 156.67-183.43 | -1.9% / -3.8% | +0.9% | 15.6M |
| CVX | 213.70 (10:04 iex) | +0.8% | 211.99 | 215.93 / 213.56-217.50 | 4.30 (2.0%) | 204.31-231.33 | -0.2% / -0.8% | +1.7% | 8.8M |
| LLY | 1,407.96 (10:05 iex) | +1.0% | 1,394.32 | 1,401.93 / 1,394.76-1,420.17 | 36.27 (2.6%) | 1,331.60-1,475.25 | -0.3% / +8.1% | +3.5% | 3.2M |
| UNH | 352.16 (10:05 iex) | -0.8% | 355.13 | 356.00 / 349.56-356.64 | 15.79 (4.4%) | 319.13-416.02 | -6.2% / -7.9% | +4.5% | 7.7M |
| JNJ | 271.11 (10:05 iex) | +0.1% | 270.96 | 271.60 / 270.99-273.11 | 5.95 (2.2%) | 263.37-288.81 | -1.3% / +1.6% | +0.7% | 8.4M |
| WMT | 127.94 (10:05 iex) | -1.6% | 130.03 | 129.31 / 127.88-129.57 | 2.72 (2.1%) | 123.03-133.19 | +1.6% / +9.2% | +1.6% | 25.5M |
| COST | 1,076.88 (10:04 iex) | -0.3% | 1,079.73 | 1,075.50 / 1,073.95-1,082.00 | 17.27 (1.6%) | 986.62-1,101.30 | +2.1% / +10.2% | +0.7% | 2.7M |
| HD | 355.06 (10:04 iex) | -0.1% | 355.29 | 352.82 / 351.51-356.28 | 8.51 (2.4%) | 330.31-363.65 | +2.2% / +11.0% | +4.8% | 5.5M |
| CAT | 584.38 (10:04 iex) | +2.1% | 572.28 | 583.61 / 582.95-588.00 | 27.68 (4.8%) | 508.11-632.00 | +0.0% / -17.0% | +12.1% | 4.0M |
| BA | 170.81 (10:05 iex) | -0.1% | 171.02 | 170.41 / 169.10-171.06 | 4.91 (2.9%) | 155.56-179.19 | +1.4% / -5.2% | +9.7% | 7.3M |
| DAL | 83.09 (10:03 iex) | -0.9% | 83.83 | 83.36 / 81.61-83.36 | 2.81 (3.4%) | 79.64-92.52 | -2.3% / +1.2% | +4.8% | 5.8M |
| UAL | 106.43 (10:04 iex) | -0.3% | 106.79 | 106.56 / 104.08-106.65 | 4.63 (4.3%) | 100.28-122.08 | -3.0% / -1.0% | +5.7% | 5.3M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| COIN | 113.00 (10:05 iex) | +8.7% | 103.91 | 111.16 / 109.75-113.60 | 7.29 (7.0%) | 94.88-153.33 | -15.2% / -33.6% | +1.9% | 9.0M |
| MSTR | 85.41 (10:04 iex) | +7.4% | 79.55 | 85.01 / 84.20-87.33 | 7.99 (10.0%) | 70.37-146.07 | -24.9% / -40.4% | +2.2% | 22.3M |
| HOOD | 74.03 (10:05 iex) | +6.8% | 69.31 | 73.42 / 72.00-74.83 | 4.75 (6.8%) | 61.26-88.79 | -7.7% / -26.3% | +11.5% | 19.1M |
| SNAP | 5.71 (10:04 iex) | +6.6% | 5.35 | 5.48 / 5.45-5.77 | 0.36 (6.8%) | 4.53-6.02 | +2.9% / -4.7% | +17.6% | 45.8M |
| PLTR | 177.65 (10:05 iex) | +5.5% | 168.39 | 170.67 / 170.65-178.35 | 8.93 (5.3%) | 142.28-187.55 | +2.5% / -7.6% | +17.4% | 25.8M |
| APP | 430.88 (10:04 iex) | +5.4% | 408.90 | 413.72 / 408.90-432.03 | 23.73 (5.8%) | 227.40-421.17 | +10.8% / +29.5% | +17.4% | 6.3M |
| NCLH | 18.45 (10:05 iex) | +5.3% | 17.52 | 17.79 / 17.58-18.61 | 0.76 (4.3%) | 15.94-19.09 | -0.9% / +8.0% | +9.6% | 17.4M |
| VRT | 196.09 (10:04 iex) | +4.4% | 187.74 | 193.67 / 193.01-198.84 | 16.55 (8.8%) | 160.03-239.58 | -2.8% / -13.4% | +13.0% | 7.8M |
| HCA | 473.18 (10:05 iex) | -3.6% | 490.66 | 487.66 / 472.37-489.42 | 15.17 (3.1%) | 459.30-521.48 | -0.2% / +5.3% | +3.2% | 1.4M |
| CNC | 64.24 (10:04 iex) | -3.5% | 66.55 | 66.75 / 63.63-66.75 | 3.04 (4.6%) | 61.65-78.08 | -3.1% / -1.0% | +4.3% | 5.9M |
| ACN | 230.84 (10:05 iex) | -3.2% | 238.35 | 234.87 / 230.64-236.80 | 9.01 (3.8%) | 216.13-271.76 | -2.8% / +5.5% | +7.8% | 4.7M |
| WDAY | 172.37 (10:04 iex) | -2.9% | 177.60 | 174.40 / 171.03-175.89 | 7.53 (4.2%) | 172.33-208.74 | -5.2% / -7.1% | +1.8% | 2.3M |
| WYNN | 84.73 (10:03 iex) | -2.8% | 87.17 | 86.07 / 84.01-86.11 | 2.96 (3.4%) | 76.02-89.62 | +4.7% / +10.1% | +8.4% | 2.3M |
| SNDK | 87.41 (10:05 iex) | -2.7% | 89.83 | 89.59 / 85.80-90.31 | 12.46 (13.9%) | 67.02-144.91 | -13.0% / -42.6% | +13.4% | 117.8M |
| JD | 25.96 (10:04 iex) | -2.4% | 26.60 | 26.02 / 25.90-26.20 | 0.87 (3.3%) | 24.82-29.34 | -1.2% / -0.1% | +6.8% | 10.9M |
| OKTA | 211.34 (10:04 iex) | -2.2% | 216.20 | 209.85 / 208.00-214.93 | 14.41 (6.7%) | 164.18-223.49 | +14.2% / +7.1% | +12.9% | 5.1M |
