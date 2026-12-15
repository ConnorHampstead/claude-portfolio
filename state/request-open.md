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

# Pre-market brief: Tuesday 2026-12-15, 09:05 ET (15:05 Stockholm, ET +6h)

**Summary:** I'm placing no new orders this morning. The best long I found is NET, and whether to buy it depends on how its gap behaves after the open, so section 7 hands it to the 10:05 review with exact levels. The best short is PFE, and it doesn't pay at any target its history supports. LYFT and the resting BA sell stop stay as they are.

### 1. Tape

**What happened:**
- Monday's tech-led open failed. The S&P 500, Nasdaq and Dow each closed down more than 1% (S&P at 6,984.58), and NVDA closed at 123.62, its lowest since May 2025.
- Futures are bouncing about half of that this morning: S&P +0.5%, Nasdaq-100 +0.7% (CNBC, 09:03 ET). The bounce rests mainly on Oracle (ORCL), which is +5.3% to 103.84.
- November PPI printed at 08:30:
  - Headline −0.1% m/m, as Dow Jones expected.
  - Core +0.4% against 0.2% expected; +4.9% y/y.
  - Headline +5.7% y/y.
  - Futures barely moved on it.

**The backdrop:**
- The Fed raised rates on Dec 9 to 4.00–4.25% and projects two or three more hikes in 2027.
- Polymarket had a January hike at 77% before this print, and a hot core number only firms that up.
- The 10-year is about 4.875%.
- WTI is down about 12.6% over the month, and energy names are breaking their 20-day lows.

