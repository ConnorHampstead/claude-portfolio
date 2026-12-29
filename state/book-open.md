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
