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

# Pre-market brief: Tuesday 2026-12-29, 09:05 ET / 15:05 Stockholm (ET+6)

**Summary:** No new trades today. I keep both resting limits (ORCL short at 118.20, CCL long at 28.90) unchanged, because neither invalidation has happened. Futures are flat in a thin holiday week, and none of today's movers has a dated catalyst I could verify. The two dated stories I did find, the chip-export law and the Megaspeed charges, are already in the price.

### 1. Tape

**Futures and Monday's close**
- At 08:00 ET, S&P futures were −0.06%, Nasdaq-100 futures −0.22% and Dow futures −0.06% (Reuters).
- Monday closed S&P −0.16% at 7,418.97 and Nasdaq −0.38%, ending a two-day bounce.

**Main pressures (all from wire reports this morning)**
- **Rates:** the 10-year yield is back above 5% (about 5.06%) for the first time since Dec 4. The Fed raised rates in December, and markets price about an 82% chance of another 25bp hike in January.
- **Chip-export law:** Trump said on Dec 27 he will let the Export Controls Modernization Act become law without signing it. It takes effect Jan 1 (one report says Jan 2). Reuters says Beijing is weighing limits on rare-earth exports in response.
- **Megaspeed:** Singapore charged Megaspeed on Dec 28, which revives scrutiny of Nvidia's China exports.
- **Cuba:** no retaliation so far. Havana has cut diplomatic ties.

**Other markets:** Brent briefly hit $91.2 in Asia after attacks on shipping in the Strait of Hormuz, but WTI is flat at about $79.9 and USO is −0.5% pre-market, so the oil bump has faded. VIX is 15.8.

**Regime:** a low-volume year-end chop.
- Money is rotating out of semis (SMH −0.9% pre-market, −3.7% over 5 days) into energy (XLE +4.4% over 5 days), utilities and REITs.
- Cyber names are slightly bid, but I found no news behind it.

**Edge:** slightly short in semis, otherwise neither side. Nothing here is clean enough to trade.

### 2. Calendar

| Time ET | Stockholm | Event | Actual / consensus | Touches |
|---|---|---|---|---|
| 09:00 (released) | 15:00 | Case-Shiller 20-city, Oct | Consensus +2.4% y/y (prior 2.6%). **I couldn't find the actual figure**; it is not indexed yet. | None directly |
| 09:00 (released) | 15:00 | FHFA house prices, Oct | Consensus +0.1% m/m (prior 0.0%). **Actual not found.** | None |
| 10:30 | 16:30 | Dallas Fed services survey, Dec | Prior −2.1 | None |
| Today, time unverified | — | UN Security Council meeting on Cuba (ABC) | — | CCL |
| Today, unverified | — | Newsquawk lists "US auctions" but gives no details; I couldn't confirm which | — | Rates |
| Wed 14:00 | 20:00 | FOMC minutes (December meeting, at which the Fed raised rates) | Expected to read hawkish | All. Ambient risk, not a reason to pass |
| Thu 08:30 | 14:30 | Initial jobless claims | Consensus 190k, prior 181k | All |
| Fri Jan 1 | — | Market closed; the export law takes effect | — | Semis. The harness cancels resting entries before the holiday |

### 3. Open positions and resting entries

**Open positions:** none.

**ORCL short, limit 118.20 (stop 124.30, target 108.40): keep.**
- Pre-market is 117.87, so this may fill near the open.
- **Invalidation (OpenAI or the FT refutes the report, a funding round closes, or the FT corrects it): not met.**
  - OpenAI's only reply was the statement in the original FT piece, citing a run rate up more than 70% and 1.2 billion weekly users. That is context, not a denial.
  - Reuters said it could not verify the FT report, but nobody has corrected it.
  - The $20B funding round is still reported as struggling, not closed.
- The thesis still stands as written.

