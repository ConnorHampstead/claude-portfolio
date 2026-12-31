## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Thursday 2026-12-31. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,391.00**
- Cash: $112,849.39
- Session P&L so far: +0.07% (new entries are blocked at -3.0%)
- Gross exposure: $20,469 (20% of equity, cap 150%)
- Net exposure: $+1,553 (+2%, cap +/-100%)
- Risk at stake (entry to stop): $1,016 (0.98% of equity, cap 4.0%) — 3.02% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.33 | 112.60 | +481 (+4.8%) | -9% | 124.30 | 108.40 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **ORCL**, opened 2026-12-29 (session 3 of at most 10), submitted with stop 124.3 and target 108.4, P 40%. Thesis: ORCL ran about 30% in two weeks (92 to 126) after its Dec 14 results, partly on the funding worry easing. A report that its largest customer is missing targets hits the backlog-funding question directly; a half-gap bounce should fail and give back part of the post-earnings extension toward 108. Invalidation: OpenAI publicly refutes the report with figures (e.g. Q4 revenue met plan), an OpenAI funding round is announced closing at or above $1.25T, or the FT corrects or retracts the story.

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

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| ORCL | 112.62 (08:59 iex) | -0.7% | 113.42 | 5.72 (5.0%) | 92.27-126.00 | +4.0% / -2.2% | -3.9% | 36.3M |
| CCL | 29.65 (08:49 sip) | -1.9% | 30.23 | 0.95 (3.2%) | 28.02-31.77 | +2.1% / +4.3% | -1.0% | 19.2M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 727.80 (09:01 iex) | -0.2% | 729.61 | 11.01 (1.5%) | 685.53-740.47 | +1.2% / -0.7% | +0.1% | 51.2M |
| QQQ | 666.82 (08:49 sip) | -0.4% | 669.63 | 14.10 (2.1%) | 625.25-683.49 | +1.7% / +0.1% | +0.1% | 41.7M |
| IWM | 261.55 (09:02 iex) | -0.3% | 262.45 | 4.04 (1.5%) | 255.45-277.13 | -1.6% / -3.2% | -1.2% | 22.3M |
| DIA | 496.90 (08:49 sip) | -0.4% | 498.80 | 6.32 (1.3%) | 474.51-512.99 | +0.2% / -1.6% | +0.3% | 2.6M |
| TLT | 78.48 (09:03 iex) | -0.9% | 79.17 | 0.53 (0.7%) | 79.14-82.08 | -1.4% / -1.4% | -0.9% | 31.1M |
| GLD | 326.65 (08:49 sip) | +1.4% | 322.23 | 5.69 (1.8%) | 321.58-352.91 | -4.3% / -7.5% | -2.3% | 8.1M |
| USO | 135.80 (08:49 sip) | +4.2% | 130.31 | 3.80 (2.9%) | 126.79-146.56 | -4.0% / -9.5% | -8.6% | 2.3M |
| SMH | 434.93 (08:53 iex) | -0.5% | 437.14 | 18.52 (4.2%) | 408.18-472.50 | -0.7% / -6.9% | -1.5% | 8.7M |
| XLK | 164.55 (08:49 sip) | -0.4% | 165.25 | 4.34 (2.6%) | 151.71-169.67 | +2.0% / -1.4% | +0.3% | 11.2M |
| XLF | 55.30 (08:49 sip) | -0.2% | 55.43 | 0.70 (1.3%) | 52.29-57.34 | +0.5% / -1.2% | +0.3% | 36.3M |
| XLE | 63.66 (08:49 sip) | +1.6% | 62.67 | 1.17 (1.9%) | 56.33-63.81 | +2.9% / -0.2% | +2.0% | 29.1M |
| XLV | 180.24 (08:49 sip) | -0.3% | 180.70 | 2.45 (1.4%) | 172.85-185.79 | +0.3% / -0.5% | +1.2% | 9.9M |
| XLI | 167.28 (08:05 sip) | -0.4% | 167.89 | 2.48 (1.5%) | 157.79-172.47 | +1.0% / +1.1% | +0.9% | 7.6M |
| XLY | 117.24 (08:35 sip) | -0.4% | 117.68 | 1.69 (1.4%) | 112.24-121.54 | +0.5% / +0.4% | -0.3% | 6.4M |
| XLP | 88.20 (08:49 sip) | +0.1% | 88.10 | 1.18 (1.3%) | 86.06-92.81 | -1.0% / -1.2% | +0.2% | 13.7M |
| XLU | 42.97 (08:40 sip) | -0.1% | 43.00 | 0.59 (1.4%) | 41.33-44.54 | -0.0% / +0.1% | -0.2% | 19.7M |
| XLB | 49.38 (07:25 sip) | +0.5% | 49.13 | 0.79 (1.6%) | 46.95-52.53 | -1.1% / -3.0% | +0.5% | 10.9M |
| XLRE | 44.23 (08:49 sip) | -0.1% | 44.29 | 0.55 (1.2%) | 42.71-45.29 | +0.9% / +2.1% | +0.1% | 6.4M |
| XLC | 113.75 (08:25 sip) | -0.7% | 114.50 | 2.01 (1.8%) | 106.66-118.09 | +2.2% / +6.2% | -1.5% | 6.2M |
| KRE | 59.93 (08:49 sip) | -0.3% | 60.10 | 1.01 (1.7%) | 59.42-68.84 | -3.8% / -11.1% | -0.8% | 24.1M |
| XHB | 93.00 (08:45 sip) | -0.6% | 93.52 | 1.89 (2.0%) | 93.38-104.44 | -4.6% / -6.2% | -1.4% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 339.45 (08:50 iex) | -0.2% | 339.98 | 6.07 (1.8%) | 323.20-354.70 | -0.5% / -1.6% | -0.5% | 40.7M |
| MSFT | 460.12 (08:49 sip) | -0.4% | 462.17 | 11.16 (2.4%) | 418.67-478.22 | +2.0% / -5.9% | +0.7% | 24.7M |
| NVDA | 135.20 (08:49 sip) | -1.1% | 136.67 | 6.45 (4.7%) | 118.25-153.43 | +0.8% / -15.9% | +1.3% | 249.9M |
| AMZN | 270.87 (08:49 sip) | -0.4% | 271.84 | 5.71 (2.1%) | 245.56-275.60 | +3.8% / +5.1% | -0.4% | 36.9M |
| GOOGL | 279.75 (08:49 sip) | -0.8% | 282.05 | 7.93 (2.8%) | 259.00-299.70 | -0.0% / -2.4% | -2.7% | 30.6M |
| META | 700.68 (08:49 sip) | -0.6% | 705.19 | 22.11 (3.1%) | 621.97-744.64 | +3.1% / +8.7% | -3.7% | 13.2M |
| TSLA | 386.00 (08:49 sip) | -0.4% | 387.54 | 13.13 (3.4%) | 343.60-430.50 | +1.6% / +0.8% | -1.2% | 31.3M |
| AVGO | 390.25 (08:49 sip) | -0.9% | 393.69 | 16.84 (4.3%) | 300.20-405.65 | +9.0% / +15.3% | +1.2% | 32.1M |
| AMD | 468.47 (08:49 sip) | -1.0% | 473.05 | 27.73 (5.9%) | 402.69-515.64 | +2.9% / -1.8% | -0.5% | 22.7M |
| ORCL | 112.62 (08:59 iex) | -0.7% | 113.42 | 5.72 (5.0%) | 92.27-126.00 | +4.0% / -2.2% | -3.9% | 36.3M |
| NFLX | 62.06 (08:49 sip) | -0.4% | 62.28 | 1.85 (3.0%) | 57.93-65.75 | +1.7% / +0.6% | -1.5% | 39.6M |
| CRM | 153.03 (08:49 sip) | +0.1% | 152.95 | 4.76 (3.1%) | 152.72-196.02 | -7.5% / -21.8% | -1.1% | 10.2M |
| JPM | 306.52 (08:49 sip) | -0.6% | 308.22 | 5.35 (1.7%) | 288.09-329.91 | +0.1% / -4.5% | +0.2% | 8.2M |
| GS | 795.09 (08:49 sip) | -1.0% | 803.22 | 17.06 (2.1%) | 770.09-859.20 | -0.8% / -5.3% | -1.0% | 1.9M |
| BAC | 46.36 (08:49 sip) | -0.7% | 46.70 | 0.88 (1.9%) | 43.55-49.02 | +0.7% / -3.2% | +0.4% | 42.4M |
| XOM | 164.57 (08:49 sip) | +1.7% | 161.81 | 3.17 (2.0%) | 145.68-165.60 | +2.5% / -1.8% | +2.0% | 13.2M |
| CVX | 216.48 (08:49 sip) | +1.6% | 213.12 | 4.16 (2.0%) | 190.45-217.83 | +3.0% / +0.0% | +2.3% | 7.5M |
| LLY | 1,337.94 (08:52 iex) | -0.1% | 1,339.25 | 25.74 (1.9%) | 1,285.35-1,451.26 | -1.8% / -2.1% | +1.3% | 2.6M |
| UNH | 349.04 (08:49 sip) | -0.1% | 349.50 | 8.30 (2.4%) | 325.25-370.14 | -0.2% / -6.0% | +1.6% | 5.6M |
| JNJ | 257.00 (08:45 sip) | -0.4% | 257.93 | 4.52 (1.8%) | 249.91-271.12 | -0.7% / -3.3% | +1.4% | 6.8M |
| WMT | 123.20 (08:45 sip) | -0.1% | 123.30 | 2.02 (1.6%) | 118.28-128.49 | -0.3% / -1.1% | +0.3% | 21.8M |
| COST | 1,051.01 (08:00 sip) | -0.3% | 1,053.83 | 16.06 (1.5%) | 997.06-1,118.45 | -0.3% / +1.1% | +0.6% | 2.1M |
| HD | 321.83 (08:40 sip) | -0.8% | 324.49 | 5.67 (1.7%) | 323.23-363.36 | -4.2% / -4.1% | -1.8% | 3.8M |
| CAT | 572.00 (08:45 sip) | -0.4% | 574.12 | 16.37 (2.9%) | 528.00-604.67 | +1.1% / -3.1% | -0.0% | 2.8M |
| BA | 159.76 (08:49 sip) | -0.5% | 160.59 | 3.65 (2.3%) | 147.97-177.80 | -0.1% / -4.3% | -0.3% | 7.7M |
| DAL | 82.62 (08:49 sip) | -2.2% | 84.47 | 2.40 (2.8%) | 78.04-87.09 | +2.7% / +1.6% | +2.6% | 5.4M |
| UAL | 106.91 (08:49 sip) | -2.8% | 109.94 | 3.85 (3.5%) | 98.68-114.00 | +3.0% / +2.5% | +4.7% | 3.5M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| FCX | 55.20 (08:51 iex) | +10.3% | 50.03 | 1.60 (3.2%) | 47.10-54.75 | -2.5% / -10.2% | -1.5% | 12.1M |
| MSTR | 66.42 (08:49 sip) | +6.4% | 62.42 | 4.23 (6.8%) | 51.65-86.36 | -1.4% / -34.4% | +1.5% | 37.6M |
| EOG | 156.23 (04:05 sip) | +4.5% | 149.46 | 3.39 (2.3%) | 133.80-156.45 | +2.7% / -0.8% | +2.1% | 3.4M |
| COIN | 96.96 (08:49 sip) | +3.9% | 93.30 | 5.23 (5.6%) | 84.70-111.72 | -3.8% / -21.8% | -3.9% | 9.9M |
| AA | 35.37 (08:49 sip) | +2.8% | 34.40 | 1.11 (3.2%) | 33.27-38.12 | -3.8% / -7.9% | -4.7% | 4.3M |
| NUE | 284.63 (08:35 sip) | +2.5% | 277.57 | 7.84 (2.8%) | 238.01-283.64 | +5.5% / +6.8% | +3.2% | 1.4M |
| COP | 141.39 (08:49 sip) | +2.2% | 138.39 | 3.09 (2.2%) | 122.00-142.80 | +3.6% / +0.5% | +2.3% | 6.5M |
| MPC | 384.00 (08:45 sip) | +2.1% | 376.13 | 10.80 (2.9%) | 329.01-386.64 | +3.8% / -3.0% | +2.4% | 2.6M |
| AAL | 12.07 (08:49 sip) | -2.4% | 12.37 | 0.43 (3.5%) | 11.22-13.07 | +1.2% / -1.9% | +2.8% | 48.9M |
| NCLH | 17.57 (08:49 sip) | -2.2% | 17.97 | 0.72 (4.0%) | 17.34-19.65 | -2.8% / +1.3% | -2.3% | 15.0M |
| LUV | 42.89 (07:25 sip) | -2.0% | 43.76 | 1.52 (3.5%) | 40.43-47.49 | +1.2% / -0.4% | +5.6% | 5.1M |
| RCL | 301.03 (08:49 sip) | -1.9% | 306.89 | 10.33 (3.4%) | 296.27-344.13 | -3.2% / -2.0% | -0.1% | 1.9M |
| MU | 685.45 (08:49 sip) | -1.8% | 698.22 | 49.86 (7.1%) | 653.75-876.83 | -6.7% / -8.7% | -9.8% | 36.4M |
| GE | 345.20 (08:35 sip) | -1.8% | 351.43 | 8.79 (2.5%) | 319.66-361.14 | +2.8% / +7.5% | +1.1% | 4.4M |
| HPE | 48.71 (08:45 sip) | -1.5% | 49.44 | 2.09 (4.2%) | 41.08-51.34 | +5.9% / +2.0% | +1.9% | 16.5M |
| ON | 65.55 (08:35 sip) | -1.5% | 66.52 | 3.14 (4.7%) | 60.50-71.97 | -0.2% / -3.1% | -2.3% | 8.4M |
