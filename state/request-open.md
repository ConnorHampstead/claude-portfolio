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

# Pre-market brief: Wednesday 2026-12-09, 09:05 ET (15:05 Stockholm, ET +6h)

I'm adding one new order: a half-risk (0.5%) SNPS long, a resting limit at 427.00 with stop 407.00 and target 470.00. All four open positions keep their brackets. None has met its recorded invalidation, and SPY reaches session 10 tomorrow. The DOCU 87.00 limit stays resting. The best short I found was LULU after its guidance miss, but I'm passing on it at conviction 2 and it goes to the shadow book.

### 1. Tape
- **Futures:** US futures are lower ahead of today's Fed decision, but less so than overnight. At 05:17 ET, S&P e-minis were −0.6% and Nasdaq-100 −1.1% (Reuters via WTBX). By about 08:00 they were −0.4% and −0.8% (Yahoo live blog), and SPY is −0.1% and QQQ −0.3% in the table at 08:49. Tuesday closed higher on a tech rebound.
- **Fed:** A 25bp hike to 4.00–4.25% is about 95–96% priced (CME FedWatch, cited by Reuters and Yahoo). The market is focused on the 2027 dots and on Chair Warsh. StoneX expects a median of two hikes in 2027; Goldman and Deutsche Bank expect one. Governor Waller is the only official publicly arguing for 50bp.
- **Rates and commodities:** the 10-year is about 4.98% and the VIX about 21.8, flat. WTI is about $82.85, still lifted by the Iran war. Bitcoin has bounced to about $49.7K (+5–6%), which explains MSTR, COIN and HOOD in the movers table.
- **Regime:** a market in correction territory after November's AI-chip rout, chopping and led by rates, with wide gaps between individual names on earnings:
  - SNPS +4% on a beat-and-raise quarter.
  - CHWY up 9–18% on a beat, a raised forecast and a $1.25B buyback.
  - LULU −5.5% on a guidance cut and its exit from footwear.
  - MSFT −2.9%, for a reason I could not pin to a solid source.
  - NVDA has a 10-Q filing deadline today, after delaying the filing to review internal controls.
- **Edge:** neither side has it at the index level. The edge today is in single names, in the direction of their earnings reactions. The long side has the cleaner setup.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| Released (Tue PM) | — | SNPS FQ4 | Revenue $2.612B vs $2.56B est.; adj. EPS $4.42 vs $4.13. Q1 revenue guide $2.825–2.875B vs $2.64B consensus; Q1 EPS guide $5.24–5.30 vs $4.47. FY27 guide reiterated. Backlog a record $14B (+$3B on the quarter). After hours it reached about $446–453; it is $435–436.56 now | SNPS (new) |
| Released (Tue PM) | — | LULU FQ3 | Revenue −9%; Americas comparable sales −19%. Q4 revenue guide −14% to −17% vs −10.7% LSEG consensus. Exiting footwear. FY revenue guide cut to $10.26–10.36B. Extended-hours low 87.70; premarket 91.00 | LULU (passed) |
| Released (premarket) | — | CHWY FQ3 | Sales $3.375B vs $3.34B; adj. EPS $0.39 vs $0.385. FY guide raised; $1.25B added to the buyback. Premarket +9% to +18.5% (24.37 at 08:43) | CHWY (passed) |
| 07:00 | 13:00 | MBA mortgage applications | Released. I couldn't verify the figure (prior −3.6%). The 30-year mortgage rate is quoted at 7.35% | None |
| 10:00 | 16:00 | Wholesale inventories (Oct, final); existing home sales per Yahoo's calendar | Prior +0.9%; existing home sales expected −2% (prior −5.5%). The 10:00 time is the usual slot, not verified | Minor |
| 14:00 | 20:00 | FOMC decision + SEP/dots | +25bp to 4.00–4.25%, about 95–96% priced. The risk is hawkish dots | All; SPY most |
| 14:30 | 20:30 | Warsh press conference | Warsh has said he gives no forward guidance | All |
| After close | ~22:00+ | AVGO, ADBE earnings | AVGO is −21% over six months | Sector mood for SNPS (AI design) and DOCU (software). Other companies' earnings: ambient risk, not rule 8 |
| Thu 08:30 | Thu 14:30 | November CPI | Ahead | SPY (session 10), all |

