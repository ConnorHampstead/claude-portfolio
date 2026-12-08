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

## Your last post-open review (2026-12-07)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Monday 2026-12-07, 10:05 ET (16:05 Stockholm, ET +6h)

I'm making no changes: no new plays and nothing in `manage`. Neither resting limit has filled. RBLX and DOCU stay as written, and so do the AMGN and SPY brackets. This review ran 17 searches and page fetches.

## 1. Since the open
- **Data:** No US data was due at 08:30 or 10:00 ET today. Consumer credit comes at 15:00 ET (21:00 Stockholm). The 10-year yield is 5.02%, little changed, and Brent is $93.
- **Open:** It matched the pre-market picture. Per CNBC, the Nasdaq is −1.2%, the S&P −0.5% and the Dow +0.1%.
- **Chips and AI hardware fell further:** NVDA −6.2%, MU −8.2%, SMH −4.2%, TSLA −11.6%, GEV −7.3%.
- **Platforms and software are bid:** META +3.3%, XLC +2.1%, CRM +2.9%, SHOP +9.7%.
- **New since the morning:**
  - Meta's newsroom announced its Muse AI agent is live in the EU as of today. The release doesn't mention Shopify or Shop Pay.
  - CNBC says the DASH move is a WSJ report that Alphabet's Wing is expanding its drone-delivery partnership with DoorDash.
  - Nothing new touches my positions.

## 2. Fills, positions and resting entries
- **AMGN long, session 4 of 10: keep.**
  - The invalidation has not happened. I found no Amgen trial or FDA headline and no downgrade dated after Dec 2.
  - Last 483.80; bracket 468/507.
- **SPY long, session 7 of 10: keep.**
  - The invalidation has not happened. I couldn't verify today's VIX. It was 21.67 at Friday's close (market digest), and with SPY only −0.6% it is nowhere near a close above 32.
  - CNBC says traders "overwhelmingly expect a quarter-point hike" Wednesday, so a 50bp hike is far below the 50% threshold.
  - Last 723.55; bracket 692/760.
- **RBLX limit 62.00 (stop 57.80, target 70.40), unfilled: keep.**
  - It opened at 66.01 and has faded to 64.11, with a low of 64.05, so the fade the limit was built for is underway.
  - I found no broker downgrade after Dec 7. Citi's Nov 13 downgrade came before the catalyst.
  - CNBC's movers page confirms the BofA upgrade to Buy, with the target raised to $80.
- **DOCU limit 87.00 (stop 81.80, target 97.40), unfilled: keep.**
  - Last 92.55 (open 89.74, low 88.29).
  - The CFO presents at the Wells Fargo conference at 13:15 ET (19:15 Stockholm), per the company's own release. That is a conference appearance, not a binary event.
  - If he cuts guidance there, that is the recorded invalidation, and tomorrow's brief cancels the order or closes the position.

## 3. The morning's plans
- **RBLX above 65.50 and unfilled at 10:05 → leave the limit:** not triggered as written. RBLX is at 64.11, below 65.50, still unfilled and with no downgrade. The plan was "don't chase", so the limit stays at 62.
- **DOCU unfilled and above 92 at 10:05 → leave it resting:** that is the situation now, so the limit stays.
- **GEV short if it bounces to 765–775 and fails:** dropped. It never bounced; the high was 740 and it trades at 728. Shorting here would be chasing a 2.3+ ATR two-day move toward the 671.79 twenty-day low. The morning's shadow short at a 768 limit stays scored.
- **SPY/AMGN checks:** done. Neither invalidation has happened.

## 4. New plays
None. No candidate cleared all three bars: a catalyst verified at its source, conviction 3 or higher, and a positive value on my own numbers.

## 5. Passing on
- **SHOP long:**
  - The +9.7% move reads across from Meta's EU Muse launch. Meta's release doesn't name Shopify, and Investing.com notes that Shopify checkout isn't necessarily available to EU shoppers yet.
  - That catalyst is second-hand, and the stock is already 1.65 ATR above Friday's close.
  - Shadow levels: limit 150.00, stop 141.00 (under the 141.67 prior close, so a filled gap), target 168.00 (2R). P 0.30, value −0.10R.
