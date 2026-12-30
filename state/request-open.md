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

# Pre-market brief: Wednesday 2026-12-30, 09:05 ET / 15:05 Stockholm (ET+6)

**Summary:** No new trades today. The ORCL short and the CCL limit stay exactly as submitted. Neither invalidation has happened. The best long (CRWD) and the best short (TLT) both score below zero on my own numbers, and so do three other ideas I checked.

## 1. Tape

**Overnight and pre-market**
- Futures are slightly up after two down days. At 08:05 ET (ZeroHedge), ES was +0.2% at 7,466 and NQ +0.6%.
- Tuesday's cash close was S&P −0.34% at 7,393.40, below its 200-day average (ZeroHedge).
- In the book state table, SPY is 737.13 (+0.1%) and QQQ is 678.11 (+0.5%).

**What is moving**
- **Cyber stocks are up about 3–4%** (OKTA, ZS, CRWD, PANW, FTNT). The trigger is Google's Dec 29 disclosure that an attacker used an employee credential to copy code for Gemini 4 Hydrogen and Carbon (CNBC, The Hacker News).
- **Defense is lower** as Cuba tensions ease: NOC −3.5% pre-market (Investing.com). That report also lists ROP at −6.1% with no reason given specific to Roper.
- **Oil is down 2.3–2.6%** (WTI $77.14, Brent $87.07) after API reported an 8.5M-barrel crude build.

**Rates and the Fed**
- The 10-year is at 5.08% after topping 5.10% Tuesday, when the 7-year auction tailed.
- The dollar is firm, up 8% in 2026, and USD/JPY is about 162.
- Swaps price an 84–90% chance of a January hike after December's unanimous hike to 4.00–4.25%.
- Gold is heading for its worst year since 2013.

**Regime:** a thin, choppy year-end tape with rotation (cyber and energy in, AI-financing names and semis wary) and pressure from rising yields. Neither side has a clear edge. If anything it leans short in rate-sensitive assets, but not by enough to pay at my base rate.

## 2. Calendar

| Time ET | Stockholm | Event | Status / consensus | Touches |
|---|---|---|---|---|
| Tue | — | 7-yr $44B auction | Already out. High yield 5.085%, 0.7bp tail. ZeroHedge calls it the biggest tail since Dec 2023; I couldn't confirm the auction date from the auction headline itself | TLT/GLD passes |
| Overnight | — | API crude stocks | Already out: +8.5M bbl. Oil −2.3% | XOM pass |
| 09:45 | 15:45 | MNI Chicago PMI (Dec) | Est. 56.0, prior 57.4 (ZeroHedge). The S&P flash PMI on Dec 17 showed manufacturing contracting | — |
| 10:30 | 16:30 | EIA crude inventories | Comes after the API build | XOM pass, CCL slightly |
| 11:30 | 17:30 | $75B 17-week bill sale | — | — |
| 14:00 | 20:00 | FOMC minutes (Dec 8–9 hike) | Hawkish tone expected and largely priced: Jan hike ~84–90% | ORCL, TLT/GLD passes |
| Thu 08:30 | 14:30 | Initial claims | 189K est. vs 181K (ActionForex) | all |
| Fri Jan 1 | — | Market holiday. The export-controls law takes effect without Trump's signature | — | semis |
| Jan 10 | — | China's pause on wider rare-earth controls ends | — | semis |

None of these is a binary event under rule 8 for any position.

## 3. Open positions and resting entries

**ORCL short, 118.33 (stop 124.30, target 108.40): hold.**
- **Session:** 2 of 10.
- **Invalidation not met.** I found no OpenAI statement refuting the FT's Dec 28 report with figures, no funding round closed at or above $1.25T, and no FT correction (PYMNTS, Stockanalysis coverage).
- **New since entry:** The Information and Reuters (Dec 29) report that Oracle is borrowing about $16B from Broadcom to buy OpenAI's "Jalapeño" chips, which it would then lease back to OpenAI. That is a financing item and is not one of my three recorded invalidations. If anything it raises Oracle's exposure to OpenAI.
- Pre-market is +0.8% at 116.22. The bracket stays as submitted.
- Oracle has no binary event of its own before the next session.

