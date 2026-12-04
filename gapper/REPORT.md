# Premarket Report: December 4, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: the gaps are Thursday's move, not this morning's.** The packet says "Scan run 2026-12-04 07:07 EST (premarket)." But for almost every name `price` equals (or sits a tick off) `prior_close`: IONQ 34.63 vs 34.63, SNDK 101.17 vs 101.17, INTC 63.08 vs 63.08, IBIT 29.68 vs 29.68, VSXY 69.26 vs 69.27. SNDK's `prev_close` of 89.99 is the price from yesterday's packet. So the gap column is Thursday's close vs Wednesday's close. Same on the index proxies: SPY `prev_close` 738.85 is yesterday's `last`. The only names printing meaningfully away from Thursday's close are SGLY (4.7 vs `prior_close` 4.43), LINK (4.165 vs 4.44), WQEY (11 vs 11.48) and QNTU, whose numbers don't hang together at all (see Skips).

**Data gaps.** The scan logged 108 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news (fiscal.ai) plus RSS matches. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for QNTU, WQEY, IONX and IONZ. `volume` and `rvol` are null for 10 of the 20 names. The econ calendar loaded. The scan ran before the 8:30 jobs report, so there are no actual jobs numbers in the packet.

## Summary

- **The tape in one line:** Thursday closed mixed on the proxies (QQQ +0.88%, SPY +0.03%, IWM -0.10%, DIA -0.18%). Overnight is risk-off on AI payoff worries and a crypto crash. Bloomberg: "Stocks Fall as OpenAI Report Revives Payoff Fears." No futures numbers in the packet.
- **The catch we're watching:** The jobs report at 8:30 AM ET. Non-Farm Employment Change forecast 92K vs 165K previous. That lands on top of a tape already shaken by "US Stock Futures Fall as OpenAI Revenue Concerns and Bitcoin Sell-Off Weigh on Markets Ahead of Jobs Report."
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Thursday vs Wednesday (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **CCTG** +145.95% ($142.6M, SEC-derived): "CCSC Technology International Announces 1-for-20 Reverse Stock Split"
- **QXL** +108.5% ($92.3M, SEC-derived): "Quantum X Labs Announces Breakthrough in Quantum-Native Encryption Technology"
- **RETO** -66.54% ($450.0M, SEC-derived): "ReTo Eco-Solutions Reports First Half 2026 Financial Results"
- **QNTU** +56.55% (cap null): no headline in the packet (`catalyst_found: false`)
- **WQEY** +49.46% (cap null): no headline in the packet (`catalyst_found: false`)
- **LINK** +44.62% ($65.6M, SEC-derived): "Interlink Electronics to Participate in StoneX 15th Annual Discovery 1x1 Investor Conference"
- **SGLY** +44.62% ($26.3M, SEC-derived): "Notice of 2026 Class Action Settlement for Singularity Future Technology Ltd. Securities"
- **EDBL** +41.95% ($1.7M, SEC-derived): "Edible Garden to Showcase Portfolio at 2026 New York Produce Show"
- **IONX** +40.72% (cap null): no headline in the packet (`catalyst_found: false`)
- **IONZ** -40.66% (cap null): no headline in the packet (`catalyst_found: false`)
- **VSXY** -28.32% ($5.53B, SEC-derived): "Victoria's Secret to Wind Down Adore Me Brand"
- **IONQ** +20.28% ($14.98B, SEC-derived): "IonQ and C-DAC Sign Memorandum of Understanding to Advance Quantum Technologies in India"
- **RGTI** +16.21% ($4.12B, SEC-derived): "Tradr ETFs Launches 'Triple Threat' Leveraged ETF Including Rigetti Computing"
- **QBTS** +13.77% ($4.02B, SEC-derived): "D-Wave Quantum Inc. Enters Partnership with Sarborg"
- **SNDK** +12.42% ($14.40B, SEC-derived): "SanDisk Stock Jumps Following CEO Defense and Analyst Boost"
- **IBIT** -11.98% ($42.56B, SEC-derived): "OpenAI reportedly trails internal targets; Bitcoin slumps - what's moving markets - Yahoo Finance"
- **MARA** -8.93% ($2.25B, SEC-derived): "MARA Holdings, Inc. Completes Acquisition of Long Ridge Energy and Financing"
- **BMNR** -6.27% ($8.24B, SEC-derived): "Bitmine Executive Chairman Tom Lee Purchases Company Shares"
- **CIFR** +4.69% ($3.36B, SEC-derived): "Cipher Digital Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties"
- **INTC** +4.26% ($335.27B, SEC-derived): "Intel in Preliminary Talks with Tesla for Custom AI Chip Manufacturing"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. The up-gappers over $1B are IONQ, RGTI, QBTS, SNDK, CIFR and INTC, and all six sit just under their prior-day high: IONQ 34.63 vs 35.15, RGTI 12.01 vs 12.13, QBTS 10.66 vs 10.91, SNDK 101.17 vs 102.9, CIFR 7.37 vs 7.67, INTC 63.08 vs 63.91. And with intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names cleared the swing bar today. Every gapper is `swing_eligible: false`. The four cap-qualified names with an 8%+ gap (IONQ, RGTI, QBTS, SNDK) all fail on the prior-day high, and IONQ, RGTI and QBTS are also under their 200-day SMA (34.63 vs 40.62, 12.01 vs 16.04, 10.66 vs 17.72). SNDK's 200-day field of 1262.63 doesn't fit a 101.17 price. Bad data, same as the last few days.

## Market Trends of the Day

Two stories, and they point the same way: AI payoff doubts and a crypto crash.

On AI: Bloomberg, "Stocks Fall as OpenAI Report Revives Payoff Fears: Markets Wrap." WSJ, "Asian Markets Turn Lower as Crypto Crash Revives AI Fears." MarketWatch, "Fortune 500 companies aren't driving the AI boom, JPMorgan warns. Who's actually buying is a red flag." Nvidia leadership is in the headlines too: "Nvidia's Jensen Huang is under fire and AI volatility is rising" and Reason Foundation's "Trump shouldn't be picking Nvidia's CEO." There's a counterpoint from MarketWatch: "Nvidia's stock is 'attractive,' and SK Hynix isn't headed for the collapse markets are pricing in, says early AI investor." And Anthropic "is getting fast-tracked into the Nasdaq-100 just weeks after its market debut."

On crypto: the gapper list shows it. IBIT -11.98%, MARA -8.93%, BMNR -6.27%. Yahoo via Google News: "OpenAI reportedly trails internal targets; Bitcoin slumps." Peter Schiff gets a headline too: "Gold, Silver Prices Rebound Amid Bitcoin Crash." No gold or bitcoin price in the packet.

Quantum ran on Thursday as a group: IONQ +20.28%, RGTI +16.21%, QBTS +13.77%, plus micro-cap QXL +108.5% on "Breakthrough in Quantum-Native Encryption Technology." That ties into yesterday's encryption-warning theme. Today MarketWatch pushes back: "Cybersecurity stocks rallied on encryption warnings, but these analysts warn the revenue boost won't follow." Barron's: "SentinelOne Stock Pops on Renewed Cybersecurity Fears and Solid Earnings." So the security trade is still alive, but the skeptics are out.

Memory bounced: SNDK +12.42% on "SanDisk Stock Jumps Following CEO Defense and Analyst Boost," a day after the NAND price drop headline.

Retail: VSXY -28.32% after "Victoria's Secret & Co. Reports Q3 2026 Financial Results and Updates Full-Year Guidance" and the Adore Me wind-down.

The rest of the list is micro-cap reverse-split churn. Not a sector story.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Wednesday). These read as Thursday's close, not this morning's futures:

- SPY 739.03 (prev 738.85), +0.03%
- DIA 511.7 (prev 512.63), -0.18%
- QQQ 672.1 (prev 666.21), +0.88%
- IWM 276.67 (prev 276.94), -0.10%

Thursday flipped Wednesday's rotation: Nasdaq led, Dow and small caps slipped. The overnight headlines say futures are falling, but the packet has no futures number to size that. VIX, 10Y, 3M, WTI and DXY are all null, so there's no volatility, rate, oil or dollar read.

Cap-qualified names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- IONQ 34.63: under its prior-day high of 35.15, under its 200-day of 40.62.
- RGTI 12.01: under 12.13, under its 200-day of 16.04.
- QBTS 10.66: under 10.91, under its 200-day of 17.72.
- SNDK 101.17: under 102.9. 200-day of 1262.63 is broken data, ignore it.
- INTC 63.08: under 63.91, under its 200-day of 88.0.
- CIFR 7.37: under 7.67, under its 200-day of 16.59.
- IBIT 29.68, MARA 5.815, BMNR 13.15: all gapping down, all under their prior-day high and 200-day.
- VSXY 69.26: down 28.32%, under its 200-day of 74.37.

The quantum names closed near their highs, but every one is still in a downtrend on the 200-day. That's a bounce, not a trend change, until proven otherwise.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that did come through (QXL 3475.95, SNDK 111.17, IONQ 98.45, IBIT 71.38, QBTS 63.54, RGTI 58.03, BMNR 41.89, MARA 36.24, INTC 25.75, CIFR 22.07) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only). **Today (2026-12-04) is jobs day,** all at 8:30 AM ET:

- Non-Farm Employment Change: forecast 92K, previous 165K
- Unemployment Rate: forecast 4.1%, previous 4.1%
- Average Hourly Earnings m/m: forecast 0.3%, previous 0.4%

The forecast calls for hiring to slow sharply and wage growth to cool. The scan ran at 7:07 ET, before the release, so the packet has no actual figures. A soft print supports the rate-cut case. A hot one cuts against it, on a morning that's already risk-off. With 10Y and 3M both null, there's no rates read from the packet to say what's priced in.

**Tomorrow (2026-12-05): nothing on the calendar.**

## Coming Up

- **Tomorrow's events:** none in the econ calendar for 2026-12-05.
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar.

## Skips and Traps

- **The whole list, as a premise:** these are Thursday's moves vs Wednesday, not this morning's gaps.
- **CIFR** +4.69%: up, but the lead headline is "Cipher Digital Faces Regulatory Headwinds Following Potential Overseas Data-Center Penalties." Up on bad news. Under its prior-day high and well under its 200-day. Trap.
- **IONQ** +20.28%, **RGTI** +16.21%, **QBTS** +13.77%: the real theme of the day, but all three are under their prior-day high and under their 200-day. The catalysts are soft: an MOU in India for IONQ, a leveraged-ETF launch for RGTI, a partnership with Sarborg for QBTS, and QBTS also has "Rosenblatt Lowers D-Wave Quantum Price Target to $30." Watch for a break of the prior-day highs (35.15, 12.13, 10.91), but nothing qualifies right now.
- **SNDK** +12.42%: real catalyst ("CEO Defense and Analyst Boost"), $14.40B cap, but 101.17 is under its prior-day high of 102.9 and the 200-day field is broken. The NAND price drop headline is still in the set. Close, but not eligible.
- **INTC** +4.26%: "Intel in Preliminary Talks with Tesla for Custom AI Chip Manufacturing." "Preliminary talks" is soft, and the same set has "BNP Paribas Adjusts Price Target on Intel to $60 From $70." Under its prior-day high and 200-day. Skip.
- **IBIT** -11.98%, **MARA** -8.93%, **BMNR** -6.27%: crypto crash. Not longs today. MARA also "Prices $185 Million in New Debt for Power Plant Acquisition."
- **VSXY** -28.32%: guidance update after Q3 and a brand wind-down. The packet doesn't say whether the guide was cut or raised, but the stock's answer is clear. Not a long.
- **QXL** +108.5%: on-theme (quantum encryption) but $92.3M cap and a 20-day average volume of 35,813. Skip for the lists.
- **SGLY** +44.62%: $26.3M cap. Lead headline is a class action settlement, and the set also has "Closes $5.0 Million Registered Direct Offering" and a 1-for-14 reverse split. Up on bad news plus dilution. Trap.
- **CCTG** +145.95%, **RETO** -66.54%: reverse splits and share consolidations in both headline sets, so the gap math is distorted. RETO also "Experiences Multiple Trading Halts." Skip both.
- **LINK** +44.62%: $65.6M cap, investor-conference headline, 20-day average volume of 501. The headline set also mixes in LINK Mobility, a different company. Skip.
- **EDBL** +41.95%: $1.7M cap, produce-show headline, 20-day average volume of 380. Skip.
- **QNTU**, **WQEY**, **IONX**, **IONZ**: no catalyst found and null market cap. QNTU's numbers don't hang together: price 83.2555, `prev_close` 53.18, but `prior_close` and prior-day high both 3.67. Treat as bad data. Skip all four.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
