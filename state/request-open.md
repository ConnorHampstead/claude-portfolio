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

# Pre-market brief: Thursday 2026-12-03, 09:05 ET (15:05 Stockholm)

### 1. Tape

US index futures are down about 1.0–1.2%. They had already reached about −1.2% by about 07:40 ET (Zhitong/Longbridge), before the jobless claims came out, so claims did not cause the fall. SPY last traded 733.13 (−0.8%) and QQQ 663.02 (−0.5%).

Three stories are driving the session:

- **Crypto.** Bitcoin fell more than 13% to a low of $50,910, its lowest since August 2024. CoinShares' Butterfill ties the selling to "fears around cryptographic security" after the NSA, CISA and the Office of the National Cyber Director called for faster post-quantum upgrades on Dec 2. That followed Anthropic's Nov 30 disclosure of theoretical weaknesses in lattice cryptography. Crypto stocks are falling: MSTR −14.8%, COIN −10.3%, HOOD −7.1%.
- **Cybersecurity and quantum.** The same headline is lifting these names: NET +8.3%, PANW +8.1%, CRWD +7.5%, ZS +6.8%, IBM +5.3%. Banks are being sold on it too: BAC −3.3%, JPM −2.3%, KRE −2.1%. CNBC links the bank drop only to the broader encryption-driven selloff.
- **Software and semis.** Salesforce is −9.2% (174.75) on soft guidance. NVDA is −3.0% ahead of Huang's 10:00 ET Senate testimony.

Rates are hawkish. Claims printed 181K, the lowest since 1969, and a 25bp hike on Dec 9 is priced at 92–97%. Gold is +2.5% and oil −2.7%, falling even though reports from Hormuz describe escalation.

The regime is risk-off with a narrative-driven rotation, coming after a 7-day Dow streak and a +2.8% five-day SPY bounce that is still below its 50-day average. **Edge today: short side**, specifically software with company-specific bad news. I'm not shorting the index, and I already hold SPY long.

### 2. Calendar (Stockholm = ET + 6 today, per the book state)

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 07:30 | 13:30 | Challenger job cuts (Nov) | **75,321**, the highest November since 2022, +71% m/m. Released. | SPY |
| 08:30 | 14:30 | Initial jobless claims | **181K vs 195–196K expected**, lowest since May 1969. Continuing claims 1.73M (+44K) vs 1.72M. Futures were already about −1.2% beforehand and claims did not bring a bounce. Hike odds firm at 92–97%. | SPY, AMGN (rates) |
| 09:45 | 15:45 | S&P Global services PMI (final, Nov) | Consensus not verified | SPY |
| 10:00 | 16:00 | ISM Services (Nov) | Prior 54.5. I couldn't verify a consensus; a Continuum preview expects a correction from October. | SPY |
| 10:00 | 16:00 | Huang testifies to Senate Banking on export controls | No position in NVDA or semis | SPY (indirect) |
| Fri 08:30 | Fri 14:30 | November payrolls | Consensus about 86–90K, unemployment 4.1% | SPY, CRM |
| Dec 9 | Dec 9 | FOMC | 25bp hike priced at 92–97% | All |

Earnings: Salesforce, Snowflake (+7–9%), American Eagle (−11%), C3.ai (−18%) and Five Below (+8–9%) reported last night. I couldn't verify tonight's slate or whether DG reported this morning (DG −4.4%, unexplained). None of my names reports inside its window.

### 3. Open positions and resting entries

- **SPY long, 17 @ 721.96, last 733.13. Session 5 of 10. HOLD, bracket 692 / 760 unchanged.**
  - Invalidation (a), a daily VIX close above 32: **not met.** The last level I could verify is about 24 (Cboe weekly note, week of 11/30). VIX is up about 5% pre-market (TradingKey). I could not verify today's level, but nothing suggests 32.
  - Invalidation (b), FedWatch above 50% for a 50bp December hike: **not met.** Coverage today puts 25bp at 92–97%.
  - SPY has no binary event of its own.
- **AMGN long, 36 @ 482.00, last 480.51. Session 2 of 10. HOLD, bracket 468 / 507 unchanged.**
  - Invalidation: **not met.** I found no Amgen trial or FDA setback, no downgrade dated after Dec 2, and no Wells Fargo reversal. Today's search for Amgen news turned up nothing dated Dec 3.
  - Next earnings are about Feb 2027, so there is no rule 8 issue.
- **Resting entries:** none.

### 4. New plays

