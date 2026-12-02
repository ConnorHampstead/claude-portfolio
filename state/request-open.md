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

# Pre-market brief: Wednesday 2026-12-02, 09:05 ET (15:05 Stockholm, ET+6)

No new trades this morning. The SPY long keeps its bracket. The best long and the best short I found both come out at zero or below on my own numbers. The one setup that might qualify is a GitLab long, and it depends on how the opening range trades, so it goes to the 10:05 review with fixed conditions.

### 1. Tape

**Overnight:**
- Index futures split. Nasdaq-100 futures were 0.8–1.0% lower at 05:30–06:20 ET. ES was −0.2% and YM +0.3–0.4% (Newsquawk; The Company Chronicle).
- Semis and software are dragging after results last night. Marvell is −6.2% on margin guidance: revenue guidance was above consensus, but below the most bullish estimate. Credo is about −10%, MongoDB −9.5%, Okta −4%, NetApp −4.8%.
- Bloomberg and Reuters report that the DOJ subpoenaed Nvidia as a witness in chip-smuggling probes. This follows Huang's House testimony. NVDA is −1.0% at 154.80.
- The Alpaca table now shows SPY +0.2% at 740.27 and QQQ −0.4% at 667.32, so the index damage has narrowed since 06:00.

**Macro:**
- The 10-year is at about 5.05%. It rose 11.5bp on Tuesday after the ISM and JOLTS beats and did not move on ADP.
- A 25bp hike on Dec 9 is about 94% priced. A 50bp hike is about 6% (Jin10/CME via Binance Square; Robinhood prediction markets). The number is from a single aggregator, but two sources agree.
- On Dec 1 Trump said the US "no longer needs" a deal with Iran and will keep the blockade (CBS live updates). Tankers hit mines in Hormuz (IRGC via Newsquawk). Brent is about $95–96, after falling about 21% in November on hopes of a deal.
- Gold is +1.6% (GLD). I saw VIX at about 19.3, a three-week low, but only in one source (PremarketDaily).
- Buffett died Tuesday evening. BRK.B was −0.9% after hours. That is not a trade.

**Regime:** a bear-market rally (SPY +2.3% over 5 days, still 2.2% under its 50-day average) with sharp rotation. Money is leaving AI, semis and high-multiple software for energy, healthcare and value.

**Edge:** neither side has an edge I can trade at the index level. The dispersion inside it is the story.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 08:15 | 14:15 | ADP, November | **Actual 76k** against 80k (Reuters). October was revised down to 67k from 86k. The 10-year did not move (5.046% before, 5.048% after). | SPY (held), TLT pass |
| 10:30 | 16:30 | EIA crude inventories | API showed −1.2M against −0.4M expected (Newsquawk) | XLE pass |
| After close | ~22:05 | Salesforce and Snowflake earnings | — | Software (MDB pass) |
| Thu 08:30 / 10:00 | 14:30 / 16:00 | Jobless claims (195k consensus), ISM Services (54.5 consensus) | — | SPY, TLT |
| Thu | — | Huang testifies publicly to Senate Banking | — | Semis (SMH pass) |
| Fri 08:30 | 14:30 | November payrolls | 86–90k consensus, unemployment 4.1% | All |
| Dec 9 14:00 | 20:00 | FOMC | 25bp hike about 94% priced | All |

I couldn't verify a Beige Book date for this cycle.

**Correction to yesterday:** CrowdStrike reported its Q3 FY27 results on **Nov 23**, not last night. The BusinessWire release is dated 2026-11-23, with ARR of $6.26B (+27%) and the $43.9B all-stock Zscaler deal. Yesterday's "wait for CRWD tonight" plan for the cyber group rested on a wrong date. CRWD is −2.1% today in sympathy with Okta, and there is nothing to act on.

### 3. Open positions and resting entries

**SPY long, 17 @ 721.96, last 740.27. Session 4 of 10. HOLD, bracket 692 / 760 unchanged.**
- Invalidation 1, a daily VIX close above 32: **not met**. VIX was about 19.3, a three-week low.
- Invalidation 2, FedWatch above 50% for a 50bp December hike: **not met**. It is about 6%.
- SPY has no binary event of its own, and both bracket legs are live.

**Resting entries:** none.

### 4. New plays

None. Each candidate is below, in section 6 and in `passed`.

### 5. Both sides

