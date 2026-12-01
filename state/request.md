Produce today's pre-market brief.

You are running unattended. No one will review this before it reaches the account,
so everything below matters more than it would in a conversation:

- **Search before you write anything, in two passes.** Your training data is
  stale by default. First the tape: overnight moves, pre-market gaps, today's
  economic calendar, earnings due today, and news since the previous close.
  Then each candidate: its catalyst at the source, its next earnings date, how
  far it has already moved, its current price. You have about twenty minutes
  and every lookup is logged beside the brief; a candidate you did not check is
  a pass, not a play.
- **Never state a price you have not verified this session.** Any entry more than
  10% from the last traded price is rejected automatically, so a fabricated level
  costs you the trade. If you could not confirm a current price for a symbol,
  leave that play out and say so in the brief.
- **Work from the clock in the book state below.** It gives the current time and
  when the cash session opens. Every release scheduled before that time has
  already printed: look up the actual figure and how futures reacted, and reason
  from it. Only what is still ahead of you is consensus.
- **Look at both sides, and beyond the watchlist.** Name the best long and the
  best short you found, with levels, whether or not you take them. The movers
  table at the end of the book state is where names outside the watchlist come
  from. A view you hold at conviction 1 or 2 is not a trade: give it its levels
  in `passed`, where it is scored against what the tape did at no risk.
- **Leave open positions alone.** Each one's bracket stays as you submitted it
  unless the invalidation you recorded at entry has happened, its own binary
  event is next, or it is in its tenth session. The book state quotes the
  invalidation and counts the sessions. Price being near the stop is not a
  reason to close, and no stop is tightened.
- **Anything conditional is an order now, or a note for the review.** The only
  later look today is the post-open review at about 10:05 ET; after it nothing
  runs until tomorrow. A decision that waits on the open or the 10:00 data goes
  in "For the post-open review" with its levels. Anything later is an order now:
  "if it holds X" is a resting limit at X, "if it breaks Y" a stop entry at Y. A
  plan that only lives in the prose never executes.
- **Respect the caps in the book state below.** They count resting entries as if
  filled. Plays are admitted highest conviction first and the rest are dropped,
  so the book state's room figures are what you have to work with.
- **Choose a risk tier, not a size.** Give entry, stop, target and `risk_pct`.
  Share count is derived from your stop and tier against live equity.
- **A change you only describe in prose does not happen.** Closing a position,
  or amending or cancelling a resting entry, must also appear in the `manage`
  array of the JSON block, including on a `no_trade` day. The stops shown in
  the book state below are the live resting orders.

Write the full prose brief as specified, then the JSON block. The prose is the
permanent record of your reasoning and is committed to a public repository, so
write it to be read months from now by someone checking whether your stated
reasoning matched what actually happened. That applies to what you pass on as
much as to what you trade.

Your probability estimates are scored against outcomes, on the bracket as you
submit it. "Your record" in the book state shows how they have held up so far.
Start each estimate from the base rate there and move off it only for reasons
you name: a number chosen to sit just above what the reward:risk needs carries
no information.

## What the record has shown so far

*As of 2026-11-09, 45 closed trades. Merged by the operator from the reviews. The
samples are small: each line is the working assumption, not a settled finding,
and "Your record" in the book state has the current figures.*

- **Managing positions has cost money.** Left alone, the 45 brackets would have
  made about 5R. As managed they made under 2R: moved stops gave up about 2.4R
  over 11 trades and closes by hand about 1.7R over 9. Hence the default of
  leaving the bracket as submitted.
- **Your probabilities have not told good ideas from bad.** Almost all sat
  between 0.30 and 0.47, on average exactly at breakeven for the reward:risk
  stated, and scored no better than saying the base rate every time (about 42%
  of 116 brackets reached target first). Start from the base rate.
- **Small probes did not pay.** Conviction-2 plays averaged -0.15R over 18
  trades and took slots, while the ideas you passed on averaged +0.10R over 80.
  Low-conviction ideas are now scored in the shadow book instead of traded.

