Write this week's review. Today is 2026-12-26.

## The record to date

```

  Entry fill rate  61%  (59 filled / 96 proposed, 37 never reached)

====================================================================
  PERFORMANCE   59 closed trades
====================================================================
  Net P&L         $+2,928.12
  Win rate        32.2%  (19W / 40L)
  Avg win         +1.60R
  Avg loss        -0.73R
  Expectancy      +0.02R per trade
  Total R         +1.37R
  Best / worst    +2.63R / -1.74R
  Max drawdown    -6.29R

  Brackets left alone  +1.85R over 59 of these trades (as managed: +1.37R)
  What was done after entry - stops moved, closes by hand, stops that
  filled early - has cost 0.48R.

  5 closed trade(s) not in calibration yet: `manage` moved their levels
  and the bracket replay has not resolved them (or neither level came
  within its window).

  ----------------------------------------------------------------
  CALIBRATION   54 trades with a stated probability
  ----------------------------------------------------------------
  stated           n   mean said    actual
  30%-35%          6        33%       33%
  35%-40%         30        37%       37%
  40%-45%         14        41%       36%
  45%-50%          3        46%       33%
  50%-60%          1        52%      100%

  Brier score     0.230   (lower is better; always saying the 37% base rate scores 0.233)

  ! 2 trade(s) marked wrong-thesis/right-outcome. These are the dangerous ones.

====================================================================
  SHADOW BOOK   310 ideas passed on or dropped, 285 resolved
====================================================================
  Never filled    61
  Target first    62
  Stop first      134
  Expired         28   (neither level inside the window)
  Ambiguous       0   (both in one bar - not scored)
  Avg R if taken  -0.06R over 224 filled ideas   (trades actually taken: +0.02R)
  A shadow book that out-earns the trades taken says the filter is rejecting
  the better ideas.

  ----------------------------------------------------------------
  CALIBRATION   196 passed ideas with a stated probability
  ----------------------------------------------------------------
  stated           n   mean said    actual
  0%-30%          10        28%       30%
  30%-35%         92        32%       34%
  35%-40%         78        36%       24%
  40%-45%         14        40%       64%
  45%-50%          2        45%        0%  <-- overconfident

  Brier score     0.217   (lower is better; always saying the 32% base rate scores 0.216)
  The stated probabilities do not beat the base rate: they are not telling
  the better ideas from the worse ones.

  ----------------------------------------------------------------
  CALIBRATION   250 trades and passed ideas together with a stated probability
  ----------------------------------------------------------------
  stated           n   mean said    actual
  0%-30%          10        28%       30%
  30%-35%         98        32%       34%
  35%-40%        108        36%       28%
  40%-45%         28        41%       50%
  45%-50%          5        46%       20%  <-- overconfident
  50%-60%          1        52%      100%

  Brier score     0.220   (lower is better; always saying the 33% base rate scores 0.220)

```

## Closed trades without a thesis verdict

1 in all, oldest first; the 1 below are this review's.

### 125eea65: LYFT short, proposed 2026-12-08 (open)

- market entry planned at 15.775, filled 15.759; stop 16.7, target 13.25; conviction 3, P(target first) 0.33
- Closed 2026-12-21 by close at 15.0742: +0.74R, $+383. Left alone the bracket ended in expired at +0.69R
- Catalyst: MoffettNathanson cut LYFT to Sell from Neutral, PT $19->$13, on decelerating US trip growth and FY27 downside (TheFly/TipRanks Dec 8 12:50 UTC; CNBC). Same firm cut UBER to Neutral; Stifel initiated DASH at Hold. Since the open LYFT broke its 15.65 20d low and UBER hit a 52w low of 62.18.
- Thesis: A rare Sell rating from a top transport analyst, confirmed across the sector at the open, with LYFT pinned at its session low below the 20-day low. Downgrade drift plus weak small-cap breadth into a Fed hike favours continuation toward the $13 PT.
- Invalidation: Lyft announces a takeover approach/strategic deal, a new or expanded AV partnership, or raised Q4/FY27 guidance after Dec 8; another broker upgrades LYFT after Dec 8; or MoffettNathanson reverses the call.
- Bear case: The downgrade may already be priced after a 1-ATR drop; UBS says robotaxi risk is reflected in the shares, and the same analyst calls UBER cheap/oversold, which could set up a sector bounce after the Fed.
- Notes: 2026-12-21: close requested - Condition 3: position is in its tenth session (opened 2026-12-08); bracket did not resolve.

## The past week's session logs

### 2026-12-21.submit.txt

