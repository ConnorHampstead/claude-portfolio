## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Thursday 2026-12-10. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,585.87**
- Cash: $86,883.62
- Session P&L so far: -0.15% (new entries are blocked at -3.0%)
- Gross exposure: $60,402 (58% of equity, cap 150%)
- Net exposure: $+12,256 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $2,574 (2.48% of equity, cap 4.0%) — 1.52% left for new plays
- Slots: 3 open + 2 resting entries of 8 — you may add at most 3 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 472.50 | -342 (-2.0%) | +16% | 468.00 | 507.00 |
| DOCU | long | 99 | 86.94 | 83.00 | -390 (-4.5%) | +8% | 81.80 | 97.40 |
| LYFT | short | 559 | 15.76 | 15.25 | +285 (+3.2%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 7 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **DOCU**, opened 2026-12-09 (session 2 of at most 10), submitted with stop 81.8 and target 97.4, P 37%. Thesis: Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension. Invalidation: DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.
- **LYFT**, opened 2026-12-08 (session 3 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| TGT | short | 92 | 169.00 | limit | 174.60 | 157.80 | 2026-12-10 |
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

55 closed trades: 18W / 37L, total +3.57R, net $+4,050 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 55 | 20 | 31 | +0.06R |
| The same trades, bracket left alone | 54 | | | +0.09R |
| Ideas you passed on, or the caps dropped | 181 | 53 | 111 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 78 | 33% |
| 35%-40% | 102 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 215 brackets reached target first. Your Brier score is 0.224; saying 34% every time scores 0.224.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |
| LOW | short | stop | -0.67R | $-343 | 37% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AMGN | 472.63 (10:05 iex) | -1.9% | 481.92 | 473.68 / 471.59-480.10 | 12.51 (2.6%) | 432.75-488.53 | +3.5% / +7.8% | -0.1% | 2.7M |
| DOCU | 83.26 (10:00 iex) | -1.3% | 84.32 | 83.70 / 82.95-84.72 | 4.88 (5.8%) | 74.15-93.34 | +5.1% / +7.9% | +4.0% | 3.1M |
| LYFT | 15.27 (10:04 iex) | -3.1% | 15.76 | 15.63 / 15.25-15.73 | 0.86 (5.5%) | 14.96-18.25 | -6.3% / -5.4% | -9.5% | 11.0M |
| TGT | 165.50 (10:04 iex) | -3.7% | 171.77 | 166.00 / 165.21-168.00 | 5.12 (3.0%) | 156.14-180.86 | +1.4% / +7.3% | -2.5% | 4.6M |
| SNPS | 456.00 (10:04 iex) | -0.3% | 457.33 | 453.35 / 444.40-460.99 | 22.43 (4.9%) | 388.69-470.21 | +6.5% / +0.8% | +7.0% | 1.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 718.38 (10:05 iex) | -0.9% | 724.75 | 717.96 / 717.85-725.58 | 14.94 (2.1%) | 686.75-763.04 | -0.8% / -3.5% | -1.9% | 57.6M |
| QQQ | 650.43 (10:05 iex) | -0.5% | 653.69 | 646.71 / 646.56-657.37 | 20.49 (3.1%) | 606.23-695.57 | -0.4% / -5.7% | -1.9% | 54.4M |
| IWM | 267.86 (10:05 iex) | -1.7% | 272.44 | 269.70 / 267.83-270.51 | 5.37 (2.0%) | 256.32-283.72 | +0.2% / -1.1% | -1.6% | 25.0M |
| DIA | 499.30 (10:03 iex) | -1.6% | 507.60 | 501.62 / 499.30-505.13 | 8.48 (1.7%) | 479.40-526.46 | +0.2% / -1.1% | -1.0% | 3.1M |
| TLT | 81.18 (10:05 iex) | +0.1% | 81.07 | 81.13 / 80.86-81.17 | 0.82 (1.0%) | 78.80-82.48 | +0.9% / +1.7% | +1.6% | 37.6M |
| GLD | 343.17 (10:05 iex) | -2.7% | 352.71 | 346.72 / 343.07-347.56 | 8.43 (2.4%) | 313.96-369.38 | +3.3% / -2.5% | +5.2% | 11.3M |
| USO | 137.63 (10:05 iex) | +0.3% | 137.22 | 138.16 / 137.80-138.67 | 4.21 (3.1%) | 132.28-147.02 | -1.6% / -7.6% | -5.7% | 3.1M |
| SMH | 431.02 (10:05 iex) | -1.1% | 435.76 | 428.28 / 427.33-438.98 | 28.79 (6.6%) | 393.88-516.65 | -3.6% / -15.2% | -4.3% | 11.5M |
| XLK | 160.05 (10:05 iex) | -0.5% | 160.87 | 158.80 / 158.80-162.06 | 6.58 (4.1%) | 148.09-176.49 | -1.1% / -9.2% | -2.0% | 15.2M |
| XLF | 55.63 (10:05 iex) | -1.0% | 56.20 | 55.73 / 55.66-56.27 | 0.98 (1.7%) | 54.42-59.08 | -1.0% / +0.1% | -1.8% | 39.0M |
| XLE | 62.10 (10:05 iex) | -1.1% | 62.82 | 62.68 / 62.08-62.89 | 1.13 (1.8%) | 59.55-64.97 | +0.7% / -2.5% | -1.3% | 28.0M |
| XLV | 180.80 (10:05 iex) | -1.6% | 183.81 | 182.25 / 180.63-183.35 | 3.29 (1.8%) | 176.71-191.33 | -0.0% / +2.2% | -0.0% | 12.0M |
| XLI | 164.97 (10:05 iex) | -2.1% | 168.58 | 166.42 / 165.03-166.92 | 3.67 (2.2%) | 155.70-173.03 | +1.3% / +0.7% | -1.3% | 8.7M |
| XLY | 115.72 (10:05 iex) | -0.8% | 116.71 | 115.81 / 115.54-116.70 | 2.68 (2.3%) | 112.03-122.22 | -1.6% / +0.5% | -3.8% | 8.3M |
| XLP | 89.94 (10:05 iex) | -1.6% | 91.39 | 90.56 / 89.94-90.97 | 1.44 (1.6%) | 89.28-93.75 | -0.2% / +3.2% | -0.3% | 19.3M |
| XLU | 43.14 (10:05 iex) | -1.3% | 43.72 | 43.40 / 43.12-43.52 | 0.59 (1.4%) | 42.63-44.91 | -0.1% / +2.3% | -1.8% | 21.6M |
| XLB | 50.58 (10:05 iex) | -2.3% | 51.78 | 50.99 / 50.58-51.22 | 1.06 (2.1%) | 48.21-53.20 | +0.9% / +1.3% | +0.4% | 11.6M |
| XLRE | 43.72 (10:04 iex) | -1.1% | 44.20 | 44.01 / 43.72-44.15 | 0.63 (1.4%) | 42.40-44.78 | +0.9% / +2.9% | +0.9% | 7.1M |
| XLC | 111.18 (10:05 iex) | -0.1% | 111.34 | 111.07 / 110.72-111.98 | 2.83 (2.5%) | 99.75-112.22 | +3.7% / +3.5% | +0.7% | 6.4M |
| KRE | 64.69 (10:05 iex) | -0.7% | 65.15 | 64.61 / 64.45-65.04 | 1.50 (2.3%) | 64.26-73.11 | -6.0% / -7.5% | -4.8% | 19.9M |
| XHB | 101.25 (10:04 iex) | -2.4% | 103.70 | 102.51 / 101.20-102.75 | 2.51 (2.4%) | 96.34-104.66 | +2.1% / +4.1% | +1.4% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 349.70 (10:05 iex) | -0.7% | 352.27 | 348.20 / 346.90-351.78 | 7.54 (2.1%) | 340.56-360.83 | +0.1% / +2.0% | +0.4% | 41.5M |
| MSFT | 456.74 (10:05 iex) | -0.3% | 457.89 | 452.72 / 452.72-463.36 | 17.13 (3.7%) | 446.13-533.73 | -6.5% / -10.8% | -3.9% | 27.4M |
| NVDA | 130.02 (10:05 iex) | -2.1% | 132.82 | 130.74 / 129.83-132.89 | 12.76 (9.6%) | 124.30-177.26 | -11.4% / -29.6% | -12.5% | 370.2M |
| AMZN | 255.77 (10:05 iex) | -0.7% | 257.55 | 254.77 / 253.69-258.53 | 9.71 (3.8%) | 235.96-274.87 | -0.2% / +0.5% | -1.9% | 42.9M |
| GOOGL | 279.32 (10:05 iex) | -1.1% | 282.54 | 279.37 / 277.70-282.29 | 11.81 (4.2%) | 262.53-304.73 | -0.8% / -8.2% | -3.0% | 36.7M |
| META | 664.70 (10:05 iex) | +2.1% | 651.17 | 656.61 / 654.50-673.42 | 27.39 (4.2%) | 558.68-669.30 | +4.3% / -0.9% | +0.8% | 14.7M |
| TSLA | 357.49 (10:05 iex) | +2.4% | 349.02 | 349.35 / 348.86-362.36 | 22.86 (6.5%) | 344.33-430.50 | -10.2% / -8.7% | -17.8% | 35.1M |
| AVGO | 336.96 (10:05 iex) | +6.5% | 316.37 | 323.92 / 323.32-345.54 | 18.99 (6.0%) | 278.00-369.82 | -3.7% / -5.6% | -7.0% | 30.4M |
| AMD | 435.60 (10:05 iex) | -0.5% | 437.85 | 430.04 / 427.75-446.50 | 40.51 (9.3%) | 370.40-594.00 | -6.8% / -15.7% | -4.3% | 39.3M |
| ORCL | 101.42 (10:05 iex) | +2.1% | 99.35 | 99.07 / 99.00-103.84 | 7.07 (7.1%) | 92.27-130.77 | -9.6% / -19.2% | -7.3% | 30.4M |
| NFLX | 60.75 (10:05 iex) | +1.4% | 59.94 | 59.61 / 59.21-61.26 | 1.94 (3.2%) | 56.56-64.56 | -0.2% / -6.5% | -0.4% | 36.8M |
| CRM | 172.47 (10:05 iex) | -1.3% | 174.77 | 172.40 / 171.62-174.43 | 9.15 (5.2%) | 167.88-220.00 | -9.8% / -19.5% | -9.1% | 8.7M |
| JPM | 310.69 (10:04 iex) | -0.6% | 312.69 | 310.00 / 309.02-315.30 | 7.56 (2.4%) | 305.38-347.20 | -3.5% / -5.5% | -3.8% | 6.9M |
| GS | 811.43 (10:03 iex) | -0.6% | 816.21 | 803.50 / 803.00-824.82 | 29.04 (3.6%) | 768.19-926.99 | -3.0% / -6.2% | -3.6% | 2.5M |
| BAC | 46.32 (10:05 iex) | -0.3% | 46.44 | 45.90 / 45.81-46.91 | 1.11 (2.4%) | 45.95-50.71 | -3.7% / -7.4% | -3.6% | 36.9M |
| XOM | 161.81 (10:05 iex) | -0.9% | 163.31 | 162.80 / 161.69-163.64 | 2.91 (1.8%) | 156.67-170.63 | +0.5% / -2.9% | +0.2% | 13.6M |
| CVX | 210.51 (10:05 iex) | -0.9% | 212.37 | 212.27 / 210.31-213.34 | 3.74 (1.8%) | 205.34-218.22 | +0.3% / -1.2% | -1.5% | 7.8M |
| LLY | 1,388.44 (10:05 iex) | -1.4% | 1,407.69 | 1,396.50 / 1,383.61-1,413.88 | 37.40 (2.7%) | 1,341.46-1,475.25 | +0.4% / +6.4% | -0.2% | 2.9M |
| UNH | 351.65 (10:05 iex) | -2.2% | 359.68 | 358.30 / 351.12-359.23 | 12.32 (3.4%) | 317.09-412.53 | -0.7% / -5.6% | +0.8% | 7.8M |
| JNJ | 260.06 (10:05 iex) | -2.4% | 266.58 | 264.31 / 260.14-265.40 | 5.92 (2.2%) | 262.61-288.81 | -2.1% / +0.0% | -0.4% | 8.1M |
| WMT | 123.87 (10:05 iex) | -1.9% | 126.22 | 124.91 / 123.92-125.69 | 2.87 (2.3%) | 123.27-133.19 | -1.4% / +3.9% | -0.3% | 23.6M |
| COST | 1,072.52 (10:03 iex) | -0.8% | 1,081.25 | 1,073.00 / 1,072.19-1,082.97 | 18.08 (1.7%) | 1,042.07-1,118.45 | +0.0% / +7.2% | -0.8% | 2.5M |
| HD | 342.71 (10:05 iex) | -2.3% | 350.62 | 349.25 / 342.33-349.25 | 8.12 (2.3%) | 328.15-363.36 | +0.7% / +7.4% | -1.0% | 4.9M |
| CAT | 539.27 (10:05 iex) | -6.2% | 574.87 | 551.50 / 537.67-555.89 | 24.14 (4.2%) | 508.11-613.57 | +1.0% / -12.5% | -1.9% | 3.3M |
| BA | 158.33 (10:05 iex) | -2.5% | 162.40 | 160.75 / 158.26-160.87 | 5.38 (3.3%) | 155.56-177.80 | -2.6% / -8.1% | -6.1% | 6.5M |
| DAL | 81.85 (10:04 iex) | -0.4% | 82.14 | 80.97 / 80.72-82.21 | 2.90 (3.5%) | 78.04-92.10 | -2.2% / -0.6% | -0.7% | 5.0M |
| UAL | 105.67 (10:04 iex) | -0.6% | 106.32 | 104.88 / 104.01-106.22 | 4.56 (4.3%) | 98.68-119.79 | -0.9% / -0.5% | -0.6% | 4.5M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SNOW | 304.85 (10:05 iex) | +4.3% | 292.24 | 294.65 / 293.10-310.03 | 18.54 (6.3%) | 251.08-310.19 | +3.0% / -4.9% | -2.2% | 5.7M |
| MU | 760.80 (10:05 iex) | +2.9% | 739.08 | 725.50 / 725.17-776.73 | 69.10 (9.3%) | 548.13-827.58 | +4.8% / -11.3% | +2.7% | 36.8M |
| APP | 449.02 (10:05 iex) | +2.8% | 437.00 | 435.83 / 431.50-454.15 | 28.13 (6.4%) | 346.17-444.53 | +9.5% / +32.7% | +3.5% | 4.7M |
| RIVN | 11.11 (10:05 iex) | +2.7% | 10.81 | 10.95 / 10.79-11.38 | 0.70 (6.4%) | 10.28-13.82 | -9.3% / -14.8% | -12.0% | 29.6M |
| RBLX | 70.97 (10:05 iex) | +1.3% | 70.04 | 69.99 / 69.83-71.76 | 3.84 (5.5%) | 43.43-70.12 | +27.9% / +36.8% | +20.8% | 10.3M |
| DDOG | 186.51 (10:04 iex) | +0.9% | 184.83 | 183.95 / 183.32-188.52 | 12.30 (6.7%) | 149.84-198.80 | +5.3% / -16.6% | -1.7% | 4.9M |
| ANET | 196.65 (10:05 iex) | +0.8% | 195.00 | 193.25 / 192.35-201.74 | 12.23 (6.3%) | 154.51-212.16 | +3.6% / +3.4% | -2.0% | 8.1M |
| AAL | 12.20 (10:05 iex) | +0.8% | 12.10 | 11.89 / 11.82-12.21 | 0.54 (4.5%) | 11.22-14.18 | -4.4% / -4.8% | -2.8% | 60.2M |
| MSTR | 66.50 (10:05 iex) | -5.1% | 70.10 | 67.73 / 66.37-69.13 | 7.80 (11.1%) | 60.95-124.14 | -18.0% / -42.0% | -16.5% | 33.0M |
| ENTG | 139.83 (10:05 iex) | -5.1% | 147.39 | 143.09 / 139.87-144.61 | 12.75 (8.7%) | 116.58-170.99 | +1.3% / -0.6% | -4.1% | 3.2M |
| ETSY | 76.91 (10:03 iex) | -4.8% | 80.76 | 80.05 / 76.91-80.37 | 3.70 (4.6%) | 76.04-90.02 | -1.5% / -2.8% | -0.7% | 2.8M |
| LULU | 94.97 (10:05 iex) | -4.7% | 99.64 | 97.52 / 94.78-99.00 | 4.65 (4.7%) | 91.44-112.81 | -4.2% / -2.5% | -4.1% | 3.6M |
| DKNG | 17.01 (10:05 iex) | -4.4% | 17.80 | 17.54 / 16.92-17.54 | 0.96 (5.4%) | 15.43-19.90 | +0.7% / -7.1% | +3.9% | 12.7M |
| ALB | 78.23 (10:04 iex) | -4.4% | 81.84 | 79.99 / 78.23-81.51 | 3.48 (4.3%) | 76.34-97.21 | -3.8% / -11.7% | -2.2% | 2.1M |
| BX | 113.97 (10:04 iex) | -4.2% | 118.93 | 116.85 / 113.95-117.22 | 4.29 (3.6%) | 110.45-126.67 | -0.2% / +2.3% | -2.9% | 3.9M |
| NEM | 109.96 (10:05 iex) | -4.0% | 114.58 | 112.65 / 110.01-113.30 | 4.45 (3.9%) | 93.66-120.12 | +6.4% / +2.3% | +5.8% | 7.4M |
