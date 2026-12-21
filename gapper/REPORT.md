# Premarket Report: December 21, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: for the large caps, the gaps are Friday's move, not this morning's.** The packet says "Scan run 2026-12-21 07:13 EST (premarket)." But `price` equals `prior_close` (or sits within half a cent) for all nine large-cap gappers: BB 12.72, IREN 14.185 vs 14.19, NKE 31.76, CCL 31.25, MU 806.55, RIG 4.89, CSCO 130.98, SNDK 92.32, CMCSA 26.62. Their `prev_close` values (MU 862.03, IREN 13.2, RIG 4.675, CSCO 125.25, SNDK 96.56) are the prices from Friday's packet, which were Thursday's closes. The index proxies' `prev_close` (SPY 719.07, QQQ 667.54) matches the `last` values from Friday's packet too. So the gap column is Friday's close vs Thursday's close, and the "above yesterday's high" check is comparing Friday's close to Friday's high. The microcaps are messier: some show a live move vs `prior_close` (GSHR 15 vs 10.67, FXHO 7.18 vs 5.07), most don't.

**Data gaps.** The scan logged 105 requests that failed even after retries. Yahoo was rate-limited and its news host was blocked by the network proxy, so ticker headlines come from Alpaca news only (all via fiscal.ai, no timestamps). Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open`, `premarket_volume` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for NWCL, LIS, NTH and GSHR. `rvol` is null for EUDA, NWCL, LIS, CABO, GENVR, ZDGE, NTH, GSHR, FXHO and NBTX. SNDK's 200-day SMA (1233.39 against a 92.32 price) still looks broken. The econ calendar came back empty for today and tomorrow with an empty note.

## Summary

- **The tape in one line:** Friday followed through on Thursday's rip. QQQ +1.54%, SPY +1.15%, DIA +1.08%, IWM +0.71% (ETF proxies, Friday vs Thursday). This morning's headlines: "Stock markets firmer on AI recovery" (AFP) and "Asian Stocks Advance After Wall Street Tech Rally: Markets Wrap" (Bloomberg). No futures numbers in the packet.
- **The catch we're watching:** Whether the AI recovery story holds. MU gave back 6.44% Friday after its earnings, while Citadel Securities is "turning bullish" after the AI slump. No price data this morning to tell which side is winning.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Friday vs Thursday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **JUNS** +219.68% ($4.2M, SEC-derived): "Jupiter Neurosciences Completes Acquisition of Vibes Therapeutics and Announces $80 Million Private Placement"
- **EUDA** +69.26% ($7.4M, SEC-derived): "EUDA Health Subsidiary Melana International Wins Golden Bull Award 2026 Singapore"
- **NWCL** +61.36% (cap null): "newcleo Completes Assembly of PRECURSOR Reactor Prototype"
- **LIS** +55.42% (cap null): "LIS Technologies Inc. Completes Initial Public Offering"
- **CABO** +50.60% ($21.5M, SEC-derived): "Cable One Cleared to Proceed with MBI Acquisition"
- **GENVR** +49.57% ($2.08B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **ZDGE** +46.83% ($1.6M, SEC-derived): "Zedge Reports First Quarter Fiscal 2027 Financial Results"
- **NTH** +44.69% (cap null): "Nth Cycle Files SEC Form 4 Disclosures for Executive and Director Equity Grants"
- **GSHR** +40.58% (cap null): "Gesher Acquisition Corp. II Secures $800,000 in Working Capital Financing"
- **FXHO** +40.23% ($12.2M, SEC-derived): "UTime Limited Announces Change of Ticker Symbol to FXHO"
- **NBTX** -39.12% ($953.7M, SEC-derived): "Nanobiotix to Receive $21 Million Second Tranche Under Strategic Royalty Monetization Agreement"
- **BB** +8.90% ($7.43B, SEC-derived): "Société BIC Announces Share Capital Adjustment Following Share Cancellation"
- **IREN** +7.46% ($5.07B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **NKE** -6.73% ($27.17B, SEC-derived): "Nike Implements Hiring Freeze and Travel Reductions for Fiscal Second Half"
- **CCL** +6.51% ($42.02B, SEC-derived): "Carnival Corporation Increases Quarterly Dividend"
- **MU** -6.44% ($911.93B, SEC-derived): "Micron Technology Reports Record First-Quarter Fiscal 2027 Results and Announces $36 Billion Stock Repurchase Program"
- **RIG** +4.60% ($5.46B, SEC-derived): "REALM Acquires Enclave Place, Transocean's U.S. Headquarters"
- **CSCO** +4.57% ($516.38B, SEC-derived): "Greek Cybersecurity Authority Warns of Active Exploitation in Cisco Secure Firewall Systems"
- **SNDK** -4.39% ($13.14B, SEC-derived): "SanDisk Launches SANDISK Guardian Series High-Endurance Storage Solutions"
- **CMCSA** +4.27% ($54.92B, SEC-derived): "Goldman Sachs Adjusts Price Target on Comcast to $27 From $23"

BB's first headline is about Société BIC, not BlackBerry. Its actual catalyst in the set is "BlackBerry Reports Fiscal Q3 2027 Financial Results."

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Six up-gappers clear gap, price, cap and RVOL, and every one fails on the prior-day high. Same stale-price problem as Friday: price is Friday's close, and the prior-day high is Friday's high.

- **BB** 12.72 vs 13.62 (rvol 71.52)
- **IREN** 14.185 vs 14.23 (rvol 29.16)
- **CCL** 31.25 vs 31.77 (rvol 58.99)
- **RIG** 4.89 vs 4.91 (rvol 24.55)
- **CSCO** 130.98 vs 132.31 (rvol 71.99)
- **CMCSA** 26.62 vs 26.82 (rvol 37.02)

GENVR clears gap, price and cap but has no rvol and no catalyst. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

Near-misses that clear gap, price and cap:

- **BB** +8.90% ($7.43B): above the 200-day (12.72 vs 7.89) but under the prior high (13.62). Catalyst is earnings: "BlackBerry Reports Fiscal Q3 2027 Financial Results." The set also has "RBC Capital Markets Adjusts BlackBerry Price Target to $11," which is under the 12.72 price. Closest thing to a swing setup in the packet, but it fails the bar.
- **GENVR** +49.57% ($2.08B): no catalyst, 3.5 vs prior high 4.2, 2,876-share average volume. The name field says "Gen Digital Inc." at $3.50 with a $2.08B cap, which doesn't look like the parent's common stock. Don't trust that cap.

## Market Trends of the Day

Friday was a smaller follow-through after Thursday's big rally, still tech-led. QQQ +1.54%, SPY +1.15%, DIA +1.08%, IWM +0.71%. This morning's headlines point the same way: "Stock markets firmer on AI recovery" (AFP), "Asian Stocks Advance After Wall Street Tech Rally: Markets Wrap" (Bloomberg), and "Citadel Securities dodged the AI stock slump. Now a sudden shift in how companies use the service has it turning bullish." (MarketWatch).

Year-end bulls are out. Goldman: "Is Santa real? Goldman Sachs says these forces could drive a stock-market rally into the end of the year." Morgan Stanley: "The three hurdles holding back stocks are gone, says Morgan Stanley. Here’s where to put your money next." Seeking Alpha: "S&P 500 headed for a fourth straight year of double-digit earnings growth." The counterweight is Reuters: "Another record wave of borrowing could shake global markets in 2027."

Inside the gapper list the AI trade split Friday. MU -6.44% and SNDK -4.39% after Thursday's pops. IREN +7.46% on the same Blue Owl financing headline as Thursday. Consumer names went both ways on earnings: CCL +6.51% with a dividend increase and Q4 results, NKE -6.73% with a hiring freeze, travel cuts, and "Analysts Adjust Nike Price Targets Following Quarterly Results." CMCSA +4.27% on two target raises.

The microcap end of the list is mostly reverse-split names, fresh listings and SPACs. That's not a theme, it's noise.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Thursday). These read as Friday's close, not this morning's futures:

- SPY 727.31 (prev 719.07), +1.15%
- DIA 495.35 (prev 490.04), +1.08%
- QQQ 677.8 (prev 667.54), +1.54%
- IWM 266.77 (prev 264.9), +0.71%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth data in the packet. No intraday levels for any gapper.

What the packet does have: MU (806.55) is barely above its 200-day (802.33) after Friday's drop, down from 862.03. That's the level to watch on the AI trade. CSCO (130.98) is well above its 200-day (105.57). CCL (31.25) is above its 200-day (26.82). CMCSA (26.62) is just above its 200-day (25.2). BB (12.72) is above its 200-day (7.89). IREN (14.185) is still far under its 200-day (39.02). NKE (31.76) is under its 200-day (41.47). RIG (4.89) is under its 200-day (5.76). SNDK's 200-day is still broken and shouldn't be used.

## Economic Data, Rates and the Fed

The packet's econ calendar (USD, high impact only) lists no releases for today, 2026-12-21, and none for tomorrow, 2026-12-22. The `note` field is empty, so the packet doesn't say whether the feed failed. Treat that as "nothing listed," not as confirmed quiet.

Rates data (10Y, 3M) is null. The only Fed read in the packet is the Morgan Stanley piece's summary: "The bond market has worked out before the Federal Reserve that it’s probably tightened enough already."

## Coming Up

- **Tomorrow's events:** No high-impact USD releases on the calendar for 2026-12-22.
- **Earnings:** `next_earnings_date` is null for all 20 gappers. CMCSA's set has "Comcast Announces Fourth Quarter and Full Year 2026 Earnings Conference Call," but the packet doesn't give the date.

## Skips and Traps

**No catalyst, skip:** GENVR has `catalyst_found: false`.

**Up on bad news, trap:**

- **CABO** +50.60%: the set includes "Cable One Prepares for Potential Chapter 11 Filing Amid Legal and Debt Challenges," "Cable One Sets Special Payment Date for Skipped Interest on Senior Notes," and "CoBank Issues Statement Regarding Litigation with Cable One." A stock at $3.78 with a 200-day at 41.23 popping on a bankruptcy-watch name is a squeeze, not a story.
- **JUNS** +219.68%: the lead headline pairs an acquisition with an "$80 Million Private Placement" against a $4.2M market cap. That's heavy dilution. The set also has a "1-for-75 Reverse Stock Split" and a "$2.0 Million Registered Direct Offering."
- **FXHO** +40.23%: the set is a ticker change, two reverse splits ("10-for-1" and "1-for-5") and a "$1.2 Million Registered Direct Offering." 40-share 20-day average volume. Untradeable.
- **CSCO** +4.57%: the first headline is an active exploitation warning on Cisco firewalls. The dividend increase and AI consortium are also in the set, but it's under the prior high and too small a gap for swing anyway.

**Other skips:**

- **EUDA** +69.26%: awards and a "1-for-20 Reverse Stock Split." Nothing explains the move. $7.4M cap, 841-share average.
- **NWCL**, **LIS**, **NTH**: fresh listings with no market cap in the packet. LIS's set has the IPO pricing and completion. NTH's set has two headlines about Nord Precious Metals, a different company.
- **GSHR** +40.58%: a SPAC. The set has "Gesher Acquisition Corp. II Holds Near $10 as SPAC Deadline Approaches." A $15 print on a 962-share average volume isn't a real move.
- **ZDGE** +46.83%: Q1 results are the catalyst, but the $1.6M cap and 2,493-share average make it untradeable.
- **NBTX** -39.12%: down-gapper. The set has "Nanobiotix Provides Operational Update on JNJ-1900 Clinical Development Program" next to a $21M royalty tranche and an FDA Fast Track. No long setup here.
- **BB**: the best of the near-misses, see Swing Watchlist. Fails the prior high.
- **IREN**, **RIG**: the same headlines as Thursday's packet (Blue Owl's $2.4B financing; "Transocean Secures $2 Billion in New Drilling Contracts and Reduces Debt"). Both under prior highs and under 200-days.
- **CCL**: Q4 results and a dividend increase are real, but under the prior high and the gap is under 8%.
- **CMCSA**: Goldman to $27 from $23 and Morgan Stanley to $30 from $27 are real, but the set also has "Comcast Insider Executes Share Sale." Under the prior high.
- **NKE**, **MU**, **SNDK**: down-gappers. NKE on earnings and expense cuts, MU reversing after earnings with "Wells Fargo Downgrades Micron Technology to Equalweight" in the set, SNDK with target cuts from Wells Fargo and Bernstein.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
