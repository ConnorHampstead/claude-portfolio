## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Wednesday 2026-12-02. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,280.65**
- Cash: $90,700.48
- Session P&L so far: +0.02% (new entries are blocked at -3.0%)
- Gross exposure: $12,580 (12% of equity, cap 150%)
- Net exposure: $+12,580 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $509 (0.49% of equity, cap 4.0%) — 3.51% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| SPY | long | 17 | 721.96 | 740.01 | +307 (+2.5%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **SPY**, opened 2026-11-27 (session 4 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 149 | 49 | 88 | -0.03R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 1 | 100% |
| 30%-35% | 59 | 42% |
| 35%-40% | 94 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 36% of 187 brackets reached target first. Your Brier score is 0.233; saying 36% every time scores 0.231. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 740.27 (09:02 iex) | +0.2% | 739.05 | 16.17 (2.2%) | 686.75-775.64 | +0.3% / -2.2% | +2.3% | 63.8M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 740.27 (09:02 iex) | +0.2% | 739.05 | 16.17 (2.2%) | 686.75-775.64 | +0.3% / -2.2% | +2.3% | 63.8M |
| QQQ | 667.32 (08:49 iex) | -0.4% | 670.01 | 22.13 (3.3%) | 606.23-701.45 | +1.3% / -4.7% | +2.9% | 61.8M |
| IWM | 275.83 (08:49 sip) | +0.1% | 275.52 | 5.77 (2.1%) | 256.32-286.17 | +0.8% / -0.4% | +3.7% | 27.8M |
| DIA | 512.22 (08:49 sip) | +0.6% | 509.16 | 8.78 (1.7%) | 479.40-536.00 | -0.2% / -1.0% | +2.7% | 4.1M |
| TLT | 79.94 (08:54 iex) | +0.1% | 79.88 | 0.83 (1.0%) | 78.80-82.48 | -0.9% / +0.4% | -1.8% | 40.6M |
| GLD | 335.97 (08:49 sip) | +1.6% | 330.62 | 8.23 (2.5%) | 313.96-380.18 | -5.4% / -9.9% | -0.7% | 10.8M |
| USO | 145.01 (08:49 sip) | +1.0% | 143.55 | 4.64 (3.2%) | 132.28-158.52 | +1.1% / -4.0% | +7.6% | 4.2M |
| SMH | 459.18 (08:49 sip) | -1.7% | 467.13 | 30.79 (6.6%) | 393.88-524.70 | +0.5% / -12.5% | +1.5% | 13.6M |
| XLK | 164.32 (08:49 sip) | -0.7% | 165.54 | 7.24 (4.4%) | 148.09-180.19 | +0.2% / -8.6% | +1.9% | 16.7M |
| XLF | 57.22 (08:49 sip) | +0.7% | 56.84 | 0.96 (1.7%) | 54.42-60.04 | -0.6% / +1.7% | +2.1% | 41.5M |
| XLE | 63.83 (08:49 sip) | +1.2% | 63.09 | 1.34 (2.1%) | 59.55-67.48 | +1.1% / -2.0% | +5.4% | 35.4M |
| XLV | 182.76 (08:45 sip) | +1.1% | 180.79 | 3.42 (1.9%) | 176.71-192.32 | -2.0% / +1.4% | +0.8% | 13.1M |
| XLI | 169.92 (08:35 sip) | -0.1% | 170.02 | 3.72 (2.2%) | 155.70-172.40 | +2.6% / +1.6% | +4.6% | 9.5M |
| XLY | 121.52 (08:20 sip) | +0.1% | 121.41 | 2.78 (2.3%) | 112.03-122.92 | +2.2% / +5.5% | +3.8% | 10.0M |
| XLP | 91.18 (08:49 sip) | +0.7% | 90.52 | 1.37 (1.5%) | 88.87-93.48 | -0.7% / +3.6% | +0.2% | 21.8M |
| XLU | 44.10 (08:40 sip) | +0.5% | 43.89 | 0.54 (1.2%) | 42.63-44.40 | +0.8% / +4.0% | +1.3% | 24.3M |
| XLB | 52.16 (08:40 sip) | +0.9% | 51.70 | 1.04 (2.0%) | 48.21-54.63 | +0.2% / +1.6% | +3.6% | 12.7M |
| XLRE | 43.78 (08:20 sip) | +0.5% | 43.56 | 0.63 (1.4%) | 42.40-45.34 | -0.8% / +2.1% | +1.5% | 7.9M |
| XLC | 111.50 (08:35 sip) | +0.6% | 110.89 | 2.58 (2.3%) | 99.75-111.16 | +4.8% / +2.8% | +7.0% | 7.6M |
| KRE | 69.27 (08:45 sip) | +0.6% | 68.89 | 1.24 (1.8%) | 68.14-75.80 | -3.3% / -2.9% | -0.9% | 15.5M |
| XHB | no trade today | - | 102.08 | 2.66 (2.6%) | 96.34-108.78 | +0.0% / +3.1% | +2.4% | 2.1M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 353.03 (08:49 sip) | +0.5% | 351.19 | 7.45 (2.1%) | 325.08-360.83 | +0.3% / +2.1% | +0.6% | 49.1M |
| MSFT | 478.23 (08:49 sip) | +0.6% | 475.46 | 16.09 (3.4%) | 471.96-558.07 | -7.0% / -8.2% | -3.5% | 29.6M |
| NVDA | 154.80 (09:03 iex) | -1.0% | 156.42 | 14.25 (9.1%) | 124.30-208.81 | -4.7% / -21.5% | -5.1% | 368.5M |
| AMZN | 265.92 (09:04 iex) | +1.3% | 262.48 | 10.56 (4.0%) | 235.96-275.34 | +1.2% / +2.8% | +2.8% | 49.5M |
| GOOGL | 299.20 (08:49 sip) | -0.3% | 299.98 | 12.48 (4.2%) | 262.73-304.97 | +5.5% / -4.7% | +6.3% | 39.7M |
| META | 650.80 (08:49 sip) | +0.4% | 647.97 | 24.17 (3.7%) | 558.68-652.55 | +4.8% / -3.1% | +8.4% | 16.8M |
| TSLA | 421.03 (08:49 sip) | -0.8% | 424.46 | 19.82 (4.7%) | 338.15-425.66 | +10.6% / +11.8% | +10.1% | 35.9M |
| AVGO | 338.00 (08:49 sip) | -1.1% | 341.86 | 21.88 (6.4%) | 278.00-369.82 | +4.8% / +0.9% | +9.0% | 32.7M |
| AMD | 453.12 (08:49 sip) | -2.3% | 463.70 | 46.41 (10.0%) | 370.40-594.00 | -3.0% / -14.2% | +2.3% | 46.8M |
| ORCL | 108.00 (08:49 sip) | -1.1% | 109.23 | 7.77 (7.1%) | 99.34-130.77 | -5.6% / -14.4% | -3.9% | 37.6M |
| NFLX | 61.36 (08:49 sip) | +0.6% | 61.02 | 1.95 (3.2%) | 56.56-67.49 | -0.8% / -6.8% | +5.0% | 38.6M |
| CRM | 196.37 (08:45 sip) | +1.0% | 194.49 | 8.12 (4.2%) | 179.91-234.36 | -5.0% / -12.9% | +4.9% | 7.3M |
| JPM | 327.50 (08:49 sip) | +1.0% | 324.11 | 7.40 (2.3%) | 309.18-359.80 | -2.1% / -2.8% | +2.4% | 7.3M |
| GS | 849.04 (08:30 sip) | +0.6% | 844.02 | 29.62 (3.5%) | 768.19-928.50 | -2.0% / -4.4% | +3.1% | 2.6M |
| BAC | 49.15 (08:49 sip) | +0.9% | 48.70 | 1.05 (2.1%) | 46.88-53.02 | -1.6% / -5.5% | +1.2% | 35.9M |
| XOM | 164.20 (08:49 sip) | +1.3% | 162.11 | 3.48 (2.1%) | 156.67-179.17 | -1.0% / -3.5% | +3.3% | 15.5M |
| CVX | 216.00 (08:49 sip) | +1.1% | 213.61 | 4.28 (2.0%) | 204.31-225.69 | +0.8% / -0.1% | +3.6% | 8.8M |
| LLY | 1,391.41 (08:58 iex) | +1.1% | 1,376.94 | 36.88 (2.7%) | 1,331.60-1,475.25 | -1.4% / +6.4% | +0.9% | 3.2M |
| UNH | 354.44 (08:49 sip) | +1.1% | 350.60 | 15.80 (4.5%) | 319.13-416.02 | -6.8% / -8.9% | +4.3% | 7.8M |
| JNJ | 268.35 (08:49 sip) | +1.0% | 265.81 | 6.19 (2.3%) | 263.37-288.81 | -3.1% / -0.3% | -1.1% | 8.5M |
| WMT | 128.16 (08:49 sip) | +0.6% | 127.35 | 2.84 (2.2%) | 123.03-133.19 | -0.5% / +6.6% | -1.7% | 25.5M |
| COST | 1,086.03 (08:35 sip) | +0.8% | 1,077.06 | 17.26 (1.6%) | 991.23-1,101.30 | +1.6% / +9.5% | +0.9% | 2.7M |
| HD | 359.00 (08:40 sip) | +1.0% | 355.28 | 8.92 (2.5%) | 330.31-363.65 | +2.0% / +10.6% | +2.7% | 5.5M |
| CAT | 588.22 (08:49 sip) | -0.3% | 590.01 | 26.83 (4.5%) | 508.11-628.30 | +3.3% / -13.9% | +7.9% | 3.9M |
| BA | 174.74 (08:49 sip) | +0.7% | 173.57 | 4.96 (2.9%) | 155.56-179.19 | +3.0% / -3.5% | +6.9% | 7.1M |
| DAL | 83.25 (08:49 sip) | +0.0% | 83.23 | 2.86 (3.4%) | 79.64-92.52 | -3.0% / +0.5% | -1.3% | 5.8M |
| UAL | 107.30 (08:49 sip) | +0.1% | 107.18 | 4.64 (4.3%) | 100.28-122.08 | -2.6% / -0.5% | -1.4% | 5.2M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| PINS | 22.01 (08:45 sip) | +3.4% | 21.29 | 1.04 (4.9%) | 16.30-21.60 | +12.0% / +6.7% | +26.0% | 12.6M |
| TEAM | 150.40 (08:40 sip) | +2.9% | 146.13 | 7.96 (5.4%) | 131.04-195.58 | -3.6% / -19.8% | +4.7% | 3.6M |
| NEM | 109.11 (08:49 sip) | +2.9% | 106.07 | 4.72 (4.5%) | 93.66-126.95 | -3.2% / -6.2% | +5.6% | 7.9M |
| TTWO | 247.35 (09:00 iex) | +2.7% | 240.78 | 13.99 (5.8%) | 192.96-243.10 | +10.2% / +15.0% | +15.0% | 5.8M |
| FCX | 53.50 (08:49 sip) | +2.1% | 52.42 | 3.05 (5.8%) | 45.38-64.08 | -5.0% / -17.8% | +5.5% | 16.9M |
| AMGN | 476.17 (08:45 sip) | +2.0% | 466.63 | 11.98 (2.6%) | 432.75-481.21 | +1.5% / +6.4% | +3.9% | 2.9M |
| ADP | 318.55 (08:45 sip) | +2.0% | 312.42 | 5.79 (1.9%) | 292.29-319.92 | +1.6% / +7.8% | +3.4% | 2.3M |
| CME | 325.00 (07:05 sip) | +1.9% | 318.83 | 6.11 (1.9%) | 300.29-321.39 | +2.6% / +8.5% | +4.7% | 2.0M |
| MDB | 304.00 (08:49 sip) | -9.5% | 336.00 | 18.99 (5.7%) | 281.73-346.44 | +5.4% / -4.2% | +7.5% | 1.3M |
| MRVL | 144.14 (08:58 iex) | -6.2% | 153.67 | 14.50 (9.4%) | 117.80-177.31 | +4.1% / -26.4% | +6.2% | 33.2M |
| SNDK | 89.28 (08:57 iex) | -4.9% | 93.87 | 12.31 (13.1%) | 67.02-144.15 | -7.2% / -39.0% | +7.0% | 120.4M |
| OKTA | 198.03 (08:49 sip) | -4.0% | 206.28 | 14.43 (7.0%) | 164.18-223.49 | +8.4% / +2.0% | +0.0% | 5.2M |
| ENTG | 150.00 (08:20 sip) | -3.3% | 155.19 | 12.87 (8.3%) | 116.58-161.94 | +10.7% / +5.0% | +9.2% | 3.7M |
| ARM | 173.75 (08:49 sip) | -3.2% | 179.48 | 17.21 (9.6%) | 143.55-209.50 | -0.0% / -21.4% | +1.6% | 6.3M |
| DELL | 342.12 (08:49 sip) | -3.1% | 353.01 | 37.13 (10.5%) | 265.00-418.17 | +5.9% / -20.1% | +5.4% | 10.8M |
| STX | 575.63 (08:49 sip) | -3.0% | 593.65 | 49.51 (8.3%) | 432.04-626.40 | +14.6% / -11.2% | +14.1% | 5.3M |
