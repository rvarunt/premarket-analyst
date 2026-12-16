# Premarket Report: December 16, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Tuesday's move, not this morning's.** The packet says "Scan run 2026-12-16 07:16 EST (premarket)." But for the large caps, `price` equals `prior_close`: ORCL 108.38, PFE 26.59, SNDK 82.23, and within a cent for KORU (5.655 vs 5.66) and ABSI (6.855 vs 6.85). The index proxies' `prev_close` (SPY 697.4, QQQ 631.77) matches the `last` values from yesterday's packet. So the gap column is Tuesday's close vs Monday's close. Reads on this morning come from headlines only.

**Data gaps.** The scan logged 85 requests that failed even after retries. Yahoo was rate-limited, and Yahoo's news host and the Nasdaq RSS feed were blocked by the network proxy, so ticker headlines are from Alpaca news only (all via fiscal.ai, no timestamps). Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for FIV, MCA, HCACU, FIVG, COMT, XNDX, EQLT and KORU. `rvol` is null for 13 of 20. FIV, MCA and FIVG have no daily bars at all. On most micro-caps, `prev_close` doesn't match `prior_close` (NWGL 2.14 vs 5.18, PPCB 1.87 vs 3.62, BYND 7.85 vs 10.63, COMT 32.28 vs 20.53), so their gap numbers likely span more than one day. Two 200-day SMAs look broken: SNDK 1240.63 against an 82.23 price, and KORU 292.81 against 5.655. The econ calendar did load.

## Summary

- **The tape in one line:** Tuesday was another broad selloff, with small caps and the Dow worst. IWM -1.66%, DIA -1.60%, SPY -1.27%, QQQ -0.85%. This morning's headline from Bloomberg (via Google News) points the other way: "US Futures Rise as Tech Leads Fresh Recovery Bid: Markets Wrap." No futures numbers in the packet to confirm it.
- **The catch we're watching:** Retail Sales at 8:30 ET (headline forecast 0.0%, core -0.1%) into a tape where "The Dow and Nasdaq have erased their 2026 gains" (CNBC) and Fed hike talk is still live.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Tuesday vs Monday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **FIV** +152.21% (cap null): no headline in the packet (`catalyst_found: false`)
- **NWGL** +142.06% ($686.0M, SEC-derived): "CL Workshop Group Announces Ecozen as Operations and Management Headquarters"
- **PPCB** +95.80% ($3.8M, SEC-derived): "Propanc Biopharma Raises $2.1 Million in Convertible Note Financing"
- **MCA** +95.73% (cap null): no headline in the packet (`catalyst_found: false`)
- **YAAS** +64.56% ($9.1M, SEC-derived): "Trading Halt Announced for Youxin Technology Ltd"
- **HCACU** -43.20% (cap null): no headline in the packet (`catalyst_found: false`)
- **FIVG** -40.93% (cap null): no headline in the packet (`catalyst_found: false`)
- **COMT** -36.46% (cap null): "Collective Metals Inc. Enters Option Agreement for Lac Tio West Property and Terminates Rocas Uranium Project Option"
- **BYND** +36.18% ($200.5M, SEC-derived): "Beyond Meat Announces Executive Inducement Grants"
- **XNDX** +33.46% (cap null): no headline in the packet (`catalyst_found: false`)
- **ABSI** -33.32% ($1.18B, SEC-derived): "Absci Reports Positive Interim Phase 2a Data for ABS-201 in Pattern Hair Loss"
- **EQLT** -30.51% (cap null): no headline in the packet (`catalyst_found: false`)
- **DFSC** +29.97% ($3.7M, SEC-derived): "DEFSEC Technologies Inc. Reports Fiscal 2026 Financial Results"
- **DGNX** -29.60% ($153.8M, SEC-derived): "Diginex Limited Announces 10-for-1 Share Consolidation"
- **REED** +29.06% ($100.1M, SEC-derived): "Reed's, Inc. Welcomes NBA Superstar James Harden as Investor and Global Brand Ambassador"
- **NEN** +28.00% ($147.4M, SEC-derived): "New England Realty Associates Limited Partnership Announces Fourth-Quarter Distribution"
- **ORCL** +9.96% ($340.25B, SEC-derived): "Oracle Releases VirtualBox Security Update Amid Reported Layoffs"
- **KORU** -9.01% (cap null): no headline in the packet (`catalyst_found: false`)
- **PFE** -4.83% ($151.56B, SEC-derived): "Pfizer Exercises Second Field Option Under Novavax License Agreement"
- **SNDK** -4.58% ($11.70B, SEC-derived): "Analyst Adjusts SanDisk Price Target"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Only one up-gapper clears the $1B cap bar: ORCL ($340.25B, rvol 86.96). It fails on the prior-day high: 108.38 vs 110.22. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

One near-miss:

- **ORCL** +9.96% ($340.25B): clears gap, price and cap. Fails twice: 108.38 is under the prior-day high of 110.22 and well under the 200-day at 149.26. The set includes "Oracle Reports Fiscal Q2 2027 Financial Results" and "Nvidia Extends Favorable Financing Terms to Oracle," but also "Oracle Releases VirtualBox Security Update Amid Reported Layoffs." A bounce in a downtrend, not a swing setup. Watch only.

NWGL (+142.06%) is the other up-gapper with a catalyst flag, but $686.0M is under the $800M cap floor.

## Market Trends of the Day