### 3. Open positions and resting entries
- **AMGN, long, session 6 of 10. Invalidation not met. Hold.** I found no failed Phase 3 and no FDA setback. The most recent pipeline news is positive and predates entry: dazodalibep won a Phase 3 in Sjögren's on Nov 11. I found no broker downgrade dated after Dec 2; the Erste downgrade I found is from May 2026. Last trade 481.72; bracket 468 / 507.
- **LYFT, short, session 2 of 10. Invalidation not met. Hold.** I found no takeover approach, new AV deal, guidance raise or upgrade after Dec 8. The partnership news this morning is UBER's (Roots on Uber Eats), not Lyft's. Last trade 15.00 (−2.7%); bracket 16.70 / 13.25.
- **RBLX, long, session 3 of 10. Invalidation not met. Hold.** The downgrades I found are dated before Dec 7: Citi on Nov 13, Piper in May and JPMorgan in Dec 2025. I found no negative bookings or DAU update and no enforcement action. Last trade 67.23; bracket 57.80 / 70.40.
- **SPY, long, session 9 of 10. Invalidation not met. Hold.** The VIX is about 21.8, against the 32 trigger. FedWatch shows about 96% for 25bp, with only a "slim chance" of 50bp (Yahoo, citing Dec 7 pricing), far below 50%. Tomorrow is session 10, so Thursday's brief closes it under condition 3 if neither leg has hit. Today's FOMC is carried by the 692 stop.
- **DOCU limit at 87.00. Keep.** The thesis is intact: on Dec 3 DocuSign reported FQ3 adj. EPS of $1.25 vs $1.17 and revenue of $896.9M vs $888.7M, and raised its FY27 guide (Earnings Whispers / company). Last trade 88.49. It will be cleared before the weekend if it doesn't fill.
- **CMCSA (shadow carry-over):** I couldn't verify yesterday's close against 26.19, and CMCSA is not in today's table. The shadow stop entry at 26.30 stands. No live action.

### 4. New plays

| Field | Value |
|---|---|
| Ticker | SNPS |
| Direction | Long |
| Catalyst | Synopsys FQ4 FY26 results, released Dec 8 after the close (company release, as carried by StockAnalysis, Finexus and TradingKey). Q1 FY27 revenue guide midpoint $2.85B vs $2.64B consensus (+8%); Q1 non-GAAP EPS guide $5.24–5.30 vs $4.47 (+18%). Record backlog of about $14B, up more than $3B in the quarter. FY27 guide ($11.10–11.20B, EPS $19.04–19.12) reiterated from Investor Day |
| Thesis | A big guidance beat for the next quarter, plus a jump in backlog, makes analysts raise estimates, and post-earnings drift follows those revisions. The stock is still about 22% below its 52-week high, with sell-side targets around $575–640. I'm buying a partial fill of the gap rather than the premarket print, because the after-hours spike has already faded |
| Entry | Limit 427.00. Premarket was 435.00 (StockAnalysis, 08:51) and 436.56 (table, 08:49). 427 is roughly half the gap, near the 20-day average (about 429) and above Tuesday's 420.88 high |
| Stop | 407.00. That is 1.0 ATR below entry and about 13 below Tuesday's close of 419.81 and high of 420.88. If it trades there, the whole earnings gap has been given back and the market has rejected the guide |
| Target(s) | 470.00, just under the 470.21 twenty-day high. 43 / 20 = **2.15R** |
| Risk tier | 0.5%, matching conviction 3. The AI and semiconductor tape is in correction, and AVGO reports tonight |
| Time horizon | 2–10 sessions |
| Next earnings | About 2027-02-23 (Bullstory aggregator; not confirmed by the company, which usually announces in late January). Well beyond 7 days. Not an event trade |
| Conviction | 3 |
| P(target before stop) | **0.35.** I start from the 34% base rate. Two things push it up: the Q1 guide beats on both revenue and EPS by a wide margin, and the backlog is a record, which are the usual drivers of post-earnings drift. Two things push it down: the fade from the after-hours high (about 446–453) to 435 shows sellers are present, and FY27 was only reiterated, so part of the Q1 beat may be timing. Value: 0.35 × 2.15 − 0.65 = **+0.10R** |
| Invalidation | Any one of: a broker downgrade of SNPS dated after Dec 8; a new US export-control rule on EDA or IP sales after Dec 8 that Synopsys says is material; or Synopsys cuts or withdraws its Q1/FY27 guidance |
| What I'd be wrong about | The market already voted overnight: about +8% after hours, faded to +3.6% by morning. If AVGO disappoints tonight or the dots are hawkish, AI-adjacent names get sold together, and a limit at 427 could fill on the way to 407 |

The guide is the reason for the trade. Next quarter's revenue guide is 8% above consensus and its EPS guide 18% above, in a business where revenue is booked well ahead, so analysts must raise near-term estimates. That is the mechanism behind drift. Two things argue against it. The after-hours give-back already happened, and the AI-design group trades with semiconductors, which are weak (SMH −18% vs its 50-day average). So I want a lower entry, not the open. The limit sits about 9.5 below the premarket price, so it fills only on a real pullback, while staying above Tuesday's high so that a fill still leaves the gap partly intact. Rule 9 room is 1.53%; this uses 0.5%.

