## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-15. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,833.55**
- Cash: $111,855.20
- Session P&L so far: +0.28% (new entries are blocked at -3.0%)
- Gross exposure: $20,306 (20% of equity, cap 150%)
- Net exposure: $-20,306 (-20%, cap +/-100%)
- Risk at stake (entry to stop): $1,042 (1.00% of equity, cap 4.0%) — 3.00% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| LYFT | short | 559 | 15.76 | 14.35 | +788 (+8.9%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **LYFT**, opened 2026-12-08 (session 6 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.81 | stop | 156.10 | 137.23 | 2026-12-14 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 198 | 56 | 119 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 87 | 32% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 228 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.222.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| AMGN | long | stop | -0.94R | $-475 | 39% |
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| LYFT | 14.36 (10:05 iex) | -3.4% | 14.86 | 14.86 / 14.32-14.91 | 0.81 (5.5%) | 14.63-18.25 | -10.1% / -10.8% | -10.2% | 11.6M |
| BA | 151.73 (10:05 iex) | +0.4% | 151.17 | 151.40 / 151.08-153.39 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 697.57 (10:05 iex) | +0.0% | 697.43 | 701.14 / 696.98-701.89 | 11.57 (1.7%) | 686.75-749.82 | -3.5% / -6.7% | -3.3% | 60.9M |
| QQQ | 634.39 (10:05 iex) | +0.4% | 631.80 | 637.32 / 632.94-639.23 | 16.04 (2.5%) | 606.23-676.49 | -2.6% / -7.9% | -1.9% | 55.8M |
| IWM | 259.99 (10:05 iex) | +0.0% | 259.87 | 261.09 / 259.99-261.59 | 4.69 (1.8%) | 255.28-277.13 | -3.2% / -5.0% | -3.9% | 26.8M |
| DIA | 483.78 (10:03 iex) | -0.3% | 485.31 | 486.70 / 483.20-486.90 | 7.20 (1.5%) | 479.40-522.50 | -3.3% / -5.3% | -3.8% | 3.3M |
| TLT | 82.12 (10:04 iex) | -0.3% | 82.34 | 82.11 / 81.94-82.13 | 0.77 (0.9%) | 78.92-82.48 | +2.1% / +2.9% | +2.1% | 38.6M |
| GLD | 338.16 (10:04 iex) | +0.8% | 335.36 | 337.44 / 336.89-339.10 | 7.69 (2.3%) | 313.96-356.53 | -0.9% / -6.6% | -3.2% | 11.0M |
| USO | 128.44 (10:03 iex) | -0.9% | 129.57 | 128.44 / 128.25-129.14 | 4.16 (3.2%) | 126.79-146.56 | -5.8% / -12.2% | -4.4% | 3.0M |
| SMH | 416.19 (10:05 iex) | +0.3% | 414.88 | 417.14 / 415.11-422.65 | 22.46 (5.4%) | 393.88-479.96 | -5.7% / -17.4% | -2.0% | 11.3M |
| XLK | 153.36 (10:04 iex) | +0.1% | 153.19 | 154.38 / 153.08-155.21 | 5.18 (3.4%) | 148.09-169.31 | -4.2% / -12.2% | -2.6% | 15.6M |
| XLF | 53.33 (10:05 iex) | -0.6% | 53.66 | 53.65 / 53.32-53.67 | 0.90 (1.7%) | 53.66-58.81 | -4.4% / -4.5% | -4.6% | 42.2M |
| XLE | 58.09 (10:05 iex) | -0.3% | 58.28 | 57.55 / 57.46-58.42 | 1.26 (2.2%) | 58.20-64.69 | -5.6% / -9.3% | -6.7% | 30.9M |
| XLV | 177.05 (10:04 iex) | -0.8% | 178.40 | 179.09 / 176.81-179.14 | 3.12 (1.7%) | 176.71-191.33 | -2.2% / -1.3% | -3.7% | 12.5M |
| XLI | 161.74 (10:04 iex) | -0.3% | 162.15 | 162.67 / 161.74-163.25 | 3.12 (1.9%) | 155.70-173.03 | -1.9% / -2.9% | -2.9% | 9.2M |
| XLY | 115.92 (10:05 iex) | +0.4% | 115.43 | 116.91 / 115.81-117.08 | 2.12 (1.8%) | 112.03-121.82 | -2.0% / -0.9% | -1.6% | 8.4M |
| XLP | 88.94 (10:05 iex) | -0.1% | 89.05 | 89.12 / 88.94-89.37 | 1.38 (1.6%) | 88.88-93.75 | -2.4% / -0.0% | -3.7% | 19.4M |
| XLU | 42.44 (10:05 iex) | +0.7% | 42.15 | 42.19 / 42.19-42.58 | 0.64 (1.5%) | 41.77-44.91 | -3.1% / -1.8% | -4.6% | 23.3M |
| XLB | 48.91 (10:05 iex) | -0.4% | 49.10 | 49.18 / 48.92-49.33 | 1.02 (2.1%) | 48.21-52.96 | -3.5% / -4.1% | -5.1% | 12.6M |
| XLRE | 43.92 (10:05 iex) | +0.9% | 43.54 | 43.80 / 43.71-44.16 | 0.60 (1.4%) | 42.40-44.78 | -0.3% / +1.0% | -1.5% | 7.6M |
| XLC | 109.46 (10:04 iex) | +0.6% | 108.85 | 109.83 / 109.28-109.86 | 2.50 (2.3%) | 99.75-112.22 | +1.2% / +1.3% | -1.0% | 6.7M |
| KRE | 61.34 (10:05 iex) | -0.3% | 61.55 | 61.50 / 61.33-61.74 | 1.41 (2.3%) | 61.51-73.02 | -9.2% / -12.0% | -6.3% | 22.7M |
| XHB | 97.77 (10:05 iex) | -0.5% | 98.25 | 98.57 / 97.86-98.99 | 2.54 (2.6%) | 96.34-104.66 | -2.9% / -1.6% | -3.8% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 330.99 (10:05 iex) | -0.5% | 332.67 | 332.49 / 330.24-333.38 | 6.98 (2.1%) | 331.28-359.50 | -4.7% / -3.8% | -4.8% | 42.6M |
| MSFT | 431.32 (10:05 iex) | +0.7% | 428.19 | 434.07 / 430.93-436.30 | 14.96 (3.5%) | 427.95-526.93 | -10.3% / -15.8% | -6.6% | 27.7M |
| NVDA | 122.58 (10:05 iex) | -0.8% | 123.62 | 123.12 / 122.02-123.56 | 8.42 (6.8%) | 123.54-171.23 | -13.9% / -32.2% | -5.5% | 335.1M |
| AMZN | 255.56 (10:05 iex) | +0.9% | 253.28 | 257.91 / 255.17-259.52 | 7.82 (3.1%) | 235.96-274.00 | -1.0% / -1.3% | -0.8% | 43.3M |
| GOOGL | 267.67 (10:05 iex) | +0.4% | 266.59 | 268.84 / 266.88-270.32 | 9.58 (3.6%) | 262.07-301.45 | -5.1% / -12.1% | -7.4% | 37.8M |
| META | 668.36 (10:04 iex) | +1.4% | 659.14 | 674.81 / 665.62-678.41 | 26.75 (4.1%) | 558.25-692.65 | +4.8% / +1.0% | +1.4% | 15.3M |
| TSLA | 375.82 (10:05 iex) | +3.7% | 362.57 | 375.83 / 369.60-379.02 | 19.05 (5.3%) | 343.60-430.50 | -5.3% / -5.1% | -1.5% | 36.0M |
| AVGO | 353.53 (10:05 iex) | +1.6% | 348.12 | 352.53 / 350.92-359.22 | 18.14 (5.2%) | 278.00-369.26 | +6.5% / +4.1% | +12.2% | 32.6M |
| AMD | 407.63 (10:05 iex) | -0.2% | 408.50 | 410.35 / 406.56-420.47 | 32.44 (7.9%) | 370.40-555.01 | -8.8% / -19.5% | -4.7% | 35.4M |
| ORCL | 107.57 (10:05 iex) | +9.1% | 98.60 | 103.03 / 101.58-109.42 | 5.76 (5.8%) | 92.27-123.14 | -6.5% / -18.1% | +4.0% | 32.9M |
| NFLX | 58.58 (10:05 iex) | -1.4% | 59.41 | 59.55 / 58.55-59.58 | 2.11 (3.5%) | 56.56-62.98 | -0.4% / -6.7% | +0.7% | 39.1M |
| CRM | 162.24 (10:05 iex) | -1.4% | 164.50 | 164.94 / 161.30-165.71 | 8.47 (5.1%) | 163.75-219.20 | -11.5% / -22.8% | -8.7% | 9.5M |
| JPM | 292.09 (10:05 iex) | -0.7% | 294.09 | 291.45 / 291.27-293.98 | 7.32 (2.5%) | 292.86-346.52 | -7.3% / -10.7% | -6.6% | 7.8M |
| GS | 773.38 (10:04 iex) | -0.6% | 778.32 | 778.75 / 773.38-784.53 | 23.64 (3.0%) | 768.19-903.64 | -5.3% / -9.9% | -2.9% | 2.6M |
| BAC | 44.10 (10:05 iex) | -0.4% | 44.26 | 44.13 / 43.95-44.35 | 1.06 (2.4%) | 44.20-50.56 | -6.7% / -10.8% | -4.9% | 42.0M |
| XOM | 149.85 (10:04 iex) | -0.9% | 151.23 | 148.49 / 148.24-150.39 | 3.31 (2.2%) | 150.72-170.25 | -5.8% / -9.9% | -6.7% | 13.9M |
| CVX | 195.45 (10:04 iex) | -0.7% | 196.88 | 193.81 / 193.17-196.35 | 4.37 (2.2%) | 196.49-218.22 | -6.2% / -8.4% | -7.1% | 8.0M |
| LLY | 1,358.26 (10:05 iex) | -0.4% | 1,363.35 | 1,366.59 / 1,347.54-1,371.00 | 36.70 (2.7%) | 1,341.46-1,475.25 | -2.1% / +2.0% | -4.6% | 3.1M |
| UNH | 340.66 (10:05 iex) | +0.2% | 339.82 | 341.14 / 338.25-342.50 | 9.52 (2.8%) | 317.09-412.53 | -3.8% / -10.5% | -5.2% | 8.3M |
| JNJ | 257.29 (10:04 iex) | -0.9% | 259.54 | 260.00 / 256.58-260.00 | 6.27 (2.4%) | 253.52-288.81 | -3.4% / -2.6% | -3.1% | 8.3M |
| WMT | 122.46 (10:05 iex) | -0.1% | 122.60 | 122.98 / 122.24-123.18 | 2.54 (2.1%) | 122.01-132.93 | -3.7% / +0.1% | -2.3% | 23.9M |
| COST | 1,031.57 (10:05 iex) | -0.5% | 1,036.56 | 1,038.42 / 1,028.86-1,038.73 | 18.58 (1.8%) | 1,031.00-1,118.45 | -3.9% / +1.8% | -5.5% | 2.6M |
| HD | 336.85 (10:05 iex) | -0.8% | 339.63 | 340.01 / 336.85-340.01 | 7.86 (2.3%) | 328.15-363.36 | -2.4% / +2.9% | -3.6% | 4.9M |
| CAT | 537.27 (10:04 iex) | +1.0% | 532.20 | 534.95 / 534.81-544.65 | 20.97 (3.9%) | 508.11-604.67 | -4.7% / -16.7% | -5.6% | 3.5M |
| BA | 151.73 (10:05 iex) | +0.4% | 151.17 | 151.40 / 151.08-153.39 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |
| DAL | 82.12 (10:03 iex) | +0.5% | 81.72 | 83.38 / 81.97-83.61 | 3.00 (3.7%) | 78.04-88.10 | -1.7% / -1.0% | +1.4% | 5.1M |
| UAL | 110.11 (10:04 iex) | +1.2% | 108.84 | 111.54 / 109.83-112.00 | 4.76 (4.4%) | 98.68-114.00 | +2.2% / +2.1% | +6.7% | 4.4M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| NET | 326.91 (10:05 iex) | +4.9% | 311.54 | 330.30 / 313.37-331.86 | 26.35 (8.5%) | 265.74-389.00 | -2.8% / -1.1% | -14.0% | 5.5M |
| ARM | 158.20 (10:04 iex) | +4.1% | 151.90 | 153.85 / 153.85-162.83 | 12.17 (8.0%) | 143.55-191.65 | -9.0% / -24.9% | -1.3% | 5.8M |
| WDC | 327.22 (10:04 iex) | +3.8% | 315.35 | 317.91 / 316.50-328.06 | 23.05 (7.3%) | 244.64-344.62 | +5.1% / -5.0% | +5.5% | 6.5M |
| SHOP | 169.69 (10:05 iex) | +3.3% | 164.23 | 166.29 / 165.76-171.05 | 8.68 (5.3%) | 122.83-167.85 | +15.1% / +6.3% | +11.7% | 12.5M |
| MRVL | 152.40 (10:05 iex) | +3.3% | 147.51 | 150.06 / 150.06-154.78 | 11.12 (7.5%) | 117.80-165.76 | +1.6% / -21.9% | +0.5% | 28.8M |
| DLR | 164.81 (10:05 iex) | +3.2% | 159.66 | 163.14 / 162.88-166.58 | 4.90 (3.1%) | 159.43-179.84 | -4.6% / -7.7% | -3.3% | 2.5M |
| CEG | 243.22 (10:05 iex) | +3.2% | 235.70 | 236.93 / 236.67-245.76 | 10.91 (4.6%) | 225.43-280.67 | -4.9% / -9.6% | -3.1% | 3.8M |
| MU | 760.29 (10:05 iex) | +2.8% | 739.65 | 757.78 / 755.85-775.40 | 61.41 (8.3%) | 548.13-806.34 | +6.2% / -8.9% | +9.1% | 38.7M |
| PFE | 26.93 (10:05 iex) | -3.7% | 27.96 | 27.29 / 26.79-27.77 | 0.62 (2.2%) | 27.31-29.40 | -1.1% / -2.6% | -3.3% | 31.0M |
| MRNA | 219.74 (10:05 iex) | -3.3% | 227.18 | 231.24 / 220.30-233.43 | 16.63 (7.3%) | 189.98-271.39 | -1.3% / +0.2% | -12.1% | 8.8M |
| SNAP | 5.21 (10:05 iex) | -3.1% | 5.37 | 5.28 / 5.17-5.32 | 0.33 (6.2%) | 4.53-6.00 | +1.5% / -4.4% | +0.9% | 39.4M |
| MSTR | 57.29 (10:05 iex) | -3.0% | 59.05 | 58.52 / 57.26-58.85 | 6.58 (11.1%) | 59.00-105.79 | -23.5% / -48.7% | -9.3% | 34.7M |
| HUBS | 166.50 (09:58 iex) | -2.9% | 171.45 | 171.77 / 166.41-172.00 | 10.59 (6.2%) | 166.71-233.88 | -12.3% / -20.6% | -8.1% | 1.3M |
| LULU | 90.89 (10:05 iex) | -2.9% | 93.58 | 94.17 / 90.88-94.26 | 4.84 (5.2%) | 91.44-112.81 | -8.5% / -8.4% | -3.4% | 4.0M |
| ACN | 227.77 (10:05 iex) | -2.6% | 233.94 | 234.46 / 226.07-234.46 | 11.20 (4.8%) | 216.13-265.05 | -1.6% / -1.5% | -5.7% | 4.6M |
| COIN | 92.40 (10:04 iex) | -2.4% | 94.69 | 93.87 / 92.40-94.40 | 7.57 (8.0%) | 90.32-122.99 | -9.2% / -31.3% | -3.9% | 10.7M |
