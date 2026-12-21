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

## Your last post-open review (2026-12-18)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Friday 2026-12-18, 10:05 ET (16:05 Stockholm)

**Summary:** No new trades, and nothing in the book changes. The BA and LYFT brackets stay as submitted, the Accenture cancel went through, and three ideas I looked at go to `passed` because none is worth taking at my 34% base rate.

### 1. Since the open

- **Indexes are flat after a mixed open.** SPY is 718.21 (+0.2%) and QQQ 665.63 (−0.3%). Small caps, the Dow, consumer discretionary and energy are up.
- **No 08:30 release today.** The 10:00 final UMich sentiment came in "slightly ahead of expectations" (CNBC live blog). I couldn't verify the index level or the inflation-expectations figures. TLT barely moved (80.34, +0.1%), so rates didn't take it as news.
- **What changed versus the morning brief:**
  - Memory selling got worse after the open. MU fell through its ~796 50-day average to 774.41 (−9.9%, after a 804.05 high), SNDK is −10%, WDC −5.2%, STX −4.8% and SMH −2.6%. CNBC adds that Wells Fargo cut MU's target to $860 from $1,400 and Goldman expects it to be "range bound."
  - Cybersecurity rallied as a group, all +5.4% to +5.7%: PANW at a record high, plus ZS, FTNT, CRWD and NET +4.6%. The only dated catalyst I could confirm is PANW's own: its Clutch Security acquisition, announced Thursday Dec 17 (Calcalist/Globes put it at about $500M). I couldn't find a dated reason for today's sector-wide move. The NSA post-quantum warning that keeps coming up in searches was Dec 2–3, not today.

### 2. Fills, positions and resting entries

Nothing filled since the morning.

- **BA short: keep** (session 4 of 10).
  - Last 153.58; the stop at 156.10 and target at 137.23 are both live.
  - Invalidation not met. Searches found no China order dated after Dec 14 (the latest is the Nov 24 Xiamen 737 MAX deal), no validation of the GE9X seal and no broker upgrade.
  - The bounce from 151.71 to 154.86 is ordinary noise, about 0.6 ATR.
- **LYFT short: keep** (session 9 of 10).
  - Last 14.61; the stop at 16.70 and target at 13.25 are both live.
  - Invalidation not met: no deal, no new self-driving partnership, no guidance raise, no upgrade. The only new analyst coverage I found is a Wells Fargo downgrade to Underweight, which supports the trade rather than invalidating it.
  - Session 10 is Monday.
- **ACN resting short: cancelled.** It no longer appears in resting entries, so the morning's `close` went through.
- **NET buy limit at 327: keep.** NET is 383.04, so the limit is 15% below the market and won't fill today. The harness clears it before the weekend.

### 3. The morning's plans

- **ACN cancel:** confirmed, no further action.
- **BA and LYFT orders:** both rows show live stop and target orders. No repair needed.
- **MU:** dropped as planned. It went through the 775 shadow trigger at 1.5 ATR below the prior close, which is the chase the morning ruled out. The open did produce a failed hold of the 50-day average (opened 797.51, failed at 804, now 774). So I logged a retest short at 796 in `passed` rather than chasing the low.
- **UMich:** context only. The print was slightly firm, and I couldn't verify whether 1-year inflation expectations reached the 3.8% threshold. Rates didn't move, so no order changes.
- **NET 327 limit:** left alone, as planned.

### 4. New plays

None. I checked the three candidates the open produced against the base rate. Each one works out to 2.0R at about 32–34%, an expected value between −0.04R and +0.02R. My 35–40% bucket has hit target only 29% of the time, so I have no grounds to rate any of them higher.

### 5. Passing on

- **MU short, limit 796.00** (retest of the 50-day average from below), stop 862.00 (above the 859.81 prior close; a full gap-fill kills the sell-the-news thesis), target 664.00, 2.0R, P 0.32.
  - For: the 50-day average failed after the open and memory names are breaking down together.
  - Against: a $36B buyback, 48 Strong Buy ratings, and Goldman calling it "range bound" rather than lower. Expected value −0.04R.