| Field | Value |
|---|---|
| Ticker | CRM |
| Direction | Short |
| Catalyst | Salesforce FQ3 FY27 results, released Dec 2 after the close. Sources: SiliconANGLE (updated 19:56 ET Dec 2), Reuters via MarketScreener, and CNBC's live blog at about 06:56 ET today. The quarter beat: EPS $4.14 vs $3.44, revenue $11.63B vs $11.47B. The guidance missed: FQ4 revenue $12.14–12.29B vs $12.34B, EPS $3.39–3.41 vs $3.55, and FQ4 cRPO growth about 9% vs about 11% expected. Free cash flow was $1.47B vs $1.94B expected. |
| Thesis | The cRPO guide is a leading indicator, and it shows bookings decelerating into a sector already being de-rated on AI disruption. CRM is −27% YTD, with lower highs from 234.36 (20-day high) to 192 to about 172. It is gapping under its pre-earnings 20-day low of 179.91, which now acts as overhead supply. I only want it if the gap is extending, not being bought, so the entry is a sell stop below the overnight prints. |
| Entry | **Sell stop 168.40.** Pre-market is 174.75 (08:49 SIP), and earlier prints were 171.45–172.06. A trigger means a new low after the report. |
| Stop | **180.50.** That is above the old 20-day low of 179.91. Reclaiming it would mean the gap is filling and the thesis is wrong. It sits 12.10 above the entry, 1.48 ATR (ATR 8.17) and 7.2%. |
| Target | **147.00**, −21.40, **1.77R**. Just above the June 52-week low of 146.32, which is likely support. |
| Risk tier | **0.5%.** It's a continuation short into a stock that has already moved its full implied move (±9.5–12.1%), so short-covering gaps are a real risk, and conviction is 3. |
| Time horizon | 3–10 sessions |
| Next earnings | About **2027-02-24**. That is an estimate: last year's FQ4 report came on 2026-02-25, and no date is announced yet. Outside rule 8; **not an event trade.** |
| Conviction | 3 |
| P(target first) | **0.38.** Base rate 36%; a driftless 1.77R bracket is about 0.36. +2 for the regime: software gap-downs have been extending, e.g. MDB fell a further 4.6% after its gap open yesterday, and a cRPO decel is fundamental, not cosmetic. +1 because the entry needs continuation. −1 because the move already equals the implied move and the stock trades at about 13× earnings. Value: 0.38 × 1.77 − 0.62 = **+0.05R**, which is thin. |
| Invalidation | Any one of: (a) Salesforce announces a new buyback authorization of $10B or more, or an activist 13D stake is disclosed after Dec 3; (b) two or more broker upgrades of CRM dated after Dec 3; (c) Salesforce raises FQ4 guidance or an approach to acquire Salesforce is reported. |
| What I'd be wrong about | The bad news may be fully priced: −27% YTD, about 13× forward EPS, a $0.70 EPS beat, a raised full-year revenue guide, and a move that equals the implied move. Hated names snap back hard when sellers run out, and a 52-week low sits just under the target. |

The edge here is small. The catalyst is verified, company-specific and dated, and today's tape favours software shorts. Against that, the stock has already moved exactly what options priced. I'm sizing it at half risk and requiring a new low to enter, so a flush that reverses straight back into the gap does not fill me. The post-open review gets an explicit cancel condition (section 7).

### 5. Both sides

- **Best short: CRM**, taken above. Sell stop 168.40, stop 180.50, target 147.00, P 0.38.
- **Best long: PANW**, passed. Limit 425.00, stop 405.00 (under the prior 20-day high of 411.85), target 465.00, 2.0R, P 0.32, value −0.04R.
  - The catalyst is real but secondhand. The NSA/CISA/ONCD post-quantum statement of Dec 2 is reported by CNBC and BusinessToday, and I couldn't open the primary document. The sector also has M&A support from CrowdStrike–Zscaler (Nov 23, $43.9B, all-stock).
  - The problem is location. PANW is +8.1% at 437.51, 1.1 ATR above its prior 20-day high, after +14.6% in five sessions and a 301→412 run inside 20 days. That is chasing a headline.

### 6. Passing on