```
====================================================================
  SESSION 2026-12-21   equity $102,839.60   day P&L -0.15%
====================================================================

  POSITION MANAGEMENT

  [OK] LYFT CLOSE x559
      Condition 3: position is in its tenth session (opened 2026-12-08); bracket did not resolve.

  ----------------------------------------------------------------

  [OK] VST LONG
      entry 142.50 (limit)  stop 135.30  target 157.50  [2.08R]
      qty 71  notional $10,118  risk $511.20 (0.50% of equity, tier 0.5%)
      P(target first) 34%   conviction 3
      stated EV +0.05R   (breakeven P at 2.08R is 32%)
      ! entry 142.5 is 3.3% from last price 147.44

  ----------------------------------------------------------------
  BOOK-LEVEL ADMISSION   highest conviction first
      book now: 1 positions/resting entries, gross 8%, net -8%, risk at stake 0.51%
      + VST    admitted  -> gross 18%, net +2%, risk 1.01%

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . ASML   short stop 1388.00  stop 1448.00  target 1268.00  P 30%
      . NKE    short stop 31.20  stop 33.50  target 26.60  P 27%
      . GOOGL  long  limit 286.00  stop 273.00  target 312.00  P 31%
      . DAL    long  limit 81.70  stop 77.80  target 89.50  P 30%

  ----------------------------------------------------------------
  1 approved, 0 rejected.  Total new risk $511.20
```

### 2026-12-21.research.txt

```
35 lookups in 36 turns, 396 s
WebSearch: stock market today December 21 2026 futures
WebSearch: premarket movers Monday December 21 2026
WebSearch: economic calendar week of December 21 2026 GDP PCE durable goods jobless claims
WebFetch: https://www.newsquawk.com/headlines/newsquawk-weekly-economic-release-21st---25th-december-2026
WebSearch: Alphabet Google stock rises premarket December 21
WebSearch: Vistra VST stock jumps news December 2026
WebFetch: https://aktiencheck.de/en/artikel/wall-street-heute-21-12-2026
WebFetch: https://mlq.ai/news/alphabet-jumps-37-premarket-as-anthropic-slips-before-nasdaq-100-debut/
WebSearch: Vistra Amazon Beaver Valley small modular reactors
WebSearch: Senate passes AI chip export controls China bill semiconductor stocks
WebSearch: Berkshire Hathaway Delta Air Lines stake filing December 2026
WebFetch: https://www.sec.gov/Archives/edgar/data/0001692819/000114036126048913/ef20088225_ex99-1.htm
WebSearch: Berkshire Delta Form 4 shares purchase 10% December 18 2026
WebSearch: House vote chip export controls Monday Export Controls Modernization Act Nvidia
WebFetch: https://www.cnbc.com/2026/12/20/senate-passed-chip-export-control-bills-nvidia-scandal-china.html
WebSearch: Vistra Amazon power purchase agreement Beaver Valley analyst reaction stock premarket
WebSearch: 10-year Treasury yield 5% Fed rate hike expectations VIX December 2026
WebFetch: https://247wallst.com/investing/2026/12/19/amazon-could-be-the-catalyst-vistra-stock-needs/
WebFetch
```

### 2026-12-21-open.submit.txt

```
====================================================================
  SESSION 2026-12-21   equity $102,909.90   day P&L -0.08%
====================================================================

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . LRCX   short market 187.23  stop 200.00  target 165.00  P 28%

  ----------------------------------------------------------------
  No new positions today.
  1 idea(s) for the shadow book.


  Logged to journal.csv
```

### 2026-12-21-open.research.txt

```
20 lookups in 21 turns, 132 s
WebSearch: stock market today December 21 2026
WebSearch: Target eBay Best Buy shares fall December 21 2026
WebSearch: Roblox stock jumps December 21 2026
WebFetch: https://www.tipranks.com/news/stock-market-today-dec-21-holiday-shortened-week-kicks-off-with-pce-data-ahead
WebSearch: chip equipment stocks Applied Materials Lam KLA fall export controls House vote Dec 21
WebSearch: Vistra stock Amazon Beaver Valley analyst reaction price target
WebFetch: https://www.hkmoneyclub.com/en/2026/12/21/chip-stocks-fall-broadly-ahead-of-house-vote-as-nvidia-rises-2/
WebSearch: Vistra shares Monday Amazon nuclear deal trading
WebSearch: Chicago Fed National Activity Index November 2026 released
WebSearch: GM Ford Rivian shares rise Monday December 21
WebSearch: retail stocks Target Best Buy eBay down Monday holiday sales
WebSearch: Benzinga Why are X-Energy Vistra stocks soaring Monday
WebSearch: Target stock downgrade December 21 2026
WebSearch: eBay stock falls December 21 2026
WebSearch: House vote export controls modernization act time 4 p.m. suspension December 21 2026
WebFetch: https://www.yahoo.com/news/politics/articles/house-vote-post-nvidia-chip-100002032.html
WebFetch: https://247wallst.com/investing/2026/12/21/mondays-biggest-dividend-stock-calls-from-wall-street-nike-darden-dollar-general-and-more
WebSearch: Vistra VST price target raised Amazon deal December 21 analyst
WebSearch: Roblox RBLX shares news today upgrade
WebFetch: https://www.tipr
```

