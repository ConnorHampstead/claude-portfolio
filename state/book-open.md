## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Tuesday 2026-12-08. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$103,555.58**
- Cash: $65,784.46
- Session P&L so far: +0.31% (new entries are blocked at -3.0%)
- Gross exposure: $46,384 (45% of equity, cap 150%)
- Net exposure: $+46,384 (+45%, cap +/-100%)
- Risk at stake (entry to stop): $2,041 (1.97% of equity, cap 4.0%) — 2.03% left for new plays
- Slots: 3 open + 1 resting entries of 8 — you may add at most 4 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 481.42 | -21 (-0.1%) | +17% | 468.00 | 507.00 |
| RBLX | long | 122 | 62.00 | 66.86 | +592 (+7.8%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 722.57 | +10 (+0.1%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 5 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **RBLX**, opened 2026-12-07 (session 2 of at most 10), submitted with stop 57.8 and target 70.4, P 36%. Thesis: Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap. Invalidation: A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.
- **SPY**, opened 2026-11-27 (session 8 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| DOCU | long | 99 | 87.00 | limit | 81.80 | 97.40 | 2026-12-07 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 172 | 53 | 106 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 73 | 36% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 209 brackets reached target first. Your Brier score is 0.226; saying 34% every time scores 0.226. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 480.99 (10:04 iex) | -0.1% | 481.26 | 479.81 / 477.20-481.62 | 13.19 (2.7%) | 432.75-488.53 | +3.8% / +8.3% | +3.2% | 2.8M |
| RBLX | 66.85 (10:05 iex) | +3.6% | 64.50 | 65.04 / 64.31-67.05 | 3.74 (5.8%) | 43.43-67.25 | +21.8% / +28.8% | +13.8% | 10.0M |
| SPY | 722.71 (10:05 iex) | +0.2% | 721.14 | 722.79 / 722.00-725.77 | 15.06 (2.1%) | 686.75-763.04 | -1.7% / -4.2% | -1.6% | 58.1M |
| DOCU | 90.51 (10:03 iex) | +2.9% | 87.96 | 87.42 / 87.08-91.18 | 4.77 (5.4%) | 74.15-93.34 | +10.9% / +13.7% | +13.7% | 3.0M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 722.71 (10:05 iex) | +0.2% | 721.14 | 722.79 / 722.00-725.77 | 15.06 (2.1%) | 686.75-763.04 | -1.7% / -4.2% | -1.6% | 58.1M |
| QQQ | 647.15 (10:05 iex) | +0.5% | 644.16 | 646.22 / 645.50-652.04 | 20.79 (3.2%) | 606.23-695.57 | -2.3% / -7.5% | -2.1% | 55.2M |
| IWM | 269.57 (10:05 iex) | -0.7% | 271.44 | 271.97 / 269.31-272.08 | 5.49 (2.0%) | 256.32-283.79 | -0.6% / -1.6% | -0.8% | 25.3M |
| DIA | 505.49 (10:04 iex) | +0.2% | 504.42 | 505.62 / 504.93-506.50 | 8.78 (1.7%) | 479.40-526.46 | -0.7% / -1.8% | -0.6% | 3.2M |
| TLT | 80.97 (10:05 iex) | +0.4% | 80.63 | 81.01 / 80.67-81.03 | 0.78 (1.0%) | 78.80-82.48 | +0.3% / +1.3% | -0.7% | 38.0M |
| GLD | 347.34 (10:04 iex) | +0.3% | 346.38 | 346.63 / 345.46-348.19 | 8.42 (2.4%) | 313.96-380.18 | +0.6% / -4.6% | +4.3% | 11.1M |
| USO | 136.33 (10:04 iex) | +0.6% | 135.47 | 136.02 / 135.90-136.81 | 4.47 (3.3%) | 132.28-147.02 | -3.2% / -9.0% | -1.5% | 3.4M |
| SMH | 424.15 (10:05 iex) | +0.2% | 423.32 | 427.66 / 422.82-430.85 | 29.46 (7.0%) | 393.88-516.65 | -7.5% / -18.8% | -5.8% | 12.0M |
| XLK | 158.77 (10:04 iex) | +1.0% | 157.23 | 158.32 / 158.14-160.30 | 6.77 (4.3%) | 148.09-176.49 | -3.9% / -11.9% | -2.9% | 15.5M |
| XLF | 56.27 (10:04 iex) | +0.0% | 56.25 | 56.37 / 56.08-56.40 | 0.99 (1.8%) | 54.42-59.08 | -1.3% / +0.3% | -1.1% | 38.4M |
| XLE | 62.42 (10:04 iex) | -0.1% | 62.49 | 62.62 / 62.38-62.82 | 1.27 (2.0%) | 59.55-64.97 | +0.3% / -3.0% | +0.4% | 29.5M |
| XLV | 185.63 (10:04 iex) | +0.2% | 185.34 | 185.13 / 184.69-185.93 | 3.53 (1.9%) | 176.71-191.33 | +0.6% / +3.3% | +1.1% | 11.9M |
| XLI | 165.44 (10:04 iex) | -0.9% | 166.91 | 167.05 / 165.31-167.45 | 3.69 (2.2%) | 155.70-173.03 | +0.2% / -0.3% | -0.0% | 8.6M |
| XLY | 116.72 (10:04 iex) | -0.5% | 117.33 | 117.04 / 116.37-117.47 | 2.79 (2.4%) | 112.03-122.22 | -1.4% / +1.3% | -2.5% | 8.4M |
| XLP | 92.22 (10:05 iex) | -0.3% | 92.45 | 91.95 / 91.86-92.28 | 1.46 (1.6%) | 89.28-93.75 | +1.1% / +4.9% | +1.4% | 19.5M |
| XLU | 43.84 (10:04 iex) | -0.7% | 44.16 | 43.91 / 43.77-44.10 | 0.60 (1.4%) | 42.63-44.91 | +0.9% / +3.7% | +1.4% | 21.4M |
| XLB | 51.29 (10:04 iex) | -0.8% | 51.72 | 51.73 / 51.22-51.89 | 1.06 (2.0%) | 48.21-53.38 | +0.5% / +1.3% | -0.2% | 11.2M |
| XLRE | 44.03 (10:04 iex) | -0.4% | 44.19 | 44.15 / 43.94-44.24 | 0.65 (1.5%) | 42.40-44.93 | +0.8% / +3.2% | +1.1% | 7.2M |
| XLC | 111.01 (10:04 iex) | +1.0% | 109.91 | 110.57 / 110.38-111.80 | 2.75 (2.5%) | 99.75-111.35 | +2.8% / +2.2% | +0.6% | 6.4M |
| KRE | 65.16 (10:05 iex) | -0.9% | 65.72 | 65.92 / 65.08-66.04 | 1.45 (2.2%) | 65.56-74.08 | -6.2% / -6.9% | -5.3% | 17.5M |
| XHB | 100.33 (10:04 iex) | -1.8% | 102.12 | 101.63 / 100.24-101.71 | 2.65 (2.6%) | 96.34-107.03 | +0.3% / +2.7% | -0.6% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 351.45 (10:05 iex) | +0.6% | 349.46 | 350.63 / 348.16-353.37 | 7.41 (2.1%) | 340.56-360.83 | -0.6% / +1.4% | -1.3% | 41.9M |
| MSFT | 469.07 (10:05 iex) | +2.3% | 458.57 | 461.80 / 460.69-475.06 | 16.28 (3.6%) | 446.13-547.22 | -7.7% / -10.9% | -5.9% | 27.3M |
| NVDA | 131.08 (10:05 iex) | +0.2% | 130.87 | 130.71 / 130.16-132.93 | 13.28 (10.1%) | 124.30-179.63 | -15.1% / -32.0% | -14.1% | 389.5M |
| AMZN | 258.16 (10:05 iex) | +1.1% | 255.26 | 257.13 / 255.66-261.54 | 9.94 (3.9%) | 235.96-275.34 | -1.5% / -0.3% | -1.3% | 44.5M |
| GOOGL | 286.75 (10:05 iex) | -0.3% | 287.75 | 289.62 / 286.23-290.39 | 11.64 (4.0%) | 262.53-304.73 | +0.9% / -7.2% | -2.4% | 36.8M |
| META | 660.17 (10:05 iex) | +1.5% | 650.60 | 659.46 / 655.20-669.08 | 26.16 (4.0%) | 558.68-659.18 | +4.5% / -1.4% | +2.7% | 14.9M |
| TSLA | 356.73 (10:05 iex) | -3.1% | 368.12 | 360.03 / 351.93-362.40 | 21.92 (6.0%) | 344.33-430.50 | -5.8% / -3.7% | -11.0% | 34.1M |
| AVGO | 309.50 (10:05 iex) | -0.2% | 310.22 | 312.39 / 308.98-315.10 | 19.67 (6.3%) | 278.00-369.82 | -5.9% / -7.8% | -4.3% | 30.6M |
| AMD | 419.05 (10:05 iex) | -2.2% | 428.69 | 433.20 / 416.49-433.59 | 42.37 (9.9%) | 370.40-594.00 | -10.4% / -18.6% | +0.2% | 42.0M |
| ORCL | 96.27 (10:04 iex) | +1.6% | 94.80 | 95.28 / 95.28-97.98 | 7.38 (7.8%) | 92.27-130.77 | -15.3% / -23.8% | -14.2% | 29.9M |
| NFLX | 60.12 (10:05 iex) | +1.9% | 58.98 | 58.97 / 58.89-60.67 | 1.88 (3.2%) | 56.56-64.56 | -2.4% / -8.6% | -4.2% | 37.1M |
| CRM | 183.81 (10:04 iex) | +2.0% | 180.21 | 181.42 / 181.03-186.39 | 10.09 (5.6%) | 167.88-220.00 | -8.6% / -17.8% | -6.9% | 8.8M |
| JPM | 312.62 (10:04 iex) | -0.7% | 314.78 | 315.52 / 312.41-315.60 | 7.50 (2.4%) | 309.18-347.20 | -3.7% / -5.2% | -2.3% | 6.6M |
| GS | 801.18 (10:03 iex) | -0.0% | 801.50 | 808.91 / 796.64-809.10 | 29.13 (3.6%) | 768.19-926.99 | -5.7% / -8.3% | -2.9% | 2.5M |
| BAC | 46.60 (10:05 iex) | +0.1% | 46.54 | 46.80 / 46.34-46.81 | 1.10 (2.4%) | 46.36-50.73 | -4.3% / -7.8% | -3.7% | 33.7M |
| XOM | 162.51 (10:04 iex) | +0.2% | 162.15 | 162.12 / 161.76-163.19 | 3.32 (2.0%) | 156.67-170.63 | -0.2% / -3.6% | +0.4% | 14.0M |
| CVX | 212.04 (10:04 iex) | +0.0% | 212.02 | 213.00 / 211.69-213.51 | 4.27 (2.0%) | 204.31-218.22 | +0.3% / -1.2% | +0.0% | 8.2M |
| LLY | 1,437.66 (10:04 iex) | +0.6% | 1,428.54 | 1,429.95 / 1,427.20-1,451.26 | 38.89 (2.7%) | 1,341.46-1,475.25 | +1.8% / +8.7% | +2.5% | 3.1M |
| UNH | 365.18 (10:05 iex) | +1.8% | 358.60 | 362.50 / 361.54-370.14 | 16.03 (4.5%) | 317.09-412.53 | -2.0% / -6.0% | +1.6% | 7.7M |
| JNJ | 268.12 (10:04 iex) | +0.1% | 267.91 | 265.31 / 265.01-270.32 | 5.94 (2.2%) | 262.61-288.81 | -2.0% / +0.5% | -1.1% | 8.2M |
| WMT | 126.05 (10:05 iex) | +0.3% | 125.72 | 125.27 / 124.87-126.19 | 2.91 (2.3%) | 123.27-133.19 | -1.7% / +4.1% | -3.3% | 24.1M |
| COST | 1,090.71 (10:04 iex) | -0.5% | 1,096.73 | 1,091.90 / 1,087.00-1,094.99 | 18.56 (1.7%) | 1,017.16-1,118.45 | +1.9% / +9.5% | +1.6% | 2.5M |
| HD | 349.29 (10:05 iex) | -0.8% | 352.20 | 351.68 / 348.01-352.00 | 9.03 (2.6%) | 328.15-363.36 | +1.1% / +8.7% | -0.2% | 5.0M |
| CAT | 556.21 (10:05 iex) | -1.3% | 563.69 | 568.91 / 555.08-569.40 | 25.08 (4.4%) | 508.11-613.57 | -1.3% / -15.5% | -1.5% | 3.5M |
| BA | 162.70 (10:04 iex) | -1.4% | 164.99 | 165.97 / 162.69-166.34 | 5.17 (3.1%) | 155.56-177.80 | -1.6% / -7.1% | -3.5% | 6.7M |
| DAL | 79.44 (10:05 iex) | -1.5% | 80.61 | 81.69 / 79.48-81.69 | 2.71 (3.4%) | 79.64-92.52 | -5.2% / -2.6% | -3.8% | 5.0M |
| UAL | 101.18 (10:03 iex) | -0.8% | 102.00 | 102.63 / 101.17-103.44 | 4.33 (4.2%) | 100.28-122.08 | -6.4% / -4.8% | -4.5% | 4.6M |

#### Today's biggest movers among 267 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| CHTR | 176.06 (10:04 iex) | +10.0% | 160.02 | 167.39 / 166.67-177.38 | 7.98 (5.0%) | 115.95-161.67 | +13.6% / +30.9% | +6.5% | 3.3M |
| DDOG | 191.04 (10:04 iex) | +9.4% | 174.64 | 175.00 / 175.00-193.65 | 11.80 (6.8%) | 149.84-198.80 | -0.0% / -22.3% | +2.2% | 4.8M |
| OKTA | 225.83 (10:03 iex) | +8.2% | 208.74 | 210.12 / 210.12-230.56 | 18.76 (9.0%) | 166.50-244.99 | +5.3% / +2.5% | -3.5% | 3.9M |
| CMCSA | 26.99 (10:04 iex) | +7.3% | 25.16 | 26.22 / 26.12-27.17 | 0.70 (2.8%) | 24.02-26.19 | +0.1% / +7.9% | -1.7% | 27.0M |
| FTNT | 178.87 (10:05 iex) | +6.2% | 168.39 | 169.77 / 169.77-181.35 | 9.12 (5.4%) | 119.48-182.00 | +22.3% / +7.6% | +16.6% | 5.6M |
| SNOW | 299.88 (10:04 iex) | +6.1% | 282.53 | 287.94 / 285.00-307.19 | 17.95 (6.4%) | 251.08-310.19 | -0.3% / -8.5% | -3.0% | 5.7M |
| ZS | 289.31 (10:04 iex) | +5.6% | 273.85 | 275.00 / 274.60-292.86 | 20.93 (7.6%) | 180.47-309.58 | +20.7% / +22.3% | +5.1% | 4.0M |
| CRWD | 258.68 (10:04 iex) | +5.4% | 245.47 | 247.69 / 246.73-262.68 | 18.18 (7.4%) | 194.70-278.37 | +6.0% / +0.5% | +4.3% | 12.9M |
| W | 92.27 (10:05 iex) | -6.4% | 98.61 | 99.04 / 91.26-99.04 | 5.45 (5.5%) | 90.38-119.75 | -4.8% / -8.0% | +1.5% | 1.9M |
| LYFT | 15.64 (10:05 iex) | -5.5% | 16.55 | 16.38 / 15.64-16.51 | 0.85 (5.2%) | 15.65-18.25 | -2.3% / -0.6% | -5.0% | 10.3M |
| DASH | 171.52 (10:05 iex) | -5.0% | 180.59 | 175.01 / 170.00-176.00 | 7.64 (4.2%) | 151.59-183.35 | +6.6% / +0.8% | +7.4% | 5.0M |
| ALB | 81.65 (10:03 iex) | -3.3% | 84.42 | 84.33 / 81.61-84.39 | 3.39 (4.0%) | 76.34-100.13 | -2.7% / -10.0% | +2.4% | 2.1M |
| T | 22.25 (10:05 iex) | -3.2% | 22.98 | 21.87 / 21.76-22.31 | 0.56 (2.4%) | 21.52-23.48 | +2.1% / +1.6% | -0.5% | 43.0M |
| F | 11.77 (10:04 iex) | -2.8% | 12.11 | 12.06 / 11.75-12.08 | 0.42 (3.5%) | 11.04-12.56 | +2.2% / +1.3% | -1.6% | 52.6M |
| RIVN | 11.52 (10:05 iex) | -2.7% | 11.84 | 11.75 / 11.44-11.80 | 0.62 (5.3%) | 10.28-14.28 | -2.7% / -7.7% | -3.3% | 27.6M |
| MOS | 20.24 (10:05 iex) | -2.7% | 20.81 | 20.84 / 20.14-20.94 | 0.95 (4.6%) | 18.47-23.49 | -0.5% / +4.0% | -0.0% | 7.7M |