**Regime and edge:** This is a downtrend in which rallies fail. SPY is 6.7% under its 50-day average, and Monday's rally reversed. The structural edge is on the short side. Today's opening bounce is driven by single stocks (ORCL, NET, TSLA), and I don't treat it as a regime change until a rally holds into a close.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 06:45 | 12:45 | Pfizer 2027 guidance (Business Wire) | Revenue $58–61B, adjusted EPS $2.70–2.90 vs about $2.95 LSEG consensus; PFE −2.0% pre-market | PFE (passed) |
| 08:30 | 14:30 | November PPI | Headline −0.1% m/m (cons. −0.1/−0.2%); core +0.4% (cons. +0.2%); 5.7% y/y. Muted futures reaction | All |
| 08:30 | 14:30 | Empire State, December | **Not verified.** I couldn't find the print | All |
| 08:30 | 14:30 | PFE investor call | — | PFE |
| Unverified | — | Fed Governor Bowman speech (TradingKey lists it today) | **Time not verified** | All |
| All day | — | G20 Miami, day 2. Trump–Xi bilateral dinner tonight after the close. The White House says "no major announcements expected"; the Busan truce extension is the likely deliverable | — | **BA**; a China order headline is invalidation (a) |
| All day | — | Anthropic (ANT) first lock-up expiry begins | — | — |
| Wed 08:30 | Wed 14:30 | November retail sales | — | All, ambient risk |
| Wed 10:00 | Wed 16:00 | NAHB | Consensus 30–33 (per yesterday's review) | — |
| Thu | — | MU earnings (per yesterday's review; **not re-verified today**) | — | Memory names |
| Dec 23 | — | PCE, Q3 GDP (third estimate) | — | — |

### 3. Open positions and resting entries

**LYFT short (session 6 of 10): hold.**
- Invalidation not met. This session's search found no takeover approach, no new or expanded AV partnership, no guidance raise and no new upgrade after Dec 8.
- The Morgan Stanley price-target raise to $20 is from the same Dec 8 news cycle as the MoffettNathanson downgrade, so it isn't new.
- Last 14.96 against a stop at 16.70 and a target at 13.25. The bracket stands.

**BA resting sell stop at 149.81 (stop 156.10, target 137.23): keep.**
- Pre-market is 151.79, so the trigger is still below the market.
- None of the three invalidation conditions has happened:
  - (a) No China order. The dinner is tonight, and the White House is guiding to no major announcements.
  - (b) The seal has not passed validation. GE is pursuing an alternative design, and no result has been reported.
  - (c) I found no BA upgrade.
- The bear case still holds. A securities class action over 737 production statements was filed, and the job cuts (about 835 in Washington state) were reported Dec 14.
- If BA trades back above 155.56 before it fills, the failed breakdown means the thesis is wrong (see section 7).

### 4. New plays

None placed this morning. NET is a conditional plan for the review (section 7). On this morning's numbers, no candidate clears positive expected value at the calibration my record supports:
- My stated 35–40% has come in at 29%.
- The base rate is 33% of 227 brackets.

### 5. Both sides

**Best long: NET (Cloudflare). Conditional, handed to the review.**
- **Catalyst (verified, company announcement Dec 14 after the close, via Investing.com):**
  - A seven-year deal worth more than $8.6B with an unnamed US AI lab: $7.9B of CPU compute plus more than $750M of cloud services, above $1.2B a year on average.
  - For scale, FY26 revenue guidance is about $2.99B.
  - $2.3B of incremental capex, funded from $5.1B of cash. FY26 guidance is unchanged.
  - Today Baird raised its target to $425 and BTIG to $430, and Mizuho reiterated $415. RBC cut to $350 on peer multiple compression.
  - The Jefferies upgrade to Buy with a $500 target was **Dec 11, not today**, and NET fell 6.5% that day.
- **Price and move:** NET was 327.68 at 09:00 (IEX), +5.2% on the prior close of 311.54. That is about 0.6 ATR (ATR 26.35, 8.5%), so most of an ATR-scale move is still available.
  - Over the past week it fell from about 376 (Dec 8 close) to 309 on an unverified breach rumour and the software selloff.
- **Next earnings:** about 2027-02-04. That is an Earnings Whispers estimate, not a company announcement. It is outside the rule 8 window.
- **Morning reference levels (passed):** limit 318, stop 291.50, target 371 (2.0R), P(target first) 0.33.
  - Value: 0.33 × 2 − 0.67 = −0.01R, so it's a pass as a morning order. A limit fill would come on a gap fade, the adverse selection behind ROST and ANET.

**Best short: PFE. Passed.**
- **Catalyst (verified, Pfizer release, 06:45 ET today):**
  - 2027 EPS guidance of $2.70–2.90 against a $2.95 consensus.
  - Revenue guidance of $58–61B, with about $5B lost to products losing exclusivity.
  - Pfizer assumes no 2027 buybacks.
- **Price and move:** 27.39 pre-market (−2.0%, about 0.9 ATR), just above its 20-day low of 27.31.
- **Why it fails:** the near-identical analog is Dec 16, 2025, a guidance miss of the same size. PFE fell 3.4% on the day and about 5.9% over the following week, then rebounded.
  - Here that would mean about 26.30. Measured from a 27.20 entry with a 27.98 stop, that is only about 1.2R.
  - A 2R target near 25.6 needs more than the analog delivered.
- **Levels (passed):** sell stop 27.20, stop 27.98, target 25.95 (1.6R), P(target first) 0.28. Value −0.27R. A dividend payer at a low-volatility floor is a poor short at those odds.
- **Next earnings:** about early February 2027, inferred from the Feb 3, 2026 pattern. Not verified.

### 6. Passing on

- **NET long (morning version):**
  - Levels: limit 318, stop 291.50, target 371, P 0.33.
  - Reason: −0.01R value. In a tape where Monday's rally failed, how the gap behaves at the open is the deciding fact, so it goes to the review.
- **PFE short:**
  - Levels: sell stop 27.20, stop 27.98, target 25.95, P 0.28.
  - Reason: the analog drift supports only about 1.2R.
- **ORCL short (fading the gap):**
  - Levels: sell stop 98.40 (gap filled), stop 104.50, target 86.20 (2R), P 0.24.
  - Fundamentals are mixed:
    - Positives: revenue $22.1B (+38%), EPS $2.04 against $1.89 expected, and Q3 guided to 36–40% growth.
    - Negatives: remaining performance obligations (RPO, the contract backlog) fell to $638B against about $692B expected, capex was $31B against $19.7B, and free cash flow was −$24.4B. Citizens cut its target from $285 to $205.
  - Shorting into a positive first reaction with no clean level is a narrative, not a setup. I'm not taking the long either: the backlog shrank quarter on quarter.
- **XLE short:**
  - Levels: sell stop 57.40, stop 59.40, target 53.40 (2R), P 0.27.
  - It is already below its 20-day low (57.71 against 58.20) and down 6.7% in five days, with no dated catalyst beyond "oversupply" commentary. Late in the move, with no source.
- **TSLA long:**
  - Levels: limit 362.50 (gap fill), stop 342.00 (under the 20-day low of 343.60), target 403.50 (2R), P 0.30.
  - The EU approval of its Assisted Driving rollout comes from the CNBC live blog only; I couldn't find the vote record. It is +2.6% today after +3.8% Monday, about 1.1 ATR in two days, and the move is driven by narrative.
- **Memory names (MU, SNDK and others):** MU reports Thursday (from yesterday's review, inside 7 days). No levels.
- **ANT (Anthropic) lock-up short:** the expiry is known and dated, but I have no verified ATR or range for the stock. No levels.
- **CMCSA +2.5%:** I couldn't find a dated reason. No levels.

### 7. For the post-open review

**NET long. Act only if all of these hold at about 10:05 ET:**
1. Last price between 318 and 330.
2. The session low is above 311.54. The gap held and did not fill.
3. QQQ is above its 631.80 prior close, so the market is not reversing as it did Monday.
4. No new company-specific negative news, such as confirmation of the breach rumour.

**If all four hold:**

| Item | Level |
|---|---|
| Entry | Buy limit at the last price |
| Stop | 298.50: under 300 and the Dec 11 close of 309.36, at least 1 ATR from any entry of 325 or higher. If the entry is below 325, use 291.50 instead. |
| Target | Entry + 2 × (entry − stop). From 325 that is 378, just below the pre-rumour Dec 8 close of about 376–384. |
| Conviction / tier | 3 at the 0.5% tier: an 8.5%-ATR name, bought against the tape |
| P(target first) | 0.34 |
| Earnings date | 2027-02-04 (estimate) |
| Invalidation | (a) Cloudflare confirms a security breach. (b) The AI customer contract is cancelled or reduced. (c) A broker downgrades NET after Dec 15. |

**Otherwise:**
- **NET above 330:** pass. That is chasing, and a 2R target would sit above the 384–389 highs.
- **Gap filled, or QQQ red:** pass, and keep the morning shadow levels.

**BA:**
- If BA trades above 155.56 before 10:05 without filling, cancel the 149.81 sell stop.
- Otherwise leave it. Tonight's Trump–Xi dinner is the one risk to the thesis that sits on the calendar, and it is already priced into the 0.5% tier.

**LYFT:** no action.

### 8. Book state

- **If BA fills:**
  - Gross about 20% of equity (LYFT −8%, BA about −12%; cap 150%). Net about −20% (cap ±100%).
  - Industrials net about −12 to −20% depending on LYFT's classification (cap 40%).
  - Risk at stake 1.01% (cap 4%), 2 of 8 slots. The daily loss limit isn't triggered (session −0.05%).
- **If the review adds NET at 0.5%:** about 1.5% at risk, 3 of 8 slots, and gross about 50% if NET is near the 50% notional ceiling. NET's notional is roughly 0.5% ÷ (stop distance ÷ entry). A 26.5-point stop on 325 is 8.2%, so about 6% of equity.

```json
{
  "date": "2026-12-15",
  "no_trade": true,
  "session_note": "Downtrend regime (Fed hiking, core PPI +0.4% vs 0.2%, Monday's rally failed into a >1% loss); futures +0.5% on ORCL. No morning order clears positive EV at my calibrated base rate. NET long is handed to the 10:05 review: act only if NET is 318-330, the session low holds above 311.54 and QQQ is above 631.80. LYFT held; BA sell stop 149.81 kept.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "NET",
      "direction": "long",
      "entry_type": "limit",
      "entry": 318.00,
      "stop": 291.50,
      "targets": [371.00],
      "p_target_first": 0.33,
      "earnings_date": "2027-02-04",
      "reason": "Record $8.6B/7yr AI compute deal (announced Dec 14 after the close) plus Baird/BTIG target raises, but a morning limit fills only on a gap fade in a tape where Monday's rally failed; EV about -0.01R. Conditional version handed to the post-open review."
    },
    {
      "ticker": "PFE",
      "direction": "short",
      "entry_type": "stop",
      "entry": 27.20,
      "stop": 27.98,
      "targets": [25.95],
      "p_target_first": 0.28,
      "reason": "2027 EPS guidance of $2.70-2.90 vs $2.95 consensus (Pfizer release, 06:45 ET Dec 15) is a real catalyst, but the Dec 2025 analog drifted only about 6% (to about 26.30, about 1.2R). A 1.6R target needs more than precedent; EV -0.27R."
    },
    {
      "ticker": "ORCL",
      "direction": "short",
      "entry_type": "stop",
      "entry": 98.40,
      "stop": 104.50,
      "targets": [86.20],
      "p_target_first": 0.24,
      "reason": "FQ2 mixed: beat on revenue/EPS, but RPO $638B vs about $692B expected, capex $31B vs $19.7B, FCF -$24.4B. Fading a +5% first reaction with no structural level is narrative, not setup."
    },
    {
      "ticker": "XLE",
      "direction": "short",
      "entry_type": "stop",
      "entry": 57.40,
      "stop": 59.40,
      "targets": [53.40],
      "p_target_first": 0.27,
      "reason": "Energy broke its 20-day lows (XLE 57.71 vs 58.20; XOM, CVX, COP too), but it is -6.7% in 5 days with no dated catalyst beyond oversupply commentary. Late in the move."
    },
    {
      "ticker": "TSLA",
      "direction": "long",
      "entry_type": "limit",
      "entry": 362.50,
      "stop": 342.00,
      "targets": [403.50],
      "p_target_first": 0.30,
      "reason": "EU Assisted Driving approval reported by the CNBC live blog only, vote record not found. Already +3.8% Monday and +2.6% pre-market (about 1.1 ATR); narrative-driven, single-sourced."
    }
  ]
}
```

Sources:
- [CNBC live updates, Dec 14–15](https://www.cnbc.com/2026/12/14/stock-market-today-live-updates.html)
- [TradingView/Stocktwits: futures climb on Oracle ahead of PPI](https://www.tradingview.com/news/stocktwits:cdf8f7b6c094b:0-dow-s-p-500-nasdaq-futures-climb-overnight-as-oracle-results-lift-sentiment-ahead-of-ppi-data-orcl-nflx-nvax-usar-stocks-in-focus/)
- [TipRanks: Oracle lifts futures ahead of PPI](https://www.tipranks.com/news/oracle-earnings-lift-u-s-stock-futures-ahead-of-november-ppi-report)
- [Invezz: 5 things to know, Dec 15](https://invezz.com/news/2026/12/15/dow-futures-rise-ahead-of-us-ppi-data-5-things-to-know-before-wall-street-opens/)
- [TradingKey: futures rise ahead of PPI](https://www.tradingkey.com/analysis/stocks/us-stocks/262349594-stock-ppi-orcl-spacex-pre-ant-tsla-tradingkey)
- [PremarketDaily: November PPI −0.1%, core +0.4%](https://premarketdaily.com/2026/12/15/november-ppi-falls-0-1-as-gasoline-slides-but-core-producer-prices-rise-0-4/)
- [BLS PPI](https://www.bls.gov/ppi/)
- [Schwab: Fed hikes rates](https://www.schwab.com/learn/story/fomc-meeting)
- [Kiplinger: December Fed meeting](https://www.kiplinger.com/investing/live/december-fed-meeting-2026-updates-and-commentary)
- [Investing.com: Why is Boeing stock sliding](https://www.investing.com/news/stock-market-news/why-is-boeing-stock-sliding-today-93CH-5085171)
- [Motley Fool: Why Boeing stock dropped Monday](https://www.fool.com/investing/2026/12/14/why-boeing-stock-dropped-on-monday/)
- [CNBC: Boeing to cut 800+ workers](https://cnbc.com/2026/12/14/boeing-to-cut-more-than-800-workers-in-washington-state.html)
- [Benzinga: Boeing shares rise overnight (page not readable)](https://www.benzinga.com/markets/equities/26/12/64148644/boeing-shares-rise-overnight-ge-777x-engine-redesign)
- [Aviation A2Z: GE revises GE9X seal fix](https://aviationa2z.com/index.php/2026/12/14/ge-aerospace-revises-ge9x-engine-seal-fix-for-777x/)
- [The Air Current: 777X Plan B engine fix](https://theaircurrent.com/aircraft-development/boeing-777x-midseal-ge-ge9x-delay-plan-b-fix/)
- [SCMP: no announcements expected at Trump–Xi Miami meeting](https://scmp.com/news/us/diplomacy/article/3377852/no-announcements-expected-trump-xi-miami-meeting-g20-white-house-says)
- [SCMP: Xi lands in Miami](https://scmp.com/news/us/article/3377911/xi-jinping-lands-miami-g20-fourth-trump-meeting-takes-centre-stage)
- [GVWire: Trump to host Xi for dinner](https://gvwire.com/2026/12/12/trump-to-host-xi-for-dinner-at-end-of-g20-summit/)
- [Stocktwits: Lyft mixed analyst reactions](https://stocktwits.com/news-articles/markets/equity/lyft-stock-draws-mixed-analyst-reactions-morgan-stanley-raises-price-target-moffett-nathanson-downgrades-shares-to-sell/cN50sZnR9H1)
- [Zacks: Lyft since Q3 earnings](https://zacks.com/stock/news/3026692/lyft-shares-decline-4-2-since-third-quarter-2026-earnings-release)
- [Investing.com: Cloudflare rises on $8.6B deal](https://www.investing.com/news/stock-market-news/cloudflare-stock-rises-4-on-86-billion-ai-infrastructure-deal-5085932)
- [GuruFocus: Cloudflare lands $8.6B AI deal](https://www.gurufocus.com/news/9256682/cloudflare-lands-massive-86-billion-ai-deal-as-shares-jump-5)
- [Investing.com: Baird raises NET target to $425](https://www.investing.com/news/analyst-ratings/baird-raises-cloudflare-stock-price-target-to-425-on-86b-ai-deal-93CH-5087281)
- [Investing.com: Mizuho reiterates NET](https://www.investing.com/news/analyst-ratings/mizuho-reiterates-cloudflare-stock-rating-after-86b-ai-deal-93CH-5087081)
- [Investing.com: Citizens reiterates NET](https://www.investing.com/news/analyst-ratings/cloudflare-stock-rating-reiterated-by-citizens-on-86b-ai-deal-93CH-5087003)
- [TIKR: Jefferies upgrade to $500](https://www.tikr.com/blog/jefferies-just-upgraded-cloudflare-with-a-500-target-heres-what-changed)
- [Beinsure: NET falls despite Jefferies upgrade](https://beinsure.com/news/cloudflare-stock-falls-despite-jefferies-upgrade/)
- [Trefis: Why did Cloudflare stock fall (Dec 10)](https://www.trefis.com/stock/net/articles/633707/why-did-cloudflare-stock-fall/2026-12-10)
- [247 Wall St: crypto rumour knocks 7% off NET](https://247wallst.com/investing/2026/12/10/a-crypto-rumor-just-knocked-7-off-cloudflare-stock/)
- [Earnings Whispers: NET](https://www.earningswhispers.com/stocks/NET)
- [StockTitan: Pfizer 2027 guidance release](https://www.stocktitan.net/news/PFE/pfizer-reaffirms-full-year-2026-guidance-and-provides-full-year-2027-pzeca751bhyh.html)
- [SEC: Pfizer 8-K exhibit](https://www.sec.gov/Archives/edgar/data/78003/000007800326000139/pfe-12152026xexh99.htm)
- [Investing.com: Pfizer 2027 guidance](https://www.investing.com/news/company-news/pfizer-issues-2027-guidance-sees-revenue-drop-on-patent-losses-93CH-5087115)
- [Unusual Whales: Pfizer 2027 EPS below LSEG](https://unusualwhales.com/news/pfizer-2027-guidance-adjusted-eps-below-estimates-2026-12-15)
- [Yahoo/Motley Fool: Pfizer falls on 2026 guidance (Dec 2025 analog)](https://finance.yahoo.com/news/stock-market-today-dec-16-230341600.html)
- [Business Wire: Pfizer Q4 2025 results (Feb 3, 2026)](https://www.businesswire.com/news/home/20260203145333/en/)
- [Investing.com: Citizens cuts Oracle target](https://www.investing.com/news/analyst-ratings/oracle-stock-price-target-cut-by-citizens-to-205-on-rpo-miss-capex-surge-93CH-5086986)
- [TipRanks: what analysts say about Oracle](https://www.tipranks.com/news/oracle-beats-q2-expectations-what-are-analysts-saying-about-orcl-stock)
- [CoinCentral: Oracle up after earnings](https://coincentral.com/oracle-orcl-stock-up-after-earnings-as-revenue-climbs-38-to-22-1b/)
- [Arbiterz: oil prices today](https://arbiterz.com/oil-prices-today-wti-drops-to-76-63-brent-slips-to-83-45)
- [OilPriceAPI](https://www.oilpriceapi.com/oil-prices-today)
- [Stocktwits: Tesla ahead of EU vote](https://stocktwits.com/news-articles/markets/equity/tesla-receives-boost-ahead-of-eu-vote-after-french-transport-minister-backs-fsd/cN54zBzR9sc)
- [Electrek: EU delays Tesla FSD vote to December](https://electrek.co/2026/09/25/eu-delays-tesla-fsd-vote-december-tcmv-agenda/)
- [Continuum Economics: December Empire State](https://continuumeconomics.com/a/53b44fdd/us-december-empire-state-manufacturing-survey-correction-from-strong-november)
- [Fed: Bowman speeches](https://federalreserve.gov/newsevents/speech/bowman20261110a.htm)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-15. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,833.55**
- Cash: $111,855.20
- Session P&L so far: +0.28% (new entries are blocked at -3.0%)
- Gross exposure: $20,306 (20% of equity, cap 150%)
- Net exposure: $-20,306 (-20%, cap +/-100%)
- Risk at stake (entry to stop): $1,042 (1.00% of equity, cap 4.0%) — 3.00% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| LYFT | short | 559 | 15.76 | 14.35 | +788 (+8.9%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **LYFT**, opened 2026-12-08 (session 6 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.81 | stop | 156.10 | 137.23 | 2026-12-14 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 198 | 56 | 119 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 87 | 32% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 228 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.222.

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
| LYFT | 14.36 (10:05 iex) | -3.4% | 14.86 | 14.86 / 14.32-14.91 | 0.81 (5.5%) | 14.63-18.25 | -10.1% / -10.8% | -10.2% | 11.6M |
| BA | 151.73 (10:05 iex) | +0.4% | 151.17 | 151.40 / 151.08-153.39 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 697.57 (10:05 iex) | +0.0% | 697.43 | 701.14 / 696.98-701.89 | 11.57 (1.7%) | 686.75-749.82 | -3.5% / -6.7% | -3.3% | 60.9M |
| QQQ | 634.39 (10:05 iex) | +0.4% | 631.80 | 637.32 / 632.94-639.23 | 16.04 (2.5%) | 606.23-676.49 | -2.6% / -7.9% | -1.9% | 55.8M |
| IWM | 259.99 (10:05 iex) | +0.0% | 259.87 | 261.09 / 259.99-261.59 | 4.69 (1.8%) | 255.28-277.13 | -3.2% / -5.0% | -3.9% | 26.8M |
| DIA | 483.78 (10:03 iex) | -0.3% | 485.31 | 486.70 / 483.20-486.90 | 7.20 (1.5%) | 479.40-522.50 | -3.3% / -5.3% | -3.8% | 3.3M |
| TLT | 82.12 (10:04 iex) | -0.3% | 82.34 | 82.11 / 81.94-82.13 | 0.77 (0.9%) | 78.92-82.48 | +2.1% / +2.9% | +2.1% | 38.6M |
| GLD | 338.16 (10:04 iex) | +0.8% | 335.36 | 337.44 / 336.89-339.10 | 7.69 (2.3%) | 313.96-356.53 | -0.9% / -6.6% | -3.2% | 11.0M |
| USO | 128.44 (10:03 iex) | -0.9% | 129.57 | 128.44 / 128.25-129.14 | 4.16 (3.2%) | 126.79-146.56 | -5.8% / -12.2% | -4.4% | 3.0M |
| SMH | 416.19 (10:05 iex) | +0.3% | 414.88 | 417.14 / 415.11-422.65 | 22.46 (5.4%) | 393.88-479.96 | -5.7% / -17.4% | -2.0% | 11.3M |
| XLK | 153.36 (10:04 iex) | +0.1% | 153.19 | 154.38 / 153.08-155.21 | 5.18 (3.4%) | 148.09-169.31 | -4.2% / -12.2% | -2.6% | 15.6M |
| XLF | 53.33 (10:05 iex) | -0.6% | 53.66 | 53.65 / 53.32-53.67 | 0.90 (1.7%) | 53.66-58.81 | -4.4% / -4.5% | -4.6% | 42.2M |
| XLE | 58.09 (10:05 iex) | -0.3% | 58.28 | 57.55 / 57.46-58.42 | 1.26 (2.2%) | 58.20-64.69 | -5.6% / -9.3% | -6.7% | 30.9M |
| XLV | 177.05 (10:04 iex) | -0.8% | 178.40 | 179.09 / 176.81-179.14 | 3.12 (1.7%) | 176.71-191.33 | -2.2% / -1.3% | -3.7% | 12.5M |
| XLI | 161.74 (10:04 iex) | -0.3% | 162.15 | 162.67 / 161.74-163.25 | 3.12 (1.9%) | 155.70-173.03 | -1.9% / -2.9% | -2.9% | 9.2M |
| XLY | 115.92 (10:05 iex) | +0.4% | 115.43 | 116.91 / 115.81-117.08 | 2.12 (1.8%) | 112.03-121.82 | -2.0% / -0.9% | -1.6% | 8.4M |
| XLP | 88.94 (10:05 iex) | -0.1% | 89.05 | 89.12 / 88.94-89.37 | 1.38 (1.6%) | 88.88-93.75 | -2.4% / -0.0% | -3.7% | 19.4M |
| XLU | 42.44 (10:05 iex) | +0.7% | 42.15 | 42.19 / 42.19-42.58 | 0.64 (1.5%) | 41.77-44.91 | -3.1% / -1.8% | -4.6% | 23.3M |
| XLB | 48.91 (10:05 iex) | -0.4% | 49.10 | 49.18 / 48.92-49.33 | 1.02 (2.1%) | 48.21-52.96 | -3.5% / -4.1% | -5.1% | 12.6M |
| XLRE | 43.92 (10:05 iex) | +0.9% | 43.54 | 43.80 / 43.71-44.16 | 0.60 (1.4%) | 42.40-44.78 | -0.3% / +1.0% | -1.5% | 7.6M |
| XLC | 109.46 (10:04 iex) | +0.6% | 108.85 | 109.83 / 109.28-109.86 | 2.50 (2.3%) | 99.75-112.22 | +1.2% / +1.3% | -1.0% | 6.7M |
| KRE | 61.34 (10:05 iex) | -0.3% | 61.55 | 61.50 / 61.33-61.74 | 1.41 (2.3%) | 61.51-73.02 | -9.2% / -12.0% | -6.3% | 22.7M |
| XHB | 97.77 (10:05 iex) | -0.5% | 98.25 | 98.57 / 97.86-98.99 | 2.54 (2.6%) | 96.34-104.66 | -2.9% / -1.6% | -3.8% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 330.99 (10:05 iex) | -0.5% | 332.67 | 332.49 / 330.24-333.38 | 6.98 (2.1%) | 331.28-359.50 | -4.7% / -3.8% | -4.8% | 42.6M |
| MSFT | 431.32 (10:05 iex) | +0.7% | 428.19 | 434.07 / 430.93-436.30 | 14.96 (3.5%) | 427.95-526.93 | -10.3% / -15.8% | -6.6% | 27.7M |
| NVDA | 122.58 (10:05 iex) | -0.8% | 123.62 | 123.12 / 122.02-123.56 | 8.42 (6.8%) | 123.54-171.23 | -13.9% / -32.2% | -5.5% | 335.1M |
| AMZN | 255.56 (10:05 iex) | +0.9% | 253.28 | 257.91 / 255.17-259.52 | 7.82 (3.1%) | 235.96-274.00 | -1.0% / -1.3% | -0.8% | 43.3M |
| GOOGL | 267.67 (10:05 iex) | +0.4% | 266.59 | 268.84 / 266.88-270.32 | 9.58 (3.6%) | 262.07-301.45 | -5.1% / -12.1% | -7.4% | 37.8M |
| META | 668.36 (10:04 iex) | +1.4% | 659.14 | 674.81 / 665.62-678.41 | 26.75 (4.1%) | 558.25-692.65 | +4.8% / +1.0% | +1.4% | 15.3M |
| TSLA | 375.82 (10:05 iex) | +3.7% | 362.57 | 375.83 / 369.60-379.02 | 19.05 (5.3%) | 343.60-430.50 | -5.3% / -5.1% | -1.5% | 36.0M |
| AVGO | 353.53 (10:05 iex) | +1.6% | 348.12 | 352.53 / 350.92-359.22 | 18.14 (5.2%) | 278.00-369.26 | +6.5% / +4.1% | +12.2% | 32.6M |
| AMD | 407.63 (10:05 iex) | -0.2% | 408.50 | 410.35 / 406.56-420.47 | 32.44 (7.9%) | 370.40-555.01 | -8.8% / -19.5% | -4.7% | 35.4M |
| ORCL | 107.57 (10:05 iex) | +9.1% | 98.60 | 103.03 / 101.58-109.42 | 5.76 (5.8%) | 92.27-123.14 | -6.5% / -18.1% | +4.0% | 32.9M |
| NFLX | 58.58 (10:05 iex) | -1.4% | 59.41 | 59.55 / 58.55-59.58 | 2.11 (3.5%) | 56.56-62.98 | -0.4% / -6.7% | +0.7% | 39.1M |
| CRM | 162.24 (10:05 iex) | -1.4% | 164.50 | 164.94 / 161.30-165.71 | 8.47 (5.1%) | 163.75-219.20 | -11.5% / -22.8% | -8.7% | 9.5M |
| JPM | 292.09 (10:05 iex) | -0.7% | 294.09 | 291.45 / 291.27-293.98 | 7.32 (2.5%) | 292.86-346.52 | -7.3% / -10.7% | -6.6% | 7.8M |
| GS | 773.38 (10:04 iex) | -0.6% | 778.32 | 778.75 / 773.38-784.53 | 23.64 (3.0%) | 768.19-903.64 | -5.3% / -9.9% | -2.9% | 2.6M |
| BAC | 44.10 (10:05 iex) | -0.4% | 44.26 | 44.13 / 43.95-44.35 | 1.06 (2.4%) | 44.20-50.56 | -6.7% / -10.8% | -4.9% | 42.0M |
| XOM | 149.85 (10:04 iex) | -0.9% | 151.23 | 148.49 / 148.24-150.39 | 3.31 (2.2%) | 150.72-170.25 | -5.8% / -9.9% | -6.7% | 13.9M |
| CVX | 195.45 (10:04 iex) | -0.7% | 196.88 | 193.81 / 193.17-196.35 | 4.37 (2.2%) | 196.49-218.22 | -6.2% / -8.4% | -7.1% | 8.0M |
| LLY | 1,358.26 (10:05 iex) | -0.4% | 1,363.35 | 1,366.59 / 1,347.54-1,371.00 | 36.70 (2.7%) | 1,341.46-1,475.25 | -2.1% / +2.0% | -4.6% | 3.1M |
| UNH | 340.66 (10:05 iex) | +0.2% | 339.82 | 341.14 / 338.25-342.50 | 9.52 (2.8%) | 317.09-412.53 | -3.8% / -10.5% | -5.2% | 8.3M |
| JNJ | 257.29 (10:04 iex) | -0.9% | 259.54 | 260.00 / 256.58-260.00 | 6.27 (2.4%) | 253.52-288.81 | -3.4% / -2.6% | -3.1% | 8.3M |
| WMT | 122.46 (10:05 iex) | -0.1% | 122.60 | 122.98 / 122.24-123.18 | 2.54 (2.1%) | 122.01-132.93 | -3.7% / +0.1% | -2.3% | 23.9M |
| COST | 1,031.57 (10:05 iex) | -0.5% | 1,036.56 | 1,038.42 / 1,028.86-1,038.73 | 18.58 (1.8%) | 1,031.00-1,118.45 | -3.9% / +1.8% | -5.5% | 2.6M |
| HD | 336.85 (10:05 iex) | -0.8% | 339.63 | 340.01 / 336.85-340.01 | 7.86 (2.3%) | 328.15-363.36 | -2.4% / +2.9% | -3.6% | 4.9M |
| CAT | 537.27 (10:04 iex) | +1.0% | 532.20 | 534.95 / 534.81-544.65 | 20.97 (3.9%) | 508.11-604.67 | -4.7% / -16.7% | -5.6% | 3.5M |
| BA | 151.73 (10:05 iex) | +0.4% | 151.17 | 151.40 / 151.08-153.39 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |
| DAL | 82.12 (10:03 iex) | +0.5% | 81.72 | 83.38 / 81.97-83.61 | 3.00 (3.7%) | 78.04-88.10 | -1.7% / -1.0% | +1.4% | 5.1M |
| UAL | 110.11 (10:04 iex) | +1.2% | 108.84 | 111.54 / 109.83-112.00 | 4.76 (4.4%) | 98.68-114.00 | +2.2% / +2.1% | +6.7% | 4.4M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| NET | 326.91 (10:05 iex) | +4.9% | 311.54 | 330.30 / 313.37-331.86 | 26.35 (8.5%) | 265.74-389.00 | -2.8% / -1.1% | -14.0% | 5.5M |
| ARM | 158.20 (10:04 iex) | +4.1% | 151.90 | 153.85 / 153.85-162.83 | 12.17 (8.0%) | 143.55-191.65 | -9.0% / -24.9% | -1.3% | 5.8M |
| WDC | 327.22 (10:04 iex) | +3.8% | 315.35 | 317.91 / 316.50-328.06 | 23.05 (7.3%) | 244.64-344.62 | +5.1% / -5.0% | +5.5% | 6.5M |
| SHOP | 169.69 (10:05 iex) | +3.3% | 164.23 | 166.29 / 165.76-171.05 | 8.68 (5.3%) | 122.83-167.85 | +15.1% / +6.3% | +11.7% | 12.5M |
| MRVL | 152.40 (10:05 iex) | +3.3% | 147.51 | 150.06 / 150.06-154.78 | 11.12 (7.5%) | 117.80-165.76 | +1.6% / -21.9% | +0.5% | 28.8M |
| DLR | 164.81 (10:05 iex) | +3.2% | 159.66 | 163.14 / 162.88-166.58 | 4.90 (3.1%) | 159.43-179.84 | -4.6% / -7.7% | -3.3% | 2.5M |
| CEG | 243.22 (10:05 iex) | +3.2% | 235.70 | 236.93 / 236.67-245.76 | 10.91 (4.6%) | 225.43-280.67 | -4.9% / -9.6% | -3.1% | 3.8M |
| MU | 760.29 (10:05 iex) | +2.8% | 739.65 | 757.78 / 755.85-775.40 | 61.41 (8.3%) | 548.13-806.34 | +6.2% / -8.9% | +9.1% | 38.7M |
| PFE | 26.93 (10:05 iex) | -3.7% | 27.96 | 27.29 / 26.79-27.77 | 0.62 (2.2%) | 27.31-29.40 | -1.1% / -2.6% | -3.3% | 31.0M |
| MRNA | 219.74 (10:05 iex) | -3.3% | 227.18 | 231.24 / 220.30-233.43 | 16.63 (7.3%) | 189.98-271.39 | -1.3% / +0.2% | -12.1% | 8.8M |
| SNAP | 5.21 (10:05 iex) | -3.1% | 5.37 | 5.28 / 5.17-5.32 | 0.33 (6.2%) | 4.53-6.00 | +1.5% / -4.4% | +0.9% | 39.4M |
| MSTR | 57.29 (10:05 iex) | -3.0% | 59.05 | 58.52 / 57.26-58.85 | 6.58 (11.1%) | 59.00-105.79 | -23.5% / -48.7% | -9.3% | 34.7M |
| HUBS | 166.50 (09:58 iex) | -2.9% | 171.45 | 171.77 / 166.41-172.00 | 10.59 (6.2%) | 166.71-233.88 | -12.3% / -20.6% | -8.1% | 1.3M |
| LULU | 90.89 (10:05 iex) | -2.9% | 93.58 | 94.17 / 90.88-94.26 | 4.84 (5.2%) | 91.44-112.81 | -8.5% / -8.4% | -3.4% | 4.0M |
| ACN | 227.77 (10:05 iex) | -2.6% | 233.94 | 234.46 / 226.07-234.46 | 11.20 (4.8%) | 216.13-265.05 | -1.6% / -1.5% | -5.7% | 4.6M |
| COIN | 92.40 (10:04 iex) | -2.4% | 94.69 | 93.87 / 92.40-94.40 | 7.57 (8.0%) | 90.32-122.99 | -9.2% / -31.3% | -3.9% | 10.7M |
