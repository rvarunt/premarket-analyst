# Premarket Report: December 2, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Tuesday's move, not this morning's.** The packet says "Scan run 2026-12-02 07:08 EST (premarket)." But for the cap-qualified names, `price` equals (or sits a tick off) `prior_close`: CIFR 6.89 vs 6.89, WULF 12.75 vs 12.75, MRVL 153.75 vs 153.75, IREN 15.795 vs 15.79, INTC 62.515 vs 62.52, SNDK 93.85 vs 93.85, PCVX 50 vs 49.99. And `prev_close` matches the prices in yesterday's packet (WULF 11.9, IREN 14.9, SNDK 89.75). So the gap column is Tuesday's close vs Monday's close. Same on the index proxies: SPY `prev_close` 732.13 is yesterday's `last`. And the one headline about this morning says the opposite of the green proxies: Yahoo Finance, "US Futures Fall as Markets Assess Buffett's Reported Death, Nvidia Scrutiny and Rising AI Spending."

**Data gaps.** The scan logged 94 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so per-ticker news is Alpaca only. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD, premarket high and premarket volume are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for BEX, BEG, BEZ and CBRZ. `volume` and `rvol` are null for every pool B name except JEM, and for PCVX. The econ calendar did load this time.

## Summary

- **The tape in one line:** Tuesday was broad green on the proxies (QQQ +1.84%, SPY +0.96%, IWM +0.73%, DIA +0.33%), but the packet's only futures headline says US futures are falling this morning on Buffett's reported death, Nvidia scrutiny and AI spending. No futures numbers in the packet.
- **The catch we're watching:** Warren Buffett's death. MarketWatch: "Warren Buffett, the world's best-known investor and former chairman of Berkshire Hathaway, dies at 96." How the tape digests that, plus the "Nvidia Scrutiny" line, decides whether Tuesday's bounce holds.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Tuesday vs Monday (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **CRIS** +1038.67% ($36.2M, SEC-derived): "Curis Announces 1-for-12 Reverse Stock Split"
- **JEM** +658.38% ($369.6M, SEC-derived): "707 Cayman Holdings Limited (JEM) Subject to Volatility Trading Halt"
- **ARAY** +54.66% ($578.0M, SEC-derived): "Accuray Completes Financing Transaction with TCW to Strengthen Balance Sheet"
- **BNAI** +53.68% ($126.2M, SEC-derived): "Cataneo MYDAS Platform Available on Oracle Cloud Marketplace"
- **SMX** +53.2% ($5.6M, SEC-derived): "SMX Featured in The Denver Post Opinion Piece on Recycling Transparency"
- **RIBBU** -51.86% ($317.4M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **ABTC** +44.67% ($482.7M, SEC-derived): "American Bitcoin Corp. Announces Transaction to Monetize Site Interests"
- **FNUC** +37.76% ($69.9M, SEC-derived): "Frontier Nuclear Receives Nasdaq Minimum Bid Price Deficiency Notice"
- **SLGL** +36.71% ($738.3M, SEC-derived): "Sol-Gel Technologies Announces $15 Million in Proceeds from Warrant Exercise"
- **BEX** +35.65% (cap null): "Benton Resources Acquires Strategic Land for Dominion Project"
- **BEG** +35.1% (cap null): no headline in the packet (`catalyst_found: false`)
- **BEZ** -34.85% (cap null): "AM Best Upgrades Credit Ratings of Beazley Subsidiaries"
- **CBRZ** -34.34% (cap null): no headline in the packet (`catalyst_found: false`)
- **PCVX** -23.12% ($7.91B, SEC-derived): "Vaxcyte Announces Positive Topline Safety, Tolerability and Post-Dose 3 IgG Results from VAX-31 Infant Phase 2 Dose-Finding Study"
- **CIFR** +8.93% ($3.14B, SEC-derived): "Cipher Digital Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties"
- **WULF** +7.14% ($6.39B, SEC-derived): "TeraWulf Partners with Fluidstack for AI Hosting and Joint Venture"
- **MRVL** +6.14% ($135.02B, SEC-derived): "Summit Insights Downgrades Marvell Technology to Hold"
- **IREN** +6.01% ($5.64B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **INTC** +5.78% ($332.27B, SEC-derived): "GIGAIPC Launches New Industrial Computing Solutions Powered by Intel Core Ultra Series 3"
- **SNDK** +4.57% ($13.35B, SEC-derived): "SanDisk Included in S&P 100 Index"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. The cap-qualified up-gappers (CIFR, WULF, MRVL, IREN, INTC, SNDK) all sit under their prior-day high: CIFR 6.89 vs 7.4, WULF 12.75 vs 13.21, MRVL 153.75 vs 155.56, IREN 15.795 vs 16.82, INTC 62.515 vs 63.09, SNDK 93.85 vs 94.14. And with intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings).

No names made the swing list today. Every gapper is `swing_eligible: false`. The only cap-qualified name over 8% is CIFR (+8.93%), and it misses twice: under its prior-day high (6.89 vs 7.4) and way under its 200-day (6.89 vs 16.67). Its lead headline is about regulatory penalties, too. See Skips and Traps.

## Market Trends of the Day

The overnight story is Buffett. MarketWatch: "Warren Buffett, the world's best-known investor and former chairman of Berkshire Hathaway, dies at 96," followed by "Why Warren Buffett's death is a pivotal moment for a stock market caught between 'gambling' and artificial intelligence" and "Remembering Warren Buffett, from the bets that made him famous to his investment plan for his wife." Yahoo Finance ties it straight to the tape: "US Futures Fall as Markets Assess Buffett's Reported Death, Nvidia Scrutiny and Rising AI Spending."

The AI debate is still the main theme. Bull side, MarketWatch: "Is the AI trade broken? These strategists say booming cloud forecasts and 50% higher GPU prices prove otherwise." Bear side: Barron's "Marvell Stock Falls After Earnings as Details of $115 Billion Lumentum Bet Emerge," and MRVL's own set has "Summit Insights Downgrades Marvell Technology to Hold." So MRVL's +6.14% in the gap list is Tuesday's move, and the Barron's headline says it's going the other way after the print.

Tuesday itself was an AI-infra and chip bounce: CIFR, WULF, IREN, MRVL, INTC and SNDK all up 4.5% to 9% on heavy volume. That fits QQQ leading at +1.84%. But every one of them closed under its prior-day high, and all except SNDK are under their 200-day. That's a bounce in a downtrend, not a breakout.

Macro worry pieces: MarketWatch "Sticky inflation, an El Niño food shock and a yield-curve inversion: What could catch investors by surprise in 2027," and "Market Minute: Credit markets are not immune to equity volatility."

Earnings around the edges: CNBC "Macy's posts sixth straight quarter of comparable sales growth." WSJ "Scotiabank Quarterly Earnings Rise With Fall in Credit-Loss Provision." Reuters "TSX futures rise as bank earnings lift sentiment."

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Monday). These read as Tuesday's close, not this morning's futures:

- SPY 739.16 (prev 732.13), +0.96%
- DIA 509.23 (prev 507.57), +0.33%
- QQQ 670.16 (prev 658.03), +1.84%
- IWM 275.54 (prev 273.55), +0.73%

Broad green Tuesday, tech leading. VIX, 10Y, 3M, WTI and DXY are all null, so there's no volatility, rate, oil or dollar read.

Cap-qualified up-gappers vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- SNDK 93.85: under its prior-day high of 94.14 by 29 cents. Closest to a trigger. The 200-day SMA of 1267.64 doesn't fit the price. Bad data again, ignore it.
- INTC 62.515: under its prior-day high of 63.09, under its 200-day of 87.84.
- MRVL 153.75: under its prior-day high of 155.56, under its 200-day of 190.41.
- WULF 12.75: under its prior-day high of 13.21, under its 200-day of 17.79.
- IREN 15.795: under its prior-day high of 16.82, way under its 200-day of 40.87.
- CIFR 6.89: under its prior-day high of 7.4, way under its 200-day of 16.67.

On volume: daily bars are Alpaca IEX, a subset of the tape, and the RVOL figures (SNDK 118.95, MRVL 56.25, IREN 29.94, INTC 25.21, CIFR 22.97, WULF 15.25) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded this time (USD, high impact only). It lists **nothing for today (2026-12-02) and nothing for tomorrow (2026-12-03).** No high-impact US release in the window.

