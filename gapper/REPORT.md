# Premarket Report: December 14, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Friday's move, not this morning's.** The packet says "Scan run 2026-12-14 07:07 EST (premarket)." But for every large-cap name, `price` equals `prior_close`: IREN 12.06, CIFR 6.62, AAL 12.91, WULF 9.25, AVGO 350.51, RIG 4.46, HBAN 12.62. And `prev_close` matches Thursday's close from the last packet: SPY 703.47, IREN 13.73. So the gap column is Friday's close vs Thursday's close. Reads on this morning come from headlines only.

**Data gaps.** The scan logged 101 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). **The econ calendar failed** ("Live fetch failed and no cache available: 429 Client Error: Too Many Requests"), so there's no econ data in this report at all. Market cap is null for LITZ, SFIX, AIIO, AGXI, GMEC and GMEU. `rvol` is null for every movers-sourced name except CABO. On most of the micro-caps, `prev_close` doesn't match `prior_close` (CABO 1.47 vs 4.0, LITZ 32.15 vs 4.52, TANH 28.23 vs 37.44, AIIO 7.24 vs 10.55), so their gap numbers likely span more than one day.

## Summary

- **The tape in one line:** Friday was a split bounce after Thursday's rout. SPY +0.27%, QQQ +1.26%, DIA -0.32%, IWM -0.37%. Overnight: "Asia Stocks Set for Tight Range as AI Fears Linger" (Bloomberg) and "Global stocks rise, euro stays near 21-month low ahead of central bank meetings" (Reuters).
- **The catch we're watching:** AI credit stress and Oracle. CNBC's "Morning Call Sheet: Oracle earnings, AI credit risks and Fed outlook" sums it up. AI hosting names (IREN, CIFR, WULF) kept bleeding Friday even as QQQ bounced. Add MarketWatch's "Big funds are backing away from U.S. stocks just ahead of a record $7.7 trillion options event."
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Friday vs Thursday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **CABO** +168.71% ($22.4M, SEC-derived): "Cable One Cleared to Proceed with MBI Acquisition"
- **LITZ** -85.91% (cap null): no headline in the packet (`catalyst_found: false`)
- **ZSQR** +79.64% ($159.7M, SEC-derived): "Coeptis Therapeutics Holdings, Inc. Completes Symbol Change to ZSQR"
- **TANH** +60.47% ($281.5M, SEC-derived): "Tantech Holdings Ltd Announces Strategic Expansion into Global Live Entertainment"
- **SFIX** +55.41% (cap null): "Stitch Fix Reports Fiscal Q1 2027 Financial Results"
- **FISN** +51.79% ($300.4M, SEC-derived): "Deep Fission Announces Settlement Agreement with U.S. Nuclear Regulatory Commission"
- **AIIO** +46.82% (cap null): "Neurovia AI and Dubai's RTA Sign MoU for Visual Data Management Cooperation"
- **WSTNU** -43.03% ($89.5M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **AUC** +37.38% ($113.6M, SEC-derived): "ATIF Holdings Limited Announces Changes in Independent Directors and Board Committee Appointments"
- **BLIV** +37.16% ($38.9M, SEC-derived): "BeLive Holdings Reports H1 2026 Financial Results"
- **AGXI** -36.06% (cap null): "Ace Green Recycling Announces $32 Million PIPE Investment and Upcoming Fireside Chat"
- **GMEC** -35.28% (cap null): no headline in the packet (`catalyst_found: false`)
- **GMEU** -34.93% (cap null): no headline in the packet (`catalyst_found: false`)
- **IREN** -12.16% ($4.31B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **CIFR** -10.42% ($3.02B, SEC-derived): "Clear Street Maintains Buy Rating on Cipher Digital"
- **AAL** +9.31% ($8.55B, SEC-derived): "Flamengo Player Gonzalo Plata Files Lawsuit Against American Airlines"
- **WULF** -9.31% ($4.64B, SEC-derived): "Kentucky Regulators Suspend TeraWulf Subsidiary's Power Expansion Agreement"
- **AVGO** +8.63% ($1.67T, SEC-derived): "Broadcom-Backed Venture Plans Glass Substrate Pilot Line in Singapore"
- **RIG** -6.89% ($4.98B, SEC-derived): "REALM Acquires Enclave Place, Transocean's U.S. Headquarters"
- **HBAN** -6.79% ($25.43B, SEC-derived): "Huntington Bancshares Issues Statement Regarding Cybersecurity Incident"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Only two up-gappers clear the $1B cap bar: AAL and AVGO. Both have RVOL well over 1.5 (AAL 35.29, AVGO 58.27) but both sit under their prior-day highs: AAL 12.91 vs 13.06, AVGO 350.51 vs 353.16. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

Two up-gappers clear gap, price and cap. Both fail on the prior-day high and the 200-day:

- **AVGO** +8.63% ($1.67T): 350.51 vs prior-day high 353.16 and 200-day 367.04. The cleanest catalyst on the list: "Broadcom Reports October-Quarter Financial Results and Raises AI Revenue Guidance," "Broadcom Reports Fiscal Fourth-Quarter 2026 Financial Results and Announces $20 Billion Buyback Authorization," and "Broadcom Reports Fiscal Q4 2026 Financial Results and Increases Dividend." It's the closest near-miss: $2.65 under the prior-day high, about $16.50 under the 200-day. If it opens over both, the scanner would have to re-run to say so. Watch only.
- **AAL** +9.31% ($8.55B): 12.91 vs prior-day high 13.06 and 200-day 13.33. The only on-point catalyst is "US Airline Shares Rise as Crude Oil Prices Decline." That's a sector move, not company news. Two of the five headlines are about Anglo American, a different company. The packet has no WTI number to confirm the oil drop.

## Market Trends of the Day

A tech-led bounce with weak breadth underneath. Friday's proxies: QQQ +1.26%, SPY +0.27%, DIA -0.32%, IWM -0.37%. Only the Nasdaq proxy really moved, and AVGO's +8.63% on earnings and raised AI guidance is the obvious piece of that.

AI hosting didn't join the bounce. IREN -12.16%, CIFR -10.42%, WULF -9.31%, all on huge RVOL (29.48, 22.15, 21.39) and all way under their 200-days. Their headline sets are full of friction: "Kentucky Regulators Suspend TeraWulf Subsidiary's Power Expansion Agreement," "Lansing Town Board Votes to Ban AI Data Centers Amid TeraWulf Project Proposal," "Cipher Digital Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties," and "B. Riley Adjusts TeraWulf Price Target to $22." So the market is splitting AI chip winners from AI landlords with debt.

The macro framing is still the Fed and AI credit. Morgan Stanley's Mike Wilson says "peak hawkishness is serving up a second 'fat pitch' for stocks," pointing to "falling 2-year yields." On the other side: "A rare Nasdaq-100 pattern has only flashed in four bear markets since 1990, and now even Apple is showing signs of breakdown," and Bill Ackman "is steering clear of Nvidia's stock." Credit stress showed up outside tech too: the Triple-A slice of a $430 million mall bond (Destiny USA) got wiped out.

Elsewhere: "US Airline Shares Rise as Crude Oil Prices Decline" (AAL +9.31%). HBAN -6.79% on a cybersecurity breach, and it raised its prime rate to 7.25%. Anthropic's post-IPO quiet period ended, with underwriters saying "buy."

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Thursday). These read as Friday's close, not this morning's futures:

- SPY 705.35 (prev 703.47), +0.27%
- DIA 490.16 (prev 491.71), -0.32%
- QQQ 640.19 (prev 632.21), +1.26%
- IWM 263.2 (prev 264.18), -0.37%

VIX, 10Y, 3M, WTI and DXY are all null. No read on volatility or yields from the packet.

Large-cap names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- **AVGO** 350.51: under its prior-day high of 353.16, under its 200-day of 367.04. RVOL 58.27.
- **AAL** 12.91: under 13.06, under its 200-day of 13.33. RVOL 35.29.
- **IREN** 12.06: under 14.03, way under its 200-day of 39.73. RVOL 29.48.
- **CIFR** 6.62: under 7.8, under its 200-day of 16.32. RVOL 22.15.
- **WULF** 9.25: under 10.37, under its 200-day of 17.58. RVOL 21.39.
- **RIG** 4.46: under 4.64, under its 200-day of 5.81. RVOL 16.16.
- **HBAN** 12.62: under 13.32, under its 200-day of 16.27. RVOL 69.18.

Every large cap on the list is under both its prior-day high and its 200-day. On volume: daily bars are Alpaca IEX, a subset of the tape, and the RVOL figures look like a full session against a 20-day IEX average. Don't read those multiples literally.

MarketWatch flags "a record $7.7 trillion options event" with "weakening market internals." The packet has no date for it.

## Economic Data, Rates and the Fed

**The econ calendar didn't load.** The packet says: "Live fetch failed and no cache available: 429 Client Error: Too Many Requests." So there's no list of today's or tomorrow's releases, and nothing here should be read as "no data today." Check a calendar yourself before the open.

What the headlines say about rates: Reuters has global stocks rising "ahead of central bank meetings," and Morningstar's UK brief calls it "a Crucial Week for Interest Rates." Morgan Stanley's Wilson sees "falling 2-year yields" and thinks "the top is in for hawkish Fed expectations." HBAN raised its prime rate to 7.25%. The packet carries no yields or fed funds futures, so there's no read on what's priced in.

## Coming Up

- **Tomorrow's events:** unknown. The econ calendar fetch failed. Headlines mention central bank meetings this week but don't name dates.
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Oracle is reporting per today's headlines ("Oracle to report; G20 summit to begin," Yahoo Finance, and "Oracle Earnings: What to Watch in Q2 as AI Spending Pressures Cash Flow and Stock Price," Barron's). The packet doesn't give a time. CABO has a special interest payment date set per "Cable One Sets Special Payment Date for Skipped Interest on Senior Notes," but no date is in the headline itself.

