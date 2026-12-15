## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Tuesday 2026-12-15. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,492.56**
- Cash: $111,855.20
- Session P&L so far: -0.05% (new entries are blocked at -3.0%)
- Gross exposure: $20,647 (20% of equity, cap 150%)
- Net exposure: $-20,647 (-20%, cap +/-100%)
- Risk at stake (entry to stop): $1,042 (1.01% of equity, cap 4.0%) — 2.99% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| LYFT | short | 559 | 15.76 | 14.96 | +447 (+5.1%) | -8% | 16.70 | 13.25 |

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
| Ideas you passed on, or the caps dropped | 197 | 55 | 119 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 86 | 31% |
| 35%-40% | 105 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 227 brackets reached target first. Your Brier score is 0.221; saying 33% every time scores 0.221.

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
| LYFT | 14.96 (08:35 sip) | +0.7% | 14.86 | 0.81 (5.5%) | 14.63-18.25 | -10.1% / -10.8% | -10.2% | 11.6M |
| BA | 151.79 (08:49 sip) | +0.4% | 151.17 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 701.81 (08:49 sip) | +0.6% | 697.43 | 11.57 (1.7%) | 686.75-749.82 | -3.5% / -6.7% | -3.3% | 60.9M |
| QQQ | 637.04 (08:49 sip) | +0.8% | 631.80 | 16.04 (2.5%) | 606.23-676.49 | -2.6% / -7.9% | -1.9% | 55.8M |
| IWM | 260.94 (08:52 iex) | +0.4% | 259.87 | 4.69 (1.8%) | 255.28-277.13 | -3.2% / -5.0% | -3.9% | 26.8M |
| DIA | 487.20 (08:49 sip) | +0.4% | 485.31 | 7.20 (1.5%) | 479.40-522.50 | -3.3% / -5.3% | -3.8% | 3.3M |
| TLT | 82.05 (08:49 sip) | -0.4% | 82.34 | 0.77 (0.9%) | 78.92-82.48 | +2.1% / +2.9% | +2.1% | 38.6M |
| GLD | 337.74 (08:49 sip) | +0.7% | 335.36 | 7.69 (2.3%) | 313.96-356.53 | -0.9% / -6.6% | -3.2% | 11.0M |
| USO | 128.85 (08:49 sip) | -0.6% | 129.57 | 4.16 (3.2%) | 126.79-146.56 | -5.8% / -12.2% | -4.4% | 3.0M |
| SMH | 418.10 (08:49 sip) | +0.8% | 414.88 | 22.46 (5.4%) | 393.88-479.96 | -5.7% / -17.4% | -2.0% | 11.3M |
| XLK | 154.42 (08:49 sip) | +0.8% | 153.19 | 5.18 (3.4%) | 148.09-169.31 | -4.2% / -12.2% | -2.6% | 15.6M |
| XLF | 53.85 (08:49 sip) | +0.4% | 53.66 | 0.90 (1.7%) | 53.66-58.81 | -4.4% / -4.5% | -4.6% | 42.2M |
| XLE | 57.71 (09:02 iex) | -1.0% | 58.28 | 1.26 (2.2%) | 58.20-64.69 | -5.6% / -9.3% | -6.7% | 30.9M |
| XLV | 179.71 (08:49 sip) | +0.7% | 178.40 | 3.12 (1.7%) | 176.71-191.33 | -2.2% / -1.3% | -3.7% | 12.5M |
| XLI | 163.11 (08:35 sip) | +0.6% | 162.15 | 3.12 (1.9%) | 155.70-173.03 | -1.9% / -2.9% | -2.9% | 9.2M |
| XLY | 116.70 (08:49 sip) | +1.1% | 115.43 | 2.12 (1.8%) | 112.03-121.82 | -2.0% / -0.9% | -1.6% | 8.4M |
| XLP | 89.10 (08:35 sip) | +0.1% | 89.05 | 1.38 (1.6%) | 88.88-93.75 | -2.4% / -0.0% | -3.7% | 19.4M |
| XLU | 42.27 (08:49 sip) | +0.3% | 42.15 | 0.64 (1.5%) | 41.77-44.91 | -3.1% / -1.8% | -4.6% | 23.3M |
| XLB | 49.27 (08:49 sip) | +0.3% | 49.10 | 1.02 (2.1%) | 48.21-52.96 | -3.5% / -4.1% | -5.1% | 12.6M |
| XLRE | 43.73 (08:40 sip) | +0.4% | 43.54 | 0.60 (1.4%) | 42.40-44.78 | -0.3% / +1.0% | -1.5% | 7.6M |
| XLC | 109.44 (08:25 sip) | +0.5% | 108.85 | 2.50 (2.3%) | 99.75-112.22 | +1.2% / +1.3% | -1.0% | 6.7M |
| KRE | 61.74 (08:45 sip) | +0.3% | 61.55 | 1.41 (2.3%) | 61.51-73.02 | -9.2% / -12.0% | -6.3% | 22.7M |
| XHB | no trade today | - | 98.25 | 2.54 (2.6%) | 96.34-104.66 | -2.9% / -1.6% | -3.8% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 331.51 (09:01 iex) | -0.3% | 332.67 | 6.98 (2.1%) | 331.28-359.50 | -4.7% / -3.8% | -4.8% | 42.6M |
| MSFT | 434.88 (09:00 iex) | +1.6% | 428.19 | 14.96 (3.5%) | 427.95-526.93 | -10.3% / -15.8% | -6.6% | 27.7M |
| NVDA | 123.92 (08:49 sip) | +0.2% | 123.62 | 8.42 (6.8%) | 123.54-171.23 | -13.9% / -32.2% | -5.5% | 335.1M |
| AMZN | 257.45 (09:04 iex) | +1.6% | 253.28 | 7.82 (3.1%) | 235.96-274.00 | -1.0% / -1.3% | -0.8% | 43.3M |
| GOOGL | 268.59 (08:49 sip) | +0.7% | 266.59 | 9.58 (3.6%) | 262.07-301.45 | -5.1% / -12.1% | -7.4% | 37.8M |
| META | 672.00 (08:49 sip) | +2.0% | 659.14 | 26.75 (4.1%) | 558.25-692.65 | +4.8% / +1.0% | +1.4% | 15.3M |
| TSLA | 371.94 (08:49 sip) | +2.6% | 362.57 | 19.05 (5.3%) | 343.60-430.50 | -5.3% / -5.1% | -1.5% | 36.0M |
| AVGO | 354.00 (08:49 sip) | +1.7% | 348.12 | 18.14 (5.2%) | 278.00-369.26 | +6.5% / +4.1% | +12.2% | 32.6M |
| AMD | 412.62 (08:58 iex) | +1.0% | 408.50 | 32.44 (7.9%) | 370.40-555.01 | -8.8% / -19.5% | -4.7% | 35.4M |
| ORCL | 103.84 (08:55 iex) | +5.3% | 98.60 | 5.76 (5.8%) | 92.27-123.14 | -6.5% / -18.1% | +4.0% | 32.9M |
| NFLX | 59.34 (08:49 sip) | -0.1% | 59.41 | 2.11 (3.5%) | 56.56-62.98 | -0.4% / -6.7% | +0.7% | 39.1M |
| CRM | 164.99 (08:35 sip) | +0.3% | 164.50 | 8.47 (5.1%) | 163.75-219.20 | -11.5% / -22.8% | -8.7% | 9.5M |
| JPM | 294.58 (08:49 sip) | +0.2% | 294.09 | 7.32 (2.5%) | 292.86-346.52 | -7.3% / -10.7% | -6.6% | 7.8M |
| GS | 782.01 (08:49 sip) | +0.5% | 778.32 | 23.64 (3.0%) | 768.19-903.64 | -5.3% / -9.9% | -2.9% | 2.6M |
| BAC | 44.47 (08:49 sip) | +0.5% | 44.26 | 1.06 (2.4%) | 44.20-50.56 | -6.7% / -10.8% | -4.9% | 42.0M |
| XOM | 149.75 (08:49 sip) | -1.0% | 151.23 | 3.31 (2.2%) | 150.72-170.25 | -5.8% / -9.9% | -6.7% | 13.9M |
| CVX | 195.50 (08:45 sip) | -0.7% | 196.88 | 4.37 (2.2%) | 196.49-218.22 | -6.2% / -8.4% | -7.1% | 8.0M |
| LLY | 1,368.83 (08:49 sip) | +0.4% | 1,363.35 | 36.70 (2.7%) | 1,341.46-1,475.25 | -2.1% / +2.0% | -4.6% | 3.1M |
| UNH | 341.55 (08:45 sip) | +0.5% | 339.82 | 9.52 (2.8%) | 317.09-412.53 | -3.8% / -10.5% | -5.2% | 8.3M |
| JNJ | 260.46 (08:49 sip) | +0.4% | 259.54 | 6.27 (2.4%) | 253.52-288.81 | -3.4% / -2.6% | -3.1% | 8.3M |
| WMT | 122.62 (08:40 sip) | +0.0% | 122.60 | 2.54 (2.1%) | 122.01-132.93 | -3.7% / +0.1% | -2.3% | 23.9M |
| COST | 1,036.57 (08:49 sip) | +0.0% | 1,036.56 | 18.58 (1.8%) | 1,031.00-1,118.45 | -3.9% / +1.8% | -5.5% | 2.6M |
| HD | 341.62 (07:55 sip) | +0.6% | 339.63 | 7.86 (2.3%) | 328.15-363.36 | -2.4% / +2.9% | -3.6% | 4.9M |
| CAT | 537.00 (08:45 sip) | +0.9% | 532.20 | 20.97 (3.9%) | 508.11-604.67 | -4.7% / -16.7% | -5.6% | 3.5M |
| BA | 151.79 (08:49 sip) | +0.4% | 151.17 | 5.19 (3.4%) | 150.06-177.80 | -8.0% / -13.4% | -8.4% | 7.3M |
| DAL | 83.00 (08:49 sip) | +1.6% | 81.72 | 3.00 (3.7%) | 78.04-88.10 | -1.7% / -1.0% | +1.4% | 5.1M |
| UAL | 110.62 (08:49 sip) | +1.6% | 108.84 | 4.76 (4.4%) | 98.68-114.00 | +2.2% / +2.1% | +6.7% | 4.4M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| NET | 327.68 (09:00 iex) | +5.2% | 311.54 | 26.35 (8.5%) | 265.74-389.00 | -2.8% / -1.1% | -14.0% | 5.5M |
| CMCSA | 26.76 (08:49 sip) | +2.5% | 26.11 | 0.90 (3.4%) | 24.29-27.68 | +2.0% / +9.5% | +3.8% | 30.5M |
| MU | 755.58 (08:53 iex) | +2.2% | 739.65 | 61.41 (8.3%) | 548.13-806.34 | +6.2% / -8.9% | +9.1% | 38.7M |
| MRVL | 150.09 (08:49 sip) | +1.7% | 147.51 | 11.12 (7.5%) | 117.80-165.76 | +1.6% / -21.9% | +0.5% | 28.8M |
| DDOG | 179.00 (08:35 sip) | +1.7% | 176.00 | 12.34 (7.0%) | 149.84-198.80 | +1.4% / -18.3% | +0.8% | 5.9M |
| ZS | 257.95 (08:35 sip) | +1.7% | 253.71 | 18.32 (7.2%) | 180.47-309.58 | +3.6% / +9.9% | -7.4% | 4.1M |
| TFC | 41.81 (07:30 sip) | +1.6% | 41.16 | 1.24 (3.0%) | 41.09-50.18 | -11.0% / -12.6% | -10.0% | 7.8M |
| OKTA | 199.32 (08:35 sip) | +1.5% | 196.33 | 17.76 (9.0%) | 166.80-244.99 | -3.8% / -3.4% | -5.9% | 4.2M |
| PINS | 19.03 (08:49 sip) | -2.9% | 19.60 | 1.30 (6.6%) | 16.30-22.34 | +0.8% / -3.3% | -3.3% | 14.3M |
| PFE | 27.39 (09:03 iex) | -2.0% | 27.96 | 0.62 (2.2%) | 27.31-29.40 | -1.1% / -2.6% | -3.3% | 31.0M |
| SPOT | 608.37 (08:30 sip) | -1.8% | 619.63 | 19.11 (3.1%) | 573.13-657.49 | +0.2% / +6.2% | -3.1% | 1.3M |
| WMB | 68.62 (07:45 sip) | -1.4% | 69.60 | 1.92 (2.8%) | 63.56-74.30 | +1.3% / -0.2% | -3.4% | 7.9M |
| VZ | 48.04 (08:49 sip) | -1.0% | 48.54 | 1.05 (2.2%) | 45.08-49.56 | +2.5% / +5.9% | -0.4% | 20.3M |
| COP | 124.00 (08:49 sip) | -1.0% | 125.27 | 3.43 (2.7%) | 125.25-143.55 | -7.7% / -9.6% | -7.9% | 6.8M |
| CF | 107.19 (08:20 sip) | -1.0% | 108.24 | 3.86 (3.6%) | 106.22-125.00 | -7.4% / -8.0% | -8.1% | 1.9M |
| PSX | 232.17 (08:40 sip) | -0.9% | 234.33 | 7.03 (3.0%) | 230.84-262.34 | -4.6% / -10.6% | -6.3% | 3.6M |
