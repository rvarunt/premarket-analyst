# Premarket Report: December 1, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Monday's move, not this morning's.** The packet says "Scan run 2026-12-01 07:07 EST (premarket)." But for the cap-qualified names, `price` equals (or sits a tick off) `prior_close`: SMMT 20.41 vs 20.41, WULF 11.9 vs 11.9, IREN 14.9 vs 14.9, SNDK 89.75 vs 89.75, NOK 7.905 vs 7.91, STLA 3.705 vs 3.71. And `prev_close` matches the prices in yesterday's packet (SNDK 85, IREN 13.63, STLA 3.895). So the gap column is Monday's close vs Friday's close. Same on the index proxies: SPY `prev_close` 728.86 is yesterday's `last`. Nothing here tells you what's moving premarket today.

**Data gaps.** The scan logged 93 requests that failed even after retries. Yahoo was rate-limited, and Yahoo's news host was blocked outright by the network proxy, so per-ticker news is Alpaca plus RSS only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD, premarket high and premarket volume are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). **The econ calendar fetch failed** (429 Too Many Requests, no cache), so there's no econ data at all this run. Market cap is null for BEC, BEZ, BEX and BEG. `volume` and `rvol` are null for every pool B name and for JAGX and AGLTW.

## Summary

- **The tape in one line:** Mixed Monday. QQQ proxy +1.11% and SPY +0.45%, but DIA -0.01% and IWM -0.11%. Tech carried it, nothing else did. No futures numbers in the packet for this morning.
- **The catch we're watching:** Jobs data. Reuters: "Gold recoups losses as dollar rally pauses ahead of US jobs data." The packet doesn't give a date or time, and the econ calendar failed to load, so we can't tell you when it hits. Meanwhile MarketWatch is running "Stock-market rebounds are a trap, says strategist who warns the bull run has already peaked."
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Monday vs Friday (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **SLGL** +253.85% ($540.1M, SEC-derived): "Sol-Gel Technologies Announces Positive Top-Line Results from Pivotal Phase 3 Clinical Trial of SGT-610"
- **WSTNU** +119.81% ($203.8M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **RETO** +116.24% ($514.3M, SEC-derived): "ReTo Eco-Solutions Reports First Half 2026 Financial Results"
- **SMMT** +92% ($16.32B, SEC-derived): "Summit Therapeutics Announces Positive Topline Results from Phase III HARMONi-3 Trial"
- **APUS** +80.34% ($7.8M, SEC-derived): "Apimeds Pharmaceuticals US, Inc. Reports Third Quarter 2026 Financial Results"
- **AEI** +78.11% ($139.2M, SEC-derived): "Alset Inc. to Implement 1-for-5 Reverse Stock Split"
- **HCAI** +54.17% ($111.0M, SEC-derived): "Huachen AI Parking Management Technology Holding Co., Ltd. Announces Closing of Public Offering"
- **CABO** +48.79% ($17.5M, SEC-derived): "Cable One Receives NYSE Continued Listing Standards Notice"
- **CBIO** +45.31% ($737.8M, SEC-derived): "Crescent Biopharma to Present at Investor Conferences in December"
- **BEC** +38.25% (cap null): "Alantra Equity Research Initiates Coverage on B&C Speakers"
- **BEZ** -37.57% (cap null): "AM Best Upgrades Credit Ratings of Beazley Subsidiaries"
- **JAGX** -37.06% ($1.32B, SEC-derived): "Jaguar Health Receives Nasdaq Delisting Notification"
- **BEX** +36.92% (cap null): "Benton Resources Acquires Strategic Land for Dominion Project"
- **AGLTW** +36.77% ($963.5M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **BEG** +36.7% (cap null): no headline in the packet (`catalyst_found: false`)
- **WULF** +10.49% ($5.97B, SEC-derived): "TeraWulf Partners with Fluidstack for AI Hosting and Joint Venture"
- **IREN** +9.32% ($5.32B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **SNDK** +5.59% ($12.77B, SEC-derived): "SanDisk Issues Strong Long-Term Forward Guidance"
- **STLA** -4.88% ($10.74B, SEC-derived): "Stellantis Plans Additional European Factory Production Halts"
- **NOK** +4.22% ($45.39B, SEC-derived): "Nokia, NVIDIA, and T-Mobile Deploy Physical AI Applications on 5G AI-RAN"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. The cap-qualified up-gappers with real volume (SMMT, WULF, IREN, SNDK, NOK) all sit under their prior-day high: SMMT 20.41 vs 20.56, WULF 11.9 vs 12.08, IREN 14.9 vs 15.64, SNDK 89.75 vs 94.49, NOK 7.905 vs 7.99. And with intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings).

No names made the swing list today. Every gapper is `swing_eligible: false`. The three cap-qualified names over 8% all miss on the prior-day high. SMMT (+92%) is the closest: above its 200-day (20.41 vs 16.0) but a hair under its prior-day high (20.41 vs 20.56). WULF (+10.49%) and IREN (+9.32%) are under their prior-day highs and way under their 200-days (11.9 vs 17.81, 14.9 vs 41.0). See Skips and Traps.

## Market Trends of the Day

The headline mood flipped from yesterday's "AI comeback" to skeptical.

MarketWatch has three cautious pieces in a row: "Stock-market rebounds are a trap, says strategist who warns the bull run has already peaked," "Stocks are caught in a 'Fed put' trap. Why the S&P 500's rally may stall at 7,500," and "One bank's 'outrageous' 2027 bets include a Trump resignation, the S&P 500 falling into a bear market and a ban on human driving." Yahoo Finance: "Europe outpaces the U.S. as AI-exposed markets bear the brunt." Barron's: "Rubrik Posts Strong Earnings. Why the Stock Is Sinking." Strong prints getting sold is not a risk-on tell.

Overseas: WSJ again has "Korean Stocks Surge After Multibillion-Dollar Capital Call to Stabilize Markets." Reuters: "TSX futures rise on commodity strength; investors await bank earnings." CNBC: "Oil markets face a 'dangerous gray zone': Kpler."

Biotech was the real story in the gapper list. SMMT +92% on "Positive Topline Results from Phase III HARMONi-3 Trial," and MarketWatch ran "This biotech's stock rocketed 92% after lung-cancer drug outperforms Merck's Keytruda." That headline doesn't name the company, but the 92% matches SMMT's gap. SLGL +253.85% on its own Phase 3 win.

The AI-infra names kept bouncing: WULF on the Fluidstack AI hosting JV, IREN on the Blue Owl financing, NOK on "Nokia, NVIDIA, and T-Mobile Deploy Physical AI Applications on 5G AI-RAN." That lines up with QQQ leading. But WULF also carries "Lansing Town Board Votes to Ban AI Data Centers Amid TeraWulf Project Proposal," so the story isn't all clean.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Friday). These read as Monday's close, not this morning's futures:

- SPY 732.13 (prev 728.86), +0.45%
- DIA 507.57 (prev 507.63), -0.01%
- QQQ 658.03 (prev 650.8), +1.11%
- IWM 273.55 (prev 273.85), -0.11%

Narrow tape. Tech up, Dow flat, small caps slightly red. VIX, 10Y, 3M, WTI and DXY are all null, so there's no volatility, rate, oil or dollar read.

Cap-qualified up-gappers vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- SMMT 20.41: under its prior-day high of 20.56, above its 200-day of 16.0. The only one above its 200-day.
- WULF 11.9: under its prior-day high of 12.08 and its 200-day of 17.81.
- IREN 14.9: under its prior-day high of 15.64, way under its 200-day of 41.0.
- SNDK 89.75: under its prior-day high of 94.49. The 200-day SMA of 1270.3 doesn't fit the price. Bad data again, ignore it.
- NOK 7.905: under its prior-day high of 7.99 and its 200-day of 10.41.

On volume: daily bars are Alpaca IEX, a subset of the tape, and the RVOL figures (SNDK 137.56, SMMT 127.5, IREN 34.95, STLA 30.98, NOK 16.4, WULF 15.45) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

**The econ calendar didn't load.** The packet's `econ_calendar.note`: "Live fetch failed and no cache available: 429 Client Error: Too Many Requests for url: https://nfs.faireconomy.media/ff_calendar_thisweek.json". `today` and `tomorrow` are both empty because the fetch failed, not because nothing is scheduled. Check a calendar yourself before the open.

With no 10Y or 3M reading there's no rates read either. The only macro items are headlines: Reuters "Gold recoups losses as dollar rally pauses ahead of US jobs data," and MarketWatch's "Stocks are caught in a 'Fed put' trap."

## Coming Up

- **Tomorrow's events:** unknown. The econ calendar fetch failed. The packet mentions US jobs data ahead (Reuters) but gives no date.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. Reuters notes Canadian investors "await bank earnings," no names or dates given.

## Skips and Traps

- **The whole list, as a premise:** these are Monday's moves vs Friday, not this morning's gaps.
- **SMMT** +92%: the best-looking name in the packet. $16.32B cap, real Phase III catalyst, above its 200-day. But it's under its prior-day high (20.41 vs 20.56), so it fails both bars. Also in its headline set: "Bernstein Downgrades Summit Therapeutics to Underperform" and "Pomerantz LLP Investigates Securities Claims Against Summit Therapeutics Inc." (no dates in the packet, so can't tell if those are new). Watch for a break of 20.56 at the open, but it's not on a list.
- **WULF** +10.49%: $5.97B, Fluidstack AI JV headline, but under its prior-day high and its 200-day, plus a local data-center ban headline. Not eligible.
- **IREN** +9.32%: same Blue Owl financing headline as yesterday. Under its prior-day high (14.9 vs 15.64) and at about a third of its 200-day. Not eligible.
- **SNDK** +5.59%: under its prior-day high (89.75 vs 94.49), and the 200-day field is broken. Skip.
- **NOK** +4.22%: $45.39B, solid AI-RAN headlines, but under its prior-day high (7.905 vs 7.99) and its 200-day (10.41). Skip.
- **STLA** -4.88%: down on "Stellantis Plans Additional European Factory Production Halts." Not a long.
- **SLGL** +253.85%: real Phase 3 catalyst, but $540.1M cap is under the $800M floor and the 20-day average volume is 5,209. Skip.
- **CBIO** +45.31%: $737.8M cap, under the floor. Headlines are conference appearances and price target changes. Skip.
- **CABO** +48.79%: $17.5M SEC-derived cap at $3.08, and the headlines are "Cable One Receives NYSE Continued Listing Standards Notice" and "Cable One Faces Potential Bankruptcy Amid Financial Distress." Up on bad news. Trap.
- **JAGX** -37.06%: down on "Jaguar Health Receives Nasdaq Delisting Notification," with a 1-for-25 reverse split also in the set. The $1.32B SEC-derived cap looks out of line with a stock that has a 20-day average volume of 7,159. Not a long.
- **AEI**, **HCAI**, **APUS**: sub-$140M caps. AEI has a reverse split and a Nasdaq deficiency notice. HCAI has a public offering, a registered direct and a $200M shelf (dilution). APUS's headlines are about a subsidiary's token listing. Skip all three.
- **RETO** +116.24%: $514.3M cap, reverse split and share consolidation headlines, multiple trading halts. `prev_close` (5.48) doesn't match `prior_close` (11.81), so the gap math itself is broken. Skip.
- **BEC**, **BEZ**, **BEX**, **BEG**: null cap, no SEC CIK. The headlines are about B&C Speakers, Beazley/Berentzen and Benton Resources, which look like foreign-company name matches, not confirmed catalysts for these tickers. BEG has no catalyst at all. Skip.
- **WSTNU** +119.81%: SPAC units, 20-day average volume of 5, no catalyst. Skip.
- **AGLTW** +36.77%: a warrant with the company's $963.5M cap attached, 20-day average volume of 600, no catalyst. Skip.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
