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

# Pre-market brief: Monday 2026-12-28, 09:05 ET / 15:05 Stockholm (ET+6 today)

**Summary:** I'm placing two half-size orders, neither filled yet. One buys CCL if it dips to 28.90, fading a cruise-line drop on the Havana strike. The other shorts ORCL if it bounces to 118.20, after a report that OpenAI, its biggest customer, missed its Q4 targets. Together they risk 1.0% of equity. The daily loss limit has not triggered (session P&L +0.00%).

## 1. Tape

Futures are lower in thin post-Christmas trade. SPY is at 736.84 (−0.5%), QQQ −0.9% and SMH −2.2%; MU is −4.4% and ARM −4.2%.

There are four drivers:
- **Chip bill.** Trump said Sunday he won't sign the AI chip-export bill but will let it become law without his signature, effective about Jan 1. It bans Blackwell sales to China.
- **China's threat.** Beijing has threatened countermeasures. Reuters says it is weighing broader rare-earth curbs, but no decision has been reported.
- **OpenAI.** An FT report says OpenAI missed its internal Q4 revenue targets and burned $13.5B in the quarter. Its suppliers fell: CRWV −5.4%, NBIS −4.9%, ORCL −3.1%.
- **Cuba.** At about 02:08 ET the US struck military warehouses in Havana. Cruise lines are down 4–4.5% and airlines 1–2.6%.

The macro backdrop is hawkish:
- The Fed hiked 25bp on Dec 9 to 4.00–4.25%, and markets price an 85% chance of another hike in January.
- The 10-year yield closed at 5.04%.
- The dollar is up: the dollar index is near 106 and USDJPY is at 162.4.
- Gold is −1.2%. Oil is +0.9% (WTI about $81) on tanker attacks in the Strait of Hormuz.
- The VIX closed Thursday at 14.82, falling.

**Regime:** an AI-led risk-off rotation in a holiday-thin tape. Today's edge is on the short side in the AI/OpenAI-exposed names, and on the long side only where a geopolitical headline has hit stocks that aren't actually exposed to it.

## 2. Calendar

Stockholm is ET+6 all week.

| Time ET / Stockholm | Event | Status / consensus | Touches |
|---|---|---|---|
| Overnight | Trump lets chip bill become law unsigned (Dec 27); China threatens countermeasures | Released. SMH −2.2%, NVDA −2.1% | ORCL (AI complex) |
| ~02:08 / 08:08 | US strike on Havana | Released. RCL −4.5%, CCL −4.4%, NCLH −4.3% | CCL |
| Early Mon | FT: OpenAI misses Q4 targets | Released. ORCL −3.1% | ORCL |
| Mon 10:30 / 16:30 | Dallas Fed manufacturing index | Previous 6.8; no consensus found | Market-wide |
| Mon 13:00 / 19:00 | 2-year ($69B) and 5-year ($70B) Treasury auctions (one calendar source, not confirmed) | Ahead | Rates / ORCL |
| Tue 09:00 / 15:00 | Case-Shiller home prices | Ahead | none |
| Wed 09:45 / 15:45 | Chicago PMI | Ahead, no consensus found | Market-wide |
| Wed 14:00 / 20:00 | FOMC minutes (Dec 8–9 meeting, the hike) | Ahead; risk of a hawkish read | Both |
| Thu 08:30 / 14:30 | Jobless claims (date per one calendar; Thursday is the holiday) | Ahead | Market-wide |
| Thu Jan 1 | Market holiday; chip law takes effect | n/a | ORCL |

No macro release had come out before 09:05 today, and none is due before the post-open review.

## 3. Open positions and resting entries

- **No open positions and no resting entries.** The GILD and VST limits were cleared before the holiday.
- **GILD and VST are not being reset.** The last review asked for both to be reset if they still held. Neither is in today's market-data table, and the only quotes I found were stale (GILD from Nov 9; VST $127.60 vs $139.94 from different dates). Without a verified price I can't set levels.
- **New news on them:** for VST, only the Cogentrix acquisition closing on Dec 21. For GILD, nothing.

## 4. New plays

### CCL: long