### 2026-12-22.submit.txt

```
====================================================================
  SESSION 2026-12-22   equity $102,909.89   day P&L +0.00%
====================================================================

  [OK] GILD LONG
      entry 159.00 (limit)  stop 154.40  target 167.00  [1.74R]
      qty 111  notional $17,649  risk $510.60 (0.50% of equity, tier 0.5%)
      P(target first) 40%   conviction 3
      stated EV +0.10R   (breakeven P at 1.74R is 37%)

  ----------------------------------------------------------------
  BOOK-LEVEL ADMISSION   highest conviction first
      book now: 1 positions/resting entries, gross 10%, net +10%, risk at stake 0.50%
      + GILD   admitted  -> gross 27%, net +27%, risk 0.99%

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . LRCX   short market 177.00  stop 192.50  target 158.00  P 30%
      . NVDA   short market 134.37  stop 143.00  target 120.00  P 30%
      . AMRZ   long  limit 44.80  stop 42.90  target 48.50  P 30%
      . XLE    long  limit 61.00  stop 59.50  target 63.80  P 32%

  ----------------------------------------------------------------
  1 approved, 0 rejected.  Total new risk $510.60 (0.50% of equity)
  4 idea(s) for the shadow book.

  ! Market is closed. Next open: 2026-12-22T09:30:00-05:00
    Orders will queue. Market orders will fill at the next open.

  > GILD long x111 submitted [pending_new]  id=38d2ee0f

  Logged to journal.csv
```

### 2026-12-22.research.txt

```
37 lookups in 38 turns, 391 s
WebSearch: stock market today December 22 2026 futures
WebSearch: House vote chip export controls MATCH Act result
WebSearch: oil prices jump December 22 2026
WebFetch: https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html
WebSearch: stock futures Tuesday chip stocks fall oil premarket Dec 22
WebFetch: https://finance.yahoo.com/markets/stocks/articles/nvidia-asml-adrs-drop-premarket-133727367.html
WebFetch: https://www.tipranks.com/news/stock-market-today-dec-22-futures-waver-as-house-advances-bill-to-curb-chinas-ai-chip-access
WebFetch: https://cnbc.com/2026/12/21/stock-market-today-live-updates.html
WebSearch: economic calendar Tuesday December 22 2026 GDP durable goods consumer confidence ADP weekly
WebSearch: Gilead FDA approval anito-cel multiple myeloma December 2026
WebSearch: crude oil rises Strait of Hormuz December 22 2026 Brent WTI
WebSearch: Gilead Kite anito-cel FDA approves press release
WebFetch: https://finscans.com/news/2026/12/22/oil-prices-rally-as-iran-claims-two-more-tankers-hit-mines
WebSearch: oil surges 4% Tuesday Hormuz tanker Iran crude jumps
WebFetch: https://www.biospace.com/press-releases/fda-approves-zenddmya-anitocabtagene-autoleucel-or-anito-cel-a-single-infusion-car-t-cell-therapy-for-relapsed-or-refractory-multiple-myeloma
WebSearch: Lam Research Applied Materials KLA shares MATCH Act China revenue exposure analyst December 22
WebSearch: Gilead stock decline December 2026 why shares fell

```

### 2026-12-22-open.submit.txt

```
====================================================================
  SESSION 2026-12-22   equity $102,909.89   day P&L +0.00%
====================================================================

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . AMD    short market 465.00  stop 506.00  target 420.00  P 33%
      . LRCX   short already logged or traded today - not counted twice
      . TLT    long  limit 79.90  stop 79.15  target 81.40  P 30%

  ----------------------------------------------------------------
  No new positions today.
  2 idea(s) for the shadow book.


  Logged to journal.csv
```

### 2026-12-22-open.research.txt

