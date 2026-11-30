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

## Your last post-open review (2026-11-27)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Friday 2026-11-27, 10:05 ET (16:05 Stockholm)

I'm keeping the SPY long with its bracket unchanged and adding nothing new. SPY's 722 limit filled at 721.96 as the gap faded. Neither of the exit conditions I set this morning has happened.

## 1. Since the open

**The data.** No economic data has come out since the morning brief. The 08:30 trade and inventory figures were already in it, and there was no 10:00 ET release today.

**The open.** The gap faded quickly:
- **SPY** opened at 725.86 and is now 720.15 (low 719.91), +0.5% on the day.
- **QQQ** went from 645.73 to 637.46.
- **SMH** went from 435.31 to 423.66, almost back to Thursday's close of 422.46.
- **NVDA** turned red, down 2.4% at 145.78. Yahoo's live page says it "fell 2% in early trading after opening higher" but gives no cause.
- **VIX** is about 27.2, up 1.4%. It was about 25.3 before the open.

**What changed from the morning.** I found no new headline behind the fade. The NVDA-specific background is already known:
- S&P put Nvidia's AA rating on watch for a downgrade over governance, after Huang's Nov 12 resignation and Nov 23 reinstatement.
- There were reports that sellers of Nvidia chips warned neoclouds they could lose chip access if they rent capacity to Chinese firms.

## 2. Fills, positions and resting entries

**SPY long, filled 721.96, session 1 of 10. Keep the 692 stop and the 760 target.**
- **VIX test.** The first invalidation is a *daily close* above 32. VIX is about 27.2 intraday (Yahoo ticker, about 10:02 ET). Not met.
- **Fed test.** The second is FedWatch above 50% for a 50bp December hike. The latest readings I found (Nov 25, second-hand) show about 98% for 25bp and about 0% for 50bp; other reports put 50bp at 3–10%. Not met.
- **The limit fill.** The fill came from the open fading, not a gap down, so it sits 0.04 below the planned entry and risks $509 as sized.
- **The bear case.** This morning's bear case said a fill at 722 "may itself signal the bounce failing". That was named as an argument against the trade, not as the invalidation, so it is not grounds to close.
- **No binary event.** SPY is an ETF.

**Resting entries:** none.

## 3. The morning's plans

- **SPY, "if filled, leave the bracket alone":** done. No manage entry.
- **SPY, "unfilled with VIX above 28" / "unfilled with SPY above 735":** moot, since the order filled.
- **VRTX, re-score the long if it reclaims 525 by 10:05:** not triggered. The high was 522.28 and it is at 517.26, down 8.3%. A short below 513.80 was ruled a chase this morning; it has already traded down to 502.90. Dropped.
- **QQQ short at 660–668 next week:** not triggered. QQQ is at 637. The level carries forward.

## 4. New plays

None. Nothing I looked at had a positive value on my own numbers:
- **Fading the fade (QQQ or NVDA short).** It would be entered at the market, mid-range, on a half-day. It works against the SPY long, and its value comes out negative (section 5).
- **Today's movers.**
  - SNDK and DELL have ATRs of 13–17%, which makes chasing them a bet on noise.
  - NU was already passed on this morning.
  - For CHTR (+4.9%) and SHOP (+5.3%), I couldn't find a dated catalyst. A move I can't explain is not a trade.

## 5. Passing on

- **QQQ short, at market about 637.46 / stop 668 / target 607 (about 1.0R), P 0.44.**
  - It shorts in the middle of the 20-day range (606–718), with the stop just above the 20-day average of about 666.6.
  - On a 1:1 bracket a random walk gives 0.50. I trim that for drift after Wednesday's washout.
  - Value ≈ −0.12R, and it directly offsets the SPY long.
- **NVDA short, at market about 145.78 / stop 162 / target 125 (1.28R), P 0.40.**
  - Background: the S&P downgrade watch, the gap reversal, and the Huang House and Senate appearances next week.
  - Against it: an ATR of 10.6% and Monday's record +31% show the squeeze risk, and the hearings could go either way.
  - Next earnings: I couldn't verify the date. Wall Street Horizon infers about 2027-02-24, which Nvidia has not confirmed, so it falls outside rule 8 either way.
  - Value ≈ −0.09R.