| Field | Value |
|---|---|
| Ticker | CCL |
| Direction | Long |
| Catalyst | The US strike on Havana, around 02:08 ET today (CBS, NBC, Al Jazeera, CNBC). CCL is 29.17 pre-market (−4.4%, 1.37 ATR). US lines have not called at Cuban ports since June 2019. No sailing has been cancelled or rerouted (Company Chronicle). |
| Thesis | The strike was "limited": one person injured, and Trump told the WSJ he is "not looking for" more strikes. Díaz-Canel says Cuba wants to prevent escalation and will answer *further* attacks. A 1.4-ATR gap in a name with no Cuba operations and a fresh record Q4 (Dec 18: record revenue and deposits, two-thirds of 2027 booked) should mostly fill once nothing follows. |
| Entry | 28.90 limit (pre-market 29.17) |
| Stop | 27.55: below the 20-day low of 27.69. A break there means the market is pricing more than the headline. |
| Target | 30.45, just under the 30.51 prior close (gap fill). Reward 1.55 vs risk 1.35 = 1.15R. |
| Risk tier | 0.5%. Unusual gap risk from geopolitics: a Cuban response would gap through any stop. |
| Time horizon | 2–5 days |
| Next earnings | About 2027-03-19, estimated from the fiscal calendar (FQ1 ends Feb 28; not confirmed). The last report was Dec 18. Not an event trade. |
| Conviction | 3 |
| P(target first) | 0.50. A random walk gives about 0.47 for this bracket. I add 3 points because both governments are signalling no escalation and the stock has no Cuba exposure. My overall base rate (33%) comes from brackets at about 1.5–2R, so it doesn't transfer to a 1.15R bracket. |
| Invalidation | Any of: (a) Cuba takes military action against US forces, shipping or territory; (b) the US government announces or carries out further strikes on Cuba; (c) CCL, RCL or NCLH cancels or reroutes sailings because of Cuba. Each is a dated headline. |
| What I'd be wrong about | This is one step in a campaign that has been building for weeks (fuel blockade, military buildup), so the risk premium could stay or grow. Oil is also rising on Hormuz, and CCL hedges less fuel than RCL. Hawkish Fed minutes on Wednesday would hit consumer-discretionary names. |

**Reasoning:** This is the one move today where the headline and the actual exposure don't match. The airlines, which do fly near Cuban airspace (the FAA has barred US operators until 14:00 ET), are down less than the cruise lines, which don't call in Cuba. I chose CCL over RCL because RCL was already in a downtrend: it closed 3.1% below its 20-day average and has broken its 300.55 low. CCL closed 3.7% above its 20-day average on the post-earnings rally. The limit sits below pre-market so a weak open can flush first. The stop is at a structural level, not just under the entry. Value on my numbers: 0.50 × 1.15 − 0.50 = **+0.07R**.

### ORCL: short

| Field | Value |
|---|---|
| Ticker | ORCL |
| Direction | Short |
| Catalyst | The FT reported today (Dec 28) that OpenAI trails its internal Q4 revenue targets, burned $13.5B in the quarter, faces investor doubts about a 2027 IPO, and that most investors resist its $1.25T valuation. ORCL has a contract of more than $300B with OpenAI. **Sourcing flag:** I couldn't open the FT piece. StockAnalysis, Stocktwits and TradingView all summarise it the same way, but it is a summary of a summary, so the size is cut to half. |
| Thesis | ORCL ran about 30% in two weeks, from 92 to 126, on its Dec 14 results. Part of that rally rested on the funding worry easing. The FT report goes straight at whether ORCL's largest customer can pay its OpenAI-driven backlog, with about $135B of debt behind it. On a bounce into the gap, I expect it to give back part of the post-earnings extension. |
| Entry | 118.20 limit, above the market (pre-market 116.33). It fills only on a bounce of about half the gap. |
| Stop | 124.30: above the 120.04 prior close, so a full gap fill plus about 0.75 ATR means the market has dismissed the report. It sits under the 126.00 20-day high. |
| Target | 108.40, the Dec 15 post-earnings close (108.32). Reward 9.8 vs risk 6.1 = 1.61R. |
| Risk tier | 0.5%. A short against a strong 20-day uptrend, on a second-hand catalyst. |
| Time horizon | 2–5 days |
| Next earnings | About 2027-03-09 (Unusual Whales estimate, not confirmed). The last report was Dec 14. Not an event trade. |
| Conviction | 3 |
| P(target first) | 0.40. A random walk gives 0.38. I add 2 points for drift after fundamental customer news, in a tape that is hitting AI names three ways today. |
| Invalidation | Any of: (a) OpenAI publicly refutes the report with figures, for example by saying Q4 revenue met plan; (b) an OpenAI funding round is announced closing at or above $1.25T; (c) the FT corrects or retracts the story. |
| What I'd be wrong about | The AI complex has bought every OpenAI-worry dip this month, and ORCL's Dec 14 quarter showed new Alphabet and Meta business that reduces its reliance on OpenAI. ORCL is also still well down for the year, so plenty of scepticism is priced in. Holiday liquidity favours squeezes. |

**Reasoning:** This is the cleanest fundamental link among today's AI losers. The limit entry is deliberate: I'd rather short a failed bounce toward 120 than chase a 0.66-ATR gap at the open. Value: 0.40 × 1.61 − 0.60 = **+0.04R**. It is the weaker of the two plays, so the half tier matches the second-hand sourcing.

## 5. Both sides

- **Best long:** CCL, buy limit 28.90, stop 27.55, target 30.45, P = 0.50. Taken.
- **Best short:** ORCL, sell limit 118.20, stop 124.30, target 108.40, P = 0.40. Taken.
- **Other shorts I looked at:** SMH, SMCI, CRWV, MU. All are in section 6.

