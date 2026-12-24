# Premarket Report: December 24, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Short day.** MarketWatch: "The U.S. stock market will close early at 1 p.m. ET on Thursday, and stay closed Friday for Christmas Day." The day-trading plan's normal clock (entries until 3:30pm, flat by 3:51pm) doesn't work today. Anything opened has to be closed before 1:00pm ET, or it's held over a three-day break.

**The gaps on the active names are Wednesday's move, not this morning's.** The packet says "Scan run 2026-12-24 07:07 EST (premarket)." But `price` equals `prior_close` to the penny for all 10 names that came from the most-actives list (ANT, ANTD, ANDD, NUAI, NVDL, NVD, UUUU, WULF, NVDA, BMNR). The ETF proxies' `prev_close` values (SPY 728.62, QQQ 669.15) match the levels in yesterday's report, which were Tuesday's closes. So the gap column is Wednesday's close vs Tuesday's close, and the "above yesterday's high" check compares Wednesday's close to Wednesday's high. There are no live premarket prices for these names below.

**Data gaps.** The scan logged 86 requests that failed even after retries. Yahoo was rate-limited and its news host was blocked by the network proxy, so ticker headlines come from Alpaca news (labelled fiscal.ai, no dates in the packet, so some may be old). Intraday data is `unavailable` for all 20 gappers: VWAP, HOD, LOD and premarket high are all null. `today_open`, `premarket_volume` and `next_earnings_date` are null for all 20 too. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for 12 names: TMKR, SNOU, MNGB, TXXH, APHU, DPU, STK, ANTD, ANDD, ANT, NVDL and NVD. `rvol` only exists for the 10 most-actives names, and the readings (11x to 308x) look inflated: the average volume appears to come from the IEX feed, which is only a subset of the full tape.

## Summary