| Idea | Levels | P | Value | Why not |
|---|---|---|---|---|
| PANW long | limit 425 / stop 405 / target 465 | 0.32 | −0.04R | See section 5: headline gap well extended above the prior 20-day high. |
| COIN short | sell stop 94.40 (below the 20-day low of 94.88; pre-market 97.00) / stop 104.00 / target 77.00, 1.81R | 0.31 | −0.13R | 1.5-ATR gap on a crypto narrative. There's a recent precedent for a violent relief bounce (Dec 1 rebound of 7%+ on Anthropic's "no immediate threat" note). |
| MSFT short | sell stop 465.90 (below the 20-day low of 468.06; pre-market 468.10) / stop 484.00 / target 433.00, 1.82R | 0.33 | −0.07R | Breakdown by sympathy with CRM and NVDA. No dated catalyst of its own. |
| KRE long | limit 66.50 / stop 64.60 / target 70.80, 2.26R | 0.30 | −0.02R | Fading an encryption-headline selloff the government has called "no immediate threat". But regionals had already broken below their 20-day low (68.14) before today, and there's no bank-specific catalyst. |
| ZS | — | — | — | CrowdStrike's all-stock deal target (Nov 23). It trades as a spread against CRWD, not on its own. |
| DXCM −11.9%, BIIB +6.1%, DG −4.4%, ABT −3.4% | — | — | — | No dated cause verified. Insider sales and policy uncertainty for DXCM are one Investing.com piece. A mover I can't explain is not a trade. |
| NVDA | — | — | — | Huang's 10:00 ET testimony is effectively the company's own event, and the ATR is 9.3%. |
| XLE | — | — | — | Oil is −2–3% despite Hormuz escalation reports. The market is shrugging off the escalation, so yesterday's 63.10 "with escalation" condition gives no edge. It's now at 62.89. |
| SNOW long, MDB short | — | — | — | I couldn't verify current prices or ATR. Not tradable this session. |

### 7. For the post-open review

- **CRM resting sell stop (168.40):**
  - If CRM trades **≥ 180.00 at any point before 10:05, or is above 178.00 at 10:05**, the gap is being bought. **Cancel** the entry.
  - If it is unfilled and trading between 168.40 and 178, keep it.
  - If it has filled, leave the bracket alone.
- **ISM Services (10:00):** information only. A strong print adds to the 50bp-hike risk behind SPY's invalidation (b). Act only if FedWatch for 50bp is above 50%, which is very unlikely.
- **SPY:** try to verify VIX at 10:05 and record it. Hold unless it is on course for a close above 32.
- **AMGN:** hold. Check only for a dated downgrade or trial news.
- **PANW:** no action. It stays a shadow idea unless a primary-source catalyst beyond the NSA statement appears.

### 8. Book state

- **Exposure:** if CRM fills (about 42 shares short, about −7% of equity), gross is about 36% and net about +22% (caps 150% / ±100%). Tech is about −7% and healthcare +17% (sector cap 40%).
- **Risk at stake:** about 1.48% of the 4.0% cap (0.98% open + 0.50% CRM). 3 of 8 slots.

```json
{
  "date": "2026-12-03",
  "no_trade": false,
  "session_note": "Risk-off narrative tape: futures -1.0 to -1.2% pre-claims, Bitcoin -13% on post-quantum crypto fears (NSA/CISA statement Dec 2), cyber +6-10%, banks -2-3%, claims 181K (hawkish, 25bp hike ~95% priced). One half-risk continuation short in CRM on its Dec 2 guidance/cRPO miss via sell stop below the overnight prints; SPY and AMGN brackets unchanged.",
  "plays": [
    {
      "ticker": "CRM",
      "direction": "short",
      "entry_type": "stop",
      "entry": 168.40,
      "stop": 180.50,
      "targets": [147.00],
      "time_horizon": "3-10 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.38,
      "earnings_date": "2027-02-24",
      "event_trade": false,
      "catalyst": "Salesforce FQ3 FY27 results Dec 2 after close (SiliconANGLE 19:56 ET Dec 2; Reuters via MarketScreener; CNBC live blog Dec 3): FQ4 revenue guide $12.14-12.29B vs $12.34B, EPS $3.39-3.41 vs $3.55, FQ4 cRPO growth ~9% vs ~11% expected, FCF $1.47B vs $1.94B.",
      "thesis": "cRPO deceleration is a leading-indicator miss in a software sector being de-rated on AI disruption; CRM gapped under its 179.91 pre-earnings 20-day low, which is now overhead supply. Enter only on a new post-report low (sell stop 168.40) so the gap must be extending, targeting just above the June 52-week low.",
      "invalidation": "Salesforce announces a new buyback of $10B or more or an activist 13D is disclosed after Dec 3; two or more broker upgrades of CRM dated after Dec 3; or Salesforce raises FQ4 guidance or an approach to acquire Salesforce is reported.",
      "bear_case": "The move already equals the ~9.5-12% implied move, CRM is -27% YTD at ~13x EPS after a $0.70 EPS beat and a raised FY revenue guide, and the 146.32 52-week low sits just under the target; hated names snap back hard."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "PANW",
      "direction": "long",
      "entry_type": "limit",
      "entry": 425.00,
      "stop": 405.00,
      "targets": [465.00],
      "p_target_first": 0.32,
      "reason": "Best long. Post-quantum policy headline (NSA/CISA/ONCD Dec 2, secondhand via CNBC) plus CRWD-ZS consolidation, but +8.1% gap sits 1.1 ATR above the prior 20d high after +14.6% in 5 days; chasing, -0.04R."
    },
    {
      "ticker": "COIN",
      "direction": "short",
      "entry_type": "stop",
      "entry": 94.40,
      "stop": 104.00,
      "targets": [77.00],
      "p_target_first": 0.31,
      "reason": "Crypto crash on quantum-security fears; already a 1.5 ATR gap, with a violent relief-bounce precedent on Dec 1; -0.13R."
    },
    {
      "ticker": "MSFT",
      "direction": "short",
      "entry_type": "stop",
      "entry": 465.90,
      "stop": 484.00,
      "targets": [433.00],
      "p_target_first": 0.33,
      "reason": "Sympathy breakdown at the 468.06 20-day low with no dated catalyst of its own; -0.07R."
    },
    {
      "ticker": "KRE",
      "direction": "long",
      "entry_type": "limit",
      "entry": 66.50,
      "stop": 64.60,
      "targets": [70.80],
      "p_target_first": 0.30,
      "reason": "Fade of an encryption-headline bank selloff the government called 'no immediate threat', but regionals had already broken below the 68.14 20-day low before today and there's no bank-specific catalyst; -0.02R."
    }
  ]
}
```