### 5. Both sides
- **Best long: SNPS.** Limit 427.00, stop 407.00, target 470.00, P 0.35. Taken (section 4).
- **Best short: LULU.** Limit short 94.00, stop 98.60, target 84.00, P 0.32 (2.17R, value about +0.02R). Passed at conviction 2.
  - **Catalyst (verified):** the Q4 revenue guide of −14% to −17% is well below the −10.7% consensus (Reuters/LSEG), and Americas comparable sales fell 19%. Nine price-target cuts followed this morning: Piper to $60, Truist to $75 (Sell), Morgan Stanley to $82 (Underweight), Goldman to $85, JPMorgan to $87, Evercore to $89, Stifel to $96, BofA to $100 and Cantor to $103. Six of them are below the current price.
  - **Why I'm passing anyway:** the location is poor.
    - The stock is at its lowest since 2018 and down about 52% this year, at about 9.5× EPS.
    - The reaction was only about −5.5% (1.1 ATR), compared with −17% in September, and it has already bounced from the 87.70 extended-hours low to 91.
    - The FY EPS guide excluding footwear costs actually rose, to $9.56–9.78.
    - Michael Burry has said he added to his position before the print. Elliott has held about 4% since Dec 2025.
  - **Verdict:** the setup is aligned with the trend but carries squeeze risk, and on my own numbers its value is close to zero.

### 6. Passing on
- **LULU short:** see above. Shadow limit 94.00, stop 98.60, target 84.00, P 0.32.
- **CHWY long:** a verified beat-and-raise, plus a $1.25B buyback that I estimate at about 15% of the market cap (inferred, not verified). But it is +18.5% at 24.37 premarket, and it isn't in the market-data table, so I have no ATR or range. In Dec 2025 it faded an earnings pop into the close. Shadow levels only: limit 23.00, stop 21.40, target 26.20, P 0.30, value −0.10R.
- **MSFT short (−2.9%):** the only attribution is an AI-generated newsletter tying the drop to Brad Smith's call for AI-safety legislation. I couldn't find a primary source that explains a 3% move. I can't explain this mover, so I give no levels.
- **NVDA:** the 10-Q deadline today is the company's own binary event (whether it files, or files with a control weakness). Rule 8 applies, and I have no thesis on the outcome. Pass.
- **AVGO / ADBE:** both report tonight. I have no edge on the outcome that would justify an event trade. Pass.
- **MSTR / COIN / HOOD:** a counter-trend bounce with Bitcoin, with no dated company catalyst. Pass.
- **NET / ZS / CRWD / FTNT pullback:** profit-taking after runs of up to +31% vs the 20-day average. NET's outage rumours were denied by the company. There is no short catalyst. Pass.
- **NU long (+4%, $2B buyback through 2027):** a modest buyback for its size, and the stock is below its 50-day average. Not enough. No levels.

### 7. For the post-open review
- **SNPS:**
  - If the open gaps below 427, the limit fills at the open. Leave the bracket alone.
  - If SNPS is above 445 at 10:05 with the limit unfilled, keep the limit and do not chase.
  - If a broker downgrade of SNPS dated today appears by 10:05 and the limit is unfilled, cancel it.
- **LULU (shadow only):** no live action whatever it does. The levels are scored in the shadow book.
- **DOCU:** the limit stays resting at 87.00.
- **SPY:** no action today. Thursday's brief closes it in session 10 if neither leg has hit.
- **FOMC (14:00 ET / 20:00 Stockholm)** is after the review. The brackets carry the risk.

### 8. Book state
- **Exposure if SNPS fills:** gross about 64% and net about +48% of equity, against caps of 150% / ±100%. Healthcare (AMGN) is +17%. Technology is about +19% if both DOCU and SNPS fill, under the 40% cap.
- **Risk:** about 2.97% at stake, against the 4% cap, with 6 of 8 slots used. Session P&L is +0.06%, so the −3% block is not near.

