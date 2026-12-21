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

I'm closing the LYFT short today because it has reached session 10 of 10. The only new order is a half-risk VST long, resting as a limit at 142.50 below the market so it only fills on a pullback. Everything else I looked at goes to `passed` with levels.

# Pre-market brief: Monday 2026-12-21, 09:05 ET (15:05 Stockholm, ET+6h)

### 1. Tape

- **Futures and volatility:** S&P futures are up about 0.5% after Friday's +1.5% close (7,301, +3.3% on the week). The VIX is near 17, a six-week low.
- **What is moving premarket:**
  - Alphabet is +3.7% on reviews of its Gemini Helium AI model.
  - Vistra is +5.3% after filing an 8-K this morning: a 20-year Amazon power deal for Beaver Valley's existing nuclear output.
  - Oracle is +3–4%, its eighth straight gain.
  - Chip-equipment makers are −1.5% to −2%. The Senate passed an AI-chip and chip-tool export-control package by unanimous consent early Sunday, and the House votes on it tonight under a rule that needs a two-thirds majority.
- **Macro:** The 10-year yield is about 5.00% and the 2-year 4.82%. Traders still see a solid chance of a January Fed hike. Brent is about $90 after Gulf tanker incidents and a Houthi strike on a Saudi port. The dollar is down about 0.3%.
- **Regime:** a risk-on AI and power rebound going into a holiday-shortened week, with seasonal tailwind. Rates near 5% are the drag.
- **Edge: long, modestly.** Most shorts on offer are counter-trend or fight a telegraphed event.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 08:30 Mon | 14:30 | Chicago Fed National Activity Index, Nov | Consensus −0.02 (prior −0.06). **I couldn't verify the print.** Futures are unchanged around it. | Context only |
| Mon (time unconfirmed; reports say 13:00 start, vote "this evening") | ~19:00–01:00 | House suspension vote on the chip export package (S.6088 and the House chip bills) | Senate passed it unanimously Dec 20. Passage is likely, needs two-thirds. | ASML/LRCX/AMAT/KLAC (passed), SMH |
| Mon | — | ECB's Lane speaks; WTI January contract expires | — | XLE/USO context |
| Tue 10:00 | 16:00 | Conference Board consumer confidence, Dec | Consensus not verified | All |
| Tue ~13:00 | ~19:00 | $13B 20-year bond auction | — | Rates, VST (utilities are rate-sensitive) |
| Wed 08:30 | 14:30 | Nov PCE and personal income/spending, Nov durable goods, Q3 GDP (final) | The week's main event; consensus not verified | All, including VST |
| Wed 10:00 | 16:00 | Nov new home sales | — | XHB |
| Thu 08:30 | 14:30 | Initial jobless claims | — | All |
| Thu 13:00 | 19:00 | Early equity close | — | Resting entries cleared before the holiday |
| Fri | — | Closed for Christmas | — | — |

### 3. Open positions and resting entries

**LYFT short: close, under rule 3 (session 10 of 10).**
- Last 14.93 against a 15.76 entry, about +0.88R at the last print. The live bracket is a 16.70 stop and a 13.25 target.
- Invalidation not met as far as I know: the Dec 18 review found no deal, no self-driving partnership, no guidance raise and no upgrade, only a Wells Fargo downgrade that supports the trade. I didn't re-check today, because the close is forced by the session count regardless.

**Resting entries:** none. Friday's NET 327 limit has gone.

### 4. New plays

#### VST long

