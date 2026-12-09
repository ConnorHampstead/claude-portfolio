## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **10:05 ET** (15:05 UTC, 16:05 Stockholm), Wednesday 2026-12-09. The cash session opened 35 min ago and closes at 16:00 ET (22:00 Stockholm).
- Equity: **$104,297.69**
- Cash: $65,986.48
- Session P&L so far: +0.32% (new entries are blocked at -3.0%)
- Gross exposure: $66,659 (64% of equity, cap 150%)
- Net exposure: $+49,413 (+47%, cap +/-100%)
- Risk at stake (entry to stop): $3,081 (2.95% of equity, cap 4.0%) — 1.05% left for new plays
- Slots: 5 open + 1 resting entries of 8 — you may add at most 2 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 483.75 | +63 (+0.4%) | +17% | 468.00 | 507.00 |
| DOCU | long | 99 | 86.94 | 88.09 | +114 (+1.3%) | +8% | 81.80 | 97.40 |
| LYFT | short | 559 | 15.76 | 15.43 | +187 (+2.1%) | -8% | 16.70 | 13.25 |
| RBLX | long | 122 | 62.00 | 69.22 | +881 (+11.6%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 726.63 | +79 (+0.6%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 6 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **DOCU**, opened 2026-12-09 (session 1 of at most 10), submitted with stop 81.8 and target 97.4, P 37%. Thesis: Post-earnings drift after a beat-and-raise gap to a 52-week high, in a tape rotating out of AI hardware into application software. Buy a pullback toward Friday's 86.21 low instead of the extension. Invalidation: DocuSign cuts or withdraws the FY27 guidance raised Dec 3; a broker downgrade of DOCU dated after Dec 4; or a CEO/CFO departure announcement.
- **LYFT**, opened 2026-12-08 (session 2 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.
- **RBLX**, opened 2026-12-07 (session 3 of at most 10), submitted with stop 57.8 and target 70.4, P 36%. Thesis: Big-bank upgrade with a 67% PT raise on a stock up ~35% in a month while the Nasdaq fell, breaking above its 59.91 20-day high and well above the $52.46 pre-Q3 close. Buy a fade toward the breakout rather than the gap. Invalidation: A broker downgrade of RBLX dated after Dec 7; BofA withdraws the call; or Roblox announces a negative bookings/DAU update or a new federal/state enforcement action after Dec 7.
- **SPY**, opened 2026-11-27 (session 9 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| SNPS | long | 26 | 427.00 | limit | 407.00 | 470.00 | 2026-12-09 |

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 175 | 53 | 107 | -0.09R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 74 | 35% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 34% of 210 brackets reached target first. Your Brier score is 0.225; saying 34% every time scores 0.225. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 484.28 (10:04 iex) | +0.7% | 481.12 | 481.08 / 477.00-487.00 | 12.94 (2.7%) | 432.75-488.53 | +3.6% / +7.9% | +3.1% | 2.7M |
| DOCU | 88.24 (10:03 iex) | -0.6% | 88.76 | 88.40 / 86.78-88.47 | 4.70 (5.3%) | 74.15-93.34 | +11.1% / +14.1% | +14.0% | 3.1M |
| LYFT | 15.43 (10:05 iex) | +0.1% | 15.41 | 15.15 / 15.15-15.46 | 0.93 (6.1%) | 14.96-18.25 | -8.7% / -7.5% | -11.1% | 10.8M |
| RBLX | 69.25 (10:05 iex) | +1.2% | 68.43 | 68.50 / 68.01-69.60 | 3.94 (5.8%) | 43.43-69.47 | +27.2% / +35.2% | +17.9% | 10.1M |
| SPY | 726.63 (10:05 iex) | +0.3% | 724.36 | 722.22 / 721.95-727.39 | 14.60 (2.0%) | 686.75-763.04 | -1.0% / -3.7% | -2.0% | 57.3M |
| SNPS | 444.45 (10:05 iex) | +5.9% | 419.81 | 449.59 / 437.31-467.27 | 20.03 (4.8%) | 388.69-470.21 | -2.2% / -7.3% | -3.7% | 1.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 726.63 (10:05 iex) | +0.3% | 724.36 | 722.22 / 721.95-727.39 | 14.60 (2.0%) | 686.75-763.04 | -1.0% / -3.7% | -2.0% | 57.3M |
| QQQ | 653.76 (10:05 iex) | +0.6% | 649.73 | 646.68 / 646.48-654.51 | 20.18 (3.1%) | 606.23-695.57 | -1.2% / -6.5% | -3.0% | 54.1M |
| IWM | 272.56 (10:04 iex) | +0.8% | 270.49 | 270.53 / 270.25-272.89 | 5.34 (2.0%) | 256.32-283.72 | -0.7% / -1.9% | -1.8% | 24.8M |
| DIA | 509.44 (09:59 iex) | +0.4% | 507.52 | 506.21 / 505.80-509.87 | 8.40 (1.7%) | 479.40-526.46 | +0.0% / -1.2% | -0.3% | 3.1M |
| TLT | 80.89 (10:05 iex) | +0.6% | 80.38 | 80.90 / 80.64-80.90 | 0.79 (1.0%) | 78.80-82.48 | +0.1% / +0.9% | +0.6% | 37.8M |
| GLD | 347.69 (10:05 iex) | +0.9% | 344.61 | 346.72 / 346.42-347.84 | 8.37 (2.4%) | 313.96-371.88 | +0.6% / -4.9% | +4.2% | 11.0M |
| USO | 138.59 (10:04 iex) | +1.0% | 137.17 | 137.96 / 137.96-138.96 | 4.39 (3.2%) | 132.28-147.02 | -1.8% / -7.7% | -4.4% | 3.2M |
| SMH | 432.13 (10:04 iex) | +2.2% | 422.91 | 422.18 / 421.76-432.13 | 28.82 (6.8%) | 393.88-516.65 | -6.9% / -18.3% | -9.5% | 11.6M |
| XLK | 160.51 (10:04 iex) | +0.6% | 159.55 | 158.38 / 158.31-160.83 | 6.57 (4.1%) | 148.09-176.49 | -2.1% / -10.3% | -3.6% | 15.1M |
| XLF | 56.72 (10:05 iex) | +0.6% | 56.37 | 56.34 / 56.27-56.83 | 0.95 (1.7%) | 54.42-59.08 | -0.9% / +0.5% | -0.8% | 38.4M |
| XLE | 62.99 (10:04 iex) | +0.5% | 62.66 | 62.51 / 62.45-63.10 | 1.21 (1.9%) | 59.55-64.97 | +0.5% / -2.7% | -0.7% | 28.5M |
| XLV | 184.89 (10:05 iex) | -0.1% | 185.10 | 184.77 / 183.38-185.73 | 3.39 (1.8%) | 176.71-191.33 | +0.5% / +3.0% | +2.4% | 11.9M |
| XLI | 168.18 (10:05 iex) | +0.8% | 166.77 | 166.36 / 166.29-168.59 | 3.64 (2.2%) | 155.70-173.03 | +0.2% / -0.4% | -1.9% | 8.5M |
| XLY | 117.25 (10:05 iex) | +0.0% | 117.19 | 117.23 / 117.05-117.66 | 2.73 (2.3%) | 112.03-122.22 | -1.3% / +1.1% | -3.5% | 8.3M |
| XLP | 91.63 (10:05 iex) | -0.4% | 91.98 | 91.86 / 91.41-92.00 | 1.41 (1.5%) | 89.28-93.75 | +0.5% / +4.1% | +1.6% | 19.1M |
| XLU | 43.63 (10:05 iex) | -0.2% | 43.72 | 43.64 / 43.52-43.88 | 0.58 (1.3%) | 42.63-44.91 | -0.1% / +2.5% | -0.4% | 21.3M |
| XLB | 51.63 (10:05 iex) | +1.0% | 51.13 | 51.23 / 51.19-51.89 | 1.04 (2.0%) | 48.21-53.20 | -0.4% / +0.1% | -1.1% | 11.4M |
| XLRE | 44.11 (10:04 iex) | +0.1% | 44.07 | 43.88 / 43.80-44.19 | 0.62 (1.4%) | 42.40-44.78 | +0.5% / +2.7% | +1.2% | 7.0M |
| XLC | 112.07 (10:04 iex) | +0.3% | 111.77 | 111.96 / 111.44-112.17 | 2.78 (2.5%) | 99.75-112.16 | +4.3% / +3.9% | +0.8% | 6.4M |
| KRE | 65.88 (10:05 iex) | +0.4% | 65.63 | 65.69 / 65.45-66.15 | 1.42 (2.2%) | 64.82-73.61 | -5.8% / -6.9% | -4.7% | 18.7M |
| XHB | 102.84 (10:03 iex) | +1.8% | 101.03 | 102.15 / 102.06-103.45 | 2.57 (2.5%) | 96.34-104.88 | -0.5% / +1.5% | -1.0% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| AAPL | 352.70 (10:05 iex) | -0.4% | 354.05 | 353.56 / 351.16-353.85 | 7.47 (2.1%) | 340.56-360.83 | +0.7% / +2.6% | +0.8% | 41.4M |
| MSFT | 464.12 (10:05 iex) | -2.7% | 476.88 | 465.51 / 463.25-470.88 | 16.13 (3.4%) | 446.13-543.14 | -3.4% / -7.3% | +0.3% | 27.4M |
| NVDA | 132.21 (10:05 iex) | +1.8% | 129.86 | 129.96 / 129.71-134.39 | 13.02 (10.0%) | 124.30-177.26 | -14.4% / -31.9% | -17.0% | 377.9M |
| AMZN | 259.55 (10:05 iex) | +0.0% | 259.43 | 259.67 / 258.87-260.80 | 9.97 (3.8%) | 235.96-274.87 | +0.2% / +1.3% | -1.2% | 43.5M |
| GOOGL | 284.68 (10:05 iex) | +0.0% | 284.55 | 284.43 / 283.50-285.12 | 11.70 (4.1%) | 262.53-304.73 | -0.2% / -7.9% | -5.1% | 36.6M |
| META | 658.91 (10:05 iex) | -0.3% | 660.62 | 661.34 / 650.00-662.75 | 26.50 (4.0%) | 558.68-669.30 | +5.9% / +0.3% | +2.0% | 14.8M |
| TSLA | 357.24 (10:05 iex) | -2.0% | 364.70 | 359.20 / 356.69-361.20 | 22.46 (6.2%) | 344.33-430.50 | -6.5% / -4.6% | -14.1% | 34.4M |
| AVGO | 315.66 (10:05 iex) | +1.2% | 312.04 | 311.56 / 311.00-318.05 | 19.37 (6.2%) | 278.00-369.82 | -5.2% / -7.1% | -8.7% | 29.9M |
| AMD | 429.02 (10:05 iex) | +2.4% | 418.96 | 415.51 / 414.67-430.31 | 41.46 (9.9%) | 370.40-594.00 | -11.6% / -19.9% | -9.6% | 40.4M |
| ORCL | 99.20 (10:04 iex) | +2.1% | 97.18 | 97.36 / 97.22-100.62 | 7.11 (7.3%) | 92.27-130.77 | -12.3% / -21.4% | -11.0% | 30.1M |
| NFLX | 60.51 (10:05 iex) | +1.8% | 59.46 | 59.86 / 59.61-60.62 | 1.90 (3.2%) | 56.56-64.56 | -1.3% / -7.6% | -2.6% | 36.8M |
| CRM | 180.45 (10:04 iex) | -1.6% | 183.38 | 181.95 / 178.70-182.39 | 9.01 (4.9%) | 167.88-220.00 | -6.2% / -16.0% | -5.7% | 8.8M |
| JPM | 313.08 (10:05 iex) | +0.5% | 311.53 | 311.07 / 310.41-314.65 | 7.55 (2.4%) | 305.38-347.20 | -4.3% / -6.0% | -3.9% | 6.8M |
| GS | 819.28 (10:05 iex) | +1.6% | 806.23 | 804.59 / 803.05-821.74 | 28.37 (3.5%) | 768.19-926.99 | -4.7% / -7.6% | -4.5% | 2.5M |
| BAC | 46.90 (10:05 iex) | +0.8% | 46.54 | 46.53 / 46.31-47.02 | 1.08 (2.3%) | 45.96-50.73 | -3.9% / -7.5% | -3.8% | 34.9M |
| XOM | 163.88 (10:05 iex) | +0.7% | 162.74 | 162.89 / 162.35-164.13 | 3.20 (2.0%) | 156.67-170.63 | +0.2% / -3.3% | +0.4% | 13.6M |
| CVX | 213.45 (10:04 iex) | +0.5% | 212.45 | 211.95 / 211.83-213.88 | 4.11 (1.9%) | 204.31-218.22 | +0.4% / -1.1% | -0.5% | 8.0M |
| LLY | 1,417.45 (10:05 iex) | -0.5% | 1,424.10 | 1,415.00 / 1,406.72-1,429.00 | 38.81 (2.7%) | 1,341.46-1,475.25 | +1.5% / +8.0% | +3.4% | 3.0M |
| UNH | 362.27 (10:05 iex) | +0.2% | 361.58 | 358.75 / 356.00-363.52 | 15.13 (4.2%) | 317.09-412.53 | -0.7% / -5.2% | +3.8% | 7.8M |
| JNJ | 266.14 (10:05 iex) | -0.6% | 267.84 | 267.27 / 264.38-268.10 | 6.00 (2.2%) | 262.61-288.81 | -1.8% / +0.5% | +0.8% | 8.1M |
| WMT | 125.57 (10:05 iex) | -0.6% | 126.31 | 126.17 / 125.30-126.31 | 2.91 (2.3%) | 123.27-133.19 | -1.3% / +4.3% | -0.8% | 23.8M |
| COST | 1,080.80 (10:05 iex) | -0.5% | 1,085.86 | 1,085.31 / 1,078.00-1,086.21 | 18.52 (1.7%) | 1,028.49-1,118.45 | +0.7% / +8.0% | +0.8% | 2.5M |
| HD | 348.50 (10:05 iex) | +0.0% | 348.43 | 350.22 / 347.01-351.55 | 8.42 (2.4%) | 328.15-363.36 | +0.1% / +7.2% | -1.3% | 4.9M |
| CAT | 568.29 (10:04 iex) | +0.9% | 563.40 | 561.41 / 561.41-570.01 | 25.03 (4.4%) | 508.11-613.57 | -1.1% / -14.9% | -4.5% | 3.4M |
| BA | 163.85 (10:04 iex) | -0.0% | 163.92 | 163.88 / 162.69-164.53 | 5.23 (3.2%) | 155.56-177.80 | -2.0% / -7.5% | -5.6% | 6.4M |
| DAL | 81.00 (10:03 iex) | +2.0% | 79.44 | 79.12 / 78.97-81.42 | 2.80 (3.5%) | 78.04-92.52 | -5.9% / -3.9% | -4.6% | 4.9M |
| UAL | 103.56 (10:04 iex) | +2.5% | 101.06 | 100.68 / 100.30-104.19 | 4.34 (4.3%) | 98.68-121.70 | -6.4% / -5.5% | -5.7% | 4.5M |

#### Today's biggest movers among 265 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | Today open / low-high | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|---|
| COIN | 110.11 (10:05 iex) | +11.6% | 98.67 | 103.49 / 103.37-110.65 | 7.61 (7.7%) | 90.32-138.86 | -10.8% / -31.8% | -10.0% | 10.2M |
| MSTR | 70.33 (10:05 iex) | +9.2% | 64.40 | 67.63 / 67.62-70.61 | 7.78 (12.1%) | 60.95-126.40 | -26.8% / -47.5% | -24.6% | 31.4M |
| MU | 725.31 (10:05 iex) | +9.0% | 665.15 | 664.01 / 664.01-725.61 | 66.23 (10.0%) | 548.13-827.58 | -5.6% / -20.8% | -9.1% | 35.7M |
| NU | 12.88 (10:05 iex) | +7.2% | 12.01 | 12.60 / 12.52-12.97 | 0.52 (4.3%) | 11.23-13.52 | -2.0% / -8.6% | -6.9% | 63.9M |
| SMCI | 23.41 (10:05 iex) | +4.8% | 22.34 | 22.66 / 22.61-23.65 | 2.02 (9.1%) | 20.76-31.19 | -10.0% / -29.1% | -12.8% | 42.4M |
| HOOD | 72.54 (10:05 iex) | +4.6% | 69.38 | 70.85 / 70.70-73.16 | 4.56 (6.6%) | 61.26-86.15 | -3.1% / -21.2% | -6.0% | 19.7M |
| CMG | 39.81 (10:05 iex) | +4.4% | 38.15 | 38.81 / 38.76-40.05 | 1.09 (2.9%) | 34.83-39.69 | +3.2% / +13.9% | -0.5% | 13.2M |
| MCHP | 60.84 (10:05 iex) | +3.8% | 58.60 | 58.55 / 58.25-60.91 | 3.88 (6.6%) | 53.42-66.94 | -2.8% / -15.0% | -9.0% | 15.4M |
| ADBE | 212.48 (10:05 iex) | -3.7% | 220.58 | 217.92 / 211.24-218.55 | 8.69 (3.9%) | 213.38-251.34 | -3.5% / -7.7% | -1.1% | 3.9M |
| NET | 363.08 (10:05 iex) | -3.4% | 376.00 | 359.12 / 354.95-367.70 | 25.03 (6.7%) | 265.74-389.00 | +18.4% / +18.6% | +13.1% | 4.2M |
| LULU | 93.83 (10:04 iex) | -2.4% | 96.12 | 93.03 / 91.44-98.00 | 4.74 (4.9%) | 95.11-112.81 | -8.0% / -5.9% | -7.5% | 3.1M |
| CRWD | 251.43 (10:04 iex) | -2.3% | 257.23 | 247.70 / 246.00-253.23 | 18.63 (7.2%) | 194.70-278.37 | +10.4% / +5.3% | +10.4% | 13.1M |
| ZS | 281.02 (10:04 iex) | -2.2% | 287.36 | 277.37 / 274.83-282.57 | 21.48 (7.5%) | 180.47-309.58 | +24.3% / +27.3% | +11.4% | 4.1M |
| PM | 184.84 (10:05 iex) | -2.0% | 188.61 | 187.31 / 184.64-188.18 | 4.92 (2.6%) | 179.32-200.75 | -0.3% / -3.5% | +4.9% | 5.9M |
| RIVN | 11.61 (10:05 iex) | -1.9% | 11.84 | 12.14 / 11.29-12.21 | 0.63 (5.3%) | 10.28-14.28 | -1.8% / -7.3% | -5.0% | 27.9M |
| OKTA | 219.13 (10:05 iex) | -1.9% | 223.47 | 216.99 / 214.35-220.71 | 19.45 (8.7%) | 166.80-244.99 | +11.4% / +9.5% | +8.3% | 3.9M |
