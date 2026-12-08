# Premarket Report: December 8, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Monday's move, not this morning's.** The packet says "Scan run 2026-12-08 07:07 EST (premarket)." But for the large caps `price` equals (or sits a tick off) `prior_close`: NVDA 130.77 vs 130.77, TSLA 368.07 vs 368.07, SNDK 90.86 vs 90.86, INTC 55.62 vs 55.62, AAL 11.73 vs 11.73, BKV 11.44 vs 11.44, MOD 189.06 vs 189.07. And their `prev_close` values (NVDA 138.66, INTC 58.45, IREN 14.48, WULF 11.05) are the prices from Friday's run. So the gap column is Monday's close vs Friday's close. Same on the index proxies: SPY `prev_close` 728.16 was Friday's `last`. MarketWatch backs that up: "U.S. stocks fell again on Monday."

**Data gaps.** The scan logged 98 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news (fiscal.ai) plus RSS matches. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for AGXI, ELRY, ZECX, CIGL and NTH. `volume` and `rvol` are null for the 13 movers-sourced names. AGXI has no daily bars at all.

## Summary

- **The tape in one line:** Monday was another down day on the proxies (IWM -1.61%, QQQ -1.59%, SPY -0.97%, DIA -0.70%), and this time small caps fell as hard as tech. No futures numbers in the packet.
- **The catch we're watching:** The Fed decides tomorrow at 2:00 PM ET. The packet's calendar has the Federal Funds Rate forecast at 4.25% vs 4.00% previous. On top of that, Nvidia's filing mess: "Nvidia directors mull further delay in filing earnings report, Semafor says" (Reuters) and an NT 10-Q "Disclosing Material Weaknesses in Financial Reporting."
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Monday vs Friday for most names (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **AGXI** +513.21% (cap null): "Ace Green Recycling Announces Closing of Business Combination with Athena Technology Acquisition Corp. II"
- **FVNNU** +203.03% ($2.27B, SEC-derived): "Opinion | One school subject is the best predictor of future earnings - The Washington Post"
- **JLHL** +122.85% ($202.0M, SEC-derived): "Julong Holding Limited Announces Private Placement"
- **ELRY** +78.21% (cap null): "Elroy Air, Inc. Completes Business Combination with Inflection Point Acquisition Corp. VII"
- **GOVX** -51.14% ($2.2M, SEC-derived): "GeoVax Labs Announces Pricing of Upsized $5.92 Million Underwritten Public Offering"
- **ZECX** -49.89% (cap null): no headline in the packet (`catalyst_found: false`)
- **CIGL** -41.9% (cap null): "Concorde International Group Ltd. Announces 15-for-1 Reverse Stock Split"
- **FVN** +37.07% ($134.5M, SEC-derived): "Opinion | One school subject is the best predictor of future earnings - The Washington Post"
- **TANH** -36.07% ($193.9M, SEC-derived): "Tantech Holdings Ltd. Shares Subject to Volatility Trading Halt"
- **NTH** -35.9% (cap null): "Nth Cycle Rings NYSE Opening Bell to Celebrate Public Listing"
- **BKV** -35.77% ($1.24B, SEC-derived): "BKV Corporation Agrees to Acquire Eagle Ford Assets from SM Energy for $2 Billion"
- **TVGN** -33.44% ($411.4M, SEC-derived): "Purcell & Lefkowitz LLP Announces Shareholder Investigation of Tevogen Bio Holdings Inc."
- **MOD** +32.59% ($10.06B, SEC-derived): "Samsung Electronics in Advanced Talks to Acquire Modexus Solutions for $15 Billion"
- **SNDK** -11.35% ($12.93B, SEC-derived): "Bernstein Analyst Cuts Target Prices Across Storage Sector"
- **TSLA** -10.36% ($1.45T, SEC-derived): "Jefferies Adjusts Price Target on Tesla to $435 From $375"
- **IREN** -8.39% ($4.74B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **NVDA** -5.69% ($3.15T, SEC-derived): "NVIDIA Investor Files Complaint Against Board Over CEO Reinstatement"
- **INTC** -4.84% ($295.62B, SEC-derived): "Reply S.p.A. and Intel Announce Strategic Collaboration for AWS Cloud Solutions"
- **AAL** -4.17% ($7.76B, SEC-derived): "American Airlines Announces Network Adjustments and Route Cuts for 2027"
- **WULF** -4.07% ($5.32B, SEC-derived): "TeraWulf Partners with Fluidstack for AI Hosting and Joint Venture"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. Only two up-gappers carry a cap over $1B: FVNNU and MOD. Both have null RVOL. MOD at 189.06 is also well under its prior-day high of 208.88. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names made the swing list today. The rules engine flagged one name, **FVNNU**, as `swing_eligible: true`, and I'm pulling it. Its two "catalyst" headlines are "Opinion | One school subject is the best predictor of future earnings - The Washington Post" and "The Future of Prediction Markets - The New York Times." Neither one is about Future Vision II Acquisition Corp. They look like a keyword match on "Future," not news on the company. No real catalyst means no swing name. The numbers don't hang together either (details in Skips and Traps).

MOD is the only other cap-qualified 8%+ up-gapper, and it fails on both trend checks: 189.06 is under the prior-day high of 208.88 and under the 200-day of 209.02.

## Market Trends of the Day

Monday kept the risk-off going, and it widened out. Friday was a tech story. Monday, small caps (IWM -1.61%) fell as hard as the Nasdaq proxy (QQQ -1.59%).

AI and chips stayed heavy. NVDA -5.69%, and its problem is now governance, not just politics: "NVIDIA Files Form NT 10-Q Disclosing Material Weaknesses in Financial Reporting," "NVIDIA Investor Files Complaint Against Board Over CEO Reinstatement," and from this morning, "Nvidia directors mull further delay in filing earnings report, Semafor says" (Reuters). MarketWatch: "Nvidia is scrambling to beat an SEC filing deadline. History says late filers see their stocks struggle." INTC -4.84%, with "BNP Paribas Adjusts Price Target on Intel to $60 From $70" in its set. JPMorgan is cutting its target on "the world's hottest stock market," which MarketWatch says "has lost nearly half its value," citing "the persistent threat of an AI capex slowdown."

Memory got hit: SNDK -11.35% on "SanDisk Shares Decline Amid First Monthly Drop in NAND Flash Contract Prices in Nearly Two Years" and "Bernstein Analyst Cuts Target Prices Across Storage Sector."

AI hosting kept bleeding: IREN -8.39%, WULF -4.07%. Same deal headlines as last week (the $2.4B Blue Owl financing, the Fluidstack JV), still getting sold.

TSLA -10.36% is the odd one. Its headline set reads neutral to positive (Jefferies target up to $435 from $375, robotaxi area expansion in Austin, NHTSA closing a defect petition). Nothing in today's packet explains a 10% drop.

Crypto: no crypto ticker on the list today, but MarketWatch has "Bitcoin's doomsday clock is ticking again. Is the AI encryption scare just a blip, or something worse?"

Other threads: the EU designated AWS and Microsoft's cloud services as gatekeepers under the Digital Markets Act. MarketWatch frames Apple as a "super staple" while "the rest of Big Tech spends on AI." The Economist: "Stock markets are tuning out Trump on tariffs."

The rest of the list is micro-cap churn: de-SPACs, reverse splits, offerings. Not a sector story.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Friday). These read as Monday's close, not this morning's futures:

- SPY 721.09 (prev 728.16), -0.97%
- DIA 504.42 (prev 507.98), -0.70%
- QQQ 644.13 (prev 654.57), -1.59%
- IWM 271.45 (prev 275.88), -1.61%

That's two down days in a row on all four. Friday small caps held up. Monday they didn't. VIX, 10Y, 3M, WTI and DXY are all null, so no volatility, rate, oil or dollar read.

Cap-qualified names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- NVDA 130.77: under its prior-day high of 132.44, under its 200-day of 201.48.
- TSLA 368.07: under 371.16, under its 200-day of 380.92.
- INTC 55.62: under 56.2, under its 200-day of 88.13.
- SNDK 90.86: under 93.8. Its 200-day prints as 1257.25, which doesn't fit a $90 stock. Don't trust that number.
- IREN 13.265, WULF 10.6: under their prior-day highs (13.97, 10.72) and way under their 200-days (40.34, 17.72).
- AAL 11.73: under 12.21, under its 200-day of 13.35.
- BKV 11.44: under 15.45, under its 200-day of 25.2.
- MOD 189.06: under 208.88, a hair under its 200-day of 209.02. With a prior-day high that far above the close, it looks like MOD spiked on the Samsung headline and faded.

Every cap-qualified name is below its prior-day high, and all but SNDK (bad data) and MOD (a hair) are clearly below their 200-days.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that came through (TSLA 87.29, SNDK 73.66, AAL 28.54, NVDA 26.68, INTC 24.23, IREN 17.76, WULF 15.38) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only). **Nothing today (2026-12-08).**