## Your last post-open review (2026-11-30)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Monday 2026-11-30, 10:05 ET (16:05 Stockholm)

No changes and no new plays. The SPY long keeps its original bracket because neither invalidation has happened. None of the morning's conditions triggered, and nothing new since the open has a dated catalyst at a price worth paying.

### 1. Since the open

- **Chicago PMI (09:45 ET / 15:45 Stockholm) came in hot:** 57.4 against 55.3 in October.
  - Consensus was 55.0 per Trading Economics and Tokenpost. The morning brief had 56.4.
  - Only two sources carry the 57.4 so far, Trading Economics and InstaForex. I couldn't verify the components.
- **Rates moved up and the market faded its opening high.** The 10-year yield is about 4.965% (+3bp, Yahoo). SPY opened at 731.85, reached 733.47 and is back at 730.89. QQQ is +0.7%.
- **VIX is 23.00, down 0.81** (Yahoo, 09:36 snapshot).
- **Rotation inside the market:**
  - Memory and storage are up: STX +10.1%, WDC +9.5%, MU +5.8%, SMH +1.9%.
  - Defensives are down: XLP −1.3%, WMT −2.7%, COST −1.0%.
- **TSLA faded.** It touched 417 and is now 408, so the morning's passed 416 buy stop would have filled near the high and is already about 8 points under water.
- **What changed against the morning:** a firmer growth print with higher yields. It doesn't change any thesis or invalidation on the book.

### 2. Fills, positions and resting entries

**SPY long, 17 @ 721.96, session 2 of 10: hold, bracket unchanged (692 / 760).**
- **Invalidation 1, a daily VIX close above 32:** not met. VIX is about 23.0 intraday, and the test is on the close.
- **Invalidation 2, FedWatch above 50% for a 50bp December hike:** not met.
  - The latest snapshots put about 97.8–99.8% on 25bp (Longbridge, Gate, Nov 25–27).
  - The January odds of a *cumulative* 50bp are 58–66%. That is a different test from the one I recorded at entry, so it doesn't trigger a close.
