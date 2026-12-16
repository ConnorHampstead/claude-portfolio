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

I'm adding no new trades this morning. The existing book stays as it is (BA short, LYFT short, NET resting buy limit), and the one strong long, JBL, goes to the post-open review with set conditions.

# Pre-market brief: Wednesday 2026-12-16
*Written 09:05 ET (15:05 Stockholm, ET +6h). The cash session opens at 09:30 ET (15:30 Stockholm).*

### 1. Tape

**Overnight:**
- Tuesday was another down day. The S&P fell 1.3%, and SPY closed at 688.57, 1.8 points above its 20-day low of 686.75.
- Futures are bouncing, led by chips:
  - SPY 692.61 (+0.6%), QQQ 634.85 (+1.3%), SMH +3.6%.
  - DIA is flat and IWM is up 0.4%, so the rally is narrow.
  - AMD +6.5%, KLAC +6.1%, ARM +6.2%, MU +5.2%.

**Why chips are up:**
- After Tuesday's Trump–Xi dinner at Doral, Xinhua said both sides "agreed to cooperate in the chip sector." Trump said the US is "prepared to export more chips."
- There are no details on licences, products or timing. The tariff truce was not extended and still expires on January 10.
- On Dec 15, Reuters reported that Nvidia had paused shipments to China of chips US rules still allow. That news is still unresolved.

**The regime is a downtrend under a Fed that is hiking:**
- Tuesday's core PPI rose 0.4% and the Empire State index came in at 15.9, with prices paid at 58.
- CME FedWatch put the odds of a January hike at about 83%, as cited by Swingfolio from Reuters.
- The dollar index is about 106.4, near a 21-month high. The VIX is about 24.5.

**Today's data:** retail sales were flat on the headline, as expected. Excluding gasoline stations they rose 0.5%, and excluding autos and gasoline 0.7%. That is firm underlying demand, which is hawkish at the margin. TLT is down 0.8%.

**Edge:** still short on the multi-day horizon. This rally rests on a statement with no details, and Monday's and Tuesday's opens both faded. Today does not justify chasing either way.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 06:43 approx. | 12:43 | UNH 2027 outlook details and investor day (08:00) | Guidance was filed Dec 15: 2027 revenue above $457B against $463.3B consensus; adjusted EPS above $23.50 against $23.45. UNH −1.2% after hours, now −3.5% at 325.85 | UNH (passed) |
| Before the open | — | Jabil fiscal Q1 2027 | Core EPS $4.96 vs $4.05; revenue $12.5B vs $10.89B. FY27 raised to $50.4B and $22.25 EPS, against consensus of $44.8B and $17.69. Stock about +19.5% to 283.96 at 08:39 | JBL (review) |
| 08:30 | 14:30 | November retail sales | 0.0% vs 0.0% expected; ex-autos and gasoline +0.7%; October revised to +0.3%. Futures barely moved, TLT −0.8% | Index-level risk to all |
| 09:15 | 15:15 | November industrial production | Expected 0.0%, prior −0.4% | — |
| 09:45 | 15:45 | S&P Global flash December PMIs | Prior composite about 53.7. The consensus is unconfirmed: FXEmpire lists about 54 | Index-level risk to all |
| 10:00 | 16:00 | NAHB housing index | — | — |
| After the close | 22:00+ | Lennar Q4 | EPS $1.48 on $8.82B expected | — |
| Thu 08:30 / 14:15 CET | Thu 14:30 / 14:15 | Philly Fed, jobless claims, housing starts; ECB and BoE decisions | — | All |
| Thu, during the day | — | Commerce Secretary Lutnick testifies to the Senate Banking Committee | Could firm up or undercut the chip readout | SMH, NET indirectly |
| Thu after the close | 22:30 | Micron fiscal Q1 | — | Semis |
| Fri | — | Triple witching, index rebalance, final University of Michigan sentiment | — | All; resting entries are cleared before the weekend |

### 3. Open positions and resting entries

**BA short. Session 2 of 10. Invalidation not met. Hold.**
- At his press conference, Trump said "Xi had ordered 250 Boeing aircraft" and that he would press for 250 more.
- My reading, which is inferred: this restates May's roughly 200-jet framework plus a request. It is not a firm new order.
- Nothing has come from Boeing or China's commerce ministry. GSM News and Roic AI both describe the extra order as an aim, not a deal.
- BA pre-market is 150.10, flat, so the market is not treating it as news either.
- I found no seal validation and no upgrade.
- The bracket stays: stop 156.10, target 137.23.