**Best long: XLE.**
- **Levels:** limit 63.10 (the prior close, a gap fill), stop 61.20, target 67.40 (the top of the 20-day range at 67.48). That is 2.26R.
- **P(target first): 0.31. Value: about +0.01R.**
- **Catalyst (verified):** Trump's Dec 1 statement and the tanker mine strikes. Brent was +4.8% on Dec 1. In November oil had priced a deal that has now been withdrawn, so a repricing back up is plausible.
- **Why the probability is low:**
  - The target sits 3.2 ATR (1.34) from the entry.
  - The only drift argument is geopolitical headlines, and they cut both ways: Qatar reaffirmed its mediation the same day.
  - A driftless walk with this bracket gives about 0.30.
- **Stop placement:** about 1.4 ATR under the entry, in the middle of the 5-day advance from about 59.86. If price trades there, the Dec 1 repricing has been undone.
- **Verdict:** breakeven at best, so it is a pass.

**Best short: MDB.**
- **Levels:** sell limit 318.00, about the 20-day average (≈318.8) and half of the gap filled. Stop 338.00, above the 336.00 prior close. Target 282.00, about the 20-day low of 281.73. That is 1.8R.
- **P(target first): 0.33. Value: about −0.08R.**
- **Catalyst (verified at source):** the SEC 8-K of Dec 1. Revenue was $781.7M (+24%) against $761.75M expected, and the full-year guide was raised to $3.055–3.060B. But Atlas added only about 1,300 net new customers, the fewest in two years. Growth slowed to 24% from 30%, and the company has an interim CEO.
- **Why the probability is low:**
  - The surprise was positive and the price reaction negative. When those two point opposite ways, the drift after earnings is weak.
  - The gap (about 1.7 ATR) roughly met the 12.1% move options had priced.
  - The stock had run +7.5% over 5 days into the print.
  - Snowflake reports tonight and can move it either way.

### 6. Passing on

| Idea | Levels | P | Value | Why not |
|---|---|---|---|---|
| **TLT short** | market 79.94, stop 81.25 (above the 81.18 close of two days ago, 1.6 ATR), target 77.85 (under the 78.80 20-day low), 1.6R | 0.32 | −0.17R | Yesterday's test was half met. TLT closed at 79.88, under 80.00, but the 10-year is 5.05%, below the 5.06% bar. ADP was soft and did not move yields. Payrolls Friday decides it, and I have no edge on which way. |
| **GTLB long** | market 60.44, stop 53.90 (under the midpoint of the gap), target 71.00, 1.6R | 0.36 | −0.06R | Strong print: net ARR growth rose to 56% from 42%, FY guidance was raised, and it gapped above the 58.01 52-week high. Against it, the coverage is 7 Holds and 1 Sell, targets of $57–70 already sit around the price, and the Q2 rally faded 8.7% in the following month. I couldn't verify its ATR. The trade depends on how the open trades, so it goes to the review (section 7). |
| **TTWO long** | market 247.35, stop 229.00 (1.3 ATR), target 280.00, 1.78R | 0.32 | −0.11R | The catalyst (GTA VI, $3.79B day-one sales) is dated Nov 20, 8 sessions old. The stock is +15% over 5 days and +23% on the month, and I found nothing dated today. That is chasing. I didn't verify the earnings date. |
| **SMH short** | sell limit 467.00 (gap fill), stop 500.00, target 405.00, 1.88R | 0.30 | −0.14R | The catalysts are dated: MRVL and CRDO guidance, the NVDA subpoena, Huang's Thursday hearing. But it is shorting into a 3-day AI rebound with a 6.6% ATR, and the subpoena names Nvidia as a witness, not a target. |
| MRVL, OKTA, CRDO, NTAP shorts | — | — | — | All four beat the quarter and the price fell anyway, which gives the same weak drift signal as MDB. MRVL's ATR is 9.4%, and CRDO and NTAP aren't in the market data table. No levels. |
| AMGN long | — | — | — | Cramer cites a Wells Fargo upgrade with a $550 target, but I couldn't confirm it anywhere else. It would be a coverage change sitting near the 20-day high anyway. |
| PINS, NVDA, KRE, GLD | — | — | — | PINS is takeover speculation from a compensation filing, with nothing dated today. NVDA's ATR of 9% makes any 2R target unrealistic. KRE has no dated catalyst. GLD's bounce comes on a geopolitical bid into a gold downtrend, which works against a short here. |

**What would get me to act:**
- **XLE:** a fill at 63.10 or better with Brent holding $95 or more and a verified escalation.
- **TLT:** a payrolls print of 150k or more with the 10-year closing 5.10% or higher.
- **GTLB:** the conditions in section 7.