- **PANW long, buy stop 496.00** (above the 495.44 opening-range high and record), stop 465.00 (back under Thursday's close), target 558.00, 2.0R, P 0.32.
  - For: a record-high breakout.
  - Against: today's +5.4% is a sector-wide move I couldn't tie to a dated catalyst. The Clutch deal was Thursday, the stock is over 100 times forward earnings, and Burry is publicly short.
  - I didn't look up PANW's next earnings date (only expected around February); I'd have to before placing it.
- **SMH short, sell stop 454.50** (under the 455.12 opening-range low), stop 476.00 (just under the 479.96 20-day high), target 411.50 (gives back the whole 5-day squeeze), 2.0R, P 0.33.
  - For: MU's guide is spreading to equipment and AI chips (LRCX −4.5%, TER −4.8%, AMD −2.2%).
  - Against: quad-witching pinning, and a 13% five-day squeeze shows how violently this group reverses. Expected value −0.01R.
- **Cyber names (ZS, FTNT, CRWD):** no verified dated catalyst for today's group move, so no levels.
- **SNDK, WDC, STX shorts:** each has already fallen about 1 ATR on MU's guide, so no levels.

### 6. For tomorrow (Monday Dec 21)

- **LYFT:** session 10. Monday's brief closes it if the bracket hasn't resolved.
- **BA:** session 5. Re-check the three invalidation conditions. Hold otherwise.
- **MU:** I'd short only a failed retest of 796–800, with a stop above 862 and at least 2R to target.
- **SMH:** I'd short only a daily close under 455, where the stop above 476 gives at least 2R.
- **ANT:** no trade on Anthropic's Nasdaq-100 inclusion, in either direction.

**Book:** gross 26%, net −14%, risk at stake 1.51% of 4%, 3 of 8 slots (2 once NET is cleared). Industrials about −20% of the 40% cap. Daily loss limit not triggered (−0.15%).

```json
{
  "date": "2026-12-18",
  "no_trade": true,
  "session_note": "Flat quad-witching open: memory/semis extend MU's guide selloff (MU -9.9%, SNDK -10%, SMH -2.6%), cyber rallies without a verified dated sector catalyst, UMich final slightly firm with rates unmoved. No candidate clears positive EV at the 34% base rate. Would act on: a failed MU retest of 796-800 with a stop above 862, or an SMH daily close under 455 with a stop above 476 giving at least 2R.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "MU",
      "direction": "short",
      "entry_type": "limit",
      "entry": 796.00,
      "stop": 862.00,
      "targets": [664.00],
      "p_target_first": 0.32,
      "reason": "Failed hold of the ~796 50-day average at the open (797.51 open, 804.05 high, now 774); a retest short with the stop above the 859.81 prior close is 2.0R, but the $36B buyback, the Strong Buy consensus and Goldman's 'range bound' call keep P at the base rate; EV -0.04R."
    },
    {
      "ticker": "PANW",
      "direction": "long",
      "entry_type": "stop",
      "entry": 496.00,
      "stop": 465.00,
      "targets": [558.00],
      "p_target_first": 0.32,
      "reason": "Record-high breakout, but today's +5.4% is a sector-wide cyber move with no verified dated catalyst (the Clutch Security deal was announced Dec 17); over 100x forward earnings and a public Burry short; chasing about 1 ATR; EV -0.04R."
    },
    {
      "ticker": "SMH",
      "direction": "short",
      "entry_type": "stop",
      "entry": 454.50,
      "stop": 476.00,
      "targets": [411.50],
      "p_target_first": 0.33,
      "reason": "Breakdown under the 455.12 opening-range low as MU's guide spreads to equipment and AI chips, but quad-witching pinning and a +13% five-day squeeze make the reversal risk high; 2.0R at the base rate is about breakeven (EV -0.01R)."
    }
  ]
}
```

Sources:
- [CNBC: Live updates, Dec 17–18](https://www.cnbc.com/2026/12/17/stock-market-today-live-updates.html)
- [Investing.com: Palo Alto Networks hits all-time high, Dec 18](https://www.investing.com/news/company-news/palo-alto-networks-stock-hits-alltime-high-at-4822-usd-93CH-5095201)
- [Tokenpost: Palo Alto hits record as six cybersecurity stocks gain](https://www.tokenpost.com/news/investing/78320)
- [Lookonchain: US cybersecurity stocks rise broadly (not readable, 400)](https://www.lookonchain.com/feeds/86631)
- [Tickeron: Why is PANW up 6.04% today](https://tickeron.com/blogs/why-is-palo-alto-networks-panw-stock-up-6-04-today-68463/)
- [Calcalist: Palo Alto to acquire Clutch Security (~$500M)](https://www.calcalistech.com/ctechnews/article/46krmv61s)
- [Globes: Palo Alto Networks acquiring Clutch Security](https://en.globes.co.il/en/article-Palo-Alto-Networks-1001568060)
- [Security Boulevard: Palo Alto to acquire Clutch Security](https://securityboulevard.com/2026/12/palo-alto-networks-to-acquire-clutch-security/)
- [Startup Fortune: Cybersecurity stocks climb while AI sells off (Dec 13)](https://startupfortune.com/cybersecurity-stocks-climb-while-the-rest-of-ai-sells-off-and-burry-says-its-too-much/)
- [24/7 Wall St.: Burry shorting two cybersecurity giants (Dec 18)](https://247wallst.com/investing/2026/12/18/michael-burry-is-shorting-2-cybersecurity-giants-and-1-of-them-just-jumped-45-in-a-month/)
- [The Company Chronicle: Cyber stocks jump on NSA warning (Dec 3)](https://thecompanychronicle.com/story/cybersecurity-stocks-jump-nsa-encryption-warning-tech-giants-statement-december-3-2026)
- [Advisor Perspectives: UMich December 2026 preliminary](https://www.advisorperspectives.com/dshort/updates/2026/12/04/consumer-sentiment-university-michigan-december-2026-preliminary-report)
- [investingLive: December prelim UMich 55.7 vs 53.0](https://investinglive.com/news/us-december-umich-prelim-consumer-sentiment-vs-53-0-expected/)
- [SCMP: Boeing and possible China widebody orders](https://www.scmp.com/economy/china-economy/article/3376821/next-runway-boeing-could-be-verge-new-widebody-aircraft-orders-china)
- [Air Journal: China–Boeing thaw, Dec 5](https://www.air-journal.fr/en/2026-12-05-china-boeings-thaw-continues-with-xiamen-air-and-shanghai-airlines-under-scrutiny-for-the-787-10-5280222.html)
- [StockTwits: Wells Fargo downgrades Lyft](https://stocktwits.com/news-articles/markets/equity/uber-stock-nears-two-year-low-as-wells-fargo-warns-of-waymo-tesla-competition-downgrades-lyft/cN58eKQR9y9)
- [StockTwits: Lyft mixed analyst reactions, Dec 8](https://stocktwits.com/news-articles/markets/equity/lyft-stock-draws-mixed-analyst-reactions-morgan-stanley-raises-price-target-moffett-nathanson-downgrades-shares-to-sell/cN50sZnR9H1)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Monday 2026-12-21. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$102,990.53**
- Cash: $111,336.40
- Session P&L so far: -0.01% (new entries are blocked at -3.0%)
- Gross exposure: $8,346 (8% of equity, cap 150%)
- Net exposure: $-8,346 (-8%, cap +/-100%)
- Risk at stake (entry to stop): $526 (0.51% of equity, cap 4.0%) — 3.49% left for new plays
- Slots: 1 open + 0 resting entries of 8 — you may add at most 7 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| LYFT | short | 559 | 15.76 | 14.93 | +463 (+5.3%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **LYFT**, opened 2026-12-08 (session 10 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Your record

58 closed trades: 18W / 40L, total +0.63R, net $+2,545 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 58 | 20 | 34 | +0.01R |
| The same trades, bracket left alone | 58 | | | +0.02R |
| Ideas you passed on, or the caps dropped | 214 | 61 | 128 | -0.07R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 7 | 43% |
| 30%-35% | 96 | 33% |
| 35%-40% | 106 | 28% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 243 brackets reached target first. Your Brier score is 0.222; saying 33% every time scores 0.222.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| BA | short | stop | -1.00R | $-519 | 35% |
| AMGN | long | stop | -0.94R | $-475 | 39% |
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| LYFT | 14.93 (08:40 sip) | +0.1% | 14.92 | 0.72 (4.9%) | 13.82-18.07 | -6.9% / -9.8% | +0.0% | 11.3M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 730.72 (08:49 sip) | +0.5% | 727.39 | 12.09 (1.7%) | 684.52-738.91 | +1.6% / -1.7% | +3.5% | 63.4M |
| QQQ | 678.38 (08:49 sip) | +0.2% | 676.72 | 15.53 (2.3%) | 605.17-676.82 | +4.6% / -0.0% | +5.8% | 55.8M |
| IWM | 267.52 (08:59 iex) | +0.3% | 266.81 | 4.60 (1.7%) | 255.28-277.13 | -0.1% / -1.9% | +1.8% | 27.4M |
| DIA | 497.36 (08:49 sip) | +0.4% | 495.34 | 7.37 (1.5%) | 474.51-512.99 | -0.3% / -2.7% | +1.3% | 3.2M |
| TLT | 80.06 (09:02 iex) | -0.3% | 80.34 | 0.71 (0.9%) | 79.30-82.15 | -0.5% / +0.3% | -1.4% | 39.5M |
| GLD | 332.25 (08:49 sip) | -0.5% | 333.99 | 7.15 (2.1%) | 313.96-352.91 | -0.8% / -6.1% | -2.0% | 10.5M |
| USO | 138.02 (08:49 sip) | +1.0% | 136.62 | 4.07 (3.0%) | 126.79-146.56 | +0.1% / -6.8% | +6.0% | 2.7M |
| SMH | 465.99 (08:49 sip) | -0.7% | 469.37 | 21.40 (4.6%) | 392.84-472.68 | +7.6% / -3.5% | +10.2% | 11.4M |
| XLK | 168.28 (08:49 sip) | +0.2% | 168.01 | 5.02 (3.0%) | 147.87-168.13 | +5.6% / -1.8% | +7.8% | 15.1M |
| XLF | 54.89 (08:45 sip) | +0.3% | 54.70 | 0.91 (1.7%) | 52.29-57.34 | -1.1% / -2.3% | +1.1% | 44.2M |
| XLE | 60.23 (08:49 sip) | +1.0% | 59.65 | 1.27 (2.1%) | 56.33-63.81 | -1.4% / -5.9% | +2.1% | 31.8M |
| XLV | 177.87 (08:40 sip) | +0.3% | 177.33 | 3.01 (1.7%) | 172.85-185.79 | -1.8% / -1.8% | -0.8% | 12.2M |
| XLI | 165.90 (08:49 sip) | +0.3% | 165.43 | 3.13 (1.9%) | 155.19-172.47 | +0.6% / -0.3% | +1.5% | 9.3M |
| XLY | 118.15 (08:20 sip) | +0.6% | 117.40 | 2.10 (1.8%) | 111.77-121.54 | +0.4% / +0.8% | +2.1% | 8.2M |
| XLP | 88.31 (08:49 sip) | +0.1% | 88.25 | 1.38 (1.6%) | 86.06-92.81 | -1.6% / -0.5% | -0.2% | 18.5M |
| XLU | 42.79 (08:49 sip) | +0.4% | 42.62 | 0.67 (1.6%) | 41.33-44.54 | -0.7% / -0.2% | +2.8% | 23.5M |
| XLB | 48.72 (08:45 sip) | +0.3% | 48.56 | 0.98 (2.0%) | 46.95-52.53 | -2.9% / -4.2% | -1.8% | 12.8M |
| XLRE | 43.94 (08:45 sip) | +0.2% | 43.87 | 0.59 (1.4%) | 41.99-44.39 | +1.3% / +2.2% | +1.7% | 7.8M |
| XLC | 115.41 (08:15 sip) | +1.6% | 113.62 | 2.37 (2.1%) | 99.43-113.68 | +4.9% / +6.1% | +2.7% | 6.6M |
| KRE | 60.87 (08:49 sip) | +0.2% | 60.72 | 1.40 (2.3%) | 59.42-70.08 | -7.0% / -11.6% | -2.2% | 25.8M |
| XHB | 95.64 (07:40 sip) | -0.1% | 95.74 | 2.30 (2.4%) | 94.22-104.44 | -4.4% / -3.9% | -4.7% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 337.93 (08:59 iex) | +0.1% | 337.76 | 6.77 (2.0%) | 323.20-359.50 | -2.1% / -2.2% | -0.3% | 49.6M |
| MSFT | 458.30 (08:49 sip) | +1.4% | 452.15 | 15.16 (3.4%) | 418.67-509.15 | -2.3% / -9.8% | +2.8% | 30.2M |
| NVDA | 143.02 (08:55 iex) | +1.3% | 141.22 | 7.78 (5.5%) | 118.25-171.23 | +1.4% / -18.8% | +10.7% | 333.8M |
| AMZN | 269.11 (09:01 iex) | +1.8% | 264.38 | 7.36 (2.8%) | 235.96-267.00 | +3.6% / +3.0% | +4.8% | 45.4M |
| GOOGL | 293.06 (08:53 iex) | +3.7% | 282.49 | 8.51 (3.0%) | 259.00-301.45 | +1.1% / -5.0% | +5.1% | 38.6M |
| META | 728.15 (08:49 sip) | +2.2% | 712.46 | 25.71 (3.6%) | 558.25-716.38 | +10.7% / +9.7% | +3.7% | 15.9M |
| TSLA | 397.80 (08:49 sip) | +1.1% | 393.33 | 18.07 (4.6%) | 343.60-430.50 | +3.0% / +3.1% | +12.6% | 37.8M |
| AVGO | 388.56 (08:54 iex) | -0.5% | 390.33 | 18.31 (4.7%) | 277.49-394.27 | +17.6% / +16.8% | +11.5% | 38.0M |
| AMD | 505.85 (08:52 iex) | -1.4% | 512.84 | 32.81 (6.4%) | 370.40-515.64 | +16.2% / +3.8% | +22.0% | 32.5M |
| ORCL | 124.21 (08:49 sip) | +3.1% | 120.46 | 6.35 (5.3%) | 92.27-121.47 | +14.0% / +1.8% | +24.0% | 40.8M |
| NFLX | 62.15 (08:49 sip) | +1.0% | 61.53 | 1.96 (3.2%) | 56.56-62.71 | +3.0% / -2.2% | -0.6% | 43.6M |
| CRM | 160.91 (08:45 sip) | +2.1% | 157.66 | 7.78 (4.9%) | 153.09-199.83 | -11.4% / -23.9% | -3.9% | 10.3M |
| JPM | 306.00 (08:49 sip) | +0.6% | 304.23 | 7.10 (2.3%) | 288.09-329.91 | -2.2% / -6.8% | +0.4% | 8.7M |
| GS | 828.01 (08:49 sip) | +0.6% | 822.92 | 22.15 (2.7%) | 768.19-859.20 | +1.7% / -4.0% | +3.8% | 2.6M |
| BAC | 46.73 (09:03 iex) | +0.4% | 46.56 | 1.08 (2.3%) | 43.55-49.02 | -0.4% / -4.9% | +2.7% | 48.1M |
| XOM | 155.80 (08:49 sip) | +1.0% | 154.31 | 3.50 (2.3%) | 145.68-166.03 | -2.2% / -7.4% | +1.2% | 15.4M |
| CVX | 202.12 (08:45 sip) | +0.8% | 200.57 | 4.40 (2.2%) | 190.45-217.83 | -3.0% / -6.3% | +1.1% | 8.8M |
| LLY | 1,317.74 (08:49 sip) | +0.2% | 1,315.00 | 34.16 (2.6%) | 1,285.35-1,451.26 | -4.7% / -2.6% | -4.4% | 3.2M |
| UNH | 348.00 (08:49 sip) | +0.2% | 347.28 | 9.74 (2.8%) | 317.09-370.14 | -0.3% / -7.9% | +1.6% | 7.2M |
| JNJ | 253.98 (08:20 sip) | -0.1% | 254.11 | 5.81 (2.3%) | 249.91-279.88 | -4.0% / -4.6% | -1.7% | 8.7M |
| WMT | 121.80 (08:49 sip) | +0.0% | 121.78 | 2.44 (2.0%) | 118.28-132.93 | -3.3% / -1.4% | -1.9% | 25.6M |
| COST | 1,040.70 (08:49 sip) | -0.0% | 1,041.02 | 19.62 (1.9%) | 997.06-1,118.45 | -2.6% / +1.3% | -0.7% | 2.7M |
| HD | 331.00 (07:50 sip) | -0.4% | 332.20 | 7.17 (2.2%) | 323.23-363.36 | -4.1% / -0.5% | -4.0% | 5.0M |
| CAT | 573.00 (08:49 sip) | +0.3% | 571.11 | 20.14 (3.5%) | 508.11-604.67 | +2.5% / -7.4% | +7.8% | 3.6M |
| BA | 156.92 (08:49 sip) | +0.4% | 156.34 | 4.86 (3.1%) | 147.97-177.80 | -3.6% / -8.9% | -2.2% | 8.2M |
| DAL | 82.82 (08:49 sip) | +1.4% | 81.65 | 2.88 (3.5%) | 78.04-87.09 | -0.7% / -0.9% | -4.6% | 5.7M |
| UAL | 107.75 (08:49 sip) | +0.9% | 106.82 | 4.53 (4.2%) | 98.68-114.00 | +0.5% / +0.5% | -5.6% | 4.3M |

#### Today's biggest movers among 269 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| VST | 147.25 (08:49 sip) | +5.3% | 139.86 | 5.69 (4.1%) | 114.85-140.07 | +8.6% / +3.3% | +11.5% | 4.9M |
| BIDU | 64.43 (08:49 sip) | +3.7% | 62.15 | 2.19 (3.5%) | 60.12-66.76 | -2.2% / -14.3% | -5.6% | 2.8M |
| BABA | 86.06 (08:49 sip) | +2.9% | 83.64 | 2.14 (2.6%) | 80.96-90.58 | -2.6% / -12.4% | -4.1% | 9.8M |
| OKTA | 229.90 (08:49 sip) | +2.7% | 223.88 | 17.37 (7.8%) | 184.57-244.99 | +7.1% / +10.4% | +14.5% | 4.1M |
| NOW | 81.50 (08:49 sip) | +2.5% | 79.49 | 3.65 (4.6%) | 74.24-94.57 | -6.4% / -26.4% | +5.2% | 19.5M |
| CEG | 279.65 (08:49 sip) | +2.2% | 273.67 | 11.62 (4.2%) | 225.43-275.37 | +11.0% / +5.8% | +21.1% | 4.4M |
| JD | 26.84 (08:49 sip) | +2.2% | 26.27 | 0.60 (2.3%) | 24.82-27.57 | +0.5% / -0.8% | -3.6% | 8.3M |
| ZS | 290.00 (08:40 sip) | +2.0% | 284.45 | 18.36 (6.5%) | 193.13-309.58 | +9.5% / +20.8% | +10.3% | 4.0M |
| QCOM | 165.45 (08:49 sip) | -2.0% | 168.85 | 7.10 (4.2%) | 145.82-180.46 | +4.6% / +0.8% | +8.5% | 12.6M |
| LRCX | 193.44 (08:49 sip) | -1.9% | 197.18 | 12.01 (6.1%) | 171.21-216.84 | +2.8% / -11.2% | +8.3% | 14.0M |
| AMAT | 322.36 (08:49 sip) | -1.8% | 328.26 | 18.57 (5.7%) | 289.47-352.91 | +2.8% / -9.7% | +5.9% | 8.5M |
| MSTR | 58.09 (08:49 sip) | -1.8% | 59.15 | 5.79 (9.8%) | 51.65-91.38 | -15.3% / -44.7% | -1.7% | 37.6M |
| ASML | 1,410.00 (08:49 sip) | -1.7% | 1,434.43 | 52.82 (3.7%) | 1,235.10-1,441.13 | +8.2% / -2.2% | +9.2% | 1.9M |
| KLAC | 150.50 (08:49 sip) | -1.5% | 152.82 | 8.34 (5.5%) | 122.39-156.90 | +7.6% / +0.9% | +7.5% | 13.0M |
| ROST | 196.31 (08:49 sip) | -1.5% | 199.29 | 5.40 (2.7%) | 189.17-227.30 | -2.7% / -9.7% | +4.7% | 3.4M |
| ON | 70.81 (08:49 sip) | -1.4% | 71.80 | 3.71 (5.2%) | 57.48-72.78 | +9.5% / +3.4% | +12.6% | 10.3M |