**CCL long limit 28.90 (stop 27.55, target 30.45): keep.**
- **Invalidation not met.**
  - The UN Security Council ended its emergency session on Dec 29 without action (NPR, Al Jazeera).
  - No second US strike or Cuban military action has been reported.
  - I found no reports of dropped or substituted port calls; that search only turned up 2019 material.
  - Investing.com describes tensions as "easing."
- Fiscal Q4 was already reported in December, so the next earnings are about late March 2027 (inferred from the pattern; not confirmed).
- CCL is at 30.02. The harness will clear the order before the Jan 1 holiday if it doesn't fill.
- **Caveat, recorded but not acted on:** a fill at 28.90 now most likely needs a Cuba-escalation headline, which is the invalidation itself. The level still describes the trade I submitted, so I'm leaving it.

**Daily loss limit:** the session is −0.08%. Not triggered.

## 4. New plays

None. The strongest dated catalysts today are the Google breach (Dec 29), the Oracle–Broadcom loan (Dec 29) and oil's slide after the API build.
- The best expression of the first is a cyber long. It scores −0.04R.
- The second is already reflected in the book through the ORCL short.
- The third runs into Iran escalation risk on the short side.

## 5. Both sides

**Best long: CRWD (passed, conviction 2).**
- **Levels:** buy stop 279.00 (above the 20-day high of 278.37), stop 264.00 (below Tuesday's close of 263.13, about 1.35 ATR), target 312.00 (2.2R). P = 0.30, so −0.04R.
- **Why I'd like it:** the catalyst is verified (Google's disclosure, CNBC Dec 29). Cyber has been the market's strongest group, with ETFs at record highs Dec 21, and CRWD is the least extended name in it (+9.6% vs its 50-day average, against +28% for PANW and +32% for FTNT).
- **Why P sits below the 33% base rate:** it has to break out after a gap, the 2.2R target is +15% in ten sessions, and the 2026 winners are exposed to early-January selling as investors defer gains into the new tax year.
- **Earnings:** about Mar 2, 2027 (estimate; not confirmed by the company).