## Skips and Traps

- **The whole list, as a premise:** these are Friday's moves vs Thursday, not this morning's gaps.
- **CABO** +168.71%: up on bad news. The headline set has "Cable One Prepares for Potential Chapter 11 Filing Amid Legal and Debt Challenges," a skipped interest payment, and "CoBank Issues Statement Regarding Litigation with Cable One." Cap prints as $22.4M, and `prev_close` 1.47 doesn't match `prior_close` 4.0. This is a distressed-debt squeeze. Trap.
- **AVGO** +8.63%: real earnings catalyst, but under its prior-day high and its 200-day. Watch only.
- **AAL** +9.31%: sector oil move, not company news, under its prior-day high and its 200-day. Skip.
- **TANH** +60.47%: a pivot into "Global Live Entertainment" via a stand-up comedy tour, chairman resigned, two reverse splits, and a volatility halt. 20-day average volume of 327 shares. Trap.
- **ZSQR** +79.64%: a symbol change and a 1-for-20 reverse split, not news. Price 3.00 equals the prior-day high. Skip.
- **AUC** +37.38%: board changes, a ticker change and a 1-for-18 reverse split. $113.6M cap, 3,474-share 20-day average. Skip.
- **AIIO** +46.82%: MoUs and partnerships through a subsidiary, a volatility halt, null cap, 4,054-share 20-day average. Skip.
- **FISN** +51.79%: real news ("Deep Fission Announces Settlement Agreement with U.S. Nuclear Regulatory Commission"), but $300.4M cap, under its 200-day of 6.55, and its Q3 headline link reads "current liquidity falls short of the funding runway needed." Fails the cap bar. Skip.
- **SFIX** +55.41%: earnings ("Stitch Fix Reports Fiscal Q1 2027 Financial Results"), but cap is null and 3.45 sits under the prior-day high of 3.48. Ineligible on missing data. Skip.
- **BLIV** +37.16%: $38.9M cap, 20-day average of 25 shares. Skip.
- **LITZ, WSTNU, GMEC, GMEU**: no catalyst found. WSTNU and GMEC have 20-day averages of 5 shares. Skip.
- **AGXI** -36.06%: a $32 million PIPE after closing a SPAC deal. Down-gapper, null cap. Skip.
- **IREN, CIFR, WULF**: AI hosting down-gappers under their 200-days, with regulatory and local pushback headlines. Neither watchlist trades shorts. Skip.
- **HBAN** -6.79%: cybersecurity breach, plus "Wells Fargo Adjusts Price Target on Huntington Bancshares to $16 From $19." Skip.
- **RIG** -6.89%: down-gapper under its 200-day despite "Transocean to Join S&P MidCap 400 Index." Skip.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