- **CSCO +3.4%** (above its 20-day high, +12.8% over 5 days): I found no dated reason, so it's not a trade. No levels.
- **DASH +4.8%:** the WSJ report on the Wing expansion is a small catalyst, and DASH is 1.15 ATR up and near its 183.82 twenty-day high. No levels.
- **META +3.3%:** the Muse launch is its own news, but the Commission flagged the EU launch on Nov 30. The stock is mid-range below its high of 659.18, so there's no setup.
- **TSLA, NVDA, MU, SMH, SNDK, DELL shorts:** all are further extended than they were in the morning, with nothing new. The morning's shadow entries stand.

## 6. For tomorrow
- **Resting limits:** RBLX 62 and DOCU 87 carry over. If DOCU's CFO changes FY27 guidance at 13:15 ET today, tomorrow cancels the order or closes the position under the recorded invalidation.
- **GEV short:** consider it only on a bounce into 765–775 that fails. I would not sell below 700.
- **SHOP long:** revisit only if Shopify itself confirms Shop Pay checkout in EU Muse and price holds above 152.59 (the old 20-day high).
- **Scheduled:** FOMC Wednesday at 14:00 ET (20:00 Stockholm) and CPI Thursday at 08:30 ET (14:30 Stockholm). Both resting entries are cleared before the weekend.

**Book state if both limits fill:**
- Gross and net exposure about 45% each (caps 150% / ±100%).
- Risk at stake 1.98% of the 4% cap; 4 of 8 slots used.
- Session P&L −0.13%, well inside the 3% loss limit.

```json
{
  "date": "2026-12-07",
  "no_trade": true,
  "session_note": "Open confirmed the morning rotation (chips/AI hardware lower, platforms/software bid); no US data before 10:00; RBLX 62 and DOCU 87 limits stay resting unfilled, AMGN/SPY invalidations not met, GEV bounce-and-fail never came; would act on a GEV failed bounce into 765-775 or a Shopify-confirmed EU Muse checkout with SHOP holding above 152.59.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "SHOP",
      "direction": "long",
      "entry_type": "limit",
      "entry": 150.00,
      "stop": 141.00,
      "targets": [168.00],
      "p_target_first": 0.30,
      "reason": "+9.7% on read-across from Meta's Dec 7 EU Muse launch (Meta newsroom; Investing.com 09:33); Meta's release does not mention Shopify/Shop Pay and EU checkout availability is unconfirmed; 1.65 ATR already moved; -0.10R."
    }
  ]
}
```