| Field | Value |
|---|---|
| Ticker | VST |
| Direction | Long |
| Catalyst | Vistra 8-K and press release dated Dec 21, 2026 (SEC EDGAR, exhibit 99-1). Amazon signed a 20-year agreement for about 1,872 MW (the release says "nearly 1,900 MW") of Beaver Valley's existing nuclear capacity. Supply starts Jan 1, 2027 and ramps to full volume by Jan 1, 2029 (the ramp detail comes from one secondary summary of the 8-K). Separately, Amazon will fund feasibility work on a 960 MW, 12-unit X-energy Xe-100 small-reactor project at the site. Price was not disclosed. |
| Thesis | A confirmed long-term hyperscaler contract on about 1.9 GW of existing nuclear output changes Vistra's PJM earnings mix. Vistra's 2027 EBITDA guidance ($7.7–8.5B) excluded any Amazon contribution, and analyst targets average about $197–204 (all pre-deal). Premarket at 147.25, the stock has broken above its 20-day range (114.85–140.07). A pullback toward the breakout level is the place to own it, not the gap. |
| Entry | **Limit 142.50.** That is about a two-thirds fade of the gap, just above the 140.07 20-day high and the 139.86 prior close. |
| Stop | **135.30.** Below the 135.50 Dec 17 close and the roughly 135.4 50-day average (derived from the table). Trading there means the market has rejected the deal and given back part of last week's run. 7.20 points from entry is 1.27 ATR. |
| Target | **157.50**, which is 2.08R. That is just below the roughly $159 October level, and the stock started 2026 around $154. |
| Risk tier | **0.5%.** Conviction 3, plus a known gap-and-fade history on this exact kind of news (see below). |
| Time horizon | 3–10 sessions |
| Next earnings | Not confirmed by the company. Earnings Whispers estimates **2027-02-05**; last year's Q4 report was Feb 26. Either way it is outside the window, so this is not an event trade. Ex-dividend Dec 22 ($0.231) is immaterial, and a long collects it. |
| Conviction | 3 |
| P(target before stop) | **0.34.** I started from the 33% base rate and moved up one point. For: a source-verified, material 20-year contract, a range breakout, a VIX-17 risk-on tape and seasonal tailwind. Held down because my 35–40% bucket has hit only 28%, so I won't go higher. EV = 0.34 × 2.08 − 0.66 = **+0.05R**. |
| Invalidation | Any of: (a) Vistra or Amazon discloses pricing or terms showing the PPA is at or below forward PJM prices, or a filing amends or conditions the PPA; (b) a sell-side downgrade of VST dated after Dec 21 that cites the deal; (c) a Pennsylvania regulator or PJM action dated after Dec 21 that blocks or conditions the Beaver Valley co-location or PPA. |
| What I'd be wrong about | This is the third time the market has seen a version of this deal. Bloomberg and state filings reported it earlier in December, and VST was +11.5% in five sessions before today, so some of it was already priced. Confirmed nuclear deals have faded before. On VST's own Meta deal (Jan 9, 2026) it opened +16% and closed about +11%; I recall a similar fade in CEG's Meta deal (June 2025) but did not re-check it this session. Undisclosed pricing invites "how good is it" doubt, and a 5% 10-year plus a hawkish Fed weigh on the group. |

**Reasoning.** This is the only candidate today with a catalyst at its primary source (the 8-K), its own move still measurable against ATR, and a structural level to lean on.

I won't buy the open. The gap is already 1.3 ATR, and VST's own history on a hyperscaler nuclear deal is a fade from the open. The limit buys only if that fade happens, and it buys at the old range top. The stop sits where a full rejection of the news would show, not merely below the entry.

If VST never pulls back, I miss it. That is the price of not chasing, and it is logged.

### 5. Both sides

**Best long: VST**, limit 142.50, stop 135.30, target 157.50, P 0.34 (section 4).