Sources:
- [TradingKey: US pre-market, Dec 3](https://www.tradingkey.com/analysis/stocks/us-stocks/262333276-us-pre-market-trump-jensen-huang-nvidia-ai-chips-xau-wti-oil-gold-btc-eth-adp-tradingkey)
- [StockInvest: US premarket digest, 2026-12-03](https://stockinvest.us/digest/digest-us-premarket-2026-12-03)
- [Longbridge/Zhitong: Key pre-market news](https://longbridge.com/en/news/307617792)
- [Longbridge: Jobless claims 181,000](https://longbridge.com/en/news/307624625)
- [FXStreet: Initial claims dropped to 181K](https://www.fxstreet.com/news/us-initial-jobless-claims-dropped-to-181k-last-week-202612031339)
- [Bloomberg: Jobless claims lowest since 1960s](https://www.bloomberg.com/news/articles/2026-12-03/us-jobless-claims-decline-to-lowest-since-1960s-in-holiday-week)
- [CNBC: Stock market live updates (Dec 2–3)](https://www.cnbc.com/2026/12/02/stock-market-today-live-updates.html)
- [BusinessToday: Bitcoin crashes 13% below $52,000](https://www.businesstoday.in/personal-finance/news/story/bitcoin-crashes-13-below-52000-can-ai-and-quantum-computing-threaten-cryptocurrency-security-571108-2026-12-03)
- [Yahoo/Bloomberg: Anthropic finds cryptography weaknesses](https://finance.yahoo.com/technology/ai/articles/anthropic-finds-cryptography-weaknesses-no-002436891.html)
- [Yahoo: Crypto breathes a sigh of relief (Dec 1)](https://finance.yahoo.com/markets/crypto/article/crypto-breathes-a-sigh-of-relief-after-anthropics-encryption-disclosure-160520628.html)
- [Analytics Insight: Futures fall as NVIDIA drops after Huang hearing](https://analyticsinsight.net/stocks/us-stock-market-today-nasdaq-sp-500-futures-fall-as-nvidia-drops-after-huang-hearing)
- [SiliconANGLE: Salesforce stock nosedives on soft guidance](https://siliconangle.com/2026/12/02/salesforces-stock-nosedives-as-soft-guidance-undermines-a-stellar-quarter/)
- [MarketScreener: Salesforce shares slide on weaker forecast](https://www.marketscreener.com/news/salesforce-shares-slide-on-weaker-than-expected-revenue-forecast-ce7851dcd08df421)
- [EarningsWatcher: CRM implied move Dec 2026](https://earnings-watcher.com/wiki/crm-earnings-december-2026)
- [Unusual Whales: CRM volatility](https://unusualwhales.com/stock/CRM/volatility)
- [Salesforce FY26 Q4 results, Feb 25, 2026](https://www.salesforce.com/news/press-releases/2026/02/25/fy26-q4-earnings/)
- [Invezz: Salesforce 52-week low, June 2026](https://invezz.com/in/news/2026/06/22/salesforce-stock-hits-52-week-low-amid-record-losing-streak-and-ai-fears/)
- [CrowdStrike: Date of FQ3 2027 results](https://ir.crowdstrike.com/news-releases/news-release-details/crowdstrike-announces-date-fiscal-third-quarter-2027-financial)
- [Forrester: CrowdStrike and Zscaler $43B deal](https://www.forrester.com/blogs/crowdstrike-and-zscaler-the-pre-black-friday-43-billion-deal/)
- [Cboe: Week of 11/30/2026 VIX note](https://www.cboe.com/insights/posts/week-of-11-30-2026-vix-falls-but-the-options-market-isnt-buying-the-rebound/)
- [Investing.com: Why is DexCom stock tumbling today](https://ng.investing.com/news/stock-market-news/why-is-dexcom-stock-tumbling-today-93CH-2841307)
- [Continuum Economics: ISM services preview](https://continuumeconomics.com/a/a60cb001/preview-due-december-3-us-november-ism-services-correcting-from-a-stronger-october)
- [Webull: October 2026 ISM Services 54.5](https://www.webull.com/news/15866099294706688)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-03. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,162.33**
- Cash: $73,348.47
- Session P&L so far: -0.11% (new entries are blocked at -3.0%)
- Gross exposure: $36,887 (36% of equity, cap 150%)
- Net exposure: $+22,741 (+22%, cap +/-100%)
- Risk at stake (entry to stop): $1,522 (1.47% of equity, cap 4.0%) — 2.53% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 480.64 | -49 (-0.3%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 735.92 | +237 (+1.9%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 2 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 5 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| CRM | short | 42 | 168.40 | stop | 180.50 | 147.00 | 2026-12-03 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 156 | 50 | 93 | -0.04R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 60 | 42% |
| 35%-40% | 98 | 28% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 36% of 193 brackets reached target first. Your Brier score is 0.231; saying 36% every time scores 0.230. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 481.13 (10:02 iex) | -0.3% | 482.40 | 481.00 / 479.85-484.78 | 12.70 (2.6%) | 432.75-485.99 | +4.7% / +9.7% | +1.8% | 3.0M |
| SPY | 735.86 (10:05 iex) | -0.4% | 738.86 | 733.10 / 732.98-736.34 | 15.59 (2.1%) | 686.75-775.64 | +0.4% / -2.2% | +2.8% | 63.9M |
| CRM | 172.54 (10:05 iex) | -10.3% | 192.37 | 172.44 / 167.88-174.28 | 8.17 (4.2%) | 179.91-234.36 | -5.3% / -13.5% | -0.5% | 7.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 735.86 (10:05 iex) | -0.4% | 738.86 | 733.10 / 732.98-736.34 | 15.59 (2.1%) | 686.75-775.64 | +0.4% / -2.2% | +2.8% | 63.9M |
| QQQ | 667.48 (10:04 iex) | +0.2% | 666.26 | 663.53 / 663.42-668.78 | 21.21 (3.2%) | 606.23-701.45 | +0.9% / -5.0% | +4.4% | 61.8M |
| IWM | 275.20 (10:05 iex) | -0.6% | 276.97 | 274.80 / 273.63-275.47 | 5.76 (2.1%) | 256.32-286.17 | +1.4% / +0.2% | +3.7% | 27.8M |
| DIA | 509.69 (10:04 iex) | -0.6% | 512.61 | 507.75 / 507.51-509.86 | 8.81 (1.7%) | 479.40-536.00 | +0.5% / -0.3% | +2.6% | 4.0M |
| TLT | 80.05 (10:05 iex) | +0.3% | 79.80 | 80.02 / 79.84-80.09 | 0.82 (1.0%) | 78.80-82.48 | -1.0% / +0.4% | -1.7% | 40.5M |
| GLD | 344.62 (10:05 iex) | +2.7% | 335.41 | 343.57 / 343.22-345.31 | 8.31 (2.5%) | 313.96-380.18 | -3.7% / -8.3% | +3.1% | 10.9M |
| USO | 141.10 (10:04 iex) | -3.0% | 145.46 | 141.51 / 140.75-141.75 | 4.57 (3.1%) | 132.28-154.49 | +2.9% / -2.8% | +7.4% | 4.1M |
| SMH | 462.14 (10:05 iex) | +1.5% | 455.42 | 455.00 / 454.44-462.85 | 29.70 (6.5%) | 393.88-522.20 | -1.3% / -14.2% | +6.7% | 13.6M |
| XLK | 165.43 (10:05 iex) | +0.8% | 164.07 | 164.23 / 163.75-165.75 | 6.92 (4.2%) | 148.09-180.19 | -0.3% / -9.1% | +4.4% | 16.8M |
| XLF | 56.40 (10:05 iex) | -1.4% | 57.21 | 56.07 / 56.02-56.39 | 0.96 (1.7%) | 54.42-60.04 | +0.0% / +2.2% | +2.0% | 41.2M |
| XLE | 63.26 (10:05 iex) | -0.6% | 63.64 | 62.81 / 62.77-63.58 | 1.34 (2.1%) | 59.55-65.95 | +2.2% / -1.2% | +5.3% | 35.0M |
| XLV | 182.60 (10:05 iex) | -0.7% | 183.84 | 182.81 / 182.12-183.27 | 3.54 (1.9%) | 176.71-192.32 | -0.4% / +3.0% | -0.5% | 13.1M |
| XLI | 171.65 (10:05 iex) | +0.4% | 170.88 | 170.50 / 170.44-171.91 | 3.71 (2.2%) | 155.70-172.24 | +3.1% / +2.1% | +5.7% | 9.3M |
| XLY | 120.27 (10:05 iex) | -0.9% | 121.36 | 119.84 / 119.51-120.56 | 2.78 (2.3%) | 112.03-122.92 | +2.0% / +5.3% | +3.1% | 9.8M |
| XLP | 91.19 (10:05 iex) | -0.5% | 91.67 | 90.73 / 90.59-91.26 | 1.38 (1.5%) | 88.87-93.48 | +0.4% / +4.7% | -0.2% | 21.6M |
| XLU | 44.72 (10:05 iex) | +0.5% | 44.50 | 44.35 / 44.32-44.76 | 0.57 (1.3%) | 42.63-44.66 | +2.1% / +5.2% | +2.5% | 24.2M |
| XLB | 52.08 (10:05 iex) | +1.0% | 51.56 | 51.53 / 51.41-52.10 | 1.05 (2.0%) | 48.21-54.63 | +0.1% / +1.3% | +2.8% | 12.5M |
| XLRE | 43.90 (10:04 iex) | +0.3% | 43.79 | 43.61 / 43.54-43.90 | 0.64 (1.5%) | 42.40-45.34 | -0.3% / +2.6% | +0.8% | 7.8M |
| XLC | 108.56 (10:04 iex) | -1.8% | 110.57 | 109.04 / 108.39-109.17 | 2.60 (2.3%) | 99.75-111.35 | +4.0% / +2.6% | +5.9% | 7.1M |
| KRE | 66.69 (10:05 iex) | -2.6% | 68.45 | 66.74 / 66.01-66.80 | 1.26 (1.8%) | 68.14-75.80 | -3.6% / -3.4% | -1.9% | 15.4M |
| XHB | 102.51 (10:04 iex) | +0.2% | 102.30 | 101.59 / 101.50-102.78 | 2.66 (2.6%) | 96.34-108.78 | +0.2% / +3.2% | +1.0% | 2.1M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 345.22 (10:05 iex) | -1.6% | 350.95 | 349.36 / 344.19-349.49 | 7.13 (2.0%) | 338.04-360.83 | -0.1% / +2.0% | -0.9% | 47.5M |
| MSFT | 467.91 (10:05 iex) | -1.8% | 476.54 | 469.70 / 465.51-470.31 | 15.65 (3.3%) | 468.06-558.07 | -6.4% / -7.9% | -3.9% | 29.8M |
| NVDA | 149.43 (10:05 iex) | -1.5% | 151.72 | 146.12 / 146.09-149.50 | 14.15 (9.3%) | 124.30-206.46 | -6.0% / -23.2% | -2.2% | 374.2M |
| AMZN | 256.88 (10:05 iex) | -2.1% | 262.47 | 258.13 / 255.18-258.99 | 10.33 (3.9%) | 235.96-275.34 | +0.9% / +2.7% | +4.0% | 50.4M |
| GOOGL | 289.77 (10:05 iex) | -0.6% | 291.63 | 289.91 / 288.77-291.42 | 12.54 (4.3%) | 262.73-304.97 | +2.3% / -7.0% | +4.5% | 39.7M |
| META | 626.41 (10:05 iex) | -3.1% | 646.30 | 636.99 / 625.00-637.00 | 23.99 (3.7%) | 558.68-655.75 | +4.3% / -3.1% | +9.6% | 16.7M |
| TSLA | 424.12 (10:05 iex) | -0.1% | 424.59 | 420.06 / 418.08-426.34 | 19.59 (4.6%) | 338.15-427.86 | +10.3% / +11.5% | +10.4% | 35.8M |
| AVGO | 341.42 (10:05 iex) | +0.3% | 340.36 | 343.57 / 339.17-345.31 | 20.74 (6.1%) | 278.00-369.82 | +4.2% / +0.6% | +13.0% | 32.7M |
| AMD | 477.09 (10:05 iex) | +4.2% | 457.75 | 464.76 / 464.72-481.34 | 43.91 (9.6%) | 370.40-594.00 | -4.0% / -14.7% | +10.8% | 46.2M |
| ORCL | 105.62 (10:05 iex) | -1.5% | 107.19 | 105.65 / 104.65-106.20 | 7.21 (6.7%) | 99.34-130.77 | -6.6% / -15.4% | -2.1% | 34.6M |
| NFLX | 59.15 (10:05 iex) | -1.8% | 60.20 | 59.30 / 58.91-59.87 | 1.93 (3.2%) | 56.56-67.49 | -1.9% / -7.8% | +2.3% | 38.4M |
| CRM | 172.54 (10:05 iex) | -10.3% | 192.37 | 172.44 / 167.88-174.28 | 8.17 (4.2%) | 179.91-234.36 | -5.3% / -13.5% | -0.5% | 7.7M |
| JPM | 320.03 (10:04 iex) | -1.6% | 325.10 | 317.52 / 317.25-320.98 | 7.51 (2.3%) | 309.18-359.80 | -1.6% / -2.4% | +2.5% | 7.3M |
| GS | 841.08 (10:05 iex) | -0.7% | 846.95 | 831.52 / 830.80-841.27 | 29.56 (3.5%) | 768.19-928.50 | -1.5% / -3.8% | +5.7% | 2.6M |
| BAC | 47.62 (10:04 iex) | -1.8% | 48.50 | 47.19 / 47.01-47.70 | 1.07 (2.2%) | 46.88-53.02 | -1.9% / -5.6% | -0.1% | 35.1M |
| XOM | 162.35 (10:05 iex) | -0.4% | 163.06 | 161.07 / 161.03-163.00 | 3.57 (2.2%) | 156.67-173.51 | -0.0% / -3.0% | +3.1% | 15.4M |
| CVX | 213.86 (10:05 iex) | -0.8% | 215.67 | 211.53 / 211.49-215.05 | 4.40 (2.0%) | 204.31-221.17 | +2.0% / +0.7% | +3.3% | 8.8M |
| LLY | 1,397.05 (10:05 iex) | -1.0% | 1,410.55 | 1,414.00 / 1,392.49-1,415.85 | 38.35 (2.7%) | 1,331.60-1,475.25 | +1.0% / +8.5% | +0.2% | 3.2M |
| UNH | 364.68 (10:05 iex) | +1.5% | 359.25 | 360.26 / 359.79-367.14 | 15.94 (4.4%) | 319.13-416.02 | -3.9% / -6.6% | +5.1% | 7.9M |
| JNJ | 265.95 (10:05 iex) | -0.6% | 267.53 | 266.74 / 264.65-267.48 | 6.24 (2.3%) | 263.37-288.81 | -2.5% / +0.3% | -3.2% | 8.6M |
| WMT | 125.68 (10:05 iex) | -0.8% | 126.64 | 125.33 / 125.05-126.06 | 2.85 (2.2%) | 123.03-133.19 | -1.1% / +5.8% | -4.3% | 26.0M |
| COST | 1,101.47 (10:05 iex) | +1.0% | 1,090.29 | 1,085.55 / 1,083.96-1,105.44 | 16.68 (1.5%) | 1,000.40-1,101.30 | +2.3% / +10.3% | -0.1% | 2.7M |
| HD | 353.50 (10:05 iex) | -0.1% | 354.00 | 351.48 / 350.50-353.87 | 8.80 (2.5%) | 328.15-361.27 | +1.9% / +10.6% | +0.7% | 5.5M |
| CAT | 598.28 (10:03 iex) | +2.1% | 586.16 | 590.82 / 587.00-598.28 | 26.12 (4.5%) | 508.11-613.57 | +3.0% / -13.9% | +8.4% | 3.9M |
| BA | 171.80 (10:04 iex) | -0.6% | 172.90 | 172.89 / 171.64-173.29 | 5.13 (3.0%) | 155.56-179.19 | +2.6% / -3.6% | +5.7% | 7.1M |
| DAL | 83.87 (10:04 iex) | +1.4% | 82.71 | 82.63 / 82.41-84.28 | 2.87 (3.5%) | 79.64-92.52 | -3.6% / -0.1% | -2.1% | 5.7M |
| UAL | 108.71 (10:04 iex) | +1.6% | 106.99 | 106.83 / 106.31-109.06 | 4.67 (4.4%) | 100.28-122.08 | -2.7% / -0.5% | -0.8% | 5.1M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| PANW | 465.17 (10:05 iex) | +15.0% | 404.58 | 446.24 / 444.91-468.08 | 22.93 (5.7%) | 301.28-411.85 | +16.9% / +10.0% | +14.6% | 8.4M |
| ZS | 299.61 (10:04 iex) | +13.1% | 264.94 | 289.30 / 288.10-304.47 | 16.73 (6.3%) | 180.47-265.60 | +23.6% / +21.0% | +14.4% | 3.8M |
| CRWD | 269.24 (10:05 iex) | +12.5% | 239.25 | 260.75 / 259.67-273.64 | 15.40 (6.4%) | 194.70-256.73 | +5.8% / -2.0% | +13.5% | 12.3M |
| BIIB | 291.54 (10:04 iex) | +12.3% | 259.67 | 273.58 / 271.00-296.00 | 7.73 (3.0%) | 240.00-269.98 | +2.0% / +6.9% | -3.5% | 1.1M |
| NET | 368.96 (10:05 iex) | +11.8% | 329.98 | 367.57 / 363.09-378.00 | 21.24 (6.4%) | 233.62-338.07 | +11.3% / +4.6% | +14.9% | 4.3M |
| OKTA | 234.19 (10:04 iex) | +11.3% | 210.34 | 228.96 / 228.56-242.27 | 15.64 (7.4%) | 164.18-223.49 | +9.9% / +3.9% | +6.2% | 3.9M |
| FTNT | 163.94 (10:05 iex) | +10.9% | 147.84 | 159.03 / 157.76-166.01 | 6.59 (4.5%) | 118.62-148.65 | +13.2% / -5.8% | +11.6% | 5.2M |
| SNDK | 97.84 (10:05 iex) | +8.6% | 90.07 | 93.73 / 93.66-99.36 | 11.52 (12.8%) | 67.02-140.03 | -8.7% / -40.4% | +15.5% | 123.0M |
| DXCM | 71.19 (10:05 iex) | -16.3% | 85.09 | 73.31 / 70.79-73.93 | 2.82 (3.3%) | 78.75-90.25 | +2.9% / +2.0% | +0.5% | 3.8M |
| MSTR | 71.88 (10:05 iex) | -14.4% | 83.97 | 73.29 / 70.20-73.86 | 7.96 (9.5%) | 70.37-146.07 | -16.9% / -35.4% | +8.3% | 23.0M |
| COIN | 98.69 (10:05 iex) | -8.7% | 108.10 | 97.91 / 95.43-99.79 | 7.31 (6.8%) | 94.88-153.33 | -9.4% / -29.2% | +5.6% | 8.7M |
| MRNA | 235.83 (10:05 iex) | -6.7% | 252.67 | 247.34 / 235.04-248.03 | 16.14 (6.4%) | 189.98-280.80 | +9.5% / +15.7% | +11.1% | 10.6M |
| HUBS | 189.95 (10:05 iex) | -5.9% | 201.78 | 194.04 / 187.69-195.53 | 13.51 (6.7%) | 188.25-237.24 | -2.1% / -8.7% | -1.7% | 1.7M |
| AFRM | 63.01 (10:04 iex) | -5.7% | 66.80 | 65.04 / 62.60-65.30 | 3.41 (5.1%) | 53.58-77.59 | +4.9% / -3.6% | +12.4% | 5.3M |
| NOW | 85.58 (10:05 iex) | -5.0% | 90.04 | 87.00 / 83.95-87.18 | 4.23 (4.7%) | 86.85-112.35 | -6.2% / -25.7% | -1.9% | 16.4M |
| APP | 403.65 (10:05 iex) | -4.4% | 422.37 | 414.67 / 400.72-417.53 | 23.70 (5.6%) | 249.84-438.21 | +8.9% / +32.2% | +10.8% | 6.2M |