### 7. For the post-open review

**GTLB long.** At 10:05, buy at market only if both hold:
- (a) last trade is 59.00 or higher, and
- (b) the low from 09:30 to 10:00 held at 56.50 or above, so buyers defended near the old 58.01 high, well above the gap midpoint of about 54.10.

If both hold:
- **Bracket:** stop 53.90, target = entry + 1.6 × (entry − 53.90).
- **Size:** `risk_pct` 0.5, for unusual gap risk and an unverified ATR. Conviction 3.
- **P(target first):** 0.38. That is above the 36% base for one reason: a positive earnings surprise and a positive price reaction together, at a new 52-week high.
- **Earnings:** about 2027-03-08 (Investing.com, tentative). Not an event trade.
- **Volume:** sources put ADV at 2.4–7M shares. Confirm it is above 1M before placing.

If GTLB is below 58.01 at 10:05, or its opening low broke 56.50: no trade.

**SPY:** nothing to do. **MDB, XLE, TLT:** nothing before 10:05 changes these passes. EIA comes out at 10:30, after the review.

### 8. Book state

- **Exposure:** gross 12% / net +12% (caps 150% / ±100%). No sector concentration.
- **Risk at stake:** 0.49% of the 4.0% cap. 1 of 8 slots used. Nothing new is placed this morning.

```json
{
  "date": "2026-12-02",
  "no_trade": true,
  "session_note": "Rotation tape: NQ -0.8% on MRVL/CRDO/MDB/OKTA and NVDA DOJ subpoena news, Dow +0.4%, 10y 5.05%, Brent ~$95 after Trump dropped Iran deal pursuit; ADP 76k vs 80k, no yield move. Best long (XLE 63.10 limit) ~0R and best short (MDB 318 limit) -0.08R on my own numbers, so no trade. Would act on GTLB at the 10:05 review if >=59.00 with opening low >=56.50; XLE on a fill <=63.10 with Brent >=$95 and verified escalation; TLT short on NFP >=150k with 10y close >=5.10%.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "XLE",
      "direction": "long",
      "entry_type": "limit",
      "entry": 63.10,
      "stop": 61.20,
      "targets": [67.40],
      "p_target_first": 0.31,
      "reason": "Best long. Catalyst verified (Trump Dec 1 'no deal needed', Hormuz mine strikes, Brent +4.8%), but target is 3.2 ATR away and the only drift case is two-way geopolitical headlines; 2.26R at 0.31 is ~+0.01R."
    },
    {
      "ticker": "MDB",
      "direction": "short",
      "entry_type": "limit",
      "entry": 318.00,
      "stop": 338.00,
      "targets": [282.00],
      "p_target_first": 0.33,
      "reason": "Best short. 8-K Dec 1: beat-and-raise but fewest Atlas net adds in 2 years, growth 24% from 30%, interim CEO. Surprise and price reaction point opposite ways, so drift is weak; gap met the ~12% implied move; SNOW reports tonight. 1.8R at 0.33 is -0.08R."
    },
    {
      "ticker": "TLT",
      "direction": "short",
      "entry_type": "market",
      "entry": 79.94,
      "stop": 81.25,
      "targets": [77.85],
      "p_target_first": 0.32,
      "reason": "Yesterday's test half met: TLT closed 79.88 < 80.00, but the 10y is ~5.05%, under the 5.06% bar, and ADP left yields flat. Payrolls Friday is a coin flip; 1.6R at 0.32 is -0.17R."
    },
    {
      "ticker": "GTLB",
      "direction": "long",
      "entry_type": "market",
      "entry": 60.44,
      "stop": 53.90,
      "targets": [71.00],
      "p_target_first": 0.36,
      "reason": "Q3 FY27 net ARR growth up to 56% from 42%, guide raised, gap above the 58.01 52-week high. But coverage is 7 Hold / 1 Sell, targets $57-70 sit around the price, the post-Q2 rally faded, and the ATR is unverified. Left to the 10:05 review with conditions; -0.06R as a pre-market entry."
    },
    {
      "ticker": "TTWO",
      "direction": "long",
      "entry_type": "market",
      "entry": 247.35,
      "stop": 229.00,
      "targets": [280.00],
      "p_target_first": 0.32,
      "reason": "GTA VI $3.79B day-one release is dated Nov 20 (8 sessions old); +15% in 5 days, nothing dated today. Chasing; -0.11R."
    },
    {
      "ticker": "SMH",
      "direction": "short",
      "entry_type": "limit",
      "entry": 467.00,
      "stop": 500.00,
      "targets": [405.00],
      "p_target_first": 0.30,
      "reason": "Dated catalysts (MRVL/CRDO guidance, NVDA DOJ witness subpoena, Huang Senate hearing Thu), but this shorts a 3-day AI rebound with a 6.6% ATR; -0.14R."
    }
  ]
}
```

