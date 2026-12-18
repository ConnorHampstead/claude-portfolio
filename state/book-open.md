## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Friday 2026-12-18. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,362.94**
- Cash: $124,136.61
- Session P&L so far: -0.15% (new entries are blocked at -3.0%)
- Gross exposure: $26,660 (26% of equity, cap 150%)
- Net exposure: $-14,888 (-14%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.51% of equity, cap 4.0%) — 2.49% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 153.74 | -325 (-2.6%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.61 | +642 (+7.3%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 4 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 9 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| NET | long | 18 | 327.00 | limit | 298.50 | 384.00 | 2026-12-15 |

### Your record

57 closed trades: 18W / 39L, total +1.64R, net $+3,064 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 57 | 20 | 33 | +0.03R |
| The same trades, bracket left alone | 57 | | | +0.04R |
| Ideas you passed on, or the caps dropped | 213 | 61 | 127 | -0.06R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 7 | 43% |
| 30%-35% | 95 | 34% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 241 brackets reached target first. Your Brier score is 0.223; saying 34% every time scores 0.223.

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
| BA | 153.58 (10:04 iex) | +0.9% | 152.20 | 151.71 / 151.66-154.86 | 4.88 (3.2%) | 147.97-177.80 | -6.3% / -11.6% | -3.7% | 7.9M |
| LYFT | 14.61 (10:05 iex) | +0.3% | 14.56 | 14.58 / 14.51-14.71 | 0.73 (5.0%) | 13.82-18.07 | -9.7% / -12.1% | -4.3% | 11.2M |
| NET | 383.04 (10:05 iex) | +4.6% | 366.05 | 369.00 / 369.00-388.60 | 28.32 (7.7%) | 265.74-389.00 | +11.1% / +16.2% | +10.6% | 6.1M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 718.21 (10:05 iex) | +0.2% | 716.80 | 716.97 / 714.69-719.65 | 11.64 (1.6%) | 684.52-738.91 | +0.2% / -3.2% | +2.2% | 62.2M |
| QQQ | 665.63 (10:04 iex) | -0.3% | 667.39 | 664.88 / 663.33-669.13 | 15.28 (2.3%) | 606.23-676.49 | +3.2% / -1.8% | +5.5% | 56.2M |
| IWM | 265.75 (10:05 iex) | +0.3% | 264.92 | 264.38 / 263.77-266.33 | 4.50 (1.7%) | 255.28-277.13 | -0.8% / -2.7% | +0.7% | 27.1M |
| DIA | 491.79 (09:55 iex) | +0.6% | 489.09 | 489.83 / 489.37-491.79 | 6.97 (1.4%) | 474.51-512.99 | -1.5% / -4.0% | -0.3% | 3.2M |
| TLT | 80.34 (10:04 iex) | +0.1% | 80.25 | 80.31 / 80.20-80.36 | 0.75 (0.9%) | 79.17-82.15 | -0.5% / +0.3% | -1.2% | 39.9M |
| GLD | 332.35 (10:05 iex) | -2.0% | 339.19 | 333.30 / 332.19-333.71 | 6.95 (2.1%) | 313.96-352.91 | +0.7% / -4.9% | +0.3% | 10.6M |
| USO | 136.93 (10:04 iex) | +0.7% | 136.02 | 136.39 / 136.17-136.93 | 4.25 (3.1%) | 126.79-146.56 | -0.3% / -7.3% | -0.2% | 2.7M |
| SMH | 455.90 (10:05 iex) | -2.6% | 468.28 | 461.69 / 455.12-463.41 | 21.27 (4.5%) | 393.88-479.96 | +7.3% / -4.5% | +13.3% | 11.4M |
| XLK | 164.67 (10:04 iex) | -0.5% | 165.48 | 165.06 / 164.35-165.85 | 4.97 (3.0%) | 148.09-169.31 | +4.1% / -3.8% | +7.3% | 15.4M |
| XLF | 54.72 (10:04 iex) | +0.9% | 54.25 | 54.41 / 54.38-54.77 | 0.87 (1.6%) | 52.49-57.56 | -2.4% / -3.4% | -0.8% | 44.6M |
| XLE | 59.55 (10:05 iex) | +1.5% | 58.69 | 59.22 / 58.98-59.56 | 1.25 (2.1%) | 56.71-64.23 | -3.7% / -8.2% | -5.0% | 30.9M |
| XLV | 177.13 (10:05 iex) | -0.4% | 177.80 | 178.21 / 175.96-178.31 | 2.99 (1.7%) | 173.55-186.54 | -1.9% / -1.9% | -1.0% | 12.4M |
| XLI | 164.50 (10:05 iex) | +0.5% | 163.64 | 163.93 / 163.71-165.18 | 3.02 (1.8%) | 155.70-173.03 | -0.7% / -1.7% | +0.7% | 9.4M |
| XLY | 116.85 (10:05 iex) | +1.3% | 115.36 | 115.64 / 115.30-117.01 | 1.99 (1.7%) | 112.03-121.82 | -1.5% / -1.1% | +0.9% | 8.2M |
| XLP | 88.79 (10:04 iex) | +0.9% | 88.02 | 88.49 / 88.22-88.81 | 1.40 (1.6%) | 86.93-93.75 | -2.9% / -1.6% | -2.1% | 18.7M |
| XLU | 42.85 (10:04 iex) | +0.3% | 42.72 | 42.78 / 42.62-42.91 | 0.68 (1.6%) | 41.67-44.91 | -1.3% / -0.6% | -0.4% | 24.0M |
| XLB | 48.58 (10:05 iex) | +0.2% | 48.47 | 48.50 / 48.33-48.63 | 0.95 (2.0%) | 47.34-52.96 | -3.9% / -5.2% | -2.6% | 12.7M |
| XLRE | 44.44 (10:04 iex) | +0.5% | 44.21 | 44.26 / 44.18-44.49 | 0.60 (1.3%) | 42.40-44.78 | +1.2% / +2.1% | +1.9% | 7.6M |
| XLC | 112.69 (10:04 iex) | +1.4% | 111.12 | 111.74 / 111.50-112.72 | 2.33 (2.1%) | 99.75-112.22 | +2.8% / +3.5% | +1.5% | 6.8M |
| KRE | 61.48 (10:05 iex) | +0.2% | 61.33 | 61.25 / 61.24-61.80 | 1.45 (2.4%) | 59.88-70.86 | -7.4% / -11.6% | -3.8% | 26.0M |
| XHB | 95.86 (10:04 iex) | -0.2% | 96.02 | 96.22 / 95.77-96.39 | 2.35 (2.5%) | 94.41-104.66 | -4.4% / -3.8% | -3.8% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 331.42 (10:05 iex) | +0.8% | 328.73 | 331.98 / 326.33-332.82 | 6.40 (1.9%) | 323.20-359.50 | -4.8% / -4.8% | -3.7% | 44.3M |
| MSFT | 444.79 (10:05 iex) | +1.3% | 439.20 | 445.10 / 441.78-447.65 | 14.84 (3.4%) | 418.67-526.49 | -5.5% / -12.6% | -0.5% | 28.6M |
| NVDA | 135.65 (10:05 iex) | -1.5% | 137.77 | 137.65 / 134.57-137.76 | 7.74 (5.6%) | 118.25-171.23 | -1.3% / -21.6% | +9.7% | 331.1M |
| AMZN | 262.07 (10:05 iex) | +1.0% | 259.43 | 260.69 / 258.89-262.37 | 7.30 (2.8%) | 235.96-274.00 | +1.8% / +1.2% | +3.8% | 43.6M |
| GOOGL | 277.42 (10:05 iex) | -0.9% | 279.92 | 279.03 / 276.03-279.51 | 9.49 (3.4%) | 259.00-301.45 | +0.3% / -6.3% | +2.9% | 38.1M |
| META | 711.35 (10:04 iex) | +1.1% | 703.80 | 710.64 / 706.70-716.10 | 26.24 (3.7%) | 558.25-712.45 | +10.4% / +8.4% | +8.5% | 15.7M |
| TSLA | 387.62 (10:05 iex) | +3.1% | 376.03 | 375.12 / 374.59-392.26 | 17.91 (4.8%) | 343.60-430.50 | -1.3% / -1.4% | +8.1% | 36.3M |
| AVGO | 384.88 (10:05 iex) | -1.1% | 389.05 | 385.04 / 381.96-390.65 | 18.66 (4.8%) | 278.00-389.64 | +17.8% / +16.4% | +20.6% | 34.3M |
| AMD | 495.87 (10:05 iex) | -2.2% | 507.18 | 502.10 / 494.25-506.53 | 31.98 (6.3%) | 370.40-555.01 | +15.3% / +2.2% | +24.5% | 34.3M |
| ORCL | 118.91 (10:05 iex) | -0.9% | 120.01 | 119.06 / 118.77-121.47 | 6.48 (5.4%) | 92.27-121.06 | +14.2% / +1.1% | +24.0% | 40.0M |
| NFLX | 61.11 (10:05 iex) | +1.0% | 60.48 | 60.85 / 60.40-61.16 | 1.96 (3.2%) | 56.56-62.71 | +1.5% / -4.2% | +0.8% | 41.0M |
| CRM | 158.99 (10:05 iex) | -0.2% | 159.24 | 159.16 / 158.38-160.45 | 7.83 (4.9%) | 153.09-199.83 | -11.2% / -23.6% | -5.7% | 9.8M |
| JPM | 302.66 (10:04 iex) | +0.6% | 300.90 | 303.58 / 301.72-304.00 | 7.04 (2.3%) | 288.09-329.91 | -3.5% / -8.0% | -0.8% | 8.3M |
| GS | 818.73 (10:05 iex) | +0.5% | 814.51 | 818.00 / 814.00-833.84 | 22.33 (2.7%) | 768.19-886.25 | +0.6% / -5.1% | +3.0% | 2.6M |
| BAC | 46.28 (10:05 iex) | +0.4% | 46.11 | 46.24 / 46.10-46.44 | 1.06 (2.3%) | 43.55-49.04 | -1.5% / -6.1% | +1.7% | 45.5M |
| XOM | 151.97 (10:03 iex) | +1.2% | 150.13 | 152.09 / 151.16-152.30 | 3.43 (2.3%) | 145.68-166.03 | -5.0% / -10.1% | -6.8% | 14.1M |
| CVX | 198.42 (10:03 iex) | +0.9% | 196.74 | 198.38 / 197.45-198.82 | 4.35 (2.2%) | 190.45-217.83 | -5.0% / -8.2% | -6.3% | 8.2M |
| LLY | 1,299.53 (10:05 iex) | -1.9% | 1,325.00 | 1,322.00 / 1,285.35-1,326.34 | 33.79 (2.6%) | 1,315.25-1,451.26 | -4.1% / -1.6% | -3.3% | 3.1M |
| UNH | 349.52 (10:04 iex) | +0.1% | 349.16 | 349.25 / 347.00-353.85 | 9.51 (2.7%) | 317.09-370.14 | +0.6% / -7.6% | +0.9% | 7.7M |
| JNJ | 252.22 (10:05 iex) | -0.3% | 252.92 | 252.88 / 251.32-254.40 | 5.89 (2.3%) | 249.91-279.88 | -4.7% / -5.1% | -1.7% | 8.4M |
| WMT | 121.23 (10:05 iex) | +0.9% | 120.12 | 121.36 / 120.38-121.76 | 2.56 (2.1%) | 118.28-132.93 | -4.8% / -2.6% | -3.4% | 23.9M |
| COST | 1,029.53 (10:05 iex) | +1.0% | 1,019.70 | 1,024.77 / 1,020.33-1,029.07 | 19.17 (1.9%) | 997.06-1,118.45 | -4.6% / -0.5% | -4.4% | 2.5M |
| HD | 331.46 (10:04 iex) | +0.4% | 330.11 | 332.98 / 329.66-334.14 | 7.39 (2.2%) | 323.23-363.36 | -4.7% / -0.9% | -4.4% | 4.8M |
| CAT | 569.28 (10:04 iex) | -0.1% | 569.64 | 565.75 / 565.75-579.72 | 20.61 (3.6%) | 508.11-604.67 | +2.6% / -8.3% | +7.4% | 3.5M |
| BA | 153.58 (10:04 iex) | +0.9% | 152.20 | 151.71 / 151.66-154.86 | 4.88 (3.2%) | 147.97-177.80 | -6.3% / -11.6% | -3.7% | 7.9M |
| DAL | 80.60 (10:05 iex) | +0.6% | 80.11 | 80.39 / 79.70-81.06 | 2.79 (3.5%) | 78.04-87.09 | -2.7% / -2.8% | -0.1% | 5.4M |
| UAL | 105.63 (10:05 iex) | +0.4% | 105.20 | 105.00 / 104.47-106.50 | 4.46 (4.2%) | 98.68-114.00 | -0.9% / -1.1% | +3.0% | 4.2M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| APP | 477.86 (10:05 iex) | +6.2% | 450.08 | 452.93 / 447.16-477.42 | 26.74 (5.9%) | 346.17-463.00 | +9.5% / +29.1% | +2.7% | 5.2M |
| ZS | 284.27 (10:04 iex) | +5.7% | 268.91 | 275.47 / 275.01-287.37 | 18.18 (6.8%) | 193.13-309.58 | +5.2% / +14.9% | +2.5% | 4.0M |
| FTNT | 189.56 (10:05 iex) | +5.6% | 179.48 | 183.52 / 183.52-190.48 | 10.96 (6.1%) | 123.95-186.37 | +14.3% / +15.5% | +4.7% | 6.2M |
| CRWD | 254.51 (10:04 iex) | +5.6% | 241.10 | 247.07 / 246.86-257.63 | 16.23 (6.7%) | 194.70-278.37 | +2.2% / +0.6% | +2.8% | 13.6M |
| PANW | 491.14 (10:04 iex) | +5.4% | 465.99 | 479.28 / 479.26-495.44 | 27.73 (6.0%) | 337.23-481.24 | +12.0% / +22.6% | +6.1% | 9.2M |
| NCLH | 19.22 (10:05 iex) | +5.4% | 18.24 | 18.48 / 18.42-19.23 | 0.77 (4.2%) | 15.94-19.60 | +1.3% / +5.8% | -2.7% | 14.8M |
| CCL | 30.86 (10:05 iex) | +5.2% | 29.34 | 30.10 / 29.96-31.22 | 0.93 (3.2%) | 26.49-30.52 | +2.4% / +3.6% | +0.8% | 16.2M |
| PLTR | 204.23 (10:05 iex) | +4.8% | 194.80 | 195.51 / 194.15-205.04 | 8.08 (4.2%) | 142.28-195.95 | +11.7% / +8.0% | +7.7% | 20.3M |
| SNDK | 86.92 (10:05 iex) | -10.0% | 96.55 | 89.10 / 86.45-91.57 | 9.02 (9.3%) | 67.02-106.48 | +8.6% / -21.7% | +13.0% | 116.5M |
| MU | 774.41 (10:05 iex) | -9.9% | 859.81 | 797.51 / 772.16-804.05 | 58.53 (6.8%) | 548.13-877.00 | +21.2% / +8.0% | +21.1% | 41.3M |
| MRNA | 228.85 (10:04 iex) | -5.5% | 242.05 | 241.61 / 226.30-245.63 | 19.65 (8.1%) | 189.98-282.50 | +3.8% / +5.9% | +1.4% | 10.2M |
| WDC | 360.15 (10:04 iex) | -5.2% | 380.03 | 372.05 / 359.60-380.24 | 23.99 (6.3%) | 244.64-383.55 | +22.8% / +16.0% | +28.1% | 7.0M |
| TER | 242.90 (10:05 iex) | -4.8% | 255.20 | 250.28 / 242.08-253.32 | 16.21 (6.4%) | 190.91-260.50 | +11.7% / -5.4% | +20.7% | 3.5M |
| STX | 600.72 (10:04 iex) | -4.8% | 630.78 | 620.12 / 599.91-630.84 | 42.01 (6.7%) | 432.04-634.82 | +18.7% / +7.9% | +25.0% | 4.1M |
| NKE | 32.45 (10:05 iex) | -4.6% | 34.01 | 33.02 / 31.93-33.45 | 1.03 (3.0%) | 32.52-37.01 | -2.0% / -5.9% | -0.2% | 24.6M |
| LRCX | 190.86 (10:05 iex) | -4.5% | 199.79 | 194.46 / 190.59-196.38 | 11.99 (6.0%) | 171.21-221.60 | +4.0% / -11.0% | +12.3% | 13.3M |