**Best short: ASML** (US-listed shares). Sell stop 1,388 (about 0.9 ATR under Friday's 1,434.43 close and below premarket 1,410), stop 1,448 (above the 1,441.13 20-day high), target 1,268 (2.0R), P 0.30. **Passed.**
- Catalyst: Senate passage of the MATCH Act provisions on Dec 20, with the House vote tonight.
- Against:
  - The provisions have been public since at least Nov 25 (US equipment stocks −6–8% that day) and were in the defense-bill text from Dec 8.
  - Implementation is 90–150 days out, with an extension option.
  - Morningstar thinks ASML can redirect most of its China demand.
  - SMH is +10% in five sessions on the AI rebound, with NVDA up today.
  - Passage tonight could easily be "sell the rumor, buy the news."
- EV −0.10R.

I also looked at:
- **NKE** short: a Williams Trading downgrade to Sell (PT $21) after a fiscal Q2 miss.
- **LRCX, AMAT and KLAC** shorts: the same catalyst as ASML, with less direct exposure to the ally-alignment provisions.
- **KRE and XHB**: weak trends, but no dated catalyst.

### 6. Passing on

- **ASML short:** as above. A telegraphed legislative event against a +9% five-day squeeze; EV −0.10R.
- **NKE short**, sell stop 31.20, stop 33.50, target 26.60, P 0.27.
  - The catalyst is verified: a Williams Trading Sell with a $21 target, dated Dec 21, plus a Dec 17 fiscal Q2 miss (revenue −11%, Greater China −29%).
  - Against: the stock is at a 52-week (reportedly 13-year) low, −48% year to date, and already about −7.5% since the print. This is the last week of tax-loss selling for the year's biggest losers, which usually turns into a January rebound.
  - The premarket price (about 31.46) comes from news sources only. I couldn't verify NKE's ATR or 20-day range, which is a further reason not to trade it.
- **GOOGL long**, limit 286, stop 273, target 312, P 0.31.
  - The catalyst is a Friday model launch with strong third-party scores (Artificial Analysis), not a revenue event.
  - It is already 1.24 ATR up premarket and +13% off its Dec 16 low of 259, with the 301.45 20-day high overhead.
  - Next earnings: early February (not confirmed this session).
- **DAL long**, limit 81.70, stop 77.80, target 89.50, P 0.30.
  - Berkshire's Form 4 (purchases Dec 16–18, stake about 10%) is a stake disclosure, not a fundamental catalyst over 1–10 days.
  - Brent at $90 on Gulf tanker attacks is a direct cost headwind.
  - I didn't look up DAL's earnings date (expected mid-January, outside the window).
- **CEG, ORCL and the neocloud names (CRWV and others):** CEG is +21% and ORCL +24% in five sessions, and the neocloud move rests on a Cantor initiation. All are extensions, not entries. No levels.
- **MU:** Friday's plan was to short a failed retest of 796–800. MU closed back above that zone (Friday −6.2%), and premarket is flat, so there is no setup.
- **SMH:** Friday's plan required a daily close under 455. It closed at 469.37, so no setup.
- **Cyber names (PANW, CRWD, ZS +3%):** still no dated sector catalyst I can verify. No levels.

### 7. For the post-open review

- **LYFT:** confirm the close executed and that the stop and target orders are gone.
- **VST:**
  - **If the 142.50 limit has filled,** the bracket stands. Do nothing unless one of the three invalidation items has appeared, for example a post-deal downgrade or terms showing below-market pricing.
  - **If VST holds above 145 through 10:05,** do not chase. Leave the limit; it is cleared before Thursday's holiday close if unfilled.
  - **If an analyst note dated Dec 21 discloses PPA pricing below forward PJM prices,** cancel the resting limit before it fills.
- **Chip-tool shorts:** the House vote is after the review, so nothing to do today. Tuesday's brief should check the vote result and ASML/LRCX's reaction. I'd short ASML only below 1,388 with a stop above 1,448, and only if the reaction shows the bill is being treated as new information rather than relief.
- **The 08:30 Chicago Fed print:** the review can note it for the record if it surfaces. It changes no order.

### 8. Book state

- **After LYFT closes and VST fills:** gross about 10% of equity (cap 150%), net about +10% (cap ±100%), utilities about +10% (sector cap 40%).
- **Risk at stake:** 0.50% (cap 4%), 1 of 8 slots. Daily loss limit not triggered (session −0.01%).

```json
{
  "date": "2026-12-21",
  "no_trade": false,
  "session_note": "Risk-on AI/power rebound into a holiday week (VIX ~17, 10y 5.00%, Brent ~$90); closing LYFT at session 10 and resting a half-risk VST buy limit at the 142.50 breakout retest after this morning's verified 20-year Amazon Beaver Valley PPA 8-K; chip-tool shorts into tonight's House export-control vote passed as telegraphed and counter-trend.",
  "plays": [
    {
      "ticker": "VST",
      "direction": "long",
      "entry_type": "limit",
      "entry": 142.50,
      "stop": 135.30,
      "targets": [157.50],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.34,
      "earnings_date": "2027-02-05",
      "event_trade": false,
      "catalyst": "Vistra 8-K / press release dated 2026-12-21 (SEC EDGAR ex99-1): 20-year Amazon agreement for ~1,872 MW of Beaver Valley's existing nuclear capacity starting 2027-01-01, plus an Amazon-funded feasibility deal for a 960 MW X-energy SMR project at the site.",
      "thesis": "A confirmed 20-year hyperscaler contract on ~1.9 GW of existing nuclear capacity, not in Vistra's 2027 EBITDA guidance, with the stock breaking above its 114.85-140.07 20-day range. Buy a fade of the +5.3% gap back to the old range top rather than chasing the open, since VST's own January 2026 Meta-deal gap faded from the open.",
      "invalidation": "Disclosure (filing, company statement or named analyst note) that the Amazon PPA is priced at or below forward PJM prices, or a filing amending/conditioning it; a sell-side downgrade of VST dated after 2026-12-21 citing the deal; or a Pennsylvania regulator/PJM action after 2026-12-21 blocking or conditioning the Beaver Valley PPA/co-location.",
      "bear_case": "The deal leaked earlier in December via Bloomberg and state filings and VST was already +11.5% in five sessions, so confirmation may be sold. Confirmed nuclear-PPA gaps have faded before (VST Jan 9 2026: +16% open, about +11% close), pricing is undisclosed, and a 5% 10-year with a hawkish Fed weighs on power names."
    }
  ],
  "manage": [
    {
      "ticker": "LYFT",
      "action": "close",
      "reason": "Condition 3: position is in its tenth session (opened 2026-12-08); bracket did not resolve."
    }
  ],
  "passed": [
    {
      "ticker": "ASML",
      "direction": "short",
      "entry_type": "stop",
      "entry": 1388.00,
      "stop": 1448.00,
      "targets": [1268.00],
      "p_target_first": 0.30,
      "reason": "Best short: Senate passed the export-control package including the MATCH Act on Dec 20 and the House votes tonight, but the provisions have been public since Nov 25 and were in the defense-bill text from Dec 8, implementation is 90-150 days out, SMH is +10% in 5 days on the AI rebound, and passage could be sell-the-rumor/buy-the-news; EV -0.10R."
    },
    {
      "ticker": "NKE",
      "direction": "short",
      "entry_type": "stop",
      "entry": 31.20,
      "stop": 33.50,
      "targets": [26.60],
      "p_target_first": 0.27,
      "reason": "Verified Williams Trading downgrade to Sell (PT $21, Dec 21) after the Dec 17 fiscal Q2 miss, but the stock is at a 52-week/13-year low, -48% YTD and already about -7.5% since the print, in the last week of tax-loss selling before the January loser rebound; ATR and range unverified; EV negative."
    },
    {
      "ticker": "GOOGL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 286.00,
      "stop": 273.00,
      "targets": [312.00],
      "p_target_first": 0.31,
      "reason": "Gemini Helium (launched Dec 18) scored at the top level at about a third of the cost, but it is a product launch, not a revenue event; already +1.24 ATR premarket and +13% off the Dec 16 low with the 301.45 20-day high overhead; EV negative at 2R."
    },
    {
      "ticker": "DAL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 81.70,
      "stop": 77.80,
      "targets": [89.50],
      "p_target_first": 0.30,
      "reason": "Berkshire Form 4 (Dec 16-18 purchases, stake about 10%) is a stake disclosure, not a 1-10 day fundamental catalyst, and Brent at $90 on Gulf tanker attacks is a direct fuel-cost headwind; earnings date not looked up (expected mid-January)."
    }
  ]
}
```

Sources:
- [Vistra 8-K, ex. 99-1 (SEC EDGAR), Dec 21 2026](https://www.sec.gov/Archives/edgar/data/0001692819/000114036126048913/ef20088225_ex99-1.htm)
- [Vistra 8-K (SEC EDGAR)](https://www.sec.gov/Archives/edgar/data/0001692819/000114036126048913/ef20088225_8k.htm)
- [Investing.com: Vistra, X-Energy surge on Amazon nuclear deal](https://www.investing.com/news/stock-market-news/vistra-xenergy-shares-surge-on-amazon-nuclear-energy-deal-at-beaver-valley-93CH-5097765)
- [AIStockWire: Vistra signs 20-year Beaver Valley deal with Amazon](https://aistockwire.com/blog/vistra-vst-amazon-beaver-valley-nuclear-x-energy-xe-100-december-2026)
- [24/7 Wall St.: Amazon could be the catalyst Vistra needs (Dec 19)](https://247wallst.com/investing/2026/12/19/amazon-could-be-the-catalyst-vistra-stock-needs/)
- [Particle: Vistra, Amazon, X-energy feasibility work](https://particle.news/story/vistra-amazon-and-xenergy-begin-feasibility-work-on-12unit-xe100-at-beaver-valley)
- [Bloomberg: Oklo and Vistra surge on Meta nuclear deal (Jan 9 2026)](https://www.bloomberg.com/news/articles/2026-01-09/oklo-vistra-shares-surge-as-meta-turns-to-nuclear-power-for-ai)
- [Morningstar: Vistra, Meta contracts](https://www.morningstar.com/stocks/vistra-massive-meta-contracts-lock-nuclear-profits-growth)
- [Earnings Whispers: VST](https://www.earningswhispers.com/stocks/VST)
- [Vistra IR: Q4 2025 results date (Feb 26)](https://investor.vistracorp.com/news-events/news-releases/detail/100/vistra-to-report-fourth-quarter-and-full-year-2025-results-on-feb-26)
- [GuruFocus: Vistra up 4.0%](https://www.gurufocus.com/news/9262807/vistra-vst-up-40-and-still-undervalued)
- [Aktiencheck: Wall Street today, 12/21](https://aktiencheck.de/en/artikel/wall-street-heute-21-12-2026)
- [ZeroHedge: Futures extend AI rebound](https://www.zerohedge.com/markets/futures-extend-ai-rebound-googles-gemini-helium-wows-anthropic-stumbles-nasdaq-100)
- [CNBC: Premarket movers Monday Dec 21](https://www.cnbc.com/2026/12/21/stocks-with-big-moves-premarket-monday-coreweave-anthropic-nike-more.html)
- [Chartmill: S&P 500 premarket gainers Dec 21](https://www.chartmill.com/news/ILMN/Chartmill-60095-SP-500-Premarket-Gainers-on-December-21-2026-Vistra-Oracle-and-Alphabet)
- [TipRanks: Why is Google stock rising premarket Dec 21](https://www.tipranks.com/news/why-is-google-stock-rising-in-premarket-trading-today-december-21)
- [MLQ: Alphabet jumps 3.7% premarket (not readable, 403)](https://mlq.ai/news/alphabet-jumps-37-premarket-as-anthropic-slips-before-nasdaq-100-debut/)
- [CNBC: Senate passes chip export control bills](https://www.cnbc.com/2026/12/20/senate-passed-chip-export-control-bills-nvidia-scandal-china.html)
- [TechCrunch: US Senate passes new chip export controls](https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/)
- [Fox Business: Senate passes AI chip export controls](https://www.foxbusiness.com/politics/senate-passes-bipartisan-ai-chip-export-controls-targeting-china-sends-package-house)
- [Political.org: House returns Monday for chip package](https://political.org/2026/12/20/house-returns-monday-for-final-votes-of-2026-taking-up-ai-chip-export-controls-package/)
- [StockAnalysis: House lines up votes on five chip bills](https://stockanalysis.com/news/house-votes-five-chip-export-bills/)
- [AIStockWire: What is the MATCH Act](https://aistockwire.com/blog/what-is-the-match-act-asml-china-chip-equipment-ndaa-december-2026)
- [24/7 Wall St.: AMAT, LRCX fall on China curbs (Nov 25)](https://247wallst.com/investing/2026/11/25/applied-materials-falls-6-despite-ubss-575-target-as-china-chip-curbs-hit-equipment-stocks-lam-research-drops-7-kla-edges-lower/)
- [TIKR: ASML sinks on MATCH Act](https://www.tikr.com/blog/asml-sinks-6-in-chip-rout-as-dutch-lawmaker-warns-match-act-is-disastrous-for-asml)
- [Newsquawk: Weekly economic release Dec 21–25](https://www.newsquawk.com/headlines/newsquawk-weekly-economic-release-21st---25th-december-2026)
- [Trading Economics: Week ahead Dec 21](https://tradingeconomics.com/articles/12182026183700.htm)
- [Investrade: Weekly event calendar Dec 21–25](https://investrade.com/weekly-event-calendar-12-21-2026-12-25-2026/)
- [Chicago Fed: data release calendar](https://www.chicagofed.org/Home/research/data/data-release-calendar)
- [MarketWatch/Morningstar: bond traders bet on more Fed hikes](https://www.morningstar.com/news/marketwatch/2026113055/bond-traders-are-betting-on-more-fed-rate-hikes-beyond-december)
- [Investing.com: Williams Trading cuts Nike to Sell](https://www.investing.com/news/analyst-ratings/williams-trading-cuts-nike-stock-rating-to-sell-on-headwinds-slashes-price-target-to-21-93CH-5097559)
- [GuruFocus: NKE downgraded to Sell](https://www.gurufocus.com/news/9265442/nke-downgraded-to-sell-by-williams-trading-target-cut-to-21)
- [Tradingpedia: Nike slides near 13-year low](https://www.tradingpedia.com/2026/12/21/nike-slides-near-13-year-low-after-williams-downgrade/)
- [StockAnalysis: Nike misses Q2 FY27](https://stockanalysis.com/news/nke-q2-fy2027-earnings-miss/)
- [Nike: Fiscal 2027 Q2 results](https://about.nike.com/newsroom/releases/nike-inc-reports-fiscal-2027-second-quarter-results)
- [QZ: Berkshire crosses 10% in Delta](https://qz.com/berkshire-hathaway-delta-air-lines-10-percent-stake-122126)
- [Delta Form 4 (SEC EDGAR)](https://www.sec.gov/Archives/edgar/data/0000027904/000119312526503585/ownership.xml)
- [Blockchain.News: Meta price levels, Dec 21](https://blockchain.news/news/20261221-price-prediction-meta-shares-hold-above-723-pivot-as)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Monday 2026-12-21. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$102,909.90**
- Cash: $102,909.90
- Session P&L so far: -0.08% (new entries are blocked at -3.0%)
- Gross exposure: $10,118 (10% of equity, cap 150%)
- Net exposure: $+10,118 (+10%, cap +/-100%)
- Risk at stake (entry to stop): $511 (0.50% of equity, cap 4.0%) — 3.50% left for new plays
- Slots: 0 open + 1 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| VST | long | 71 | 142.50 | limit | 135.30 | 157.50 | 2026-12-21 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 58 | | | +0.02R |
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
| VST | 146.67 (10:05 iex) | +4.9% | 139.86 | 146.49 / 144.51-149.20 | 5.69 (4.1%) | 114.85-140.07 | +8.6% / +3.3% | +11.5% | 4.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 729.41 (10:05 iex) | +0.3% | 727.39 | 731.34 / 728.98-733.45 | 12.09 (1.7%) | 684.52-738.91 | +1.6% / -1.7% | +3.5% | 63.4M |
| QQQ | 674.12 (10:05 iex) | -0.4% | 676.72 | 679.90 / 673.39-681.60 | 15.53 (2.3%) | 605.17-676.82 | +4.6% / -0.0% | +5.8% | 55.8M |
| IWM | 266.19 (10:05 iex) | -0.2% | 266.81 | 267.46 / 266.18-268.35 | 4.60 (1.7%) | 255.28-277.13 | -0.1% / -1.9% | +1.8% | 27.4M |
| DIA | 496.54 (10:02 iex) | +0.2% | 495.34 | 496.63 / 496.20-498.00 | 7.37 (1.5%) | 474.51-512.99 | -0.3% / -2.7% | +1.3% | 3.2M |
| TLT | 79.91 (10:04 iex) | -0.5% | 80.34 | 79.83 / 79.81-80.01 | 0.71 (0.9%) | 79.30-82.15 | -0.5% / +0.3% | -1.4% | 39.5M |
| GLD | 331.35 (10:04 iex) | -0.8% | 333.99 | 332.02 / 330.85-332.92 | 7.15 (2.1%) | 313.96-352.91 | -0.8% / -6.1% | -2.0% | 10.5M |
| USO | 138.10 (10:04 iex) | +1.1% | 136.62 | 137.97 / 137.66-138.13 | 4.07 (3.0%) | 126.79-146.56 | +0.1% / -6.8% | +6.0% | 2.7M |
| SMH | 459.09 (10:05 iex) | -2.2% | 469.37 | 469.31 / 458.23-470.44 | 21.40 (4.6%) | 392.84-472.68 | +7.6% / -3.5% | +10.2% | 11.4M |
| XLK | 167.35 (10:05 iex) | -0.4% | 168.01 | 168.84 / 167.16-169.67 | 5.02 (3.0%) | 147.87-168.13 | +5.6% / -1.8% | +7.8% | 15.1M |
| XLF | 54.70 (10:04 iex) | +0.0% | 54.70 | 54.79 / 54.68-54.88 | 0.91 (1.7%) | 52.29-57.34 | -1.1% / -2.3% | +1.1% | 44.2M |
| XLE | 60.23 (10:05 iex) | +1.0% | 59.65 | 59.94 / 59.68-60.26 | 1.27 (2.1%) | 56.33-63.81 | -1.4% / -5.9% | +2.1% | 31.8M |
| XLV | 176.99 (10:05 iex) | -0.2% | 177.33 | 177.06 / 176.22-177.74 | 3.01 (1.7%) | 172.85-185.79 | -1.8% / -1.8% | -0.8% | 12.2M |
| XLI | 166.19 (10:04 iex) | +0.5% | 165.43 | 165.82 / 165.80-166.80 | 3.13 (1.9%) | 155.19-172.47 | +0.6% / -0.3% | +1.5% | 9.3M |
| XLY | 117.66 (10:05 iex) | +0.2% | 117.40 | 118.10 / 117.62-118.58 | 2.10 (1.8%) | 111.77-121.54 | +0.4% / +0.8% | +2.1% | 8.2M |
| XLP | 87.34 (10:05 iex) | -1.0% | 88.25 | 88.00 / 87.23-88.28 | 1.38 (1.6%) | 86.06-92.81 | -1.6% / -0.5% | -0.2% | 18.5M |
| XLU | 42.69 (10:05 iex) | +0.2% | 42.62 | 42.61 / 42.46-42.79 | 0.67 (1.6%) | 41.33-44.54 | -0.7% / -0.2% | +2.8% | 23.5M |
| XLB | 48.48 (10:04 iex) | -0.2% | 48.56 | 48.54 / 48.47-48.83 | 0.98 (2.0%) | 46.95-52.53 | -2.9% / -4.2% | -1.8% | 12.8M |
| XLRE | 43.90 (10:01 iex) | +0.1% | 43.87 | 43.78 / 43.70-43.96 | 0.59 (1.4%) | 41.99-44.39 | +1.3% / +2.2% | +1.7% | 7.8M |
| XLC | 115.88 (10:04 iex) | +2.0% | 113.62 | 115.33 / 115.21-115.97 | 2.37 (2.1%) | 99.43-113.68 | +4.9% / +6.1% | +2.7% | 6.6M |
| KRE | 60.10 (10:05 iex) | -1.0% | 60.72 | 60.80 / 60.14-60.97 | 1.40 (2.3%) | 59.42-70.08 | -7.0% / -11.6% | -2.2% | 25.8M |
| XHB | 95.13 (10:04 iex) | -0.6% | 95.74 | 95.56 / 95.13-96.06 | 2.30 (2.4%) | 94.22-104.44 | -4.4% / -3.9% | -4.7% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 340.21 (10:05 iex) | +0.7% | 337.76 | 336.19 / 336.00-341.44 | 6.77 (2.0%) | 323.20-359.50 | -2.1% / -2.2% | -0.3% | 49.6M |
| MSFT | 462.88 (10:05 iex) | +2.4% | 452.15 | 460.55 / 459.45-464.66 | 15.16 (3.4%) | 418.67-509.15 | -2.3% / -9.8% | +2.8% | 30.2M |
| NVDA | 141.44 (10:05 iex) | +0.2% | 141.22 | 145.03 / 140.71-145.93 | 7.78 (5.5%) | 118.25-171.23 | +1.4% / -18.8% | +10.7% | 333.8M |
| AMZN | 268.38 (10:05 iex) | +1.5% | 264.38 | 267.86 / 267.37-269.64 | 7.36 (2.8%) | 235.96-267.00 | +3.6% / +3.0% | +4.8% | 45.4M |
| GOOGL | 293.34 (10:05 iex) | +3.8% | 282.49 | 294.52 / 292.80-296.69 | 8.51 (3.0%) | 259.00-301.45 | +1.1% / -5.0% | +5.1% | 38.6M |
| META | 733.05 (10:05 iex) | +2.9% | 712.46 | 725.08 / 722.59-735.70 | 25.71 (3.6%) | 558.25-716.38 | +10.7% / +9.7% | +3.7% | 15.9M |
| TSLA | 395.79 (10:05 iex) | +0.6% | 393.33 | 401.61 / 393.08-406.20 | 18.07 (4.6%) | 343.60-430.50 | +3.0% / +3.1% | +12.6% | 37.8M |
| AVGO | 393.68 (10:05 iex) | +0.9% | 390.33 | 393.81 / 392.95-403.00 | 18.31 (4.7%) | 277.49-394.27 | +17.6% / +16.8% | +11.5% | 38.0M |
| AMD | 499.21 (10:04 iex) | -2.7% | 512.84 | 506.33 / 496.19-514.30 | 32.81 (6.4%) | 370.40-515.64 | +16.2% / +3.8% | +22.0% | 32.5M |
| ORCL | 121.96 (10:04 iex) | +1.2% | 120.46 | 124.50 / 120.88-126.00 | 6.35 (5.3%) | 92.27-121.47 | +14.0% / +1.8% | +24.0% | 40.8M |
| NFLX | 63.11 (10:05 iex) | +2.6% | 61.53 | 61.88 / 61.28-63.13 | 1.96 (3.2%) | 56.56-62.71 | +3.0% / -2.2% | -0.6% | 43.6M |
| CRM | 156.48 (10:05 iex) | -0.7% | 157.66 | 159.71 / 156.39-160.80 | 7.78 (4.9%) | 153.09-199.83 | -11.4% / -23.9% | -3.9% | 10.3M |
| JPM | 303.95 (10:04 iex) | -0.1% | 304.23 | 305.00 / 303.62-305.45 | 7.10 (2.3%) | 288.09-329.91 | -2.2% / -6.8% | +0.4% | 8.7M |
| GS | 819.93 (10:03 iex) | -0.4% | 822.92 | 823.07 / 819.93-826.35 | 22.15 (2.7%) | 768.19-859.20 | +1.7% / -4.0% | +3.8% | 2.6M |
| BAC | 46.61 (10:05 iex) | +0.1% | 46.56 | 46.60 / 46.55-46.80 | 1.08 (2.3%) | 43.55-49.02 | -0.4% / -4.9% | +2.7% | 48.1M |
| XOM | 155.31 (10:05 iex) | +0.6% | 154.31 | 154.98 / 154.00-155.39 | 3.50 (2.3%) | 145.68-166.03 | -2.2% / -7.4% | +1.2% | 15.4M |
| CVX | 202.65 (10:04 iex) | +1.0% | 200.57 | 201.56 / 200.41-202.71 | 4.40 (2.2%) | 190.45-217.83 | -3.0% / -6.3% | +1.1% | 8.8M |
| LLY | 1,299.85 (10:05 iex) | -1.2% | 1,315.00 | 1,316.99 / 1,294.03-1,319.55 | 34.16 (2.6%) | 1,285.35-1,451.26 | -4.7% / -2.6% | -4.4% | 3.2M |
| UNH | 343.69 (10:03 iex) | -1.0% | 347.28 | 347.00 / 341.01-347.50 | 9.74 (2.8%) | 317.09-370.14 | -0.3% / -7.9% | +1.6% | 7.2M |
| JNJ | 253.20 (10:04 iex) | -0.4% | 254.11 | 252.79 / 251.55-253.98 | 5.81 (2.3%) | 249.91-279.88 | -4.0% / -4.6% | -1.7% | 8.7M |
| WMT | 120.08 (10:05 iex) | -1.4% | 121.78 | 121.64 / 119.60-121.85 | 2.44 (2.0%) | 118.28-132.93 | -3.3% / -1.4% | -1.9% | 25.6M |
| COST | 1,031.53 (10:04 iex) | -0.9% | 1,041.02 | 1,035.26 / 1,029.01-1,037.80 | 19.62 (1.9%) | 997.06-1,118.45 | -2.6% / +1.3% | -0.7% | 2.7M |
| HD | 329.48 (10:05 iex) | -0.8% | 332.20 | 330.67 / 329.31-332.79 | 7.17 (2.2%) | 323.23-363.36 | -4.1% / -0.5% | -4.0% | 5.0M |
| CAT | 576.55 (10:05 iex) | +1.0% | 571.11 | 575.00 / 572.00-580.79 | 20.14 (3.5%) | 508.11-604.67 | +2.5% / -7.4% | +7.8% | 3.6M |
| BA | 158.06 (10:05 iex) | +1.1% | 156.34 | 157.15 / 157.15-158.83 | 4.86 (3.1%) | 147.97-177.80 | -3.6% / -8.9% | -2.2% | 8.2M |
| DAL | 81.97 (10:04 iex) | +0.4% | 81.65 | 82.79 / 81.72-82.95 | 2.88 (3.5%) | 78.04-87.09 | -0.7% / -0.9% | -4.6% | 5.7M |
| UAL | 106.76 (10:03 iex) | -0.1% | 106.82 | 107.74 / 106.50-108.25 | 4.53 (4.2%) | 98.68-114.00 | +0.5% / +0.5% | -5.6% | 4.3M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| RBLX | 77.38 (10:05 iex) | +7.7% | 71.85 | 72.91 / 72.79-77.36 | 3.63 (5.1%) | 45.25-74.37 | +14.6% / +30.9% | +0.4% | 11.6M |
| RIVN | 13.25 (10:05 iex) | +5.4% | 12.57 | 12.74 / 12.70-13.31 | 0.65 (5.2%) | 10.28-12.82 | +6.8% / +2.2% | +4.9% | 32.9M |
| SNAP | 5.83 (10:04 iex) | +4.9% | 5.56 | 5.69 / 5.63-5.88 | 0.29 (5.1%) | 4.53-6.00 | +4.6% / -0.5% | +2.8% | 32.7M |
| GM | 87.92 (10:05 iex) | +3.3% | 85.10 | 86.64 / 86.38-88.06 | 2.90 (3.4%) | 78.14-86.37 | +2.5% / +2.0% | +1.2% | 10.2M |
| CEG | 281.76 (10:05 iex) | +3.0% | 273.67 | 278.00 / 277.10-282.83 | 11.62 (4.2%) | 225.43-275.37 | +11.0% / +5.8% | +21.1% | 4.4M |
| BIDU | 63.90 (10:02 iex) | +2.8% | 62.15 | 64.31 / 63.77-64.55 | 2.19 (3.5%) | 60.12-66.76 | -2.2% / -14.3% | -5.6% | 2.8M |
| F | 12.19 (10:05 iex) | +2.7% | 11.86 | 11.97 / 11.94-12.21 | 0.41 (3.5%) | 11.10-12.38 | +0.9% / -0.1% | +1.6% | 58.8M |
| NET | 384.80 (10:05 iex) | +2.7% | 374.83 | 379.93 / 377.85-387.54 | 27.42 (7.3%) | 265.74-389.00 | +12.6% / +18.7% | +21.1% | 6.2M |
| KLAC | 144.87 (10:05 iex) | -5.2% | 152.82 | 150.98 / 144.65-151.49 | 8.34 (5.5%) | 122.39-156.90 | +7.6% / +0.9% | +7.5% | 13.0M |
| AMAT | 311.40 (10:04 iex) | -5.1% | 328.26 | 324.66 / 311.15-325.37 | 18.57 (5.7%) | 289.47-352.91 | +2.8% / -9.7% | +5.9% | 8.5M |
| LRCX | 187.23 (10:05 iex) | -5.0% | 197.18 | 194.03 / 187.36-194.47 | 12.01 (6.1%) | 171.21-216.84 | +2.8% / -11.2% | +8.3% | 14.0M |
| SNDK | 87.89 (10:05 iex) | -4.8% | 92.32 | 91.82 / 87.69-92.11 | 9.14 (9.9%) | 67.02-106.48 | +4.0% / -23.8% | +7.9% | 117.1M |
| EBAY | 96.28 (10:04 iex) | -4.8% | 101.08 | 100.43 / 96.28-101.13 | 3.45 (3.4%) | 97.04-120.03 | -6.1% / -12.1% | -4.3% | 5.6M |
| TGT | 159.72 (10:04 iex) | -4.3% | 166.83 | 166.82 / 159.72-166.86 | 5.18 (3.1%) | 157.00-180.86 | -1.7% / +3.3% | +1.5% | 4.3M |
| ENTG | 153.37 (10:05 iex) | -4.1% | 159.95 | 160.51 / 154.30-160.51 | 10.98 (6.9%) | 116.58-170.99 | +10.0% / +9.7% | +13.1% | 3.4M |
| BBY | 92.11 (10:04 iex) | -4.0% | 95.92 | 96.01 / 92.11-96.01 | 3.38 (3.5%) | 89.94-106.44 | -2.9% / -1.4% | -0.7% | 3.8M |
