## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Wednesday 2026-12-16. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,948.75**
- Cash: $124,136.61
- Session P&L so far: +0.01% (new entries are blocked at -3.0%)
- Gross exposure: $26,074 (25% of equity, cap 150%)
- Net exposure: $-14,302 (-14%, cap +/-100%)
- Risk at stake (entry to stop): $1,558 (1.50% of equity, cap 4.0%) — 2.50% left for new plays
- Slots: 2 open + 1 resting entries of 8 — you may add at most 5 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| BA | short | 82 | 149.78 | 149.80 | -2 (-0.0%) | -12% | 156.10 | 137.23 |
| LYFT | short | 559 | 15.76 | 14.14 | +905 (+10.3%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **BA**, opened 2026-12-15 (session 2 of at most 10), submitted with stop 156.1 and target 137.23, P 35%. Thesis: BA broke under its 155.56 52-week low on a fresh, dated program setback. In the first 35 minutes it held under that level (high 154.00) and fell to 150.06 while SPY and QQQ rallied, so the weakness is BA's own. December tax-loss selling in a stock down 26% YTD adds supply toward 137. Invalidation: After Dec 14: Boeing, the White House or China's commerce ministry announces a firm China order for Boeing aircraft; or GE/Boeing announces the alternative seal design passed validation; or a broker upgrades BA.
- **LYFT**, opened 2026-12-08 (session 7 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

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
| Ideas you passed on, or the caps dropped | 199 | 56 | 119 | -0.08R |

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

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| BA | 150.10 (08:49 sip) | -0.0% | 150.17 | 5.12 (3.4%) | 149.62-177.80 | -8.2% / -13.6% | -8.4% | 7.4M |
| LYFT | 14.13 (08:40 sip) | +0.1% | 14.11 | 0.84 (5.9%) | 13.98-18.25 | -13.9% / -15.1% | -8.4% | 11.6M |
| NET | 346.33 (08:49 sip) | +0.8% | 343.54 | 28.33 (8.2%) | 265.74-389.00 | +6.4% / +9.1% | -8.6% | 5.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 692.61 (08:49 sip) | +0.6% | 688.57 | 11.81 (1.7%) | 686.75-741.32 | -4.3% / -7.7% | -4.9% | 61.3M |
| QQQ | 634.85 (08:49 sip) | +1.3% | 626.53 | 15.54 (2.5%) | 606.23-676.49 | -3.2% / -8.4% | -3.6% | 55.8M |
| IWM | 257.50 (08:49 sip) | +0.4% | 256.57 | 4.75 (1.9%) | 255.28-277.13 | -4.1% / -6.0% | -4.8% | 26.8M |
| DIA | 477.49 (08:49 sip) | -0.0% | 477.56 | 7.31 (1.5%) | 477.44-514.18 | -4.5% / -6.7% | -5.9% | 3.3M |
| TLT | 81.69 (09:04 iex) | -0.8% | 82.33 | 0.76 (0.9%) | 78.92-82.48 | +1.8% / +2.7% | +2.4% | 38.7M |
| GLD | 333.81 (08:49 sip) | -1.6% | 339.13 | 7.53 (2.2%) | 313.96-356.53 | +0.4% / -5.3% | -1.6% | 10.8M |
| USO | 130.86 (08:49 sip) | +2.7% | 127.39 | 4.04 (3.2%) | 126.79-146.56 | -6.9% / -13.5% | -7.1% | 2.9M |
| SMH | 424.35 (08:49 sip) | +3.6% | 409.58 | 20.42 (5.0%) | 393.88-479.96 | -6.3% / -17.7% | -3.2% | 11.1M |
| XLK | 155.04 (08:49 sip) | +2.0% | 152.00 | 4.88 (3.2%) | 148.09-169.31 | -4.5% / -12.4% | -4.7% | 15.5M |
| XLF | 52.79 (08:49 sip) | -0.0% | 52.81 | 0.89 (1.7%) | 52.79-58.03 | -5.5% / -6.0% | -6.3% | 44.2M |
| XLE | 57.40 (08:49 sip) | +0.8% | 56.96 | 1.29 (2.3%) | 56.85-64.57 | -7.2% / -11.2% | -9.1% | 31.9M |
| XLV | 174.50 (08:35 sip) | -0.8% | 175.89 | 2.94 (1.7%) | 175.75-187.21 | -3.3% / -2.7% | -5.0% | 12.8M |
| XLI | 160.01 (08:20 sip) | +0.5% | 159.19 | 3.23 (2.0%) | 155.70-173.03 | -3.5% / -4.6% | -4.5% | 9.2M |
| XLY | 114.59 (04:45 sip) | +0.8% | 113.66 | 2.23 (2.0%) | 112.03-121.82 | -3.3% / -2.4% | -3.0% | 8.2M |
| XLP | 87.40 (08:45 sip) | -0.6% | 87.90 | 1.35 (1.5%) | 87.86-93.75 | -3.4% / -1.5% | -4.4% | 19.3M |
| XLU | 41.85 (08:49 sip) | -0.1% | 41.89 | 0.64 (1.5%) | 41.77-44.91 | -3.5% / -2.5% | -4.2% | 23.8M |
| XLB | no trade today | - | 48.00 | 1.05 (2.2%) | 47.99-52.96 | -5.3% / -6.2% | -6.1% | 12.6M |
| XLRE | 43.57 (07:50 sip) | +0.1% | 43.51 | 0.58 (1.3%) | 42.40-44.78 | -0.3% / +0.8% | -1.3% | 7.6M |
| XLC | 108.19 (07:00 sip) | +0.2% | 108.01 | 2.48 (2.3%) | 99.75-112.22 | +0.4% / +0.5% | -3.4% | 6.7M |
| KRE | 60.39 (08:49 sip) | +0.2% | 60.24 | 1.44 (2.4%) | 60.21-72.25 | -10.3% / -13.6% | -8.2% | 23.9M |
| XHB | 96.06 (08:30 sip) | +0.3% | 95.81 | 2.56 (2.7%) | 95.75-104.66 | -5.0% / -4.0% | -5.2% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 327.80 (08:49 sip) | +0.0% | 327.68 | 6.78 (2.1%) | 327.63-359.50 | -5.8% / -5.2% | -7.4% | 42.0M |
| MSFT | 425.28 (09:03 iex) | +0.7% | 422.28 | 15.06 (3.6%) | 421.42-526.49 | -10.6% / -16.6% | -11.4% | 27.7M |
| NVDA | 121.50 (09:05 iex) | +1.9% | 119.22 | 7.70 (6.5%) | 119.11-171.23 | -15.9% / -33.8% | -8.2% | 333.8M |
| AMZN | 251.43 (09:00 iex) | +0.2% | 250.87 | 8.08 (3.2%) | 235.96-274.00 | -1.8% / -2.2% | -3.3% | 42.7M |
| GOOGL | 263.85 (09:00 iex) | +0.5% | 262.57 | 9.72 (3.7%) | 262.07-301.45 | -6.2% / -13.0% | -7.7% | 37.5M |
| META | 668.50 (09:00 iex) | +1.6% | 657.72 | 27.09 (4.1%) | 558.25-692.65 | +4.3% / +1.0% | -0.4% | 15.4M |
| TSLA | 371.32 (08:49 sip) | +1.4% | 366.18 | 19.18 (5.2%) | 343.60-430.50 | -4.1% / -4.0% | +0.4% | 36.1M |
| AVGO | 363.36 (09:02 iex) | +3.8% | 349.95 | 17.81 (5.1%) | 278.00-369.26 | +6.8% / +4.7% | +12.1% | 32.9M |
| AMD | 442.82 (08:49 sip) | +6.5% | 415.79 | 29.95 (7.2%) | 370.40-555.01 | -6.3% / -17.3% | -0.8% | 34.8M |
| ORCL | 111.28 (08:49 sip) | +2.7% | 108.32 | 6.20 (5.7%) | 92.27-120.90 | +3.2% / -9.5% | +11.5% | 36.8M |
| NFLX | 58.46 (08:49 sip) | -0.2% | 58.57 | 2.07 (3.5%) | 56.56-62.71 | -1.6% / -7.7% | -1.5% | 39.4M |
| CRM | 158.33 (08:49 sip) | -1.7% | 161.10 | 8.12 (5.0%) | 159.56-211.00 | -12.1% / -23.9% | -12.1% | 9.7M |
| JPM | 291.33 (08:49 sip) | +0.3% | 290.41 | 7.28 (2.5%) | 289.28-336.89 | -7.8% / -11.6% | -6.8% | 8.2M |
| GS | 780.00 (08:49 sip) | +0.8% | 773.76 | 22.38 (2.9%) | 768.19-887.79 | -5.2% / -10.2% | -4.0% | 2.5M |
| BAC | 44.22 (08:49 sip) | +0.0% | 44.21 | 1.05 (2.4%) | 43.62-49.82 | -6.2% / -10.6% | -5.0% | 43.5M |
| XOM | 147.66 (08:49 sip) | +0.7% | 146.63 | 3.48 (2.4%) | 146.43-169.47 | -8.1% / -12.5% | -9.9% | 14.0M |
| CVX | 192.99 (08:45 sip) | +0.8% | 191.42 | 4.45 (2.3%) | 191.32-217.83 | -8.3% / -10.8% | -9.9% | 8.2M |
| LLY | 1,333.33 (08:49 sip) | -1.1% | 1,347.48 | 35.21 (2.6%) | 1,341.46-1,451.26 | -2.9% / +0.5% | -5.4% | 3.0M |
| UNH | 325.85 (08:49 sip) | -3.5% | 337.76 | 8.78 (2.6%) | 317.09-397.43 | -3.4% / -10.9% | -6.6% | 8.4M |
| JNJ | 253.41 (08:49 sip) | -0.9% | 255.67 | 6.03 (2.4%) | 253.52-280.32 | -4.4% / -4.1% | -4.5% | 8.4M |
| WMT | 119.40 (08:49 sip) | -0.8% | 120.36 | 2.55 (2.1%) | 120.20-132.93 | -5.2% / -2.0% | -4.5% | 24.0M |
| COST | 1,005.00 (08:49 sip) | -0.7% | 1,011.81 | 18.60 (1.8%) | 1,011.64-1,118.45 | -5.9% / -0.9% | -6.8% | 2.6M |
| HD | 328.00 (08:15 sip) | -0.7% | 330.34 | 7.75 (2.3%) | 328.15-363.36 | -4.8% / -0.3% | -5.2% | 4.8M |
| CAT | 548.50 (08:49 sip) | +3.8% | 528.50 | 20.82 (3.9%) | 508.11-604.67 | -5.0% / -16.5% | -6.2% | 3.4M |
| BA | 150.10 (08:49 sip) | -0.0% | 150.17 | 5.12 (3.4%) | 149.62-177.80 | -8.2% / -13.6% | -8.4% | 7.4M |
| DAL | 79.76 (08:45 sip) | -0.8% | 80.37 | 3.11 (3.9%) | 78.04-87.09 | -2.9% / -2.6% | +1.2% | 5.2M |
| UAL | 107.95 (08:49 sip) | -0.1% | 108.03 | 4.82 (4.5%) | 98.68-114.00 | +1.5% / +1.4% | +6.9% | 4.3M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| STLD | 220.36 (08:35 sip) | +7.2% | 205.60 | 8.12 (3.9%) | 203.66-233.54 | -6.0% / -11.1% | -7.5% | 1.0M |
| ARM | 166.10 (08:49 sip) | +6.2% | 156.44 | 11.56 (7.4%) | 143.55-191.65 | -5.7% / -21.5% | +2.0% | 5.7M |
| TER | 231.17 (08:40 sip) | +6.1% | 217.92 | 15.86 (7.3%) | 190.91-260.50 | -4.1% / -21.3% | -1.6% | 3.3M |
| KLAC | 140.75 (08:49 sip) | +6.1% | 132.71 | 8.28 (6.2%) | 122.39-156.90 | -6.1% / -14.0% | -5.0% | 12.5M |
| STX | 540.00 (08:49 sip) | +5.7% | 510.69 | 39.27 (7.7%) | 432.04-614.00 | -2.3% / -13.9% | -0.6% | 4.0M |
| LRCX | 180.26 (08:49 sip) | +5.2% | 171.27 | 12.31 (7.2%) | 171.21-221.60 | -11.7% / -25.6% | -9.4% | 13.0M |
| MU | 782.10 (09:02 iex) | +5.2% | 743.26 | 57.94 (7.8%) | 548.13-806.34 | +6.6% / -7.8% | +11.7% | 39.5M |
| MRVL | 156.52 (08:49 sip) | +4.9% | 149.16 | 10.45 (7.0%) | 117.80-165.76 | +2.6% / -20.0% | +1.6% | 28.6M |
| TTD | 13.59 (08:49 sip) | -4.0% | 14.15 | 0.85 (6.0%) | 13.29-16.28 | -3.1% / +3.1% | -7.8% | 16.7M |
| MSTR | 55.44 (08:49 sip) | -2.3% | 56.76 | 6.25 (11.0%) | 56.59-103.76 | -24.2% / -49.7% | -11.9% | 35.2M |
| NEM | 100.84 (08:49 sip) | -2.1% | 103.05 | 4.17 (4.0%) | 93.66-115.23 | -2.9% / -7.4% | -7.5% | 7.4M |
| CB | 343.00 (08:35 sip) | -1.8% | 349.11 | 6.00 (1.7%) | 348.97-382.54 | -5.8% / -3.8% | -7.6% | 1.9M |
| AZN | 174.25 (08:40 sip) | -1.7% | 177.31 | 3.37 (1.9%) | 174.03-191.07 | -3.0% / -0.0% | -5.8% | 2.0M |
| DIS | 126.62 (09:04 iex) | -1.6% | 128.72 | 2.52 (2.0%) | 115.23-133.35 | +1.8% / +9.5% | -2.5% | 13.3M |
| CNC | 57.93 (08:30 sip) | -1.6% | 58.88 | 2.56 (4.4%) | 58.24-74.11 | -8.2% / -12.4% | -4.3% | 5.2M |
| COIN | 88.89 (08:49 sip) | -1.6% | 90.30 | 7.50 (8.3%) | 88.85-121.61 | -12.2% / -33.5% | -8.5% | 10.7M |