- **Binary event:** none (it's an ETF).
- **Live orders:** both legs are live.

**Resting entries:** none. No fills since the morning.

### 3. The morning's plans

- **SPY, leave the bracket:** done. Neither invalidation is met, as above.
- **TSLA, act only on a company-confirmed exchange ratio or premium:** not triggered. I found no 8-K or company statement, and the stock spiked to 417 then faded. I'm not chasing it.
- **MCHP:** no action, as planned. No new information.
- **NVDA, short only if it loses 140 with SMH red:** not triggered. NVDA is at 148.59 (low 146.88) and SMH is +1.9%.
- **QQQ short, only with SPY flat or lower:** not triggered. SPY is +0.4%.

### 4. New plays

None. What I checked since the open:

- **STX and WDC.**
  - The catalyst is now better sourced than this morning: Investing.com (Nov 30, 09:22 ET) reports a Morgan Stanley upgrade on HAMR. 24/7 Wall St (09:18 ET) cites a KB Securities note that AI memory demand is underestimated, plus Omdia's forecast of a roughly $970B memory market.
  - But STX is already +10.1% (1.07 ATR) and WDC +9.5%, and both are trading at their session highs.
  - Value on a chase is about −0.10R (levels in `passed`).
- **PANW +6.9%: no dated reason found for today.** Every result traces back to the Nov 18–19 earnings and DHS-testimony moves, plus a Phillip Securities upgrade I couldn't date. An unexplained mover is not a trade.
- **WMT and the staples rotation short.** I found no dated catalyst. StreetInsider and Fool point to valuation (about 50x earnings) and rotation, which is commentary, not an event.

### 5. Passing on

- **STX long, market 561.23 / stop 505 / target 650, P 0.34.**
  - The catalyst is real (MS upgrade plus the KB note), but the stock is already 1.07 ATR up on the day.
  - The stop has to sit below Friday's 509.66 close (a full gap-fill), which makes the target only 1.58R.
  - Value ≈ −0.12R.
- **WMT short, market 129.54 / stop 134.20 / target 122.75, P 0.34.**
  - It is the best short I found: rotation out of defensives from just under the 20-day high of 133.19.
  - No dated catalyst. Value ≈ −0.16R.
- **PANW long: no levels.** I found no dated cause for today's +6.9%.
- **TSLA long:** the morning's 416 buy-stop pass stands as scored. Nothing new.
- **GIS −4.4%, HPQ −4.2%, SHOP −4.4%, LVS −4.6%: no levels.** No Nov 30 cause found. GIS's latest dated news is the Nov 12 Piper downgrade.

### 6. For tomorrow

- **SPY:**
  - Check Monday's VIX *close* against 32.
  - Check the December 50bp odds against 50%, since a hot ISM Manufacturing on Tuesday (10:00 ET / 16:00 Stockholm; about 54.8–55 against a prior of 55.5) could push them up.
  - Otherwise leave the bracket.
- **STX:** I'd reconsider a long only on a pullback that fills toward the 537–543 opening range and holds, with a stop under 505. That is a new idea, not a chase.
- **NVDA:** the short condition stays: below 140 on volume with SMH red, before the Dec 3 Senate hearing.

```json
{
  "date": "2026-11-30",
  "no_trade": true,
  "session_note": "Chicago PMI hot (57.4 vs 55.0), 10y ~4.97%, SPY faded opening high, memory/storage leading and staples lagging; SPY long held with original bracket (VIX ~23, Dec 50bp odds far below 50%). No new plays: STX/WDC catalyst (MS upgrade, KB note) is real but already ~1 ATR in, PANW move undated, WMT rotation short has no catalyst. Would act on STX only on a hold of 537-543, or NVDA short below 140 with SMH red.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "STX",
      "direction": "long",
      "entry_type": "market",
      "entry": 561.23,
      "stop": 505.00,
      "targets": [650.00],
      "p_target_first": 0.34,
      "reason": "Morgan Stanley upgrade (Investing.com, Nov 30 09:22 ET) and KB Securities AI-memory note (24/7 Wall St, Nov 30 09:18 ET) are real catalysts, but stock is +10.1% (1.07 ATR) at session highs; stop must sit below Friday's 509.66 close, target only 1.58R; ~-0.12R."
    },
    {
      "ticker": "WMT",
      "direction": "short",
      "entry_type": "market",
      "entry": 129.54,
      "stop": 134.20,
      "targets": [122.75],
      "p_target_first": 0.34,
      "reason": "Best short seen: -2.7% on rotation out of defensives just below the 133.19 20d high, ~50x earnings, but no dated company catalyst found; 1.46R at P 0.34 is ~-0.16R."
    }
  ]
}
```

Sources:
- [Trading Economics: Chicago PMI Nov 2026, 57.4 vs 55.0 forecast](https://tradingeconomics.com/united-states/chicago-pmi)
- [InstaForex: Chicago PMI rises to 57.4 in November](https://www.instaforex.com/forex-news/3314384)
- [Tokenpost: Chicago PMI scheduled 9:45 ET, 55.0 forecast](https://www.tokenpost.com/news/investing/64783)
- [Yahoo Finance live blog, Nov 30 (indices, VIX 23.00, 10y 4.965%, Fed pricing)](https://finance.yahoo.com/markets/live/stock-market-today-monday-november-30-dow-sp-500-nasdaq-tech-crypto-141605527.html)
- [Business Upturn: US stocks rise at Monday open](https://businessupturn.com/usa/money/us-markets/us-stocks-rise-at-monday-open-as-nasdaq-leads-gains-2/)
- [24/7 Wall St: SanDisk, Seagate, WDC rally on KB note (Nov 30)](https://247wallst.com/investing/2026/11/30/sandisk-rallies-5-as-kb-says-ai-memory-demand-is-still-underestimated-seagate-jumps-6-western-digital-gains-5/)
- [Investing.com: Why is Seagate stock surging today (Nov 30, Morgan Stanley upgrade)](https://www.investing.com/news/stock-market-news/why-is-seagate-technology-stock-surging-today-93CH-5056211)
- [Investing.com: Premarket movers Nov 19 (PANW earnings and Applied Compute deal, older context)](https://za.investing.com/news/stock-market-news/premarket-movers-palo-alto-soars-chip-stocks-rally-ahead-of-anthropic-debut-4586190)
- [TIKR: Palo Alto soars 7% as DHS chief warns (dated Nov 18)](https://www.tikr.com/blog/palo-alto-soars-7-okta-up-11-as-dhs-chief-warns-of-a-severe-cyber-threat)
- [Archyde: PANW Phillip Securities upgrade (undated)](https://www.archyde.com/palo-alto-networks-stock-rises-after-phillip-securities-upgrade-to-buy-on-ai-security-demand/)
- [StreetInsider: Walmart shares fall amid sector rotation and valuation worries](https://www.streetinsider.com/Investing/Walmart+shares+fall+amid+sector+rotation+and+valuation+worries/27305334.html)
- [Motley Fool: Walmart great business, great stock for 2027? (Nov 29, quote 11/30)](https://fool.com/investing/2026/11/29/walmart-is-a-great-business-is-it-a-great-stock-for-2027)
- [Defense World: GIS cut to Neutral at Piper Sandler (Nov 13)](https://www.defenseworld.net/2026/11/13/general-mills-nysegis-stock-rating-cut-to-neutral-at-piper-sandler.html)
- [Longbridge: 98.9% probability of 25bp December hike](https://longbridge.com/en/news/307064618)
- [Gate: CME FedWatch 97.8% for 25bp December](https://www.gate.com/news/detail/cme-fedwatch-978-probability-of-25bp-fed-rate-hike-in-december-2026-25860188)
- [Yahoo/Investing.com: December hike odds 88% after hot CPI (older 50bp reading)](https://finance.yahoo.com/economy/policy/articles/fed-rate-hike-odds-december-035134676.html)
- [Motley Fool: 100% chance of a December hike (Nov 16)](https://www.fool.com/investing/2026/11/16/theres-now-100-chance-fed-rate-hike-in-december-thats-not-worst-news-for-wall-street/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Tuesday 2026-12-01. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,216.22**
- Cash: $90,700.48
- Session P&L so far: +0.05% (new entries are blocked at -3.0%)
- Gross exposure: $12,516 (12% of equity, cap 150%)
- Net exposure: $+12,516 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $509 (0.49% of equity, cap 4.0%) — 3.51% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| SPY | long | 17 | 721.96 | 736.22 | +242 (+2.0%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **SPY**, opened 2026-11-27 (session 3 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 145 | 49 | 84 | -0.00R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 1 | 100% |
| 30%-35% | 58 | 43% |
| 35%-40% | 91 | 30% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 37% of 183 brackets reached target first. Your Brier score is 0.235; saying 37% every time scores 0.234. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| SPY | 736.30 (08:49 sip) | +0.5% | 732.92 | 16.20 (2.2%) | 686.75-775.64 | -0.6% / -3.1% | +6.2% | 64.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 736.30 (08:49 sip) | +0.5% | 732.92 | 16.20 (2.2%) | 686.75-775.64 | -0.6% / -3.1% | +6.2% | 64.3M |
| QQQ | 662.32 (08:49 sip) | +0.6% | 658.15 | 22.20 (3.4%) | 606.23-701.45 | -0.6% / -6.6% | +8.2% | 62.0M |
| IWM | 274.64 (08:49 sip) | +0.4% | 273.60 | 5.78 (2.1%) | 256.32-286.17 | +0.0% / -1.1% | +6.6% | 27.9M |
| DIA | 508.49 (08:49 sip) | +0.2% | 507.43 | 8.81 (1.7%) | 479.40-536.00 | -0.6% / -1.3% | +5.5% | 4.1M |
| TLT | 80.37 (09:05 iex) | -1.0% | 81.18 | 0.83 (1.0%) | 78.80-82.48 | +0.6% / +2.0% | +0.1% | 39.5M |
| GLD | 334.10 (08:49 sip) | +0.6% | 332.15 | 8.69 (2.6%) | 313.96-380.18 | -5.4% / -9.8% | +2.9% | 10.8M |
| USO | 141.22 (08:49 sip) | +2.7% | 137.47 | 4.41 (3.2%) | 132.28-159.86 | -3.6% / -8.2% | -1.5% | 4.4M |
| SMH | 460.00 (08:49 sip) | +2.4% | 449.22 | 30.69 (6.8%) | 393.88-532.76 | -3.8% / -16.2% | +12.3% | 13.6M |
| XLK | 163.63 (08:49 sip) | +1.1% | 161.85 | 7.29 (4.5%) | 148.09-180.89 | -2.2% / -11.0% | +8.6% | 16.8M |
| XLF | 57.07 (08:45 sip) | +0.4% | 56.87 | 0.96 (1.7%) | 54.42-60.04 | -0.6% / +1.8% | +4.2% | 42.2M |
| XLE | 63.09 (08:49 sip) | +1.4% | 62.22 | 1.36 (2.2%) | 59.55-69.14 | -0.6% / -3.3% | +2.8% | 36.6M |
| XLV | 182.73 (08:40 sip) | -0.3% | 183.30 | 3.31 (1.8%) | 176.71-192.32 | -0.8% / +3.0% | +3.4% | 13.0M |
| XLI | 168.07 (08:45 sip) | +0.7% | 166.95 | 3.64 (2.2%) | 155.70-172.40 | +0.7% / -0.3% | +6.8% | 9.6M |
| XLY | 119.98 (07:05 sip) | -0.3% | 120.29 | 2.71 (2.3%) | 112.03-122.92 | +1.4% / +4.7% | +7.0% | 9.9M |
| XLP | 90.73 (08:49 sip) | -0.5% | 91.21 | 1.38 (1.5%) | 88.87-93.48 | +0.0% / +4.6% | +0.8% | 21.9M |
| XLU | 43.52 (08:49 sip) | -0.1% | 43.56 | 0.53 (1.2%) | 42.63-44.40 | +0.1% / +3.3% | +2.0% | 24.9M |
| XLB | 52.06 (08:00 sip) | +0.4% | 51.84 | 1.04 (2.0%) | 48.21-54.63 | +0.3% / +2.0% | +7.2% | 13.1M |
| XLRE | 43.74 (08:40 sip) | +0.1% | 43.69 | 0.62 (1.4%) | 42.40-45.34 | -0.5% / +2.4% | +2.9% | 7.8M |
| XLC | 109.84 (07:00 sip) | +0.5% | 109.26 | 2.53 (2.3%) | 99.75-109.55 | +3.7% / +1.2% | +9.2% | 7.6M |
| KRE | 69.55 (08:49 sip) | +0.2% | 69.42 | 1.26 (1.8%) | 68.14-75.80 | -2.9% / -2.2% | +1.6% | 15.5M |
| XHB | 102.75 (08:15 sip) | +0.0% | 102.75 | 2.81 (2.7%) | 96.34-108.78 | +0.6% / +3.8% | +6.4% | 2.2M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 352.37 (08:49 sip) | -0.5% | 354.00 | 7.58 (2.1%) | 325.08-360.83 | +1.3% / +3.0% | +3.3% | 50.4M |
| MSFT | 484.73 (08:52 iex) | -0.5% | 487.20 | 16.34 (3.4%) | 477.39-558.07 | -5.0% / -6.0% | +0.6% | 29.6M |
| NVDA | 159.03 (09:04 iex) | +4.2% | 152.55 | 14.65 (9.6%) | 124.50-209.98 | -8.5% / -24.1% | +21.5% | 363.0M |
| AMZN | 254.31 (09:04 iex) | -1.7% | 258.74 | 10.19 (3.9%) | 235.96-275.34 | +0.0% / +1.4% | +4.8% | 49.6M |
| GOOGL | 294.83 (08:55 iex) | -0.1% | 295.16 | 12.42 (4.2%) | 262.73-304.97 | +4.2% / -6.5% | +11.3% | 40.0M |
| META | 636.65 (08:54 iex) | +0.5% | 633.47 | 23.54 (3.7%) | 558.68-648.45 | +2.8% / -5.6% | +13.0% | 17.0M |
| TSLA | 416.31 (08:59 iex) | +0.6% | 413.73 | 19.61 (4.7%) | 338.15-417.00 | +8.1% / +9.2% | +19.6% | 36.3M |
| AVGO | 332.52 (08:49 sip) | +2.5% | 324.30 | 21.61 (6.7%) | 278.00-369.82 | -0.3% / -4.4% | +6.5% | 32.4M |
| AMD | 439.40 (08:53 iex) | +2.7% | 427.78 | 46.72 (10.9%) | 370.40-594.00 | -10.6% / -21.3% | +0.8% | 46.9M |
| ORCL | 112.26 (08:49 sip) | +1.6% | 110.44 | 7.78 (7.0%) | 99.34-130.77 | -4.9% / -14.0% | +9.1% | 39.2M |
| NFLX | 61.46 (08:49 sip) | -0.2% | 61.58 | 1.96 (3.2%) | 56.56-67.49 | -0.0% / -6.3% | +8.5% | 39.0M |
| CRM | 193.35 (08:49 sip) | -0.1% | 193.56 | 8.19 (4.2%) | 179.91-234.36 | -6.1% / -13.6% | +7.2% | 7.3M |
| JPM | 324.55 (08:49 sip) | +0.7% | 322.31 | 7.38 (2.3%) | 309.18-359.80 | -2.9% / -3.5% | +3.8% | 7.4M |
| GS | 842.00 (08:49 sip) | +1.4% | 830.53 | 29.71 (3.6%) | 772.74-934.00 | -4.5% / -6.7% | +5.0% | 2.5M |
| BAC | 49.01 (08:45 sip) | +0.8% | 48.64 | 1.04 (2.1%) | 46.88-53.02 | -1.8% / -5.9% | +3.4% | 36.2M |
| XOM | 164.45 (08:49 sip) | +1.8% | 161.50 | 3.50 (2.2%) | 156.67-183.43 | -1.9% / -3.8% | +0.9% | 15.6M |
| CVX | 214.68 (08:49 sip) | +1.3% | 211.99 | 4.30 (2.0%) | 204.31-231.33 | -0.2% / -0.8% | +1.7% | 8.8M |
| LLY | 1,390.00 (08:49 sip) | -0.3% | 1,394.32 | 36.27 (2.6%) | 1,331.60-1,475.25 | -0.3% / +8.1% | +3.5% | 3.2M |
| UNH | 354.50 (08:40 sip) | -0.2% | 355.13 | 15.79 (4.4%) | 319.13-416.02 | -6.2% / -7.9% | +4.5% | 7.7M |
| JNJ | 270.00 (08:49 sip) | -0.4% | 270.96 | 5.95 (2.2%) | 263.37-288.81 | -1.3% / +1.6% | +0.7% | 8.4M |
| WMT | 129.03 (08:49 sip) | -0.8% | 130.03 | 2.72 (2.1%) | 123.03-133.19 | +1.6% / +9.2% | +1.6% | 25.5M |
| COST | 1,075.00 (08:49 sip) | -0.4% | 1,079.73 | 17.27 (1.6%) | 986.62-1,101.30 | +2.1% / +10.2% | +0.7% | 2.7M |
| HD | 353.55 (08:45 sip) | -0.5% | 355.29 | 8.51 (2.4%) | 330.31-363.65 | +2.2% / +11.0% | +4.8% | 5.5M |
| CAT | 583.74 (08:49 sip) | +2.0% | 572.28 | 27.68 (4.8%) | 508.11-632.00 | +0.0% / -17.0% | +12.1% | 4.0M |
| BA | 171.35 (08:49 sip) | +0.2% | 171.02 | 4.91 (2.9%) | 155.56-179.19 | +1.4% / -5.2% | +9.7% | 7.3M |
| DAL | 84.00 (08:49 sip) | +0.2% | 83.83 | 2.81 (3.4%) | 79.64-92.52 | -2.3% / +1.2% | +4.8% | 5.8M |
| UAL | 107.90 (08:49 sip) | +1.0% | 106.79 | 4.63 (4.3%) | 100.28-122.08 | -3.0% / -1.0% | +5.7% | 5.3M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| COIN | 111.60 (08:49 sip) | +7.4% | 103.91 | 7.29 (7.0%) | 94.88-153.33 | -15.2% / -33.6% | +1.9% | 9.0M |
| MSTR | 85.30 (09:04 iex) | +7.2% | 79.55 | 7.99 (10.0%) | 70.37-146.07 | -24.9% / -40.4% | +2.2% | 22.3M |
| HOOD | 74.09 (08:49 sip) | +6.9% | 69.31 | 4.75 (6.8%) | 61.26-88.79 | -7.7% / -26.3% | +11.5% | 19.1M |
| MRVL | 150.80 (08:49 sip) | +4.1% | 144.93 | 14.51 (10.0%) | 117.80-192.31 | -2.4% / -31.3% | +18.5% | 33.6M |
| SMCI | 24.56 (08:59 iex) | +3.3% | 23.78 | 2.33 (9.8%) | 21.02-33.50 | -9.4% / -29.2% | +9.8% | 49.2M |
| STX | 582.00 (08:49 sip) | +3.3% | 563.59 | 48.66 (8.6%) | 432.04-646.29 | +8.8% / -16.4% | +23.3% | 5.3M |
| ARM | 176.72 (08:49 sip) | +3.2% | 171.32 | 17.21 (10.0%) | 143.55-209.50 | -5.0% / -25.9% | +12.6% | 6.4M |
| TER | 243.88 (08:49 sip) | +3.1% | 236.60 | 21.74 (9.2%) | 190.91-277.83 | -0.0% / -25.0% | +15.6% | 4.2M |
| PANW | 390.06 (08:49 sip) | -3.4% | 403.96 | 22.37 (5.5%) | 301.28-411.85 | +18.5% / +10.1% | +17.7% | 8.3M |
| NET | 321.47 (08:49 sip) | -3.1% | 331.75 | 21.96 (6.6%) | 233.62-331.91 | +14.3% / +4.9% | +20.7% | 4.4M |
| CRWD | 228.22 (08:49 sip) | -3.0% | 235.24 | 15.39 (6.5%) | 194.70-256.73 | +3.7% / -3.8% | +2.5% | 12.0M |
| OKTA | 209.85 (08:45 sip) | -2.9% | 216.20 | 14.41 (6.7%) | 164.18-223.49 | +14.2% / +7.1% | +12.9% | 5.1M |
| ZS | 252.93 (08:49 sip) | -2.9% | 260.46 | 16.24 (6.2%) | 180.47-261.52 | +23.6% / +20.1% | +33.7% | 3.6M |
| JD | 26.07 (08:49 sip) | -2.0% | 26.60 | 0.87 (3.3%) | 24.82-29.34 | -1.2% / -0.1% | +6.8% | 10.9M |
| ACN | 233.93 (08:15 sip) | -1.9% | 238.35 | 9.01 (3.8%) | 216.13-271.76 | -2.8% / +5.5% | +7.8% | 4.7M |
| DXCM | 81.00 (07:45 sip) | -1.8% | 82.51 | 2.71 (3.3%) | 78.75-90.25 | -0.1% / -1.3% | +4.0% | 3.9M |
