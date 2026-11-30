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

# Pre-market brief: Monday 2026-11-30, 09:05 ET (15:05 Stockholm)

I'm adding no new positions today and keeping the SPY long with its bracket unchanged. Neither of its exit conditions has happened. The four ideas I checked (TSLA, MCHP, NVDA, QQQ) each came out between about +0.02R and −0.15R on my own numbers, so all four go to `passed` with levels.

## 1. Tape

**Last week.** The S&P 500 had its best week since April 2025:
- Friday's half-day closed at 7,297.49, up 1.60% on the day and 5.60% on the week.
- The Nasdaq-100 rose 6.78% on the week (JBizNews, Nov 29).
- The VIX closed Friday at **23.81**, down 2.99 points. It was above 40 on Nov 20 (Kalkine; ad-hoc-news). One outlier source gives 25.13, which still passes the SPY test.

**This morning.**
- Futures are firmer: SPY +0.2% at 730.07, QQQ +0.6% at 654.77 (Alpaca).
- Chips and storage lead: STX +7.4%, WDC +6.0%, MU +3.4%, MCHP +3.6%, TSM +2.9%.
- TSLA is +3.2% on a WSJ merger report.
- NVDA is −2.3% at 147.04, weak against its own sector, ahead of Huang's congressional appearances.
- Oil is slightly bid after OPEC+ ended Sunday's meeting with no production change. Brent is +0.8% to about $91.56, but still about −20% for November.

**The regime.** This is a rebound after a capitulation, with risk-on leadership back in AI hardware. Behind it:
- A Fed hike at the Dec 8–9 meeting is fully priced (about 99% for 25bp per CME FedWatch, via JBizNews).
- Friday's payrolls report is the week's macro test.

**Which side has the edge.** Slightly long. Momentum after a VIX spike-and-reversal usually lasts more than a week, but much of it is already in price (SPY +1.7% over 5 days, and it is already my one position).

## 2. Calendar