- **VRTX:** no levels taken. The long trigger didn't happen and a short now would be a chase.
- **CHTR, SHOP, DELL:** no levels taken. I found no dated catalyst today.

## 6. For tomorrow (Monday 2026-11-30 brief)

**SPY.**
- Check Friday's **VIX close**. A close above 32 meets the SPY invalidation, so close the position.
- Check FedWatch odds for a 50bp hike. Above 50% also closes it.
- Otherwise the bracket stands at 692 / 760.

**QQQ.** The short gets another look only at 660–668, and only if SPY is flat or lower by then. Otherwise it contradicts the open long.

**Calendar dates to re-check.** This morning's calendar has the weekdays wrong. Since today is Friday Nov 27:
- **Dec 1 is a Tuesday.** That is JOLTS, the Huang House interview and MRVL after the close.
- **Dec 3 is a Thursday.** That is the Senate Banking hearing with Huang.
- **Dec 4 (payrolls) and Dec 9 (FOMC) are correct.**

Re-verify each date at its source.

## Book state

- **Exposure:** gross 12% and net +12% (caps 150% and ±100%). No sector exposure beyond the index.
- **Risk at stake:** 0.49% of 4.0% ($509). Slots 1 of 8.

```json
{
  "date": "2026-11-27",
  "no_trade": true,
  "session_note": "Half-day gap faded from the open (SPY 725.86 -> 720, QQQ 645.7 -> 637.5, NVDA red, VIX ~27.2); SPY 722 limit filled at 721.96 and its bracket stands since neither invalidation (VIX daily close >32, >50% odds of 50bp Dec hike) is met. No new plays: shorts into the fade are mid-range market entries with negative value and offset the open long; would act on a QQQ short only at 660-668 next week with SPY flat or lower.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "QQQ",
      "direction": "short",
      "entry_type": "market",
      "entry": 637.46,
      "stop": 668.00,
      "targets": [607.00],
      "p_target_first": 0.44,
      "reason": "Fade of the failed half-day gap (open 645.73 -> 637.46), but a mid-range market entry with the stop above the ~666.6 20-day average gives only ~1.0R, about -0.12R, and it directly offsets the open SPY long."
    },
    {
      "ticker": "NVDA",
      "direction": "short",
      "entry_type": "market",
      "entry": 145.78,
      "stop": 162.00,
      "targets": [125.00],
      "p_target_first": 0.40,
      "reason": "Gap reversal to -2.4% with an S&P downgrade watch over governance (Nov 25-26) and the Huang House/Senate appearances ahead, but the 10.6% ATR and Monday's record +31% day make it a squeeze-prone binary on the hearings; about -0.09R. Next earnings only inferred (~2027-02-24, unconfirmed)."
    }
  ]
}
```