**Best short: TLT (passed, conviction 2).**
- **Levels:** sell stop 78.95 (pre-market is 79.17, already under the 20-day low of 79.27), stop 80.15 (about 2 ATR, above Tuesday's close of 79.45), target 76.55 (2R). P = 0.31, so −0.07R.
- **For it:** the Fed is hiking, the 7-year tailed, the 10-year is above 5%, and the minutes are today.
- **Against it:** a January hike is already 84–90% priced, and year-end and new-year rebalancing tend to favor duration.
- **The odds:** roughly a random walk to +2R before −1R, with the downtrend offsetting the flows, so about one in three, minus a little.

## 6. Passing on

- **CRWD long and TLT short:** above.
- **CRM long:** limit 153.00, stop 146.80, target 167.00, P 0.28, so −0.09R. This would be a bounce at the end of tax-loss selling: CRM had its worst December ever (−19%) and is −41% for 2026 (24/7 Wall St, Dec 25). That is a seasonal pattern, not a dated catalyst, the AI-disruption downgrades are still coming in, and it would be counter-trend.
- **GLD short:** sell stop 322.50, stop 331.20, target 304.50, P 0.30, so −0.08R. Gold is −16% for 2026 and already at its 20-day low. January is historically a strong month for gold, and the hawkish minutes are priced.
- **XOM short:** limit 163.80, stop 167.40, target 155.80, P 0.27, so −0.13R. XLE is +4.2% over five days while USO is −3.5%, a real divergence. But Trump is weighing resumed Iran operations (Investing.com/Axios), and that tail runs against the short.
- **No levels given:**
  - **NOC, ROP:** neither is in my price table and I couldn't verify a price. I also couldn't confirm a reason specific to Roper.
  - **ABT (+2.8%):** I found no dated reason. Earnings Jan 22.
  - **UAL/DAL:** up on oil's move, which is noise from the API print.
  - **AMAT conditional short:** still waiting for a formal MOFCOM measure. None had been announced as of this morning; only "countermeasures" have been vowed.

## 7. For the post-open review

- **CCL:** cancel on any Cuban military action, a second US strike, or a dropped or substituted port call. Otherwise leave it.
- **ORCL:** close only on one of the three recorded invalidations. The Broadcom-loan news is not one of them.
- **Cyber:** if CRWD is back under 263.13 by 10:00, the theme has faded and nothing needs doing. If it holds above 271 with the group firm, that doesn't change P enough to re-score. Don't chase.
- **Chicago PMI (09:45):** no position depends on it. Note the print for the record.

## 8. Book state

- **Exposure:** gross about 20% and net about +1% of equity (caps 150% / ±100%), counting the CCL limit as filled.
- **Risk at stake:** 0.99% of the 4% cap, with 2 of 8 slots used. Nothing new is added.

```json
{
  "date": "2026-12-30",
  "no_trade": true,
  "session_note": "Thin year-end chop: flat futures, cyber +3-4% on Google Gemini breach disclosure, oil -2.3% on API build, 10y 5.08% ahead of 14:00 FOMC minutes. ORCL and CCL invalidations unmet, brackets untouched. No candidate clears positive EV at the 33% base rate; would act on a formal MOFCOM rare-earth/equipment measure (AMAT short) or a fresh company-specific catalyst with a non-extended entry.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "CRWD",
      "direction": "long",
      "entry_type": "stop",
      "entry": 279.00,
      "stop": 264.00,
      "targets": [312.00],
      "p_target_first": 0.30,
      "reason": "Google Gemini breach (CNBC Dec 29) extends a weeks-long cyber rally; CRWD least extended of the group, but entry is a breakout after a gap, +15% needed in 10 sessions, and early-January winner selling risk. -0.04R."
    },
    {
      "ticker": "TLT",
      "direction": "short",
      "entry_type": "stop",
      "entry": 78.95,
      "stop": 80.15,
      "targets": [76.55],
      "p_target_first": 0.31,
      "reason": "Fed hiking, 7-yr tail, 10y >5%, below 20d low; but Jan hike ~84-90% priced and year-end/new-year rebalancing favors duration. -0.07R."
    },
    {
      "ticker": "CRM",
      "direction": "long",
      "entry_type": "limit",
      "entry": 153.00,
      "stop": 146.80,
      "targets": [167.00],
      "p_target_first": 0.28,
      "reason": "Tax-loss-end bounce after worst December ever (-19%, -41% YTD); seasonal not a dated catalyst, downgrades ongoing, counter-trend. -0.09R."
    },
    {
      "ticker": "GLD",
      "direction": "short",
      "entry_type": "stop",
      "entry": 322.50,
      "stop": 331.20,
      "targets": [304.50],
      "p_target_first": 0.30,
      "reason": "Gold -16% in 2026 on dollar and Fed hikes, at 20d low; already extended, January seasonally firm, hawkish minutes priced. -0.08R."
    },
    {
      "ticker": "XOM",
      "direction": "short",
      "entry_type": "limit",
      "entry": 163.80,
      "stop": 167.40,
      "targets": [155.80],
      "p_target_first": 0.27,
      "reason": "Energy equities +4-5%/5d while oil -3.5% and API +8.5M build; but Iran escalation tail (Trump weighing resumed operations) makes the short poorly asymmetric. -0.13R."
    }
  ]
}
```

Sources:
- [ZeroHedge: Futures flat ahead of Fed minutes as Google hack lifts cyber stocks, oil slides (Dec 30)](https://www.zerohedge.com/markets/futures-flat-ahead-fed-minutes-google-hack-lifts-cyber-stocks-oil-slides)
- [Investing.com: Fed minutes, AI financing and cyberattacks – what's moving markets (Dec 30)](https://investing.com/news/economy-news/fed-minutes-ai-financing-and-cyberattacks--whats-moving-markets-5107150)
- [Investing.com: Premarket movers – cybersecurity jumps; Northrop, Roper slide (Dec 30)](https://uk.investing.com/news/stock-market-news/premarket-movers-cybersecurity-stocks-jump-northrop-grumman-roper-slide-5054953)
- [Newsquawk weekly calendar 28 Dec – 1 Jan 2027](https://www.newsquawk.com/headlines/weekly-economic-calendar-28th---1st-january-2027)
- [ActionForex calendar Dec 28 2026](https://actionforex.com/economic-calendar/665169-summary-12-28-1-1)
- [CNBC: Google says attacker stole code of Gemini AI models (Dec 29)](https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html)
- [The Hacker News: Google confirms Gemini 4 code stolen](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)
- [Stocktwits: CIBR, HACK, BUG hit record highs](https://stocktwits.com/news-articles/markets/equity/cibr-hack-bug-hit-record-highs-as-cybersecurity-rally-gains-steam-ftnt-panw-scale-new-peaks/cNdlGNvRaJN)
- [MarketScreener: Oracle borrowing up to $16B for Jalapeño chips (The Information)](https://www.marketscreener.com/news/oracle-borrowing-up-to-16-billion-to-buy-openai-s-jalape-o-chips-the-information-reports-ce7959d8dc8dff24)
- [FourWeekMBA: Oracle said to borrow up to $16B](https://fourweekmba.com/oracle-orcl-said-to-borrow-up-to-16-billion-for-openai-jalapeno-chips-broadcom/)
- [PYMNTS: OpenAI focuses on revenue after missing internal targets](https://pymnts.com/news/artificial-intelligence/2026/openai-focuses-revenue-after-missing-internal-targets)
- [Stockanalysis: OpenAI trails Q4 targets](https://stockanalysis.com/news/openai-burns-13-5b-trails-q4-targets/)
- [NPR: US defends Cuba strikes at UNSC (Dec 29)](https://www.npr.org/2026/12/29/nx-s1-6095061/un-security-council-emergency-meeting-trump-cuba-attack)
- [Al Jazeera: UNSC members spar over US strike on Cuba](https://www.aljazeera.com/news/2026/12/29/un-security-council-members-spar-over-us-strike-on-cuba-international-law)
- [Stocktwits: Carnival Q4 earnings](https://stocktwits.com/news-articles/markets/equity/carnival-ceo-says-company-is-well-positioned-to-deliver-higher-yields-in-2027-here-s-what-q4-earnings-show/cNddtWoRa5j)
- [LetsDataScience: China vows countermeasures, names no step](https://letsdatascience.com/news/china-expected-to-start-with-limited-retaliation-over-us-chi-ae0aa6b9)
- [Reuters via Yahoo: China weighs broader rare-earth curbs](https://finance.yahoo.com/energy/articles/exclusive-china-weighs-broader-rare-083943847.html)
- [Kalkine: Micron sinks on chip curbs](https://kalkine.com/news/technology/why-micron-technology-nasdaqmu-is-sinking-china-chip-curbs-deepen-a-bruising-week-for-the-memory-maker)
- [24/7 Wall St: Salesforce worst December ever (Dec 25)](https://247wallst.com/investing/2026/12/25/salesforce-stock-is-having-its-worst-december-ever-weeks-after-record-revenue/)
- [Kitco/Reuters: Firm dollar and Fed hike bets pressure gold (Dec 28)](https://www.kitco.com/news/off-the-wire/2026-12-28/firm-dollar-and-fed-rate-hike-bets-pressure-gold)
- [BusinessToday: Gold heads for worst year since 2013](https://www.businesstoday.com.my/2026/12/28/gold-heads-for-worst-annual-performance-since-2013-prices-slide-1/)
- [InvestingLive: 7-year sold at 5.085%](https://investinglive.com/news/us-treasury-sells-44-billion-of-7-year-notes-at-a-high-yield-of-5-085/)
- [Newsquawk: 7-year tail 0.7bp](https://www.newsquawk.com/headlines/us-sells-usd-44bln-of-7-year-notes-tail-07bps)
- [S&P Global: US flash PMI December 2026](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/12/us-flash-pmi-signals-abrupt-economic-slowdown-as-manufacturing-output-contracts)
- [MNI Chicago PMI calendar](https://www.mnimarkets.com/chicago-business-barometer-publication-calendar)
- [Days.to: CrowdStrike Q4 FY2027 estimated date](https://days.to/crowdstrike-earnings/q4-fy2027)
- [Yahoo: Abbott recall news (Dec 29)](https://finance.yahoo.com/healthcare/articles/abbott-laboratories-abt-recall-news-160737171.html)
- [Inquirer: Trump weighs Iran options (Nov 2026)](https://www.inquirer.com/news/nation-world/us-iran-war-donald-trump-options-20261109.html)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Wednesday 2026-12-30. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,086.07**
- Cash: $112,849.39
- Session P&L so far: -0.08% (new entries are blocked at -3.0%)
- Gross exposure: $20,774 (20% of equity, cap 150%)
- Net exposure: $+1,248 (+1%, cap +/-100%)
- Risk at stake (entry to stop): $1,016 (0.99% of equity, cap 4.0%) — 3.01% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.33 | 116.23 | +176 (+1.8%) | -9% | 124.30 | 108.40 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **ORCL**, opened 2026-12-29 (session 2 of at most 10), submitted with stop 124.3 and target 108.4, P 40%. Thesis: ORCL ran about 30% in two weeks (92 to 126) after its Dec 14 results, partly on the funding worry easing. A report that its largest customer is missing targets hits the backlog-funding question directly; a half-gap bounce should fail and give back part of the post-earnings extension toward 108. Invalidation: OpenAI publicly refutes the report with figures (e.g. Q4 revenue met plan), an OpenAI funding round is announced closing at or above $1.25T, or the FT corrects or retracts the story.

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
| Ideas you passed on, or the caps dropped | 228 | 62 | 137 | -0.08R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 10 | 30% |
| 30%-35% | 100 | 33% |
| 35%-40% | 108 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 6 | 17% |
| 50%-60% | 1 | 100% |

Base rate: 32% of 253 brackets reached target first. Your Brier score is 0.219; saying 32% every time scores 0.219.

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
| ORCL | 116.23 (10:04 iex) | +0.8% | 115.26 | 115.98 / 114.93-117.06 | 5.61 (4.9%) | 92.27-126.00 | +5.9% / -0.9% | -4.7% | 36.4M |
| CCL | 29.67 (10:04 iex) | -0.6% | 29.85 | 29.90 / 29.53-29.95 | 0.98 (3.3%) | 28.02-31.77 | +0.9% / +3.2% | -4.0% | 19.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 735.84 (10:04 iex) | -0.1% | 736.27 | 736.42 / 735.65-736.98 | 11.22 (1.5%) | 685.53-740.47 | +2.0% / +0.1% | +0.7% | 50.8M |
| QQQ | 676.55 (10:04 iex) | +0.3% | 674.72 | 676.37 / 674.95-677.92 | 14.20 (2.1%) | 625.25-683.49 | +2.5% / +0.7% | -0.5% | 42.7M |
| IWM | 265.07 (10:05 iex) | -0.6% | 266.58 | 266.71 / 265.10-266.84 | 4.01 (1.5%) | 255.45-277.13 | -0.3% / -1.7% | -0.4% | 22.5M |
| DIA | 502.83 (10:01 iex) | -0.2% | 503.80 | 503.66 / 502.83-504.18 | 6.46 (1.3%) | 474.51-512.99 | +1.1% / -0.7% | +1.3% | 2.6M |
| TLT | 79.36 (10:05 iex) | -0.1% | 79.45 | 79.15 / 79.15-79.44 | 0.58 (0.7%) | 79.27-82.08 | -1.1% / -1.1% | -0.7% | 32.8M |
| GLD | 325.42 (10:04 iex) | +0.4% | 324.24 | 324.35 / 324.03-325.65 | 6.28 (1.9%) | 323.92-352.91 | -3.8% / -7.2% | -2.1% | 8.3M |
| USO | 130.11 (10:04 iex) | -2.3% | 133.13 | 130.70 / 129.52-130.70 | 3.68 (2.8%) | 126.79-146.56 | -2.4% / -7.9% | -3.5% | 2.3M |
| SMH | 444.00 (10:04 iex) | -0.0% | 444.03 | 446.93 / 441.50-447.84 | 18.69 (4.2%) | 408.18-472.50 | +0.5% / -5.9% | -4.7% | 8.9M |
| XLK | 167.35 (10:05 iex) | +0.6% | 166.30 | 166.94 / 166.43-167.63 | 4.35 (2.6%) | 151.71-169.67 | +2.7% / -1.0% | -1.4% | 11.5M |
| XLF | 55.80 (10:05 iex) | -0.3% | 55.97 | 55.90 / 55.77-55.98 | 0.73 (1.3%) | 52.29-57.34 | +1.4% / -0.2% | +1.9% | 36.7M |
| XLE | 62.77 (10:05 iex) | -0.5% | 63.11 | 62.80 / 62.62-62.95 | 1.20 (1.9%) | 56.33-63.81 | +3.7% / +0.4% | +4.2% | 29.6M |
| XLV | 181.43 (10:05 iex) | -0.2% | 181.71 | 181.68 / 181.47-182.99 | 2.49 (1.4%) | 172.85-185.79 | +0.9% / +0.1% | +2.0% | 10.3M |
| XLI | 168.97 (10:05 iex) | -0.1% | 169.13 | 169.01 / 168.81-169.45 | 2.50 (1.5%) | 157.79-172.47 | +1.7% / +1.9% | +1.4% | 7.8M |
| XLY | 118.28 (10:04 iex) | -0.1% | 118.42 | 118.63 / 118.18-118.77 | 1.73 (1.5%) | 112.24-121.54 | +1.0% / +1.0% | +0.7% | 6.9M |
| XLP | 88.81 (10:05 iex) | -0.5% | 89.24 | 89.01 / 88.78-89.22 | 1.20 (1.3%) | 86.06-92.81 | +0.2% / +0.1% | +2.3% | 14.4M |
| XLU | 43.41 (10:04 iex) | -0.4% | 43.59 | 43.51 / 43.38-43.65 | 0.58 (1.3%) | 41.33-44.54 | +1.3% / +1.6% | +1.8% | 20.0M |
| XLB | 49.73 (10:05 iex) | -0.5% | 49.98 | 49.96 / 49.71-49.99 | 0.80 (1.6%) | 46.95-52.53 | +0.4% / -1.4% | +2.3% | 11.1M |
| XLRE | 44.68 (10:04 iex) | -0.4% | 44.87 | 44.87 / 44.68-44.91 | 0.55 (1.2%) | 42.71-45.29 | +2.4% / +3.5% | +2.1% | 6.6M |
| XLC | 115.37 (10:05 iex) | -0.6% | 116.02 | 115.83 / 115.27-115.88 | 2.01 (1.7%) | 106.66-118.09 | +3.7% / +7.7% | +0.7% | 6.3M |
| KRE | 60.70 (10:05 iex) | -0.8% | 61.18 | 61.25 / 60.63-61.31 | 1.05 (1.7%) | 59.42-69.11 | -2.8% / -9.8% | +0.8% | 24.3M |
| XHB | 94.60 (10:05 iex) | -0.6% | 95.21 | 95.07 / 94.49-95.27 | 1.95 (2.1%) | 94.22-104.44 | -3.3% / -4.5% | +0.3% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 342.25 (10:05 iex) | -0.3% | 343.40 | 342.41 / 341.01-343.18 | 6.12 (1.8%) | 323.20-354.70 | +0.4% / -0.6% | +0.4% | 41.2M |
| MSFT | 464.69 (10:05 iex) | +0.6% | 461.84 | 460.99 / 459.64-465.26 | 12.15 (2.6%) | 418.67-484.79 | +1.7% / -6.2% | +0.7% | 25.7M |
| NVDA | 138.70 (10:05 iex) | -1.0% | 140.11 | 140.43 / 136.79-140.48 | 6.48 (4.6%) | 118.25-159.72 | +2.6% / -14.6% | -0.9% | 253.5M |
| AMZN | 274.06 (10:05 iex) | +0.0% | 273.99 | 274.64 / 273.34-275.14 | 5.79 (2.1%) | 245.56-275.60 | +4.8% / +6.0% | +1.6% | 38.5M |
| GOOGL | 283.70 (10:05 iex) | -0.6% | 285.55 | 284.98 / 282.93-285.19 | 8.00 (2.8%) | 259.00-301.45 | +0.9% / -1.6% | -1.6% | 31.6M |
| META | 712.04 (10:05 iex) | -1.4% | 722.07 | 721.01 / 711.84-721.40 | 22.12 (3.1%) | 621.97-744.64 | +6.0% / +11.3% | -0.1% | 13.4M |
| TSLA | 387.82 (10:05 iex) | +0.9% | 384.24 | 388.09 / 385.75-390.50 | 13.72 (3.6%) | 343.60-430.50 | +0.2% / +0.1% | -1.9% | 32.1M |
| AVGO | 399.75 (10:05 iex) | +0.4% | 397.98 | 399.75 / 398.30-402.04 | 16.84 (4.2%) | 300.20-405.65 | +10.9% / +17.0% | -0.5% | 32.6M |
| AMD | 486.01 (10:05 iex) | +1.9% | 476.95 | 479.73 / 478.41-487.99 | 28.06 (5.9%) | 402.69-515.64 | +3.8% / -1.2% | -5.5% | 23.6M |
| ORCL | 116.23 (10:04 iex) | +0.8% | 115.26 | 115.98 / 114.93-117.06 | 5.61 (4.9%) | 92.27-126.00 | +5.9% / -0.9% | -4.7% | 36.4M |
| NFLX | 62.61 (10:05 iex) | -0.7% | 63.03 | 62.80 / 62.27-62.98 | 1.90 (3.0%) | 57.93-65.75 | +3.1% / +1.5% | -0.1% | 39.8M |
| CRM | 157.66 (10:04 iex) | +0.9% | 156.29 | 156.38 / 156.11-158.70 | 5.06 (3.2%) | 152.72-196.02 | -6.7% / -20.8% | +0.6% | 10.2M |
| JPM | 310.51 (10:04 iex) | -0.2% | 311.19 | 311.21 / 310.00-311.50 | 5.54 (1.8%) | 288.09-329.91 | +0.9% / -3.8% | +1.7% | 8.2M |
| GS | 810.00 (10:04 iex) | -0.4% | 813.62 | 815.80 / 809.33-815.98 | 17.47 (2.1%) | 770.09-859.20 | +0.2% / -4.2% | -0.9% | 2.0M |
| BAC | 46.92 (10:04 iex) | -0.6% | 47.19 | 47.15 / 46.90-47.17 | 0.92 (1.9%) | 43.55-49.02 | +1.6% / -2.3% | +0.6% | 43.6M |
| XOM | 161.94 (10:05 iex) | -0.6% | 162.84 | 162.40 / 161.35-162.40 | 3.25 (2.0%) | 145.68-166.03 | +3.1% / -1.3% | +4.5% | 13.3M |
| CVX | 213.41 (10:05 iex) | -0.8% | 215.13 | 214.28 / 212.83-214.45 | 4.24 (2.0%) | 190.45-217.83 | +4.0% / +0.9% | +5.3% | 7.7M |
| LLY | 1,344.49 (10:05 iex) | -0.4% | 1,350.39 | 1,347.94 / 1,344.54-1,361.86 | 25.77 (1.9%) | 1,285.35-1,451.26 | -1.1% / -1.1% | +2.7% | 2.8M |
| UNH | 352.13 (10:05 iex) | -0.5% | 353.85 | 353.74 / 352.10-354.87 | 8.43 (2.4%) | 325.25-370.14 | +1.0% / -5.1% | +1.5% | 5.8M |
| JNJ | 258.81 (10:05 iex) | -0.4% | 259.80 | 259.50 / 258.82-261.46 | 4.62 (1.8%) | 249.91-273.11 | -0.1% / -2.6% | +2.1% | 7.2M |
| WMT | 123.88 (10:05 iex) | -0.6% | 124.61 | 124.21 / 123.65-124.48 | 2.06 (1.7%) | 118.28-129.31 | +0.6% / +0.0% | +2.4% | 22.6M |
| COST | 1,051.27 (10:01 iex) | -0.5% | 1,056.83 | 1,054.35 / 1,051.27-1,056.58 | 16.32 (1.5%) | 997.06-1,118.45 | -0.1% / +1.6% | +2.5% | 2.1M |
| HD | 327.57 (10:04 iex) | -0.8% | 330.36 | 329.91 / 327.13-330.49 | 5.64 (1.7%) | 323.23-363.36 | -2.9% / -2.2% | +0.9% | 3.9M |
| CAT | 582.37 (10:04 iex) | -0.3% | 584.00 | 583.50 / 581.38-585.09 | 16.39 (2.8%) | 528.00-604.67 | +2.7% / -1.9% | +0.4% | 2.9M |
| BA | 161.06 (10:04 iex) | +0.1% | 160.87 | 160.71 / 160.50-161.29 | 3.86 (2.4%) | 147.97-177.80 | -0.3% / -4.4% | -0.2% | 7.7M |
| DAL | 85.15 (10:04 iex) | +2.4% | 83.14 | 84.23 / 84.12-85.65 | 2.46 (3.0%) | 78.04-87.09 | +1.2% / +0.2% | +1.1% | 5.4M |
| UAL | 111.64 (10:04 iex) | +3.5% | 107.88 | 110.01 / 109.79-112.91 | 3.95 (3.7%) | 98.68-114.00 | +1.2% / +0.9% | +1.3% | 3.6M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| OKTA | 258.37 (10:05 iex) | +6.5% | 242.50 | 248.07 / 247.99-263.30 | 10.99 (4.5%) | 190.00-244.99 | +11.6% / +18.5% | +8.1% | 3.6M |
| NET | 420.48 (10:05 iex) | +5.8% | 397.54 | 408.00 / 406.30-422.44 | 21.70 (5.5%) | 303.64-403.26 | +9.5% / +23.0% | -0.1% | 5.9M |
| ZS | 308.86 (10:03 iex) | +5.2% | 293.71 | 301.61 / 301.61-312.07 | 12.06 (4.1%) | 246.24-309.58 | +6.1% / +20.7% | +2.6% | 2.2M |
| DDOG | 205.09 (10:05 iex) | +5.2% | 195.04 | 198.25 / 197.06-207.79 | 9.81 (5.0%) | 163.21-208.55 | +3.4% / -2.3% | -4.5% | 5.6M |
| CRWD | 276.05 (10:05 iex) | +4.9% | 263.13 | 271.42 / 269.85-279.39 | 11.09 (4.2%) | 222.05-278.37 | +6.0% / +9.6% | +2.7% | 10.5M |
| PANW | 530.38 (10:04 iex) | +4.5% | 507.71 | 517.00 / 516.09-535.65 | 19.90 (3.9%) | 386.44-513.68 | +9.6% / +28.3% | +2.9% | 7.8M |
| MRNA | 260.68 (10:05 iex) | +3.9% | 251.00 | 252.20 / 251.00-265.62 | 19.60 (7.8%) | 208.51-282.50 | +3.2% / +8.0% | +2.2% | 9.4M |
| ABT | 111.08 (10:05 iex) | +3.8% | 106.98 | 110.52 / 109.43-113.34 | 2.07 (1.9%) | 100.40-108.88 | +1.7% / +1.0% | +1.4% | 6.8M |
| MOS | 21.53 (10:05 iex) | -2.4% | 22.06 | 21.84 / 21.42-22.00 | 0.83 (3.7%) | 19.98-23.13 | +3.3% / +8.2% | +0.4% | 12.4M |
| LYFT | 15.39 (10:04 iex) | -1.6% | 15.65 | 15.70 / 15.38-15.70 | 0.60 (3.8%) | 13.82-17.67 | -0.2% / -4.9% | +3.6% | 11.1M |
| DKNG | 17.61 (10:04 iex) | -1.6% | 17.90 | 17.88 / 17.61-17.91 | 0.73 (4.1%) | 15.40-18.31 | +4.1% / -3.5% | +2.8% | 10.3M |
| LRCX | 178.29 (10:05 iex) | -1.6% | 181.22 | 181.77 / 177.38-182.26 | 10.31 (5.7%) | 171.21-214.38 | -3.9% / -13.3% | -5.2% | 11.5M |
| MGM | 32.58 (10:03 iex) | -1.5% | 33.09 | 32.99 / 32.58-32.99 | 0.87 (2.6%) | 32.17-34.66 | -0.3% / +2.5% | -0.1% | 3.5M |
| STZ | 129.91 (10:05 iex) | -1.5% | 131.94 | 130.92 / 129.54-131.11 | 3.32 (2.5%) | 129.21-149.47 | -5.5% / -5.3% | -0.8% | 1.9M |
| CEG | 274.61 (10:05 iex) | -1.5% | 278.82 | 280.05 / 273.74-280.58 | 9.43 (3.4%) | 225.43-283.53 | +8.1% / +8.1% | -0.7% | 3.8M |
| WYNN | 80.37 (10:02 iex) | -1.4% | 81.53 | 81.40 / 80.33-81.60 | 2.28 (2.8%) | 78.38-86.14 | -0.8% / +0.7% | +0.2% | 1.5M |