**LYFT short. Session 7 of 10. Invalidation not met. Hold.**
- Since Dec 8 there has been no deal, no AV partnership and no guidance raise.
- Morgan Stanley's target raise ($18 to $20, still Equal Weight) is dated to the same day as MoffettNathanson's downgrade, and it is a target change, not a rating upgrade.
- Analyst actions since then are negative: Wells Fargo cut to Underweight with a $14 target, and Jefferies cut its target to $17.
- MoffettNathanson has not reversed.
- Last 14.13, against a 20-day low of 13.98. The bracket stays: stop 16.70, target 13.25.

**NET resting buy limit at 327.00 (stop 298.50, target 384.00). Keep.**
- The order did not fill yesterday. NET closed at 343.54, up 10.3% on the day, and is 346.33 pre-market.
- At 327 the trade has the same structure: a pullback inside the deal gap, a stop under 300 and the Dec 11 close, and a target under the 389 20-day high.
- Since the review I found no breach confirmation, no cut to the contract and no downgrade. The Jefferies upgrade on Dec 11 was positive.
- It is about 0.7 ATR below the market, so it fills only on a real pullback. The harness clears it before the weekend anyway.

### 4. New plays

None this session. The one strong catalyst, Jabil, has already gapped about 19.5%, roughly three times its options-implied move of 6.9%. Buying it before the opening range forms would put the stop either inside noise or 8–10% away. It goes to the post-open review with conditions (section 7).

### 5. Both sides

**Best long: JBL, via the review.**
- Catalyst, from the company release as reported by Investing.com and Unusual Whales: a beat and a large raise, with FY27 EPS guided to $22.25 against $17.69 consensus.
- Shadow levels if I had to set them now:
  - Entry: buy limit 272.00.
  - Stop: 252.00, under the half-gap point of about 260.8 with a buffer.
  - Target: 312.00 (2R).
  - P(target first): 0.34.
- My starting point is the 33% base rate. Drift after a large guidance raise and the stock's distance from its 52-week high of about $429 push P up. A gap three times the implied move, in a falling tape, pulls it back down. Value 0.34 × 2 − 0.66 = **+0.02R**, which is about zero, so it is not placed now.

**Best short: UNH breakdown, passed.**
- Catalyst: the 8-K guidance filed Dec 15 (revenue under consensus, EPS only at the low end of the 13–16% long-term growth range), then today's investor day. The stock went from −1.2% after hours to −3.5% pre-market.
- It has already moved about 1.35 ATR, so shorting at 325 is late. The structural trigger is the 20-day low.
- Levels:
  - Entry: sell stop 316.50.
  - Stop: 331.00.
  - Target: 287.50 (2R).
  - P(target first): 0.30.
- Value 0.30 × 2 − 0.70 = −0.10R. Conviction 2.
- Against it: the 2026 EPS outlook was raised, and the CFO is publicly arguing the Street underestimates 2027. UNH also already fell about 20% in November.

### 6. Passing on

- **UNH short:** levels above. Late, with negative value on my own numbers. Conviction 2, shadow book.
- **SPY breakdown short:**
  - Levels: sell stop 685.50 (under the 686.75 20-day low), stop 699.00, target 658.50 (2R), P 0.30, value −0.10R.
  - It fits the regime, but SPY is already −4.9% in five days, and Friday's triple witching and rebalance invite whipsaw.
- **XLF short:**
  - Levels: sell stop 52.40, stop 53.75, target 49.70 (2R), P 0.30.
  - XLF is sitting exactly on its 20-day low of 52.79, but I still have no dated bank-specific catalyst. I could not confirm why HSBC and ING are weak pre-market.
- **SMH fade:**
  - Levels: sell stop 405.00 (gap fully failed), stop 426.00, target 374.00 (about 1.5R), P 0.30, value −0.26R.
  - The readout has no details, but Micron's report and Lutnick's testimony both land Thursday, which is two-way risk.