Stockholm = ET + 6h today (from the book state's clock).

| Time ET / Stockholm | Event | Actual or consensus | Touches |
|---|---|---|---|
| Sun 20:00ish ET | OPEC+ meeting | **Out.** No 2027 targets disclosed, no change; Brent +0.8% | XLE/USO (none held) |
| Sun 20:06 ET | MCHP spin-off of Data Center unit + Q3 guide raised (RTTNews 20:06 ET; GlobeNewswire release Nov 29) | **Out.** Stock +3.6% pre-market | MCHP (passed) |
| Sun evening | WSJ: SpaceX–Tesla all-stock merger could be agreed "by year-end or shortly after" (via Investing.com, Nov 29 19:32 PST) | **Out.** TSLA +3.2% | TSLA (passed) |
| 08:30 / 14:30 | MCHP conference call | Done | — |
| 09:45 / 15:45 | Chicago PMI (Nov) | Consensus 56.4, prior 55.3 | SPY |
| 10:30 / 16:30 | Dallas Fed manufacturing | Consensus not verified | SPY (minor) |
| 16:00 / 22:00 | MSCI rebalance effective at the close (Strategy/MSTR deleted) | Scheduled | none |
| Tue Dec 1, 10:00 / 16:00 | ISM Manufacturing; JOLTS (Oct) | ISM about 54.8–55.0 (prior 55.5); JOLTS about 7.5M | SPY |
| Tue Dec 1 | Huang closed-door House panels (sources conflict between Dec 1 and Dec 1–2); MCHP at the UBS conference | — | NVDA |
| Tue Dec 1, after close | MRVL, CRWD, MDB, OKTA earnings | — | semis/software |
| Wed Dec 2 | ADP (standard 08:15 ET slot, not verified); CRM and SNOW after close | ADP about 77.5k | SPY |
| Thu Dec 3, 08:30 / 14:30 | Jobless claims | About 189k | SPY |
| Thu Dec 3, 10:00 / 16:00 | ISM Services; **Huang testifies at Senate Banking** | About 54.3–55 | NVDA |
| Thu Dec 3, 16:00 / 22:00 | Tesla annual meeting | — | TSLA |
| Fri Dec 4, 08:30 / 14:30 | **November payrolls** | About 87.5–92k, unemployment 4.1%, hourly earnings +0.3% | SPY |
| Dec 8–9 | FOMC, decision Dec 9 | About 99% for a 25bp hike | SPY |

## 3. Open positions and resting entries

**SPY long, 17 shares @ 721.96, session 2 of 10. Stop 692 / target 760. Hold, no change.**
- **First invalidation: a daily VIX close above 32.** Not met. Friday's VIX close was 23.81, with other sources giving up to about 25.1.
- **Second invalidation: FedWatch above 50% for a 50bp December hike.** Not met. Friday's FedWatch showed about 99% for 25bp (JBizNews, Nov 29). The last explicit 50bp readings I found were 3–10% (Nov 25, second-hand).
- **No binary event:** SPY is an ETF.
- **Live bracket:** both orders are live per the book state. Nothing to repair.

**Resting entries:** none.

## 4. New plays

None. Each candidate cleared the catalyst check but none had a value clearly above zero at conviction 3 (details in section 6).

## 5. Both sides

**Best long: TSLA, buy stop 416 / stop 393 / target 462 (2.0R), P(target first) 0.34. Passed at conviction 2.**
- **Catalyst.** WSJ (via Investing.com, Nov 29 evening): an all-stock SpaceX deal could be agreed by year-end. Tesla holders reportedly want a premium of at least 20%.
- **Why the stop entry at 416.** It sits above the 20-day high of 414.23 and the pre-market price of 412.84.
- **How I got 0.34.** The stop is 1.15 ATR away and the target 2.3 ATR. A random walk gives about 0.33 for touching the target first, and about 0.29 once some trades run out the ten sessions without hitting either level. I added about 5 points for drift from the premium expectation.
- **Why it's only conviction 2.**
  - Talks have been public since October (Bloomberg reported on them Nov 12), and Musk has said there is "no guarantee" of terms.
  - A 20% premium on the pre-October price (50-day average about 378) is about 453, so much of the premium is already in the price.
  - SpaceX's lockup ends Dec 8, which can weigh on the share currency of the deal.
  - The Dec 3 annual meeting is a sell-the-news risk.
  - Value ≈ +0.02R. That is noise, not edge.

**Best short: NVDA at market about 147.04 / stop 166 / target 125 (1.16R), P 0.42. Passed.**
- **Case for it.** NVDA is weak against a strong chip tape (−2.3% while SMH is +1.1%), going into the House sessions and the Dec 3 Senate Banking hearing on export controls.
- **Stop placement.** The stop sits above the Nov 23 reinstatement-day close of 165.05.
- **How I got 0.42.** A random walk gives about 0.46. I trimmed it because the hearing can go either way and the stock squeezed +31% one day last week.
- **Value ≈ −0.09R.**
- **Next earnings:** not confirmed (about 2027-02-24, inferred last session).

**Also looked at on the short side:**
- **QQQ at 664.** Value is negative, and it offsets the SPY long.
- **MSTR.** The MSCI deletion takes effect today. Forced selling ends at the close, which is not a short setup.
- **T, MRK, LVS.** All down 2–3% pre-market with no dated cause I could find (Chartmill lists healthcare and casinos as losers but gives no reason).
- **Defensives (XLP, WMT, COST near 20-day highs) as a rotation short.** No dated catalyst.

## 6. Passing on

- **TSLA long:** levels in section 5. Value ≈ +0.02R at an honest P of 0.34. The merger premium is partly priced, and the Dec 3 meeting and Dec 8 SpaceX lockup are risks. Next earnings not looked up this session (likely late January). Conviction 2.
- **MCHP long, limit 61.20 / stop 57.20 / target 69.20 (2.0R), P 0.34.**
  - The catalyst is verified at the release (GlobeNewswire Nov 29, via Quiver and RTTNews), but it is thin. The Q3 guide moved only from −3%/+1% to −1%/+1% sequential.
  - The PMC Solutions IPO is 12–18 months away, and Microchip keeps at least 80%.
  - Value ≈ +0.02R. Next earnings is about 2027-02-04 (estimated, not confirmed).
- **NVDA short:** section 5. Value −0.09R.
- **QQQ short, limit 664 / stop 690 / target 625 (1.5R), P 0.34.** Value −0.15R. Friday's review made it conditional on SPY being flat or lower, and SPY is +1.2% from the long's entry. It also offsets the open long.
- **STX, WDC: no levels.**
  - They are up 6–7% (about 0.7 ATR) before the open, which makes them a chase.
  - The only "Morgan Stanley upgrade" story I found for STX is single-sourced, and search turned up an identical March 2024 note. I couldn't verify a new action today.
  - MU's results are Dec 17, outside the window, but its 10.8% ATR gives poor R.
- **T, MRK, LVS: no levels.** No dated reason found for their moves.

## 7. For the post-open review

- **SPY:** leave the bracket. The VIX test is on the *daily close*, so 10:05 cannot trigger it. Chicago PMI (09:45 ET; consensus 56.4) does not change that.
- **TSLA:** take it only on new primary-source information before 10:05: a company statement or 8-K naming an exchange ratio or premium. Without that it stays conviction 2. Do not chase a gap through 416.
- **MCHP:** no action. The idea only becomes a trade with new information. A slow fill near 61.2 is not that.
- **NVDA:** no short before the hearings unless it loses 140 on volume with SMH red. Even then the value is about zero, so skip.

## 8. Book state

- **Exposure:** gross 12% and net +12% of equity, against caps of 150% and ±100%. No sector exposure beyond the index.
- **Risk at stake:** 0.49% of the 4.0% cap. 1 of 8 slots used, 0 resting entries.

```json
{
  "date": "2026-11-30",
  "no_trade": true,
  "session_note": "Post-capitulation risk-on (S&P +5.6% last week, VIX closed 23.81, chips leading pre-market, 25bp Dec hike ~99% priced); SPY long held with bracket unchanged since neither invalidation is met. No new plays: TSLA (WSJ merger timeline) and MCHP (spin-off + small guide raise) work out to ~+0.02R at honest probabilities, NVDA/QQQ shorts are negative. Would act on TSLA only on a company-confirmed exchange ratio/premium, or a QQQ short at 660-668 only with SPY flat or lower.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "TSLA",
      "direction": "long",
      "entry_type": "stop",
      "entry": 416.00,
      "stop": 393.00,
      "targets": [462.00],
      "p_target_first": 0.34,
      "reason": "WSJ (via Investing.com, Nov 29) says SpaceX-Tesla all-stock deal could be agreed by year-end with holders seeking >=20% premium; breakout over the 414.23 20d high, but talks public since October, premium partly priced, Dec 3 annual meeting and Dec 8 SpaceX lockup are risks; ~+0.02R, conviction 2."
    },
    {
      "ticker": "MCHP",
      "direction": "long",
      "entry_type": "limit",
      "entry": 61.20,
      "stop": 57.20,
      "targets": [69.20],
      "p_target_first": 0.34,
      "reason": "Nov 29 release: Data Center unit to become PMC Solutions (IPO in 12-18 months, MCHP keeps >=80%) and FQ3 guide raised from -3%/+1% to -1%/+1% seq. Real but thin catalyst after a +4.7% Friday; ~+0.02R, conviction 2. Next earnings ~2027-02-04 (estimated)."
    },
    {
      "ticker": "NVDA",
      "direction": "short",
      "entry_type": "market",
      "entry": 147.04,
      "stop": 166.00,
      "targets": [125.00],
      "p_target_first": 0.42,
      "reason": "Weak against a strong chip tape (-2.3% vs SMH +1.1%) going into House panels and the Dec 3 Senate Banking export-control hearing, but the hearing is two-way, the 10% ATR and last week's +31% day point to squeeze risk; about -0.09R."
    },
    {
      "ticker": "QQQ",
      "direction": "short",
      "entry_type": "limit",
      "entry": 664.00,
      "stop": 690.00,
      "targets": [625.00],
      "p_target_first": 0.34,
      "reason": "The 660-668 level carried from Friday's review sits at the ~663.6 20d average, but SPY is higher, a short would offset the open SPY long, and it fights a post-capitulation rebound; about -0.15R."
    }
  ]
}
```

Sources:
- [JBizNews: Week ahead, Friday closes, week calendar, FedWatch ~99% 25bp](https://jbiznews.com/week-ahead-jobs-report-and-fed-meeting-test-wall-streets-rally/)
- [MLQ: Week ahead (Huang Senate Banking Dec 3 10:00 ET, Tesla annual meeting Dec 3, MRVL/CRM timing)](https://mlq.ai/news/week-ahead-us-jobs-report-rbi-decision-huang-hearing-marvell-earnings/)
- [Kalkine: VIX fell 2.99 to 23.81](https://kalkine.com/news/general-news/why-the-vix-fell-299-points-to-2381-as-fear-eased-on-wall-street)
- [ad-hoc-news: VIX closed Friday at 23.81](https://www.ad-hoc-news.de/boerse/news/marktberichte/vix-closed-friday-at-23-81-down-15-84-prozent-on-ai-rebound/70569150)
- [ByteWire: S&P best week since April 2025 (VIX 25.13 outlier)](https://bytewire.news/wall-street-indexes-rally-sp-500-logs-best-week-since-april-2025/)
- [Trading Economics: US futures Nov 30](https://tradingeconomics.com/united-states/stock-market)
- [Yahoo/Investing.com: Premarket movers Nov 30 (MCHP, MU, AMD, AVGO)](https://finance.yahoo.com/markets/stocks/articles/premarket-movers-microchip-circle-globus-125153065.html)
- [RTTNews: Microchip spin-off, lifts Q3 outlook (Nov 29, 20:06 ET)](https://www.rttnews.com/3718816/microchip-to-spin-off-data-center-solutions-unit-lifts-q3-sales-outlook.aspx)
- [Quiver Quant: Microchip press release text](https://www.quiverquant.com/news/Microchip+Technology+Announces+Plan+to+Spin+Off+Data+Center+Solutions+Business+as+PMC+Solutions+Inc.+and+Pursue+IPO)
- [Investing.com via Yahoo: SpaceX and Tesla near all-stock merger, WSJ (Nov 29)](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-near-stock-merger-033230313.html)
- [Bloomberg: SpaceX–Tesla talks progress (Nov 12)](https://www.bloomberg.com/news/articles/2026-11-12/spacex-and-tesla-talks-on-record-merger-are-said-to-progress)
- [Yahoo: Tesla and SpaceX could announce merger as soon as December](https://finance.yahoo.com/markets/stocks/articles/tesla-spacex-could-announce-merger-130802489.html)
- [US News/AP: OPEC+ ends meeting without disclosing 2027 targets (Nov 29)](https://www.usnews.com/news/business/articles/2026-11-29/major-opec-members-end-meeting-without-disclosing-2027-production-targets)
- [Wisevoter: Oil prices rise Nov 30](https://wisevoter.com/world/2026/11/30/oil-prices-rise-standard-chartered-opec-outlook)
- [Bloomingbit: Nvidia below $150 ahead of hearings](https://en.bloomingbit.io/feed/news/125518)
- [Pomegra: Nvidia falls again as Huang faces Senate hearing](https://pomegra.io/news/nvidia-nvda-falls-again-as-huang-faces-senate-hearing)
- [Benzinga: Nvidia edges lower ahead of hearings (headline only, 403)](https://www.benzinga.com/markets/tech/26/11/63697676/nvidia-stock-edges-lower-ahead-of-jensen-huangs-congressional-hearings)
- [CryptoNews: MSCI removes Strategy at Nov 30 close; week calendar](https://cryptonews.net/news/finance/33826106/)
- [Micron Q1 FY27 earnings date Dec 17 (Quiver)](https://www.quiverquant.com/news/Micron+Technology+Announces+Date+for+Fiscal+First+Quarter+2026+Earnings+Conference+Call)
- [Microchip next earnings estimate (Yahoo)](https://finance.yahoo.com/news/heres-expect-microchip-technologys-next-142426677.html)
- [Chartmill: S&P 500 premarket movers Nov 30 (headline only, 403)](https://chartmill.com/news/COHR/Chartmill-59311-SP-500-Premarket-Movers-on-Nov-30-2026-Chip-Stocks-Rise-as-Healthcare-and-Casino-Names-Fall)
- [Finexus: Morgan Stanley upgrade Seagate (single source, unverified)](https://api.finexus.net/api/news/earnings/130498/html)
- [Stocktwits: WDC/STX Toshiba rebound (Oct 5, stale)](https://stocktwits.com/news-articles/markets/equity/wdc-stx-stocks-rebound-premarket-as-analysts-downplay-toshiba-capacity-expansion-fears/cZDpqppRBSN)
- [Hellenic Shipping News: FedWatch December hike odds after CPI](https://www.hellenicshippingnews.com/fed-rate-hike-odds-in-december-at-88-after-hot-cpi-cme-fedwatch/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Monday 2026-11-30. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,124.59**
- Cash: $90,700.48
- Session P&L so far: +0.04% (new entries are blocked at -3.0%)
- Gross exposure: $12,424 (12% of equity, cap 150%)
- Net exposure: $+12,424 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $509 (0.49% of equity, cap 4.0%) — 3.51% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| SPY | long | 17 | 721.96 | 730.83 | +151 (+1.2%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **SPY**, opened 2026-11-27 (session 2 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 145 | 49 | 84 | -0.00R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 1 | 100% |
| 30%-35% | 58 | 43% |
| 35%-40% | 91 | 30% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 37% of 183 brackets reached target first. Your Brier score is 0.235; saying 37% every time scores 0.234. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| SPY | 730.89 (10:05 iex) | +0.4% | 728.32 | 731.85 / 730.53-733.47 | 17.11 (2.3%) | 686.75-775.64 | -1.3% / -3.8% | +1.7% | 65.2M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 730.89 (10:05 iex) | +0.4% | 728.32 | 731.85 / 730.53-733.47 | 17.11 (2.3%) | 686.75-775.64 | -1.3% / -3.8% | +1.7% | 65.2M |
| QQQ | 655.23 (10:05 iex) | +0.7% | 650.99 | 655.79 / 654.19-658.30 | 23.32 (3.6%) | 606.23-701.45 | -1.9% / -7.8% | +0.9% | 63.8M |
| IWM | 273.65 (10:05 iex) | -0.1% | 273.79 | 274.73 / 273.43-275.34 | 6.29 (2.3%) | 256.32-286.17 | -0.0% / -1.1% | +3.6% | 28.1M |
| DIA | 508.58 (10:04 iex) | +0.2% | 507.60 | 509.38 / 507.95-510.18 | 9.51 (1.9%) | 479.40-536.00 | -0.7% / -1.3% | +3.5% | 4.3M |
| TLT | 81.09 (10:04 iex) | -0.2% | 81.27 | 81.38 / 81.02-81.41 | 0.82 (1.0%) | 79.11-82.81 | +0.3% / +1.8% | +1.1% | 39.8M |
| GLD | 333.80 (10:04 iex) | -0.2% | 334.40 | 331.25 / 331.04-335.24 | 8.93 (2.7%) | 313.96-380.18 | -5.1% / -9.6% | -0.2% | 11.1M |
| USO | 139.57 (10:04 iex) | +1.3% | 137.77 | 141.03 / 139.44-141.05 | 4.76 (3.5%) | 132.28-171.82 | -4.4% / -8.2% | -0.2% | 4.5M |
| SMH | 448.27 (10:04 iex) | +1.9% | 440.06 | 446.12 / 444.45-450.87 | 31.62 (7.2%) | 393.88-535.32 | -6.5% / -18.3% | -1.7% | 13.9M |
| XLK | 161.70 (10:05 iex) | +1.0% | 160.15 | 161.42 / 160.95-162.54 | 7.56 (4.7%) | 148.09-182.29 | -3.8% / -12.2% | -0.3% | 17.1M |
| XLF | 57.09 (10:04 iex) | -0.1% | 57.16 | 57.23 / 57.05-57.31 | 1.00 (1.8%) | 54.42-60.04 | -0.1% / +2.3% | +2.8% | 42.1M |
| XLE | 62.51 (10:05 iex) | +1.4% | 61.67 | 62.27 / 62.21-62.68 | 1.39 (2.3%) | 59.55-70.15 | -2.1% / -4.2% | +1.3% | 36.8M |
| XLV | 183.72 (10:05 iex) | -0.3% | 184.20 | 184.53 / 183.11-185.06 | 3.40 (1.8%) | 176.71-192.32 | -0.3% / +3.7% | +3.8% | 13.4M |
| XLI | 166.48 (10:04 iex) | +0.6% | 165.56 | 166.46 / 166.21-167.02 | 4.02 (2.4%) | 155.70-172.40 | -0.1% / -1.1% | +2.6% | 9.7M |
| XLY | 119.89 (10:04 iex) | -0.1% | 119.97 | 120.90 / 119.69-120.94 | 2.92 (2.4%) | 112.03-122.92 | +1.4% / +4.6% | +3.5% | 10.1M |
| XLP | 91.45 (10:05 iex) | -1.3% | 92.68 | 92.63 / 91.43-92.73 | 1.33 (1.4%) | 88.87-93.48 | +1.7% / +6.5% | +3.1% | 22.4M |
| XLU | 43.56 (10:05 iex) | -0.4% | 43.73 | 43.85 / 43.55-43.88 | 0.56 (1.3%) | 42.63-44.40 | +0.5% / +3.9% | +1.7% | 25.6M |
| XLB | 51.98 (10:04 iex) | -0.3% | 52.15 | 52.20 / 51.86-52.20 | 1.11 (2.1%) | 48.21-54.63 | +0.8% / +2.6% | +5.5% | 13.1M |
| XLRE | 43.89 (10:04 iex) | -0.6% | 44.14 | 44.11 / 43.89-44.16 | 0.65 (1.5%) | 42.40-45.34 | +0.6% / +3.6% | +2.9% | 7.8M |
| XLC | 107.39 (10:05 iex) | -0.1% | 107.48 | 107.61 / 107.23-107.89 | 2.58 (2.4%) | 99.33-109.26 | +2.5% / -0.4% | +4.6% | 7.8M |
| KRE | 69.91 (10:05 iex) | -0.6% | 70.35 | 70.19 / 69.86-70.62 | 1.30 (1.8%) | 68.14-75.80 | -1.8% / -1.0% | +1.6% | 15.6M |
| XHB | 103.85 (10:04 iex) | -0.6% | 104.52 | 104.22 / 103.52-104.52 | 3.02 (2.9%) | 96.34-108.78 | +2.4% / +5.8% | +6.8% | 2.2M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 356.51 (10:05 iex) | -0.6% | 358.54 | 359.05 / 356.36-359.44 | 7.77 (2.2%) | 325.08-360.83 | +2.7% / +4.4% | +2.7% | 50.7M |
| MSFT | 492.93 (10:04 iex) | +0.0% | 492.85 | 494.26 / 490.35-495.10 | 16.88 (3.4%) | 477.39-558.07 | -4.2% / -5.0% | -1.1% | 29.5M |
| NVDA | 148.59 (10:05 iex) | -1.3% | 150.49 | 147.32 / 146.88-150.34 | 15.35 (10.2%) | 124.50-209.98 | -11.1% / -25.6% | +3.1% | 357.2M |
| AMZN | 256.63 (10:05 iex) | +1.0% | 254.12 | 256.69 / 255.67-258.67 | 10.83 (4.3%) | 229.36-275.34 | -1.4% / -0.4% | -1.3% | 52.5M |
| GOOGL | 282.38 (10:05 iex) | +2.7% | 274.96 | 278.28 / 278.28-283.73 | 11.74 (4.3%) | 262.73-304.97 | -2.7% / -13.2% | +0.8% | 39.8M |
| META | 627.16 (10:05 iex) | -0.3% | 628.96 | 630.62 / 626.47-641.85 | 24.76 (3.9%) | 558.68-648.45 | +2.2% / -6.3% | +5.5% | 17.3M |
| TSLA | 408.08 (10:04 iex) | +2.0% | 400.00 | 415.24 / 404.16-417.00 | 20.11 (5.0%) | 338.15-414.23 | +4.7% / +5.9% | +6.8% | 36.0M |
| AVGO | 324.41 (10:05 iex) | +3.9% | 312.34 | 323.66 / 318.80-328.00 | 22.46 (7.2%) | 278.00-369.82 | -4.0% / -8.1% | -9.9% | 32.4M |
| AMD | 431.60 (10:04 iex) | +1.7% | 424.54 | 434.70 / 428.34-437.32 | 50.53 (11.9%) | 370.40-594.00 | -11.9% / -22.2% | -13.2% | 47.5M |
| ORCL | 110.53 (10:05 iex) | +3.2% | 107.13 | 108.23 / 108.12-111.70 | 7.83 (7.3%) | 99.34-135.20 | -8.6% / -17.0% | -3.1% | 39.4M |
| NFLX | 60.78 (10:04 iex) | -0.2% | 60.93 | 60.45 / 59.87-60.83 | 1.91 (3.1%) | 56.56-67.49 | -1.1% / -7.6% | +4.2% | 39.3M |
| CRM | 195.63 (10:04 iex) | -1.3% | 198.21 | 196.08 / 194.00-197.90 | 8.12 (4.1%) | 179.91-234.62 | -4.7% / -11.9% | +8.1% | 7.1M |
| JPM | 325.71 (10:04 iex) | +0.9% | 322.96 | 325.89 / 324.00-327.00 | 7.69 (2.4%) | 309.18-359.80 | -2.9% / -3.4% | +0.9% | 7.3M |
| GS | 830.95 (10:04 iex) | +2.2% | 812.87 | 827.47 / 823.49-835.44 | 31.56 (3.9%) | 772.74-934.00 | -6.8% / -8.9% | -4.1% | 2.5M |
| BAC | 48.80 (10:05 iex) | -0.6% | 49.07 | 48.98 / 48.77-49.13 | 1.12 (2.3%) | 46.88-53.02 | -1.1% / -5.4% | +1.0% | 36.1M |
| XOM | 163.00 (10:05 iex) | +1.8% | 160.18 | 162.14 / 162.04-163.54 | 3.47 (2.2%) | 156.67-187.32 | -3.4% / -4.6% | +0.8% | 15.4M |
| CVX | 213.93 (10:05 iex) | +0.7% | 212.45 | 214.42 / 213.79-215.57 | 4.31 (2.0%) | 204.31-234.53 | -0.5% / -0.5% | +2.9% | 8.7M |
| LLY | 1,395.73 (10:05 iex) | +0.2% | 1,392.38 | 1,409.49 / 1,388.06-1,414.14 | 38.39 (2.8%) | 1,331.60-1,475.25 | -0.5% / +8.3% | +3.1% | 3.2M |
| UNH | 353.30 (10:04 iex) | +0.5% | 351.41 | 352.65 / 351.40-355.10 | 15.80 (4.5%) | 319.13-416.11 | -7.8% / -9.0% | +6.3% | 7.6M |
| JNJ | 274.95 (10:04 iex) | -0.2% | 275.51 | 276.51 / 272.17-276.59 | 5.99 (2.2%) | 263.37-288.81 | +0.3% / +3.3% | +3.6% | 8.2M |
| WMT | 129.54 (10:05 iex) | -2.7% | 133.13 | 132.92 / 129.30-133.00 | 2.58 (1.9%) | 122.75-133.19 | +4.3% / +12.3% | +5.6% | 24.8M |
| COST | 1,086.70 (10:05 iex) | -1.0% | 1,097.81 | 1,094.51 / 1,086.48-1,096.80 | 17.45 (1.6%) | 979.06-1,101.30 | +4.3% / +12.5% | +3.2% | 2.7M |
| HD | 358.75 (10:03 iex) | -0.9% | 362.15 | 362.27 / 358.15-362.94 | 8.92 (2.5%) | 328.54-363.65 | +4.5% / +13.5% | +7.6% | 5.3M |
| CAT | 580.02 (10:04 iex) | +3.3% | 561.74 | 570.89 / 569.50-581.58 | 29.16 (5.2%) | 508.11-637.70 | -2.3% / -19.1% | +4.5% | 3.9M |
| BA | 168.09 (10:03 iex) | +0.5% | 167.24 | 167.04 / 166.43-168.51 | 5.12 (3.1%) | 155.56-179.19 | -0.8% / -7.5% | +4.2% | 7.3M |
| DAL | 83.91 (10:04 iex) | -1.1% | 84.82 | 84.50 / 83.91-84.65 | 3.09 (3.6%) | 78.66-92.52 | -0.9% / +2.6% | +2.0% | 5.8M |
| UAL | 106.50 (10:04 iex) | -1.5% | 108.09 | 106.84 / 106.14-107.69 | 5.13 (4.7%) | 100.28-122.08 | -1.7% / +0.2% | +2.4% | 5.3M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| STX | 561.23 (10:05 iex) | +10.1% | 509.66 | 543.18 / 537.00-566.28 | 48.29 (9.5%) | 432.04-678.49 | -2.4% / -25.1% | -2.2% | 5.3M |
| WDC | 319.94 (10:04 iex) | +9.5% | 292.11 | 311.52 / 307.95-321.83 | 26.49 (9.1%) | 244.77-377.99 | -1.9% / -19.4% | -1.6% | 7.8M |
| PANW | 392.06 (10:05 iex) | +6.9% | 366.76 | 378.39 / 378.01-394.40 | 20.51 (5.6%) | 301.28-390.00 | +8.2% / +0.2% | +1.4% | 8.1M |
| MU | 684.32 (10:05 iex) | +5.8% | 646.95 | 674.75 / 669.84-692.76 | 69.90 (10.8%) | 548.13-906.54 | -11.2% / -27.2% | -6.3% | 37.4M |
| VRT | 189.03 (10:04 iex) | +5.8% | 178.71 | 184.50 / 183.79-189.67 | 17.22 (9.6%) | 160.03-240.66 | -8.5% / -18.1% | -3.3% | 7.9M |
| TER | 235.55 (10:05 iex) | +5.6% | 222.96 | 229.04 / 228.37-237.47 | 22.49 (10.1%) | 190.91-283.98 | -6.5% / -30.0% | -1.9% | 4.5M |
| ENTG | 143.05 (10:04 iex) | +5.2% | 135.99 | 139.82 / 138.87-143.42 | 13.32 (9.8%) | 116.58-161.94 | -3.2% / -7.8% | -1.6% | 3.9M |
| SNDK | 89.67 (10:05 iex) | +5.0% | 85.36 | 90.77 / 89.57-94.51 | 12.46 (14.6%) | 67.02-154.88 | -19.4% / -46.4% | -9.6% | 117.6M |
| LVS | 39.24 (10:04 iex) | -4.6% | 41.15 | 39.92 / 38.94-39.92 | 1.01 (2.5%) | 36.44-41.73 | +3.8% / +7.9% | +4.6% | 6.0M |
| GIS | 34.26 (10:04 iex) | -4.4% | 35.85 | 35.42 / 34.24-35.50 | 1.11 (3.1%) | 33.50-37.02 | +2.4% / +6.1% | +4.0% | 8.4M |
| SHOP | 135.51 (10:04 iex) | -4.4% | 141.78 | 136.75 / 131.85-138.00 | 8.20 (5.8%) | 122.83-162.10 | -1.2% / -7.7% | +7.4% | 8.7M |
| HPQ | 30.79 (10:04 iex) | -4.2% | 32.15 | 31.53 / 29.96-31.53 | 1.29 (4.0%) | 26.95-32.49 | +11.1% / +4.9% | +15.6% | 15.8M |
| LULU | 103.86 (10:05 iex) | -3.8% | 108.01 | 106.02 / 103.52-107.06 | 4.51 (4.2%) | 101.55-114.73 | +0.4% / +5.7% | +2.4% | 2.8M |
| DOCU | 77.69 (10:05 iex) | -3.7% | 80.71 | 79.68 / 77.51-80.17 | 3.06 (3.8%) | 74.15-84.20 | +2.3% / +6.5% | +7.5% | 2.3M |
| HUBS | 199.91 (10:01 iex) | -3.6% | 207.45 | 205.03 / 198.22-206.16 | 13.92 (6.7%) | 188.25-243.99 | -1.6% / -6.5% | +8.1% | 1.7M |
| NKE | 36.13 (10:05 iex) | -3.2% | 37.32 | 36.95 / 36.10-37.00 | 1.69 (4.5%) | 32.89-41.10 | -0.3% / +1.8% | +8.7% | 25.9M |
