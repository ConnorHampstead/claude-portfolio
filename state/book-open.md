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
