## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Wednesday 2026-12-30. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,088.59**
- Cash: $112,849.39
- Session P&L so far: -0.08% (new entries are blocked at -3.0%)
- Gross exposure: $20,772 (20% of equity, cap 150%)
- Net exposure: $+1,250 (+1%, cap +/-100%)
- Risk at stake (entry to stop): $1,016 (0.99% of equity, cap 4.0%) — 3.01% left for new plays
- Slots: 1 open + 1 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| ORCL | short | 84 | 118.33 | 116.20 | +179 (+1.8%) | -9% | 124.30 | 108.40 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **ORCL**, opened 2026-12-29 (session 2 of at most 10), submitted with stop 124.3 and target 108.4, P 40%. Thesis: ORCL ran about 30% in two weeks (92 to 126) after its Dec 14 results, partly on the funding worry easing. A report that its largest customer is missing targets hits the backlog-funding question directly; a half-gap bounce should fail and give back part of the post-earnings extension toward 108. Invalidation: OpenAI publicly refutes the report with figures (e.g. Q4 revenue met plan), an OpenAI funding round is announced closing at or above $1.25T, or the FT corrects or retracts the story.

### Resting entries (unfilled, carried from earlier sessions)

*These are live GTC orders and fill without you. Re-proposing the name in `plays` is rejected; to change the levels use `manage` with `update`, to withdraw the idea use `manage` with `close`. Unfilled entries are cancelled after 5 days and before every weekend or market holiday.*

| Symbol | Side | Qty | Entry | Type | Stop | Target | Submitted |
|---|---|---|---|---|---|---|---|
| CCL | long | 381 | 28.90 | limit | 27.55 | 30.45 | 2026-12-28 |

### Your record

