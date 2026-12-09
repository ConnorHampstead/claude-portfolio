## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Wednesday 2026-12-09. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$104,023.55**
- Cash: $74,593.54
- Session P&L so far: +0.06% (new entries are blocked at -3.0%)
- Gross exposure: $54,849 (53% of equity, cap 150%)
- Net exposure: $+38,043 (+37%, cap +/-100%)
- Risk at stake (entry to stop): $2,567 (2.47% of equity, cap 4.0%) — 1.53% left for new plays
- Slots: 4 open + 1 resting entries of 8 — you may add at most 3 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 480.90 | -40 (-0.2%) | +17% | 468.00 | 507.00 |
| LYFT | short | 559 | 15.76 | 15.03 | +406 (+4.6%) | -8% | 16.70 | 13.25 |
| RBLX | long | 122 | 62.00 | 67.44 | +664 (+8.8%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 723.11 | +20 (+0.2%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 6 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **LYFT**, opened 2026-12-08 (session 2 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.
- **RBLX**, opened 2026-12-07 (session 3 of at most 10), submitted with stop 57.8 and target 70.4, P 36%. Thesis: Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap. Invalidation: A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.
- **SPY**, opened 2026-11-27 (session 9 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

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
| Ideas you passed on, or the caps dropped | 174 | 53 | 106 | -0.08R |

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

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AMGN | 481.72 (08:00 sip) | +0.1% | 481.12 | 12.94 (2.7%) | 432.75-488.53 | +3.6% / +7.9% | +3.1% | 2.7M |
| LYFT | 15.00 (08:49 sip) | -2.7% | 15.41 | 0.93 (6.1%) | 14.96-18.25 | -8.7% / -7.5% | -11.1% | 10.8M |
| RBLX | 67.23 (08:49 sip) | -1.8% | 68.43 | 3.94 (5.8%) | 43.43-69.47 | +27.2% / +35.2% | +17.9% | 10.1M |
| SPY | 723.53 (08:49 iex) | -0.1% | 724.36 | 14.60 (2.0%) | 686.75-763.04 | -1.0% / -3.7% | -2.0% | 57.3M |
| DOCU | 88.49 (08:45 sip) | -0.3% | 88.76 | 4.70 (5.3%) | 74.15-93.34 | +11.1% / +14.1% | +14.0% | 3.1M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 723.53 (08:49 iex) | -0.1% | 724.36 | 14.60 (2.0%) | 686.75-763.04 | -1.0% / -3.7% | -2.0% | 57.3M |
| QQQ | 647.79 (08:49 sip) | -0.3% | 649.73 | 20.18 (3.1%) | 606.23-695.57 | -1.2% / -6.5% | -3.0% | 54.1M |
| IWM | 270.45 (08:49 sip) | -0.0% | 270.49 | 5.34 (2.0%) | 256.32-283.72 | -0.7% / -1.9% | -1.8% | 24.8M |
| DIA | 506.02 (08:49 sip) | -0.3% | 507.52 | 8.40 (1.7%) | 479.40-526.46 | +0.0% / -1.2% | -0.3% | 3.1M |
| TLT | 80.82 (09:02 iex) | +0.5% | 80.38 | 0.79 (1.0%) | 78.80-82.48 | +0.1% / +0.9% | +0.6% | 37.8M |
| GLD | 346.40 (08:49 sip) | +0.5% | 344.61 | 8.37 (2.4%) | 313.96-371.88 | +0.6% / -4.9% | +4.2% | 11.0M |
| USO | 138.16 (08:49 sip) | +0.7% | 137.17 | 4.39 (3.2%) | 132.28-147.02 | -1.8% / -7.7% | -4.4% | 3.2M |
| SMH | 424.19 (08:53 iex) | +0.3% | 422.91 | 28.82 (6.8%) | 393.88-516.65 | -6.9% / -18.3% | -9.5% | 11.6M |
| XLK | 158.92 (08:49 sip) | -0.4% | 159.55 | 6.57 (4.1%) | 148.09-176.49 | -2.1% / -10.3% | -3.6% | 15.1M |
| XLF | 56.41 (08:49 sip) | +0.1% | 56.37 | 0.95 (1.7%) | 54.42-59.08 | -0.9% / +0.5% | -0.8% | 38.4M |
| XLE | 62.49 (08:49 sip) | -0.3% | 62.66 | 1.21 (1.9%) | 59.55-64.97 | +0.5% / -2.7% | -0.7% | 28.5M |
| XLV | 185.26 (08:49 sip) | +0.1% | 185.10 | 3.39 (1.8%) | 176.71-191.33 | +0.5% / +3.0% | +2.4% | 11.9M |
| XLI | no trade today | - | 166.77 | 3.64 (2.2%) | 155.70-173.03 | +0.2% / -0.4% | -1.9% | 8.5M |
| XLY | no trade today | - | 117.19 | 2.73 (2.3%) | 112.03-122.22 | -1.3% / +1.1% | -3.5% | 8.3M |
| XLP | 92.18 (08:45 sip) | +0.2% | 91.98 | 1.41 (1.5%) | 89.28-93.75 | +0.5% / +4.1% | +1.6% | 19.1M |
| XLU | 43.80 (08:49 sip) | +0.2% | 43.72 | 0.58 (1.3%) | 42.63-44.91 | -0.1% / +2.5% | -0.4% | 21.3M |
| XLB | 51.18 (08:20 sip) | +0.1% | 51.13 | 1.04 (2.0%) | 48.21-53.20 | -0.4% / +0.1% | -1.1% | 11.4M |
| XLRE | no trade today | - | 44.07 | 0.62 (1.4%) | 42.40-44.78 | +0.5% / +2.7% | +1.2% | 7.0M |
| XLC | 111.40 (08:45 sip) | -0.3% | 111.77 | 2.78 (2.5%) | 99.75-112.16 | +4.3% / +3.9% | +0.8% | 6.4M |
| KRE | 65.76 (08:49 sip) | +0.2% | 65.63 | 1.42 (2.2%) | 64.82-73.61 | -5.8% / -6.9% | -4.7% | 18.7M |
| XHB | no trade today | - | 101.03 | 2.57 (2.5%) | 96.34-104.88 | -0.5% / +1.5% | -1.0% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 352.98 (09:05 iex) | -0.3% | 354.05 | 7.47 (2.1%) | 340.56-360.83 | +0.7% / +2.6% | +0.8% | 41.4M |
| MSFT | 463.20 (09:02 iex) | -2.9% | 476.88 | 16.13 (3.4%) | 446.13-543.14 | -3.4% / -7.3% | +0.3% | 27.4M |
| NVDA | 132.29 (09:03 iex) | +1.9% | 129.86 | 13.02 (10.0%) | 124.30-177.26 | -14.4% / -31.9% | -17.0% | 377.9M |
| AMZN | 259.03 (08:58 iex) | -0.2% | 259.43 | 9.97 (3.8%) | 235.96-274.87 | +0.2% / +1.3% | -1.2% | 43.5M |
| GOOGL | 284.82 (09:05 iex) | +0.1% | 284.55 | 11.70 (4.1%) | 262.53-304.73 | -0.2% / -7.9% | -5.1% | 36.6M |
| META | 657.64 (08:49 sip) | -0.5% | 660.62 | 26.50 (4.0%) | 558.68-669.30 | +5.9% / +0.3% | +2.0% | 14.8M |
| TSLA | 360.10 (08:49 sip) | -1.3% | 364.70 | 22.46 (6.2%) | 344.33-430.50 | -6.5% / -4.6% | -14.1% | 34.4M |
| AVGO | 313.00 (08:50 iex) | +0.3% | 312.04 | 19.37 (6.2%) | 278.00-369.82 | -5.2% / -7.1% | -8.7% | 29.9M |
| AMD | 419.37 (08:49 sip) | +0.1% | 418.96 | 41.46 (9.9%) | 370.40-594.00 | -11.6% / -19.9% | -9.6% | 40.4M |
| ORCL | 97.00 (08:49 sip) | -0.2% | 97.18 | 7.11 (7.3%) | 92.27-130.77 | -12.3% / -21.4% | -11.0% | 30.1M |
| NFLX | 59.51 (08:49 sip) | +0.1% | 59.46 | 1.90 (3.2%) | 56.56-64.56 | -1.3% / -7.6% | -2.6% | 36.8M |
| CRM | 180.00 (08:49 sip) | -1.8% | 183.38 | 9.01 (4.9%) | 167.88-220.00 | -6.2% / -16.0% | -5.7% | 8.8M |
| JPM | 313.00 (08:49 sip) | +0.5% | 311.53 | 7.55 (2.4%) | 305.38-347.20 | -4.3% / -6.0% | -3.9% | 6.8M |
| GS | 804.00 (08:30 sip) | -0.3% | 806.23 | 28.37 (3.5%) | 768.19-926.99 | -4.7% / -7.6% | -4.5% | 2.5M |
| BAC | 46.82 (08:51 iex) | +0.6% | 46.54 | 1.08 (2.3%) | 45.96-50.73 | -3.9% / -7.5% | -3.8% | 34.9M |
| XOM | 162.53 (08:40 sip) | -0.1% | 162.74 | 3.20 (2.0%) | 156.67-170.63 | +0.2% / -3.3% | +0.4% | 13.6M |
| CVX | 212.15 (08:35 sip) | -0.1% | 212.45 | 4.11 (1.9%) | 204.31-218.22 | +0.4% / -1.1% | -0.5% | 8.0M |
| LLY | 1,425.44 (08:55 iex) | +0.1% | 1,424.10 | 38.81 (2.7%) | 1,341.46-1,475.25 | +1.5% / +8.0% | +3.4% | 3.0M |
| UNH | 361.02 (08:45 sip) | -0.2% | 361.58 | 15.13 (4.2%) | 317.09-412.53 | -0.7% / -5.2% | +3.8% | 7.8M |
| JNJ | 267.99 (08:45 sip) | +0.1% | 267.84 | 6.00 (2.2%) | 262.61-288.81 | -1.8% / +0.5% | +0.8% | 8.1M |
| WMT | 126.35 (08:45 sip) | +0.0% | 126.31 | 2.91 (2.3%) | 123.27-133.19 | -1.3% / +4.3% | -0.8% | 23.8M |
| COST | 1,087.03 (08:49 sip) | +0.1% | 1,085.86 | 18.52 (1.7%) | 1,028.49-1,118.45 | +0.7% / +8.0% | +0.8% | 2.5M |
| HD | 349.54 (08:05 sip) | +0.3% | 348.43 | 8.42 (2.4%) | 328.15-363.36 | +0.1% / +7.2% | -1.3% | 4.9M |
| CAT | 562.41 (08:45 sip) | -0.2% | 563.40 | 25.03 (4.4%) | 508.11-613.57 | -1.1% / -14.9% | -4.5% | 3.4M |
| BA | 163.88 (08:49 sip) | -0.0% | 163.92 | 5.23 (3.2%) | 155.56-177.80 | -2.0% / -7.5% | -5.6% | 6.4M |
| DAL | 79.86 (08:49 sip) | +0.5% | 79.44 | 2.80 (3.5%) | 78.04-92.52 | -5.9% / -3.9% | -4.6% | 4.9M |
| UAL | 100.71 (07:25 sip) | -0.3% | 101.06 | 4.34 (4.3%) | 98.68-121.70 | -6.4% / -5.5% | -5.7% | 4.5M |

#### Today's biggest movers among 266 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| MSTR | 68.00 (08:49 sip) | +5.6% | 64.40 | 7.78 (12.1%) | 60.95-126.40 | -26.8% / -47.5% | -24.6% | 31.4M |
| COIN | 103.56 (09:03 iex) | +5.0% | 98.67 | 7.61 (7.7%) | 90.32-138.86 | -10.8% / -31.8% | -10.0% | 10.2M |
| NU | 12.51 (08:49 sip) | +4.2% | 12.01 | 0.52 (4.3%) | 11.23-13.52 | -2.0% / -8.6% | -6.9% | 63.9M |
| SNPS | 436.56 (08:49 sip) | +4.0% | 419.81 | 20.03 (4.8%) | 388.69-470.21 | -2.2% / -7.3% | -3.7% | 1.7M |
| HOOD | 71.38 (08:49 sip) | +2.9% | 69.38 | 4.56 (6.6%) | 61.26-86.15 | -3.1% / -21.2% | -6.0% | 19.7M |
| SMCI | 22.76 (08:49 sip) | +1.9% | 22.34 | 2.02 (9.1%) | 20.76-31.19 | -10.0% / -29.1% | -12.8% | 42.4M |
| CMG | 38.81 (08:40 sip) | +1.7% | 38.15 | 1.09 (2.9%) | 34.83-39.69 | +3.2% / +13.9% | -0.5% | 13.2M |
| CDNS | 310.70 (08:45 sip) | +1.2% | 307.00 | 14.35 (4.7%) | 278.09-339.65 | -0.1% / -5.0% | -1.6% | 2.1M |
| LULU | 90.56 (08:49 sip) | -5.8% | 96.12 | 4.74 (4.9%) | 95.11-112.81 | -8.0% / -5.9% | -7.5% | 3.1M |
| NET | 363.33 (08:49 sip) | -3.4% | 376.00 | 25.03 (6.7%) | 265.74-389.00 | +18.4% / +18.6% | +13.1% | 4.2M |
| ZS | 278.00 (08:49 sip) | -3.3% | 287.36 | 21.48 (7.5%) | 180.47-309.58 | +24.3% / +27.3% | +11.4% | 4.1M |
| CRWD | 250.02 (08:49 sip) | -2.8% | 257.23 | 18.63 (7.2%) | 194.70-278.37 | +10.4% / +5.3% | +10.4% | 13.1M |
| ASML | 1,296.72 (08:49 sip) | -2.5% | 1,329.57 | 63.55 (4.8%) | 1,235.10-1,563.46 | -3.3% / -14.0% | -0.2% | 1.8M |
| SNDK | 87.50 (08:57 iex) | -2.3% | 89.60 | 11.44 (12.8%) | 67.02-126.38 | -6.2% / -36.5% | -4.5% | 119.1M |
| FTNT | 180.25 (08:49 sip) | -2.3% | 184.56 | 10.07 (5.5%) | 119.65-186.37 | +31.1% / +17.8% | +26.8% | 5.8M |
| ENTG | 144.01 (07:05 sip) | -2.2% | 147.31 | 12.68 (8.6%) | 116.58-170.99 | +1.6% / -0.8% | -5.1% | 3.2M |
