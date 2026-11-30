# Premarket Report: November 30, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Friday's move, not this morning's.** The packet says "Scan run 2026-11-30 07:08 EST (premarket)." But for the cap-qualified names, `price` equals (or sits a tick off) `prior_close`: SNDK 85 vs 85.0, ITUB 7.68 vs 7.68, IREN 13.63 vs 13.63, VALE 10.3 vs 10.3, INTC 57.08 vs 57.08, STLA 3.895 vs 3.9. And `prev_close` matches the prices in Friday's packet (SNDK 73.56, STLA 3.655). So the gap column is Friday's close vs Wednesday's close, two sessions stitched together across the holiday. Same story on the index proxies: SPY `prev_close` 716.74 is the Wednesday number from the last two packets. Nothing here tells you what's moving premarket today.

**Data gaps.** The scan logged 108 requests that failed even after retries. Yahoo was rate-limited, and Yahoo's news host was blocked outright by the network proxy, so per-ticker news is Alpaca plus RSS only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD, premarket high and premarket volume are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for POM, AIOK, AIIO, BBCI and SNDQ. `volume` and `rvol` are null for 13 of the 14 rows from Alpaca's movers list (POM is the exception).

## Summary

- **The tape in one line:** Risk-on into Monday. QQQ proxy +2.66% and IWM +1.86% vs Wednesday's close, and Bloomberg has "Global Stocks Rise as AI Trade Extends Comeback." No futures numbers in the packet to size this morning's move.
- **The catch we're watching:** CNBC: "Treasury yields mixed on final November trading day as markets await jobs data." No rate numbers in the packet, and the jobs report date isn't given. Rates are the thing that can turn an AI bounce back into a fade.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Friday vs Wednesday (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **POM** +93.79% (cap null): "POMDOCTOR LIMITED Regains Compliance with Nasdaq Bid Price Requirement"
- **AEHL** +80.67% ($59.1M, SEC-derived): "Antelope Enterprise Holdings Limited Announces $100 Million 'At-the-Market' Equity Offering Program"
- **AIOK** -48.75% (cap null): "AI OKTO Announces Shareholder Election Results and Payment of Special Dividend"
- **RETO** +43.46% ($237.8M, SEC-derived): "ReTo Eco-Solutions Reports First Half 2026 Financial Results"
- **MPU** +42.74% ($248.0M, SEC-derived): "Mega Matrix Inc. Experiences Trading Halt"
- **AIIO** +41.78% (cap null): "Neurovia AI to Showcase AI-Powered Visual Data Infrastructure Technologies at GITEX GLOBAL 2026"
- **RIBBU** +41.41% ($672.9M, SEC-derived): "Deutsche Börse’s Acquisition of Allfunds Approved - Markets Media"
- **BBCI** +37.56% (cap null): no headline in the packet (`catalyst_found: false`)
- **FISN** +34.28% ($223.9M, SEC-derived): "Deep Fission Added to Russell 3000 Index"
- **FVNNU** +32.01% ($749.0M, SEC-derived): "Deutsche Börse’s Acquisition of Allfunds Approved - Markets Media"
- **SNDQ** -30.7% (cap null): no headline in the packet (`catalyst_found: false`)
- **BRZL** +29.52% ($10.57B, SEC-derived, Bank of Montreal): "Regulators Close United Fidelity Bank - Markets Media"
- **BRZD** -28.89% ($24.27B, SEC-derived, Bank of Montreal): "Regulators Close United Fidelity Bank - Markets Media"
- **GDXD** -21.62% ($16.63B, SEC-derived, Bank of Montreal): "Regulators Close United Fidelity Bank - Markets Media"
- **SNDK** +15.55% ($12.09B): "SanDisk Issues Strong Long-Term Forward Guidance"
- **ITUB** +11.55% ($38.08B): "Itaú Unibanco Joins B3 and Other Financial Firms to Launch 'Open BRL' Stablecoin"
- **STLA** +6.57% ($11.29B): "Stellantis Announces €400 Million Investment in India"
- **IREN** +6.07% ($4.87B): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **VALE** +5.05% ($33.54B): "Vale Provides Update on FICO Railway Project Progress"
- **INTC** +4.81% ($303.38B): "BNP Paribas Adjusts Price Target on Intel to $60 From $70"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. The cap-qualified up-gappers with real volume (SNDK, ITUB, STLA, IREN, VALE, INTC) all sit at or under their prior-day high: SNDK 85 vs 85.44, ITUB 7.68 vs 7.87, STLA 3.895 vs 3.98, IREN 13.63 vs 13.68, VALE 10.3 vs 10.55, INTC 57.08 vs 58.1. And with intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings).

No names made the swing list today. Every gapper is `swing_eligible: false`. The two cap-qualified names over 8% both miss: SNDK (+15.55%) is under its prior-day high (85 vs 85.44), and ITUB (+11.55%) is under both its prior-day high (7.68 vs 7.87) and its 200-day SMA (8.24). BRZL clears the gap but it's an ETN with a Bank of Montreal market cap pinned to it, and it's under its 200-day (14.91 vs 26.0). See Skips and Traps.

## Market Trends of the Day

The AI trade is bouncing, and the headlines are leaning bullish for the first time in a while.

Bloomberg: "Global Stocks Rise as AI Trade Extends Comeback." THV11: "World stocks advance following last week's recovery on Wall Street." Morgan Stanley's Mike Wilson says "The next phase of the bull market is about to begin," recommending "increasing exposure to quality cyclical stocks and selectively buying beneficiaries of artificial-intelligence capital expenditure." MarketWatch also profiles an AI hedge fund that says "Investors are in danger of underestimating the growth in AI, rather than its opposite."

