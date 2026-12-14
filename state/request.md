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

## Your last post-open review (2026-12-11)

*For continuity: what you were watching and why. The book state below is
current and overrides anything here.*

# Post-open review: Friday 2026-12-11, 10:05 ET (16:05 Stockholm, ET +6h)

**Summary:** no changes. All three resting entries stay, both open positions keep their brackets, and I'm adding no new trades. The new leads were META long and GOOGL short. Both come from the same JPMorgan internet note as ABNB, and both fail on value.

### 1. Since the open

- **No US data today.** Fed speakers (Cook, Waller, Goolsbee) appear only on an undated Newsquawk primer, so I treat their timing as unverified.
- **The open was flat with a big rotation.**
  - SPY is at 703.24 (flat) and QQQ +0.3%. The open range was 701.87–706.20.
  - Oil kept falling. USO is −6.7%, XLE −4.6% at 58.98, under its 59.55 20-day low. XOM and CVX are about −5%.
  - Airlines are up 5–8%.
- **What's new since the morning:**
  - JPMorgan's 2027 internet outlook (Investing.com, 07:21 ET) names META, AMZN and GOOGL as its top picks. META is +3.1% at 669.58. It went 4 points through its 673.42 20-day high and then dropped back below it.
  - GOOGL is −2.7% at 264.53. It touched 262.13, under its 262.53 20-day low, after Piper Sandler cut its price target to $342 from $345. Piper kept its Overweight rating; the cut cited an ad-buyer survey showing spend moving from search to AI chatbots.

### 2. Fills, positions and resting entries

- **DOCU long: stopped out**, −0.99R. That is in the closed-trades list, so nothing to manage.
- **AMGN long, session 8 of 10.** Last 473.66, stop 468, target 507.
  - **Invalidation: no.** I found no Amgen news dated December. The latest items are the Opdivo-biosimilar settlement (Nov 24) and the Q3 results (Nov 3). There's no failed trial, no FDA setback and no downgrade after Dec 2.
  - **Keep.**
- **LYFT short, session 4.** Last 14.81, stop 16.70, target 13.25.
  - **Invalidation: no.** I found no deal, no autonomous-vehicle partnership, no upgrade and no guidance raise after Dec 8.
  - **Keep.**
- **ABNB buy stop at 192.40: keep.** It opened at 189.11, below the trigger, so the order was accepted. The range so far is 186.61–189.89 and it last traded 188.84. I found no downgrade. Because today is Friday, the harness clears it tonight if it hasn't triggered.
- **TGT short limit at 169.00: keep.** It's at 166.60 with a high of 167.18, so it hasn't reached the 171.77 cancel level. It's cleared tonight.
- **SNPS long limit at 427.00: keep.** It's at 435.49 with a low of 430.70. I found no new Synopsys news, and it's cleared tonight.

### 3. The morning's plans

- **ABNB opened above 192.40:** not triggered. It opened at 189.11 and the buy stop is live.
- **Cancel ABNB if it trades under 186 by 10:05:** not triggered. The low was 186.61.
- **TGT above 171.77:** not triggered, so it stays.
- **XLE short if it got back above 61.50 with USO under 132:** not triggered. It extended lower to 58.98, about 2.5 ATR under Thursday's close.

### 4. New plays

None.
- **META:** the setup is sound, but my own numbers give it slightly negative value. Details below.
- **No short cleared the bar either.** Energy is 2.5 ATR extended into weekend Iran-headline risk. GOOGL's catalyst is a $3 target trim on the same morning JPMorgan named it a top pick.

### 5. Passing on