- **AMD +6.5%:** about 0.9 ATR on a Deloitte partnership and the China readout. Chasing, and no levels.
- **STLD +7.2%:** I could not find a dated reason; Q4 guidance was not found. Its average volume of about 1.0M sits at the floor.
- **STM +7.8%:** the reported "AWS laser deal" could not be confirmed. I found only February's AWS agreement.
- **HEI −4.9%:** Q4 beat but gave no FY27 figures. A thin reason, and its liquidity is near the floor.
- **CRM, TTD, DIS, CB:** no dated reason found today. CRM's guidance cut is from Dec 3, which is stale.

### 7. For the post-open review

**JBL long (0.5% tier, conviction 3 if all hold).** At about 10:05 ET, act only if all four hold:
1. JBL last is at or above 272, and above its 09:30 opening print.
2. The session low is at or above 262.
3. SPY is at or above 686.75.
4. There is no downgrade or negative revision news after the open.

If so:
- Entry: buy limit at the last, but not above 292.
- Stop: the lower of 255.00 and $2 under the session low.
- Target: 2R.
- Earnings date: about mid-March 2027. This is my estimate and needs confirming in the review; it is well outside 7 days. Not an event trade.
- P(target first): 0.36 if the gap held through the opening range.

If JBL is below 265 or under its opening print, pass. A fade that size means supply is absorbing the news.

**Other items:**
- **BA:** cancel nothing. Close only if Boeing or China's commerce ministry announces a firm new order, or if the seal design passes validation.
- **UNH:** if it trades under 317 by 10:05 and 09:45's PMI is hot (composite above 55), the shadow sell stop at 316.50 is the level. It stays at conviction 2 unless the investor day brought a new negative fact, such as membership loss or a medical care ratio above the guided range.
- **NET:** no action. The limit stays at 327.

### 8. Book state

- **If NET fills (nothing new today):** gross exposure about 25% of equity (cap 150%), net about −14% (cap ±100%).
- **Risk at stake:** 1.50% of the 4% cap; 3 of 8 slots used.
- **Daily loss limit:** not triggered (session +0.01%).

```json
{
  "date": "2026-12-16",
  "no_trade": true,
  "session_note": "Downtrend regime with a Fed that is hiking (Jan hike ~83%, core PPI +0.4%, retail ex-autos and gas +0.7%); today's chip bounce rests on a detail-free Trump-Xi readout. The best catalyst (JBL beat-and-raise) gapped ~19.5%, about 3x its implied move, so it goes to the post-open review: buy at the 0.5% tier only if JBL holds >=272 and above its open with the session low >=262 and SPY >=686.75. BA and LYFT held (invalidations not met); NET limit 327 kept.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "JBL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 272.00,
      "stop": 252.00,
      "targets": [312.00],
      "p_target_first": 0.34,
      "reason": "Best long: FQ1 core EPS 4.96 vs 4.05 and FY27 raised to $50.4B / $22.25 EPS vs 44.8B / 17.69 consensus (Dec 16 release), but the ~19.5% gap is 3x the 6.9% implied move and pre-market there is no structural stop; value ~+0.02R. Left to the post-open review with conditions."
    },
    {
      "ticker": "UNH",
      "direction": "short",
      "entry_type": "stop",
      "entry": 316.50,
      "stop": 331.00,
      "targets": [287.50],
      "p_target_first": 0.30,
      "reason": "Best short: 2027 revenue guide >$457B vs $463.3B consensus (8-K Dec 15) plus the investor day took UNH -3.5% pre-market (~1.35 ATR already). Breakdown trigger under the 317.09 20-day low; value -0.10R and the CFO is arguing 2027 upside. Conviction 2."
    },
    {
      "ticker": "SPY",
      "direction": "short",
      "entry_type": "stop",
      "entry": 685.50,
      "stop": 699.00,
      "targets": [658.50],
      "p_target_first": 0.30,
      "reason": "Fits the Fed-hiking downtrend (break of the 686.75 20-day low), but SPY is already -4.9% in 5 days and Friday's triple witching and rebalance invite whipsaw; value -0.10R."
    },
    {
      "ticker": "XLF",
      "direction": "short",
      "entry_type": "stop",
      "entry": 52.40,
      "stop": 53.75,
      "targets": [49.70],
      "p_target_first": 0.30,
      "reason": "Sitting on the 52.79 20-day low with KRE near its low too, but still no dated bank-specific catalyst at a source; HSBC/ING pre-market weakness unexplained."
    },
    {
      "ticker": "SMH",
      "direction": "short",
      "entry_type": "stop",
      "entry": 405.00,
      "stop": 426.00,
      "targets": [374.00],
      "p_target_first": 0.30,
      "reason": "Fade of a chip relief gap built on a detail-free Xinhua readout, but MU earnings and Lutnick's testimony Thursday are two-way risk and the reward:risk is only ~1.5R; negative value."
    }
  ]
}
```

