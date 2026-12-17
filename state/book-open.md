## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-17. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,439.21**
- Cash: $124,136.61
- Session P&L so far: -0.25% (new entries are blocked at -3.0%)
- Gross exposure: $26,583 (26% of equity, cap 150%)
- Net exposure: $-14,811 (-14%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.51% of equity, cap 4.0%) — 2.49% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 152.44 | -218 (-1.8%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.66 | +612 (+6.9%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 3 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 8 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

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
| Ideas you passed on, or the caps dropped | 206 | 60 | 121 | -0.05R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 4 | 75% |
| 30%-35% | 91 | 34% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 234 brackets reached target first. Your Brier score is 0.225; saying 34% every time scores 0.225. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| BA | 152.44 (10:05 iex) | +1.3% | 150.52 | 150.80 / 150.00-152.84 | 4.86 (3.2%) | 147.97-177.80 | -7.6% / -13.0% | -7.3% | 7.7M |
| LYFT | 14.66 (10:05 iex) | +1.3% | 14.48 | 14.62 / 14.37-14.70 | 0.78 (5.4%) | 13.82-18.25 | -11.0% / -12.7% | -8.1% | 11.6M |
| NET | 362.24 (10:03 iex) | +3.9% | 348.51 | 358.27 / 353.85-366.36 | 28.08 (8.1%) | 265.74-389.00 | +6.9% / +10.7% | -0.3% | 6.0M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 711.12 (10:05 iex) | +2.2% | 696.15 | 704.91 / 704.86-711.53 | 10.92 (1.6%) | 686.75-741.32 | -3.1% / -6.4% | -3.9% | 60.9M |
| QQQ | 657.94 (10:05 iex) | +3.0% | 638.94 | 650.66 / 650.19-658.23 | 14.47 (2.3%) | 606.23-676.49 | -1.1% / -6.2% | -2.3% | 55.5M |
| IWM | 262.85 (10:05 iex) | +1.7% | 258.54 | 260.53 / 260.26-262.89 | 4.40 (1.7%) | 255.28-277.13 | -3.2% / -5.1% | -4.7% | 26.7M |
| DIA | 484.67 (10:00 iex) | +1.1% | 479.43 | 481.57 / 481.57-485.02 | 6.67 (1.4%) | 475.61-514.18 | -3.8% / -6.2% | -5.5% | 3.3M |
| TLT | 80.73 (10:05 iex) | -1.1% | 81.64 | 80.92 / 80.66-80.98 | 0.75 (0.9%) | 79.49-82.48 | +0.8% / +1.7% | +0.7% | 39.3M |
| GLD | 335.37 (10:04 iex) | +0.1% | 335.09 | 335.74 / 335.32-336.62 | 7.06 (2.1%) | 313.96-352.91 | -0.6% / -6.2% | -5.0% | 10.9M |
| USO | 135.67 (10:04 iex) | +2.5% | 132.34 | 135.84 / 135.61-136.12 | 4.09 (3.1%) | 126.79-146.56 | -3.0% / -9.9% | -3.6% | 2.9M |
| SMH | 456.18 (10:04 iex) | +5.5% | 432.29 | 447.93 / 447.86-457.09 | 19.97 (4.6%) | 393.88-479.96 | -0.8% / -12.4% | -0.8% | 11.1M |
| XLK | 162.38 (10:05 iex) | +3.7% | 156.54 | 160.66 / 160.50-162.51 | 4.65 (3.0%) | 148.09-169.31 | -1.5% / -9.3% | -2.7% | 15.4M |
| XLF | 53.70 (10:05 iex) | +1.0% | 53.17 | 53.38 / 53.34-53.74 | 0.85 (1.6%) | 52.49-57.56 | -4.5% / -5.3% | -5.4% | 44.3M |
| XLE | 58.13 (10:04 iex) | +1.6% | 57.19 | 57.91 / 57.71-58.35 | 1.22 (2.1%) | 56.71-64.23 | -6.3% / -10.7% | -9.0% | 32.1M |
| XLV | 176.47 (10:05 iex) | +0.1% | 176.34 | 176.82 / 175.98-177.17 | 2.97 (1.7%) | 173.55-186.54 | -2.8% / -2.6% | -4.1% | 12.8M |
| XLI | 162.99 (10:05 iex) | +1.8% | 160.12 | 161.22 / 161.19-162.93 | 2.96 (1.8%) | 155.70-173.03 | -2.8% / -3.9% | -5.0% | 9.4M |
| XLY | 114.83 (10:04 iex) | +1.3% | 113.33 | 113.92 / 113.81-115.03 | 2.02 (1.8%) | 112.03-121.82 | -3.4% / -2.7% | -2.9% | 8.2M |
| XLP | 87.54 (10:05 iex) | -0.2% | 87.72 | 87.05 / 87.02-87.81 | 1.38 (1.6%) | 86.93-93.75 | -3.4% / -1.8% | -4.0% | 19.3M |
| XLU | 42.50 (10:04 iex) | +1.3% | 41.96 | 42.05 / 41.98-42.51 | 0.64 (1.5%) | 41.67-44.91 | -3.2% / -2.3% | -4.0% | 23.7M |
| XLB | 48.11 (10:04 iex) | +0.4% | 47.94 | 48.05 / 47.90-48.14 | 0.98 (2.0%) | 47.34-52.96 | -5.1% / -6.2% | -7.4% | 12.7M |
| XLRE | 44.08 (10:04 iex) | +0.7% | 43.76 | 43.52 / 43.52-44.12 | 0.57 (1.3%) | 42.40-44.78 | +0.3% / +1.2% | -1.0% | 7.6M |
| XLC | 110.30 (10:05 iex) | +1.4% | 108.80 | 109.56 / 109.28-110.58 | 2.31 (2.1%) | 99.75-112.22 | +0.9% / +1.3% | -2.3% | 6.7M |
| KRE | 61.38 (10:05 iex) | +1.4% | 60.54 | 60.95 / 60.87-61.49 | 1.42 (2.3%) | 59.88-71.25 | -9.2% / -13.0% | -7.1% | 25.3M |
| XHB | 95.34 (10:03 iex) | -0.2% | 95.50 | 94.68 / 94.41-95.34 | 2.33 (2.4%) | 94.63-104.66 | -5.2% / -4.3% | -7.9% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 327.07 (10:05 iex) | +0.2% | 326.57 | 326.20 / 324.96-327.60 | 6.33 (1.9%) | 323.20-359.50 | -5.8% / -5.5% | -7.3% | 42.9M |
| MSFT | 436.19 (10:05 iex) | +3.3% | 422.29 | 430.96 / 430.91-437.02 | 14.27 (3.4%) | 418.67-526.49 | -9.8% / -16.3% | -7.8% | 27.9M |
| NVDA | 133.56 (10:05 iex) | +8.3% | 123.28 | 130.40 / 130.35-135.08 | 7.13 (5.8%) | 118.25-171.23 | -12.1% / -30.6% | -7.2% | 329.1M |
| AMZN | 258.09 (10:05 iex) | +3.1% | 250.29 | 254.80 / 253.87-257.65 | 7.36 (2.9%) | 235.96-274.00 | -1.9% / -2.4% | -2.8% | 43.3M |
| GOOGL | 275.38 (10:05 iex) | +3.5% | 266.00 | 270.94 / 270.91-276.21 | 9.11 (3.4%) | 259.00-301.45 | -4.7% / -11.3% | -5.9% | 37.6M |
| META | 706.63 (10:04 iex) | +4.2% | 677.91 | 692.03 / 687.50-712.02 | 25.68 (3.8%) | 558.25-692.65 | +7.0% / +4.3% | +4.2% | 15.4M |
| TSLA | 378.82 (10:05 iex) | +4.2% | 363.56 | 373.05 / 371.08-381.02 | 18.16 (5.0%) | 343.60-430.50 | -4.6% / -4.6% | +4.2% | 36.3M |
| AVGO | 381.13 (10:05 iex) | +5.7% | 360.68 | 369.94 / 368.00-382.71 | 17.47 (4.8%) | 278.00-369.26 | +9.8% / +8.0% | +14.0% | 33.5M |
| AMD | 486.21 (10:05 iex) | +7.0% | 454.45 | 472.99 / 471.92-487.80 | 30.08 (6.6%) | 370.40-555.01 | +3.0% / -8.9% | +3.8% | 34.5M |
| ORCL | 119.13 (10:05 iex) | +6.0% | 112.42 | 116.84 / 116.49-119.75 | 6.12 (5.4%) | 92.27-118.70 | +7.2% / -5.6% | +13.2% | 38.4M |
| NFLX | 59.56 (10:05 iex) | -0.1% | 59.60 | 59.88 / 59.41-60.09 | 1.98 (3.3%) | 56.56-62.71 | +0.1% / -5.8% | -0.6% | 40.2M |
| CRM | 157.81 (10:04 iex) | +0.9% | 156.33 | 157.16 / 155.82-158.35 | 7.83 (5.0%) | 153.09-199.83 | -13.5% / -25.5% | -10.3% | 9.8M |
| JPM | 296.35 (10:04 iex) | +1.5% | 292.01 | 295.06 / 293.83-296.62 | 6.94 (2.4%) | 288.09-330.09 | -6.7% / -10.9% | -6.6% | 8.3M |
| GS | 811.39 (10:05 iex) | +2.3% | 792.94 | 808.99 / 804.06-813.62 | 21.75 (2.7%) | 768.19-886.25 | -2.4% / -7.8% | -2.9% | 2.5M |
| BAC | 45.20 (10:05 iex) | +0.9% | 44.78 | 45.30 / 45.06-45.43 | 1.02 (2.3%) | 43.55-49.15 | -4.6% / -9.1% | -3.6% | 44.8M |
| XOM | 148.85 (10:05 iex) | +1.3% | 146.90 | 148.66 / 148.03-150.02 | 3.41 (2.3%) | 145.68-166.96 | -7.3% / -12.1% | -10.0% | 14.4M |
| CVX | 195.17 (10:04 iex) | +1.2% | 192.81 | 195.22 / 194.45-196.28 | 4.30 (2.2%) | 190.45-217.83 | -7.1% / -10.1% | -9.2% | 8.3M |
| LLY | 1,320.26 (10:05 iex) | -0.8% | 1,331.11 | 1,320.18 / 1,316.01-1,330.00 | 34.15 (2.6%) | 1,320.00-1,451.26 | -3.8% / -1.0% | -5.4% | 3.1M |
| UNH | 342.72 (10:05 iex) | +1.1% | 338.88 | 338.08 / 337.17-342.40 | 9.17 (2.7%) | 317.09-385.05 | -2.4% / -10.4% | -5.8% | 8.3M |
| JNJ | 250.16 (10:05 iex) | -1.3% | 253.50 | 252.52 / 250.31-252.69 | 5.94 (2.3%) | 251.34-279.88 | -4.8% / -4.9% | -4.9% | 8.5M |
| WMT | 118.98 (10:05 iex) | -0.4% | 119.43 | 118.36 / 118.28-119.06 | 2.52 (2.1%) | 119.00-132.93 | -5.6% / -2.9% | -5.2% | 24.2M |
| COST | 1,013.31 (10:04 iex) | -0.0% | 1,013.51 | 1,010.24 / 1,008.34-1,015.37 | 19.38 (1.9%) | 997.06-1,118.45 | -5.4% / -0.9% | -6.3% | 2.5M |
| HD | 324.87 (10:05 iex) | -1.1% | 328.54 | 324.93 / 323.23-327.76 | 7.20 (2.2%) | 325.59-363.36 | -5.2% / -1.1% | -6.3% | 4.8M |
| CAT | 564.57 (10:05 iex) | +3.7% | 544.63 | 558.55 / 558.00-564.56 | 20.29 (3.7%) | 508.11-604.67 | -1.9% / -13.0% | -5.3% | 3.5M |
| BA | 152.44 (10:05 iex) | +1.3% | 150.52 | 150.80 / 150.00-152.84 | 4.86 (3.2%) | 147.97-177.80 | -7.6% / -13.0% | -7.3% | 7.7M |
| DAL | 79.44 (10:05 iex) | +0.1% | 79.40 | 79.12 / 78.73-79.53 | 2.86 (3.6%) | 78.04-87.09 | -3.8% / -3.7% | -3.3% | 5.3M |
| UAL | 104.81 (10:04 iex) | +0.1% | 104.75 | 104.07 / 103.80-105.13 | 4.59 (4.4%) | 98.68-114.00 | -1.5% / -1.6% | -1.5% | 4.2M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| MRNA | 261.17 (10:05 iex) | +18.3% | 220.83 | 262.20 / 241.57-262.50 | 16.22 (7.3%) | 189.98-271.39 | -4.4% / -3.0% | -11.8% | 8.7M |
| ARM | 188.66 (10:05 iex) | +10.5% | 170.79 | 181.90 / 181.22-191.10 | 11.36 (6.6%) | 143.55-191.65 | +3.3% / -13.1% | +6.0% | 5.8M |
| HOOD | 70.41 (10:05 iex) | +9.0% | 64.60 | 67.44 / 67.02-70.39 | 3.87 (6.0%) | 61.26-75.87 | -5.8% / -21.8% | -13.1% | 19.7M |
| MSTR | 58.45 (10:04 iex) | +9.0% | 53.63 | 56.70 / 56.42-58.74 | 5.85 (10.9%) | 51.65-95.51 | -26.3% / -51.6% | -23.5% | 36.2M |
| STX | 616.39 (10:04 iex) | +8.6% | 567.56 | 605.50 / 604.37-623.05 | 39.88 (7.0%) | 432.04-614.00 | +7.9% / -3.5% | +5.5% | 4.0M |
| VRT | 194.34 (10:05 iex) | +7.3% | 181.13 | 190.75 / 190.23-194.41 | 11.57 (6.4%) | 160.03-211.97 | -0.7% / -10.0% | -2.1% | 6.1M |
| DELL | 346.17 (10:04 iex) | +7.3% | 322.70 | 337.40 / 336.50-348.10 | 24.23 (7.5%) | 265.00-387.49 | -0.7% / -18.2% | -8.8% | 10.3M |
| WDC | 372.81 (10:05 iex) | +7.2% | 347.80 | 366.64 / 366.27-376.00 | 22.88 (6.6%) | 244.64-348.88 | +14.1% / +6.0% | +10.4% | 6.7M |
| STLD | 200.64 (10:04 iex) | -4.1% | 209.19 | 208.30 / 198.00-208.62 | 7.77 (3.7%) | 203.66-233.54 | -4.0% / -9.3% | -7.1% | 1.1M |
| ACN | 214.03 (10:05 iex) | -3.1% | 220.90 | 227.11 / 212.01-227.11 | 11.12 (5.0%) | 213.08-265.05 | -6.3% / -7.5% | -9.4% | 5.1M |
| SPOT | 595.48 (10:04 iex) | -2.8% | 612.50 | 600.00 / 591.09-601.90 | 17.55 (2.9%) | 573.13-657.49 | -1.1% / +4.0% | -5.5% | 1.3M |
| DOCU | 78.87 (10:04 iex) | -2.5% | 80.90 | 80.00 / 78.43-81.25 | 4.61 (5.7%) | 74.15-93.34 | +0.3% / +1.9% | -4.1% | 3.2M |
| APP | 437.69 (10:05 iex) | -2.3% | 448.21 | 456.65 / 435.58-458.30 | 26.87 (6.0%) | 346.17-463.00 | +9.9% / +29.8% | +2.6% | 5.1M |
| CMCSA | 25.00 (10:04 iex) | -2.3% | 25.59 | 25.13 / 25.00-25.30 | 0.93 (3.6%) | 24.29-27.68 | -0.1% / +6.5% | -5.8% | 30.3M |
| CMG | 34.67 (10:05 iex) | -2.2% | 35.46 | 34.66 / 34.15-34.93 | 1.44 (4.0%) | 35.08-41.03 | -6.0% / +3.4% | -13.1% | 15.7M |
| ETSY | 72.74 (10:05 iex) | -2.0% | 74.21 | 74.27 / 72.51-74.27 | 3.71 (5.0%) | 71.01-86.92 | -5.8% / -10.9% | -8.1% | 2.9M |