```json
{
  "date": "2026-12-09",
  "no_trade": false,
  "session_note": "Fed-day chop in a correction regime (futures -0.2/-0.4%, VIX ~21.8, 10y ~4.98%, 25bp hike ~96% priced); edge is single-name earnings drift. Adding a 0.5% SNPS pullback limit on a large Q1 guide beat; LULU guide-miss short shadowed for poor location; all brackets unchanged.",
  "plays": [
    {
      "ticker": "SNPS",
      "direction": "long",
      "entry_type": "limit",
      "entry": 427.00,
      "stop": 407.00,
      "targets": [470.00],
      "time_horizon": "2-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.35,
      "earnings_date": "2027-02-23",
      "event_trade": false,
      "catalyst": "Synopsys FQ4 FY26 results Dec 8 after close: rev $2.612B vs $2.56B, adj EPS $4.42 vs $4.13; Q1 FY27 guide rev $2.825-2.875B vs $2.64B consensus and EPS $5.24-5.30 vs $4.47; record ~$14B backlog (+$3B q/q); FY27 guide reiterated.",
      "thesis": "An 8% revenue / 18% EPS beat on next-quarter guidance plus a record backlog forces near-term estimate raises, which drive post-earnings drift; stock remains ~22% below its 52-week high. Buy a partial gap fill near the 20-day average rather than the faded premarket print.",
      "invalidation": "A broker downgrade of SNPS dated after Dec 8; a new US export-control rule on EDA/IP after Dec 8 that Synopsys calls material; or Synopsys cuts or withdraws Q1/FY27 guidance.",
      "bear_case": "The after-hours spike to ~446-453 already faded to ~435 and FY27 was only reiterated, so Q1 may be timing; AI/semis are in correction and a weak AVGO print tonight or hawkish dots could take AI-adjacent names down together through the limit to the stop."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "LULU",
      "direction": "short",
      "entry_type": "limit",
      "entry": 94.00,
      "stop": 98.60,
      "targets": [84.00],
      "p_target_first": 0.32,
      "reason": "Verified guide miss (Q4 rev -14% to -17% vs -10.7% LSEG) and nine PT cuts, six below price, but at the lowest since 2018, -52% YTD, ~9.5x EPS, already bounced off the 87.70 extended-hours low, FY EPS ex-footwear raised, Burry long and Elliott ~4%: squeeze risk leaves value near zero. Conviction 2."
    },
    {
      "ticker": "CHWY",
      "direction": "long",
      "entry_type": "limit",
      "entry": 23.00,
      "stop": 21.40,
      "targets": [26.20],
      "p_target_first": 0.30,
      "reason": "Beat, FY raise and $1.25B buyback add verified, but +18.5% premarket (24.37 at 08:43) is a chase with no ATR/range in my table, and it faded a similar earnings pop in Dec 2025."
    }
  ]
}
```