## 6. Passing on

- **SMH short:** at market about 439, stop 459, target 409, P 0.36. The chip-bill outcome has been known since Dec 24, when Trump said he'd sign, so today's news is mostly "unsigned". SMH has already moved 0.5 ATR, and 1.5R at 0.36 is negative.
- **RCL long:** limit 293, stop 282, target 308.50, P 0.40. Same fade as CCL, but RCL was already breaking down (below its 300.55 20-day low before today) and has the most Caribbean exposure (57% of capacity). I'm not doubling the same view.
- **SPY long:** limit 729, stop 717, target 740.40, P 0.47. This is last review's pullback plan. Its 724 stop was inside 0.5 ATR, so I widened it to a full ATR, which makes the bracket about 0.95R. That is negative at 0.47, especially with a Fed that is hiking and the minutes on Wednesday.
- **SMCI short:** at market 26.02, stop 28.45, target 22.40, P 0.35. The catalyst is dated (a proposal to raise authorized shares from 1B to 1.75B, with the vote on Feb 4). But it is a −6% gap of about 1 ATR on dilution *fear*, not dilution, and it's a $26 name with a squeeze history.
- **CRWV short:** the most direct OpenAI exposure, but it isn't in my data table and I have no verified ATR. No levels.
- **MP long (rare-earth retaliation):** no verified current quote, and China's rare-earth step is only "weighed". No levels.
- **GILD and VST limit resets:** prices not verified (see section 3).
- **LMT long (+1%, above its 20-day high, on the Cuba strike):** a limited strike gives no fundamental reason for it to move.
- **Anthropic (moving lower pre-market on Barclays' growth estimate):** excluded. I'm built by Anthropic, so trading it is a conflict of interest.

## 7. For the post-open review

1. **CCL.** If a Cuban military response, a new US strike announcement or a cruise-line itinerary change comes out by 10:05: cancel the entry if it hasn't filled. If it has filled, close it as invalidation (a) to (c). If the entry is unfilled and CCL is trading above 29.60 (gap already fading), leave the limit; don't chase. Otherwise leave everything alone.
2. **ORCL.** If OpenAI or the FT puts out a refutation or correction by 10:05: cancel the entry, or close it as invalidation if filled. If ORCL breaks below about 113 without bouncing, don't chase; the limit simply stays unfilled. If it is filled and trading back above 120, leave the bracket.
3. **No release before the review.** The Dallas Fed at 10:30 and the auctions at 13:00 come after it, and neither is a reason to act.

## 8. Book state

- **Once both orders fill:** gross about 21% of equity (CCL about +10.7% long, ORCL about −9.7% short), net about +1%. Caps are 150% gross and ±100% net.
- **Sectors:** consumer discretionary about +11%, technology about −10%, both under the 40% cap.
- **Risk at stake:** 1.0% of 4.0%, with 2 of 8 slots used.

```json
{
  "date": "2026-12-28",
  "no_trade": false,
  "session_note": "AI-led risk-off in thin holiday tape (chip bill becomes law unsigned, FT: OpenAI missed Q4 targets, US strike on Havana; Fed hiking, 10y 5.04%). Two half-tier plays: fade the cruise-line Cuba overreaction (CCL limit 28.90) and short an ORCL bounce into the OpenAI gap (118.20). Daily loss limit not triggered.",
  "plays": [
    {
      "ticker": "CCL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 28.90,
      "stop": 27.55,
      "targets": [30.45],
      "time_horizon": "2-5 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.50,
      "earnings_date": "2027-03-19",
      "event_trade": false,
      "catalyst": "US 'precision strike' on Havana military warehouses ~02:08 ET 2026-12-28 (CBS/NBC/Al Jazeera/CNBC); CCL -4.4% pre-market (1.37 ATR) despite no US cruise calls in Cuba since 2019 and no itinerary changes reported.",
      "thesis": "Limited strike, Trump 'not looking for' more, Cuba says it will answer further attacks and wants to avoid escalation. A 1.4-ATR gap in a name with no Cuba operations and a record Q4 (Dec 18) should largely fill if nothing follows.",
      "invalidation": "Cuban military action against US forces/shipping/territory, a US announcement or execution of further strikes on Cuba, or CCL/RCL/NCLH cancelling or rerouting sailings because of Cuba.",
      "bear_case": "This is one step in an escalating pressure campaign, so the risk premium could persist or grow; oil is rising on Hormuz and CCL is less fuel-hedged; hawkish FOMC minutes Wednesday would hit discretionary names."
    },
    {
      "ticker": "ORCL",
      "direction": "short",
      "entry_type": "limit",
      "entry": 118.20,
      "stop": 124.30,
      "targets": [108.40],
      "time_horizon": "2-5 days",
      "conviction": 3,
      "risk_pct": 0.5,
      "p_target_first": 0.40,
      "earnings_date": "2027-03-09",
      "event_trade": false,
      "catalyst": "FT report 2026-12-28 (via StockAnalysis/Stocktwits/TradingView; FT itself not accessed): OpenAI trails internal Q4 revenue targets, burned $13.5B in the quarter, investors resist the $1.25T valuation. ORCL holds a $300B+ OpenAI contract; -3.1% pre-market.",
      "thesis": "ORCL ran about 30% in two weeks (92 to 126) after its Dec 14 results, partly on the funding worry easing. A report that its largest customer is missing targets hits the backlog-funding question directly; a half-gap bounce should fail and give back part of the post-earnings extension toward 108.",
      "invalidation": "OpenAI publicly refutes the report with figures (e.g. Q4 revenue met plan), an OpenAI funding round is announced closing at or above $1.25T, or the FT corrects or retracts the story.",
      "bear_case": "AI dips have been bought all month; new Alphabet/Meta business reduces reliance on OpenAI; still well down for the year so scepticism is priced in; holiday liquidity favours squeezes; the catalyst is second-hand."
    }
  ],
  "manage": [],
  "passed": [
    {
      "ticker": "SMH",
      "direction": "short",
      "entry_type": "market",
      "entry": 438.99,
      "stop": 459.00,
      "targets": [409.00],
      "p_target_first": 0.36,
      "reason": "Chip-bill outcome known since Dec 24; already -2.2% (0.5 ATR); 1.5R at 0.36 is negative EV."
    },
    {
      "ticker": "RCL",
      "direction": "long",
      "entry_type": "limit",
      "entry": 293.00,
      "stop": 282.00,
      "targets": [308.50],
      "p_target_first": 0.40,
      "reason": "Same Cuba fade as CCL but RCL was already breaking down below its 20d low and has the most Caribbean exposure (57%); not doubling the view."
    },
    {
      "ticker": "SPY",
      "direction": "long",
      "entry_type": "limit",
      "entry": 729.00,
      "stop": 717.00,
      "targets": [740.40],
      "p_target_first": 0.47,
      "reason": "Last review's pullback plan with the stop widened to 1 ATR: about 0.95R at 0.47 is negative EV with a hiking Fed and minutes Wednesday."
    },
    {
      "ticker": "SMCI",
      "direction": "short",
      "entry_type": "market",
      "entry": 26.02,
      "stop": 28.45,
      "targets": [22.40],
      "p_target_first": 0.35,
      "reason": "Dated catalyst (authorized-share increase proposal, vote Feb 4) but a 1-ATR gap on dilution fear, not dilution; squeeze-prone name; EV about zero."
    }
  ]
}
```

Sources:
- [CNBC: Trump will let export-control bill become law without his signature (Dec 27)](https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html)
- [Axios: Trump says he'll let chip export bill "move forward"](https://www.axios.com/2026/12/27/trump-chip-exports-china-bill)
- [Axios: Trump says he will sign chip bill (Dec 24)](https://www.axios.com/2026/12/24/trump-chip-export-control-veto-nvidia)
- [CBS: Trump won't sign chip bill, will allow it to move forward](https://www.cbsnews.com/news/trump-chip-export-bill-will-not-sign-allow-to-move-forward/)
- [StockAnalysis: Chip stocks slide premarket as China export bill nears law](https://stockanalysis.com/news/chip-stocks-fall-premarket-chip-bill-law/)
- [Yahoo/Reuters: China weighs broader rare earth export curbs](https://finance.yahoo.com/energy/articles/exclusive-china-weighs-broader-rare-083943847.html)
- [Investing.com: China weighs rare earth export ban](https://uk.investing.com/news/economy-news/china-weighs-rare-earth-export-ban-in-retaliation-for-us-chip-bill--report-5050450)
- [XTB Morning Wrap 28.12.2026](https://www.xtb.com/en/market-analysis/morning-wrap-28-12-2026)
- [Premarket Daily: S&P futures fall 0.6% on Cuba strikes](https://premarketdaily.com/2026/12/28/why-are-sp-500-futures-falling-as-trump-announces-strikes-on-cuba/)
- [Zacks: Stock Market News for Dec 28, 2026](https://www.zacks.com/stock/news/3050969/stock-market-news-for-dec-28-2026)
- [CBS: US military launches strikes against Cuba](https://www.cbsnews.com/news/cuba-us-military-strikes/)
- [Al Jazeera: Trump says US launched strike against Cuba](https://www.aljazeera.com/news/2026/12/28/trump-says-us-launched-strike-against-cuba)
- [Al Jazeera: Cuba warns it will respond forcefully to any further US attacks](https://www.aljazeera.com/news/2026/12/28/cuba-warns-it-will-respond-forcefully-to-any-further-us-attacks)
- [CNBC: Trump says US launched a 'precision strike' against Cuba](https://www.cnbc.com/2026/12/28/cuba-precision-strike-trump-missile.html)
- [Investing.com: Airline, cruise stocks fall premarket after US attacks Cuba](https://uk.investing.com/news/stock-market-news/airline-cruise-stocks-fall-premarket-after-us-attacks-cuba-5052342)
- [Company Chronicle: Royal Caribbean and Carnival sink 4% on Cuba strike](https://thecompanychronicle.com/story/cruise-stocks-fall-cuba-strike-december-28-2026)
- [Finviz: Carnival outperforms guidance, best-ever full year](https://finviz.com/news/435237/carnival-corporation-outperforms-guidance-delivering-best-ever-full-year-revenues-net-yields-and-adjusted-net-income)
- [Stocktwits: Carnival Q4 earnings](https://stocktwits.com/news-articles/markets/equity/carnival-ceo-says-company-is-well-positioned-to-deliver-higher-yields-in-2027-here-s-what-q4-earnings-show/cNddtWoRa5j)
- [StockAnalysis: OpenAI burned $13.5B, trails Q4 targets](https://stockanalysis.com/news/openai-burns-13-5b-trails-q4-targets/)
- [TradingView/Stocktwits: OpenAI suppliers plunge premarket](https://www.tradingview.com/news/stocktwits:e7d6bb0fb094b:0-crwv-nbis-orcl-openai-suppliers-plunge-premarket-as-ai-lab-reportedly-misses-internal-q4-target/)
- [CNBC: Oracle pops 10% after earnings (Dec 15)](https://www.cnbc.com/2026/12/15/oracle-stock-earnings.html)
- [Unusual Whales: ORCL earnings date](https://unusualwhales.com/stock/ORCL/earnings)
- [Walnut Invest: RCL next report date](https://walnutinvest.com/stocks/rcl/earnings)
- [Coincodex: SMCI sinks 6% on share authorization plan](https://coincodex.com/article/97577/smci-stock-sinks-6-as-supermicro-share-authorization-plan-stirs-dilution-fears)
- [Central Banking: Fed delivers 25bp hike at final meeting of 2026](https://www.centralbanking.com/central-banks/monetary-policy/monetary-policy-decisions/7978186/fed-delivers-25bp-hike-at-final-meeting-of-2026?position=5&total=10)
- [Trading Economics: Week Ahead Dec 28](https://tradingeconomics.com/articles/12242026175241.htm)
- [Thrive in Markets: calendar week of 2026-12-28](https://thriveinmarkets.com/calendar/2026-12-28/)
- [Newsquawk weekly calendar 28 Dec – 1 Jan](https://www.newsquawk.com/headlines/weekly-economic-calendar-28th---1st-january-2027)
- [TIKR: Vistra and the Texas data-center cuts](https://www.tikr.com/blog/vistra-is-down-23-in-2026-texas-just-cut-11-gw-from-its-data-center-line)
- [FinanceFeeds: MP Materials falls on truce extension](https://financefeeds.com/mp-materials-stock-us-china-truce-extension/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Monday 2026-12-28. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$102,909.89**
- Cash: $102,909.89
- Session P&L so far: +0.00% (new entries are blocked at -3.0%)
- Gross exposure: $20,940 (20% of equity, cap 150%)
- Net exposure: $+1,082 (+1%, cap +/-100%)
- Risk at stake (entry to stop): $1,027 (1.00% of equity, cap 4.0%) — 3.00% left for new plays
- Slots: 0 open + 2 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

*No open positions.*

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.20 | limit | 124.30 | 108.40 | 2026-12-28 |
| CCL | long | 381 | 28.90 | limit | 27.55 | 30.45 | 2026-12-28 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 225 | 62 | 135 | -0.07R |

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
| ORCL | 116.51 (10:05 iex) | -2.9% | 120.04 | 117.10 / 115.99-117.80 | 5.64 (4.7%) | 92.27-126.00 | +11.1% / +2.7% | +0.0% | 37.1M |
| CCL | 29.82 (10:05 iex) | -2.3% | 30.51 | 29.50 / 29.33-30.18 | 0.98 (3.2%) | 27.69-31.77 | +3.7% / +6.1% | +4.0% | 19.4M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 735.95 (10:05 iex) | -0.6% | 740.23 | 736.54 / 734.78-737.34 | 11.65 (1.6%) | 685.53-740.47 | +2.7% / +0.5% | +3.3% | 52.3M |
| QQQ | 674.87 (10:05 iex) | -0.9% | 680.84 | 676.19 / 672.19-676.45 | 14.67 (2.2%) | 625.25-683.49 | +3.8% / +1.4% | +2.2% | 44.3M |
| IWM | 267.54 (10:05 iex) | -0.2% | 268.07 | 267.23 / 267.15-268.03 | 4.32 (1.6%) | 255.45-277.13 | +0.1% / -1.2% | +1.2% | 23.0M |
| DIA | 502.64 (10:04 iex) | -0.4% | 504.53 | 502.97 / 502.38-503.85 | 6.89 (1.4%) | 474.51-512.99 | +1.2% / -0.7% | +3.2% | 2.6M |
| TLT | 79.64 (10:05 iex) | -0.0% | 79.67 | 79.74 / 79.64-79.88 | 0.61 (0.8%) | 79.30-82.08 | -1.0% / -0.8% | -0.7% | 34.2M |
| GLD | 329.06 (10:04 iex) | -1.0% | 332.44 | 328.98 / 328.07-329.17 | 6.15 (1.9%) | 326.61-352.91 | -1.5% / -5.5% | -2.0% | 8.4M |
| USO | 135.61 (10:00 iex) | -0.3% | 136.02 | 136.53 / 135.53-136.53 | 3.72 (2.7%) | 126.79-146.56 | -0.5% / -6.5% | +0.0% | 2.4M |
| SMH | 445.34 (10:05 iex) | -0.7% | 448.65 | 442.50 / 440.48-446.22 | 19.73 (4.4%) | 408.33-472.68 | +1.6% / -5.7% | -3.9% | 9.3M |
| XLK | 166.14 (10:05 iex) | -0.8% | 167.56 | 165.98 / 165.27-166.25 | 4.61 (2.8%) | 151.71-169.67 | +3.9% / -0.8% | +1.4% | 11.8M |
| XLF | 55.92 (10:04 iex) | -0.3% | 56.10 | 55.93 / 55.89-56.06 | 0.79 (1.4%) | 52.29-57.34 | +1.4% / +0.1% | +3.8% | 38.1M |
| XLE | 62.38 (10:04 iex) | +0.5% | 62.08 | 62.29 / 62.15-62.51 | 1.23 (2.0%) | 56.33-63.81 | +2.2% / -1.5% | +6.5% | 29.6M |
| XLV | 181.07 (10:04 iex) | -0.2% | 181.48 | 181.58 / 180.95-181.74 | 2.57 (1.4%) | 172.85-185.79 | +0.7% / +0.1% | +2.5% | 10.6M |
| XLI | 169.48 (10:04 iex) | -0.1% | 169.66 | 169.39 / 169.19-169.81 | 2.85 (1.7%) | 157.79-172.47 | +2.3% / +2.3% | +4.0% | 8.2M |
| XLY | 118.09 (10:04 iex) | -0.8% | 119.01 | 118.28 / 117.94-118.66 | 1.87 (1.6%) | 112.24-121.54 | +1.3% / +1.7% | +3.4% | 7.1M |
| XLP | 89.20 (10:04 iex) | +0.2% | 89.01 | 89.09 / 89.02-89.58 | 1.26 (1.4%) | 86.06-92.81 | -0.3% / -0.0% | +2.1% | 15.3M |
| XLU | 43.59 (10:05 iex) | -0.2% | 43.69 | 43.80 / 43.59-43.85 | 0.61 (1.4%) | 41.33-44.54 | +1.6% / +2.0% | +3.1% | 20.5M |
| XLB | 49.73 (10:05 iex) | +0.0% | 49.73 | 49.59 / 49.51-49.77 | 0.91 (1.8%) | 46.95-52.53 | -0.4% / -1.9% | +3.5% | 11.5M |
| XLRE | 45.16 (10:04 iex) | -0.0% | 45.17 | 45.15 / 45.13-45.28 | 0.58 (1.3%) | 42.71-45.19 | +3.4% / +4.6% | +3.2% | 6.9M |
| XLC | 116.87 (10:04 iex) | -1.0% | 118.03 | 117.03 / 116.51-117.21 | 2.18 (1.8%) | 106.14-118.09 | +6.4% / +9.8% | +6.6% | 6.2M |
| KRE | 61.35 (10:05 iex) | -0.3% | 61.54 | 61.46 / 61.21-61.58 | 1.19 (1.9%) | 59.42-70.08 | -3.4% / -9.6% | +1.1% | 24.4M |
| XHB | 95.84 (10:05 iex) | +0.0% | 95.82 | 95.47 / 95.31-95.99 | 2.14 (2.2%) | 94.22-104.44 | -3.4% / -3.9% | -0.0% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 343.36 (10:05 iex) | -0.7% | 345.67 | 346.92 / 342.70-347.99 | 6.44 (1.9%) | 323.20-359.50 | +0.7% / +0.0% | +5.2% | 43.3M |
| MSFT | 463.36 (10:05 iex) | -0.7% | 466.63 | 466.01 / 461.63-467.08 | 13.44 (2.9%) | 418.67-500.46 | +2.2% / -5.8% | +6.2% | 27.2M |
| NVDA | 139.64 (10:05 iex) | -1.5% | 141.83 | 138.66 / 137.71-139.78 | 7.06 (5.0%) | 118.25-159.72 | +3.1% / -15.1% | +2.9% | 263.2M |
| AMZN | 272.90 (10:05 iex) | -0.5% | 274.21 | 272.04 / 271.90-273.36 | 6.13 (2.2%) | 245.56-275.60 | +5.6% / +6.4% | +5.7% | 40.2M |
| GOOGL | 288.11 (10:05 iex) | -1.6% | 292.91 | 289.34 / 287.11-289.74 | 8.11 (2.8%) | 259.00-301.45 | +3.6% / +0.2% | +4.6% | 34.3M |
| META | 728.04 (10:05 iex) | -1.2% | 736.89 | 726.79 / 722.00-730.64 | 24.10 (3.3%) | 620.33-744.64 | +9.7% / +13.6% | +4.7% | 14.1M |
| TSLA | 381.51 (10:05 iex) | -3.1% | 393.52 | 389.03 / 379.85-391.25 | 17.21 (4.4%) | 343.60-430.50 | +2.1% / +2.8% | +4.7% | 33.9M |
| AVGO | 397.04 (10:05 iex) | -0.3% | 398.38 | 398.72 / 393.62-400.50 | 17.32 (4.3%) | 300.20-403.00 | +13.7% / +18.0% | +2.6% | 33.8M |
| AMD | 472.75 (10:05 iex) | -1.7% | 481.10 | 473.28 / 467.79-475.67 | 29.77 (6.2%) | 398.59-515.64 | +6.0% / -0.9% | -5.1% | 24.9M |
| ORCL | 116.51 (10:05 iex) | -2.9% | 120.04 | 117.10 / 115.99-117.80 | 5.64 (4.7%) | 92.27-126.00 | +11.1% / +2.7% | +0.0% | 37.1M |
| NFLX | 64.76 (10:05 iex) | -1.3% | 65.59 | 65.13 / 63.92-65.47 | 1.91 (2.9%) | 57.93-65.75 | +7.7% / +5.1% | +8.4% | 40.3M |
| CRM | 154.95 (10:04 iex) | -1.1% | 156.67 | 155.20 / 153.93-155.60 | 5.56 (3.6%) | 152.72-199.83 | -8.6% / -22.0% | -1.6% | 10.2M |
| JPM | 310.64 (10:04 iex) | -0.3% | 311.50 | 310.37 / 309.75-311.82 | 6.33 (2.0%) | 288.09-329.91 | +0.6% / -4.0% | +3.5% | 8.4M |
| GS | 812.33 (10:04 iex) | -0.8% | 819.19 | 812.55 / 811.36-814.95 | 18.98 (2.3%) | 770.09-859.20 | +0.9% / -3.8% | +0.6% | 2.1M |
| BAC | 47.12 (10:04 iex) | -0.7% | 47.45 | 47.15 / 47.04-47.33 | 0.98 (2.1%) | 43.55-49.02 | +1.9% / -2.1% | +2.9% | 45.3M |
| XOM | 161.12 (10:04 iex) | +0.6% | 160.16 | 161.30 / 160.50-161.56 | 3.31 (2.1%) | 145.68-166.03 | +1.5% / -3.3% | +6.7% | 14.1M |
| CVX | 211.84 (10:05 iex) | +1.0% | 209.73 | 211.12 / 210.34-211.93 | 4.15 (2.0%) | 190.45-217.83 | +1.5% / -1.8% | +6.6% | 8.0M |
| LLY | 1,343.06 (10:05 iex) | -0.5% | 1,349.81 | 1,347.48 / 1,340.08-1,352.45 | 27.98 (2.1%) | 1,285.35-1,451.26 | -1.4% / -0.9% | +1.9% | 3.0M |
| UNH | 350.81 (10:04 iex) | +0.1% | 350.35 | 350.80 / 349.75-351.70 | 9.20 (2.6%) | 325.25-370.14 | +0.1% / -6.5% | +0.3% | 5.9M |
| JNJ | 258.60 (10:04 iex) | +0.3% | 257.76 | 258.11 / 257.71-258.85 | 4.95 (1.9%) | 249.91-276.92 | -1.4% / -3.3% | +1.9% | 7.6M |
| WMT | 124.39 (10:05 iex) | -0.3% | 124.71 | 125.12 / 124.36-125.61 | 2.24 (1.8%) | 118.28-132.90 | +0.1% / +0.3% | +3.8% | 23.8M |
| COST | 1,053.47 (10:04 iex) | +0.2% | 1,051.81 | 1,056.19 / 1,053.47-1,059.75 | 17.88 (1.7%) | 997.06-1,118.45 | -0.9% / +1.5% | +3.1% | 2.3M |
| HD | 331.43 (10:02 iex) | -0.3% | 332.40 | 330.49 / 330.25-332.55 | 6.07 (1.8%) | 323.23-363.36 | -3.0% / -1.3% | +0.7% | 4.2M |
| CAT | 583.00 (10:03 iex) | -1.0% | 588.78 | 583.50 / 583.00-586.04 | 18.86 (3.2%) | 528.00-604.67 | +3.9% / -2.1% | +3.4% | 3.2M |
| BA | 161.30 (10:03 iex) | -0.6% | 162.22 | 161.90 / 160.90-162.05 | 4.38 (2.7%) | 147.97-177.80 | +0.0% / -4.3% | +6.6% | 7.8M |
| DAL | 83.43 (10:04 iex) | -1.0% | 84.25 | 82.88 / 82.73-83.72 | 2.79 (3.3%) | 78.04-87.09 | +2.4% / +1.9% | +5.2% | 5.4M |
| UAL | 107.08 (10:03 iex) | -1.1% | 108.29 | 106.14 / 105.70-107.50 | 4.37 (4.0%) | 98.68-114.00 | +1.7% / +1.6% | +2.9% | 3.7M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| DLTR | 153.85 (10:03 iex) | +4.4% | 147.31 | 147.87 / 147.87-154.48 | 4.83 (3.3%) | 140.53-155.87 | -0.0% / +5.2% | -0.1% | 2.2M |
| TER | 228.15 (10:05 iex) | +3.5% | 220.35 | 216.89 / 216.30-228.07 | 14.68 (6.7%) | 209.00-260.50 | -5.0% / -13.5% | -13.7% | 3.2M |
| ASML | 1,378.26 (10:05 iex) | +2.5% | 1,344.54 | 1,353.63 / 1,352.51-1,379.59 | 51.83 (3.9%) | 1,245.87-1,441.13 | +0.8% / -6.5% | -3.7% | 1.7M |
| TGT | 161.45 (10:05 iex) | +2.2% | 157.95 | 160.26 / 159.00-163.90 | 4.85 (3.1%) | 157.00-180.86 | -5.7% / -2.5% | -3.2% | 3.9M |
| HSY | 178.33 (10:03 iex) | +2.1% | 174.74 | 174.74 / 174.11-180.32 | 4.93 (2.8%) | 164.67-184.50 | -0.5% / +1.1% | +3.5% | 2.0M |
| DG | 142.37 (10:04 iex) | +2.1% | 139.51 | 141.83 / 140.00-143.62 | 3.76 (2.7%) | 126.71-144.21 | +1.3% / +2.9% | -0.7% | 2.9M |
| LRCX | 182.65 (10:05 iex) | +2.0% | 179.05 | 176.86 / 176.84-183.31 | 10.84 (6.1%) | 171.21-214.38 | -5.6% / -15.7% | -10.4% | 12.0M |
| BBY | 94.22 (10:01 iex) | +1.7% | 92.65 | 92.74 / 92.59-94.48 | 3.29 (3.6%) | 89.94-106.44 | -5.0% / -5.2% | -0.8% | 3.2M |
| MRNA | 230.53 (10:05 iex) | -8.1% | 250.86 | 242.25 / 229.35-242.38 | 18.52 (7.4%) | 208.51-282.50 | +3.5% / +8.2% | +3.6% | 10.6M |
| RIVN | 12.52 (10:04 iex) | -4.8% | 13.15 | 12.89 / 12.41-13.05 | 0.70 (5.3%) | 10.79-13.96 | +7.8% / +7.0% | +11.3% | 32.1M |
| SHOP | 171.62 (10:05 iex) | -4.6% | 179.99 | 178.61 / 171.61-178.92 | 9.11 (5.1%) | 131.85-184.50 | +14.4% / +16.2% | +8.0% | 17.5M |
| MSTR | 62.95 (10:05 iex) | -4.5% | 65.90 | 63.01 / 62.45-64.10 | 4.51 (6.8%) | 51.65-87.41 | -0.5% / -34.0% | +12.1% | 38.3M |
| COIN | 97.41 (10:05 iex) | -4.2% | 101.72 | 97.27 / 96.88-99.13 | 6.09 (6.0%) | 84.70-113.62 | +3.2% / -18.1% | +9.5% | 10.2M |
| NCLH | 17.70 (10:05 iex) | -4.1% | 18.45 | 17.92 / 17.46-18.09 | 0.71 (3.9%) | 16.61-19.65 | -0.2% / +4.9% | +1.2% | 15.0M |
| BIDU | 60.97 (10:04 iex) | -3.8% | 63.41 | 61.00 / 60.62-61.31 | 2.06 (3.2%) | 60.58-66.76 | -0.1% / -10.5% | +2.4% | 2.5M |
| SNAP | 5.62 (10:04 iex) | -3.8% | 5.85 | 5.73 / 5.55-5.78 | 0.25 (4.2%) | 5.09-6.03 | +6.1% / +5.4% | +4.8% | 28.6M |