Sources:
- [Yahoo Finance live, Nov 27 (index levels, VIX 27.16, NVDA turned lower)](https://finance.yahoo.com/markets/live/stock-market-today-firday-november-27-dow-sp-500-nasdaq-black-friday-holiday-091152065.html)
- [Yahoo Finance / Zacks: Stock Market News for Nov 27, 2026](https://finance.yahoo.com/markets/stocks/articles/stock-market-news-nov-27-075400531.html)
- [Seeking Alpha via TradingView: chip stocks rebound to cap a volatile week](https://www.tradingview.com/news/seekingalpha:bf3438e6e094b:0-chip-stocks-rebound-to-cap-a-volatile-week/)
- [Bank of Vol: chips rebound into a half session (403, headline only)](https://bankofvol.substack.com/p/chips-rebound-into-a-half-session-0ba)
- [Moneyweb: Nvidia at risk of rating cut by S&P](https://www.moneyweb.co.za/news-fast-news/nvidia-at-risk-of-rating-cut-by-sp-over-governance-concerns/)
- [Boston Report: S&P puts Nvidia on downgrade watch (Nov 26)](https://thebostonreport.com/2026/11/26/sp-nvidia-creditwatch-negative-governance)
- [Nvidia 8-K, Nov 23 press release (SEC)](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000090/nov23pressrelease.htm)
- [Chip Dispatch: S&P downgrade watch](https://chipdispatch.com/articles/s-p-puts-nvidia-on-downgrade-watch-over-huang-saga)
- [Wall Street Horizon: Nvidia earnings calendar (inferred 2027-02-24)](https://www.wallstreethorizon.com/nvidia-earnings-calendar)
- [Nvidia IR: Q3 FY2027 results](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/)
- [MarketSpeaker: December hike odds near 98% (CME FedWatch)](https://marketspeaker.com/briefs/december-fed-rate-hike-odds-98-percent-cme-fedwatch/)
- [MarketIntelLabs: December hike odds 94–97%](https://marketintellabs.com/research/december-fed-rate-hike-odds)
- [Motley Fool: 100% chance of a December hike (Nov 16)](https://www.fool.com/investing/2026/11/16/theres-now-100-chance-fed-rate-hike-in-december-thats-not-worst-news-for-wall-street/)
- [ABC News: Wednesday close, Nvidia −4%](https://abcnews.com/Business/stocks-tumble-tech-sell-off-resumes-nvidia-falls/story?id=138442070)
- [BNN Bloomberg: Nov 24, Nvidia and AI stocks fall](https://www.bnnbloomberg.ca/investing/market-outlook/2026/11/24/tech-stocks-wane-a-day-after-a-huang-rally-as-anthropic-tumbles-below-its-initial-offering-price/)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Monday 2026-11-30. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,118.98**
- Cash: $90,700.48
- Session P&L so far: +0.04% (new entries are blocked at -3.0%)
- Gross exposure: $12,418 (12% of equity, cap 150%)
- Net exposure: $+12,418 (+12%, cap +/-100%)
- Risk at stake (entry to stop): $509 (0.49% of equity, cap 4.0%) — 3.51% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| SPY | long | 17 | 721.96 | 730.50 | +145 (+1.2%) | +12% | 692.00 | 760.00 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **SPY**, opened 2026-11-27 (session 2 of at most 10), submitted with stop 692 and target 760, P 46%. Thesis: A 3% intraday reversal with positive breadth plus a global follow-through gap makes ~695.5 (inferred SPY equivalent of SPX 6,970) a candidate capitulation low. Bear-market rallies from such lows usually reach the 50-day average (~757.6) before being tested. Buying a partial gap fill rather than the open. Invalidation: A daily VIX close above 32, or CME FedWatch showing above 50% probability of a 50bp December hike.

### Your record

53 closed trades: 17W / 36L, total +1.50R, net $+2,991 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 53 | 19 | 31 | +0.03R |
| The same trades, bracket left alone | 53 | | | +0.05R |
| Ideas you passed on, or the caps dropped | 140 | 49 | 79 | +0.03R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 1 | 100% |
| 30%-35% | 55 | 45% |
| 35%-40% | 89 | 30% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 38% of 178 brackets reached target first. Your Brier score is 0.239; saying 38% every time scores 0.236. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| SPY | 730.07 (08:55 iex) | +0.2% | 728.32 | 17.11 (2.3%) | 686.75-775.64 | -1.3% / -3.8% | +1.7% | 65.2M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 730.07 (08:55 iex) | +0.2% | 728.32 | 17.11 (2.3%) | 686.75-775.64 | -1.3% / -3.8% | +1.7% | 65.2M |
| QQQ | 654.77 (08:49 sip) | +0.6% | 650.99 | 23.32 (3.6%) | 606.23-701.45 | -1.9% / -7.8% | +0.9% | 63.8M |
| IWM | 274.30 (08:49 sip) | +0.2% | 273.79 | 6.29 (2.3%) | 256.32-286.17 | -0.0% / -1.1% | +3.6% | 28.1M |
| DIA | 508.10 (08:59 iex) | +0.1% | 507.60 | 9.51 (1.9%) | 479.40-536.00 | -0.7% / -1.3% | +3.5% | 4.3M |
| TLT | 81.51 (08:49 sip) | +0.3% | 81.27 | 0.82 (1.0%) | 79.11-82.81 | +0.3% / +1.8% | +1.1% | 39.8M |
| GLD | 332.43 (08:49 sip) | -0.6% | 334.40 | 8.93 (2.7%) | 313.96-380.18 | -5.1% / -9.6% | -0.2% | 11.1M |
| USO | 140.26 (08:49 sip) | +1.8% | 137.77 | 4.76 (3.5%) | 132.28-171.82 | -4.4% / -8.2% | -0.2% | 4.5M |
| SMH | 445.11 (08:49 sip) | +1.1% | 440.06 | 31.62 (7.2%) | 393.88-535.32 | -6.5% / -18.3% | -1.7% | 13.9M |
| XLK | 161.05 (08:49 sip) | +0.6% | 160.15 | 7.56 (4.7%) | 148.09-182.29 | -3.8% / -12.2% | -0.3% | 17.1M |
| XLF | 57.07 (08:49 sip) | -0.2% | 57.16 | 1.00 (1.8%) | 54.42-60.04 | -0.1% / +2.3% | +2.8% | 42.1M |
| XLE | 62.17 (08:49 sip) | +0.8% | 61.67 | 1.39 (2.3%) | 59.55-70.15 | -2.1% / -4.2% | +1.3% | 36.8M |
| XLV | 184.05 (08:49 sip) | -0.1% | 184.20 | 3.40 (1.8%) | 176.71-192.32 | -0.3% / +3.7% | +3.8% | 13.4M |
| XLI | 166.00 (08:35 sip) | +0.3% | 165.56 | 4.02 (2.4%) | 155.70-172.40 | -0.1% / -1.1% | +2.6% | 9.7M |
| XLY | 120.42 (08:49 sip) | +0.4% | 119.97 | 2.92 (2.4%) | 112.03-122.92 | +1.4% / +4.6% | +3.5% | 10.1M |
| XLP | 92.38 (08:40 sip) | -0.3% | 92.68 | 1.33 (1.4%) | 88.87-93.48 | +1.7% / +6.5% | +3.1% | 22.4M |
| XLU | 43.68 (08:40 sip) | -0.1% | 43.73 | 0.56 (1.3%) | 42.63-44.40 | +0.5% / +3.9% | +1.7% | 25.6M |
| XLB | 52.17 (08:35 sip) | +0.0% | 52.15 | 1.11 (2.1%) | 48.21-54.63 | +0.8% / +2.6% | +5.5% | 13.1M |
| XLRE | 44.00 (06:05 sip) | -0.3% | 44.14 | 0.65 (1.5%) | 42.40-45.34 | +0.6% / +3.6% | +2.9% | 7.8M |
| XLC | 107.67 (08:45 sip) | +0.2% | 107.48 | 2.58 (2.4%) | 99.33-109.26 | +2.5% / -0.4% | +4.6% | 7.8M |
| KRE | 70.35 (08:45 sip) | +0.0% | 70.35 | 1.30 (1.8%) | 68.14-75.80 | -1.8% / -1.0% | +1.6% | 15.6M |
| XHB | 104.61 (07:10 sip) | +0.1% | 104.52 | 3.02 (2.9%) | 96.34-108.78 | +2.4% / +5.8% | +6.8% | 2.2M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 358.31 (08:59 iex) | -0.1% | 358.54 | 7.77 (2.2%) | 325.08-360.83 | +2.7% / +4.4% | +2.7% | 50.7M |
| MSFT | 491.99 (08:51 iex) | -0.2% | 492.85 | 16.88 (3.4%) | 477.39-558.07 | -4.2% / -5.0% | -1.1% | 29.5M |
| NVDA | 147.04 (08:49 sip) | -2.3% | 150.49 | 15.35 (10.2%) | 124.50-209.98 | -11.1% / -25.6% | +3.1% | 357.2M |
| AMZN | 256.71 (08:49 sip) | +1.0% | 254.12 | 10.83 (4.3%) | 229.36-275.34 | -1.4% / -0.4% | -1.3% | 52.5M |
| GOOGL | 279.11 (08:49 sip) | +1.5% | 274.96 | 11.74 (4.3%) | 262.73-304.97 | -2.7% / -13.2% | +0.8% | 39.8M |
| META | 633.04 (08:49 sip) | +0.6% | 628.96 | 24.76 (3.9%) | 558.68-648.45 | +2.2% / -6.3% | +5.5% | 17.3M |
| TSLA | 412.84 (09:03 iex) | +3.2% | 400.00 | 20.11 (5.0%) | 338.15-414.23 | +4.7% / +5.9% | +6.8% | 36.0M |
| AVGO | 319.17 (08:49 sip) | +2.2% | 312.34 | 22.46 (7.2%) | 278.00-369.82 | -4.0% / -8.1% | -9.9% | 32.4M |
| AMD | 433.10 (08:58 iex) | +2.0% | 424.54 | 50.53 (11.9%) | 370.40-594.00 | -11.9% / -22.2% | -13.2% | 47.5M |
| ORCL | 107.88 (08:49 sip) | +0.7% | 107.13 | 7.83 (7.3%) | 99.34-135.20 | -8.6% / -17.0% | -3.1% | 39.4M |
| NFLX | 60.49 (08:49 sip) | -0.7% | 60.93 | 1.91 (3.1%) | 56.56-67.49 | -1.1% / -7.6% | +4.2% | 39.3M |
| CRM | 197.70 (08:49 sip) | -0.3% | 198.21 | 8.12 (4.1%) | 179.91-234.62 | -4.7% / -11.9% | +8.1% | 7.1M |
| JPM | 323.77 (08:49 sip) | +0.3% | 322.96 | 7.69 (2.4%) | 309.18-359.80 | -2.9% / -3.4% | +0.9% | 7.3M |
| GS | 823.85 (08:49 sip) | +1.4% | 812.87 | 31.56 (3.9%) | 772.74-934.00 | -6.8% / -8.9% | -4.1% | 2.5M |
| BAC | 49.00 (08:49 sip) | -0.1% | 49.07 | 1.12 (2.3%) | 46.88-53.02 | -1.1% / -5.4% | +1.0% | 36.1M |
| XOM | 161.61 (08:49 sip) | +0.9% | 160.18 | 3.47 (2.2%) | 156.67-187.32 | -3.4% / -4.6% | +0.8% | 15.4M |
| CVX | 213.77 (08:40 sip) | +0.6% | 212.45 | 4.31 (2.0%) | 204.31-234.53 | -0.5% / -0.5% | +2.9% | 8.7M |
| LLY | 1,393.50 (08:49 sip) | +0.1% | 1,392.38 | 38.39 (2.8%) | 1,331.60-1,475.25 | -0.5% / +8.3% | +3.1% | 3.2M |
| UNH | 351.95 (08:49 sip) | +0.2% | 351.41 | 15.80 (4.5%) | 319.13-416.11 | -7.8% / -9.0% | +6.3% | 7.6M |
| JNJ | 275.07 (08:49 sip) | -0.2% | 275.51 | 5.99 (2.2%) | 263.37-288.81 | +0.3% / +3.3% | +3.6% | 8.2M |
| WMT | 132.75 (08:49 sip) | -0.3% | 133.13 | 2.58 (1.9%) | 122.75-133.19 | +4.3% / +12.3% | +5.6% | 24.8M |
| COST | 1,094.49 (08:49 sip) | -0.3% | 1,097.81 | 17.45 (1.6%) | 979.06-1,101.30 | +4.3% / +12.5% | +3.2% | 2.7M |
| HD | 360.10 (08:40 sip) | -0.6% | 362.15 | 8.92 (2.5%) | 328.54-363.65 | +4.5% / +13.5% | +7.6% | 5.3M |
| CAT | 568.78 (08:49 sip) | +1.3% | 561.74 | 29.16 (5.2%) | 508.11-637.70 | -2.3% / -19.1% | +4.5% | 3.9M |
| BA | 167.00 (08:40 sip) | -0.1% | 167.24 | 5.12 (3.1%) | 155.56-179.19 | -0.8% / -7.5% | +4.2% | 7.3M |
| DAL | 84.58 (08:49 sip) | -0.3% | 84.82 | 3.09 (3.6%) | 78.66-92.52 | -0.9% / +2.6% | +2.0% | 5.8M |
| UAL | 107.45 (08:49 sip) | -0.6% | 108.09 | 5.13 (4.7%) | 100.28-122.08 | -1.7% / +0.2% | +2.4% | 5.3M |

#### Today's biggest movers among 270 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| STX | 547.34 (08:49 sip) | +7.4% | 509.66 | 48.29 (9.5%) | 432.04-678.49 | -2.4% / -25.1% | -2.2% | 5.3M |
| WDC | 309.62 (08:49 sip) | +6.0% | 292.11 | 26.49 (9.1%) | 244.77-377.99 | -1.9% / -19.4% | -1.6% | 7.8M |
| SNDK | 89.78 (09:04 iex) | +5.2% | 85.36 | 12.46 (14.6%) | 67.02-154.88 | -19.4% / -46.4% | -9.6% | 117.6M |
| MCHP | 62.57 (08:40 sip) | +3.6% | 60.37 | 3.82 (6.3%) | 53.42-79.88 | -3.9% / -14.7% | +4.1% | 19.1M |
| MU | 669.08 (09:05 iex) | +3.4% | 646.95 | 69.90 (10.8%) | 548.13-906.54 | -11.2% / -27.2% | -6.3% | 37.4M |
| DELL | 326.49 (08:49 sip) | +3.0% | 316.96 | 37.60 (11.9%) | 265.00-441.08 | -6.8% / -29.7% | +1.4% | 10.6M |
| TSM | 363.58 (08:54 iex) | +2.9% | 353.34 | 24.00 (6.8%) | 318.48-418.09 | -5.9% / -15.2% | +0.4% | 19.3M |
| RBLX | 59.00 (08:49 sip) | +2.8% | 57.38 | 3.55 (6.2%) | 41.36-59.06 | +16.7% / +17.4% | +23.8% | 10.8M |
| MSTR | 78.86 (09:03 iex) | -3.4% | 81.62 | 8.13 (10.0%) | 70.37-146.07 | -24.8% / -39.5% | -5.2% | 21.5M |
| SHOP | 137.50 (08:49 sip) | -3.0% | 141.78 | 8.20 (5.8%) | 122.83-162.10 | -1.2% / -7.7% | +7.4% | 8.7M |
| LVS | 40.02 (08:49 sip) | -2.7% | 41.15 | 1.01 (2.5%) | 36.44-41.73 | +3.8% / +7.9% | +4.6% | 6.0M |
| T | 22.74 (08:49 sip) | -2.0% | 23.21 | 0.46 (2.0%) | 21.10-23.36 | +5.0% / +1.5% | +6.2% | 43.0M |
| MRK | 138.55 (08:35 sip) | -2.0% | 141.32 | 4.03 (2.9%) | 131.36-153.37 | -1.7% / -2.4% | +6.4% | 9.5M |
| DOCU | 79.50 (08:45 sip) | -1.5% | 80.71 | 3.06 (3.8%) | 74.15-84.20 | +2.3% / +6.5% | +7.5% | 2.3M |
| LULU | 106.51 (08:45 sip) | -1.4% | 108.01 | 4.51 (4.2%) | 101.55-114.73 | +0.4% / +5.7% | +2.4% | 2.8M |
| NEM | 105.40 (08:49 sip) | -1.4% | 106.87 | 5.35 (5.0%) | 93.66-126.95 | -2.7% / -6.0% | +7.1% | 7.8M |