```
21 lookups in 22 turns, 161 s
WebSearch: consumer confidence December 2026 Conference Board
WebSearch: stock market today December 22 2026 chip stocks open
WebSearch: Gilead stock Zenddmya approval shares December 22
WebFetch: https://finance.yahoo.com/markets/live/stock-market-today-tuesday-december-22-dow-sp-500-nasdaq-chip-stocks-090406995.html
WebFetch: https://www.stocktitan.net/articles/stock-market-today-live-december-22-2026
WebSearch: US consumer confidence December 101.5 expected 103.3 prior actual
WebSearch: Trump sign chip export control bill White House MATCH Act
WebSearch: Vistra stock news December 22 2026
WebFetch: https://www.techtimes.com/articles/332842/20261222/chip-export-bill-passed-331-0-can-die-unsigned-if-donald-trump-gets-it-after-tuesday.htm
WebSearch: Cadence Design stock falls export bill EDA December 22
WebSearch: Gilead anito-cel Zenddmya analyst label Carvykti shares
WebFetch: https://m.in.investing.com/news/stock-market-news/why-is-cadence-design-systems-stock-plummeting-today-93CH-5502062?ampMode=1
WebSearch: investinglive US consumer confidence December 2026
WebFetch: https://uk.advfn.com/stock-market/share-news/US-Consumer-Confidence-Retreated-in-December/99953430
WebFetch: https://in.investing.com/news/stock-market-news/why-is-cadence-design-systems-stock-plummeting-today-93CH-5502062?ampMode=1
WebSearch: "consumer confidence" 92.2 December Conference Board labor market
WebSearch: oil prices Houthi Saudi Aramco attack December 22 Brent WTI
```

### 2026-12-23.submit.txt

```
====================================================================
  SESSION 2026-12-23   equity $102,909.89   day P&L +0.00%
====================================================================

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . KBH    short market 37.75  stop 40.30  target 32.60  P 26%
      . XHB    short stop 93.90  stop 97.30  target 88.80  P 30%
      . KRE    short market 60.80  stop 63.30  target 56.00  P 30%
      . SMH    long  market 438.18  stop 414.00  target 474.00  P 32%
      . LRCX   short limit 187.00  stop 196.50  target 165.00  P 28%
      . DAL    long  limit 82.30  stop 77.70  target 89.00  P 32%

  ----------------------------------------------------------------
  No new positions today.
  6 idea(s) for the shadow book.


  Logged to journal.csv
```

### 2026-12-23.research.txt

```
28 lookups in 29 turns, 368 s
WebSearch: stock market today December 23 2026 futures
WebSearch: GDP third estimate durable goods December 23 2026
WebSearch: oil prices fall December 23 2026
WebSearch: stocks futures Wednesday December 23 2026 GDP PCE chip stocks
WebSearch: US third-quarter GDP third estimate released December 23 2026
WebFetch: https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-23-dow-sp-500-nasdaq-090642629.html
WebFetch: https://cnbc.com/2026/12/22/stock-market-today-live-updates.html
WebFetch: https://uk.investing.com/news/economy-news/trump-on-chipexport-controls-pce-data-ahead--whats-moving-markets-5050453
WebFetch: https://www.zerohedge.com/markets/futures-edge-higher-trump-dithers-chip-curbs-oil-slides-ahead-pce
WebSearch: initial jobless claims week ended December 19 2026
WebSearch: November durable goods orders 2026 report December 23
WebSearch: Hub Group Ernst & Young auditor declined reappointment governance board independence
WebSearch: KB Home fourth quarter 2026 results guidance deliveries shares
WebSearch: KBW bank index bear market December 2026 banks falling why
WebFetch: https://investing.com/news/stock-market-news/hub-group-down-10-in-after-hours-as-raymond-james-flags-accounting-uncertainty-5102178
WebFetch: https://www.sec.gov/Archives/edgar/data/0000940942/000119312526506924/d191954d8k.htm
WebSearch: homebuilder stocks KB Home shares December 23 2026 mortgage rates Lennar
WebSearch: Lam Research stock LRCX Decemb
```

### 2026-12-23-open.submit.txt

```
====================================================================
  SESSION 2026-12-23   equity $102,909.89   day P&L +0.00%
====================================================================

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . KBH    short already logged or traded today - not counted twice
      . XHB    short already logged or traded today - not counted twice

  ----------------------------------------------------------------
  No new positions today.
```

### 2026-12-23-open.research.txt

