# Premarket Report: December 15, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Monday's move, not this morning's.** The packet says "Scan run 2026-12-15 07:06 EST (premarket)." But for the large caps, `price` equals `prior_close`: BMY 54.86, STLA 3.06, NFLX 59.38, and within half a cent for WULF (8.695 vs 8.7), INTC (51.825 vs 51.83) and IREN (11.535 vs 11.54). And `prev_close` matches Friday's close from yesterday's packet: WULF 9.25, IREN 12.06, SPY 705.35. So the gap column is Monday's close vs Friday's close. Reads on this morning come from headlines only.

**Data gaps.** The scan logged 94 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for RPGL, BSML, LRCU, AIOK, AGXI, USAX, USGG and PSQL. `rvol` is null for every movers-sourced name except MSAI. On most of the micro-caps, `prev_close` doesn't match `prior_close` (RPGL 20.8 vs 39.0, LRCU 14.04 vs 7.5, MSAI 2.27 vs 4.04, VOGX 11.09 vs 14.72), so their gap numbers likely span more than one day. The econ calendar did load today.

## Summary

- **The tape in one line:** Monday was a broad selloff. SPY -1.13%, QQQ -1.32%, DIA -0.99%, IWM -0.87%. Overnight, Oracle beat: "Oracle beats on earnings and revenue" (Yahoo Finance) and "Oracle announces Strong Q2 Results, beating revenue guidance by nearly $1 billion." But Nasdaq.com asks "Oracle Just Crushed Earnings. So Why Isn't the Stock Higher?"
- **The catch we're watching:** PPI at 8:30 ET (headline forecast -0.1%, core 0.2%) on top of a strategist pullback: "JPMorgan and Jefferies slash 2027 S&P 500 targets as Kevin Warsh's Fed clouds the outlook."
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Monday vs Friday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **RPGL** +98.68% (cap null): "Republic Power Group Limited Receives NASDAQ Notice Regarding Late Filing of Form 20-F"
- **MSAI** +79.30% ($9.0M, SEC-derived): "MultiSensor AI Appoints Jamie Teuscher as Vice President of Finance"
- **BSML** -55.75% (cap null): no headline in the packet (`catalyst_found: false`)
- **LRCU** -51.99% (cap null): no headline in the packet (`catalyst_found: false`)
- **BVC** +38.37% ($57.5M, SEC-derived): "BitVentures Limited Files Annual Report on Form 20-F"
- **AIOK** +38.09% (cap null): "AI OKTO Corp. Reports Financial Results for Predecessor LPG Carrier Business"
- **AGXI** -33.30% (cap null): "Ace Green Holdings Announces Board of Directors Following Nasdaq Listing"
- **VOGX** +32.64% ($218.5M, SEC-derived): "Cantor Fitzgerald Initiates Coverage on Vogenx With Overweight Rating"
- **LIVE** +31.96% ($19.5M, SEC-derived): "Live Ventures Incorporated Announces Fiscal Year 2026 Financial Results"
- **DGNX** -31.82% ($218.5M, SEC-derived): "Diginex Limited Announces 10-for-1 Share Consolidation"
- **USAX** -30.80% (cap null): no headline in the packet (`catalyst_found: false`)
- **USGG** -30.46% (cap null): no headline in the packet (`catalyst_found: false`)
- **PSQL** +29.73% (cap null): "Pasqal Expands Access to Its Neutral-Atom Quantum Computers Through qBraid's Platform"
- **BRVE** +24.45% ($3.08B, SEC-derived): "Canaccord Genuity Initiates Braveheart Bio at Buy With $35 Price Target"
- **BMY** -8.43% ($112.14B, SEC-derived): "Bristol Myers Squibb and Johnson & Johnson Phase 3 Milvexian Trial Fails Primary Endpoint"
- **STLA** -8.38% ($8.87B, SEC-derived): "Stellantis Announces North American Production Suspensions for Q1 2027"
- **WULF** -6.00% ($4.36B, SEC-derived): "TeraWulf Subsidiary Plans $5.25 Billion Senior Secured Notes Offering"
- **INTC** -5.13% ($275.45B, SEC-derived): "Intel Partners with Toray Engineering for Chip-Packaging Technology"
- **IREN** -4.35% ($4.12B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **NFLX** -4.06% ($243.83B, SEC-derived): "Netflix Announces Date for Fourth Quarter 2026 Financial Results"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Only one up-gapper clears the $1B cap bar: BRVE ($3.08B). It fails twice. `rvol` is null, and 34.26 sits under its prior-day high of 34.72. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

One near-miss:

- **BRVE** +24.45% ($3.08B): clears gap, price, cap and the 200-day (34.26 vs 23.89). Fails on the prior-day high: 34.26 vs 34.72, so 46 cents short. Catalyst: "Canaccord Genuity Initiates Braveheart Bio at Buy With $35 Price Target," with "Braveheart Bio Presents 52-Week Phase 2 Data for BHB-1893 in Obstructive Hypertrophic Cardiomyopathy" also in the set. Note the stock is already within a buck of that $35 target. If it opens over 34.72, the scanner would have to re-run to say so. Watch only.

## Market Trends of the Day

Risk-off, and it was broad. Monday's proxies: QQQ -1.32%, SPY -1.13%, DIA -0.99%, IWM -0.87%. Friday's tech bounce didn't hold.

The large-cap movers were all down-gappers, each on its own story. BMY -8.43% on a failed Phase 3 ("Bristol Myers Squibb and Johnson & Johnson Phase 3 Milvexian Trial Fails Primary Endpoint"). STLA -8.38% on "North American Production Suspensions for Q1 2027" plus "Barclays Downgrades Stellantis to Underweight." INTC -5.13% with "Intel Warns of Prolonged PC Industry Downturn" in its set. NFLX -4.06% with no clear driver in the headlines.

AI hosting kept bleeding for another session. WULF -6.00%, IREN -4.35%, both far under their 200-days (17.54 and 39.58). WULF's set now adds "TeraWulf Subsidiary Plans $5.25 Billion Senior Secured Notes Offering" to the Kentucky regulatory suspension, and "TeraWulf CEO Paul Prager Addresses Market Selloff and Data Center Demand." More debt into a falling tape is the AI credit worry in one headline.

Overnight, Oracle is the swing factor. MarketWatch: "Why Oracle's earnings beat could bring good news for the AI trade." Barron's: "AI Spending Continues But is Generating Returns." But Nasdaq.com flags the stock isn't higher on the beat. On the strategist side: "JPMorgan and Jefferies slash 2027 S&P 500 targets as Kevin Warsh's Fed clouds the outlook," and "Despite the stock-market selloff, fund managers are still bullish. And that's why Bank of America is still bearish." Yahoo pushes back: "The stock market is pricing in an earnings collapse that may never come."

Quantum caught a bid in small caps: PSQL +29.73% with "Pasqal Shares Rally Following NSA Post-Quantum Cryptography Advisory" in its set.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Friday). These read as Monday's close, not this morning's futures:

- SPY 697.4 (prev 705.35), -1.13%
- DIA 485.3 (prev 490.16), -0.99%
- QQQ 631.77 (prev 640.19), -1.32%
- IWM 260.91 (prev 263.2), -0.87%

VIX, 10Y, 3M, WTI and DXY are all null. No read on volatility or yields from the packet.

Large-cap names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- **BRVE** 34.26: under its prior-day high of 34.72, above its 200-day of 23.89. RVOL null.
- **BMY** 54.86: under 55.84, under its 200-day of 60.49. RVOL 74.85.
- **STLA** 3.06: under 3.38, way under its 200-day of 5.82. RVOL 38.49.
- **WULF** 8.695: under 9.66, way under its 200-day of 17.54. RVOL 20.93.
- **INTC** 51.825: under 55.3, way under its 200-day of 88.35. RVOL 24.7.
- **IREN** 11.535: under 12.57, way under its 200-day of 39.58. RVOL 27.97.
- **NFLX** 59.38: under 62.19, under its 200-day of 78.39. RVOL 18.27.

BRVE is the only large cap on the list above its 200-day. On volume: daily bars are Alpaca IEX, a subset of the tape, and the RVOL figures look like a full session against a 20-day IEX average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

Straight from the packet's econ calendar (USD, high impact only). The scan ran at 7:06 ET, before these print, so there are no actuals:

**Today, December 15:**

| Time | Release | Forecast | Previous |
|---|---|---|---|
| 8:30 AM ET | Core PPI m/m | 0.2% | 0.3% |
| 8:30 AM ET | PPI m/m | -0.1% | 0.3% |

Both are expected to cool from last month. A hot print against a -0.1% headline forecast would land on a tape already selling off on Fed worries. The rates read from headlines: JPMorgan and Jefferies cut 2027 S&P targets citing "Kevin Warsh's Fed." The packet carries no yields or fed funds futures, so there's no read on what's priced in.

**Tomorrow, December 16:**

| Time | Release | Forecast | Previous |
|---|---|---|---|
| 8:30 AM ET | Core Retail Sales m/m | -0.1% | 0.6% |
| 8:30 AM ET | Retail Sales m/m | 0.0% | 0.2% |

## Coming Up

- **Tomorrow's events:** Retail Sales and Core Retail Sales at 8:30 AM ET (forecasts 0.0% and -0.1%).
- **Earnings:** `next_earnings_date` is null for all 20 gappers. NFLX has "Netflix Announces Date for Fourth Quarter 2026 Financial Results" in its set, but the date isn't in the headline. Oracle already reported Monday after the close.

## Skips and Traps

- **The whole list, as a premise:** these are Monday's moves vs Friday, not this morning's gaps.
- **BRVE** +24.45%: real catalyst, above the 200-day, but 46 cents under its prior-day high and already near Canaccord's $35 target. Watch only.
- **RPGL** +98.68%: up on bad news. The set is a Nasdaq late-filing notice and two reverse splits (1-for-16, 1-for-40). Cap null, 20-day average of 285 shares, and `prev_close` 20.8 doesn't match `prior_close` 39.0. Trap.
- **MSAI** +79.30%: $9.0M cap, headlines are VP hires and Q3 results. RVOL 2945 on a 24,695-share average. Skip.
- **BVC** +38.37%: a 20-F filing and a 1-for-10 reverse split, not news. $57.5M cap, 20-day average of 8 shares. Skip.
- **AIOK** +38.09%: a special dividend and sale of its LPG carrier business. Cap null, 689-share average. Skip.
- **VOGX** +32.64%: Cantor initiation at Overweight is real news, but $218.5M cap fails the bar and 14.71 sits under the prior-day high of 17.0 and the 200-day of 20.81. Skip.
- **LIVE** +31.96%: $19.5M cap, 77-share average. Two of the five headlines are about different companies (Live Energy Minerals, Living REIT). Skip.
- **PSQL** +29.73%: quantum names on an NSA advisory headline, but cap null and 6.24 under the prior-day high of 6.58. Skip.
- **BSML, LRCU, USAX, USGG**: no catalyst found, cap null. Skip.
- **AGXI** -33.30%: post-SPAC listing after a $32 million PIPE. Down-gapper, cap null. Skip.
- **DGNX** -31.82%: a 10-for-1 share consolidation. Down-gapper. Skip.
- **BMY** -8.43%: failed Phase 3. Down-gapper under its 200-day. Neither watchlist trades shorts. Skip.
- **STLA** -8.38%: production suspensions and a Barclays downgrade. Skip.
- **WULF, IREN**: AI hosting down-gappers under their 200-days. WULF is adding $5.25B in secured notes. Skip.
- **INTC** -5.13%, **NFLX** -4.06%: down-gappers under their 200-days. Skip.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