Sources:
- [Newsquawk Daily US Opening News, 2 Dec 2026](https://www.newsquawk.com/headlines/newsquawk-daily-us-opening-news---2nd-december-2026)
- [CNBC: Cramer's top 10 things to watch, Dec 2](https://www.cnbc.com/investingclub/2026/12/02/jim-cramers-top-10-things-to-watch-in-the-stock-market-wednesday.html)
- [PremarketDaily: Marvell's soft outlook and $95 oil](https://premarketdaily.com/2026/12/02/marvells-soft-outlook-and-95-oil-put-nasdaq-futures-on-the-defensive/)
- [The Company Chronicle: Before the bell, Dec 2](https://thecompanychronicle.com/story/before-the-bell-december-2-2026)
- [Unusual Whales: Premarket brief, Dec 2](https://unusualwhales.com/news/premarket-brief-stocks-mongodb-credo-marvell-2026-12-02)
- [ADP: November 2026 National Employment Report](https://mediacenter.adp.com/2026-12-02-ADP-National-Employment-Report-Private-Sector-Employment-Increased-by-76,000-Jobs-in-November)
- [The Company Chronicle: ADP 76k vs 80k forecast](https://thecompanychronicle.com/story/adp-november-2026-76000-jobs-below-80000-forecast-revised-october-67000-december-2-2026)
- [The Private Banker: Treasuries little changed after ADP](https://leprivatebanker.com/2026/12/02/u-s-private-payrolls-rise-76000-in-november-as-october-is-cut-to-67000-leaving-treasuries-little-changed-before-fridays-jobs-report/)
- [Binance Square / Jin10: CME FedWatch 94.1% 25bp, 5.9% 50bp](https://www.binance.com/en/square/post/11-30-2026-cme-fedwatch-94-1-probability-of-a-25-basis-point-fed-hike-in-december-393974695997130)
- [CBS: Trump says US no longer needs Iran deal](https://www.cbsnews.com/live-updates/iran-war-trump-no-need-peace-deal-strait-of-hormuz-attacks-continue/)
- [Yahoo Finance: Oil surges 5% as Trump shuts down Iran deal prospect](https://finance.yahoo.com/energy/articles/oil-price-surges-5-trump-191702155.html)
- [BigGo Finance: Brent settles $94.79 after mine strikes](https://finance.biggo.com/news/08db528a-8479-451f-b629-f851b93995ac)
- [DiscoveryAlert: Why crude fell 20% in November](https://discoveryalert.com/analysis/crude-oil-price-fall-hormuz-attacks-november-2026/)
- [OPEC+ December output (StarAdvertiser)](https://www.staradvertiser.com/2026/11/01/breaking-news/opec-keeps-december-oil-output-targets-steady-as-iran-war-disrupt-flows/)
- [Quartz: DOJ subpoenaed Nvidia as witness](https://qz.com/doj-subpoenas-nvidia-witness-china-chip-smuggling-probe-120226)
- [Yahoo Finance: Nvidia shares fall after DOJ subpoena report](https://finance.yahoo.com/technology/articles/nvidia-shares-fall-report-doj-111557195.html)
- [SEC: MongoDB Q3 FY27 release (8-K)](https://www.sec.gov/Archives/edgar/data/0001441816/000162828026076462/mdb-103126xex991xrelease.htm)
- [24/7 Wall St: MongoDB fewest Atlas customer adds](https://247wallst.com/investing/2026/12/02/mongodb-added-its-fewest-atlas-customers-in-2-years-and-the-stock-is-falling/)
- [Investing.com: Why GitLab is surging](https://www.investing.com/news/stock-market-news/why-is-gitlab-stock-surging-today-93CH-5060677)
- [Investing.com: GitLab, time for profit-taking?](https://www.investing.com/news/stock-market-news/gitlab-stock-time-for-profittaking-after-a-27-postearnings-rally-93CH-5061588)
- [TipRanks: GitLab analysts raise targets](https://www.tipranks.com/news/why-is-gitlab-stock-rallying-over-25-today-and-why-are-analysts-raising-price-targets)
- [Benzinga: GitLab +30% premarket](https://www.benzinga.com/trading-ideas/movers/26/12/63780271/why-gitlab-shares-are-trading-higher-by-over-30-here-are-20-stocks-moving-premarket)
- [Okta Q3 FY27 (Quartz)](https://qz.com/okta-stock-falls-light-guidance-earnings-beat-120226)
- [BusinessWire: CrowdStrike Q3 FY27 results (Nov 23)](https://www.businesswire.com/news/home/20261123147150/en/CrowdStrike-Reports-Third-Quarter-Fiscal-Year-2027-Financial-Results)
- [Take-Two IR: GTA VI $3.79B day-one sales (Nov 20)](https://www.take2games.com/ir/news/grand-theft-auto-vi-shatters-entertainment-box-office-records)
- [Wisevoter: Take-Two rises on GTA VI sales](https://wisevoter.com/world/us/2026/12/01/take-two-gta-vi-launch-stock-targets)
- [Yahoo Finance: Pinterest (takeover speculation)](https://finance.yahoo.com/quote/PINS/)
- [Fox Business: Warren Buffett dies at 96](https://www.foxbusiness.com/business-leaders/warren-buffett-billionaire-investor-who-built-berkshire-hathaway-dies-96)
- [Forbes: Berkshire shares fall premarket](https://www.forbes.com/sites/siladityaray/2026/12/02/berkshire-hathaway-shares-fall-in-premarket-after-warren-buffetts-death/)
- [Continuum Economics: ISM Services preview (due Dec 3)](https://continuumeconomics.com/a/3f74d61d/preview-due-december-3-us-november-ism-services-correcting-from-a-stronger-october)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Wednesday 2026-12-02. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,281.84**
- Cash: $90,700.48
- Session P&L so far: +0.02% (new entries are blocked at -3.0%)
- Gross exposure: $12,581 (12% of equity, cap 150%)
- Net exposure: $+12,581 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $509 (0.49% of equity, cap 4.0%) — 3.51% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| SPY | long | 17 | 721.96 | 740.08 | +308 (+2.5%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **SPY**, opened 2026-11-27 (session 4 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 152 | 50 | 90 | -0.03R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 60 | 42% |
| 35%-40% | 95 | 28% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 36% of 190 brackets reached target first. Your Brier score is 0.233; saying 36% every time scores 0.231. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| SPY | 740.04 (10:05 iex) | +0.1% | 739.05 | 737.95 / 736.75-741.24 | 16.17 (2.2%) | 686.75-775.64 | +0.3% / -2.2% | +2.3% | 63.8M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 740.04 (10:05 iex) | +0.1% | 739.05 | 737.95 / 736.75-741.24 | 16.17 (2.2%) | 686.75-775.64 | +0.3% / -2.2% | +2.3% | 63.8M |
| QQQ | 667.03 (10:05 iex) | -0.4% | 670.01 | 665.46 / 663.27-669.41 | 22.13 (3.3%) | 606.23-701.45 | +1.3% / -4.7% | +2.9% | 61.8M |
| IWM | 277.41 (10:05 iex) | +0.7% | 275.52 | 275.37 / 274.75-277.50 | 5.77 (2.1%) | 256.32-286.17 | +0.8% / -0.4% | +3.7% | 27.8M |
| DIA | 514.11 (10:03 iex) | +1.0% | 509.16 | 510.06 / 509.99-514.12 | 8.78 (1.7%) | 479.40-536.00 | -0.2% / -1.0% | +2.7% | 4.1M |
| TLT | 79.80 (10:04 iex) | -0.1% | 79.88 | 79.75 / 79.65-79.86 | 0.83 (1.0%) | 78.80-82.48 | -0.9% / +0.4% | -1.8% | 40.6M |
| GLD | 334.75 (10:05 iex) | +1.2% | 330.62 | 333.94 / 333.88-335.80 | 8.23 (2.5%) | 313.96-380.18 | -5.4% / -9.9% | -0.7% | 10.8M |
| USO | 146.33 (10:03 iex) | +1.9% | 143.55 | 145.55 / 145.39-146.39 | 4.64 (3.2%) | 132.28-158.52 | +1.1% / -4.0% | +7.6% | 4.2M |
| SMH | 458.18 (10:05 iex) | -1.9% | 467.13 | 458.31 / 455.12-462.27 | 30.79 (6.6%) | 393.88-524.70 | +0.5% / -12.5% | +1.5% | 13.6M |
| XLK | 164.11 (10:05 iex) | -0.9% | 165.54 | 163.70 / 162.98-164.86 | 7.24 (4.4%) | 148.09-180.19 | +0.2% / -8.6% | +1.9% | 16.7M |
| XLF | 57.49 (10:04 iex) | +1.2% | 56.84 | 56.97 / 56.93-57.56 | 0.96 (1.7%) | 54.42-60.04 | -0.6% / +1.7% | +2.1% | 41.5M |
| XLE | 64.14 (10:05 iex) | +1.7% | 63.09 | 63.73 / 63.52-64.12 | 1.34 (2.1%) | 59.55-67.48 | +1.1% / -2.0% | +5.4% | 35.4M |
| XLV | 184.20 (10:05 iex) | +1.9% | 180.79 | 182.00 / 181.88-184.66 | 3.42 (1.9%) | 176.71-192.32 | -2.0% / +1.4% | +0.8% | 13.1M |
| XLI | 172.09 (10:05 iex) | +1.2% | 170.02 | 169.96 / 169.75-172.16 | 3.72 (2.2%) | 155.70-172.40 | +2.6% / +1.6% | +4.6% | 9.5M |
| XLY | 121.61 (10:04 iex) | +0.2% | 121.41 | 121.39 / 120.80-121.80 | 2.78 (2.3%) | 112.03-122.92 | +2.2% / +5.5% | +3.8% | 10.0M |
| XLP | 91.35 (10:05 iex) | +0.9% | 90.52 | 90.89 / 90.73-91.44 | 1.37 (1.5%) | 88.87-93.48 | -0.7% / +3.6% | +0.2% | 21.8M |
| XLU | 44.30 (10:05 iex) | +0.9% | 43.89 | 44.00 / 43.97-44.35 | 0.54 (1.2%) | 42.63-44.40 | +0.8% / +4.0% | +1.3% | 24.3M |
| XLB | 52.02 (10:04 iex) | +0.6% | 51.70 | 51.92 / 51.47-52.03 | 1.04 (2.0%) | 48.21-54.63 | +0.2% / +1.6% | +3.6% | 12.7M |
| XLRE | 43.88 (10:03 iex) | +0.7% | 43.56 | 43.67 / 43.52-43.90 | 0.63 (1.4%) | 42.40-45.34 | -0.8% / +2.1% | +1.5% | 7.9M |
| XLC | 110.34 (10:05 iex) | -0.5% | 110.89 | 111.28 / 110.21-111.35 | 2.58 (2.3%) | 99.75-111.16 | +4.8% / +2.8% | +7.0% | 7.6M |
| KRE | 69.28 (10:04 iex) | +0.6% | 68.89 | 68.96 / 68.62-69.36 | 1.24 (1.8%) | 68.14-75.80 | -3.3% / -2.9% | -0.9% | 15.5M |
| XHB | 102.82 (10:05 iex) | +0.7% | 102.08 | 102.73 / 101.47-102.93 | 2.66 (2.6%) | 96.34-108.78 | +0.0% / +3.1% | +2.4% | 2.1M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 350.86 (10:05 iex) | -0.1% | 351.19 | 352.01 / 349.46-352.31 | 7.45 (2.1%) | 325.08-360.83 | +0.3% / +2.1% | +0.6% | 49.1M |
| MSFT | 473.05 (10:05 iex) | -0.5% | 475.46 | 476.18 / 468.06-476.22 | 16.09 (3.4%) | 471.96-558.07 | -7.0% / -8.2% | -3.5% | 29.6M |
| NVDA | 150.69 (10:05 iex) | -3.7% | 156.42 | 153.12 / 149.82-153.27 | 14.25 (9.1%) | 124.30-208.81 | -4.7% / -21.5% | -5.1% | 368.5M |
| AMZN | 263.31 (10:05 iex) | +0.3% | 262.48 | 264.99 / 263.10-267.00 | 10.56 (4.0%) | 235.96-275.34 | +1.2% / +2.8% | +2.8% | 49.5M |
| GOOGL | 293.64 (10:05 iex) | -2.1% | 299.98 | 298.42 / 293.56-299.94 | 12.48 (4.2%) | 262.73-304.97 | +5.5% / -4.7% | +6.3% | 39.7M |
| META | 642.89 (10:05 iex) | -0.8% | 647.97 | 651.74 / 641.80-655.75 | 24.17 (3.7%) | 558.68-652.55 | +4.8% / -3.1% | +8.4% | 16.8M |
| TSLA | 419.80 (10:05 iex) | -1.1% | 424.46 | 420.00 / 415.43-422.00 | 19.82 (4.7%) | 338.15-425.66 | +10.6% / +11.8% | +10.1% | 35.9M |
| AVGO | 340.12 (10:05 iex) | -0.5% | 341.86 | 340.04 / 336.79-341.70 | 21.88 (6.4%) | 278.00-369.82 | +4.8% / +0.9% | +9.0% | 32.7M |
| AMD | 465.26 (10:05 iex) | +0.3% | 463.70 | 453.95 / 452.27-469.40 | 46.41 (10.0%) | 370.40-594.00 | -3.0% / -14.2% | +2.3% | 46.8M |
| ORCL | 107.12 (10:05 iex) | -1.9% | 109.23 | 107.53 / 105.55-108.56 | 7.77 (7.1%) | 99.34-130.77 | -5.6% / -14.4% | -3.9% | 37.6M |
| NFLX | 59.82 (10:05 iex) | -2.0% | 61.02 | 61.00 / 59.75-61.29 | 1.95 (3.2%) | 56.56-67.49 | -0.8% / -6.8% | +5.0% | 38.6M |
| CRM | 194.50 (10:05 iex) | +0.0% | 194.49 | 193.97 / 193.75-196.57 | 8.12 (4.2%) | 179.91-234.36 | -5.0% / -12.9% | +4.9% | 7.3M |
| JPM | 329.23 (10:05 iex) | +1.6% | 324.11 | 326.23 / 324.72-329.89 | 7.40 (2.3%) | 309.18-359.80 | -2.1% / -2.8% | +2.4% | 7.3M |
| GS | 856.43 (10:05 iex) | +1.5% | 844.02 | 840.00 / 837.94-858.95 | 29.62 (3.5%) | 768.19-928.50 | -2.0% / -4.4% | +3.1% | 2.6M |
| BAC | 49.30 (10:05 iex) | +1.2% | 48.70 | 49.09 / 48.73-49.34 | 1.05 (2.1%) | 46.88-53.02 | -1.6% / -5.5% | +1.2% | 35.9M |
| XOM | 164.26 (10:05 iex) | +1.3% | 162.11 | 165.12 / 162.91-165.60 | 3.48 (2.1%) | 156.67-179.17 | -1.0% / -3.5% | +3.3% | 15.5M |
| CVX | 217.31 (10:04 iex) | +1.7% | 213.61 | 216.12 / 215.27-217.34 | 4.28 (2.0%) | 204.31-225.69 | +0.8% / -0.1% | +3.6% | 8.8M |
| LLY | 1,411.00 (10:04 iex) | +2.5% | 1,376.94 | 1,390.80 / 1,390.55-1,420.99 | 36.88 (2.7%) | 1,331.60-1,475.25 | -1.4% / +6.4% | +0.9% | 3.2M |
| UNH | 354.06 (10:05 iex) | +1.0% | 350.60 | 354.20 / 351.19-357.82 | 15.80 (4.5%) | 319.13-416.02 | -6.8% / -8.9% | +4.3% | 7.8M |
| JNJ | 268.79 (10:04 iex) | +1.1% | 265.81 | 267.19 / 266.83-270.83 | 6.19 (2.3%) | 263.37-288.81 | -3.1% / -0.3% | -1.1% | 8.5M |
| WMT | 128.35 (10:05 iex) | +0.8% | 127.35 | 127.15 / 126.85-128.73 | 2.84 (2.2%) | 123.03-133.19 | -0.5% / +6.6% | -1.7% | 25.5M |
| COST | 1,084.87 (10:04 iex) | +0.7% | 1,077.06 | 1,083.27 / 1,078.19-1,086.58 | 17.26 (1.6%) | 991.23-1,101.30 | +1.6% / +9.5% | +0.9% | 2.7M |
| HD | 357.82 (10:05 iex) | +0.7% | 355.28 | 357.31 / 354.31-360.61 | 8.92 (2.5%) | 330.31-363.65 | +2.0% / +10.6% | +2.7% | 5.5M |
| CAT | 599.92 (10:04 iex) | +1.7% | 590.01 | 586.00 / 586.00-601.96 | 26.83 (4.5%) | 508.11-628.30 | +3.3% / -13.9% | +7.9% | 3.9M |
| BA | 177.12 (10:04 iex) | +2.0% | 173.57 | 174.29 / 173.95-177.72 | 4.96 (2.9%) | 155.56-179.19 | +3.0% / -3.5% | +6.9% | 7.1M |
| DAL | 83.40 (10:03 iex) | +0.2% | 83.23 | 83.05 / 82.51-83.67 | 2.86 (3.4%) | 79.64-92.52 | -3.0% / +0.5% | -1.3% | 5.8M |
| UAL | 107.80 (10:04 iex) | +0.6% | 107.18 | 106.66 / 106.65-108.57 | 4.64 (4.3%) | 100.28-122.08 | -2.6% / -0.5% | -1.4% | 5.2M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| MRNA | 258.40 (10:05 iex) | +8.3% | 238.53 | 239.09 / 238.03-259.48 | 15.43 (6.5%) | 189.98-280.80 | +3.9% / +10.0% | +12.5% | 10.6M |
| PWR | 686.37 (10:05 iex) | +5.2% | 652.43 | 652.00 / 644.00-685.95 | 33.74 (5.2%) | 502.04-658.60 | +10.5% / +5.2% | +7.1% | 1.8M |
| AMGN | 483.73 (10:05 iex) | +3.7% | 466.63 | 474.02 / 471.78-484.98 | 11.98 (2.6%) | 432.75-481.21 | +1.5% / +6.4% | +3.9% | 2.9M |
| CARR | 55.19 (10:04 iex) | +3.4% | 53.37 | 53.65 / 53.62-55.30 | 1.92 (3.6%) | 49.74-57.22 | +0.3% / -2.0% | +2.6% | 7.3M |
| VRTX | 537.13 (10:05 iex) | +3.3% | 519.73 | 526.19 / 524.18-538.44 | 19.41 (3.7%) | 502.90-571.75 | -3.6% / -1.2% | -3.5% | 1.6M |
| BX | 124.67 (10:05 iex) | +3.2% | 120.80 | 123.00 / 121.70-125.00 | 3.79 (3.1%) | 110.45-127.67 | +1.3% / +4.4% | +4.3% | 4.7M |
| HUM | 423.64 (10:04 iex) | +3.2% | 410.64 | 417.63 / 416.80-429.52 | 20.71 (5.0%) | 373.17-462.87 | -1.8% / -0.0% | +7.0% | 1.9M |
| DASH | 174.37 (10:05 iex) | +3.1% | 169.16 | 170.92 / 169.68-174.68 | 7.15 (4.2%) | 151.59-199.09 | -1.3% / -6.2% | +4.8% | 6.0M |
| MDB | 281.94 (10:04 iex) | -16.1% | 336.00 | 295.41 / 279.11-304.00 | 18.99 (5.7%) | 281.73-346.44 | +5.4% / -4.2% | +7.5% | 1.3M |
| SNDK | 89.52 (10:05 iex) | -4.6% | 93.87 | 89.01 / 87.52-92.73 | 12.31 (13.1%) | 67.02-144.15 | -7.2% / -39.0% | +7.0% | 120.4M |
| INTC | 60.16 (10:05 iex) | -3.8% | 62.54 | 60.81 / 59.49-61.74 | 4.61 (7.4%) | 49.16-64.06 | +8.9% / -26.0% | +4.8% | 135.8M |
| AMAT | 333.63 (10:05 iex) | -3.5% | 345.56 | 339.50 / 331.30-339.97 | 26.73 (7.7%) | 289.47-404.10 | -0.7% / -16.3% | -0.4% | 9.1M |
| MCHP | 62.30 (10:05 iex) | -3.3% | 64.42 | 63.50 / 61.91-63.67 | 3.64 (5.7%) | 53.42-79.88 | +4.7% / -8.4% | +5.2% | 19.0M |
| LRCX | 200.26 (10:05 iex) | -3.2% | 206.81 | 201.03 / 198.35-203.08 | 16.74 (8.1%) | 171.26-241.22 | -1.0% / -19.6% | -1.3% | 14.6M |
| SNPS | 425.67 (10:02 iex) | -2.4% | 435.92 | 430.15 / 425.67-432.61 | 19.14 (4.4%) | 388.69-470.35 | -0.8% / -3.8% | +2.1% | 1.7M |
| KLAC | 149.20 (10:05 iex) | -2.3% | 152.66 | 149.80 / 149.00-151.36 | 11.05 (7.2%) | 122.39-164.08 | +5.2% / -7.4% | +4.7% | 15.0M |
