# Premarket Report: December 22, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: for the large caps, the gaps are Monday's move, not this morning's.** The packet says "Scan run 2026-12-22 07:07 EST (premarket)." But `price` sits on or within two cents of `prior_close` for all five large-cap gappers: VKTX 28.03 vs 28.05, ONDS 5.155 vs 5.16, STLA 3.10, F 12.49, IREN 13.50. The index proxies' `prev_close` values (SPY 727.31, QQQ 677.8) and IREN's (14.185) match the `last` and `price` values in Monday's report, which were Friday's closes. So the gap column is Monday's close vs Friday's close, and the "above yesterday's high" check is comparing Monday's close to Monday's high. That matters more than usual today, because the headlines say chips are selling off this morning and none of that is in the prices below.

**Data gaps.** The scan logged 86 requests that failed even after retries. Yahoo was rate-limited and its news host was blocked by the network proxy, so ticker headlines come from Alpaca news only (all via fiscal.ai, no timestamps). Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open`, `premarket_volume` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for SVAQU, DPU, LNOK, SVAQ, ASTG, ASTT, GSHR, RPGL and NBCM. `rvol` only exists for ONDS, STLA, F and IREN, and those readings (24x to 42x) look inflated: the average volume comes from the IEX feed, which the packet notes is only a subset of the full tape.

## Summary

- **The tape in one line:** Monday was a quiet green day, SPY +0.58%, DIA +0.39%, IWM +0.31%, QQQ flat at +0.03% (ETF proxies, Monday vs Friday). This morning's headlines have turned: "Selloff in Chip Stocks Puts Year-End Rally on Hold: Markets Wrap" (Bloomberg). No futures numbers in the packet.
- **The catch we're watching:** Chip export restrictions. MarketWatch: "Nvidia and ASML’s stocks fall after Congress passes the Match Act. Why Beijing may hold its fire." If Beijing retaliates, or the selling spreads past chips, Monday's levels don't mean much.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Monday vs Friday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **CSBR** +94.07% ($186.9M, SEC-derived): "Champions Oncology Announces Corellia AI's Exclusive Licensing Agreement with Ipsen"
- **DGNX** +67.19% ($277.6M, SEC-derived): "Diginex Publishes Independent Evaluation of Primark's Amader Kotha Helpline"
- **SVAQU** +63.73% (cap null): no headline in the packet (`catalyst_found: false`)
- **DPU** +52.69% (cap null): "Nexpu Subsidiary Enters into AI Software Development Agreement"
- **EUDA** +46.68% ($10.8M, SEC-derived): "EUDA Health Subsidiary Melana International Wins Golden Bull Award 2026 Singapore"
- **LNOK** -41.67% (cap null): no headline in the packet (`catalyst_found: false`)
- **SVAQ** -35.17% (cap null): "EigenQ Announces Martin Zinny to Continue as CFO Following Business Combination with Silicon Valley Acquisition Corp."
- **CURX** +34.82% ($8.1M, SEC-derived): "Curanex Pharmaceuticals Reports Third Quarter 2026 Financial Results"
- **JOB** +33.82% ($799.9M, SEC-derived): "GEE Group Reports Fiscal Q3 Results and Engagement of Strategic Advisor"
- **ASTG** +33.64% (cap null): no headline in the packet (`catalyst_found: false`)
- **ASTT** +33.52% (cap null): no headline in the packet (`catalyst_found: false`)
- **VKTX** -27.72% ($3.57B, SEC-derived): "Viking Therapeutics Shares Decline Following AbbVie Licensing Deal"
- **GSHR** -27.20% (cap null): "Gesher Acquisition Corp. II Secures $800,000 in Working Capital Financing"
- **YAAS** -27.05% ($7.7M, SEC-derived): "Trading Halt Announced for Youxin Technology Ltd"
- **RPGL** -26.85% (cap null): "Republic Power Group Limited Receives NASDAQ Notice Regarding Late Filing of Form 20-F"
- **NBCM** -26.21% (cap null): no headline in the packet (`catalyst_found: false`)
- **ONDS** +9.68% ($2.94B, SEC-derived): "Ondas Subsidiary Dzyne Technologies Awarded $500 Million U.S. Army Contract"
- **STLA** +7.64% ($8.98B, SEC-derived): "Stellantis Plans US Vehicle Price Increases for 2027"
- **F** +5.31% ($46.55B, SEC-derived): "Families of Deceased Students File Wrongful Death Lawsuits Against Ford Motor Company"
- **IREN** -4.83% ($4.82B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Three up-gappers clear gap, price, cap and RVOL, and all three fail on the prior-day high. Price here is Monday's close and the prior-day high is Monday's high, so this check can't really pass on stale prices.

- **STLA** 3.10 vs 3.10 (rvol 26.39). A dead tie. The rule needs a break above, not a touch. It would have been pulled as a trap anyway, see below.
- **F** 12.49 vs 12.55 (rvol 26.59). Six cents short.
- **ONDS** 5.155 vs 5.39 (rvol 42.31)

With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

Near-misses:

- **ONDS** +9.68% ($2.94B): the only up-gapper that clears gap, price and cap. Fails twice on levels: under the prior high (5.155 vs 5.39) and well under the 200-day (7.95). The catalyst is the best in the packet: "Ondas Subsidiary Dzyne Technologies Awarded $500 Million U.S. Army Contract." The set also has "Ondas Inc. Files SEC Report Regarding Share Sale and Registration," so there's dilution risk next to the good news.
- **JOB** +33.82% ($799.9M): lands a hair under the $800M cap floor and under the prior high (7.28 vs 7.43). Don't read it as close. The set includes a reverse split and average volume is 166 shares, so that cap figure looks suspect.

## Market Trends of the Day

Chips are the story this morning. MarketWatch says "Semiconductor stocks are slumping Tuesday in premarket trade in the wake of the House following the Senate in passing export-restriction laws, though analysts say China may wait before retaliating." Bloomberg's wrap says the selloff "Puts Year-End Rally on Hold." An earlier AFP headline, "Stock markets rise on AI recovery," is from overnight and already looks out of date.

Monday's tape hinted at tech losing steam. QQQ was flat at +0.03% while SPY, DIA and IWM all closed higher.

The backdrop is mixed. MarketWatch on Citi: "Why Citi says stocks have room to breathe right now, yet are missing a crucial spark," with earnings revisions slowing markedly in the last quarter. WSJ: "Credit Markets Lack of Enthusiasm Worries Stock Investors." The bull case comes from Tom Lee: "Why history suggests the S&P 500 can reach 8,500 by May, according to Tom Lee."

Inside the gapper list, the two automakers moved up together Monday, STLA +7.64% and F +5.31%. Neither headline set gives a clean reason. IREN gave back 4.83% after Friday's gain. VKTX lost 27.72% after an AbbVie licensing deal. The rest is microcaps, SPACs and reverse-split names. That's noise, not a theme.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Friday). These read as Monday's close, not this morning's futures:

- SPY 731.55 (prev 727.31), +0.58%
- DIA 497.3 (prev 495.35), +0.39%
- QQQ 677.97 (prev 677.8), +0.03%
- IWM 267.59 (prev 266.77), +0.31%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth data in the packet. No intraday levels for any gapper.

All five large-cap gappers are under their 200-day: F 12.49 vs 13.03, VKTX 28.03 vs 32.42, ONDS 5.155 vs 7.95, STLA 3.10 vs 5.71, IREN 13.50 vs 38.90. F is the closest to getting it back.

## Economic Data, Rates and the Fed

Nothing listed for today, 2026-12-22, on the packet's calendar (USD, high impact only). The feed loaded fine this run.

Tomorrow is the one that counts. Core PCE and Final GDP both land at 8:30 AM ET, details below. Core PCE is forecast to cool to 0.2% from 0.3%.

Rates data (10Y, 3M) is null and there are no Fed headlines in the packet, so there's no rates read today.

## Coming Up

- **Tomorrow's events (Wednesday, 2026-12-23):**
  - 8:30 AM ET: Core PCE Price Index m/m, forecast 0.2%, previous 0.3%
  - 8:30 AM ET: Final GDP q/q, forecast 4.3%, previous 4.3%
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Nothing to list.

## Skips and Traps

**No catalyst, skip:** SVAQU, LNOK, ASTG, ASTT and NBCM all have `catalyst_found: false`.

**Up on bad news, trap:**

- **STLA** +7.64%: the set has "JPMorgan Downgrades Stellantis to Underweight," "Stellantis Denies Capital Increase Rumors," "Stellantis Recalls 87,793 Vehicles in the US Over Safety Defects," and an Italian government summons. A bounce to $3.10 with a 200-day at 5.71 on that news isn't one to chase.
- **F** +5.31%: wrongful death lawsuits and "Ford Issues Recalls for Over 344,000 Mustang Vehicles." Nothing in the set explains a 5% pop.
- **CURX** +34.82%: a "1-for-20 Reverse Stock Split" and "Wolf Haldenstein Announces Investigation into Curanex Pharmaceuticals." $8.1M cap, 291-share average volume.

**Other skips:**

- **CSBR** +94.07%: the Ipsen licensing deal and Q2 results are real news, but the cap is $186.9M, average volume is 9,436 shares, and it finished far off the high (13.10 vs 17.98).
- **DGNX** +67.19%: the set has a "10-for-1 Share Consolidation" and an acquisition approval. $277.6M cap, 3,852-share average, 9.53 vs a 12.79 prior high.
- **DPU** +52.69%: the data doesn't line up. Price is 29.01, but the prior high and prior close are both 0.39. Don't trust the gap.
- **SVAQU** +63.73%: same kind of problem on top of no catalyst. Price is 23.97 vs a prior close of 10.67, on a 20-share average volume.
- **EUDA** +46.68%: awards and a "1-for-20 Reverse Stock Split." Nothing explains the move. $10.8M cap, 970-share average.
- **JOB** +33.82%: see Swing Watchlist. 166-share average volume makes it untradeable.
- **ONDS** +9.68%: a real contract, but under the prior high and the 200-day. The set also has "Aston Martin Aramco Formula One Team Terminates Sponsorship with Ondas" and the share sale filing.
- **VKTX** -27.72%: down-gapper. The set has "Viking Therapeutics Reports Renewed Takeover Interest" and an insider sale next to the AbbVie headline. No long setup here.
- **IREN** -4.83%: down-gapper, still leading with the same Blue Owl financing headline as Monday's report.
- **YAAS**, **RPGL**: down-gappers with ugly sets. YAAS has a trading halt and a 1-for-6 consolidation. RPGL has a Nasdaq late-filing notice and multiple reverse splits.
- **SVAQ**, **GSHR**: SPACs, both down. GSHR is giving back the odd $15 print from Monday's report.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