Risk-off for a second straight session, and broader this time. Tuesday's proxies: IWM -1.66%, DIA -1.60%, SPY -1.27%, QQQ -0.85%. Tech held up best. CNBC: "The Dow and Nasdaq have erased their 2026 gains." MarketWatch frames the drawdown as "an 11% S&P 500 pullback" in a piece from Yardeni Research arguing there's "still time for a Santa Claus rally." The other side of that, also MarketWatch: "The 'godfather' of technical analysis expected a stock-market correction. What he sees now is worse."

The AI trade is still the fault line. ORCL bounced +9.96% on rvol 86.96 with its Q2 results headline in the set, but it's still far below its 200-day. MarketWatch: "Inside the artificial-intelligence money loop: 97% of chip-makers' revenue is tied to circular deals, new calculations show." That lands the same day as "Nvidia Extends Favorable Financing Terms to Oracle" in ORCL's own set. SNDK -4.58% with "SanDisk Shares Decline Following MiniMax's Open-Source Storage Launch."

Biotech and pharma were weak on news that read as good. ABSI -33.32% on rvol 186.25 with "Positive Interim Phase 2a Data" as its lead headline. PFE -4.83% with "Pfizer Reaffirms 2026 Guidance and Issues 2027 Financial Outlook" in its set.

This morning, the one headline with a direction is Bloomberg's "US Futures Rise as Tech Leads Fresh Recovery Bid." If that holds, it's tech leading again, same as Tuesday's relative strength.

The micro-cap list is mostly noise: reverse splits, ATM offerings, a trading halt and Nasdaq notices. More in Skips and Traps.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Monday). These read as Tuesday's close, not this morning's futures:

- SPY 688.52 (prev 697.4), -1.27%
- DIA 477.54 (prev 485.3), -1.60%
- QQQ 626.38 (prev 631.77), -0.85%
- IWM 256.59 (prev 260.91), -1.66%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth data in the packet. No intraday levels for any gapper.

What the packet does have: ORCL sits between its prior-day high (110.22) and its 200-day (149.26) at 108.38, so 110.22 is the first level that matters for it. PFE (26.59) slipped under its 200-day (27.11). ABSI (6.855) is under its 200-day (7.53). SNDK's and KORU's 200-days look like split-adjustment errors and shouldn't be used.

## Economic Data, Rates and the Fed

Today (USD, high impact only):

- **8:30 AM ET, Retail Sales m/m:** forecast 0.0%, previous 0.2%
- **8:30 AM ET, Core Retail Sales m/m:** forecast -0.1%, previous 0.6%

The packet has forecasts and priors only, no actuals. A flat-to-negative consensus after a 0.6% core print last time means the market is braced for a soft consumer read.

On the Fed, from MarketWatch: "Did New York Fed President John Williams just tip the central bank's hand? Goldman Sachs thinks so." The summary says Goldman "stood nearly alone" calling for just one more hike next year, while the Fed's own members "projected two or possibly three more increases." Yardeni's piece calls worries about "a hawkish Federal Reserve" overstated. Rates data (10Y, 3M) is null, so there's no read on yields.

## Coming Up

- **Tomorrow's events:** No high-impact USD releases on the calendar for 2026-12-17.
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Market news has Barron's: "Expectations are Low for Lennar's Earnings Report. Are They Low Enough?" No date or timing in the packet.

## Skips and Traps

**No catalyst, skip:** FIV, MCA, HCACU, FIVG, XNDX, EQLT and KORU all have `catalyst_found: false`. FIV, MCA and FIVG also have no daily bars and no market cap.

**Up on bad news, trap:**

- **NWGL** +142.06%: the set includes "CL Workshop Group Limited Engages Chaince Securities as Exclusive Sales Agent for $200 Million ATM Offering" and "Announces ADS Ratio Change." A $200M ATM against a $686.0M cap is a dilution machine. Rvol 7537.67 on a 7,056-share 20-day average says this is a squeeze, not a story.
- **PPCB** +95.80%: "Raises $2.1 Million in Convertible Note Financing," "Receives Nasdaq Delisting Notice," "Announces 1-for-10 Reverse Stock Split." $3.8M cap. Every headline is a warning.
- **YAAS** +64.56%: lead headline is "Trading Halt Announced for Youxin Technology Ltd," plus a 1-for-6 share consolidation. $9.1M cap.
- **BYND** +36.18%: "Barclays Lowers Beyond Meat Price Target to $5" with the stock at 10.69, plus "Senior Vice President of Sales Drew Lufkin to Resign." $200.5M cap.
- **DFSC** +29.97%: "Receives Nasdaq Minimum Bid Price Deficiency Notice" and "Announces 9-to-1 Share Consolidation" alongside a compliance-regained headline. $3.7M cap, 211-share 20-day average volume.
- **REED** +29.06%: the James Harden headline is real, but so are "Files Prospectus for Resale of Up to 17.42 Million Shares" and "Files Form S-3 Registration Statement." Supply is coming.

**Other skips:**

- **NEN** +28.00%: the only headline is a quarterly distribution. 74-share 20-day average volume. Untradeable.
- **ORCL**: under prior-day high and 200-day. See the swing near-miss above.
- **ABSI** -33.32%: down hard on positive data. Don't catch the knife without levels.
- **DGNX**, **COMT**: down-gappers on a share consolidation and a property option swap. Micro-cap, no edge.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