59 closed trades: 19W / 40L, total +1.37R, net $+2,928 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 59 | 20 | 34 | +0.02R |
| The same trades, bracket left alone | 59 | | | +0.03R |
| Ideas you passed on, or the caps dropped | 227 | 62 | 136 | -0.08R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 10 | 30% |
| 30%-35% | 99 | 33% |
| 35%-40% | 108 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 6 | 17% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 252 brackets reached target first. Your Brier score is 0.219; saying 33% every time scores 0.220.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| LYFT | short | close | +0.74R | $+383 | 33% |
| BA | short | stop | -1.00R | $-519 | 35% |
| AMGN | long | stop | -0.94R | $-475 | 39% |
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| ORCL | 116.22 (08:49 sip) | +0.8% | 115.26 | 5.61 (4.9%) | 92.27-126.00 | +5.9% / -0.9% | -4.7% | 36.4M |
| CCL | 30.02 (08:45 sip) | +0.6% | 29.85 | 0.98 (3.3%) | 28.02-31.77 | +0.9% / +3.2% | -4.0% | 19.7M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 737.13 (08:49 sip) | +0.1% | 736.27 | 11.22 (1.5%) | 685.53-740.47 | +2.0% / +0.1% | +0.7% | 50.8M |
| QQQ | 678.11 (09:03 iex) | +0.5% | 674.72 | 14.20 (2.1%) | 625.25-683.49 | +2.5% / +0.7% | -0.5% | 42.7M |
| IWM | 266.97 (09:04 iex) | +0.1% | 266.58 | 4.01 (1.5%) | 255.45-277.13 | -0.3% / -1.7% | -0.4% | 22.5M |
| DIA | 503.91 (08:49 sip) | +0.0% | 503.80 | 6.46 (1.3%) | 474.51-512.99 | +1.1% / -0.7% | +1.3% | 2.6M |
| TLT | 79.17 (08:49 sip) | -0.4% | 79.45 | 0.58 (0.7%) | 79.27-82.08 | -1.1% / -1.1% | -0.7% | 32.8M |
| GLD | 323.38 (08:49 sip) | -0.3% | 324.24 | 6.28 (1.9%) | 323.92-352.91 | -3.8% / -7.2% | -2.1% | 8.3M |
| USO | 130.11 (08:49 sip) | -2.3% | 133.13 | 3.68 (2.8%) | 126.79-146.56 | -2.4% / -7.9% | -3.5% | 2.3M |
| SMH | 448.93 (08:49 sip) | +1.1% | 444.03 | 18.69 (4.2%) | 408.18-472.50 | +0.5% / -5.9% | -4.7% | 8.9M |
| XLK | 167.50 (08:30 sip) | +0.7% | 166.30 | 4.35 (2.6%) | 151.71-169.67 | +2.7% / -1.0% | -1.4% | 11.5M |
| XLF | 55.91 (08:45 sip) | -0.1% | 55.97 | 0.73 (1.3%) | 52.29-57.34 | +1.4% / -0.2% | +1.9% | 36.7M |
| XLE | 62.63 (08:49 sip) | -0.8% | 63.11 | 1.20 (1.9%) | 56.33-63.81 | +3.7% / +0.4% | +4.2% | 29.6M |
| XLV | 181.65 (08:45 sip) | -0.0% | 181.71 | 2.49 (1.4%) | 172.85-185.79 | +0.9% / +0.1% | +2.0% | 10.3M |
| XLI | 169.17 (08:49 sip) | +0.0% | 169.13 | 2.50 (1.5%) | 157.79-172.47 | +1.7% / +1.9% | +1.4% | 7.8M |
| XLY | 118.59 (08:49 sip) | +0.1% | 118.42 | 1.73 (1.5%) | 112.24-121.54 | +1.0% / +1.0% | +0.7% | 6.9M |
| XLP | 89.08 (08:00 sip) | -0.2% | 89.24 | 1.20 (1.3%) | 86.06-92.81 | +0.2% / +0.1% | +2.3% | 14.4M |
| XLU | 43.58 (07:45 sip) | -0.0% | 43.59 | 0.58 (1.3%) | 41.33-44.54 | +1.3% / +1.6% | +1.8% | 20.0M |
| XLB | 49.92 (08:49 sip) | -0.1% | 49.98 | 0.80 (1.6%) | 46.95-52.53 | +0.4% / -1.4% | +2.3% | 11.1M |
| XLRE | 44.89 (08:49 sip) | +0.0% | 44.87 | 0.55 (1.2%) | 42.71-45.29 | +2.4% / +3.5% | +2.1% | 6.6M |
| XLC | 115.97 (08:00 sip) | -0.0% | 116.02 | 2.01 (1.7%) | 106.66-118.09 | +3.7% / +7.7% | +0.7% | 6.3M |
| KRE | 61.24 (08:35 sip) | +0.1% | 61.18 | 1.05 (1.7%) | 59.42-69.11 | -2.8% / -9.8% | +0.8% | 24.3M |
| XHB | no trade today | - | 95.21 | 1.95 (2.1%) | 94.22-104.44 | -3.3% / -4.5% | +0.3% | 1.8M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 342.82 (09:00 iex) | -0.2% | 343.40 | 6.12 (1.8%) | 323.20-354.70 | +0.4% / -0.6% | +0.4% | 41.2M |
| MSFT | 462.19 (08:49 sip) | +0.1% | 461.84 | 12.15 (2.6%) | 418.67-484.79 | +1.7% / -6.2% | +0.7% | 25.7M |
| NVDA | 141.17 (08:49 sip) | +0.8% | 140.11 | 6.48 (4.6%) | 118.25-159.72 | +2.6% / -14.6% | -0.9% | 253.5M |
| AMZN | 274.80 (08:49 sip) | +0.3% | 273.99 | 5.79 (2.1%) | 245.56-275.60 | +4.8% / +6.0% | +1.6% | 38.5M |
| GOOGL | 285.81 (08:49 sip) | +0.1% | 285.55 | 8.00 (2.8%) | 259.00-301.45 | +0.9% / -1.6% | -1.6% | 31.6M |
| META | 720.14 (08:49 sip) | -0.3% | 722.07 | 22.12 (3.1%) | 621.97-744.64 | +6.0% / +11.3% | -0.1% | 13.4M |
| TSLA | 386.65 (08:49 sip) | +0.6% | 384.24 | 13.72 (3.6%) | 343.60-430.50 | +0.2% / +0.1% | -1.9% | 32.1M |
| AVGO | 402.64 (08:49 sip) | +1.2% | 397.98 | 16.84 (4.2%) | 300.20-405.65 | +10.9% / +17.0% | -0.5% | 32.6M |
| AMD | 481.80 (08:49 sip) | +1.0% | 476.95 | 28.06 (5.9%) | 402.69-515.64 | +3.8% / -1.2% | -5.5% | 23.6M |
| ORCL | 116.22 (08:49 sip) | +0.8% | 115.26 | 5.61 (4.9%) | 92.27-126.00 | +5.9% / -0.9% | -4.7% | 36.4M |
| NFLX | 62.93 (08:49 sip) | -0.2% | 63.03 | 1.90 (3.0%) | 57.93-65.75 | +3.1% / +1.5% | -0.1% | 39.8M |
| CRM | 156.75 (08:45 sip) | +0.3% | 156.29 | 5.06 (3.2%) | 152.72-196.02 | -6.7% / -20.8% | +0.6% | 10.2M |
| JPM | 311.14 (08:30 sip) | -0.0% | 311.19 | 5.54 (1.8%) | 288.09-329.91 | +0.9% / -3.8% | +1.7% | 8.2M |
| GS | 816.42 (08:45 sip) | +0.3% | 813.62 | 17.47 (2.1%) | 770.09-859.20 | +0.2% / -4.2% | -0.9% | 2.0M |
| BAC | 47.12 (08:56 iex) | -0.1% | 47.19 | 0.92 (1.9%) | 43.55-49.02 | +1.6% / -2.3% | +0.6% | 43.6M |
| XOM | 161.50 (08:49 sip) | -0.8% | 162.84 | 3.25 (2.0%) | 145.68-166.03 | +3.1% / -1.3% | +4.5% | 13.3M |
| CVX | 213.75 (08:49 sip) | -0.6% | 215.13 | 4.24 (2.0%) | 190.45-217.83 | +4.0% / +0.9% | +5.3% | 7.7M |
| LLY | 1,348.88 (08:49 sip) | -0.1% | 1,350.39 | 25.77 (1.9%) | 1,285.35-1,451.26 | -1.1% / -1.1% | +2.7% | 2.8M |
| UNH | 353.28 (08:49 sip) | -0.2% | 353.85 | 8.43 (2.4%) | 325.25-370.14 | +1.0% / -5.1% | +1.5% | 5.8M |
| JNJ | 259.35 (08:45 sip) | -0.2% | 259.80 | 4.62 (1.8%) | 249.91-273.11 | -0.1% / -2.6% | +2.1% | 7.2M |
| WMT | 124.39 (08:49 sip) | -0.2% | 124.61 | 2.06 (1.7%) | 118.28-129.31 | +0.6% / +0.0% | +2.4% | 22.6M |
| COST | 1,054.39 (08:45 sip) | -0.2% | 1,056.83 | 16.32 (1.5%) | 997.06-1,118.45 | -0.1% / +1.6% | +2.5% | 2.1M |
| HD | 329.64 (08:49 sip) | -0.2% | 330.36 | 5.64 (1.7%) | 323.23-363.36 | -2.9% / -2.2% | +0.9% | 3.9M |
| CAT | 587.54 (08:35 sip) | +0.6% | 584.00 | 16.39 (2.8%) | 528.00-604.67 | +2.7% / -1.9% | +0.4% | 2.9M |
| BA | 160.97 (08:45 sip) | +0.1% | 160.87 | 3.86 (2.4%) | 147.97-177.80 | -0.3% / -4.4% | -0.2% | 7.7M |
| DAL | 84.40 (08:49 sip) | +1.5% | 83.14 | 2.46 (3.0%) | 78.04-87.09 | +1.2% / +0.2% | +1.1% | 5.4M |
| UAL | 110.50 (08:49 sip) | +2.4% | 107.88 | 3.95 (3.7%) | 98.68-114.00 | +1.2% / +0.9% | +1.3% | 3.6M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| OKTA | 251.45 (08:49 sip) | +3.7% | 242.50 | 10.99 (4.5%) | 190.00-244.99 | +11.6% / +18.5% | +8.1% | 3.6M |
| CRWD | 271.56 (08:49 sip) | +3.2% | 263.13 | 11.09 (4.2%) | 222.05-278.37 | +6.0% / +9.6% | +2.7% | 10.5M |
| ZS | 302.77 (08:49 sip) | +3.1% | 293.71 | 12.06 (4.1%) | 246.24-309.58 | +6.1% / +20.7% | +2.6% | 2.2M |
| PANW | 522.30 (08:49 sip) | +2.9% | 507.71 | 19.90 (3.9%) | 386.44-513.68 | +9.6% / +28.3% | +2.9% | 7.8M |
| NET | 408.96 (08:49 sip) | +2.9% | 397.54 | 21.70 (5.5%) | 303.64-403.26 | +9.5% / +23.0% | -0.1% | 5.9M |
| ABT | 110.00 (08:49 sip) | +2.8% | 106.98 | 2.07 (1.9%) | 100.40-108.88 | +1.7% / +1.0% | +1.4% | 6.8M |
| FTNT | 213.69 (08:49 sip) | +2.7% | 208.01 | 8.20 (3.9%) | 141.96-209.69 | +15.7% / +32.4% | +6.6% | 6.4M |
| TSM | 349.80 (08:49 sip) | +2.1% | 342.59 | 11.96 (3.5%) | 317.30-380.93 | -1.2% / -8.0% | -4.3% | 12.3M |
| HUM | 439.00 (07:50 sip) | -1.5% | 445.49 | 14.70 (3.3%) | 399.19-446.04 | +4.4% / +5.8% | +1.5% | 1.3M |
| PINS | 19.59 (08:05 sip) | -1.3% | 19.85 | 0.85 (4.3%) | 18.53-22.34 | -2.4% / -0.9% | -3.0% | 12.4M |
| EBAY | 97.63 (07:55 sip) | -1.2% | 98.86 | 3.39 (3.4%) | 96.00-111.17 | -4.2% / -12.4% | -0.2% | 5.1M |
| OXY | 52.69 (08:49 sip) | -1.2% | 53.34 | 1.21 (2.3%) | 47.66-56.71 | +2.1% / -4.4% | +4.6% | 8.1M |
| PSX | 258.69 (08:49 sip) | -1.2% | 261.85 | 6.69 (2.6%) | 226.90-262.47 | +5.9% / +2.5% | +5.3% | 3.2M |
| COP | 138.03 (08:30 sip) | -1.1% | 139.56 | 3.14 (2.2%) | 122.00-142.80 | +4.4% / +1.2% | +5.4% | 6.7M |
| MOS | 21.82 (08:35 sip) | -1.1% | 22.06 | 0.83 (3.7%) | 19.98-23.13 | +3.3% / +8.2% | +0.4% | 12.4M |
| DVN | 43.65 (08:25 sip) | -1.1% | 44.12 | 1.08 (2.4%) | 39.30-45.31 | +4.3% / -0.5% | +4.9% | 12.5M |
