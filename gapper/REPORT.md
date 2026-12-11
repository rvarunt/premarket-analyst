# Premarket Report: December 11, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Thursday's move, not this morning's.** The packet says "Scan run 2026-12-11 07:07 EST (premarket)." But for the names with clean data, `price` equals (or sits a tick off) `prior_close`: NVDA 125.44 vs 125.44, INTC 53.25 vs 53.25, SNDK 85.45 vs 85.45, IBIT 26.75 vs 26.75, IREN 13.73 vs 13.73, NOK 7.535 vs 7.54, SOFI 12.655 vs 12.65. SPY's `prev_close` of 724.61 was Wednesday's close in yesterday's packet, and SNDK's `prev_close` of 93.44 was its price yesterday. So the gap column is Thursday's close (CPI day) vs Wednesday's close. Reads on this morning come from headlines only.

**Data gaps.** The scan logged 95 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for ACOR, YSXT and JHMC. ACOR, NACB and JHMC have no daily bars. `rvol` is null for every movers-sourced name. The packet has no CPI result: the econ calendar only covers today and tomorrow, and both are empty.

## Summary

- **The tape in one line:** Thursday was a rout. SPY -2.92%, DIA -3.13%, QQQ -3.27%, IWM -3.04%. Overnight it kept going: "Asian Markets Slide as Tech Selloff, Fed Concerns Weigh" (WSJ), and "Stocks Plunge, Bonds Rally as AI Concerns Mount: Markets Wrap" (Bloomberg).
- **The catch we're watching:** whether AI credit fear keeps spreading. MarketWatch: "Did the Fed just go too far in hiking rates? Cracks in AI debt and riskier credit say so," with "Wall Street just logged its ugliest day more than a month." No scheduled high-impact data today, so the tape trades on that story alone.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Thursday vs Wednesday for most names (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **ACOR** +3567.87% (cap null): no headline in the packet (`catalyst_found: false`)
- **YSXT** +530.31% (cap null): "YSX Tech. Co., Ltd. Announces Results of October 2026 Extraordinary General Meeting"
- **NACB** -60.00% ($275.1M, SEC-derived): "ODNB Financial Corporation Completes Merger and Rebrands as National Capital Bancorp, Inc."
- **MEI** -57.42% ($154.6M, SEC-derived): "Methode Electronics, Inc. Reports Fiscal 2027 Second Quarter Financial Results"
- **LOVE** -50.26% ($82.8M, SEC-derived): "The Lovesac Company Reports Third Quarter Fiscal 2027 Financial Results and Introduces Reset for Growth Plan"
- **SPWR** +40.62% ($1.52B, SEC-derived): "SunPower Appoints Bernard Gutmann as Chief Accounting Officer"
- **NCT** +38.20% ($176.6M, SEC-derived): "Intercont (Cayman) Limited Announces 8-for-1 Reverse Share Split"
- **JHMC** -37.53% (cap null): no headline in the packet (`catalyst_found: false`)
- **WHLRL** +35.72% ($267.0M, SEC-derived): "How Full Year Earnings At IntegraFin Holdings Shares Has Changed Its Investment Story - Yahoo Finance"
- **APUS** +34.92% ($7.9M, SEC-derived): "MindWave Innovations Inc. Completes Corporate Restructuring of BlockAssure Joint Venture"
- **VNDA** +31.50% ($339.5M, SEC-derived): "Vanda Pharmaceuticals Rejects Unsolicited Acquisition Proposal from Bausch Health"
- **FEIM** +29.45% ($886.4M, SEC-derived): "Frequency Electronics, Inc. Announces Second Quarter of Fiscal Year 2027 Financial Results"
- **NANO** +27.95% ($924.6M, SEC-derived): "Nanoco Group plc Announces Grant of Nil-Cost Options Under Deferred Bonus Plan"
- **SNDK** -8.55% ($12.16B, SEC-derived): "SanDisk Corporation Presents at Barclays 24th Annual Global Technology Conference"
- **INTC** -7.46% ($283.02B, SEC-derived): "Citigroup Adjusts Intel Price Target to $90"
- **NOK** -5.75% ($43.27B, SEC-derived): "Nokia Collaborates with SK Telecom and NVIDIA on RAN Digital Twin Technology"
- **IBIT** -5.71% ($38.36B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **NVDA** -5.61% ($3.01T, SEC-derived): "NVIDIA CEO Jensen Huang Testifies Before Congress Regarding Chip Smuggling Scandal"
- **SOFI** -4.99% ($16.42B, SEC-derived): "BofA Securities Upgrades SoFi Technologies to Neutral From Outperform"
- **IREN** -4.02% ($4.91B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Only one up-gapper clears the $1B cap bar: SPWR. Its RVOL is null and 7.27 sits under its prior-day high of 7.32. Every other $1B+ name on the list is a down-gapper. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

Three up-gappers clear gap, price and cap. All three fail on the prior-day high:

- **FEIM** +29.45% ($886.4M): 78.63 vs prior-day high 80.66. It's above its 200-day of 63.82, so it's the closest thing to a near-miss. Earnings catalyst: "Frequency Electronics, Inc. Announces Second Quarter of Fiscal Year 2027 Financial Results," plus "Frequency Electronics Announces Approximately $12 Million in New Contract Awards Supporting Space and Defense Programs." Cap is under $2B, and the 20-day average volume is 9,582 shares. If it opens back over 80.66 it would still be a thin, sub-$2B name. Watch only.
- **NANO** +27.95% ($924.6M): 4.12 vs prior-day high 4.45, and under its 200-day of 9.5. Three of the five headlines are about Nanoco Group, a different company.
- **SPWR** +40.62% ($1.52B): 7.27 vs prior-day high 7.32. Up on bad news (see Skips).

## Market Trends of the Day

Risk-off, led by AI. Thursday's proxies all fell roughly 3%, with QQQ worst at -3.27%. The headlines tie it to two things: AI financing and a Fed that just hiked. "Did the Fed just go too far in hiking rates? Cracks in AI debt and riskier credit say so" (MarketWatch). "Stocks slide as AI fears linger, boosting US bonds" (Reuters). Bonds rallied while stocks fell, per both Bloomberg and Reuters, which reads as a growth scare more than an inflation scare. The packet has no yield numbers to confirm the size of that move.

Nvidia is the center of it. "Nvidia has lost nearly $1 trillion in market cap since Jensen Huang's return" (MarketWatch). NVDA -5.61% on the gapper list, with "NVIDIA CEO Jensen Huang Testifies Before Congress Regarding Chip Smuggling Scandal" leading its headline set. The rest of the AI complex went with it: INTC -7.46%, SNDK -8.55%, NOK -5.75%, IREN -4.02%. Crypto too: IBIT -5.71%. Every one of those is under its 200-day SMA.

The defensive trade is getting questioned. "Investors hiding in Walmart, Apple and Costco could be walking into a recession trap, Bank of America warns," saying recession risks are "still underpriced." On the other side, Fundstrat's Tom Lee calls it a "buyers' strike" and says "history says a 95% win rate could follow."

Elsewhere: "GameStop's stock drops 13% after the company proposes more than doubling its share count," with proceeds possibly going to "financing a bid for eBay." Costco said it has received $489 million in tariff refunds and is using them to cut prices. Reuters' week-ahead piece says investors "seek balm in tech earnings after rocky week."

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Wednesday). These read as Thursday's close, not this morning's futures:

- SPY 703.47 (prev 724.61), -2.92%
- DIA 491.71 (prev 507.58), -3.13%
- QQQ 632.21 (prev 653.61), -3.27%
- IWM 264.18 (prev 272.47), -3.04%

VIX, 10Y, 3M, WTI and DXY are all null, so the packet can't show how hard volatility spiked or how far yields fell.

Large-cap names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable). All of them closed at or near Thursday's lows relative to the prior-day high:

- **NVDA** 125.44: under its prior-day high of 132.85, way under its 200-day of 200.52. RVOL 25.74.
- **INTC** 53.25: under 56.95. Under its 200-day of 88.27. RVOL 26.73.
- **SNDK** 85.45: under 96.29. Its 200-day prints as 1248.9 against an $85 stock. Don't trust that number.
- **NOK** 7.535: under 7.98. Under its 200-day of 10.43. RVOL 19.23.
- **SOFI** 12.655: under 13.52. Under its 200-day of 16.71. RVOL 29.42.
- **IREN** 13.73: under 14.53. Under its 200-day of 39.89. RVOL 19.51.
- **IBIT** 26.75: under 27.51. Under its 200-day of 40.4. RVOL 12.39.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that came through (SNDK 54.64, SOFI 29.42, INTC 26.73, NVDA 25.74) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only).

**Today (2026-12-11):** no high-impact USD releases.

**Tomorrow (2026-12-12):** no high-impact USD releases. It's a Saturday.

Yesterday's CPI print isn't in the packet, so there's no figure to report here. What the headlines say about the Fed: MarketWatch frames the hike as possibly too far, with AI debt and riskier credit cracking. Bonds rallied on Thursday per Bloomberg and Reuters. The packet carries no yields or fed funds futures, so there's no read on what's priced in.