- **The tape in one line:** Wednesday was a tech-led bounce: QQQ +1.2%, SPY +0.8%, DIA +0.61%, IWM +0.46% (ETF proxies, Wednesday vs Tuesday). No futures numbers in the packet, so there's no read on this morning.
- **The catch we're watching:** The calendar. It's a half day into a long weekend, with no high-impact US data. MarketWatch also flags the seasonal angle: "The Santa Claus rally starts today. Can it snap a historic S&P 500 holiday losing streak?"
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Wednesday vs Tuesday for the most-actives names (see above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **TMKR** +137.69% (cap null): no headline in the packet (`catalyst_found: false`)
- **SNOU** -47.58% (cap null): no headline in the packet (`catalyst_found: false`)
- **MNGB** -40.14% (cap null): no headline in the packet (`catalyst_found: false`)
- **CLRO** +37.03% ($14.6M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **TXXH** -31.68% (cap null): no headline in the packet (`catalyst_found: false`)
- **ATYR** +26.57% ($12.9M, SEC-derived): "aTyr Pharma Announces Plans to Submit IND Application for Phase 1 Study of ATYR2810 in Osteosarcoma"
- **APHU** -24.91% (cap null): no headline in the packet (`catalyst_found: false`)
- **DPU** -24.78% (cap null): "Nexpu Subsidiary Enters into AI Software Development Agreement"
- **NCT** +24.12% ($236.1M, SEC-derived): "Intercont (Cayman) Limited Announces 8-for-1 Reverse Share Split"
- **STK** -23.83% (cap null): "Silverstock Metals Inc. Announces Upcoming Meeting Date"
- **ANTD** -21.87% (cap null): no headline in the packet (`catalyst_found: false`)
- **ANDD** -20.69% (cap null): no headline in the packet (`catalyst_found: false`)
- **NUAI** +11.94% ($804.1M, SEC-derived): "New Era Energy & Digital, Inc. Executes 15-Year Powered Land Lease for TCDC Campus"
- **ANT** +11.13% (cap null): "Anthropic Pressured by SEC to Adopt "Super Intelligence" Terminology in IPO Filing"
- **NVDL** +8.95% (cap null): no headline in the packet (`catalyst_found: false`)
- **NVD** -8.51% (cap null): no headline in the packet (`catalyst_found: false`)
- **UUUU** +7.06% ($1.73B, SEC-derived): "Energy Fuels Secures Additional Australian Monazite Supply"
- **WULF** +5.39% ($5.25B, SEC-derived): "UBS Analyst Adjusts TeraWulf Price Target"
- **NVDA** +4.32% ($3.38T, SEC-derived): "NVIDIA Chips Involved in Singapore Criminal Proceeds Case"
- **BMNR** +4.0% ($8.30B, SEC-derived): "Bitmine Immersion Technologies Announces Ex-Dividend Date for Series A Cumulative Preferred Stock"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Four near-misses. Each clears gap, price, cap and RVOL as reported, and misses only on yesterday's high:

- **WULF** 10.47 vs a 10.51 high (4 cents short)
- **BMNR** 13.25 vs a 13.31 high (6 cents short)
- **NVDA** 140.74 vs a 141.13 high (39 cents short)
- **UUUU** 6.52 vs a 7.00 high (48 cents short, well off the high)

These are Wednesday's closes against Wednesday's highs, so the check can't really pass on stale prices. A live quote above those highs would change the answer on that one rule. There's still no premarket high, HOD or VWAP in the packet to build a plan from, and only half a session to work it.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

Two near-misses:

- **NUAI** 5.72, +11.94%: above its 200-day (4.76), with a 15-year powered land lease headline, but well under Wednesday's 6.44 high. The $804.1M cap only just clears the $800M floor. Under $2B, it would be an automatic 🔴 even if it qualified.
- **ANT** 152.91, +11.13%: above its 200-day (117.05) and 13 cents under Wednesday's 153.04 high. Market cap is null, so the flag can't come back true either way. The two lead headlines are also bad news (see Skips and Traps).

## Market Trends of the Day

Chips and AI bounced. NVDA gained 4.32% and QQQ led the index proxies at +1.2%. The NVDA headlines don't explain it cleanly: the set runs from a Singapore criminal proceeds case to "SpaceX to Acquire $250 Billion in NVIDIA Chips in 2027." The packet has nothing new on the chip-export bill that drove yesterday's report.

AI power and data center names joined in, with NUAI up 11.94% and WULF up 5.39%. ANT was the biggest large-volume mover at +11.13%.

BMNR rose 4.0%, with its headlines all about its ETH holdings, its preferred stock and an institutional alliance. No crypto prices in the packet to pair with it. UUUU's 7.06% gain comes with a run of rare earth headlines, including "German Government Considers Equity Investment in Energy Fuels Inc."

The wider news feed is holiday-thin. The market-relevant pieces are MarketWatch on the Santa Claus rally, on gold and silver ("This bullish set-up for gold and silver has only occurred twice in 27 years. Here’s what could trigger it."), and on tobacco: "Davidoff maker warms to fifth offer from Marlboro owner and partner. Here’s what changed their minds."

## Technical Signals for Today

ETF proxy levels vs each one's `prev_close` (Tuesday). These read as Wednesday's close, not this morning's futures:

- SPY 734.48 (prev 728.62), +0.8%
- DIA 500.17 (prev 497.15), +0.61%
- QQQ 677.21 (prev 669.15), +1.2%
- IWM 266.80 (prev 265.59), +0.46%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth figures. No intraday levels for any gapper.

The bounce is happening below the long-term trend for the day-trade near-misses. All four are under their 200-day: NVDA 140.74 vs 198.29, WULF 10.47 vs 17.38, BMNR 13.25 vs 19.45, UUUU 6.52 vs 13.38. NUAI and ANT are above theirs.

Don't trust the 200-day averages on NVDL (52.54 vs an 11.56 price), DPU (2.28 vs 27.01), ATYR (1.41 vs 5.05) or NCT (2.99 vs 8.85). They're so far from price that the daily history may not be split-adjusted.

## Economic Data, Rates and the Fed

Nothing listed for today, Thursday, 2026-12-24 (USD, high impact only).

Core PCE and Final GDP were due yesterday at 8:30 AM ET. The actual numbers aren't in this packet, so there's no read on how they landed. Rates data (10Y, 3M) is null and there's no Fed policy news beyond a MarketWatch opinion that the Fed "will lean dovish sooner than markets think."

## Coming Up

- **Tomorrow's events (Friday, 2026-12-25):** US stock market closed for Christmas. Nothing on the packet's calendar.
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Nothing to list.

## Skips and Traps

**No catalyst, skip:** TMKR, SNOU, MNGB, CLRO, TXXH, APHU, ANTD, ANDD, NVDL and NVD all have `catalyst_found: false`.

- NVDL (+8.95%) and NVD (-8.51%) moved about twice as much as NVDA, up and down. ANTD and ANDD did roughly the same in reverse against ANT. They look like leveraged or inverse products on those two stocks. That's my read of the numbers, the packet doesn't label them.
- TMKR's +137.69% has no daily history behind it at all, so there's nothing to check it against. Same for MNGB.
- SNOU, TXXH and APHU average 276, 138 and 5 shares a day in the scan's data. Those gaps are probably stray prints, not moves.

**Up on bad news, trap:**

- **ANT** +11.13%: the top two headlines are SEC pressure over its IPO filing and "Investigation into Anthropic PBC Regarding Automated Safety Monitoring Disclosures." The other three are product and company news. Nothing in the set explains an 11% gain. Disclosure: this report is written by Claude, which Anthropic makes, so weigh my read on this one accordingly.
- **NCT** +24.12%: two reverse splits (8-for-1 and 25-for-1), a "$200 Million Mixed Shelf Registration" and a $6.32 million public offering. That's a dilution story. 1,471-share average volume.

**Other skips:**

- **WULF** +5.39%: closest to the day-trading bar, but the headlines don't support it. Three are price target changes, and the one with numbers is a cut: "Oppenheimer Adjusts Price Target on TeraWulf to $20 From $25." Another is a zoning fight.
- **NVDA** +4.32%: mixed headlines, and the lead one is negative. Under yesterday's high.
- **BMNR** +4.0%: routine holdings updates and a preferred dividend date. Thin reason for a move.
- **UUUU** +7.06%: the best headline set of the four day-trade near-misses, but it closed 48 cents off its high.
- **ATYR** +26.57%: plans to file for a Phase 1 trial, not a result. $12.9M cap, 1,204-share average volume, and price is just under its prior close (5.05 vs 5.10).
- **DPU** -24.78%: price is 27.01 vs a 45.83 prior close, while the gap is measured from 35.91. The two baselines don't agree, so don't lean on the gap figure.
- **STK** -23.83%: price is 39.09 vs a 39.15 prior close, so the gap is coming off a 51.32 print that doesn't match. The packet has no company name for this ticker, so I can't confirm the Silverstock Metals headlines belong to it.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