Sources:
- [Swingfolio: US morning brief, 2026-12-16](https://swingfolio.com/daily/us/2026-12-16/morning)
- [Unusual Whales: premarket brief, Jabil/Heico/Nordson, Dec 16](https://unusualwhales.com/news/premarket-brief-stocks-jabil-heico-nordson-2026-12-16)
- [Investing.com: Jabil surges on Q1 beat, raised outlook](https://www.investing.com/news/earnings/jabil-stock-surges-on-strong-q1-beat-raised-outlook-5089871)
- [AIStockWire: Jabil FQ1 FY27, premarket 283.96 at 8:39 ET](https://aistockwire.com/blog/jabil-jbl-q1-fy2027-earnings-outlook-raised-ai-revenue-december-2026)
- [Jabil IR: Jabil Posts First Quarter Results](https://investors.jabil.com/news/news-details/2026/Jabil-Posts-First-Quarter-Results/default.aspx)
- [Yahoo Finance: semiconductor stocks rise after China says Trump vowed to cooperate](https://finance.yahoo.com/markets/article/semiconductor-stocks-rise-after-china-says-trump-vows-to-cooperate-in-chip-sector-134537489.html)
- [TipRanks: chip stocks rising premarket Dec 16](https://www.tipranks.com/news/chip-stocks-sandisk-micron-nvidia-and-amd-are-rising-in-pre-market-on-december-16-heres-why)
- [Yahoo Finance: Nvidia halts China shipments of compliant chips](https://finance.yahoo.com/technology/ai/articles/nvidia-halts-shipments-china-ai-202628616.html)
- [TechTimes: Nvidia freezes China shipments, $35B at risk](https://www.techtimes.com/articles/332643/20261216/nvidia-reportedly-freezes-china-chip-shipments-that-us-export-rules-allow-putting-35b-risk.htm)
- [GSM Global News: G20 close, no truce extension from Trump–Xi dinner](https://gsmglobalnews.com/article/d20261216-g20finale1.html)
- [Roic AI: Trump to press Xi for 250 Boeing jets, order elusive](https://www.roic.ai/news/trump-to-press-xi-for-250-boeing-jets-at-g20-but-order-remains-elusive-12-15-2026)
- [StockAnalysis: US retail sales unchanged in November](https://stockanalysis.com/news/us-retail-sales-november-2026/)
- [ActionForex: retail sales flat, ex-autos and gas +0.7%](https://www.actionforex.com/live-comments/664375-us-retail-sales-flat-in-november-but-ex-autos-and-gasoline-sales-rise-0-7/)
- [StockHub: Dec 14–18 economic calendar](https://stockhub.kr/en/insights/macro-weekly-20261214)
- [StockAnalysis: UnitedHealth 2027 outlook, profit beats, revenue trails](https://stockanalysis.com/news/unitedhealth-2027-outlook-profit-beats-revenue-trails/)
- [Unusual Whales: UnitedHealth 2027 Optum guidance and buybacks](https://unusualwhales.com/news/unitedhealth-2027-guidance-optum-revenue-buybacks-2026-12-16)
- [Stocktwits: UNH CFO says Wall Street may be missing 2027 upside](https://stocktwits.com/news-articles/markets/equity/unh-stock-outpaces-sp500-2026-best-year-pandemic-cfo-wall-street-missing-2027-upside/cZxfXx1RBpJ)
- [Investing.com: why Cloudflare stock is surging](https://www.investing.com/news/stock-market-news/why-is-cloudflare-stock-surging-today-93CH-5086795)
- [CNBC: biggest movers Tuesday, Dec 15](https://cnbc.com/2026/12/15/stocks-moving-the-most-today-live-updates.html)
- [MarketBeat: Jefferies lowers Lyft target, Dec 14](https://www.marketbeat.com/instant-alerts/analyst-jefferies-financial-group-has-lowered-expectations-for-lyft-nasdaq-lyft-stock-price-2026-12-14/)
- [Yahoo Finance: Lyft mixed analyst reactions (Morgan Stanley / MoffettNathanson)](https://finance.yahoo.com/markets/stocks/articles/lyft-stock-draws-mixed-analyst-151439375.html)
- [24/7 Wall St: Uber down 42%, Lyft analyst moves](https://247wallst.com/investing/2026/12/16/uber-stock-is-down-42-from-its-record-is-it-time-to-buy-the-dip)
- [Financialcontent: JBL quote and volume](https://markets.financialcontent.com/wral/quote/ny:jbl)
- [Fool: Why Salesforce stock fell (Dec 3)](https://fool.com/investing/2026/12/03/why-salesforce-stock-fell-today)
- [S&P Global: five things to watch in the December PMIs](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/12/resilient-growth-and-stubborn-inflation-five-things-to-watch-in-the-december-pmis)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Wednesday 2026-12-16. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$104,231.85**
- Cash: $124,136.61
- Session P&L so far: +0.29% (new entries are blocked at -3.0%)
- Gross exposure: $25,791 (25% of equity, cap 150%)
- Net exposure: $-14,019 (-13%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.49% of equity, cap 4.0%) — 2.51% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 148.12 | +136 (+1.1%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 13.88 | +1,050 (+11.9%) | -7% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 2 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 7 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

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
| Ideas you passed on, or the caps dropped | 203 | 59 | 120 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 3 | 100% |
| 30%-35% | 90 | 33% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 232 brackets reached target first. Your Brier score is 0.225; saying 34% every time scores 0.225. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| BA | 148.19 (10:03 iex) | -1.3% | 150.17 | 149.50 / 148.19-150.31 | 5.12 (3.4%) | 149.62-177.80 | -8.2% / -13.6% | -8.4% | 7.4M |
| LYFT | 13.89 (10:05 iex) | -1.6% | 14.11 | 14.12 / 13.84-14.20 | 0.84 (5.9%) | 13.98-18.25 | -13.9% / -15.1% | -8.4% | 11.6M |
| NET | 349.80 (10:05 iex) | +1.8% | 343.54 | 355.74 / 346.06-357.50 | 28.33 (8.2%) | 265.74-389.00 | +6.4% / +9.1% | -8.6% | 5.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 689.36 (10:05 iex) | +0.1% | 688.57 | 691.90 / 688.33-692.39 | 11.81 (1.7%) | 686.75-741.32 | -4.3% / -7.7% | -4.9% | 61.3M |
| QQQ | 632.75 (10:05 iex) | +1.0% | 626.53 | 635.36 / 630.72-636.32 | 15.54 (2.5%) | 606.23-676.49 | -3.2% / -8.4% | -3.6% | 55.8M |
| IWM | 255.87 (10:05 iex) | -0.3% | 256.57 | 257.23 / 255.61-257.50 | 4.75 (1.9%) | 255.28-277.13 | -4.1% / -6.0% | -4.8% | 26.8M |
| DIA | 475.82 (10:04 iex) | -0.4% | 477.56 | 476.89 / 475.74-477.87 | 7.31 (1.5%) | 477.44-514.18 | -4.5% / -6.7% | -5.9% | 3.3M |
| TLT | 81.84 (10:05 iex) | -0.6% | 82.33 | 81.78 / 81.69-81.95 | 0.76 (0.9%) | 78.92-82.48 | +1.8% / +2.7% | +2.4% | 38.7M |
| GLD | 332.75 (10:04 iex) | -1.9% | 339.13 | 333.76 / 332.75-334.30 | 7.53 (2.2%) | 313.96-356.53 | +0.4% / -5.3% | -1.6% | 10.8M |
| USO | 130.54 (10:01 iex) | +2.5% | 127.39 | 130.90 / 130.38-131.23 | 4.04 (3.2%) | 126.79-146.56 | -6.9% / -13.5% | -7.1% | 2.9M |
| SMH | 426.74 (10:05 iex) | +4.2% | 409.58 | 427.00 / 423.08-431.15 | 20.42 (5.0%) | 393.88-479.96 | -6.3% / -17.7% | -3.2% | 11.1M |
| XLK | 154.78 (10:05 iex) | +1.8% | 152.00 | 155.55 / 154.13-156.15 | 4.88 (3.2%) | 148.09-169.31 | -4.5% / -12.4% | -4.7% | 15.5M |
| XLF | 52.54 (10:05 iex) | -0.5% | 52.81 | 52.68 / 52.49-52.75 | 0.89 (1.7%) | 52.79-58.03 | -5.5% / -6.0% | -6.3% | 44.2M |
| XLE | 56.84 (10:05 iex) | -0.2% | 56.96 | 56.97 / 56.71-57.34 | 1.29 (2.3%) | 56.85-64.57 | -7.2% / -11.2% | -9.1% | 31.9M |
| XLV | 174.98 (10:05 iex) | -0.5% | 175.89 | 174.18 / 173.55-175.34 | 2.94 (1.7%) | 175.75-187.21 | -3.3% / -2.7% | -5.0% | 12.8M |
| XLI | 158.67 (10:05 iex) | -0.3% | 159.19 | 159.50 / 158.32-159.95 | 3.23 (2.0%) | 155.70-173.03 | -3.5% / -4.6% | -4.5% | 9.2M |
| XLY | 112.58 (10:05 iex) | -1.0% | 113.66 | 113.17 / 112.53-113.30 | 2.23 (2.0%) | 112.03-121.82 | -3.3% / -2.4% | -3.0% | 8.2M |
| XLP | 87.18 (10:05 iex) | -0.8% | 87.90 | 87.03 / 86.93-87.54 | 1.35 (1.5%) | 87.86-93.75 | -3.4% / -1.5% | -4.4% | 19.3M |
| XLU | 41.69 (10:05 iex) | -0.5% | 41.89 | 41.75 / 41.69-41.87 | 0.64 (1.5%) | 41.77-44.91 | -3.5% / -2.5% | -4.2% | 23.8M |
| XLB | 47.42 (10:05 iex) | -1.2% | 48.00 | 47.70 / 47.34-47.87 | 1.05 (2.2%) | 47.99-52.96 | -5.3% / -6.2% | -6.1% | 12.6M |
| XLRE | 43.24 (10:04 iex) | -0.6% | 43.51 | 43.11 / 43.11-43.44 | 0.58 (1.3%) | 42.40-44.78 | -0.3% / +0.8% | -1.3% | 7.6M |
| XLC | 107.72 (10:05 iex) | -0.3% | 108.01 | 108.23 / 107.59-108.55 | 2.48 (2.3%) | 99.75-112.22 | +0.4% / +0.5% | -3.4% | 6.7M |
| KRE | 60.08 (10:05 iex) | -0.3% | 60.24 | 60.33 / 59.88-60.73 | 1.44 (2.4%) | 60.21-72.25 | -10.3% / -13.6% | -8.2% | 23.9M |
| XHB | 94.69 (10:05 iex) | -1.2% | 95.81 | 95.48 / 94.64-95.75 | 2.56 (2.7%) | 95.75-104.66 | -5.0% / -4.0% | -5.2% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 324.65 (10:05 iex) | -0.9% | 327.68 | 326.64 / 323.20-326.70 | 6.78 (2.1%) | 327.63-359.50 | -5.8% / -5.2% | -7.4% | 42.0M |
| MSFT | 420.32 (10:05 iex) | -0.5% | 422.28 | 423.54 / 419.25-425.62 | 15.06 (3.6%) | 421.42-526.49 | -10.6% / -16.6% | -11.4% | 27.7M |
| NVDA | 121.28 (10:05 iex) | +1.7% | 119.22 | 121.57 / 120.86-123.83 | 7.70 (6.5%) | 119.11-171.23 | -15.9% / -33.8% | -8.2% | 333.8M |
| AMZN | 245.93 (10:05 iex) | -2.0% | 250.87 | 249.86 / 245.57-250.00 | 8.08 (3.2%) | 235.96-274.00 | -1.8% / -2.2% | -3.3% | 42.7M |
| GOOGL | 260.56 (10:05 iex) | -0.8% | 262.57 | 263.43 / 260.37-263.43 | 9.72 (3.7%) | 262.07-301.45 | -6.2% / -13.0% | -7.7% | 37.5M |
| META | 665.37 (10:05 iex) | +1.2% | 657.72 | 669.57 / 661.55-676.50 | 27.09 (4.1%) | 558.25-692.65 | +4.3% / +1.0% | -0.4% | 15.4M |
| TSLA | 364.35 (10:05 iex) | -0.5% | 366.18 | 371.49 / 362.15-371.63 | 19.18 (5.2%) | 343.60-430.50 | -4.1% / -4.0% | +0.4% | 36.1M |
| AVGO | 361.19 (10:05 iex) | +3.2% | 349.95 | 362.94 / 357.56-365.45 | 17.81 (5.1%) | 278.00-369.26 | +6.8% / +4.7% | +12.1% | 32.9M |
| AMD | 436.80 (10:05 iex) | +5.1% | 415.79 | 445.27 / 429.91-446.00 | 29.95 (7.2%) | 370.40-555.01 | -6.3% / -17.3% | -0.8% | 34.8M |
| ORCL | 111.23 (10:05 iex) | +2.7% | 108.32 | 112.59 / 110.01-115.58 | 6.20 (5.7%) | 92.27-120.90 | +3.2% / -9.5% | +11.5% | 36.8M |
| NFLX | 58.94 (10:05 iex) | +0.6% | 58.57 | 58.65 / 58.52-59.55 | 2.07 (3.5%) | 56.56-62.71 | -1.6% / -7.7% | -1.5% | 39.4M |
| CRM | 155.00 (10:05 iex) | -3.8% | 161.10 | 158.84 / 154.53-159.94 | 8.12 (5.0%) | 159.56-211.00 | -12.1% / -23.9% | -12.1% | 9.7M |
| JPM | 288.40 (10:04 iex) | -0.7% | 290.41 | 290.01 / 288.09-290.77 | 7.28 (2.5%) | 289.28-336.89 | -7.8% / -11.6% | -6.8% | 8.2M |
| GS | 776.51 (10:04 iex) | +0.4% | 773.76 | 780.00 / 772.31-782.75 | 22.38 (2.9%) | 768.19-887.79 | -5.2% / -10.2% | -4.0% | 2.5M |
| BAC | 43.98 (10:05 iex) | -0.5% | 44.21 | 44.17 / 43.55-44.32 | 1.05 (2.4%) | 43.62-49.82 | -6.2% / -10.6% | -5.0% | 43.5M |
| XOM | 146.25 (10:05 iex) | -0.3% | 146.63 | 146.98 / 145.78-147.57 | 3.48 (2.4%) | 146.43-169.47 | -8.1% / -12.5% | -9.9% | 14.0M |
| CVX | 190.96 (10:05 iex) | -0.2% | 191.42 | 191.30 / 190.57-192.86 | 4.45 (2.3%) | 191.32-217.83 | -8.3% / -10.8% | -9.9% | 8.2M |
| LLY | 1,333.03 (10:04 iex) | -1.1% | 1,347.48 | 1,332.12 / 1,320.00-1,336.00 | 35.21 (2.6%) | 1,341.46-1,451.26 | -2.9% / +0.5% | -5.4% | 3.0M |
| UNH | 336.67 (10:05 iex) | -0.3% | 337.76 | 326.94 / 325.25-341.29 | 8.78 (2.6%) | 317.09-397.43 | -3.4% / -10.9% | -6.6% | 8.4M |
| JNJ | 254.26 (10:04 iex) | -0.5% | 255.67 | 253.03 / 251.34-254.35 | 6.03 (2.4%) | 253.52-280.32 | -4.4% / -4.1% | -4.5% | 8.4M |
| WMT | 119.94 (10:05 iex) | -0.3% | 120.36 | 119.06 / 119.00-120.53 | 2.55 (2.1%) | 120.20-132.93 | -5.2% / -2.0% | -4.5% | 24.0M |
| COST | 1,001.64 (10:04 iex) | -1.0% | 1,011.81 | 1,001.49 / 997.06-1,005.00 | 18.60 (1.8%) | 1,011.64-1,118.45 | -5.9% / -0.9% | -6.8% | 2.6M |
| HD | 326.23 (10:05 iex) | -1.2% | 330.34 | 327.67 / 325.59-328.99 | 7.75 (2.3%) | 328.15-363.36 | -4.8% / -0.3% | -5.2% | 4.8M |
| CAT | 544.83 (10:04 iex) | +3.1% | 528.50 | 546.95 / 541.10-554.28 | 20.82 (3.9%) | 508.11-604.67 | -5.0% / -16.5% | -6.2% | 3.4M |
| BA | 148.19 (10:03 iex) | -1.3% | 150.17 | 149.50 / 148.19-150.31 | 5.12 (3.4%) | 149.62-177.80 | -8.2% / -13.6% | -8.4% | 7.4M |
| DAL | 79.45 (10:04 iex) | -1.1% | 80.37 | 79.76 / 79.20-80.17 | 3.11 (3.9%) | 78.04-87.09 | -2.9% / -2.6% | +1.2% | 5.2M |
| UAL | 106.32 (10:04 iex) | -1.6% | 108.03 | 107.74 / 106.02-107.92 | 4.82 (4.5%) | 98.68-114.00 | +1.5% / +1.4% | +6.9% | 4.3M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SNDK | 90.24 (10:05 iex) | +9.7% | 82.25 | 86.91 / 86.85-90.17 | 9.45 (11.5%) | 67.02-106.48 | -7.9% / -35.7% | -8.2% | 117.1M |
| WDC | 340.48 (10:05 iex) | +8.7% | 313.16 | 331.10 / 330.30-344.86 | 22.41 (7.2%) | 244.64-344.62 | +3.8% / -4.9% | +4.9% | 6.6M |
| TER | 236.15 (10:05 iex) | +8.4% | 217.92 | 231.73 / 231.66-237.44 | 15.86 (7.3%) | 190.91-260.50 | -4.1% / -21.3% | -1.6% | 3.3M |
| STX | 552.34 (10:04 iex) | +8.2% | 510.69 | 547.67 / 547.67-569.07 | 39.27 (7.7%) | 432.04-614.00 | -2.3% / -13.9% | -0.6% | 4.0M |
| LRCX | 184.57 (10:05 iex) | +7.8% | 171.27 | 181.19 / 180.76-185.06 | 12.31 (7.2%) | 171.21-221.60 | -11.7% / -25.6% | -9.4% | 13.0M |
| ARM | 167.78 (10:05 iex) | +7.2% | 156.44 | 168.75 / 165.60-171.25 | 11.56 (7.4%) | 143.55-191.65 | -5.7% / -21.5% | +2.0% | 5.7M |
| ENTG | 144.03 (10:04 iex) | +6.8% | 134.80 | 142.97 / 141.47-144.04 | 10.89 (8.1%) | 116.58-170.99 | -5.7% / -7.8% | -8.5% | 3.2M |
| MU | 791.70 (10:05 iex) | +6.5% | 743.26 | 788.53 / 780.21-799.00 | 57.94 (7.8%) | 548.13-806.34 | +6.6% / -7.8% | +11.7% | 39.5M |
| MSTR | 53.16 (10:05 iex) | -6.4% | 56.76 | 55.15 / 53.06-55.60 | 6.25 (11.0%) | 56.59-103.76 | -24.2% / -49.7% | -11.9% | 35.2M |
| ACN | 215.54 (10:05 iex) | -5.4% | 227.78 | 224.07 / 213.66-224.07 | 10.99 (4.8%) | 216.13-265.05 | -3.8% / -4.4% | -9.6% | 4.7M |
| PINS | 18.57 (10:04 iex) | -4.0% | 19.35 | 18.99 / 18.55-19.14 | 1.19 (6.1%) | 16.30-22.34 | -0.8% / -4.4% | -4.2% | 14.5M |
| MRNA | 209.99 (10:05 iex) | -4.0% | 218.63 | 218.87 / 208.81-221.55 | 16.44 (7.5%) | 189.98-271.39 | -5.1% / -3.7% | -14.8% | 8.7M |
| RBLX | 69.07 (10:05 iex) | -3.6% | 71.65 | 71.07 / 68.75-71.07 | 3.72 (5.2%) | 43.43-74.37 | +21.6% / +34.2% | +4.7% | 11.4M |
| PFE | 25.68 (10:05 iex) | -3.4% | 26.59 | 26.01 / 25.67-26.20 | 0.64 (2.4%) | 26.49-29.40 | -5.6% / -7.3% | -7.4% | 34.0M |
| COIN | 87.28 (10:04 iex) | -3.3% | 90.30 | 88.01 / 87.20-89.32 | 7.50 (8.3%) | 88.85-121.61 | -12.2% / -33.5% | -8.5% | 10.7M |
| AAL | 12.08 (10:05 iex) | -3.2% | 12.48 | 12.39 / 12.05-12.39 | 0.54 (4.4%) | 11.22-13.33 | +0.1% / -1.4% | +8.1% | 62.3M |
