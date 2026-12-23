# Premarket Report: December 23, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: for the large caps, the gaps are Tuesday's move, not this morning's.** The packet says "Scan run 2026-12-23 07:16 EST (premarket)." But `price` equals `prior_close` to the penny for all six large-cap gappers (ONDS 4.70, IREN 12.33, SNDK 86.36, IBIT 26.61, NVDA 134.91, INTC 56.87). The index proxies' `prev_close` values (SPY 731.55, QQQ 677.97), ONDS (5.155) and IREN (13.50) match the prices in Tuesday's report, which were Monday's closes. So the gap column is Tuesday's close vs Monday's close, and the "above yesterday's high" check is comparing Tuesday's close to Tuesday's high. There are no live premarket prices for these names below.

**Data gaps.** The scan logged 99 requests that failed even after retries. Yahoo was rate-limited and its news host was blocked by the network proxy, so ticker headlines come almost entirely from Alpaca news (via fiscal.ai, no timestamps). Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open`, `premarket_volume` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for BIII.U, ZECX, BUYO, KF, SVAQU, AXTU, AXTX, AXTL and AXTQ. `rvol` only exists for the six large caps, and those readings (17x to 35x) look inflated: the average volume comes from the IEX feed, which the packet notes is only a subset of the full tape.

## Summary

- **The tape in one line:** Tuesday was a tech-led selloff, QQQ -1.3%, IWM -0.75%, SPY -0.4%, DIA flat at -0.03% (ETF proxies, Tuesday vs Monday). This morning's headlines conflict: "Markets Fall on New US Chip Legislation" (Bloomberg) against "Most Asian markets advance as Trump weighs chip bill veto" (Yahoo Finance). No futures numbers in the packet.
- **The catch we're watching:** The chip-export bill. MarketWatch: "Trump warns a unanimous chip-export bill could spark a ‘large-scale trade war.’ Here’s how he could still derail it." A veto headline could move chips either way, fast. Core PCE and Final GDP also hit at 8:30 AM ET, before the open.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Tuesday vs Monday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **SIF** +47.16% ($199.4M, SEC-derived): "SIFCO Industries, Inc. Agrees to Acquisition by Arcline Investment Management"
- **DFSC** +41.84% ($4.5M, SEC-derived): "DEFSEC Technologies Inc. Reports Fiscal 2026 Financial Results"
- **BIII.U** -40.06% (cap null): "Black Spade Acquisition III Co and Astrum Amend Merger Agreement"
- **NCI** +36.96% ($100.6M, SEC-derived): "NTG Clarity Reports Q3 2026 Financial and Operating Results" (wrong company, see Skips and Traps)
- **ZECX** +36.42% (cap null): no headline in the packet (`catalyst_found: false`)
- **BUYO** -34.2% (cap null): no headline in the packet (`catalyst_found: false`)
- **KF** -31.93% (cap null): no headline in the packet (`catalyst_found: false`)
- **SVAQU** -30.87% (cap null): no headline in the packet (`catalyst_found: false`)
- **AXTU** -30.7% (cap null): no headline in the packet (`catalyst_found: false`)
- **AXTX** -30.51% (cap null): no headline in the packet (`catalyst_found: false`)
- **AXTL** -30.37% (cap null): no headline in the packet (`catalyst_found: false`)
- **AXTQ** +30.14% (cap null): no headline in the packet (`catalyst_found: false`)
- **AOMC** +29.6% ($20.7M, SEC-derived): "American Ocean Minerals Corporation and Odyssey Marine Exploration Complete Merger"
- **RETO** -28.83% ($205.7M, SEC-derived): "ReTo Eco-Solutions, Inc. Announces Share Consolidation"
- **ONDS** -8.83% ($2.68B, SEC-derived): "Ondas Subsidiary Dzyne Technologies Awarded $500 Million U.S. Army Contract"
- **IREN** -8.67% ($4.41B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **SNDK** -5.97% ($12.29B, SEC-derived): "Sandisk Corporation Shares Decline Following New U.S. Export Restrictions"
- **IBIT** +5.39% ($38.16B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **NVDA** -4.62% ($3.24T, SEC-derived): "SpaceX to Acquire $250 Billion in NVIDIA Chips in 2027"
- **INTC** -4.02% ($302.26B, SEC-derived): "Intel Secures $20 Billion in AI Chip Purchase Commitments from Chinese Tech Giants"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

One near-miss:

- **IBIT** 26.61 vs a 26.62 prior-day high (gap +5.39%, rvol 16.87). It clears gap, price, cap and RVOL, and misses by a penny. Price here is Tuesday's close and the prior-day high is Tuesday's high, so on stale prices this check can't really pass. It also has `catalyst_found: false`, so it would have been a skip even with the break.

The other five large caps are all down, so a long setup never starts. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

No real near-misses either. Nothing gapping up 8% or more has a known market cap anywhere near $800M. The largest is SIF at $199.4M, and it's a buyout target sitting just under its prior high (31.89 vs 31.95).

## Market Trends of the Day

Chips are still the story. Tuesday's damage shows up right in the gapper list: SNDK -5.97%, NVDA -4.62%, INTC -4.02%. SNDK's lead headline ties it straight to export restrictions. The next swing factor is the White House, with Trump warning about a trade war and weighing a veto.

It wasn't a full market washout. DIA barely moved while QQQ lost 1.3%. MarketWatch makes the same point: "The S&P 500 winning streak was snapped. Here’s why 309 stocks tell a different story."

AI infrastructure took it too. IREN fell another 8.67% after Monday's drop. The backdrop there is power: "Largest U.S. grid operator misses power target again as AI demand outpaces new supply 2-to-1," with PJM's capacity auction for 2029 to 2030 coming in 16.3 gigawatts below target.

Bitcoin went the other way, with IBIT up 5.39%. The packet has no headline explaining it.

Elsewhere: Reuters, citing the FT, has "US-Iran war triggers profound shift in energy markets, IEA chief tells FT," but WTI is null so there's no oil price to pair with it. CNBC has a cautious one: "Walk, don't run into stock markets right now: Strategist."

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Monday). These read as Tuesday's close, not this morning's futures:

- SPY 728.62 (prev 731.55), -0.4%
- DIA 497.15 (prev 497.3), -0.03%
- QQQ 669.15 (prev 677.97), -1.3%
- IWM 265.59 (prev 267.59), -0.75%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth figures beyond that MarketWatch headline. No intraday levels for any gapper.

All six large-cap gappers are under their 200-day: NVDA 134.91 vs 198.51, INTC 56.87 vs 88.70, IBIT 26.61 vs 39.87, ONDS 4.70 vs 7.93, IREN 12.33 vs 38.77, SNDK 86.36 vs 1228.70. Don't trust that SNDK average. It's so far from the price that the daily history looks broken or unadjusted.

## Economic Data, Rates and the Fed

Two high-impact USD releases today, both before the open. Neither was out when the scan ran:

- 8:30 AM ET: Core PCE Price Index m/m, forecast 0.2%, previous 0.3%
- 8:30 AM ET: Final GDP q/q, forecast 4.3%, previous 4.3%

Core PCE is the one to watch. The forecast has it cooling a tenth, so a repeat of 0.3% would be a hotter print than expected. GDP is forecast unchanged.

Rates data (10Y, 3M) is null and there's no Fed policy news in the packet, so there's no rates read today.

## Coming Up

- **Tomorrow's events (Thursday, 2026-12-24):** Nothing listed on the packet's calendar (USD, high impact only).
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Nothing to list.

## Skips and Traps

**No catalyst, skip:** ZECX, BUYO, KF, SVAQU, AXTU, AXTX, AXTL, AXTQ and IBIT all have `catalyst_found: false`.

**Wrong-company catalyst, treat as no catalyst:**

- **NCI** +36.96%: the packet flags a catalyst, but the ticker is Neo-Concept International Group Holdings and all five headlines are about NTG Clarity. Nothing here explains the move. 151-share average volume.

**Up on bad news, trap:**

- **DFSC** +41.84%: the set has a "9-to-1 Share Consolidation" and a Nasdaq bid price deficiency notice, though it has since regained compliance. The results headline doesn't say if the numbers were good. $4.5M cap, 365-share average volume.

**Other skips:**

- **SIF** +47.16%: a real catalyst, but it's a buyout. Price is 31.89 vs a 31.84 prior close, so the pop already happened. No deal price in the packet, so there's no way to size what's left. 3,329-share average volume.
- **AOMC** +29.6%: merger completion is real news, but it's a $20.7M cap with a 1,364-share average, and it's under its prior close (8.80 vs 8.93).
- **ONDS** -8.83%: gave back most of Monday's gain. The Army contract headline is still on top, and the share sale filing is still in the set.
- **IREN** -8.67%: down-gapper, leading with the same Blue Owl financing headline for a third report running. Good headlines aren't helping the price.
- **SNDK** -5.97%: export restrictions plus "Wells Fargo Lowers SanDisk Price Target."
- **NVDA** -4.62%: the SpaceX headline is huge, and the stock fell anyway. The set also has "S&P Global Ratings Downgrades NVIDIA to 'AA-' with Negative Outlook" and a chip smuggling story.
- **INTC** -4.02%: the lead headline is $20 billion in commitments from Chinese tech giants. That's an awkward customer list with an export bill on the table.
- **RETO** -28.83%: share consolidation, a $10 million registered direct offering, and multiple trading halts.
- **BIII.U** -40.06%: SPAC units with a 28-share average volume. Price is 11.70 vs an 11.86 prior close, so the gap is coming off an odd 19.52 print.
- **SVAQU** -30.87%: same kind of problem on top of no catalyst. It's giving back Tuesday's odd 23.97 print, on a 5-share average.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