```
16 lookups in 17 turns, 117 s
WebSearch: new home sales November 2026
WebSearch: Trump chip export bill sign veto December 23
WebSearch: KB Home stock KBH today
WebFetch: https://stockanalysis.com/stocks/kbh/
WebFetch: https://mlq.ai/news/new-home-sales-fall-111-to-562000-pace-in-november-down-258-on-year/
WebSearch: new home sales 562,000 November Census December 23 2026 homebuilders
WebSearch: stock market today December 23 2026 stocks open
WebFetch: https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-23-dow-sp-500-nasdaq-090642629.html
WebFetch: https://cnbc.com/2026/12/22/stock-market-today-live-updates.html
WebSearch: "new home sales" November 11.1% 562,000
WebSearch: SpaceX buy Nvidia chips $250 billion New York Times
WebFetch: https://www.census.gov/construction/nrs/current/index.html
WebSearch: Mosaic stock MOS rises December 23 2026
WebSearch: Moderna stock falls December 23 2026
WebSearch: Vistra VST stock news December 23
WebSearch: Gilead GILD news December 23 2026
```

### 2026-12-24.submit.txt

```
====================================================================
  SESSION 2026-12-24   equity $102,909.89   day P&L +0.00%
====================================================================

  ----------------------------------------------------------------
  PASSED IDEAS   logged to the shadow book and scored later, no orders
      . SPY    long  market 736.85  stop 721.00  target 753.00  P 50%
      . MP     short market 37.88  stop 41.50  target 32.00  P 35%
      . CRM    short stop 152.40  stop 159.00  target 139.20  P 27%
      . HOOD   long  market 79.23  stop 74.50  target 86.30  P 33%

  ----------------------------------------------------------------
  No new positions today.
  4 idea(s) for the shadow book.


  Logged to journal.csv
```

### 2026-12-24.research.txt

```
27 lookups in 28 turns, 355 s
WebSearch: stock futures Christmas Eve December 24 2026
WebSearch: jobless claims December 24 2026
WebSearch: Trump chip export bill sign veto December 24
WebSearch: initial jobless claims week ending December 19 2026
WebSearch: stock market today December 24 2026 futures
WebFetch: https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-24-dow-sp-500-nasdaq-santa-claus-rally-121804405.html
WebFetch: https://thecompanychronicle.com/story/before-the-bell-december-24-2026
WebSearch: premarket movers December 24 2026 stocks moving before the bell
WebSearch: Altria Japan Tobacco Imperial Brands £40 proposal
WebSearch: Trump chip bill "sink" stocks Nvidia veto
WebFetch: https://www.cnbc.com/2026/12/24/stocks-making-the-biggest-moves-premarket-coin-ant-skhy-and-more-live-updates.html
WebSearch: KB Home stock close December 23 2026
WebSearch: MP Materials stock falls trade truce extension rare earth December 24
WebSearch: Robinhood Vlad Tenev performance award filing December 2026
WebFetch: https://stockanalysis.com/stocks/kbh/
WebFetch: https://stockanalysis.com/stocks/mp/
WebSearch: Salesforce stock 52-week low December 2026 why down
WebSearch: Santa Claus rally 2026 S&P 500 history odds window December 24 January 5
WebSearch: Gilead Sciences news December 23 2026
WebSearch: Imperial Brands board minded to recommend £40 Altria Japan Tobacco December 24 2026
WebSearch: stocks close December 23 2026 S&P 500 Nasdaq Dow 50,000 chips ral
```

### 2026-12-24-open.submit.txt

```
2026-12-24: no trades proposed.
  Half-day open +0.7% (SPY 739.32, just over its 20d high) with no new catalyst. Chip bill still unsigned (the review's SPY trigger, a dated veto/no-sign, did not happen), GILD/VST limits unfilled and cleared at the holiday, MP pass stands at 38.45. Would act Monday on an SPY pullback to 728-729 that holds, or on a dated chip-bill veto with SPY <=741.
```

### 2026-12-24-open.research.txt

```
14 lookups in 15 turns, 108 s
WebSearch: Trump chip export bill veto sign December 24
WebSearch: stock market today December 24 2026 open Dow S&P Nasdaq
WebFetch: https://www.denvergazette.com/2026/12/23/trump-signals-veto-on-chip-export-controls-warns-of-trade-war/
WebFetch: https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-24-dow-sp-500-nasdaq-santa-claus-rally-121804405.html
WebSearch: Dell stock rises December 24 2026
WebSearch: Moderna shares fall December 24 2026
WebSearch: MP Materials stock today rare earth truce
WebFetch: https://stockanalysis.com/stocks/mp/
WebSearch: stocks making biggest moves midday December 24 2026
WebFetch: https://www.cnbc.com/2026/12/24/stocks-making-the-biggest-moves-premarket-coin-ant-skhy-and-more-live-updates.html
WebSearch: Sandisk stock December 24 2026
WebSearch: Gilead Sciences news December 23 2026
WebSearch: Vistra stock news December 2026
WebSearch: Shopify stock up today December 24 2026
```

