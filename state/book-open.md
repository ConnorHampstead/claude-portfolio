## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Friday 2026-12-11. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,751.79**
- Cash: $94,978.82
- Session P&L so far: +0.15% (new entries are blocked at -3.0%)
- Gross exposure: $65,256 (63% of equity, cap 150%)
- Net exposure: $+17,603 (+17%, cap +/-100%)
- Risk at stake (entry to stop): $2,583 (2.49% of equity, cap 4.0%) — 1.51% left for new plays
- Slots: 2 open + 3 resting entries of 8 — you may add at most 3 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 473.66 | -300 (-1.7%) | +16% | 468.00 | 507.00 |
| LYFT | short | 559 | 15.76 | 14.81 | +530 (+6.0%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 8 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **LYFT**, opened 2026-12-08 (session 4 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| ABNB | long | 69 | 192.40 | stop | 184.90 | 208.00 | 2026-12-11 |
| TGT | short | 92 | 169.00 | limit | 174.60 | 157.80 | 2026-12-10 |
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

56 closed trades: 18W / 38L, total +2.58R, net $+3,539 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 56 | 20 | 32 | +0.05R |
| The same trades, bracket left alone | 56 | | | +0.06R |
| Ideas you passed on, or the caps dropped | 189 | 54 | 115 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 81 | 32% |
| 35%-40% | 104 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 221 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.223.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AMGN | 473.97 (10:02 iex) | +0.5% | 471.67 | 473.25 / 470.88-474.59 | 12.74 (2.7%) | 432.75-488.53 | +1.3% / +5.3% | -1.2% | 2.7M |
| LYFT | 14.79 (10:05 iex) | -2.8% | 15.22 | 14.96 / 14.63-15.15 | 0.86 (5.6%) | 14.96-18.25 | -8.9% / -8.7% | -10.6% | 11.1M |
| ABNB | 188.84 (10:03 iex) | +2.6% | 184.07 | 189.11 / 186.61-189.89 | 5.61 (3.0%) | 166.00-191.56 | +2.0% / +5.4% | +1.0% | 4.7M |
| TGT | 166.60 (10:04 iex) | +1.0% | 164.99 | 165.33 / 164.55-167.18 | 5.30 (3.2%) | 156.14-180.86 | -2.7% / +2.9% | -6.2% | 4.7M |
| SNPS | 435.49 (10:05 iex) | -1.6% | 442.37 | 439.71 / 430.70-442.71 | 22.26 (5.0%) | 388.69-469.07 | +3.3% / -2.5% | +3.9% | 1.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 703.24 (10:05 iex) | -0.0% | 703.50 | 702.88 / 701.87-706.20 | 14.84 (2.1%) | 686.75-763.04 | -3.4% / -6.2% | -4.8% | 59.1M |
| QQQ | 634.25 (10:05 iex) | +0.3% | 632.60 | 633.65 / 631.78-636.58 | 20.03 (3.2%) | 606.23-694.56 | -3.2% / -8.4% | -5.9% | 55.1M |
| IWM | 263.15 (10:05 iex) | -0.4% | 264.13 | 263.87 / 262.35-264.65 | 5.41 (2.0%) | 256.32-282.20 | -2.6% / -4.1% | -4.5% | 25.8M |
| DIA | 491.93 (10:04 iex) | +0.1% | 491.58 | 490.77 / 490.70-492.95 | 8.66 (1.8%) | 479.40-526.46 | -2.7% / -4.2% | -3.9% | 3.2M |
| TLT | 82.04 (10:05 iex) | +0.6% | 81.55 | 81.87 / 81.72-82.02 | 0.83 (1.0%) | 78.80-82.48 | +1.4% / +2.1% | +2.1% | 38.7M |
| GLD | 338.39 (10:05 iex) | +0.1% | 338.14 | 341.40 / 337.49-341.62 | 9.04 (2.7%) | 313.96-357.76 | -0.6% / -6.3% | -1.4% | 11.6M |
| USO | 127.19 (10:04 iex) | -6.7% | 136.33 | 129.39 / 127.11-129.39 | 4.14 (3.0%) | 132.28-147.02 | -2.0% / -8.1% | -2.7% | 3.0M |
| SMH | 417.06 (10:05 iex) | +0.9% | 413.49 | 416.95 / 413.12-420.07 | 28.31 (6.8%) | 393.88-509.80 | -7.5% / -19.0% | -11.9% | 11.2M |
| XLK | 154.28 (10:05 iex) | +0.1% | 154.20 | 154.22 / 153.46-155.12 | 6.53 (4.2%) | 148.09-175.46 | -4.6% / -12.5% | -7.7% | 15.3M |
| XLF | 54.54 (10:05 iex) | -0.2% | 54.67 | 54.39 / 54.36-54.72 | 1.00 (1.8%) | 54.42-59.08 | -3.4% / -2.7% | -3.4% | 40.3M |
| XLE | 58.98 (10:05 iex) | -4.6% | 61.79 | 59.64 / 58.86-59.75 | 1.14 (1.8%) | 59.55-64.97 | -0.8% / -4.1% | -1.7% | 28.3M |
| XLV | 180.03 (10:05 iex) | +0.2% | 179.64 | 179.80 / 179.41-180.42 | 3.30 (1.8%) | 176.71-191.33 | -2.0% / -0.3% | -1.6% | 12.1M |
| XLI | 163.54 (10:05 iex) | +0.7% | 162.46 | 162.95 / 162.82-163.78 | 3.75 (2.3%) | 155.70-173.03 | -2.1% / -2.9% | -5.7% | 9.1M |
| XLY | 115.74 (10:05 iex) | +1.2% | 114.36 | 115.07 / 114.95-116.17 | 2.58 (2.3%) | 112.03-122.22 | -3.3% / -1.6% | -5.3% | 8.4M |
| XLP | 90.27 (10:05 iex) | +0.4% | 89.91 | 90.10 / 90.05-90.73 | 1.43 (1.6%) | 89.28-93.75 | -1.7% / +1.3% | -2.0% | 19.6M |
| XLU | 42.66 (10:04 iex) | -0.5% | 42.88 | 43.13 / 42.66-43.20 | 0.59 (1.4%) | 42.63-44.91 | -1.9% / +0.1% | -4.0% | 22.0M |
| XLB | 50.12 (10:05 iex) | +0.7% | 49.75 | 49.97 / 49.97-50.40 | 1.13 (2.3%) | 48.21-53.20 | -2.7% / -2.7% | -4.7% | 12.3M |
| XLRE | 43.66 (10:05 iex) | +0.7% | 43.37 | 43.50 / 43.47-43.77 | 0.64 (1.5%) | 42.40-44.78 | -0.9% / +0.9% | -1.2% | 7.3M |
| XLC | 110.04 (10:05 iex) | +0.5% | 109.53 | 110.20 / 109.55-110.56 | 2.72 (2.5%) | 99.75-112.22 | +2.0% / +1.9% | +0.8% | 6.5M |
| KRE | 62.85 (10:05 iex) | -1.4% | 63.75 | 63.35 / 62.60-63.53 | 1.45 (2.3%) | 63.66-73.11 | -7.4% / -9.3% | -4.9% | 20.6M |
| XHB | 101.96 (10:05 iex) | +2.2% | 99.78 | 100.68 / 100.68-102.19 | 2.58 (2.6%) | 96.34-104.66 | -1.6% / +0.1% | -3.2% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 340.09 (10:05 iex) | -0.4% | 341.43 | 341.42 / 339.90-342.35 | 7.73 (2.3%) | 340.56-360.83 | -2.8% / -1.2% | -1.6% | 41.7M |
| MSFT | 438.33 (10:05 iex) | -0.7% | 441.60 | 436.99 / 435.70-440.71 | 16.73 (3.8%) | 440.65-528.64 | -9.1% / -13.7% | -5.5% | 27.2M |
| NVDA | 125.09 (10:05 iex) | -0.4% | 125.57 | 125.34 / 123.88-126.48 | 12.43 (9.9%) | 124.30-171.23 | -14.9% / -32.7% | -16.6% | 366.7M |
| AMZN | 251.65 (10:05 iex) | +0.7% | 249.89 | 251.19 / 250.65-253.94 | 9.14 (3.7%) | 235.96-274.00 | -2.9% / -2.5% | -3.4% | 42.8M |
| GOOGL | 264.53 (10:05 iex) | -2.7% | 271.98 | 266.22 / 262.13-269.40 | 11.02 (4.1%) | 262.53-304.73 | -4.2% / -11.2% | -6.7% | 37.2M |
| META | 669.58 (10:05 iex) | +3.1% | 649.34 | 668.05 / 660.53-677.44 | 27.13 (4.2%) | 558.68-673.42 | +3.9% / -0.9% | +3.5% | 14.7M |
| TSLA | 346.97 (10:04 iex) | -0.3% | 347.87 | 346.00 / 345.33-352.95 | 22.42 (6.4%) | 344.33-430.50 | -10.0% / -9.0% | -18.1% | 35.3M |
| AVGO | 334.31 (10:05 iex) | +3.6% | 322.66 | 329.77 / 329.50-338.00 | 19.35 (6.0%) | 278.00-369.82 | -1.5% / -3.5% | -6.2% | 31.6M |
| AMD | 409.00 (10:04 iex) | +0.4% | 407.45 | 408.31 / 402.69-414.32 | 37.50 (9.2%) | 370.40-594.00 | -11.9% / -21.0% | -16.9% | 38.3M |
| ORCL | 97.56 (10:05 iex) | +0.8% | 96.76 | 96.01 / 95.35-98.44 | 7.01 (7.2%) | 92.27-129.06 | -10.7% / -20.8% | -10.1% | 30.2M |
| NFLX | 59.97 (10:05 iex) | -0.0% | 59.99 | 59.38 / 58.81-60.34 | 1.92 (3.2%) | 56.56-64.30 | +0.3% / -6.1% | +0.4% | 37.1M |
| CRM | 166.85 (10:05 iex) | -1.5% | 169.42 | 167.03 / 165.71-167.69 | 8.79 (5.2%) | 166.85-220.00 | -11.4% / -21.6% | -7.4% | 9.0M |
| JPM | 303.65 (10:05 iex) | +0.2% | 303.18 | 301.35 / 301.00-304.06 | 7.66 (2.5%) | 303.02-347.20 | -5.8% / -8.3% | -5.5% | 7.1M |
| GS | 793.94 (10:04 iex) | +0.4% | 790.64 | 788.00 / 785.79-794.62 | 28.15 (3.6%) | 768.19-925.52 | -5.3% / -8.9% | -6.2% | 2.5M |
| BAC | 45.43 (10:05 iex) | +0.2% | 45.32 | 45.08 / 45.03-45.49 | 1.13 (2.5%) | 45.25-50.71 | -5.6% / -9.3% | -3.9% | 38.4M |
| XOM | 153.00 (10:05 iex) | -5.0% | 161.01 | 154.57 / 152.69-154.75 | 2.92 (1.8%) | 156.67-170.63 | -0.8% / -4.3% | -0.2% | 13.5M |
| CVX | 199.32 (10:05 iex) | -5.1% | 210.08 | 201.33 / 199.06-202.16 | 3.82 (1.8%) | 205.34-218.22 | -0.8% / -2.4% | -1.1% | 7.9M |
| LLY | 1,376.59 (10:05 iex) | +0.5% | 1,369.98 | 1,368.00 / 1,361.00-1,379.39 | 38.02 (2.8%) | 1,341.46-1,475.25 | -2.1% / +3.2% | -1.5% | 3.0M |
| UNH | 342.47 (10:05 iex) | -1.0% | 346.02 | 345.50 / 342.84-346.25 | 11.26 (3.3%) | 317.09-412.53 | -3.7% / -9.1% | -4.1% | 8.0M |
| JNJ | 259.13 (10:05 iex) | +0.8% | 257.19 | 257.58 / 257.04-259.59 | 6.05 (2.4%) | 256.70-288.81 | -5.1% / -3.4% | -2.7% | 8.3M |
| WMT | 125.69 (10:05 iex) | +1.1% | 124.37 | 124.91 / 124.34-126.52 | 2.77 (2.2%) | 123.03-132.93 | -2.6% / +2.2% | -1.1% | 23.6M |
| COST | 1,055.98 (10:04 iex) | -1.0% | 1,066.32 | 1,070.55 / 1,053.19-1,072.98 | 18.64 (1.7%) | 1,053.55-1,118.45 | -1.4% / +5.3% | -2.6% | 2.5M |
| HD | 348.25 (10:05 iex) | +0.9% | 345.15 | 347.86 / 346.32-350.08 | 8.20 (2.4%) | 328.15-363.36 | -0.9% / +5.3% | -2.7% | 5.0M |
| CAT | 530.39 (10:05 iex) | +0.0% | 530.20 | 533.05 / 528.40-536.94 | 24.99 (4.7%) | 508.11-613.57 | -6.2% / -18.6% | -11.1% | 3.4M |
| BA | 160.63 (10:05 iex) | +1.6% | 158.04 | 159.18 / 158.81-160.79 | 5.37 (3.4%) | 155.56-177.80 | -4.8% / -10.2% | -8.9% | 6.6M |
| DAL | 84.39 (10:04 iex) | +5.3% | 80.16 | 83.50 / 83.06-84.83 | 2.94 (3.7%) | 78.04-91.04 | -3.9% / -2.9% | -4.6% | 4.9M |
| UAL | 109.88 (10:05 iex) | +7.6% | 102.15 | 107.88 / 106.97-110.19 | 4.71 (4.6%) | 98.68-117.30 | -4.1% / -4.2% | -6.2% | 4.4M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| LUV | 43.92 (10:05 iex) | +7.3% | 40.94 | 42.89 / 42.65-44.17 | 1.72 (4.2%) | 40.61-47.70 | -10.0% / -6.3% | -13.1% | 4.6M |
| AAL | 12.68 (10:05 iex) | +7.2% | 11.82 | 12.45 / 12.26-12.69 | 0.56 (4.7%) | 11.22-13.96 | -5.8% / -6.7% | -5.8% | 61.4M |
| BIDU | 65.45 (10:04 iex) | +6.3% | 61.57 | 64.22 / 63.90-65.91 | 2.52 (4.1%) | 60.12-78.70 | -7.4% / -18.2% | -6.1% | 3.0M |
| RIVN | 11.54 (10:05 iex) | +4.8% | 11.01 | 11.03 / 11.03-11.57 | 0.68 (6.2%) | 10.28-13.33 | -6.6% / -12.7% | -9.8% | 30.6M |
| CVNA | 77.64 (10:04 iex) | +4.5% | 74.27 | 76.09 / 76.08-77.70 | 3.66 (4.9%) | 62.81-79.00 | +4.4% / +10.5% | +4.5% | 7.9M |
| LULU | 98.22 (10:04 iex) | +4.3% | 94.18 | 95.12 / 94.78-98.30 | 4.72 (5.0%) | 91.44-112.81 | -8.8% / -7.8% | -8.7% | 3.8M |
| SHOP | 152.36 (10:05 iex) | +4.2% | 146.20 | 146.74 / 146.55-152.74 | 8.72 (6.0%) | 122.83-157.27 | +3.6% / -5.1% | +3.7% | 7.7M |
| RBLX | 72.47 (10:04 iex) | +4.0% | 69.66 | 72.23 / 71.01-73.61 | 3.74 (5.4%) | 43.43-71.84 | +25.3% / +34.6% | +22.0% | 10.5M |
| DELL | 305.28 (10:05 iex) | -7.5% | 329.99 | 302.49 / 295.01-311.66 | 33.17 (10.1%) | 265.00-387.49 | -0.6% / -20.4% | -12.3% | 10.2M |
| HAL | 28.48 (10:05 iex) | -5.8% | 30.23 | 29.03 / 28.44-29.13 | 0.96 (3.2%) | 30.04-33.62 | -4.6% / -7.2% | -4.2% | 8.9M |
| MSTR | 60.75 (10:04 iex) | -5.6% | 64.33 | 63.88 / 60.50-64.00 | 7.72 (12.0%) | 60.95-119.65 | -22.1% / -46.0% | -9.3% | 34.0M |
| EOG | 139.92 (10:04 iex) | -5.4% | 147.93 | 140.74 / 138.91-141.12 | 3.36 (2.3%) | 144.83-158.40 | -1.9% / -2.7% | -1.2% | 3.6M |
| PSX | 233.15 (10:04 iex) | -5.2% | 246.03 | 237.85 / 233.15-239.40 | 6.74 (2.7%) | 230.84-265.16 | -0.9% / -6.6% | -2.1% | 3.2M |
| OXY | 49.95 (10:05 iex) | -5.0% | 52.58 | 50.58 / 49.90-50.58 | 1.21 (2.3%) | 52.28-58.73 | -3.9% / -9.2% | -3.9% | 9.3M |
| COP | 128.59 (10:04 iex) | -4.9% | 135.20 | 129.04 / 127.51-129.94 | 3.12 (2.3%) | 131.76-143.55 | -1.4% / -2.4% | -1.7% | 6.3M |
| VLO | 328.44 (10:04 iex) | -4.8% | 345.05 | 335.00 / 328.20-336.52 | 11.05 (3.2%) | 314.01-379.28 | -0.7% / -9.9% | -3.3% | 2.5M |