- **META long.**
  - **Levels:** buy stop 678.50 (above today's 677.44 high), stop 648.00 (below the 649.34 prior close, where the gap has fully faded), target 745.00 (+2.18R). P 0.31, so value is 0.31 × 2.18 − 0.69 ≈ **−0.01R**.
  - **Why the catalyst is weaker than ABNB's:** being named a top pick is a reiteration, not a rating change. Stifel's Buy/$765 initiation came around Dec 8–9, so it isn't new.
  - **The price already rejected the breakout:** it went 4 points through 673.42 and dropped back.
  - **It doubles a bet I already hold:** ABNB rests on the same JPMorgan note.
- **GOOGL short.**
  - **Levels:** sell stop 261.50 (below the 20-day low), stop 274.50, target 235.50 (2.0R). P 0.29, value about −0.13R.
  - **Why the catalyst is weak:** Piper kept its Overweight rating, and JPMorgan named GOOGL a top pick the same morning.
  - **It's already stretched:** it's 13% off its 20-day high, and the Gemini-in-schools lawsuit dates from Dec 2.
- **Energy shorts (XLE, XOM), no new levels.** They're about 2.5 ATR extended, and the morning's XLE pass is already in the shadow book.
- **Airline longs:** UAL is up 1.65 ATR, which would be chasing. The morning's UAL limit at 105 is already in the shadow book.
- **SHOP, RBLX, LULU and BIDU: no levels.**
  - **SHOP and RBLX:** high-ATR names riding the same JPMorgan note. RBLX is 25% above its 20-day average.
  - **LULU:** a bounce after Tuesday's guidance cut, with no fresh catalyst.
  - **BIDU:** I didn't verify why it's up.

### 6. For tomorrow (Monday Dec 14)

- **AMGN** is in session 9 on Monday and session 10 on Tuesday. If it's still open, Tuesday's brief closes it under rule 3.
- **PPI** prints Tue Dec 15 at 08:30 ET (14:30 Stockholm). It touches every position.
- **ABNB:** if the buy stop doesn't trigger today and the stock holds above 186 with no downgrade, Monday's brief can re-place the buy stop just above Friday's high, with stop 184.90.
- **META:** Monday's brief can consider a buy stop above 677.44 only if Friday closes above 673.42.
- **XLE:** still the morning's condition. Short only on a bounce back above 61.50 with Brent under $87.

**Book state:** gross is 63% of equity (cap 150%) and net +17% (cap ±100%). Risk at stake is 2.49% (cap 4%), with 5 of 8 slots used. All of that is unchanged; it falls to about 1.6% risk and 2 slots if the three resting entries are cleared tonight.

```json
{
  "date": "2026-12-11",
  "no_trade": true,
  "session_note": "Flat index open with an oil-driven rotation (USO -6.7%, XLE under its 20-day low, airlines +5-8%). No morning condition triggered, so all brackets and resting entries stand. The new leads (META long on the JPM top-pick list, GOOGL short on a Piper target trim) both have zero or negative value on my numbers. I would act Monday on a META close above 673.42 (buy stop above 677.44) or an XLE bounce above 61.50 with Brent under $87.",
  "plays": [],
  "manage": [],
  "passed": [
    {
      "ticker": "META",
      "direction": "long",
      "entry_type": "stop",
      "entry": 678.50,
      "stop": 648.00,
      "targets": [745.00],
      "p_target_first": 0.31,
      "reason": "Dec 11 JPMorgan 2027 outlook named META a top-3 internet pick (Investing.com 07:21 ET), +3.1% to 669.58. A top-pick reiteration is a weaker catalyst than a rating change, the stock already went 4 points through the 673.42 20-day high and dropped back, and it doubles the ABNB bet on the same note. Value about -0.01R."
    },
    {
      "ticker": "GOOGL",
      "direction": "short",
      "entry_type": "stop",
      "entry": 261.50,
      "stop": 274.50,
      "targets": [235.50],
      "p_target_first": 0.29,
      "reason": "Testing its 262.53 20-day low after Piper Sandler cut its target to $342 from $345 on Dec 11 (ad-buyer survey, Overweight kept). Weak catalyst: JPMorgan named GOOGL a top pick the same morning, and it is already 13% off its 20-day high. Value about -0.13R."
    }
  ]
}
```

Sources:
- [Swingfolio: US pre-market, Dec 11 2026](https://swingfolio.com/daily/us/2026-12-11/morning)
- [WTAQ/Reuters: US stock futures inch lower after AI, rate-hike bets drive selloff](https://wtaq.com/2026/12/11/us-stock-futures-inch-lower-after-ai-rate-hike-bets-drive-selloff/)
- [AOL/Reuters: Wall St set for flat open as chip stocks rebound](https://www.aol.com/articles/us-stock-futures-inch-lower-104628000.html)
- [Investing.com: Why is Meta Platforms stock rallying today (Dec 11, 9:40 AM)](https://www.investing.com/news/stock-market-news/why-is-meta-platforms-stock-rallying-today-93CH-5082267)
- [Investing.com: These are JPMorgan's top internet picks for 2027](https://www.investing.com/news/stock-market-news/these-are-jpmorgans-top-internet-picks-for-2027-5081839)
- [TIKR: Could Meta actually climb 16%? (Stifel Buy, $765)](https://www.tikr.com/blog/could-meta-actually-climb-16-or-is-stifel-totally-wrong)
- [Parameter.io: Meta gets backing from Stifel and Morgan Stanley on Muse](https://parameter.io/meta-stock-gets-backing-from-stifel-and-morgan-stanley-on-muse/)
- [Walnut Invest: Meta next earnings (est. Jan 27, 2027)](https://walnutinvest.com/stocks/meta/earnings)
- [Wall Street Horizon: Meta earnings calendar](https://www.wallstreethorizon.com/meta-earnings-calendar)
- [Investing.com: Piper Sandler cuts Alphabet price target to $342](https://www.investing.com/news/analyst-ratings/piper-sandler-cuts-alphabet-stock-price-target-to-342-on-ai-search-disruption-93CH-5082194)
- [Investing.com: Why is Alphabet stock sliding today](https://www.investing.com/news/stock-market-news/why-is-alphabet-stock-sliding-today-93CH-5082310)
- [Cryptonomist: Alphabet closes at 271.98 (Dec 10)](https://en.cryptonomist.ch/2026/12/11/googl-alphabet-stock-analysis-closes-27198/)
- [EdWeek: Google faces lawsuit from parents over AI in schools (Dec 2)](https://www.edweek.org/policy-politics/google-faces-lawsuit-from-parents-over-ai-in-schools/2026/12)
- [Finviz: Lululemon shares fall more than 7% as outlook is cut](https://finviz.com/news/431590/lululemon-shares-fall-more-than-7-as-full-year-outlook-is-cut-and-footwear-exit-announced)
- [RTTNews: Amgen company news](https://www.rttnews.com/companies/7743/amgen-inc-amgn)
- [Finviz: Amgen Q3 2026 results](https://finviz.com/news/414641/amgen-reports-third-quarter-2026-financial-results)
- [StreetInsider: Lyft entity news](https://www.streetinsider.com/entities/Mark+Zuckerberg/lyft)
- [Newsquawk: Fedspeak primer (undated)](https://www.newsquawk.com/headlines/primer---todays-fedspeak-includes-bowman-cook-daly-goolsbee-miran-waller)

## Current book state
*Auto-generated. These are live figures - use them, do not estimate.*

- Time now: **09:05 ET** (14:05 UTC, 15:05 Stockholm), Monday 2026-12-14. The cash session opens at 09:30 ET (15:30 Stockholm), in 25 min, and closes at 16:00 ET (22:00 Stockholm). Anything scheduled before 09:05 ET today has already been released: look up the actual figure and the market's reaction, not the consensus.
- Equity: **$103,588.42**
- Cash: $94,978.64
- Session P&L so far: -0.05% (new entries are blocked at -3.0%)
- Gross exposure: $25,354 (24% of equity, cap 150%)
- Net exposure: $+8,610 (+8%, cap +/-100%)
- Risk at stake (entry to stop): $1,030 (0.99% of equity, cap 4.0%) — 3.01% left for new plays
- Slots: 2 open + 0 resting entries of 8 — you may add at most 6 more
- *Gross, net, risk and slots count resting entries as if filled.*
- A new long can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).
- A new short can be up to 50% of equity in notional: at 1% risk its stop must be at least 2.0% from entry (half that at 0.5%).

### Open positions

*Stop and target are the live resting orders. To change them, put the position in the `manage` array of your JSON block — prose alone does not move an order. Share of equity is signed notional, for the sector cap.*

| Symbol | Side | Qty | Avg entry | Last | Unreal. P&L | Share of equity | Stop | Target |
|---|---|---|---|---|---|---|---|---|
| AMGN | long | 36 | 482.00 | 471.72 | -370 (-2.1%) | +16% | 468.00 | 507.00 |
| LYFT | short | 559 | 15.76 | 14.98 | +437 (+5.0%) | -8% | 16.70 | 13.25 |

*What you wrote when you opened each one. The invalidation is the test for closing it early.*

- **AMGN**, opened 2026-12-02 (session 9 of at most 10), submitted with stop 468 and target 507, P 39%. Thesis: Contrarian upgrade (13 of 37 analysts at buy; Wells models 8% revenue CAGR vs Street 4.5%) drove a breakout above the 481.21 20-day high to a 52-week high that held through the open, with healthcare leading today's rotation. Buy a small pullback toward the breakout level and let the bracket run. Invalidation: Amgen announces a failed Phase 3 or an FDA setback (dazodalibep OASIZ, Uplizna gMG, MariTide); a broker downgrade of AMGN dated after Dec 2; or Wells Fargo withdraws or reverses the upgrade.
- **LYFT**, opened 2026-12-08 (session 5 of at most 10), submitted with stop 16.7 and target 13.25, P 33%. Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT. Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.

### Your record

56 closed trades: 18W / 38L, total +2.58R, net $+3,539 realized.

*Every idea is scored on the bracket as you submitted it: which of the initial target and the initial stop came first, within 10 sessions. R is profit over the risk budgeted.*

| | Ideas | Target first | Stop first | Average R |
|---|---|---|---|---|
| Trades taken, as managed | 56 | 20 | 32 | +0.05R |
| The same trades, bracket left alone | 56 | | | +0.06R |
| Ideas you passed on, or the caps dropped | 193 | 54 | 117 | -0.10R |

What you said against what happened, trades and passes together:

| You said | Ideas | Reached target first |
|---|---|---|
| 0%-30% | 2 | 100% |
| 30%-35% | 83 | 31% |
| 35%-40% | 104 | 29% |
| 40%-45% | 28 | 50% |
| 45%-50% | 5 | 20% |
| 50%-60% | 1 | 100% |

Base rate: 33% of 223 brackets reached target first. Your Brier score is 0.221; saying 33% every time scores 0.222.

### Last 5 closed trades

| Symbol | Direction | Exit | R | P&L | You said |
|---|---|---|---|---|---|
| DOCU | long | stop | -0.99R | $-511 | 37% |
| RBLX | long | target | +2.12R | $+1,085 | 36% |
| SPY | long | close | -0.05R | $-25 | 46% |
| HD | short | stop | -1.01R | $-516 | 36% |
| GLD | short | target | +2.15R | $+1,097 | 36% |

### Market data

*From Alpaca. History and averages are completed sessions (SIP, consolidated volume); last is the more recent of today's latest IEX trade and the consolidated tape as of 15 minutes ago, marked which; a stop entry's trigger has to be beyond it when the order goes in. A level taken from this table counts as verified. ATR is the 14-session average true range: a stop inside one ATR of entry is inside ordinary daily noise.*

#### Your positions and resting entries

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AMGN | 471.72 (08:05 sip) | -0.1% | 472.32 | 12.53 (2.7%) | 432.75-488.53 | +1.3% / +5.1% | -2.7% | 2.7M |
| LYFT | 14.98 (07:55 sip) | +0.4% | 14.92 | 0.82 (5.5%) | 14.63-18.25 | -10.3% / -10.5% | -11.3% | 11.4M |

#### Indices, rates, commodities and sectors

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| SPY | 708.00 (08:49 sip) | +0.4% | 705.29 | 13.28 (1.9%) | 686.75-760.12 | -2.8% / -5.8% | -3.1% | 60.3M |
| QQQ | 642.37 (08:49 sip) | +0.3% | 640.57 | 18.23 (2.8%) | 606.23-688.75 | -1.7% / -7.0% | -2.1% | 55.9M |
| IWM | 264.98 (09:04 iex) | +0.7% | 263.25 | 5.02 (1.9%) | 256.32-279.17 | -2.6% / -4.3% | -4.6% | 26.1M |
| DIA | 492.10 (08:49 sip) | +0.4% | 490.21 | 7.90 (1.6%) | 479.40-524.41 | -2.7% / -4.4% | -3.4% | 3.3M |
| TLT | 82.07 (09:04 iex) | +0.4% | 81.78 | 0.77 (0.9%) | 78.80-82.48 | +1.6% / +2.3% | +1.6% | 38.5M |
| GLD | 339.40 (08:49 sip) | -0.4% | 340.79 | 8.33 (2.4%) | 313.96-357.32 | +0.4% / -5.3% | -1.8% | 11.3M |
| USO | 130.22 (08:49 sip) | +1.0% | 128.87 | 4.49 (3.5%) | 126.79-147.02 | -6.8% / -12.9% | -7.0% | 2.9M |
| SMH | 427.03 (08:49 sip) | +0.0% | 427.03 | 25.91 (6.1%) | 393.88-500.27 | -3.7% / -15.7% | -3.1% | 11.3M |
| XLK | 156.20 (08:49 sip) | +0.1% | 156.07 | 5.90 (3.8%) | 148.09-173.65 | -2.9% / -11.1% | -2.9% | 15.5M |
| XLF | 54.60 (08:49 sip) | +0.5% | 54.31 | 0.93 (1.7%) | 54.28-58.81 | -3.7% / -3.3% | -3.8% | 41.3M |
| XLE | 59.28 (08:45 sip) | +0.8% | 58.82 | 1.27 (2.2%) | 58.74-64.97 | -5.2% / -8.6% | -6.5% | 30.1M |
| XLV | 179.20 (08:49 sip) | -0.1% | 179.46 | 3.18 (1.8%) | 176.71-191.33 | -1.9% / -0.5% | -3.2% | 12.2M |
| XLI | 163.87 (07:30 sip) | +0.2% | 163.53 | 3.45 (2.1%) | 155.70-173.03 | -1.3% / -2.2% | -4.2% | 9.1M |
| XLY | 115.89 (08:20 sip) | +0.5% | 115.27 | 2.39 (2.1%) | 112.03-121.82 | -2.3% / -0.9% | -3.9% | 8.4M |
| XLP | 89.81 (08:49 sip) | +0.6% | 89.28 | 1.39 (1.6%) | 89.27-93.75 | -2.3% / +0.4% | -3.6% | 19.7M |
| XLU | 42.00 (08:45 sip) | +0.4% | 41.81 | 0.64 (1.5%) | 41.77-44.91 | -4.1% / -2.5% | -5.9% | 22.5M |
| XLB | no trade today | - | 49.86 | 1.07 (2.1%) | 48.21-52.96 | -2.3% / -2.6% | -5.2% | 12.4M |
| XLRE | 43.82 (08:49 sip) | +0.6% | 43.57 | 0.61 (1.4%) | 42.40-44.78 | -0.3% / +1.2% | -1.8% | 7.5M |
| XLC | 111.36 (08:40 sip) | +0.3% | 110.98 | 2.58 (2.3%) | 99.75-112.22 | +3.2% / +3.2% | +2.7% | 6.8M |
| KRE | 62.92 (08:40 sip) | +0.6% | 62.54 | 1.39 (2.2%) | 62.51-73.02 | -8.5% / -10.8% | -6.3% | 21.8M |
| XHB | 102.31 (06:50 sip) | +1.6% | 100.66 | 2.53 (2.5%) | 96.34-104.66 | -0.7% / +0.9% | -2.3% | 1.9M |

#### Large caps

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| AAPL | 339.95 (08:52 iex) | +0.4% | 338.65 | 7.04 (2.1%) | 338.15-360.83 | -3.3% / -2.1% | -2.1% | 42.2M |
| MSFT | 439.50 (08:50 iex) | -0.1% | 439.91 | 15.64 (3.6%) | 435.70-526.93 | -8.7% / -13.8% | -2.2% | 27.6M |
| NVDA | 127.48 (08:49 sip) | -0.0% | 127.53 | 11.26 (8.8%) | 123.88-171.23 | -12.4% / -30.9% | -8.1% | 342.8M |
| AMZN | 253.35 (09:00 iex) | +0.4% | 252.39 | 8.53 (3.4%) | 235.96-274.00 | -1.6% / -1.6% | -0.8% | 42.9M |
| GOOGL | 270.01 (08:49 sip) | +0.4% | 268.85 | 10.37 (3.9%) | 262.07-304.73 | -4.8% / -11.8% | -5.7% | 37.6M |
| META | 683.50 (08:49 sip) | -0.5% | 686.82 | 27.19 (4.0%) | 558.25-687.47 | +9.4% / +5.0% | +9.9% | 15.3M |
| TSLA | 355.39 (08:49 sip) | +1.8% | 349.17 | 20.94 (6.0%) | 343.60-430.50 | -9.1% / -8.6% | -15.0% | 35.4M |
| AVGO | 351.50 (09:01 iex) | +0.2% | 350.80 | 18.28 (5.2%) | 278.00-369.26 | +7.4% / +4.8% | +10.6% | 32.4M |
| AMD | 420.69 (08:57 iex) | +0.1% | 420.28 | 34.02 (8.1%) | 370.40-571.14 | -7.5% / -17.9% | -6.8% | 36.8M |
| ORCL | 99.30 (08:49 sip) | +2.2% | 97.18 | 6.56 (6.7%) | 92.27-128.00 | -9.0% / -19.9% | -0.3% | 30.6M |
| NFLX | 62.30 (08:49 sip) | +0.7% | 61.89 | 2.00 (3.2%) | 56.56-63.95 | +3.5% / -3.0% | +6.7% | 38.6M |
| CRM | 165.59 (08:49 sip) | +0.6% | 164.55 | 8.50 (5.2%) | 163.75-220.00 | -12.7% / -23.3% | -8.7% | 9.3M |
| JPM | 304.65 (08:49 sip) | +0.6% | 302.90 | 7.27 (2.4%) | 301.00-346.80 | -5.3% / -8.2% | -4.7% | 7.3M |
| GS | 798.98 (08:45 sip) | +0.8% | 792.53 | 25.19 (3.2%) | 768.19-918.06 | -4.4% / -8.5% | -3.3% | 2.6M |
| BAC | 45.57 (08:49 sip) | +0.5% | 45.33 | 1.06 (2.3%) | 45.03-50.71 | -5.1% / -9.0% | -3.1% | 40.0M |
| XOM | 153.85 (08:45 sip) | +0.9% | 152.54 | 3.34 (2.2%) | 152.26-170.63 | -5.5% / -9.2% | -6.0% | 13.8M |
| CVX | 200.00 (08:40 sip) | +0.8% | 198.47 | 4.38 (2.2%) | 198.08-218.22 | -5.9% / -7.7% | -6.5% | 8.0M |
| LLY | 1,366.75 (08:49 sip) | -0.6% | 1,374.86 | 37.88 (2.8%) | 1,341.46-1,475.25 | -1.6% / +3.2% | -3.5% | 3.0M |
| UNH | 342.15 (08:49 sip) | +0.1% | 341.69 | 10.51 (3.1%) | 317.09-412.53 | -4.1% / -10.1% | -5.0% | 8.2M |
| JNJ | 255.80 (09:02 iex) | -1.0% | 258.48 | 6.02 (2.3%) | 256.70-288.81 | -4.2% / -3.0% | -3.7% | 8.2M |
| WMT | 124.48 (08:49 sip) | +0.2% | 124.17 | 2.63 (2.1%) | 123.03-132.93 | -2.7% / +1.7% | -1.8% | 23.7M |
| COST | 1,049.00 (08:40 sip) | +0.0% | 1,048.88 | 18.41 (1.8%) | 1,048.02-1,118.45 | -2.9% / +3.3% | -5.1% | 2.6M |
| HD | 348.20 (08:05 sip) | +0.6% | 346.02 | 7.87 (2.3%) | 328.15-363.36 | -0.6% / +5.2% | -3.0% | 5.0M |
| CAT | 531.30 (08:49 sip) | +0.2% | 530.00 | 23.39 (4.4%) | 508.11-611.93 | -5.6% / -17.9% | -9.6% | 3.4M |
| BA | 152.05 (08:58 iex) | -4.9% | 159.87 | 5.02 (3.1%) | 155.56-177.80 | -3.3% / -8.9% | -5.7% | 6.7M |
| DAL | 85.62 (08:45 sip) | +0.0% | 85.58 | 3.07 (3.6%) | 78.04-88.10 | +2.7% / +3.6% | +2.6% | 5.1M |
| UAL | 112.80 (08:40 sip) | -0.3% | 113.19 | 5.00 (4.4%) | 98.68-113.78 | +6.2% / +6.1% | +5.8% | 4.5M |

#### Today's biggest movers among 268 other liquid names (at least $5 and 1M average volume)

*Last price against the prior close, largest moves each way. A stock that has moved this far today usually has a dated reason: find it.*

| Symbol | Last (ET) | vs prev | Prev close | ATR14 | 20d low-high | Prev vs 20d / 50d avg | 5d | Avg vol 20d |
|---|---|---|---|---|---|---|---|---|
| RBLX | 74.10 (08:49 sip) | +3.5% | 71.58 | 3.82 (5.3%) | 43.43-74.17 | +26.4% / +36.8% | +19.8% | 10.9M |
| AFRM | 67.95 (08:49 sip) | +2.7% | 66.17 | 3.45 (5.2%) | 53.58-67.80 | +7.0% / -3.3% | +5.2% | 5.0M |
| GEV | 702.55 (08:49 sip) | +2.6% | 684.93 | 43.69 (6.4%) | 671.79-869.93 | -9.4% / -18.6% | -12.8% | 3.8M |
| MRVL | 151.85 (08:49 sip) | +2.0% | 148.86 | 12.19 (8.2%) | 117.80-165.76 | +2.2% / -22.2% | -2.0% | 28.9M |
| PRU | 107.99 (08:05 sip) | +1.9% | 105.94 | 3.05 (2.9%) | 105.83-122.89 | -10.6% / -9.2% | -11.1% | 1.8M |
| MDT | 93.00 (08:35 sip) | +1.9% | 91.30 | 2.67 (2.9%) | 89.64-104.49 | -5.3% / -4.7% | -2.9% | 8.8M |
| TGT | 167.09 (08:49 sip) | +1.7% | 164.30 | 5.21 (3.2%) | 156.14-180.86 | -3.2% / +2.4% | -7.1% | 4.8M |
| NOW | 76.74 (08:49 sip) | +1.6% | 75.55 | 4.11 (5.4%) | 75.47-102.86 | -15.2% / -33.7% | -10.5% | 18.2M |
| BMY | 55.50 (08:49 sip) | -7.3% | 59.90 | 1.66 (2.8%) | 57.88-65.54 | -2.9% / -2.2% | -7.7% | 12.0M |
| FCX | 49.60 (08:49 sip) | -2.8% | 51.04 | 2.35 (4.6%) | 45.38-60.39 | -1.7% / -16.0% | -5.6% | 16.7M |
| CRWD | 225.65 (08:49 sip) | -2.5% | 231.40 | 17.25 (7.5%) | 194.70-278.37 | -1.3% / -4.6% | -13.4% | 13.5M |
| HPQ | 27.70 (08:49 sip) | -2.4% | 28.39 | 1.68 (5.9%) | 27.19-32.79 | -4.3% / -5.8% | -9.0% | 14.8M |
| PDD | 89.30 (08:49 sip) | -2.4% | 91.52 | 3.02 (3.3%) | 76.88-93.03 | +7.1% / +11.5% | +9.0% | 9.2M |
| GE | 338.00 (08:49 sip) | -2.4% | 346.19 | 9.63 (2.8%) | 306.02-349.15 | +4.9% / +8.7% | +2.8% | 4.0M |
| ZS | 252.70 (08:49 sip) | -2.0% | 257.98 | 20.89 (8.1%) | 180.47-309.58 | +6.7% / +12.3% | -13.1% | 4.1M |
| PANW | 431.91 (08:49 sip) | -1.8% | 439.82 | 27.50 (6.3%) | 301.28-481.24 | +12.5% / +16.6% | -5.7% | 9.6M |
