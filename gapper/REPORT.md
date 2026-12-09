# Premarket Report: December 9, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Tuesday's move, not this morning's.** The packet says "Scan run 2026-12-09 07:07 EST (premarket)." But for the names with clean data, `price` equals (or sits a tick off) `prior_close`: CMCSA 27.31 vs 27.31, SPCX 135.1 vs 135.1, COGT 26.2 vs 26.18, SPWR 5.28 vs 5.27, SENS 12.08 vs 12.07. The index proxies tell the same story: SPY's `prev_close` of 721.09 was Monday's close in yesterday's packet. So the gap column is Tuesday's close vs Monday's close. The only read on this morning is a headline: "US Stock Futures Decline Ahead of Nvidia Filing Deadline, Broadcom Earnings and Federal Reserve Decision" (Yahoo Finance).

**Data gaps.** The scan logged 82 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news (fiscal.ai) only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for 10 names (RPGL, NTH, AGXI, CRE, CIGL, FBYD, ELRY, APPC, SMDS, SPCX). `volume` and `rvol` are null for the 17 movers-sourced names. AGXI has no daily bars at all.

## Summary

- **The tape in one line:** Tuesday bounced on the large-cap proxies (QQQ +0.90%, DIA +0.59%, SPY +0.48%) while small caps kept slipping (IWM -0.36%). This morning's headlines say futures are lower into the Fed.
- **The catch we're watching:** It's Fed day. The packet has the Federal Funds Rate at 2:00 PM ET with a 4.25% forecast vs 4.00% previous, and the press conference at 2:30. Stacked on the same day: "Nvidia's delayed 10-Q is due today" (MarketWatch) and Broadcom earnings. CPI lands tomorrow at 8:30.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Tuesday vs Monday for most names (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **FVN** -57.81% ($56.7M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **RPGL** +52.14% (cap null): "Republic Power Group Limited Receives NASDAQ Notice Regarding Late Filing of Form 20-F"
- **NTH** -49.48% (cap null): "Nth Cycle Files SEC Form 4 Disclosures for Executive and Director Equity Grants"
- **VEEA** -48.82% ($15.0M, SEC-derived): "Veea Inc. Enters Definitive Share Exchange Agreement to Acquire NovaGen Longevity"
- **SPWR** +47.49% ($1.10B, SEC-derived): "SunPower Receives Nasdaq Deficiency Notice for Delayed Q3 2026 Filing"
- **TANH** -43.91% ($108.8M, SEC-derived): "Tantech Holdings Ltd. Shares Subject to Volatility Trading Halt"
- **AGXI** -42.31% (cap null): "Ace Green Recycling Announces Closing of Business Combination with Athena Technology Acquisition Corp. II"
- **CRE** +40.08% (cap null): "Cre8 Enterprise Limited Announces Unaudited Financial Results for the First Half of 2026"
- **CIGL** +35.57% (cap null): "Concorde International Group Ltd. Announces 15-for-1 Reverse Stock Split"
- **COGT** -31.89% ($4.56B, SEC-derived): "Levi & Korsinsky, LLP Announces Securities Investigation into Cogent Biosciences"
- **QXL** -29.38% ($68.6M, SEC-derived): "Quantum X Labs Announces Breakthrough in Quantum-Native Encryption Technology"
- **FBYD** -28.88% (cap null): "Falcon's Beyond Highlights Role in Creative Design and Flagship Attraction Development for Mattel City"
- **SENS** +27.16% ($661.7M, SEC-derived): "SENS accelerates data center investment with grid connection application in Motala"
- **ELRY** -26.19% (cap null): "Elroy Air, Inc. Completes Business Combination with Inflection Point Acquisition Corp. VII"
- **WSTNU** -26.17% ($237.9M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **LUNG** +24.36% ($148.9M, SEC-derived): "Pulmonx Insider Sold Shares Worth $431,250"
- **APPC** +23.05% (cap null): no headline in the packet (`catalyst_found: false`)
- **CMCSA** +8.46% ($56.34B, SEC-derived): "Comcast Business Announces 19 New Analyst and Industry Recognitions"
- **SMDS** +5.78% (cap null): no headline in the packet (`catalyst_found: false`)
- **SPCX** +5.34% (cap null): "BNP Paribas Initiates Coverage on SpaceX"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. Only two up-gappers carry a cap over $1B: SPWR and CMCSA. SPWR has null RVOL and sits at 5.28, under its prior-day high of 5.75. CMCSA is the closest call: RVOL 28.11, but 27.31 is 12 cents under its prior-day high of 27.43, so it isn't breaking out yet. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

The near-miss is **CMCSA** +8.46%. It clears the gap, price and cap bars, and 27.31 is above its 200-day of 25.4. It fails on one thing: 27.31 is under the prior-day high of 27.43. The catalyst set is real news: "Wolfe Research Upgrades Comcast to Outperform" and "Comcast Outlines Strategic Outlook and Operational Goals Ahead of 2027 Separation." If it opens above 27.43, it's worth a fresh look. That's a watch, not a pick.

The other 8%+ up-gappers fail on cap (SENS $661.7M, LUNG $148.9M), null cap (RPGL, CRE, CIGL, APPC), or the prior-day high (SPWR 5.28 vs 5.75).

## Market Trends of the Day

Tuesday was a bounce in big caps after two straight down days. QQQ led (+0.90%), DIA and SPY followed. Small caps didn't join in (IWM -0.36%). That's three red days in a row for IWM on the proxies.

This morning the setup is all event risk, and three events land on the same day. The Fed decides at 2:00 PM. Headlines lean hawkish: "Markets Should Expect Fed to Stay Tight Longer" (Bloomberg) and "Trump reportedly emailed Fed board members" (MarketWatch). Globally: "Asian Stocks Fall as Markets Await Fed Rate Decision" (WSJ).

Nvidia is still the AI story, and it's a filing story: "Nvidia's delayed 10-Q is due today. Here's what's at stake." (MarketWatch). Barron's is framing Broadcom as the other side of that trade: "Broadcom Earnings Are Wednesday. How It Could Win From Nvidia's Turmoil."

Software is getting judged on guidance and AI. "Salesforce Earnings Review: Shares Fell 5% as Weak Guidance Overshadowed Solid Quarter" (Morningstar), and "Adobe Earnings Should Be Strong, but AI Challenges Will Remain" (Barron's). Cybersecurity has a skeptic: "Cybersecurity stocks are having a banner year. Here's why Michael Burry is betting against two of the biggest winners."

Comcast is the one large-cap name on the gapper list with a clear story: an analyst upgrade and the 2027 separation outlook. Biotech got a reminder of FDA risk with COGT down 31.89% on a PDUFA delay.

Beyond that, the list is micro-cap churn: reverse splits, de-SPACs, deficiency notices. That's not a sector move.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Monday). These read as Tuesday's close, not this morning's futures:

- SPY 724.57 (prev 721.09), +0.48%
- DIA 507.39 (prev 504.42), +0.59%
- QQQ 649.9 (prev 644.13), +0.90%
- IWM 270.48 (prev 271.45), -0.36%

VIX, 10Y, 3M, WTI and DXY are all null. With the 10Y and 3M null on Fed day, the packet doesn't show how much of the decision is priced in.

Names with a cap in the packet vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- CMCSA 27.31: 12 cents under its prior-day high of 27.43, above its 200-day of 25.4. The cleanest chart in the packet.
- SPWR 5.28: under 5.75. Its 200-day prints as 0.84 against a $5 stock and a `prev_close` of 3.58. Don't trust that number.
- COGT 26.2: under 27.68, under its 200-day of 34.97.
- SENS 12.08: 8 cents under 12.16, above its 200-day of 7.45. Cap $661.7M keeps it off both lists.
- SPCX 135.1 (cap null): 53 cents under 135.63, under its 200-day of 143.59.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that came through (SMDS 36.92, CMCSA 28.11, SPCX 25.15) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only).

**Today (2026-12-09) is Fed day:**

- 2:00 PM ET: Federal Funds Rate. Forecast 4.25%, previous 4.00%.
- 2:00 PM ET: FOMC Economic Projections (no forecast/previous in the packet).
- 2:00 PM ET: FOMC Statement.
- 2:30 PM ET: FOMC Press Conference.

The forecast is a quarter-point hike from the previous rate. Expect the morning to drift and the real move to come after 2:00. For day trades, the 10:00 to 3:30 window overlaps the decision and the presser, so any setup that triggers after 2:00 is trading the Fed, not the chart.

**Tomorrow (2026-12-10) at 8:30 AM ET, CPI:**

- Core CPI m/m: forecast 0.2%, previous 0.3%.
- Core CPI y/y: forecast 2.9%, previous 2.6%.
- CPI m/m: forecast -0.1%, previous 0.4%.
- CPI y/y: forecast 3.7%, previous 3.7%.

So you get the Fed decision and then an inflation print the next morning. Headline y/y is expected flat at 3.7%, and core y/y is expected to rise to 2.9% from 2.6%.

## Coming Up

- **Tomorrow's events:** CPI and Core CPI at 8:30 AM ET (figures above).
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. From the headlines: Broadcom reports today ("Broadcom Earnings Are Wednesday," Barron's). Adobe and Micron are flagged as upcoming ("Adobe Earnings Should Be Strong, but AI Challenges Will Remain," "Prediction: Micron Stock Will Do This After Its December Earnings Report"), with no date in the packet. Nvidia's delayed 10-Q is due today.

## Skips and Traps

- **The whole list, as a premise:** these are Tuesday's moves vs Monday, not this morning's gaps.
- **SPWR** +47.49%: up on bad news. The headline set is "SunPower Receives Nasdaq Deficiency Notice for Delayed Q3 2026 Filing" and "Northland Securities Downgrades SunPower to Market Perform." It's under the prior-day high, and the 200-day of 0.84 looks broken. Trap.
- **RPGL** +52.14%: up on a late-filing notice ("Receives NASDAQ Notice Regarding Late Filing of Form 20-F") plus a stack of reverse splits (1-for-16, 1-for-40). Cap null, 243-share 20-day average. Trap.
- **CIGL** +35.57%: "15-for-1 Reverse Stock Split" distorts the gap math. The other headline is an MOU, not a deal. Cap null. Skip.
- **CRE** +40.08%: the headline set mixes four different companies (Cre8 Enterprise, Critical Elements Lithium, Conduit Holdings). No clear catalyst for this ticker. Cap null. Skip.
- **SENS** +27.16%: the headline set mixes SENS, Sensirion and Senseonics. The Senseonics items are a product launch and analyst forecast updates. Cap $661.7M is under both bars. Skip.
- **LUNG** +24.36%: lead headline is an insider sale ("Pulmonx Insider Sold Shares Worth $431,250"). Nothing in the set explains a 24% pop. $148.9M cap. Skip.
- **APPC** +23.05%, **SMDS** +5.78%: no catalyst found, cap null. APPC's 20-day average volume is 42 shares. Skip.
- **SPCX** +5.34%: cap null so it can't be screened. The headline set cuts both ways: "Tesla and SpaceX Terminate Merger Talks," "New York Times Sues SpaceX Unit Over Copyrighted Content Used to Train Grok," "SpaceX Insider Share Lockup Expiration," alongside a $93 million Space Force task order. Under its prior-day high and its 200-day. Skip.
- **COGT** -31.89%: "Cogent Biosciences Expects PDUFA Date Delay Following FDA Request for REMS," plus a securities investigation and a Wedbush target cut to $41 from $55. Under its prior-day high and its 200-day. Not a long.
- **FVN** -57.81%, **WSTNU** -26.17%: no catalyst, and the numbers don't hang together. FVN's `prev_close` is 23.7 but its `prior_close` is 10.5. WSTNU's price is 29.53 vs a prior-day high of 10.31, with a 20-day average volume of 0. Skip.
- **VEEA** -48.82%, **NTH** -49.48%, **TANH** -43.91%, **AGXI** -42.31%, **ELRY** -26.19%, **QXL** -29.38%, **FBYD** -28.88%: micro-cap or null-cap decliners. These are de-SPACs (AGXI, ELRY), a fresh listing (NTH), reverse splits and a volatility halt (TANH), and a share exchange deal (VEEA). AGXI has no daily bars. Skip all.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
