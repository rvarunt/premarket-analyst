# Premarket Report: December 18, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: for most names, the gaps are Thursday's move, not this morning's.** The packet says "Scan run 2026-12-18 07:07 EST (premarket)." But `price` equals `prior_close` (or sits within half a cent) for 14 of 20 gappers (and within 2 cents for SKIL, MEI and WOLF), including NVDA 137.785 vs 137.78, INTC 58.6, MU 862.03, CIFR 7.44 and CSCO 125.25. The index proxies' `prev_close` (SPY 696.11, QQQ 639.02) matches the `last` values from yesterday's packet. So the gap column is Thursday's close vs Wednesday's close. It also means the "above yesterday's high" check is comparing Thursday's close to Thursday's high, which a stale price can basically never pass. Reads on this morning come from headlines only.

**Data gaps.** The scan logged 104 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news only (all via fiscal.ai, no timestamps). Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for BIII.U, UNX and BMNZ. `rvol` is null for BIII.U, OCC, UNX, SKIL, MEI, WOLF and BMNZ. Market news came from one feed only (MarketWatch Top, 9 items). SNDK's 200-day SMA (1235.76 against a 96.56 price) still looks broken. The econ calendar came back empty for today and tomorrow with an empty note.

## Summary

- **The tape in one line:** Thursday was a big rip. QQQ +4.46%, SPY +3.30%, IWM +2.49%, DIA +2.17%. MarketWatch: "Chip stocks just entered a new bull market." No futures numbers in the packet for this morning.
- **The catch we're watching:** Micron. MarketWatch at 09:07 GMT: "Why Micron's stock is dropping after earnings, and weighing down the broader AI trade." MU closed Thursday +7.62%, so if that reversal spreads, the chip rally gives some back today.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Thursday vs Wednesday for most names (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **BIII.U** +93.53% (cap null): "Black Spade Acquisition III Co and Astrum Amend Merger Agreement"
- **OCC** +59.75% ($113.7M, SEC-derived): "Optical Cable Corporation Schedules Conference Call to Discuss Fourth Quarter and Fiscal Year 2026 Results"
- **UNX** -52.43% (cap null): no headline in the packet (`catalyst_found: false`)
- **SKIL** +44.66% ($48.5M, SEC-derived): "Skillsoft Reports Financial Results for the Third Quarter of Fiscal 2027"
- **MEI** +37.74% ($278.8M, SEC-derived): "Methode Electronics to Sell Hetronic Business to Allgon for Approximately $100 Million"
- **WOLF** +36.69% ($1.58B, SEC-derived): "Wolfspeed and Micron Announce $600 Million Strategic Collaboration"
- **BMNZ** -36.46% (cap null): no headline in the packet (`catalyst_found: false`)
- **CIFR** +13.33% ($3.40B, SEC-derived): "Cipher Digital Announces Key Development Milestones for Texas Data Center Sites"
- **ONDS** +12.87% ($2.40B, SEC-derived): "Cyberhawk Receives Nationwide FAA Waiver for Multi-Drone BVLOS Operations"
- **NVDA** +11.97% ($3.31T, SEC-derived): "NVIDIA Proposing New Revenue-Sharing Model With Cloud Providers"
- **INTC** +9.46% ($311.46B, SEC-derived): "Intel Releases Slim Bootloader 26.06"
- **IREN** +7.71% ($4.72B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **MU** +7.62% ($974.66B, SEC-derived): "Micron and Wolfspeed Announce $600 Million Strategic Collaboration"
- **ORCL** +6.81% ($376.98B, SEC-derived): "Natural Gas Pipeline Approved for Oracle's AI Data Center"
- **RIG** +6.61% ($5.22B, SEC-derived): "REALM Acquires Enclave Place, Transocean's U.S. Headquarters"
- **NOK** +6.05% ($46.83B, SEC-derived): "Nokia Announces New Energy Efficiency Initiatives for Network Solutions"
- **SOFI** +5.30% ($16.38B, SEC-derived): "SoFi Market Strategist Comments on AI-Linked Stock Volatility"
- **IBIT** +5.25% ($37.37B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **SNDK** +4.99% ($13.74B, SEC-derived): "Binance Adds SanDisk (SNDK) to USDC-Settled TradFi Perpetual Futures"
- **CSCO** +4.25% ($493.79B, SEC-derived): "Netformx Expands AssetXpert Platform for Cisco Partners"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Twelve up-gappers clear gap, price, cap and RVOL, and every one fails on the prior-day high. That's the stale-price problem from the top: price is Thursday's close, and the prior-day high is Thursday's high.

- **CIFR** 7.44 vs 8.09 (rvol 32.28)
- **ONDS** 4.21 vs 4.25 (rvol 30.96)
- **NVDA** 137.785 vs 138.44 (rvol 46.27)
- **INTC** 58.6 vs 58.83 (rvol 32.38)
- **IREN** 13.2 vs 13.82 (rvol 33.63)
- **MU** 862.03 vs 866.0 (rvol 65.36)
- **ORCL** 120.08 vs 121.05 (rvol 38.6)
- **RIG** 4.675 vs 4.8 (rvol 17.19)
- **NOK** 8.155 vs 8.18 (rvol 14.47)
- **SOFI** 12.62 vs 12.76 (rvol 21.65)
- **SNDK** 96.56 vs 98.44 (rvol 48.18)
- **CSCO** 125.25 vs 126.13 (rvol 40.58)

IBIT (26.06 vs 26.27) would also be on that list but has no catalyst. WOLF has no rvol. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`.

Near-misses that clear gap, price and cap but fail on prior high and the 200-day:

- **WOLF** +36.69% ($1.58B): 29.58 vs prior high 29.86 and 200-day 30.86. The catalyst is real: "Wolfspeed and Micron Announce $600 Million Strategic Collaboration." Two of the five headlines in its set are other companies (Grey Wolf Health, Wolftank). Average volume is 113,008 and rvol is null. Even if it cleared, the cap is under $2B, so the data integrity rule would have made it 🔴.
- **CIFR** +13.33% ($3.40B): 7.44 vs prior high 8.09, under the 200-day at 16.14. "Cipher Digital Signs 56 MW AI Hosting Agreement with Fluidstack" is in the set. A bounce in a downtrend.
- **ONDS** +12.87% ($2.40B): 4.21 vs 4.25, under the 200-day at 8.0. Bad news in the set, see Skips and Traps.
- **NVDA** +11.97% ($3.31T): 137.785 vs 138.44, under the 200-day at 199.14. The set is mostly investigation and export-control headlines.
- **INTC** +9.46% ($311.46B): 58.6 vs 58.83, under the 200-day at 88.5. The set includes "Cantor Fitzgerald Lowers Intel Price Target to $60.00."

## Market Trends of the Day

Full-on risk-on Thursday, led by tech. QQQ +4.46%, SPY +3.30%, IWM +2.49%, DIA +2.17%. MarketWatch frames it two ways: "Chip stocks just entered a new bull market," and "This week's sharp stock-market rally was right on schedule. Here's why it might not last, according to these strategists."

The AI and semis trade did the work. NVDA +11.97%, INTC +9.46%, MU +7.62%, SNDK +4.99%, all on rvol north of 30. AI hosting names bounced too: CIFR +13.33%, IREN +7.71%. IREN's set has "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN." Crypto came along, IBIT +5.25%.

This morning's headlines lean the other way. MU is "dropping after earnings, and weighing down the broader AI trade," and "Micron's days of blowout earnings forecasts may be in the past." A famed short seller says "AI profits are 'on steroids' and it's going to be bad news if there's a decline in spending." And "The 'leading indicator of leading indicators' is flashing warning signs for profit growth next year." So the setup is a big up day into a morning where the AI leader of the week is reversing.

Every large-cap gapper except MU and CSCO is still under its 200-day. That's a relief rally inside downtrends, not a confirmed trend change.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Wednesday). These read as Thursday's close, not this morning's futures:

- SPY 719.07 (prev 696.11), +3.30%
- DIA 490.04 (prev 479.62), +2.17%
- QQQ 667.54 (prev 639.02), +4.46%
- IWM 264.9 (prev 258.47), +2.49%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth data in the packet. No intraday levels for any gapper.

What the packet does have: MU (862.03) sits above its 200-day (800.28) and just under its prior high (866.0). CSCO (125.25) is above its 200-day (105.32) and 88 cents under its prior high (126.13). Those are the only two large-cap gappers above their 200-days. NVDA (137.785) is far under its 200-day (199.14). IREN (13.2) is about a third of its 200-day (39.15). SNDK's 200-day still looks like a split-adjustment error and shouldn't be used.

## Economic Data, Rates and the Fed

The packet's econ calendar (USD, high impact only) lists no releases for today, 2026-12-18, and none for tomorrow, 2026-12-19. The `note` field is empty, so the packet doesn't say whether the feed failed. Tomorrow is a Saturday, so an empty list there is expected. Treat today as "nothing listed," not as confirmed quiet.

There are no Fed or rates headlines in today's market news, and rates data (10Y, 3M) is null. No read on yields or the Fed path from the packet.

## Coming Up

- **Tomorrow's events:** No high-impact USD releases on the calendar for 2026-12-19 (Saturday).
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Market news has "Nike tests Wall Street's patience with a turnaround that's taking years to manifest." No date or timing in the packet. OCC's set has "Optical Cable Corporation Schedules Conference Call to Discuss Fourth Quarter and Fiscal Year 2026 Results," but the packet doesn't give the date.

## Skips and Traps

**No catalyst, skip:** UNX, BMNZ and IBIT have `catalyst_found: false`. UNX and BMNZ also have no market cap, and UNX shows a 15-share 20-day average.

**Up on bad news, trap:**

- **ONDS** +12.87%: the set includes "Aston Martin Aramco Formula One Team Terminates Sponsorship with Ondas," "Aston Martin F1 Staff Resign Over Partnership with Ondas," and "Ondas Inc. Files SEC Report Regarding Share Sale and Registration." A lost sponsor plus a share sale filing doesn't explain a pop.
- **NVDA** +11.97%: four of five headlines are bad: "Commerce Department Discloses Timeline of NVIDIA-Megaspeed Investigation," "Commerce Secretary Howard Lutnick to Testify on Nvidia Export Controls," "Reported Theft of NVIDIA Chips from Foxconn Subsidiary in Taiwan," and a House Democrat demanding a briefing on the investigation. The move looks sector-driven, not news-driven.
- **ORCL** +6.81%: the pipeline approval is good news, but the set also has "Oracle Reports $555 Million Restructuring Charge" and "Oracle to Refund $13.3 Billion in Customer Prepayments Following Regulatory Changes." Under the 200-day at 148.91.
- **SOFI** +5.30%: the set has "Goldman Sachs Maintains SoFi Technologies With Hold Rating, Cuts Target Price to $16" and "BofA Securities Upgrades SoFi Technologies to Neutral From Outperform" (the headline says upgrade, but Neutral from Outperform reads as a step down). Nothing bullish on the company itself.
- **SNDK** +4.99%: Wells Fargo lowered its target and Bernstein's $375 to $160 cut is still in the set. Already off the lists on the prior-high check.

**Other skips:**

- **BIII.U** +93.53%: a SPAC unit. "Astrum Space to Combine With Black Spade Acquisition III at $1 Billion Valuation." No market cap, 15-share 20-day average, and the price (21.25) doesn't match the prior close (10.4). Untradeable print.
- **OCC** +59.75%: the headlines are a call scheduling notice, old Q3 results and a CFO share sale. Nothing in the set explains a 60% move. $113.7M cap, 5,698-share average.
- **SKIL** +44.66%: the Q3 earnings headline is the same one from yesterday's packet, and the set still has the December 9 report-date notice. $48.5M cap.
- **MEI** +37.74%: the Hetronic sale for about $100 million and "Sidoti & Co. Upgrades Methode Electronics to Buy" are real, but so is "Levi & Korsinsky Initiates Investigation into Methode Electronics." $278.8M cap, under the $800M swing floor, and under its 200-day (11.99).
- **WOLF**: the best catalyst on the list but fails prior high and 200-day, and sub-$2B. See the swing near-misses.
- **MU** +7.62%: earnings and a $25B New York investment in the set, plus "Wells Fargo Downgrades Micron Technology to Equalweight." This morning's MarketWatch says the stock is dropping after earnings. Gap was under 8% anyway.
- **CIFR**, **IREN**, **INTC**, **RIG**, **NOK**: real news in each set (RIG's "$2 Billion in New Drilling Contracts" and S&P MidCap 400 add, NOK's Fitch outlook change to positive), but all under prior-day highs and under 200-days.
- **CSCO** +4.25%: dividend increase and an AI research consortium. Above its 200-day, under its prior high, and the gap is too small for swing.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
