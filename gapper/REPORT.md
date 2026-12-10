# Premarket Report: December 10, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Wednesday's move, not this morning's.** The packet says "Scan run 2026-12-10 07:07 EST (premarket)." But for the names with clean data, `price` equals (or sits a tick off) `prior_close`: MU 738.79 vs 738.79, MARA 5.51 vs 5.51, IBIT 28.37 vs 28.37, WULF 11.21 vs 11.21, CIFR 7.575 vs 7.58. SPY's `prev_close` of 724.57 was Tuesday's close in yesterday's packet. So the gap column is Wednesday's close (Fed day) vs Tuesday's close. The reads on this morning come from headlines only.

**Data gaps.** The scan logged 100 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news (fiscal.ai) only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for AVXX, AGXI and MHX. `volume` and `rvol` are null for the 9 movers-sourced names. AGXI has no daily bars at all.

## Summary

- **The tape in one line:** Fed day closed flat on the big-cap proxies (SPY +0.01%, DIA +0.04%) with QQQ +0.57% and IWM +0.74% leading. Overnight: "Asian Stock Markets Rise Post-Fed as AI Gains" (WSJ) but "European shares fall after hawkish Fed as inflation test looms" (Reuters).
- **The catch we're watching:** CPI at 8:30 AM ET, the morning after a hike. Per MarketWatch, the Fed "hiked interest rates and pointed toward two more rate increases next year." Core CPI y/y is forecast at 2.9% vs 2.6% previous. A hot print on top of that guidance is the thing that flips the day.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Wednesday vs Tuesday for most names (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **XHG** +146.73% ($204.96B, SEC-derived, see Skips): "XChange TEC.INC Announces Proposed $30 Million Strategic Investment for Longevity Technology Platform"
- **AVXX** +67.47% (cap null): no headline in the packet (`catalyst_found: false`)
- **MBX** +64.07% ($3.99B, SEC-derived): "MBX Biosciences Commences $400 Million Underwritten Public Offering of Common Stock"
- **AGXI** -56.67% (cap null): "Ace Green Recycling Announces $32 Million PIPE Investment and Upcoming Fireside Chat"
- **TANH** +52.23% ($165.6M, SEC-derived): "Tantech Holdings Ltd Announces Strategic Expansion into Global Live Entertainment"
- **NUS** +42.94% ($251.2M, SEC-derived): "Nu Skin Releases 2025 Social Impact and Sustainability Reports"
- **BNAI** +37.44% ($129.8M, SEC-derived): "Brand Engagement Network Inc. Announces Third-Quarter 2026 Earnings Conference Call"
- **AVAV** +33.84% ($7.12B, SEC-derived): "AeroVironment Reports Q2 Fiscal 2027 Results and Updates Guidance"
- **MHX** +32.41% (cap null): no headline in the packet (`catalyst_found: false`)
- **MARA** +16.49% ($2.13B, SEC-derived): "Long Ridge Energy LLC Announces Third Quarter 2026 Investor Call"
- **CIFR** +15.12% ($3.46B, SEC-derived): "Cipher Digital Signs 56 MW AI Hosting Agreement with Fluidstack"
- **MU** +11.05% ($835.88B, SEC-derived): "RBC Capital Markets Analyst Highlights DRAM Upcycle Durability for Micron"
- **BMNR** +7.42% ($7.84B, SEC-derived): "Bitmine Immersion Technologies Announces Partnership with OpenZeppelin"
- **IREN** +7.31% ($5.11B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **WULF** +6.26% ($5.62B, SEC-derived): "TeraWulf Partners with Fluidstack for AI Hosting and Joint Venture"
- **IBIT** +5.62% ($40.68B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **AAL** +5.07% ($8.02B, SEC-derived): "Brazil Warns EU of Retaliation Over Anglo American Nickel Deal Review"
- **RIG** +4.35% ($5.50B, SEC-derived): "REALM Acquires Enclave Place, Transocean's U.S. Headquarters"
- **SNDK** +4.19% ($13.30B, SEC-derived): "SanDisk Director Reports Insider Share Disposal"
- **INTC** +4.02% ($305.85B, SEC-derived): "Intel Warns of Prolonged PC Industry Downturn"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

The pattern is the same across the cap-qualified up-gappers with RVOL in the packet: they closed Wednesday just under the day's high, so `price` sits a hair below `prior_day_high`. CIFR 7.575 vs 7.58. AAL 12.115 vs 12.12. INTC 57.545 vs 57.59. WULF 11.21 vs 11.23. IREN 14.305 vs 14.34. MARA 5.51 vs 5.58. MU 738.79 vs 739.75. That's strong closes, not breakouts, and those levels are Wednesday's. MBX and AVAV have null RVOL. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

The near-miss is **MBX** +64.07% ($3.99B). It clears gap, price and cap, and 80.38 is well above its 200-day of 48.06. It fails on the prior-day high: 80.38 vs 81.39. The headline set has the real catalyst, "MBX Biosciences Reports Positive Topline 12-Week Results from Ongoing Phase 1 Trial of MBX 4291," and right behind it the dilution: "MBX Biosciences Commences $400 Million Underwritten Public Offering of Common Stock." Data pop, then a raise into it. If it opens back above 81.39, it's worth a look, knowing the offering is now overhead supply. Watch, not a pick.

The other 8%+ up-gappers that clear the cap bar all fail on trend:

- **AVAV** +33.84%: 140.05 is under its prior-day high of 142.15 and under its 200-day of 161.52. Earnings catalyst ("AeroVironment Reports Q2 Fiscal 2027 Results and Updates Guidance").
- **MARA** +16.49%: 5.51 vs prior-day high 5.58, 200-day 10.42.
- **CIFR** +15.12%: 7.575 vs prior-day high 7.58, 200-day 16.41.
- **MU** +11.05%: 738.79 vs prior-day high 739.75, 200-day 789.47.
- **XHG** +146.73%: 7.92 vs prior-day high 10.17. Its cap figure is not believable (see Skips).

## Market Trends of the Day

The Fed hiked and the tape shrugged. Wednesday's proxies closed flat to green, with small caps and Nasdaq doing the work. The debate is now how many more: "One more rate hike, two or three? Wall Street economists split after Kevin Warsh's Fed press conference" (MarketWatch). There's a bear-case framing too: "Markets Trade a Fed Policy Error" (Robin J Brooks). Europe sold off on the hawkish read. Asia rallied on AI.

AI hardware is the bullish story. "Broadcom beats on earnings and issues strong guidance as AI chip sales soar 245%" (CNBC), and MarketWatch has Broadcom expecting revenue to double, with an analyst naming SpaceX as the mystery client. Nvidia got its filing out: "Nvidia warns of stock volatility and investor lawsuits as it finally files its 10-Q." On the gapper list, memory (MU +11.05%, SNDK +4.19%) bounced.

AI infrastructure has a crack in it. "A $44.6 billion AI deal with Anthropic is on the line as Nvidia-backed Nscale pauses data-center construction" (MarketWatch). That matters for the AI hosting group that just ripped on the gapper list: CIFR +15.12%, IREN +7.31%, WULF +6.26%, with fresh deals behind them (CIFR and WULF both with Fluidstack, IREN with a $2.4 billion Blue Owl financing). Crypto rode along: MARA +16.49%, BMNR +7.42%, IBIT +5.62%. All of them are still far under their 200-day SMAs. This is a bounce in a downtrend, not a trend change.

Software is the weak spot. "Is AI finally catching up to Photoshop? Adobe's weak 2027 revenue outlook sends the stock tumbling" (MarketWatch), plus "Snowflake Earnings Review: Shares Fell Despite Strong Revenue Growth, Expanding Margins" (Morningstar). Hardware up, software down is the split.

Elsewhere: "Gold has plunged a third from its record high" (MarketWatch), and "Campbell's earnings beat masks ongoing CPG industry pressures." Defense had a big earnings mover in AVAV.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Tuesday). These read as Wednesday's close, not this morning's futures:

- SPY 724.61 (prev 724.57), +0.01%
- DIA 507.58 (prev 507.39), +0.04%
- QQQ 653.61 (prev 649.9), +0.57%
- IWM 272.47 (prev 270.48), +0.74%

VIX, 10Y, 3M, WTI and DXY are all null, so the packet can't show how rates reacted to the hike or how CPI is being priced.

Cap-qualified names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- **MBX** 80.38: 1.01 under its prior-day high of 81.39, way above its 200-day of 48.06. The only gapper above its 200-day with a real cap.
- **CIFR** 7.575: half a cent under 7.58. Under its 200-day of 16.41. RVOL 24.22.
- **AAL** 12.115: half a cent under 12.12. Under its 200-day of 13.34. RVOL 29.78.
- **INTC** 57.545: under 57.59. Under its 200-day of 88.24. RVOL 24.53.
- **MU** 738.79: under 739.75. Under its 200-day of 789.47. RVOL 63.48.
- **SNDK** 93.44: under 94.4. Its 200-day prints as 1251.63 against a $93 stock. Don't trust that number.
- **AVAV** 140.05: under 142.15 and under its 200-day of 161.52.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that came through (SNDK 68.42, MU 63.48, MARA 39.8, BMNR 35.11) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only).

