## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Monday 2026-12-07. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,065.45**
- Cash: $73,348.47
- Session P&L so far: -0.13% (new entries are blocked at -3.0%)
- Gross exposure: $45,894 (45% of equity, cap 150%)
- Net exposure: $+45,894 (+45%, cap +/-100%)
- Risk at stake (entry to stop): $2,041 (1.98% of equity, cap 4.0%) — 2.02% left for new plays
- Slots: 2 open + 2 resting entries of 8 — you may add at most 4 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 483.80 | +65 (+0.4%) | +17% | 468.00 | 507.00 |
| SPY | long | 17 | 721.96 | 723.54 | +27 (+0.2%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 4 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **SPY**, opened 2026-11-27 (session 7 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| RBLX | long | 122 | 62.00 | limit | 57.80 | 70.40 | 2026-12-07 |
| DOCU | long | 99 | 87.00 | limit | 81.80 | 97.40 | 2026-12-07 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 169 | 53 | 103 | -0.07R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 70 | 37% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 35% of 206 brackets reached target first. Your Brier score is 0.228; saying 35% every time scores 0.227. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AMGN | 483.80 (10:05 iex) | -0.3% | 485.35 | 484.05 / 482.50-487.36 | 13.28 (2.7%) | 432.75-488.53 | +5.0% / +9.6% | +2.4% | 2.7M |
| SPY | 723.55 (10:05 iex) | -0.6% | 728.08 | 724.81 / 722.08-725.64 | 15.57 (2.1%) | 686.75-763.04 | -0.8% / -3.4% | -0.0% | 59.1M |
| RBLX | 64.11 (10:05 iex) | +7.3% | 59.74 | 66.01 / 64.05-67.25 | 3.52 (5.9%) | 43.43-59.91 | +14.4% / +20.2% | +4.1% | 9.1M |
| DOCU | 92.55 (10:04 iex) | +4.8% | 88.28 | 89.74 / 88.29-93.15 | 4.52 (5.1%) | 74.15-93.34 | +12.0% / +14.7% | +9.4% | 2.9M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 723.55 (10:05 iex) | -0.6% | 728.08 | 724.81 / 722.08-725.64 | 15.57 (2.1%) | 686.75-763.04 | -0.8% / -3.4% | -0.0% | 59.1M |
| QQQ | 645.90 (10:04 iex) | -1.3% | 654.41 | 646.74 / 642.15-647.73 | 21.24 (3.2%) | 606.23-695.57 | -0.8% / -6.3% | +0.5% | 56.8M |
| IWM | 274.01 (10:05 iex) | -0.6% | 275.80 | 274.90 / 273.97-275.58 | 5.53 (2.0%) | 256.32-283.79 | +1.0% / -0.1% | +0.7% | 25.6M |
| DIA | 507.89 (10:03 iex) | +0.1% | 507.56 | 508.42 / 507.25-509.27 | 8.96 (1.8%) | 479.40-526.46 | -0.2% / -1.2% | -0.0% | 3.3M |
| TLT | 80.42 (10:05 iex) | -0.1% | 80.51 | 80.37 / 80.29-80.55 | 0.78 (1.0%) | 78.80-82.48 | +0.1% / +1.2% | -0.5% | 38.9M |
| GLD | 346.45 (10:05 iex) | -0.1% | 346.91 | 344.67 / 344.00-347.04 | 8.46 (2.4%) | 313.96-380.18 | +0.4% / -4.7% | +3.7% | 11.1M |
| USO | 138.49 (10:04 iex) | -0.1% | 138.58 | 139.07 / 138.45-139.24 | 4.72 (3.4%) | 132.28-149.41 | -1.4% / -7.1% | +0.6% | 3.5M |
| SMH | 422.37 (10:05 iex) | -4.2% | 440.79 | 423.78 / 415.88-425.00 | 29.55 (6.7%) | 393.88-516.65 | -4.1% / -16.0% | +0.2% | 12.4M |
| XLK | 157.83 (10:05 iex) | -1.9% | 160.81 | 157.84 / 156.32-158.09 | 6.87 (4.3%) | 148.09-176.49 | -1.9% / -10.3% | +0.4% | 15.9M |
| XLF | 56.60 (10:05 iex) | +0.3% | 56.45 | 56.80 / 56.58-56.91 | 1.01 (1.8%) | 54.42-59.08 | -1.0% / +0.7% | -1.2% | 38.7M |
| XLE | 63.37 (10:05 iex) | +0.7% | 62.91 | 63.24 / 63.01-63.62 | 1.29 (2.1%) | 59.55-64.97 | +1.0% / -2.3% | +2.0% | 30.4M |
| XLV | 185.46 (10:05 iex) | +0.0% | 185.38 | 186.26 / 185.03-186.52 | 3.66 (2.0%) | 176.71-191.33 | +0.6% / +3.5% | +0.6% | 12.1M |
| XLI | 168.00 (10:05 iex) | -1.6% | 170.65 | 168.95 / 167.65-169.02 | 3.63 (2.1%) | 155.70-173.03 | +2.6% / +1.9% | +3.1% | 8.6M |
| XLY | 117.58 (10:05 iex) | -2.0% | 119.95 | 118.45 / 117.50-118.46 | 2.78 (2.3%) | 112.03-122.22 | +0.8% / +3.7% | -0.0% | 8.5M |
| XLP | 93.06 (10:05 iex) | +0.5% | 92.62 | 93.53 / 93.08-93.61 | 1.45 (1.6%) | 88.87-93.75 | +1.4% / +5.3% | -0.1% | 20.1M |
| XLU | 44.23 (10:05 iex) | -0.4% | 44.41 | 44.41 / 44.24-44.46 | 0.59 (1.3%) | 42.63-44.91 | +1.6% / +4.5% | +1.6% | 21.9M |
| XLB | 52.10 (10:05 iex) | -0.9% | 52.59 | 52.55 / 52.11-52.79 | 1.04 (2.0%) | 48.21-53.38 | +2.2% / +3.1% | +0.8% | 11.4M |
| XLRE | 44.65 (10:04 iex) | +0.7% | 44.36 | 44.56 / 44.56-44.78 | 0.64 (1.4%) | 42.40-44.93 | +1.2% / +3.7% | +0.5% | 7.3M |
| XLC | 110.31 (10:05 iex) | +2.1% | 108.03 | 109.52 / 109.39-110.86 | 2.74 (2.5%) | 99.75-111.35 | +1.3% / +0.4% | +0.5% | 6.4M |
| KRE | 66.30 (10:05 iex) | -0.7% | 66.77 | 66.90 / 66.31-67.37 | 1.42 (2.1%) | 66.01-74.08 | -5.2% / -5.6% | -5.1% | 17.1M |
| XHB | 102.96 (10:05 iex) | -0.0% | 102.99 | 104.11 / 103.02-104.60 | 2.60 (2.5%) | 96.34-107.03 | +1.2% / +3.7% | -1.5% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 349.48 (10:05 iex) | +1.0% | 345.87 | 348.84 / 347.44-352.16 | 7.34 (2.1%) | 338.04-360.83 | -1.5% / +0.4% | -3.5% | 42.6M |
| MSFT | 456.36 (10:05 iex) | +1.4% | 450.00 | 457.08 / 452.14-460.17 | 16.35 (3.6%) | 446.13-547.22 | -10.1% / -12.8% | -8.7% | 27.5M |
| NVDA | 130.15 (10:05 iex) | -6.2% | 138.81 | 129.68 / 126.54-130.41 | 12.99 (9.4%) | 124.30-194.58 | -11.5% / -28.6% | -7.6% | 382.0M |
| AMZN | 255.29 (10:05 iex) | +0.3% | 254.52 | 255.99 / 254.72-257.85 | 10.39 (4.1%) | 235.96-275.34 | -1.9% / -0.5% | +0.2% | 45.1M |
| GOOGL | 289.90 (10:05 iex) | +1.7% | 285.17 | 290.53 / 287.37-291.76 | 12.08 (4.2%) | 262.53-304.73 | +0.0% / -8.3% | +3.8% | 37.3M |
| META | 646.65 (10:05 iex) | +3.3% | 625.70 | 638.99 / 637.32-659.18 | 25.31 (4.0%) | 558.68-655.75 | +0.8% / -5.4% | -0.5% | 14.9M |
| TSLA | 363.12 (10:05 iex) | -11.6% | 410.65 | 370.70 / 357.69-371.60 | 19.18 (4.7%) | 344.33-430.50 | +5.2% / +7.4% | +2.7% | 32.3M |
| AVGO | 307.64 (10:05 iex) | -3.0% | 317.18 | 306.62 / 300.75-308.94 | 19.87 (6.3%) | 278.00-369.82 | -3.6% / -6.0% | +1.5% | 31.1M |
| AMD | 425.30 (10:05 iex) | -5.7% | 451.14 | 425.74 / 417.72-428.17 | 42.32 (9.4%) | 370.40-594.00 | -5.9% / -15.0% | +6.3% | 43.2M |
| ORCL | 94.48 (10:05 iex) | -3.1% | 97.52 | 94.46 / 92.27-94.96 | 7.51 (7.7%) | 96.66-130.77 | -13.7% / -22.1% | -9.0% | 30.3M |
| NFLX | 58.80 (10:05 iex) | +1.4% | 57.98 | 58.12 / 58.02-58.95 | 1.94 (3.4%) | 56.56-64.56 | -4.4% / -10.5% | -4.8% | 37.1M |
| CRM | 185.53 (10:05 iex) | +2.9% | 180.23 | 184.30 / 183.29-186.40 | 9.99 (5.5%) | 167.88-220.00 | -9.4% / -18.2% | -9.1% | 8.8M |
| JPM | 315.97 (10:04 iex) | -0.6% | 317.85 | 317.06 / 315.97-318.17 | 7.87 (2.5%) | 309.18-347.20 | -3.1% / -4.4% | -1.6% | 6.7M |
| GS | 807.33 (10:05 iex) | -1.5% | 819.50 | 809.43 / 805.65-814.98 | 30.08 (3.7%) | 768.19-926.99 | -4.0% / -6.5% | +1.4% | 2.5M |
| BAC | 46.56 (10:05 iex) | -0.5% | 46.80 | 46.80 / 46.56-47.09 | 1.15 (2.5%) | 46.40-50.73 | -4.0% / -7.6% | -4.0% | 33.7M |
| XOM | 164.12 (10:05 iex) | +1.1% | 162.30 | 163.19 / 162.81-164.89 | 3.38 (2.1%) | 156.67-170.63 | -0.2% / -3.5% | +1.3% | 14.3M |
| CVX | 214.66 (10:05 iex) | +1.1% | 212.31 | 213.69 / 212.68-215.12 | 4.28 (2.0%) | 204.31-218.22 | +0.4% / -1.0% | -0.1% | 8.3M |
| LLY | 1,419.08 (10:05 iex) | -0.4% | 1,424.07 | 1,437.00 / 1,408.27-1,438.34 | 40.14 (2.8%) | 1,331.60-1,475.25 | +1.8% / +8.8% | +2.3% | 3.1M |
| UNH | 359.45 (10:04 iex) | -0.1% | 359.84 | 362.46 / 357.86-364.37 | 16.06 (4.5%) | 317.09-412.53 | -2.1% / -5.8% | +3.1% | 7.8M |
| JNJ | 267.90 (10:05 iex) | -0.1% | 268.29 | 270.35 / 268.08-270.93 | 6.21 (2.3%) | 262.61-288.81 | -2.0% / +0.6% | -2.6% | 8.3M |
| WMT | 126.34 (10:05 iex) | -0.3% | 126.76 | 127.99 / 126.34-128.45 | 2.84 (2.2%) | 123.03-133.19 | -0.9% / +5.2% | -4.8% | 24.2M |
| COST | 1,108.66 (10:03 iex) | +0.3% | 1,105.04 | 1,118.00 / 1,108.66-1,118.00 | 17.74 (1.6%) | 1,014.50-1,118.45 | +3.0% / +10.8% | +0.7% | 2.6M |
| HD | 355.31 (10:05 iex) | -0.4% | 356.79 | 359.96 / 354.85-360.00 | 8.67 (2.4%) | 328.15-363.36 | +2.6% / +10.6% | -0.8% | 5.1M |
| CAT | 565.76 (10:05 iex) | -3.5% | 586.44 | 567.09 / 563.10-573.00 | 25.33 (4.3%) | 508.11-613.57 | +2.7% / -12.7% | +4.4% | 3.6M |
| BA | 164.54 (10:05 iex) | -2.9% | 169.49 | 166.53 / 164.09-168.44 | 5.24 (3.1%) | 155.56-177.80 | +0.8% / -4.9% | +1.3% | 6.7M |
| DAL | 81.50 (10:04 iex) | -2.3% | 83.38 | 83.57 / 81.48-83.57 | 2.65 (3.2%) | 79.64-92.52 | -2.4% / +0.6% | -1.7% | 5.1M |
| UAL | 103.99 (10:04 iex) | -2.8% | 106.96 | 106.50 / 103.99-106.65 | 4.30 (4.0%) | 100.28-122.08 | -2.3% / -0.4% | -1.0% | 4.7M |

#### Today's biggest movers among 267 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SHOP | 155.39 (10:05 iex) | +9.7% | 141.67 | 149.00 / 148.48-156.13 | 8.29 (5.9%) | 122.83-152.59 | +0.5% / -7.8% | -0.1% | 6.9M |
| DASH | 179.62 (10:04 iex) | +4.8% | 171.39 | 172.90 / 170.60-181.66 | 7.18 (4.2%) | 151.59-183.82 | +1.2% / -4.5% | +2.1% | 5.0M |
| COIN | 95.53 (10:05 iex) | +4.6% | 91.32 | 90.75 / 90.32-95.53 | 7.89 (8.6%) | 90.67-139.75 | -20.1% / -38.5% | -14.7% | 9.7M |
| APP | 404.32 (10:04 iex) | +4.3% | 387.49 | 384.60 / 384.60-407.36 | 25.48 (6.6%) | 346.17-438.21 | -2.1% / +20.1% | -2.9% | 4.8M |
| JD | 26.12 (10:05 iex) | +3.9% | 25.14 | 25.91 / 25.91-26.33 | 0.87 (3.4%) | 24.82-29.34 | -5.3% / -5.1% | -8.1% | 10.2M |
| DXCM | 75.16 (10:05 iex) | +3.6% | 72.52 | 71.85 / 70.66-75.31 | 3.67 (5.1%) | 70.04-86.19 | -10.7% / -12.4% | -14.8% | 4.5M |
| SE | 71.50 (10:04 iex) | +3.6% | 69.02 | 68.59 / 68.52-72.61 | 3.06 (4.4%) | 62.39-85.16 | -2.0% / -14.3% | -0.1% | 7.0M |
| CSCO | 113.23 (10:05 iex) | +3.4% | 109.46 | 108.88 / 108.61-113.32 | 3.99 (3.6%) | 89.98-111.72 | +11.5% / +4.6% | +12.8% | 23.2M |
| SNDK | 91.89 (10:05 iex) | -10.3% | 102.46 | 93.77 / 88.28-93.87 | 11.38 (11.1%) | 67.02-126.38 | +5.3% / -29.9% | +20.0% | 121.4M |
| MU | 667.24 (10:05 iex) | -8.2% | 727.08 | 682.12 / 653.88-682.12 | 67.56 (9.3%) | 548.13-827.58 | +2.6% / -15.0% | +12.4% | 36.7M |
| GEV | 728.14 (10:05 iex) | -7.3% | 785.17 | 729.00 / 723.57-740.00 | 47.55 (6.1%) | 671.79-869.93 | +1.0% / -9.3% | +6.8% | 4.0M |
| STX | 504.58 (10:05 iex) | -7.1% | 543.12 | 513.79 / 495.33-514.20 | 48.75 (9.0%) | 432.04-614.00 | +4.1% / -16.2% | +6.6% | 4.8M |
| DELL | 330.00 (10:05 iex) | -7.1% | 355.17 | 333.96 / 318.88-334.80 | 32.71 (9.2%) | 265.00-387.49 | +6.7% / -17.6% | +12.1% | 10.4M |
| VRT | 179.45 (10:05 iex) | -6.3% | 191.54 | 177.15 / 176.66-182.28 | 15.56 (8.1%) | 160.03-214.37 | +0.2% / -10.1% | +7.2% | 6.7M |
| WDC | 296.49 (10:05 iex) | -6.1% | 315.64 | 299.24 / 290.08-300.84 | 25.93 (8.2%) | 244.64-344.62 | +6.4% / -9.6% | +8.1% | 7.3M |
| LRCX | 185.13 (10:05 iex) | -5.8% | 196.50 | 189.09 / 183.45-190.51 | 16.56 (8.4%) | 171.26-241.22 | -5.3% / -21.7% | +2.1% | 13.4M |