**CCL long, limit 28.90 (stop 27.55, target 30.45): keep.**
- Pre-market is 29.85.
- **Invalidation (Cuban military action, further US strikes, cruise sailings cancelled or rerouted): not met.**
  - Cuba has cut diplomatic ties and says it "will respond forcefully" to further strikes. That is a threat, not an action.
  - Trump called Monday "phase one", but a US official told NBC no further strikes are planned.
  - I found no itinerary changes. US cruise ships have not called at Cuba since 2019 (Barron's via OnInvest).
- **One risk to flag, not a reason to cancel:** a further 3.2% fall to fill this order is most likely on an escalation headline. That is exactly when the invalidation would trigger. If that happens, the next session closes the position under condition 1.

### 4. New plays

None.

### 5. Both sides

**Best short: AMAT on a break of its 20-day low.** Not taken.

| Field | Value |
|---|---|
| Entry | Sell stop at 289.40, under the 20-day low of 289.95 (pre-market is 299.45) |
| Stop | 307.20, above Monday's close of 303.99 (about 1.0 ATR) |
| Target | 253.80 (2.0R) |
| P(target first) | 0.27, so expected value is −0.19R |

- **Catalyst:** verified. The House passed the bill 331–0 on Dec 21, Trump said on Dec 27 he won't veto it, and it takes effect Jan 1. China bought about 27% of AMAT's sales.
- **Already moved:** −7.4% over 5 days, about 2.3 ATR. The news has been public for a week.
- **Against it:**
  - Wells Fargo's target cut to $380 still leaves analysts' consensus target far above the stock.
  - Trump has hinted he may soften how the law is enforced.
  - Breakdown shorts after four down days have poor odds.
- **What would change my mind:** the only fresh news that could move it is China actually announcing rare-earth limits, and that has not happened.
- **Next earnings:** about 2027-02-11 (AlphaQuery estimate; the company hasn't confirmed it).

**Best long: CVX on a break above its 20-day high.** Not taken.

| Field | Value |
|---|---|
| Entry | Buy stop at 218.10, above the 20-day high of 217.83 (pre-market is 214.00) |
| Stop | 209.40 (about 2.1 ATR) |
| Target | 235.50 (2.0R, just under the October high of 236.48) |
| P(target first) | 0.28, so expected value is −0.16R |

- **Against it:**
  - The overnight Hormuz bump in oil had faded by the US morning.
  - CVX is already +6.3% over 5 days.
  - I couldn't confirm the next earnings date. It is probably late January, which is outside the window.

### 6. Passing on

- **TLT short:** sell stop 79.15 under the 20-day low of 79.30, stop 80.45 (above the 20-day average), target 76.55. P = 0.25. The catalyst is dated (the 10-year back above 5%), but reaching the target needs roughly another 25bp on the 30-year in 10 sessions. Tomorrow's minutes could move rates either way.
- **NVDA short on Megaspeed:** at market 142.13, stop 151.00, target 124.40. P = 0.25. The Dec 28 charge barely moved the stock: it is +0.2% pre-market and +0.4% over 5 days. The story has been public since the hearings in early December.
- **IONQ long (S&P MidCap 400 add, effective Jan 4):** it is already up 6–8% pre-market. It isn't in my data table and I couldn't verify a price, so I give no levels.
- **No verified catalyst for any of these:** YUM +2.3%, DG −2.3%, the cyber group (OKTA, CRWD, ZS, NET, FTNT) +1–2%, UNFI. The only UNFI −15% report I found is undated and probably June's.
- **NCLH and RCL:** this would double the CCL view.

**What would make me act:** a dated new event. For example, China formally announcing rare-earth limits (short the chip-equipment names), or a second US strike or Cuban retaliation (cancel CCL).

### 7. For the post-open review

1. **ORCL:**
   - If it fills, leave the bracket alone.
   - Cancel or close only if OpenAI or the FT corrects the report, or OpenAI announces a closed funding round.
   - If it trades below 108.40 without filling, cancel.
2. **CCL:**
   - If any invalidation headline appears (a Cuban attack, a second US strike, cancelled sailings), cancel the order, or close the position if it has filled.
   - If it trades above 30.45 without filling, cancel.
3. **AMAT:** only if China formally announces rare-earth or other retaliation by 10:00 ET, and AMAT is trading under 295, consider the short at 0.5% risk: sell stop at 289.40, stop 307.20, target 253.80. Without that announcement, nothing.
4. **Daily loss limit:** check session drawdown against −3%. It is +0.00% now.

### 8. Book state

If both resting orders fill: gross exposure is about 20% of equity (cap 150%), net about +1% (cap ±100%), and risk at stake 1.00% (cap 4.0%). Two of eight slots are used, and no sector is above 10% (cap 40%).

```json
{
  "date": "2026-12-29",
  "no_trade": true,
  "session_note": "Flat, thin year-end tape (ES -0.06%, NQ -0.22%, 10y back >5%, Fed hiking); no mover has a verifiable dated catalyst and the dated stories (chip-export law, Megaspeed) are a week old and priced. Keeping ORCL short / CCL long limits; would act on a formal Chinese retaliation announcement (semi-equipment short) or a new dated large-cap catalyst.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "AMAT",
      "direction": "short",
      "entry_type": "stop",
      "entry": 289.40,
      "stop": 307.20,
      "targets": [253.80],
      "p_target_first": 0.27,
      "reason": "Export Controls Modernization Act (House 331-0 Dec 21; Trump no-veto Dec 27; law Jan 1) is a week old and AMAT already -7.4%/5d (~2.3 ATR); breakdown after 4 down days, Street targets far above, Trump hints softer enforcement. -0.19R on my numbers."
    },
    {
      "ticker": "CVX",
      "direction": "long",
      "entry_type": "stop",
      "entry": 218.10,
      "stop": 209.40,
      "targets": [235.50],
      "p_target_first": 0.28,
      "reason": "Hormuz shipping-attack oil bump (Brent 91.21 in Asia) faded by US morning (WTI flat, USO -0.5%); CVX already +6.3%/5d; earnings date unverified. -0.16R."
    },
    {
      "ticker": "TLT",
      "direction": "short",
      "entry_type": "stop",
      "entry": 79.15,
      "stop": 80.45,
      "targets": [76.55],
      "p_target_first": 0.25,
      "reason": "10y back above 5% (first since Dec 4) and Jan hike ~82% priced, but target needs ~25bp more on the long end in 10 sessions; minutes Wednesday are two-way. -0.25R."
    },
    {
      "ticker": "NVDA",
      "direction": "short",
      "entry_type": "market",
      "entry": 142.13,
      "stop": 151.00,
      "targets": [124.40],
      "p_target_first": 0.25,
      "reason": "Singapore charged Megaspeed Dec 28, but NVDA is flat pre-market and +0.4%/5d; the story has been public since early-Dec hearings, so no fresh leg. -0.25R."
    }
  ]
}
```

Sources:
- [CNBC live updates, Dec 28/29](https://www.cnbc.com/2026/12/28/stock-market-today-live-updates.html)
- [Yahoo Finance live blog, Dec 29](https://finance.yahoo.com/markets/live/stock-market-today-tuesday-december-29-dow-sp-500-nasdaq-123917494.html)
- [Investing.com via Yahoo: Cuba tensions, higher oil prices and Fed rate bets](https://finance.yahoo.com/markets/articles/cuba-tensions-higher-oil-prices-092819114.html)
- [Reuters via socastsrm: futures slip as AI trade and Cuba jitters persist; yields jump](https://d2233.cms.socastsrm.com/2026/12/29/us-stock-futures-slip-as-ai-trade-and-cuba-jitters-persist-yields-jump/)
- [Stocktwits: how markets are reacting to the Cuba strikes](https://stocktwits.com/news-articles/markets/equity/dow-sp500-nasdaq-futures-today-trump-cuba-attacks-fed-minutes-santa-rally/cNdwgGTRaaA)
- [TD Economics upcoming releases](https://economics.td.com/domains/economics.td.com/documents/reports/bottom-line/tables/2026-12-24/upcoming.htm)
- [Newsquawk weekly calendar, Dec 28–Jan 1](https://www.newsquawk.com/headlines/weekly-economic-calendar-28th---1st-january-2027)
- [CBS: Cuba warns it "will respond forcefully"](http://www.cbsnews.com/news/cuba-us-strike-respond-forcefully-further-strikes/)
- [NBC live updates: Cuba strikes](https://www.nbcnews.com/world/cuba/live-blog/live-updates-us-launches-precision-strike-cuba-trump-rcna616709)
- [ABC: UN Security Council meeting Tuesday](https://abcnews.com/International/live-updates/cuba-strike-live-updates-trump-us-targeted-cuban/?id=139205514)
- [OnInvest: cruise stocks fall after Cuba strikes](https://en.oninvest.com/article/cruise-line-stocks-fell-following-u-s-strikes-on-cuba)
- [Motley Fool: investors dumped cruise stocks after the Cuba attack](https://www.fool.com/investing/2026/12/29/investors-dumped-travel-tourism-and-cruise-stocks-like-carnival-after-the-cuba-attack/)
- [Benzinga: why Oracle fell Monday](https://www.benzinga.com/trading-ideas/movers/26/12/64454663/why-is-oracle-stock-falling-monday)
- [PYMNTS: OpenAI focuses on revenue after missing internal targets](https://www.pymnts.com/news/artificial-intelligence/2026/openai-focuses-revenue-after-missing-internal-targets/)
- [Yahoo: OpenAI reduces funding target](https://finance.yahoo.com/technology/ai/articles/openai-reportedly-reduces-funding-target-110658413.html)
- [CNBC: Trump will let the export control bill become law](https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html)
- [SCMP: Trump won't sign the chip bill but will let it become law](https://www.scmp.com/news/us/politics/article/3379474/trump-says-he-wont-sign-misguided-china-chip-bill-will-let-it-become-law)
- [StockAnalysis: chip stocks slide pre-market, Dec 28](https://stockanalysis.com/news/chip-stocks-fall-premarket-chip-bill-law)
- [Kalkine: AMAT and the China tool curbs](https://kalkine.com/news/technology/why-applied-materials-nasdaqamat-is-on-every-chip-traders-screen-as-china-tool-curbs-loom)
- [Benzinga: AMAT slides](https://www.benzinga.com/trading-ideas/movers/26/12/64381898/applied-materials-stock-slides-whats-happening-today)
- [CME Elite: AMAT earnings date](https://www.cmelitegroup.com/knowledge-hub/applied-materials-earnings-date/)
- [AlphaQuery: AMAT earnings history](https://www.alphaquery.com/stock/amat/earnings-history)
- [Japan Times: Singapore charges Megaspeed](https://japantimes.co.jp/business/2026/12/28/singapore-megaspeed-financial-crime-charge)
- [ABC (Australia): Singapore charges Megaspeed](https://abc.net.au/news/2026-12-28/singapore-charges-megaspeed-cloud-firm-nvidia-chip-smuggling/107540558)
- [StrikeCyber: cyber news, Dec 28](https://strikecyber.com/briefing/2026-12-28/)
- [Yum Brands: Pizza Hut sale (old news, not today's catalyst)](https://www.cnbc.com/2026/06/16/yum-brands-sells-pizza-hut-to-private-equity-firm-longrange-capital-for-2point7-billion.html)
- [UNFI Q1 FY27 results (Dec 8)](https://ir.unfi.com/news/press-release-details/2026/United-Natural-Foods-Inc--Reports-First-Quarter-Fiscal-2027-Results/default.aspx)
- [Kalkine: Xerox pre-market (under $5, outside the universe)](https://kalkine.ca/news/technology/what-explains-xerox-holdings-nasdaqxrx-jumping-13-premarket-after-nearly-doubling-in-three-days)
- [FourWeekMBA: CVX/XOM and the Hormuz attacks](https://fourweekmba.com/ai-chevron-cvx-exxon-xom-add-19-billion-as-oil-jumps-hormuz-attacks/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-29. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,002.29**
- Cash: $112,849.61
- Session P&L so far: +0.09% (new entries are blocked at -3.0%)
- Gross exposure: $20,858 (20% of equity, cap 150%)
- Net exposure: $+1,164 (+1%, cap +/-100%)
- Risk at stake (entry to stop): $1,016 (0.99% of equity, cap 4.0%) — 3.01% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.33 | 117.23 | +92 (+0.9%) | -10% | 124.30 | 108.40 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **ORCL**, opened 2026-12-29 (session 1 of at most 10), submitted with stop 124.3 and target 108.4, P 40%. Thesis: ORCL ran about 30% in two weeks (92 to 126) after its Dec 14 results, partly on the funding worry easing. A report that its largest customer is missing targets hits the backlog-funding question directly; a half-gap bounce should fail and give back part of the post-earnings extension toward 108. Invalidation: OpenAI publicly refutes the report with figures (e.g. Q4 revenue met plan), an OpenAI funding round is announced closing at or above $1.25T, or the FT corrects or retracts the story.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| CCL | long | 381 | 28.90 | limit | 27.55 | 30.45 | 2026-12-28 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 226 | 62 | 135 | -0.07R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 10 | 30% |
| 30%-35% | 99 | 33% |
| 35%-40% | 108 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 251 brackets reached target first. Your Brier score is 0.219; saying 33% every time scores 0.220.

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
| ORCL | 117.24 (10:05 iex) | -0.4% | 117.71 | 118.15 / 116.82-118.97 | 5.60 (4.8%) | 92.27-126.00 | +8.4% / +1.0% | -2.3% | 37.1M |
| CCL | 29.72 (10:04 iex) | -0.7% | 29.92 | 29.78 / 29.62-29.87 | 1.00 (3.4%) | 28.02-31.77 | +1.4% / +3.8% | -4.3% | 19.8M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 738.24 (10:04 iex) | -0.0% | 738.58 | 737.67 / 737.52-738.67 | 11.39 (1.5%) | 685.53-740.47 | +2.4% / +0.4% | +1.5% | 52.1M |
| QQQ | 678.29 (10:04 iex) | -0.1% | 678.67 | 676.47 / 676.38-679.33 | 14.35 (2.1%) | 625.25-683.49 | +3.2% / +1.2% | +0.3% | 43.9M |
| IWM | 267.35 (10:05 iex) | +0.1% | 267.21 | 266.82 / 266.69-267.69 | 4.09 (1.5%) | 255.45-277.13 | -0.1% / -1.5% | +0.1% | 22.8M |
| DIA | 504.68 (10:01 iex) | +0.1% | 504.08 | 503.78 / 503.46-504.73 | 6.65 (1.3%) | 474.51-512.99 | +1.2% / -0.7% | +1.8% | 2.6M |
| TLT | 79.32 (10:05 iex) | -0.4% | 79.67 | 79.38 / 79.27-79.46 | 0.61 (0.8%) | 79.30-82.08 | -0.9% / -0.8% | -0.8% | 33.4M |
| GLD | 327.40 (10:04 iex) | -0.5% | 329.02 | 328.80 / 327.19-328.90 | 6.19 (1.9%) | 326.61-352.91 | -2.5% / -6.2% | -1.5% | 8.4M |
| USO | 135.68 (10:04 iex) | +0.1% | 135.50 | 135.18 / 134.92-135.69 | 3.62 (2.7%) | 126.79-146.56 | -0.8% / -6.6% | -0.8% | 2.4M |
| SMH | 448.51 (10:04 iex) | -0.7% | 451.71 | 447.54 / 446.88-451.07 | 18.90 (4.2%) | 408.18-472.50 | +2.2% / -4.6% | -3.7% | 9.2M |
| XLK | 167.17 (10:04 iex) | -0.1% | 167.34 | 166.86 / 166.77-167.71 | 4.45 (2.7%) | 151.71-169.67 | +3.5% / -0.6% | -0.4% | 11.8M |
| XLF | 56.08 (10:05 iex) | +0.2% | 55.98 | 56.06 / 55.98-56.09 | 0.76 (1.4%) | 52.29-57.34 | +1.3% / -0.1% | +2.3% | 37.9M |
| XLE | 62.90 (10:05 iex) | +1.0% | 62.30 | 62.58 / 62.48-62.97 | 1.18 (1.9%) | 56.33-63.81 | +2.4% / -1.0% | +4.4% | 29.4M |
| XLV | 181.19 (10:05 iex) | -0.1% | 181.35 | 181.11 / 180.81-181.53 | 2.50 (1.4%) | 172.85-185.79 | +0.6% / -0.1% | +2.3% | 10.6M |
| XLI | 169.65 (10:04 iex) | -0.0% | 169.66 | 169.44 / 169.07-169.72 | 2.59 (1.5%) | 157.79-172.47 | +2.1% / +2.3% | +2.6% | 8.1M |
| XLY | 118.65 (10:05 iex) | +0.1% | 118.51 | 118.30 / 118.22-118.81 | 1.75 (1.5%) | 112.24-121.54 | +1.0% / +1.2% | +0.9% | 7.0M |
| XLP | 88.93 (10:05 iex) | -0.4% | 89.29 | 89.16 / 88.83-89.16 | 1.20 (1.3%) | 86.06-92.81 | +0.2% / +0.2% | +1.2% | 15.1M |
| XLU | 43.52 (10:04 iex) | -0.3% | 43.63 | 43.50 / 43.34-43.55 | 0.60 (1.4%) | 41.33-44.54 | +1.4% / +1.7% | +2.4% | 20.3M |
| XLB | 50.05 (10:05 iex) | +0.4% | 49.87 | 49.93 / 49.85-50.05 | 0.85 (1.7%) | 46.95-52.53 | +0.0% / -1.6% | +2.7% | 11.3M |
| XLRE | 45.02 (10:04 iex) | -0.3% | 45.18 | 45.14 / 45.01-45.14 | 0.55 (1.2%) | 42.71-45.29 | +3.3% / +4.4% | +3.0% | 6.8M |
| XLC | 116.56 (10:04 iex) | -0.4% | 117.00 | 116.63 / 116.36-116.76 | 2.09 (1.8%) | 106.66-118.09 | +5.0% / +8.7% | +3.0% | 6.3M |
| KRE | 61.39 (10:05 iex) | -0.1% | 61.48 | 61.64 / 61.19-61.70 | 1.09 (1.8%) | 59.42-70.08 | -2.9% / -9.5% | +1.3% | 24.6M |
| XHB | 95.27 (10:02 iex) | -0.5% | 95.73 | 95.36 / 95.05-95.77 | 2.01 (2.1%) | 94.22-104.44 | -3.1% / -4.0% | -0.0% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 344.05 (10:05 iex) | +0.1% | 343.76 | 344.37 / 343.54-345.18 | 6.33 (1.8%) | 323.20-359.44 | +0.3% / -0.5% | +1.8% | 43.3M |
| MSFT | 461.24 (10:05 iex) | -0.5% | 463.73 | 465.46 / 461.07-465.46 | 13.10 (2.8%) | 418.67-495.90 | +1.9% / -6.1% | +2.6% | 27.1M |
| NVDA | 141.63 (10:05 iex) | -0.2% | 141.85 | 141.83 / 141.09-143.15 | 6.51 (4.6%) | 118.25-159.72 | +3.4% / -14.3% | +0.4% | 260.9M |
| AMZN | 273.71 (10:05 iex) | -0.1% | 274.04 | 273.49 / 272.91-274.60 | 6.08 (2.2%) | 245.56-275.60 | +5.1% / +6.2% | +3.7% | 39.9M |
| GOOGL | 288.27 (10:05 iex) | -0.6% | 290.16 | 289.37 / 287.83-290.40 | 8.05 (2.8%) | 259.00-301.45 | +2.4% / -0.4% | +2.7% | 34.0M |
| META | 727.01 (10:05 iex) | -0.3% | 729.11 | 727.00 / 722.91-727.67 | 22.77 (3.1%) | 621.33-744.64 | +7.7% / +12.5% | +2.3% | 14.0M |
| TSLA | 389.00 (10:05 iex) | +0.8% | 385.83 | 385.59 / 384.07-389.60 | 14.41 (3.7%) | 343.60-430.50 | +0.3% / +0.6% | -1.9% | 33.7M |
| AVGO | 403.92 (10:05 iex) | -0.0% | 404.12 | 400.00 / 399.14-405.38 | 16.93 (4.2%) | 300.20-404.65 | +13.8% / +19.3% | +3.5% | 33.7M |
| AMD | 480.74 (10:05 iex) | -0.7% | 484.13 | 477.72 / 474.50-483.75 | 28.72 (5.9%) | 402.69-515.64 | +6.0% / +0.1% | -5.6% | 24.5M |
| ORCL | 117.24 (10:05 iex) | -0.4% | 117.71 | 118.15 / 116.82-118.97 | 5.60 (4.8%) | 92.27-126.00 | +8.4% / +1.0% | -2.3% | 37.1M |
| NFLX | 64.41 (10:05 iex) | -0.3% | 64.60 | 64.31 / 64.00-64.72 | 1.91 (3.0%) | 57.93-65.75 | +5.8% / +3.8% | +5.0% | 40.5M |
| CRM | 155.93 (10:04 iex) | -0.1% | 156.03 | 157.30 / 155.60-158.19 | 5.26 (3.4%) | 152.72-197.34 | -7.8% / -21.6% | -1.0% | 10.4M |
| JPM | 312.14 (10:05 iex) | +0.2% | 311.42 | 310.96 / 310.96-312.11 | 6.14 (2.0%) | 288.09-329.91 | +0.7% / -3.9% | +2.4% | 8.4M |
| GS | 819.04 (10:04 iex) | +0.2% | 817.37 | 817.50 / 817.00-820.55 | 18.19 (2.2%) | 770.09-859.20 | +0.6% / -3.9% | -0.7% | 2.1M |
| BAC | 47.34 (10:05 iex) | +0.2% | 47.23 | 47.26 / 47.18-47.34 | 0.96 (2.0%) | 43.55-49.02 | +1.6% / -2.4% | +1.4% | 45.2M |
| XOM | 163.29 (10:05 iex) | +1.2% | 161.40 | 162.02 / 161.89-163.43 | 3.20 (2.0%) | 145.68-166.03 | +2.3% / -2.4% | +4.6% | 14.2M |
| CVX | 215.68 (10:05 iex) | +1.2% | 213.21 | 213.95 / 213.86-215.73 | 4.18 (2.0%) | 190.45-217.83 | +3.2% / -0.1% | +6.3% | 8.1M |
| LLY | 1,344.70 (10:05 iex) | -0.1% | 1,346.24 | 1,342.00 / 1,338.61-1,351.96 | 26.77 (2.0%) | 1,285.35-1,451.26 | -1.5% / -1.3% | +2.4% | 3.0M |
| UNH | 355.57 (10:03 iex) | +0.1% | 355.21 | 355.39 / 354.49-356.07 | 9.08 (2.6%) | 325.25-370.14 | +1.4% / -4.9% | +2.3% | 6.0M |
| JNJ | 258.62 (10:05 iex) | -0.2% | 259.13 | 257.90 / 257.77-259.38 | 4.88 (1.9%) | 249.91-276.59 | -0.6% / -2.8% | +2.0% | 7.7M |
| WMT | 124.53 (10:05 iex) | +0.2% | 124.33 | 124.14 / 123.81-124.62 | 2.13 (1.7%) | 118.28-132.74 | +0.1% / -0.1% | +2.1% | 24.2M |
| COST | 1,053.81 (10:04 iex) | +0.1% | 1,053.08 | 1,052.99 / 1,050.03-1,054.47 | 16.78 (1.6%) | 997.06-1,118.45 | -0.6% / +1.4% | +1.2% | 2.3M |
| HD | 331.66 (10:05 iex) | +0.0% | 331.55 | 330.32 / 329.91-332.58 | 5.62 (1.7%) | 323.23-363.36 | -2.9% / -1.7% | -0.2% | 4.1M |
| CAT | 587.05 (10:04 iex) | +0.1% | 586.31 | 585.17 / 584.35-587.05 | 17.28 (2.9%) | 528.00-604.67 | +3.3% / -2.0% | +2.7% | 3.2M |
| BA | 162.75 (10:04 iex) | +0.6% | 161.74 | 161.50 / 161.37-162.80 | 4.11 (2.5%) | 147.97-177.80 | -0.1% / -4.3% | +3.5% | 7.9M |
| DAL | 83.01 (10:05 iex) | -0.7% | 83.58 | 83.07 / 82.75-83.22 | 2.65 (3.2%) | 78.04-87.09 | +1.7% / +1.0% | +2.4% | 5.5M |
| UAL | 107.36 (10:04 iex) | -0.7% | 108.10 | 107.62 / 106.67-107.77 | 4.18 (3.9%) | 98.68-114.00 | +1.5% / +1.3% | +1.2% | 3.7M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| MRNA | 241.27 (10:04 iex) | +2.7% | 234.82 | 235.30 / 233.99-245.32 | 19.21 (8.2%) | 208.51-282.50 | -3.3% / +1.3% | -2.5% | 10.8M |
| DOW | 27.30 (10:05 iex) | +2.5% | 26.64 | 26.75 / 26.68-27.30 | 0.76 (2.9%) | 24.64-30.34 | -1.9% / -10.2% | +4.0% | 9.0M |
| OKTA | 235.83 (10:05 iex) | +2.1% | 230.97 | 233.69 / 233.20-239.33 | 11.78 (5.1%) | 190.00-244.99 | +7.0% / +13.4% | +3.2% | 3.8M |
| DVN | 44.28 (10:05 iex) | +2.0% | 43.41 | 43.57 / 43.57-44.40 | 1.06 (2.4%) | 39.30-45.31 | +2.7% / -2.4% | +6.1% | 13.0M |
| CSCO | 134.37 (10:05 iex) | +1.6% | 132.20 | 131.86 / 131.79-134.51 | 4.77 (3.6%) | 96.94-133.97 | +11.4% / +22.3% | +0.9% | 32.0M |
| CEG | 279.50 (10:05 iex) | +1.6% | 275.06 | 272.65 / 271.66-279.74 | 9.38 (3.4%) | 225.43-283.53 | +7.4% / +6.7% | +0.5% | 3.9M |
| COP | 139.82 (10:05 iex) | +1.6% | 137.63 | 138.33 / 138.20-139.99 | 3.12 (2.3%) | 122.00-142.80 | +3.0% / -0.3% | +6.0% | 6.9M |
| EOG | 150.72 (10:04 iex) | +1.6% | 148.39 | 149.46 / 148.88-150.79 | 3.34 (2.2%) | 133.80-156.45 | +1.8% / -1.7% | +4.9% | 3.7M |
| TER | 221.92 (10:05 iex) | -2.7% | 228.06 | 222.04 / 221.00-225.75 | 14.51 (6.4%) | 209.00-260.50 | -1.8% / -9.6% | -7.1% | 3.2M |
| JD | 26.89 (10:05 iex) | -1.9% | 27.42 | 27.30 / 26.89-27.32 | 0.51 (1.9%) | 24.96-27.57 | +3.9% / +3.5% | +4.4% | 7.5M |
| NCLH | 17.57 (10:05 iex) | -1.8% | 17.90 | 17.80 / 17.43-17.82 | 0.74 (4.1%) | 16.82-19.65 | -3.5% / +1.5% | -8.3% | 15.7M |
| MU | 732.79 (10:05 iex) | -1.8% | 746.26 | 739.08 / 729.20-746.87 | 52.85 (7.1%) | 653.75-876.83 | -0.4% / -3.4% | -7.4% | 37.7M |
| SE | 74.86 (10:05 iex) | -1.8% | 76.22 | 75.72 / 74.87-75.78 | 2.85 (3.7%) | 68.00-77.35 | +4.8% / +3.4% | +1.7% | 4.5M |
| ENTG | 144.95 (10:04 iex) | -1.7% | 147.53 | 145.08 / 144.05-146.77 | 9.59 (6.5%) | 132.34-170.99 | -1.3% / +1.8% | -7.8% | 3.1M |
| W | 95.01 (10:03 iex) | -1.7% | 96.65 | 96.10 / 94.92-96.45 | 4.66 (4.8%) | 88.21-101.91 | +0.8% / -7.4% | -0.7% | 2.3M |
| SNAP | 5.58 (10:04 iex) | -1.5% | 5.66 | 5.59 / 5.53-5.62 | 0.26 (4.5%) | 5.09-6.03 | +2.2% / +2.3% | +1.8% | 29.4M |