**Tomorrow (2026-12-09) is Fed day:**

- 2:00 PM ET: Federal Funds Rate. Forecast 4.25%, previous 4.00%.
- 2:00 PM ET: FOMC Economic Projections (no forecast/previous in the packet).
- 2:00 PM ET: FOMC Statement.
- 2:30 PM ET: FOMC Press Conference.

The packet's forecast is a quarter-point move up from the previous rate. With 10Y and 3M both null, there's no rates read in the packet to say how much of that is priced in. Expect positioning into it today and a big swing tomorrow afternoon.

## Coming Up

- **Tomorrow's events:** FOMC rate decision, projections and statement at 2:00 PM ET, press conference at 2:30 PM ET.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. Headlines mention "Lululemon Earnings Will Cap a Difficult Year" (Barron's), no date in the packet. Nvidia's earnings report filing is in limbo per the Reuters/Semafor headline.

## Skips and Traps

- **The whole list, as a premise:** these are Monday's moves vs Friday, not this morning's gaps.
- **FVNNU** +203.03%: flagged `swing_eligible: true` by the rules engine, pulled by me. The catalyst headlines aren't about the company (a Washington Post opinion piece on school subjects and a NYT piece on prediction markets). And the numbers are broken: price 400 vs `prev_close` 132 vs `prior_close` and prior-day high of 19.9, with a 20-day average volume of 0. The $2.27B SEC-derived cap is shares outstanding times that $400 unit price. The same company's FVN shares sit at 23.7 with a $134.5M cap. Skip.
- **FVN** +37.07%: same unrelated headlines, 20-day average volume of 0, cap $134.5M. Skip.
- **MOD** +32.59%: the headline is real ("Samsung Electronics in Advanced Talks to Acquire Modexus Solutions for $15 Billion") but it's a Monday move that's already faded 20 points off the prior-day high, under the 200-day. Also note the set mixes names: one headline is "Oppenheimer Adjusts Price Target on Modine Manufacturing to $240 From $215." Talks aren't a deal. Not on either list. Watch only.
- **AGXI** +513.21%, **ELRY** +78.21%: de-SPAC closes. AGXI has no cap and no daily bars. ELRY has no cap and a 1,729-share 20-day average. Skip both.
- **JLHL** +122.85%: lead headline is "Julong Holding Limited Announces Private Placement." That's dilution, and a 7,830-share 20-day average. Up on bad news. Trap.
- **GOVX** -51.14%: "Pricing of Upsized $5.92 Million Underwritten Public Offering," $2.2M cap. Skip.
- **CIGL** -41.9%, **TANH** -36.07%: reverse splits ("15-for-1," "1-for-50" / "1-for-40") distort the gap math, and TANH has a volatility halt and a resale registration. Skip.
- **ZECX** -49.89%: no catalyst found, no cap. Skip.
- **NTH** -35.9%: fresh listing, cap null. Skip.
- **BKV** -35.77%: "Launches $475 Million Public Common Stock Offering" to fund the $2B Eagle Ford buy. Offering-driven drop. Not a long.
- **TVGN** -33.44%: "Shareholder Investigation." 351-share 20-day average. Skip.
- **NVDA**, **INTC**, **SNDK**: AI and memory names breaking down, all under their prior-day highs. NVDA's NT 10-Q and filing-delay headlines are risk you can't size. Not longs.
- **TSLA** -10.36%: big drop, no explaining headline in the packet. Not a long.
- **IREN**, **WULF**: still getting sold through good deal headlines. Not longs.
- **AAL** -4.17%: "Network Adjustments and Route Cuts for 2027." Not a long.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