Overseas is getting support too. WSJ: "Korean Stocks Surge After Multibillion-Dollar Capital Call to Stabilize Markets." Reuters: "India stocks roar back as foreign cash, earnings revive Nifty." The counterweight is Morningstar asking "Why Has the US Stock Market Gotten so Volatile?"

The gapper list fits the AI-infra story. IREN's headlines: "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN" and "IREN Limited Raises Year-End AI Cloud ARR Target to Over $4 Billion." INTC has "Intel Secures First External Customer for 18A Chip Technology," next to a BNP Paribas target cut to $60 from $70. Memory flipped from last week's weak spot: SNDK +15.55% on "SanDisk Issues Strong Long-Term Forward Guidance," though its older headlines still include "SanDisk Shares Decline Amid Weak NAND Flash Price Outlook" and an insider sale. Emerging-market large caps were bid too: ITUB +11.55% and VALE +5.05%.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Wednesday). These read as Friday's close, not this morning's futures:

- SPY 728.86 (prev 716.74), +1.69%
- DIA 507.63 (prev 501.29), +1.27%
- QQQ 650.8 (prev 633.92), +2.66%
- IWM 273.85 (prev 268.84), +1.86%

Tech led, small caps followed. Broad risk-on. VIX, 10Y, 3M, WTI and DXY are all null, so there's no volatility, rate, oil or dollar read.

Cap-qualified up-gappers vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- SNDK 85: just under its prior-day high of 85.44. The 200-day SMA of 1273.0 doesn't fit the price. Bad data, ignore it.
- ITUB 7.68: under its prior-day high of 7.87 and its 200-day of 8.24.
- STLA 3.895: under its prior-day high of 3.98, well under its 200-day of 6.06.
- IREN 13.63: a hair under its prior-day high of 13.68, way under its 200-day of 41.13.
- VALE 10.3: under its prior-day high of 10.55 and its 200-day of 14.74.
- INTC 57.08: under its prior-day high of 58.1 and its 200-day of 87.7.

Not one of them is above its 200-day SMA. This is a bounce inside downtrends, not a breakout.

On volume: daily bars are Alpaca IEX, a subset of the tape, and the RVOL figures (SNDK 103.46, ITUB 18.89, STLA 21.6, INTC 15.14, IREN 14.32, VALE 11.57) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

From `econ_calendar` (USD, high impact only):

- **Today (Monday, November 30):** nothing high-impact listed.
- **Tomorrow (Tuesday, December 1):** nothing high-impact listed.

The calendar's `note` field is empty, so no fetch problem was flagged. With no 10Y or 3M reading there's no rates read from the packet. The only rates item is the CNBC headline "Treasury yields mixed on final November trading day as markets await jobs data."

## Coming Up

- **Tomorrow's events:** nothing on the USD high-impact calendar. The packet mentions jobs data ahead (CNBC) but doesn't give a date.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar.

## Skips and Traps

- **The whole list, as a premise:** these are Friday's moves vs Wednesday, not this morning's gaps. Nothing here tells you what's gapping today.
- **SNDK** +15.55%: the closest real setup. Big cap, real catalyst ("SanDisk Issues Strong Long-Term Forward Guidance"), huge volume. But it's under its prior-day high (85 vs 85.44), so it fails both bars, and the 200-day SMA field is broken. Watch it at the open for a break of 85.44, but it's not on a list today.
- **IREN** +6.07%: strong AI financing headline, $4.87B cap, but under its prior-day high (13.63 vs 13.68) and at a third of its 200-day. Not eligible.
- **ITUB** +11.55%: stablecoin launch headline plus two JPMorgan target adjustments with no direction given. Under its prior-day high and 200-day. Not eligible.
- **STLA** +6.57%: new lead headline is a "€400 Million Investment in India," but the rest of the set is still bad news ("Stellantis Scales Back French Plant Operations," the Brampton plant fight, "Advanced Negotiations with Struggling Supplier"). Under its prior-day high (3.895 vs 3.98). Skip.
- **INTC** +4.81%: mixed bag. "First External Customer for 18A" is good, but the lead headline is a target cut. Under its prior-day high. Skip.
- **BRZL**, **BRZD**, **GDXD**: these are ETNs with Bank of Montreal's market cap ($10.57B, $24.27B, $16.63B) attached by the SEC fallback. That's the issuer, not the product. The catalyst match is a bank-closure story about a different bank. 20-day average volume of 346, 5 and 12,284. Skip.
- **RIBBU** +41.41% and **FVNNU** +32.01%: SPAC units (Ribbon Acquisition Corp., Future Vision II Acquisition Corp.). The headlines are about Deutsche Börse and 4iG, different companies. 20-day average volume of 20 and 0. `prev_close` doesn't match `prior_close` (94.55 vs 39.0, 99.99 vs 19.9), so the gap math itself is broken. Skip.
- **AEHL** +80.67%: $59.1M cap, and the lead headline is a "$100 Million 'At-the-Market' Equity Offering Program," with convertible notes and two reverse splits behind it. Up on a dilution story. Trap.
- **POM** +93.79%: null cap, $3.12 price, and the headline set includes "Nasdaq Staff Delisting Determination" and "Nasdaq Deficiency Notifications." Skip.
- **RETO** +43.46% and **MPU** +42.74%: sub-$250M caps, both with reverse splits/consolidations and trading halts in their headlines. Skip.
- **FISN** +34.28%: $223.9M cap, below the $800M floor. Headlines are an index add and a coverage initiation. Skip.
- **AIIO** +41.78%: null cap, headlines are conference appearances and a subsidiary plan. Skip.
- **BBCI** and **SNDQ**: no catalyst in the packet, null cap. Skip.
- **AIOK** -48.75%: headlines are a special cash dividend and the sale of an LPG carrier. Not a long setup.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