Sources:
- [Yahoo Finance live blog, Dec 9 2026](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-9-dow-sp-500-nasdaq-091741216.html)
- [Reuters via WTBX: US stock futures edge down after recovery; Fed in focus (Dec 9)](https://wtbx.com/2026/12/09/us-stock-futures-edge-down-after-recovery-fed-in-focus/)
- [Yahoo Finance: Wednesday's Fed rate hike could be bigger than Wall Street expects (Dec 8)](https://finance.yahoo.com/economy/policy/articles/wednesday-fed-rate-hike-could-120228701.html)
- [MarketReader: Microsoft slumps on AI safety push, Synopsys rallies](https://newsletter.marketreader.com/microsoft-slumps-on-ai-safety-push-synopsys-rallies-on-beat-and-raise-marketreader-minute/)
- [TradingKey: Synopsys $14B backlog, Q1 guidance (Dec 9)](https://www.tradingkey.com/analysis/stocks/us-stocks/262341264-synopsys-stock-14b-backlog-q1-guidance-snps-438-10-december-9-2026-tradingkey)
- [Finexus: Synopsys beats revenue forecast, record backlog](https://api.finexus.net/api/news/earnings/135151/html)
- [StockAnalysis: SNPS quote](https://stockanalysis.com/stocks/snps/)
- [Bullstory: SNPS Q1 2027 earnings date](https://bullstory.io/en/stocks/snps/earnings/2027-q1)
- [The Lincolnian: Needham reaffirms Synopsys Buy (Dec 9)](https://www.thelincolnianonline.com/2026/12/09/synopsys-nasdaqsnps-stock-rating-reaffirmed-as-buy-by-needham-company-llc.html)
- [Reuters via Investing.com: Lululemon cuts annual revenue forecast, to exit footwear](https://www.investing.com/news/stock-market-news/lululemon-cuts-annual-revenue-forecast-to-exit-footwear-business-5074693)
- [StockAnalysis: LULU Q3 FY2026 footwear exit](https://stockanalysis.com/news/lulu-q3-fy2026-earnings-footwear-exit/)
- [TradingKey: Lululemon slides post-earnings](https://www.tradingkey.com/analysis/stocks/us-stocks/262340750-lululemon-slides-post-earnings-retailer-exits-footwear-2027-strategic-reset-tradingkey)
- [StockAnalysis: LULU quote](https://stockanalysis.com/stocks/lulu/)
- [TipRanks/TheFly: Truist LULU PT $75](https://www.tipranks.com/news/the-fly/lululemon-price-target-lowered-to-75-from-82-at-truist-thefly-news)
- [TipRanks/TheFly: Piper Sandler LULU PT $60](https://www.tipranks.com/news/the-fly/lululemon-price-target-lowered-to-60-from-80-at-piper-sandler-thefly-news)
- [TipRanks/TheFly: Morgan Stanley LULU PT $82](https://www.tipranks.com/news/the-fly/lululemon-price-target-lowered-to-82-from-87-at-morgan-stanley-thefly-news)
- [Investing.com: Cantor cuts LULU PT to $103](https://www.investing.com/news/analyst-ratings/cantor-fitzgerald-cuts-lululemon-stock-price-target-to-103-on-weak-outlook-93CH-5076139)
- [Stocktwits: Burry calls LULU a patience trade](https://stocktwits.com/news-articles/markets/equity/lulu-is-a-patience-trade-says-michael-burry-as-stock-dips-overnight-on-new-ceo-skepticism/cZBfmHQRebN)
- [Yahoo Finance: Elliott $1bn Lululemon stake (Dec 2025)](https://finance.yahoo.com/news/activist-investor-elliott-management-acquires-153016554.html)
- [GuruFocus: Why is Chewy up premarket — Q3, $1.25B buyback](https://www.gurufocus.com/news/9247506/why-is-chewy-chwy-stock-up-in-premarket-trading-today-q3-results-125b-buyback)
- [StockAnalysis: Chewy raises outlook](https://stockanalysis.com/news/chwy-q3-fy2026-earnings-raises-outlook/)
- [Earnings Whispers: DOCU](https://www.earningswhispers.com/epsdetails/DOCU)
- [RTTNews: Amgen](https://www.rttnews.com/companies/7743/amgen-inc-amgn)
- [TIKR: Citi downgraded Roblox (Nov 13)](https://www.tikr.com/blog/citi-downgraded-roblox-and-its-not-about-valuation-its-55-target-now-implies-5-downside)
- [Newsquawk: broker moves (May 2026, AMGN/RBLX)](https://www.newsquawk.com/headlines/us-broker-moves-ufpi-upgraded-at-bmo-rblx-downgraded-at-piper-sandler-05-05-2026)
- [Benzinga: LYFT quote page](https://www.benzinga.com/quote/LYFT?getReport=1)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Wednesday 2026-12-09. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$104,297.69**
- Cash: $65,986.48
- Session P&L so far: +0.32% (new entries are blocked at -3.0%)
- Gross exposure: $66,659 (64% of equity, cap 150%)
- Net exposure: $+49,413 (+47%, cap +/-100%)
- Risk at stake (entry to stop): $3,081 (2.95% of equity, cap 4.0%) — 1.05% left for new plays
- Slots: 5 open + 1 resting entries of 8 — you may add at most 2 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 483.75 | +63 (+0.4%) | +17% | 468.00 | 507.00 |
| DOCU | long | 99 | 86.94 | 88.09 | +114 (+1.3%) | +8% | 81.80 | 97.40 |
| LYFT | short | 559 | 15.76 | 15.43 | +187 (+2.1%) | -8% | 16.70 | 13.25 |
| RBLX | long | 122 | 62.00 | 69.22 | +881 (+11.6%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 726.63 | +79 (+0.6%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 6 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **DOCU**, opened 2026-12-09 (session 1 of at most 10), submitted with stop 81.8 and target 97.4, P 37%. Thesis: Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension. Invalidation: DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.
- **LYFT**, opened 2026-12-08 (session 2 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.
- **RBLX**, opened 2026-12-07 (session 3 of at most 10), submitted with stop 57.8 and target 70.4, P 36%. Thesis: Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap. Invalidation: A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.
- **SPY**, opened 2026-11-27 (session 9 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 175 | 53 | 107 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 74 | 35% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 210 brackets reached target first. Your Brier score is 0.225; saying 34% every time scores 0.225. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 484.28 (10:04 iex) | +0.7% | 481.12 | 481.08 / 477.00-487.00 | 12.94 (2.7%) | 432.75-488.53 | +3.6% / +7.9% | +3.1% | 2.7M |
| DOCU | 88.24 (10:03 iex) | -0.6% | 88.76 | 88.40 / 86.78-88.47 | 4.70 (5.3%) | 74.15-93.34 | +11.1% / +14.1% | +14.0% | 3.1M |
| LYFT | 15.43 (10:05 iex) | +0.1% | 15.41 | 15.15 / 15.15-15.46 | 0.93 (6.1%) | 14.96-18.25 | -8.7% / -7.5% | -11.1% | 10.8M |
| RBLX | 69.25 (10:05 iex) | +1.2% | 68.43 | 68.50 / 68.01-69.60 | 3.94 (5.8%) | 43.43-69.47 | +27.2% / +35.2% | +17.9% | 10.1M |
| SPY | 726.63 (10:05 iex) | +0.3% | 724.36 | 722.22 / 721.95-727.39 | 14.60 (2.0%) | 686.75-763.04 | -1.0% / -3.7% | -2.0% | 57.3M |
| SNPS | 444.45 (10:05 iex) | +5.9% | 419.81 | 449.59 / 437.31-467.27 | 20.03 (4.8%) | 388.69-470.21 | -2.2% / -7.3% | -3.7% | 1.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 726.63 (10:05 iex) | +0.3% | 724.36 | 722.22 / 721.95-727.39 | 14.60 (2.0%) | 686.75-763.04 | -1.0% / -3.7% | -2.0% | 57.3M |
| QQQ | 653.76 (10:05 iex) | +0.6% | 649.73 | 646.68 / 646.48-654.51 | 20.18 (3.1%) | 606.23-695.57 | -1.2% / -6.5% | -3.0% | 54.1M |
| IWM | 272.56 (10:04 iex) | +0.8% | 270.49 | 270.53 / 270.25-272.89 | 5.34 (2.0%) | 256.32-283.72 | -0.7% / -1.9% | -1.8% | 24.8M |
| DIA | 509.44 (09:59 iex) | +0.4% | 507.52 | 506.21 / 505.80-509.87 | 8.40 (1.7%) | 479.40-526.46 | +0.0% / -1.2% | -0.3% | 3.1M |
| TLT | 80.89 (10:05 iex) | +0.6% | 80.38 | 80.90 / 80.64-80.90 | 0.79 (1.0%) | 78.80-82.48 | +0.1% / +0.9% | +0.6% | 37.8M |
| GLD | 347.69 (10:05 iex) | +0.9% | 344.61 | 346.72 / 346.42-347.84 | 8.37 (2.4%) | 313.96-371.88 | +0.6% / -4.9% | +4.2% | 11.0M |
| USO | 138.59 (10:04 iex) | +1.0% | 137.17 | 137.96 / 137.96-138.96 | 4.39 (3.2%) | 132.28-147.02 | -1.8% / -7.7% | -4.4% | 3.2M |
| SMH | 432.13 (10:04 iex) | +2.2% | 422.91 | 422.18 / 421.76-432.13 | 28.82 (6.8%) | 393.88-516.65 | -6.9% / -18.3% | -9.5% | 11.6M |
| XLK | 160.51 (10:04 iex) | +0.6% | 159.55 | 158.38 / 158.31-160.83 | 6.57 (4.1%) | 148.09-176.49 | -2.1% / -10.3% | -3.6% | 15.1M |
| XLF | 56.72 (10:05 iex) | +0.6% | 56.37 | 56.34 / 56.27-56.83 | 0.95 (1.7%) | 54.42-59.08 | -0.9% / +0.5% | -0.8% | 38.4M |
| XLE | 62.99 (10:04 iex) | +0.5% | 62.66 | 62.51 / 62.45-63.10 | 1.21 (1.9%) | 59.55-64.97 | +0.5% / -2.7% | -0.7% | 28.5M |
| XLV | 184.89 (10:05 iex) | -0.1% | 185.10 | 184.77 / 183.38-185.73 | 3.39 (1.8%) | 176.71-191.33 | +0.5% / +3.0% | +2.4% | 11.9M |
| XLI | 168.18 (10:05 iex) | +0.8% | 166.77 | 166.36 / 166.29-168.59 | 3.64 (2.2%) | 155.70-173.03 | +0.2% / -0.4% | -1.9% | 8.5M |
| XLY | 117.25 (10:05 iex) | +0.0% | 117.19 | 117.23 / 117.05-117.66 | 2.73 (2.3%) | 112.03-122.22 | -1.3% / +1.1% | -3.5% | 8.3M |
| XLP | 91.63 (10:05 iex) | -0.4% | 91.98 | 91.86 / 91.41-92.00 | 1.41 (1.5%) | 89.28-93.75 | +0.5% / +4.1% | +1.6% | 19.1M |
| XLU | 43.63 (10:05 iex) | -0.2% | 43.72 | 43.64 / 43.52-43.88 | 0.58 (1.3%) | 42.63-44.91 | -0.1% / +2.5% | -0.4% | 21.3M |
| XLB | 51.63 (10:05 iex) | +1.0% | 51.13 | 51.23 / 51.19-51.89 | 1.04 (2.0%) | 48.21-53.20 | -0.4% / +0.1% | -1.1% | 11.4M |
| XLRE | 44.11 (10:04 iex) | +0.1% | 44.07 | 43.88 / 43.80-44.19 | 0.62 (1.4%) | 42.40-44.78 | +0.5% / +2.7% | +1.2% | 7.0M |
| XLC | 112.07 (10:04 iex) | +0.3% | 111.77 | 111.96 / 111.44-112.17 | 2.78 (2.5%) | 99.75-112.16 | +4.3% / +3.9% | +0.8% | 6.4M |
| KRE | 65.88 (10:05 iex) | +0.4% | 65.63 | 65.69 / 65.45-66.15 | 1.42 (2.2%) | 64.82-73.61 | -5.8% / -6.9% | -4.7% | 18.7M |
| XHB | 102.84 (10:03 iex) | +1.8% | 101.03 | 102.15 / 102.06-103.45 | 2.57 (2.5%) | 96.34-104.88 | -0.5% / +1.5% | -1.0% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 352.70 (10:05 iex) | -0.4% | 354.05 | 353.56 / 351.16-353.85 | 7.47 (2.1%) | 340.56-360.83 | +0.7% / +2.6% | +0.8% | 41.4M |
| MSFT | 464.12 (10:05 iex) | -2.7% | 476.88 | 465.51 / 463.25-470.88 | 16.13 (3.4%) | 446.13-543.14 | -3.4% / -7.3% | +0.3% | 27.4M |
| NVDA | 132.21 (10:05 iex) | +1.8% | 129.86 | 129.96 / 129.71-134.39 | 13.02 (10.0%) | 124.30-177.26 | -14.4% / -31.9% | -17.0% | 377.9M |
| AMZN | 259.55 (10:05 iex) | +0.0% | 259.43 | 259.67 / 258.87-260.80 | 9.97 (3.8%) | 235.96-274.87 | +0.2% / +1.3% | -1.2% | 43.5M |
| GOOGL | 284.68 (10:05 iex) | +0.0% | 284.55 | 284.43 / 283.50-285.12 | 11.70 (4.1%) | 262.53-304.73 | -0.2% / -7.9% | -5.1% | 36.6M |
| META | 658.91 (10:05 iex) | -0.3% | 660.62 | 661.34 / 650.00-662.75 | 26.50 (4.0%) | 558.68-669.30 | +5.9% / +0.3% | +2.0% | 14.8M |
| TSLA | 357.24 (10:05 iex) | -2.0% | 364.70 | 359.20 / 356.69-361.20 | 22.46 (6.2%) | 344.33-430.50 | -6.5% / -4.6% | -14.1% | 34.4M |
| AVGO | 315.66 (10:05 iex) | +1.2% | 312.04 | 311.56 / 311.00-318.05 | 19.37 (6.2%) | 278.00-369.82 | -5.2% / -7.1% | -8.7% | 29.9M |
| AMD | 429.02 (10:05 iex) | +2.4% | 418.96 | 415.51 / 414.67-430.31 | 41.46 (9.9%) | 370.40-594.00 | -11.6% / -19.9% | -9.6% | 40.4M |
| ORCL | 99.20 (10:04 iex) | +2.1% | 97.18 | 97.36 / 97.22-100.62 | 7.11 (7.3%) | 92.27-130.77 | -12.3% / -21.4% | -11.0% | 30.1M |
| NFLX | 60.51 (10:05 iex) | +1.8% | 59.46 | 59.86 / 59.61-60.62 | 1.90 (3.2%) | 56.56-64.56 | -1.3% / -7.6% | -2.6% | 36.8M |
| CRM | 180.45 (10:04 iex) | -1.6% | 183.38 | 181.95 / 178.70-182.39 | 9.01 (4.9%) | 167.88-220.00 | -6.2% / -16.0% | -5.7% | 8.8M |
| JPM | 313.08 (10:05 iex) | +0.5% | 311.53 | 311.07 / 310.41-314.65 | 7.55 (2.4%) | 305.38-347.20 | -4.3% / -6.0% | -3.9% | 6.8M |
| GS | 819.28 (10:05 iex) | +1.6% | 806.23 | 804.59 / 803.05-821.74 | 28.37 (3.5%) | 768.19-926.99 | -4.7% / -7.6% | -4.5% | 2.5M |
| BAC | 46.90 (10:05 iex) | +0.8% | 46.54 | 46.53 / 46.31-47.02 | 1.08 (2.3%) | 45.96-50.73 | -3.9% / -7.5% | -3.8% | 34.9M |
| XOM | 163.88 (10:05 iex) | +0.7% | 162.74 | 162.89 / 162.35-164.13 | 3.20 (2.0%) | 156.67-170.63 | +0.2% / -3.3% | +0.4% | 13.6M |
| CVX | 213.45 (10:04 iex) | +0.5% | 212.45 | 211.95 / 211.83-213.88 | 4.11 (1.9%) | 204.31-218.22 | +0.4% / -1.1% | -0.5% | 8.0M |
| LLY | 1,417.45 (10:05 iex) | -0.5% | 1,424.10 | 1,415.00 / 1,406.72-1,429.00 | 38.81 (2.7%) | 1,341.46-1,475.25 | +1.5% / +8.0% | +3.4% | 3.0M |
| UNH | 362.27 (10:05 iex) | +0.2% | 361.58 | 358.75 / 356.00-363.52 | 15.13 (4.2%) | 317.09-412.53 | -0.7% / -5.2% | +3.8% | 7.8M |
| JNJ | 266.14 (10:05 iex) | -0.6% | 267.84 | 267.27 / 264.38-268.10 | 6.00 (2.2%) | 262.61-288.81 | -1.8% / +0.5% | +0.8% | 8.1M |
| WMT | 125.57 (10:05 iex) | -0.6% | 126.31 | 126.17 / 125.30-126.31 | 2.91 (2.3%) | 123.27-133.19 | -1.3% / +4.3% | -0.8% | 23.8M |
| COST | 1,080.80 (10:05 iex) | -0.5% | 1,085.86 | 1,085.31 / 1,078.00-1,086.21 | 18.52 (1.7%) | 1,028.49-1,118.45 | +0.7% / +8.0% | +0.8% | 2.5M |
| HD | 348.50 (10:05 iex) | +0.0% | 348.43 | 350.22 / 347.01-351.55 | 8.42 (2.4%) | 328.15-363.36 | +0.1% / +7.2% | -1.3% | 4.9M |
| CAT | 568.29 (10:04 iex) | +0.9% | 563.40 | 561.41 / 561.41-570.01 | 25.03 (4.4%) | 508.11-613.57 | -1.1% / -14.9% | -4.5% | 3.4M |
| BA | 163.85 (10:04 iex) | -0.0% | 163.92 | 163.88 / 162.69-164.53 | 5.23 (3.2%) | 155.56-177.80 | -2.0% / -7.5% | -5.6% | 6.4M |
| DAL | 81.00 (10:03 iex) | +2.0% | 79.44 | 79.12 / 78.97-81.42 | 2.80 (3.5%) | 78.04-92.52 | -5.9% / -3.9% | -4.6% | 4.9M |
| UAL | 103.56 (10:04 iex) | +2.5% | 101.06 | 100.68 / 100.30-104.19 | 4.34 (4.3%) | 98.68-121.70 | -6.4% / -5.5% | -5.7% | 4.5M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| COIN | 110.11 (10:05 iex) | +11.6% | 98.67 | 103.49 / 103.37-110.65 | 7.61 (7.7%) | 90.32-138.86 | -10.8% / -31.8% | -10.0% | 10.2M |
| MSTR | 70.33 (10:05 iex) | +9.2% | 64.40 | 67.63 / 67.62-70.61 | 7.78 (12.1%) | 60.95-126.40 | -26.8% / -47.5% | -24.6% | 31.4M |
| MU | 725.31 (10:05 iex) | +9.0% | 665.15 | 664.01 / 664.01-725.61 | 66.23 (10.0%) | 548.13-827.58 | -5.6% / -20.8% | -9.1% | 35.7M |
| NU | 12.88 (10:05 iex) | +7.2% | 12.01 | 12.60 / 12.52-12.97 | 0.52 (4.3%) | 11.23-13.52 | -2.0% / -8.6% | -6.9% | 63.9M |
| SMCI | 23.41 (10:05 iex) | +4.8% | 22.34 | 22.66 / 22.61-23.65 | 2.02 (9.1%) | 20.76-31.19 | -10.0% / -29.1% | -12.8% | 42.4M |
| HOOD | 72.54 (10:05 iex) | +4.6% | 69.38 | 70.85 / 70.70-73.16 | 4.56 (6.6%) | 61.26-86.15 | -3.1% / -21.2% | -6.0% | 19.7M |
| CMG | 39.81 (10:05 iex) | +4.4% | 38.15 | 38.81 / 38.76-40.05 | 1.09 (2.9%) | 34.83-39.69 | +3.2% / +13.9% | -0.5% | 13.2M |
| MCHP | 60.84 (10:05 iex) | +3.8% | 58.60 | 58.55 / 58.25-60.91 | 3.88 (6.6%) | 53.42-66.94 | -2.8% / -15.0% | -9.0% | 15.4M |
| ADBE | 212.48 (10:05 iex) | -3.7% | 220.58 | 217.92 / 211.24-218.55 | 8.69 (3.9%) | 213.38-251.34 | -3.5% / -7.7% | -1.1% | 3.9M |
| NET | 363.08 (10:05 iex) | -3.4% | 376.00 | 359.12 / 354.95-367.70 | 25.03 (6.7%) | 265.74-389.00 | +18.4% / +18.6% | +13.1% | 4.2M |
| LULU | 93.83 (10:04 iex) | -2.4% | 96.12 | 93.03 / 91.44-98.00 | 4.74 (4.9%) | 95.11-112.81 | -8.0% / -5.9% | -7.5% | 3.1M |
| CRWD | 251.43 (10:04 iex) | -2.3% | 257.23 | 247.70 / 246.00-253.23 | 18.63 (7.2%) | 194.70-278.37 | +10.4% / +5.3% | +10.4% | 13.1M |
| ZS | 281.02 (10:04 iex) | -2.2% | 287.36 | 277.37 / 274.83-282.57 | 21.48 (7.5%) | 180.47-309.58 | +24.3% / +27.3% | +11.4% | 4.1M |
| PM | 184.84 (10:05 iex) | -2.0% | 188.61 | 187.31 / 184.64-188.18 | 4.92 (2.6%) | 179.32-200.75 | -0.3% / -3.5% | +4.9% | 5.9M |
| RIVN | 11.61 (10:05 iex) | -1.9% | 11.84 | 12.14 / 11.29-12.21 | 0.63 (5.3%) | 10.28-14.28 | -1.8% / -7.3% | -5.0% | 27.9M |
| OKTA | 219.13 (10:05 iex) | -1.9% | 223.47 | 216.99 / 214.35-220.71 | 19.45 (8.7%) | 166.80-244.99 | +11.4% / +9.5% | +8.3% | 3.9M |