## Coming Up

- **Tomorrow's events:** nothing high-impact on the USD calendar for 2026-12-12.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. Reuters says investors "seek balm in tech earnings" next week but the packet names no companies or dates.

## Skips and Traps

- **The whole list, as a premise:** these are Thursday's moves vs Wednesday, not this morning's gaps.
- **SPWR** +40.62%: up on bad news. The headline set has "SunPower Receives Nasdaq Deficiency Notice for Delayed Q3 2026 Filing" and "Northland Securities Downgrades SunPower to Market Perform." Its 200-day prints as 0.88 against a $7 stock and its 20-day average is 29,361 shares on a $1.52B cap. Trap.
- **FEIM** +29.45%: real earnings catalyst, but under its prior-day high, sub-$2B cap, and a 9,582-share 20-day average. Watch only.
- **NANO** +27.95%: most of the headline set is Nanoco Group, a different company. What's left is a Taiwan office and an insider buy of $250,647. Under its 200-day. Skip.
- **VNDA** +31.50%: real catalyst. "Bausch Health Proposes Acquisition of Vanda Pharmaceuticals," and the company already rejected it ("Vanda Pharmaceuticals Rejects Unsolicited Acquisition Proposal from Bausch Health"). $339.5M cap, under its prior-day high of 6.07 and just under its 200-day of 5.74. Fails the cap bar. Skip.
- **NCT** +38.20%: two reverse splits, a "$200 Million Mixed Shelf Registration" and a "$6.32 Million Public Offering." $176.6M cap, 2,708-share 20-day average. Trap.
- **YSXT** +530.31%: null cap, an EGM proposing "Significant Capital Increase," and `prev_close` of 0.53 doesn't match `prior_close` of 3.42. 20-day average of 9,658 shares. Trap.
- **APUS** +34.92%: $7.9M cap. Four of five headlines are about MindWave Innovations, not Apimeds. Skip.
- **WHLRL** +35.72%: both headlines are about other companies (IntegraFin, McKesson). 20-day average volume of 0, and `prev_close` of 110.01 doesn't match `prior_close` of 85.0. Skip.
- **ACOR** +3567.87%, **JHMC** -37.53%: no catalyst found, no daily bars, null cap. ACOR going from 0.66 to 24.24 looks like a data issue, not a move. Skip.
- **IBIT** -5.71%: no catalyst found. Skip.
- **NACB** -60.00%: merger and rebrand to National Capital Bancorp, no daily bars. Probably a ticker change, not a real move. Skip.
- **MEI** -57.42%, **LOVE** -50.26%: earnings collapses, sub-$200M caps. LOVE's headline set mixes in Cannara Biotech. Skip.
- **SOFI** -4.99%: the lead headline reads "BofA Securities Upgrades SoFi Technologies to Neutral From Outperform." Neutral from Outperform is a downgrade, so the headline's wording doesn't match its content. Add a Goldman target cut to $16. Skip.
- **NVDA, INTC, SNDK, NOK, IREN**: down-gappers in a risk-off tape, all under their 200-days. Neither watchlist trades shorts. Skip.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
