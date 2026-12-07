# Premarket Report: December 7, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Friday's move, not this morning's.** The packet says "Scan run 2026-12-07 07:16 EST (premarket)." But for almost every name `price` equals (or sits a tick off) `prior_close`: NVDA 138.66 vs 138.66, IONQ 30.97 vs 30.97, ORCL 97.48 vs 97.48, INTC 58.45 vs 58.45, F 11.96 vs 11.96. IONQ's `prev_close` of 34.63 and INTC's 63.08 are the prices from Friday's packet. So the gap column is Friday's close vs Thursday's close. Same on the index proxies: SPY `prev_close` 739.03 was Friday's packet `last`. The only names printing meaningfully away from `prior_close` are GOVX (8.31 vs 9.5), GENVR (4.87 vs 5.21), CBRX (32.77 vs 43.34) and WSTNU, whose numbers don't hang together (see Skips). AGXI has no daily bars at all.

**Data gaps.** The scan logged 101 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news (fiscal.ai) plus RSS matches. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for EHGO, AGXI and CBRX. `volume` and `rvol` are null for the 9 Pool B / movers names. The econ calendar loaded but came back empty for both today and tomorrow.

## Summary

- **The tape in one line:** Friday was a clear risk-off day on the proxies (QQQ -2.61%, SPY -1.47%, DIA -0.73%, IWM -0.29%), led by AI and crypto names. This morning's headlines read cautious, not panicked: Reuters, "Stocks ease as caution prevails before Nvidia earnings, Fed meeting." No futures numbers in the packet.
- **The catch we're watching:** A loaded week on the headlines: a Fed decision, Broadcom earnings, and Nvidia earnings, plus MarketWatch's "The dollar is breaking out ahead of the Fed and key inflation data." None of those dates are in the packet's econ calendar, so treat them as headline context, not scheduled times.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Friday vs Thursday for most names (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **EHGO** +76.92% (cap null): "EShallGo Inc. Closes $1.75 Million Registered Direct Offering"
- **JAGX** +61.52% ($1.45B, SEC-derived): "Jaguar Health Receives Nasdaq Delisting Notification"
- **SPWR** +55.17% ($751.7M, SEC-derived): "SunPower Receives Nasdaq Deficiency Notice for Delayed Q3 2026 Filing"
- **GSIW** +55.16% ($225.5M, SEC-derived): "Garden Stage Limited (GSIW) Executes 1-for-200 Reverse Stock Split"
- **GOVX** +53.6% ($4.5M, SEC-derived): "GeoVax Labs Announces Pricing of Upsized $5.92 Million Underwritten Public Offering"
- **AGXI** -41.32% (cap null): "Ace Green Recycling Announces Closing of Business Combination with Athena Technology Acquisition Corp. II"
- **WSTNU** +39.03% ($305.3M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **CBRX** -35.85% (cap null): no headline in the packet (`catalyst_found: false`)
- **GENVR** +29.87% ($2.89B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **WULF** -14.37% ($5.54B, SEC-derived): "TeraWulf Partners with Fluidstack for AI Hosting and Joint Venture"
- **IREN** -11.11% ($5.17B, SEC-derived): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **IONQ** -10.57% ($13.39B, SEC-derived): "IonQ Selected for UK's ProQure National Quantum Computing Program"
- **ORCL** -9.47% ($294.75B, SEC-derived): "Moroccan Minister Ahmed Rahhou Meets with Oracle Delegation"
- **NVDA** -7.87% ($3.34T, SEC-derived): "US Senator Elizabeth Warren Initiates Process for Criminal Referral of NVIDIA CEO Jensen Huang"
- **INTC** -7.34% ($310.66B, SEC-derived): "Intel in Preliminary Talks with Tesla for Custom AI Chip Manufacturing"
- **IBIT** -7.14% ($39.52B, SEC-derived): "Fed Decision, Broadcom Earnings, Bitcoin's Losing Streak: 3 Charts To Watch This Week - Yahoo Finance"
- **BMNR** -6.69% ($7.69B, SEC-derived): "Bitmine Immersion Technologies Reports $12.4 Billion Unrealized Loss on Ethereum Holdings"
- **F** +5.7% ($44.58B, SEC-derived): "Law Firm Announces Investigation into Ford Motor Company"
- **CIFR** -5.09% ($3.19B, SEC-derived): "Cipher Digital Signs 56 MW AI Hosting Agreement with Fluidstack"
- **SOFI** -4.23% ($16.77B, SEC-derived): "Goldman Sachs Maintains SoFi Technologies With Hold Rating, Cuts Target Price to $16"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. Only three up-gappers carry a cap over $1B: JAGX, GENVR and F. JAGX 8.48 and GENVR 4.87 both sit under their prior-day highs (11.24 and 5.43) and have null RVOL. F is the near miss: 11.96 vs a prior-day high of 11.98, two cents short. With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`. The two cap-qualified names with an 8%+ up-gap (JAGX, GENVR) both fail on the prior-day high, and GENVR has no catalyst. Everything else that's cap-qualified is gapping down.

## Market Trends of the Day

Friday was an AI-and-crypto unwind, and it hit the whole stack: chips, cloud, AI hosting, and bitcoin.

AI leadership: NVDA -7.87%, ORCL -9.47%, INTC -7.34%. The NVDA headline set is ugly: "US Senator Elizabeth Warren Initiates Process for Criminal Referral of NVIDIA CEO Jensen Huang," plus congressional testimony on chip exports. MarketWatch piles on: "Jensen Huang's Senate performance was revealing, but not because of his answers." Oracle has "Oracle Credit Risk Reaches Record High" and "Oracle Shares Decline Amid Market Concerns Over OpenAI Performance." Same OpenAI payoff worry that ran through last week. Memory is in the crosshairs too: "Micron's stock set to fall as Bernstein warns its memory-chip advantage could flip." Goldman's take is a rotation call: "Goldman Sachs says the next big AI winners won't be tech stocks. Look at these sectors instead."

AI hosting and miners: WULF -14.37%, IREN -11.11%, CIFR -5.09%. All three had decent-sounding deal headlines (Fluidstack hosting deals for WULF and CIFR, a $2.4B Blue Owl financing for IREN) and got sold anyway. WULF also has "Lansing Town Board Votes to Ban AI Data Centers Amid TeraWulf Project Proposal." When good news gets sold, the group is out of favor.

Crypto: IBIT -7.14%, BMNR -6.69%. Yahoo calls out "Bitcoin's Losing Streak," and BMNR "Reports $12.4 Billion Unrealized Loss on Ethereum Holdings."

Quantum gave back ground too: IONQ -10.57%, despite "IonQ Selected for UK's ProQure National Quantum Computing Program."

Elsewhere: "Tesla's stock slides as SpaceX merger talks are called off" (MarketWatch, this morning). TSLA isn't in the gapper list, so no numbers on it. The dollar is "at its highest level since March 2025" per MarketWatch, but the DXY field is null.

The rest of the list is micro-cap churn: reverse splits, direct offerings, delisting notices. Not a sector story.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Thursday). These read as Friday's close, not this morning's futures:

- SPY 728.16 (prev 739.03), -1.47%
- DIA 507.98 (prev 511.7), -0.73%
- QQQ 654.57 (prev 672.1), -2.61%
- IWM 275.88 (prev 276.67), -0.29%

Nasdaq led the drop by a wide margin, small caps held up best. That's a tech-specific selloff, not broad liquidation. VIX, 10Y, 3M, WTI and DXY are all null, so there's no volatility, rate, oil or dollar read.

Cap-qualified names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- NVDA 138.66: under its prior-day high of 141.15, under its 200-day of 201.77.
- ORCL 97.48: under 102.45, under its 200-day of 150.94.
- INTC 58.45: under 60.17, under its 200-day of 88.07.
- IONQ 30.97: under 36.21, under its 200-day of 40.6.
- WULF 11.05, IREN 14.48, CIFR 6.995: all under their prior-day highs (12.24, 15.53, 7.25) and well under their 200-days (17.74, 40.47, 16.54).
- IBIT 27.56, BMNR 12.27, SOFI 12.92: all under their prior-day highs and 200-days.
- F 11.96: two cents under its prior-day high of 11.98, under its 200-day of 13.13.

Every large-cap name on this list is below its 200-day. The trend on the AI complex is down.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that came through (IONQ 84.69, ORCL 53.84, IBIT 40.7, BMNR 34.45, F 33.38, INTC 30.29, SOFI 29.79, NVDA 28.29, IREN 23.73, WULF 21.54, CIFR 20.08) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only) and is **empty for today (2026-12-07) and tomorrow (2026-12-08).** Nothing scheduled, per the packet.

The headlines say this week matters for rates: a Fed meeting ("Stocks ease as caution prevails before Nvidia earnings, Fed meeting") and "key inflation data" (MarketWatch on the dollar breakout). The packet has no dates, forecasts or prior figures for either. With 10Y and 3M both null, there's no rates read from the packet to say what's priced in.

## Coming Up

- **Tomorrow's events:** none in the econ calendar for 2026-12-08.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. Headlines mention Broadcom earnings ("What to Watch for in Broadcom Earnings as AI Jitters Pressure Shares") and Nvidia earnings this week, with no dates in the packet.

## Skips and Traps

- **The whole list, as a premise:** these are Friday's moves vs Thursday, not this morning's gaps.
- **F** +5.7%: the closest thing to a setup, two cents under its prior-day high with a $44.58B cap. But the headline set doesn't explain an up move. The lead is "Law Firm Announces Investigation into Ford Motor Company," followed by "Ford Recalls Over 704,000 SUVs Over Carbon Monoxide Leak Risk." Up on bad news. Under its 200-day. Trap.
- **JAGX** +61.52%: lead headline is "Jaguar Health Receives Nasdaq Delisting Notification," and the set has a 1-for-25 reverse split and a volatility halt. Up on bad news, and the split distorts the gap math. The $1.45B SEC-derived cap sits against a 20-day average volume of 7,054, which doesn't fit. Trap.
- **SPWR** +55.17%: "Receives Nasdaq Deficiency Notice for Delayed Q3 2026 Filing" plus "Northland Securities Downgrades SunPower to Market Perform." Up on bad news. Cap $751.7M, under the $800M swing bar anyway. Trap.
- **EHGO** +76.92%, **GOVX** +53.6%: both lead with offerings ("Closes $1.75 Million Registered Direct Offering," "Pricing of Upsized $5.92 Million Underwritten Public Offering"). Dilution, plus a 1-for-16 reverse split in EHGO's set. GOVX cap is $4.5M. Trap on both.
- **GSIW** +55.16%: 1-for-200 reverse split, so the gap is split math. 20-day average volume of 111. Skip.
- **AGXI** -41.32%: de-SPAC close, cap null, no daily bars. Skip.
- **WSTNU**, **CBRX**, **GENVR**: no catalyst found. Skip all three. WSTNU's numbers don't hang together: price 37.9, `prev_close` 27.26, but `prior_close` and prior-day high both 10.31 and a 20-day average volume of 0. GENVR is labeled "Gen Digital Inc." with a $2.89B cap but trades at 4.87 on a 2,374-share 20-day average. That looks like a rights-style instrument borrowing the parent's cap. Don't trust the cap.
- **NVDA**, **ORCL**, **INTC**, **IONQ**: gapping down on the AI unwind, all under their 200-days. Not longs today. NVDA's criminal-referral headline is headline risk you can't size.
- **WULF**, **IREN**, **CIFR**: down despite deal headlines. CIFR also still carries "Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties." Not longs.
- **IBIT**, **BMNR**: crypto losing streak. Not longs.
- **SOFI** -4.23%: "Goldman Sachs Maintains SoFi Technologies With Hold Rating, Cuts Target Price to $16." Down on a target cut. Not a long.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