Sources:
- [CNBC: Stocks making the biggest moves (Dec 7)](https://www.cnbc.com/2026/12/07/stocks-moving-the-most-today-live-updates.html)
- [CNBC: Stock market live updates](https://www.cnbc.com/2026/12/06/stock-market-today-live-updates.html)
- [Investing.com: Shopify rises as Meta's Muse expansion fuels AI commerce optimism](https://investing.com/news/stock-market-news/shopify-rises-5-as-metas-muse-expansion-fuels-ai-commerce-optimism-5071239)
- [Meta Newsroom: Meet Muse, now in the EU (Dec 7)](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)
- [Pasquale Pillitteri: Commission confirms Muse coming to EU](https://pasqualepillitteri.it/en/news/39129/meta-muse-coming-to-eu-brussels-confirms)
- [Kalkine: SHOP pre-market gainers Dec 7](https://kalkine.com/news/technology/top-5-software-platform-and-bitcoin-linked-gainers-in-pre-market-on-monday-december-7-2026-shopify-nasdaqshop-588-cognyte-software-nasdaqcgnt-507-compass-nysecomp-407-liftoff-mobile-nasdaqlfto-301-mara-holdings-nasdaqmara-286)
- [Arincen: SHOP earnings date (third-party)](https://en.arincen.com/instruments/SHOP/earnings)
- [Finviz: DocuSign to present at Wells Fargo Technology Conference Dec 7](https://finviz.com/news/430233/docusign-to-present-at-the-wells-fargo-technology-conference-on-december-7-2026)
- [TIKR: Citi downgraded Roblox (Nov 2026)](https://www.tikr.com/blog/citi-downgraded-roblox-and-its-not-about-valuation-its-55-target-now-implies-5-downside)
- [StockMarketWatch: Nightly digest Dec 4 (VIX 21.67)](https://stockmarketwatch.com/digest/2026-12-04)
- [Morningstar: DASH quote](https://www.cnn.com/markets/stocks/DASH)
- [MarketBeat: CSCO](https://www.marketbeat.com/stocks/NASDAQ/CSCO/)
- [Robinhood: CSCO](https://robinhood.com/us/en/stocks/CSCO/)
- [StreetInsider: Amgen Q3 2026 results](https://www.streetinsider.com/PRNewswire/AMGEN+REPORTS+THIRD+QUARTER+2026+FINANCIAL+RESULTS/27281452.html)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Tuesday 2026-12-08. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,249.21**
- Cash: $65,784.46
- Session P&L so far: +0.01% (new entries are blocked at -3.0%)
- Gross exposure: $46,078 (45% of equity, cap 150%)
- Net exposure: $+46,078 (+45%, cap +/-100%)
- Risk at stake (entry to stop): $2,041 (1.98% of equity, cap 4.0%) — 2.02% left for new plays
- Slots: 3 open + 1 resting entries of 8 — you may add at most 4 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 481.25 | -27 (-0.2%) | +17% | 468.00 | 507.00 |
| RBLX | long | 122 | 62.00 | 64.38 | +290 (+3.8%) | +8% | 57.80 | 70.40 |
| SPY | long | 17 | 721.96 | 722.67 | +12 (+0.1%) | +12% | 692.00 | 760.00 |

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
| Ideas you passed on, or the caps dropped | 171 | 53 | 105 | -0.08R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 72 | 36% |
| 35%-40% | 101 | 29% |
| 40%-45% | 27 | 48% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 35% of 208 brackets reached target first. Your Brier score is 0.227; saying 35% every time scores 0.226. Your probabilities are not yet telling the better ideas from the worse ones: start from the base rate and move off it only for a reason you can name.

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
| AMGN | 481.25 (08:00 sip) | -0.0% | 481.26 | 13.19 (2.7%) | 432.75-488.53 | +3.8% / +8.3% | +3.2% | 2.8M |
| RBLX | 64.24 (09:01 iex) | -0.4% | 64.50 | 3.74 (5.8%) | 43.43-67.25 | +21.8% / +28.8% | +13.8% | 10.0M |
| SPY | 722.89 (08:49 sip) | +0.2% | 721.14 | 15.06 (2.1%) | 686.75-763.04 | -1.7% / -4.2% | -1.6% | 58.1M |
| DOCU | 87.81 (08:40 sip) | -0.2% | 87.96 | 4.77 (5.4%) | 74.15-93.34 | +10.9% / +13.7% | +13.7% | 3.0M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 722.89 (08:49 sip) | +0.2% | 721.14 | 15.06 (2.1%) | 686.75-763.04 | -1.7% / -4.2% | -1.6% | 58.1M |
| QQQ | 646.91 (08:49 sip) | +0.4% | 644.16 | 20.79 (3.2%) | 606.23-695.57 | -2.3% / -7.5% | -2.1% | 55.2M |
| IWM | 271.76 (09:00 iex) | +0.1% | 271.44 | 5.49 (2.0%) | 256.32-283.79 | -0.6% / -1.6% | -0.8% | 25.3M |
| DIA | 504.94 (08:49 sip) | +0.1% | 504.42 | 8.78 (1.7%) | 479.40-526.46 | -0.7% / -1.8% | -0.6% | 3.2M |
| TLT | 80.81 (08:49 sip) | +0.2% | 80.63 | 0.78 (1.0%) | 78.80-82.48 | +0.3% / +1.3% | -0.7% | 38.0M |
| GLD | 345.41 (08:55 iex) | -0.3% | 346.38 | 8.42 (2.4%) | 313.96-380.18 | +0.6% / -4.6% | +4.3% | 11.1M |
| USO | 137.49 (08:49 sip) | +1.5% | 135.47 | 4.47 (3.3%) | 132.28-147.02 | -3.2% / -9.0% | -1.5% | 3.4M |
| SMH | 428.50 (08:49 sip) | +1.2% | 423.32 | 29.46 (7.0%) | 393.88-516.65 | -7.5% / -18.8% | -5.8% | 12.0M |
| XLK | 158.01 (08:52 iex) | +0.5% | 157.23 | 6.77 (4.3%) | 148.09-176.49 | -3.9% / -11.9% | -2.9% | 15.5M |
| XLF | 56.39 (08:35 sip) | +0.2% | 56.25 | 0.99 (1.8%) | 54.42-59.08 | -1.3% / +0.3% | -1.1% | 38.4M |
| XLE | 62.80 (08:49 sip) | +0.5% | 62.49 | 1.27 (2.0%) | 59.55-64.97 | +0.3% / -3.0% | +0.4% | 29.5M |
| XLV | 185.00 (08:40 sip) | -0.2% | 185.34 | 3.53 (1.9%) | 176.71-191.33 | +0.6% / +3.3% | +1.1% | 11.9M |
| XLI | 167.48 (08:40 sip) | +0.3% | 166.91 | 3.69 (2.2%) | 155.70-173.03 | +0.2% / -0.3% | -0.0% | 8.6M |
| XLY | no trade today | - | 117.33 | 2.79 (2.4%) | 112.03-122.22 | -1.4% / +1.3% | -2.5% | 8.4M |
| XLP | 92.06 (08:40 sip) | -0.4% | 92.45 | 1.46 (1.6%) | 89.28-93.75 | +1.1% / +4.9% | +1.4% | 19.5M |
| XLU | 44.21 (08:45 sip) | +0.1% | 44.16 | 0.60 (1.4%) | 42.63-44.91 | +0.9% / +3.7% | +1.4% | 21.4M |
| XLB | 51.81 (08:35 sip) | +0.2% | 51.72 | 1.06 (2.0%) | 48.21-53.38 | +0.5% / +1.3% | -0.2% | 11.2M |
| XLRE | 44.25 (08:45 sip) | +0.1% | 44.19 | 0.65 (1.5%) | 42.40-44.93 | +0.8% / +3.2% | +1.1% | 7.2M |
| XLC | 110.54 (08:25 sip) | +0.6% | 109.91 | 2.75 (2.5%) | 99.75-111.35 | +2.8% / +2.2% | +0.6% | 6.4M |
| KRE | 65.83 (08:20 sip) | +0.2% | 65.72 | 1.45 (2.2%) | 65.56-74.08 | -6.2% / -6.9% | -5.3% | 17.5M |
| XHB | no trade today | - | 102.12 | 2.65 (2.6%) | 96.34-107.03 | +0.3% / +2.7% | -0.6% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 349.00 (09:01 iex) | -0.1% | 349.46 | 7.41 (2.1%) | 340.56-360.83 | -0.6% / +1.4% | -1.3% | 41.9M |
| MSFT | 457.76 (09:00 iex) | -0.2% | 458.57 | 16.28 (3.6%) | 446.13-547.22 | -7.7% / -10.9% | -5.9% | 27.3M |
| NVDA | 131.99 (09:03 iex) | +0.9% | 130.87 | 13.28 (10.1%) | 124.30-179.63 | -15.1% / -32.0% | -14.1% | 389.5M |
| AMZN | 256.46 (09:03 iex) | +0.5% | 255.26 | 9.94 (3.9%) | 235.96-275.34 | -1.5% / -0.3% | -1.3% | 44.5M |
| GOOGL | 289.79 (08:50 iex) | +0.7% | 287.75 | 11.64 (4.0%) | 262.53-304.73 | +0.9% / -7.2% | -2.4% | 36.8M |
| META | 665.72 (08:49 sip) | +2.3% | 650.60 | 26.16 (4.0%) | 558.68-659.18 | +4.5% / -1.4% | +2.7% | 14.9M |
| TSLA | 362.00 (08:58 iex) | -1.7% | 368.12 | 21.92 (6.0%) | 344.33-430.50 | -5.8% / -3.7% | -11.0% | 34.1M |
| AVGO | 311.61 (09:03 iex) | +0.4% | 310.22 | 19.67 (6.3%) | 278.00-369.82 | -5.9% / -7.8% | -4.3% | 30.6M |
| AMD | 435.20 (08:49 sip) | +1.5% | 428.69 | 42.37 (9.9%) | 370.40-594.00 | -10.4% / -18.6% | +0.2% | 42.0M |
| ORCL | 95.40 (08:49 sip) | +0.6% | 94.80 | 7.38 (7.8%) | 92.27-130.77 | -15.3% / -23.8% | -14.2% | 29.9M |
| NFLX | 58.82 (08:49 sip) | -0.3% | 58.98 | 1.88 (3.2%) | 56.56-64.56 | -2.4% / -8.6% | -4.2% | 37.1M |
| CRM | 180.32 (08:49 sip) | +0.1% | 180.21 | 10.09 (5.6%) | 167.88-220.00 | -8.6% / -17.8% | -6.9% | 8.8M |
| JPM | 316.10 (08:49 sip) | +0.4% | 314.78 | 7.50 (2.4%) | 309.18-347.20 | -3.7% / -5.2% | -2.3% | 6.6M |
| GS | 806.77 (08:40 sip) | +0.7% | 801.50 | 29.13 (3.6%) | 768.19-926.99 | -5.7% / -8.3% | -2.9% | 2.5M |
| BAC | 46.80 (08:49 sip) | +0.6% | 46.54 | 1.10 (2.4%) | 46.36-50.73 | -4.3% / -7.8% | -3.7% | 33.7M |
| XOM | 163.68 (08:40 sip) | +0.9% | 162.15 | 3.32 (2.0%) | 156.67-170.63 | -0.2% / -3.6% | +0.4% | 14.0M |
| CVX | 213.50 (08:35 sip) | +0.7% | 212.02 | 4.27 (2.0%) | 204.31-218.22 | +0.3% / -1.2% | +0.0% | 8.2M |
| LLY | 1,429.20 (08:49 sip) | +0.0% | 1,428.54 | 38.89 (2.7%) | 1,341.46-1,475.25 | +1.8% / +8.7% | +2.5% | 3.1M |
| UNH | 364.00 (08:58 iex) | +1.5% | 358.60 | 16.03 (4.5%) | 317.09-412.53 | -2.0% / -6.0% | +1.6% | 7.7M |
| JNJ | 265.36 (08:49 sip) | -1.0% | 267.91 | 5.94 (2.2%) | 262.61-288.81 | -2.0% / +0.5% | -1.1% | 8.2M |
| WMT | 125.42 (08:45 sip) | -0.2% | 125.72 | 2.91 (2.3%) | 123.27-133.19 | -1.7% / +4.1% | -3.3% | 24.1M |
| COST | 1,095.05 (08:00 sip) | -0.2% | 1,096.73 | 18.56 (1.7%) | 1,017.16-1,118.45 | +1.9% / +9.5% | +1.6% | 2.5M |
| HD | 351.80 (08:45 sip) | -0.1% | 352.20 | 9.03 (2.6%) | 328.15-363.36 | +1.1% / +8.7% | -0.2% | 5.0M |
| CAT | 567.88 (08:45 sip) | +0.7% | 563.69 | 25.08 (4.4%) | 508.11-613.57 | -1.3% / -15.5% | -1.5% | 3.5M |
| BA | 165.30 (08:40 sip) | +0.2% | 164.99 | 5.17 (3.1%) | 155.56-177.80 | -1.6% / -7.1% | -3.5% | 6.7M |
| DAL | 81.22 (08:49 sip) | +0.8% | 80.61 | 2.71 (3.4%) | 79.64-92.52 | -5.2% / -2.6% | -3.8% | 5.0M |
| UAL | 103.32 (08:49 sip) | +1.3% | 102.00 | 4.33 (4.2%) | 100.28-122.08 | -6.4% / -4.8% | -4.5% | 4.6M |

#### Today's biggest movers among 267 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| ENTG | 159.99 (08:30 sip) | +4.8% | 152.73 | 12.72 (8.3%) | 116.58-170.99 | +5.6% / +2.8% | +4.4% | 3.4M |
| CMCSA | 25.90 (08:49 iex) | +2.9% | 25.16 | 0.70 (2.8%) | 24.02-26.19 | +0.1% / +7.9% | -1.7% | 27.0M |
| KKR | 95.40 (08:49 sip) | +2.8% | 92.84 | 3.20 (3.4%) | 88.08-102.19 | -2.6% / -0.3% | -3.7% | 4.8M |
| HPE | 44.75 (08:49 sip) | +1.8% | 43.97 | 3.66 (8.3%) | 37.04-51.78 | -4.0% / -19.4% | -1.5% | 19.7M |
| APO | 119.99 (08:49 sip) | +1.7% | 117.95 | 4.51 (3.8%) | 110.61-127.49 | -1.9% / +0.8% | -4.6% | 3.3M |
| ANET | 194.50 (08:45 sip) | +1.7% | 191.20 | 12.77 (6.7%) | 154.51-212.16 | +2.1% / +1.2% | +5.0% | 8.4M |
| LRCX | 193.60 (08:49 sip) | +1.7% | 190.42 | 16.36 (8.6%) | 171.26-241.22 | -8.0% / -23.3% | -3.7% | 13.1M |
| PWR | 633.01 (08:49 sip) | +1.7% | 622.69 | 36.10 (5.8%) | 539.65-701.33 | +2.5% / +0.2% | +4.4% | 1.5M |
| T | 21.86 (09:00 iex) | -4.9% | 22.98 | 0.56 (2.4%) | 21.52-23.48 | +2.1% / +1.6% | -0.5% | 43.0M |
| LYFT | 15.92 (08:49 sip) | -3.8% | 16.55 | 0.85 (5.2%) | 15.65-18.25 | -2.3% / -0.6% | -5.0% | 10.3M |
| DASH | 176.25 (08:49 sip) | -2.4% | 180.59 | 7.64 (4.2%) | 151.59-183.35 | +6.6% / +0.8% | +7.4% | 5.0M |
| UBER | 62.69 (08:50 iex) | -1.8% | 63.86 | 2.46 (3.9%) | 63.29-71.26 | -4.7% / -6.0% | -3.0% | 17.9M |
| BIDU | 63.13 (08:49 sip) | -1.1% | 63.82 | 2.72 (4.3%) | 60.12-81.45 | -7.7% / -16.8% | -1.1% | 2.9M |
| VZ | 48.29 (08:45 sip) | -0.9% | 48.72 | 1.05 (2.2%) | 45.08-49.56 | +3.9% / +7.0% | +3.1% | 19.5M |
| PYPL | 57.35 (08:49 sip) | -0.8% | 57.84 | 1.75 (3.0%) | 52.97-60.50 | -0.1% / +1.9% | -2.0% | 9.4M |
| TMUS | 167.45 (08:49 sip) | -0.8% | 168.87 | 4.64 (2.7%) | 159.01-174.36 | +0.6% / +4.8% | -0.1% | 4.7M |