**Today (2026-12-10) at 8:30 AM ET, CPI:**

- Core CPI m/m: forecast 0.2%, previous 0.3%.
- Core CPI y/y: forecast 2.9%, previous 2.6%.
- CPI m/m: forecast -0.1%, previous 0.4%.
- CPI y/y: forecast 3.7%, previous 3.7%.

The setup: the Fed just hiked and signaled two more next year (MarketWatch). Core y/y is expected to jump to 2.9% from 2.6% while headline m/m is expected to go negative. If core comes in at or above forecast, it backs the hawks and the "two or three more" debate leans to three. A soft core print gives the "policy error" crowd ammunition. The packet doesn't carry yields or fed funds futures, so there's no read on what's priced in.

The print lands before the open, so the 10:00 AM day-trade window starts after the first reaction is already in.

**Tomorrow (2026-12-11):** no high-impact USD releases in the calendar.

## Coming Up

- **Tomorrow's events:** nothing high-impact on the USD calendar for 2026-12-11.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. From the headlines, Broadcom, Adobe, Snowflake, Campbell's and AeroVironment have already reported. No upcoming dates are in the packet.

## Skips and Traps

- **The whole list, as a premise:** these are Wednesday's moves vs Tuesday, not this morning's gaps.
- **MBX** +64.07%: real Phase 1 data, but the company is already selling $400 million of stock into the pop. Under its prior-day high. Not a trap on the data itself, but the offering caps the upside near term. Watch only.
- **MU** +11.05%: the headline set includes "RBC Cuts Price Target on Micron Technology to $1,000 From $1,500" next to "RBC Capital Markets Analyst Highlights DRAM Upcycle Durability for Micron." Under its prior-day high and its 200-day. Mixed story. Skip.
- **INTC** +4.02%: lead headline is "Intel Warns of Prolonged PC Industry Downturn." The bullish one is "Intel in Preliminary Talks with Tesla for Custom AI Chip Manufacturing," preliminary talks only. Up with a downturn warning on top. Skip.
- **SNDK** +4.19%: headline set is insider sales ("SanDisk Director Reports Insider Share Disposal," "SanDisk Executives Sell Shares in SEC-Reported Transactions"), a decline on a competitor launch, and a Bernstein target cut across storage. The 200-day of 1251.63 is broken data. Skip.
- **CIFR** +15.12%: the AI hosting deal is real, but the set also has "Cipher Digital Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties." Add the Nscale pause headline and the AI hosting trade has a live risk. Way under its 200-day. Skip.
- **WULF** +6.26%: Fluidstack deal, but "Lansing Town Board Votes to Ban AI Data Centers Amid TeraWulf Project Proposal." Under its 200-day. Skip.
- **AAL** +5.07%: two of the five headlines are about Anglo American, a different company. The airline headlines are a recycling program, a target adjustment and "Network Adjustments and Route Cuts for 2027." Nothing explains the move. Skip.
- **XHG** +146.73%: the packet's $204.96B cap on a $7.92 stock with a 20-day average volume of 4,382 shares is not real. There's a "1-for-20 Reverse Stock Split" in the headline set, and `prev_close` of 3.21 doesn't match `prior_close` of 8.03. Trap.
- **TANH** +52.23%: reverse splits (1-for-50, 1-for-40), a volatility halt and a chairman resignation. $165.6M cap, 339-share 20-day average. Trap.
- **NUS** +42.94%, **BNAI** +37.44%: sub-$300M caps and stale-looking headlines (sustainability report, dividend, earnings call notice). Nothing in the set explains the pop. Both under their 200-days. Skip.
- **AVXX** +67.47%, **MHX** +32.41%, **IBIT** +5.62%: no catalyst found. AVXX and MHX have null caps and 20-day averages of 213 and 5 shares. Skip.
- **AGXI** -56.67%: de-SPAC with a PIPE, no daily bars, null cap. Skip.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
