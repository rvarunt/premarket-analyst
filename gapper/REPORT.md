# Premarket Report: December 3, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: most of the gaps are Wednesday's move, not this morning's.** The packet says "Scan run 2026-12-03 07:08 EST (premarket)." But for most names `price` equals (or sits a tick off) `prior_close`: F 11.47 vs 11.47, SNDK 89.99 vs 89.99, VGAS 3.09 vs 3.09, TWG 3.9 vs 3.89, EZGO 5.32 vs 5.27. And SNDK's `prev_close` of 93.85 is the price from yesterday's packet. So the gap column is mostly Wednesday's close vs Tuesday's close. Same on the index proxies: SPY `prev_close` 739.16 is yesterday's `last`. The one clear exception is JEM: price 31.94 vs `prior_close` 26.93, so it's printing above Wednesday's close.

**Data gaps.** The scan logged 85 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so every catalyst headline is from Alpaca news. Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for VGAS, FBYDP and GIBO. `volume` and `rvol` are null for 14 of the 20 names. The econ calendar loaded.

## Summary

- **The tape in one line:** Wednesday was mixed on the proxies (DIA +0.67%, IWM +0.51%, SPY -0.04%, QQQ -0.59%), with tech lagging. Overnight is about earnings: Snowflake pops on a "blowout sales forecast," Salesforce sinks on a light guide. No futures numbers in the packet.
- **The catch we're watching:** Whether the Salesforce selloff spreads. CNBC: "Salesforce stock sinks 10% on weak earnings and revenue forecast." MarketWatch frames it as "earnings stoke Wall Street's fears about AI growth," and Reuters has "US stock slide suggests rising investor wariness of earnings strength." Friday's jobs report is the next big macro test.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which mostly reflects Wednesday vs Tuesday (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **EZGO** +329.03% ($30.2M, SEC-derived): "EZGO Technologies Announces Closing of US$825,000 Private Placement"
- **VGAS** +209.37% (cap null): "Verde Clean Fuels, Inc. Announces Special Cash Dividend"
- **RETO** +176.94% ($1.34B, SEC-derived): "ReTo Eco-Solutions Reports First Half 2026 Financial Results"
- **TWG** +146.84% ($218.4M, SEC-derived): "Top Wealth Group Regains Compliance with Nasdaq Minimum Bid Price Requirement"
- **JEM** +127.66% ($841.3M, SEC-derived): "707 Cayman Holdings Signs MOU with Precious Choice Global for AI Infrastructure Evaluation"
- **BFRG** +59.07% ($63.9M, SEC-derived): "BullFrog AI Holdings Announces 1-for-10 Reverse Stock Split"
- **SXTP** +53.94% ($17.4M, SEC-derived): "60 Degrees Pharmaceuticals Announces 1-for-7 Reverse Stock Split"
- **NCTY** +47.85% ($14.11B, SEC-derived): "The9 Limited Reschedules Annual General Meeting to December 24, 2026"
- **GOVX** +43.51% ($2.2M, SEC-derived): "Robert T. McNally Resigns from GeoVax Labs, Inc. Board of Directors"
- **RIBBU** -42.91% ($181.2M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **LAES** +35.59% ($576.5M, SEC-derived): "SEALSQ Issues Assessment of Anthropic Research on Lattice-Based Cryptography"
- **MPU** +35.33% ($320.2M, SEC-derived): "Mega Matrix Inc. Experiences Trading Halt"
- **GENVR** +34.71% ($2.34B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **TVGN** +28.41% ($633.2M, SEC-derived): "Purcell & Lefkowitz LLP Announces Shareholder Investigation of Tevogen Bio Holdings Inc."
- **RMTX** +27.9% ($113.0M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **FBYDP** +27.73% (cap null): no headline in the packet (`catalyst_found: false`)
- **GIBO** -25.6% (cap null): "GIBO Holdings Limited Subject to Volatility Trading Halt"
- **RDNW** -23.45% ($7.6M, SEC-derived): "DA Davidson Lowers Price Target for RideNow Group"
- **F** -6.82% ($42.75B, SEC-derived): "Ford Recalls Over 704,000 SUVs Over Carbon Monoxide Leak Risk"
- **SNDK** -4.11% ($12.80B, SEC-derived): "SanDisk Shares Decline Amid First Monthly Drop in NAND Flash Contract Prices in Nearly Two Years"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`. The only up-gappers over $1B are RETO, NCTY and GENVR, and all three sit at or under their prior-day high: RETO 30.99 vs 34.96, NCTY 3.09 vs 3.12, GENVR 3.95 vs 4.14. All three also have null RVOL. The two big caps, F and SNDK, are gapping down. And with intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

| Ticker | Catalyst | Trend context | Idea | Second-brain check | Conviction |
|---|---|---|---|---|---|
| JEM | "707 Cayman Holdings Signs MOU with Precious Choice Global for AI Infrastructure Evaluation." News, no earnings. Theme: an AI infrastructure MOU. | Price 31.94 (stand-in open) vs prior-day high 27.48: above. vs 200-day SMA 2.63: miles above. | Watch only. If it holds above 27.48 after the real open, it's a name to build a plan around. Swing management isn't built yet, so no stop, target or size. | Single-brain run. | 🔴 |

**JEM is flagged suspect. 🔴 overrides the normal scoring.** Trigger fired: market cap is $841,299,600 (SEC-derived), under the $2B line. It only just clears the $800M swing floor, and that's because the price ran: yesterday's packet had it at $369.6M. Other reasons this is a watch-only name:

- The catalyst is an MOU "for AI Infrastructure Evaluation," not a deal. That's about as soft as news gets.
- The rest of the headline set is ugly: "707 Cayman Holdings Limited (JEM) Subject to Volatility Trading Halt," "707 Cayman Holdings Limited Terminates Proposed Acquisition of Crucial Innovation Inc.," and "707 Cayman Holdings Ltd. Files Form F-1/A Amendment." An F-1/A on a stock that's up this much is worth watching for a share sale. The packet doesn't say an offering is coming, so this is a flag, not a fact.
- The gap math doesn't line up. `prev_close` is 14.03 but `prior_close` is 26.93. Against 26.93 the move is about +18.6%, not +127.66%.
- Liquidity is thin. 20-day average volume is 32,968, and `volume` and `rvol` are null.

## Market Trends of the Day

Earnings are the story, and software is splitting. Snowflake up, Salesforce down. MarketWatch: "Snowflake's stock pops as blowout sales forecast outweighs earnings miss," with product-revenue growth accelerating "for a fourth straight quarter." On the other side, CNBC: "Salesforce stock sinks 10% on weak earnings and revenue forecast," MarketWatch: "Salesforce's stock sinks as earnings stoke Wall Street's fears about AI growth," and Nasdaq: "Salesforce Beat Earnings. Wall Street Still Isn't Buying It." So the market is rewarding forward growth and punishing a slowdown guide, even on a beat.

Second theme: encryption and security. MarketWatch: "Cybersecurity stocks jump, bitcoin slumps, after Big Tech warns of encryption dangers," saying Anthropic, Microsoft and OpenAI warned organizations to "beef up security now." That lines up with LAES (+35.59%) and its headline "SEALSQ Issues Assessment of Anthropic Research on Lattice-Based Cryptography." LAES is a post-quantum security name, but it's $576.5M cap, so it's off both lists.

The broader mood is cautious. Reuters: "US stock slide suggests rising investor wariness of earnings strength." Morningstar: "Why Has the US Stock Market Gotten so Volatile?" Energy is in the mix too, GIS Reports: "Energy markets adapt to the Hormuz shock." No oil price in the packet to go with it. Buffett coverage continues but has turned into personal-finance pieces, not market-moving news.

The memory trade is cooling. SNDK's lead headline: "SanDisk Shares Decline Amid First Monthly Drop in NAND Flash Contract Prices in Nearly Two Years." That fits QQQ being the weakest proxy on Wednesday.

The gapper list itself is almost all micro-cap reverse-split and halt churn. Not a sector story.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Tuesday). These read as Wednesday's close, not this morning's futures:

- SPY 738.85 (prev 739.16), -0.04%
- DIA 512.63 (prev 509.23), +0.67%
- QQQ 666.21 (prev 670.16), -0.59%
- IWM 276.94 (prev 275.54), +0.51%

Rotation day on Wednesday: Dow and small caps up, Nasdaq down. VIX, 10Y, 3M, WTI and DXY are all null, so there's no volatility, rate, oil or dollar read.

Cap-qualified names vs prior-day high and the 200-day SMA (no VWAP or HOD, intraday data was unavailable):

- JEM 31.94: above its prior-day high of 27.48, far above its 200-day of 2.63. The only name through its prior high.
- RETO 30.99: under its prior-day high of 34.96. 200-day of 2.03 against a 30.99 price, with 8-to-1 and 20-to-1 consolidations in the headlines. Split-distorted.
- NCTY 3.09: under its prior-day high of 3.12, under its 200-day of 4.56.
- GENVR 3.95: under its prior-day high of 4.14, above its 200-day of 1.92.
- F 11.47: down 6.82%, closed well under its prior-day high of 12.31 and under its 200-day of 13.15.
- SNDK 89.99: down 4.11%, under its prior-day high of 92.73. The 200-day SMA of 1265.13 doesn't fit the price. Bad data again, ignore it.

On volume: daily bars are Alpaca IEX, a subset of the tape. The RVOL figures that did come through (TWG 3800.39, EZGO 3748.47, VGAS 1385.5, LAES 157.85, SNDK 95.81, F 38.89) look like a full session against a 20-day average. Don't read those multiples literally.

## Economic Data, Rates and the Fed

The econ calendar loaded (USD, high impact only). **Nothing for today (2026-12-03).**

**Tomorrow (2026-12-04) is jobs day,** all at 8:30 AM ET:

- Non-Farm Employment Change: forecast 92K, previous 165K
- Unemployment Rate: forecast 4.1%, previous 4.1%
- Average Hourly Earnings m/m: forecast 0.3%, previous 0.4%

The forecast calls for a sharp slowdown in hiring and cooler wage growth. With 10Y and 3M both null, there's no rates read from the packet to say how much of that is priced in. Expect positioning into the print today.

## Coming Up

- **Tomorrow's events:** jobs report at 8:30 AM ET. Non-Farm Employment Change (forecast 92K, previous 165K), Unemployment Rate (forecast 4.1%, previous 4.1%), Average Hourly Earnings m/m (forecast 0.3%, previous 0.4%).
- **Earnings:** `next_earnings_date` is null for all 20 gappers, and the packet has no market-wide earnings calendar. Snowflake and Salesforce already reported (per the headlines above).

## Skips and Traps

- **The whole list, as a premise:** most of these are Wednesday's moves vs Tuesday, not this morning's gaps. JEM is the exception.
- **JEM** +127.66%: on the swing list by the rules, but 🔴 suspect. See the swing section.
- **TVGN** +28.41%: up on "Purcell & Lefkowitz LLP Announces Shareholder Investigation of Tevogen Bio Holdings Inc." Up on bad news, $633.2M cap, 20-day average volume of 658. Trap.
- **F** -6.82%: down on "Ford Recalls Over 704,000 SUVs Over Carbon Monoxide Leak Risk," plus "Ford to End Vehicle Production at Cologne Niehl Plant in June 2028." Under its prior high and 200-day. Not a long.
- **SNDK** -4.11%: NAND contract prices dropped for the first time in nearly two years. Under its prior-day high. 200-day field is broken. Not a long today.
- **RETO** +176.94%: $1.34B cap, but `prev_close` 11.19 vs `prior_close` 31.4, next to "Announces 8-to-1 Share Consolidation," "Announces 20-to-1 Reverse Stock Split" and "Experiences Multiple Trading Halts." The gap is a split artifact. 20-day average volume of 13,734. Skip.
- **NCTY** +47.85%: the $14.11B SEC-derived cap at a $3.09 price, with a 20-day average volume of 1,395, doesn't look right. Lead headline is a rescheduled AGM. Under its prior-day high and 200-day. Skip.
- **GENVR** +34.71%: $2.34B cap but no catalyst found, and a 20-day average volume of 2,244. Skip.
- **LAES** +35.59%: real theme (post-quantum security after the Big Tech encryption warning), but $576.5M cap is under both floors and it's under its prior-day high (3.01 vs 3.06). Skip for the lists.
- **EZGO** +329.03%, **BFRG** +59.07%, **SXTP** +53.94%, **GOVX** +43.51%, **MPU** +35.33%, **GIBO** -25.6%: reverse splits or share consolidations in every one of their headline sets, so the gap math is distorted. EZGO also closed a US$825,000 private placement. MPU and GIBO have trading halts. GOVX ($2.2M) has a board resignation and an interim CEO. Skip all six.
- **TWG** +146.84%: $218.4M cap, a 1-for-100 consolidation, and the lead headline is just regaining bid-price compliance. Skip.
- **VGAS** +209.37%: null cap. Special cash dividend headline. 20-day average volume of 79,880. Skip.
- **RDNW** -23.45%: $7.6M cap, DA Davidson cut its price target. Skip.
- **RIBBU**, **RMTX**, **FBYDP**: no catalyst found. RIBBU is SPAC units with a 20-day average volume of 20. FBYDP has a null cap and a 20-day average volume of 5. RMTX's 20-day average volume is 554. Skip all three.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