With 10Y and 3M both null there's no rates read from the packet. The only macro items are headlines: MarketWatch's "Sticky inflation, an El Niño food shock and a yield-curve inversion: What could catch investors by surprise in 2027," which says markets are "complacent about the extent of monetary tightening, inflation and the potential for a growth shock in 2027."

## Coming Up

- **Tomorrow's events:** none on the calendar. The packet's econ calendar shows no high-impact USD events for 2026-12-03.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. Macy's and Scotiabank already reported (per the headlines above).

## Skips and Traps

- **The whole list, as a premise:** these are Tuesday's moves vs Monday, not this morning's gaps. And the futures headline says this morning is red.
- **SNDK** +4.57%: $13.35B, S&P 100 inclusion and "Strong Long-Term Forward Guidance" in the set. Closest to the day bar, 29 cents under its prior-day high (93.85 vs 94.14). Also "SanDisk Chief Accounting Officer Discloses Stock Sale in SEC Filing." 200-day field is broken. Not eligible. Watch a break of 94.14 if the open holds up.
- **MRVL** +6.14%: Tuesday's pop, but Barron's says "Marvell Stock Falls After Earnings" and Summit Insights downgraded it to Hold. Under its prior-day high and 200-day. Skip.
- **CIFR** +8.93%: up on "Cipher Digital Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties." Up on bad news, and under both the prior-day high and the 200-day. Trap.
- **WULF** +7.14%: $6.39B, Fluidstack JV headline, but still carries the "Lansing Town Board Votes to Ban AI Data Centers" headline. Under its prior-day high and 200-day. Skip.
- **IREN** +6.01%: same Blue Owl financing headline for the third day running, plus "Raises Year-End AI Cloud ARR Target to Over $4 Billion." Under its prior-day high (15.795 vs 16.82) and at well under half its 200-day. Skip.
- **INTC** +5.78%: headlines are partner product launches, and "BNP Paribas Adjusts Price Target on Intel to $60 From $70," a cut. Under its prior-day high and 200-day. Skip.
- **PCVX** -23.12%: down hard on "Positive Topline" Phase 2 infant data. Market didn't buy it. Not a long.
- **SLGL** +36.71%: $738.3M cap, under the $800M floor, 20-day average volume of 6,858, and a $15M warrant exercise in the set. Skip.
- **JEM** +658.38%: $369.6M cap, a volatility halt, a terminated acquisition, a 1-for-12 reverse split and an F-1/A amendment. RVOL 3543 on a 29,046 average. Lottery ticket. Skip.
- **CRIS** +1038.67%: `prev_close` 0.33 vs `prior_close` 3.85, right next to "Curis Announces 1-for-12 Reverse Stock Split." The gap is a split artifact, not a move. And "Curis Receives Nasdaq Delisting Determination" is in the set. Trap.
- **ARAY** +54.66%: 1-for-40 reverse split in the set, 200-day of 0.52 against a 4.81 price. Split-distorted data, $578.0M cap. Skip.
- **BNAI**, **SMX**, **FNUC**, **ABTC**: sub-$500M caps. BNAI has a Nasdaq non-compliance notice. SMX ($5.6M) and FNUC ($69.9M) both have reverse splits, and FNUC has bid price and late-filing notices. ABTC ($482.7M) has a House Democrat challenging co-founder Eric Trump to testify. Skip all four.
- **BEX**, **BEZ**: null cap, no SEC CIK. The headlines are about Benton Resources, Beazley and Berentzen, which look like foreign-company name matches, not confirmed catalysts for these tickers. Skip.
- **BEG**, **CBRZ**: null cap, no catalyst found. Skip.
- **RIBBU** -51.86%: SPAC units, 20-day average volume of 20, no catalyst, and `prev_close` 131.0 vs `prior_close` 39.0 means the gap math is broken. Skip.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
