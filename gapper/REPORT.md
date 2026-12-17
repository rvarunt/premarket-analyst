# Premarket Report: December 17, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**Read this first: for the large caps, the gaps are Wednesday's move, not this morning's.** The packet says "Scan run 2026-12-17 07:07 EST (premarket)." But `price` equals `prior_close` (or sits within half a cent) for SNDK 91.97, WULF 10.055 vs 10.05, RKLB 53.785 vs 53.78, INTC 53.535 vs 53.53 and PFE 25.47. The index proxies' `prev_close` (SPY 688.52, QQQ 626.38) matches the `last` values from yesterday's packet. So the gap column for those names is Wednesday's close vs Tuesday's close. Reads on this morning come from headlines only.

**Data gaps.** The scan logged 97 requests that failed even after retries. Yahoo was rate-limited and Yahoo's news host was blocked by the network proxy, so ticker headlines are from Alpaca news only (all via fiscal.ai, no timestamps). Intraday data is `unavailable` for all 20 gappers, so VWAP, HOD, LOD and premarket high are null across the board. `today_open` and `next_earnings_date` are null for all 20. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for FBYD, JBLG, CBRG, CBRX and CBRZ. `rvol` is null for 15 of 20. On most micro-caps, `prev_close` doesn't match `prior_close` (SKIL 1.78 vs 3.64, WLDSW 104.58 vs 23.7, FRSX 5.09 vs 4.78, CCOI 2.46 vs 3.36), so their gap numbers likely span more than one day. SNDK's 200-day SMA (1238.27 against a 91.97 price) still looks broken. The econ calendar came back with zero high-impact USD events for both today and tomorrow, with an empty note, so there's no way to tell from the packet whether that's a quiet calendar or a silent fetch gap.

## Summary

- **The tape in one line:** Wednesday was a bounce led by tech. QQQ +2.02%, SPY +1.10%, IWM +0.73%, DIA +0.44%. Overnight, Al Jazeera via Google News: "Asian stock markets climb amid renewed faith in AI boom." No futures numbers in the packet.
- **The catch we're watching:** Whether the AI bounce has legs against the credit worry. MarketWatch's hedge-fund founder piece says "the AI debt market is 'shaky,'" and JPMorgan strategists say "The stock market is pricing in almost double the recession risk that Wall Street economists see."
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Wednesday vs Tuesday for the large caps (see the warning above). Market cap in parentheses. The headline is the first one the packet lists for each ticker.

- **SKIL** +105.06% ($33.5M, SEC-derived): "Skillsoft Reports Financial Results for the Third Quarter of Fiscal 2027"
- **WLDSW** +88.83% ($569.3M, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **MB** +71.90% ($90.2M, SEC-derived): "Mediobanca Acts as Advisor to EssilorLuxottica in Giorgio Armani Stake Acquisition"
- **GVAI** +51.55% ($49.6M, SEC-derived): "GoodVision AI Begins Trading on the Nasdaq Stock Exchange"
- **HCAI** +47.37% ($109.2M, SEC-derived): "Huachen AI Parking Announces US$27.66M Overseas Structural Steel Supply Agreement"
- **FBYD** +43.07% (cap null): "Falcon's Beyond Global, Inc. Scheduled for Forward Stock Split"
- **JBLG** +40.98% (cap null): no headline in the packet (`catalyst_found: false`)
- **NWGL** -37.07% ($431.7M, SEC-derived): "CL Workshop Group Announces Ecozen as Operations and Management Headquarters"
- **CCOI** +36.66% ($171.8M, SEC-derived): "Form 4 Filing by Henry W. Kilmer"
- **NEWTO** +36.38% ($1.02B, SEC-derived): no headline in the packet (`catalyst_found: false`)
- **CBRG** +34.55% (cap null): no headline in the packet (`catalyst_found: false`)
- **CBRX** +33.98% (cap null): no headline in the packet (`catalyst_found: false`)
- **CUVL** -33.91% ($172.0M, SEC-derived): "Clinuvel Pharmaceuticals' Vitiligo Trial Shows No Significant Improvement"
- **CBRZ** -33.82% (cap null): no headline in the packet (`catalyst_found: false`)
- **FRSX** +33.40% ($954.9M, SEC-derived): "Foresight Receives Firm Purchase Order for First Commercial Production Batch of Smart City Systems in Japan"
- **SNDK** +11.84% ($13.09B, SEC-derived): "Bernstein Adjusts Price Target on Sandisk Corporation to $160 From $375"
- **WULF** +9.53% ($5.04B, SEC-derived): "TeraWulf Completes 168 MW AI Data Center Expansion at Lake Mariner"
- **RKLB** -5.69% ($33.99B, SEC-derived): "Rocket Lab Receives FCC Approval for Acquisition of Iridium Communications"
- **INTC** +4.32% ($284.54B, SEC-derived): "Intel Selects Bechtel to Complete Fab 62 Facility in Arizona"
- **PFE** -4.21% ($145.18B, SEC-derived): "European Commission Approves Expanded Indication for Pfizer's TALZENNA"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`.

Three up-gappers clear gap, price, cap and RVOL, and all three fail on the prior-day high:

- **INTC** +4.32% ($284.54B, rvol 28.77): 53.535 vs prior high 54.5.
- **SNDK** +11.84% ($13.09B, rvol 49.48): 91.97 vs prior high 92.57.
- **WULF** +9.53% ($5.04B, rvol 17.61): 10.055 vs prior high 10.14.

With intraday levels null across the board, there's no premarket high, HOD or VWAP to build a plan from anyway.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

| Ticker | Catalyst | Trend context | Idea | Second-brain check | Conviction |
|---|---|---|---|---|---|
| FRSX | "Foresight Receives Firm Purchase Order for First Commercial Production Batch of Smart City Systems in Japan." News, no earnings in the packet (`next_earnings_date` is null). Theme: autonomy and smart-city systems moving to a first commercial order. | Open stand-in 6.79 vs prior-day high 4.78 and 200-day SMA 1.59. Clears both on paper. | Watch and build a plan, not a trade. Swing management isn't built yet: no stop, no target, no size. If anything, a starter idea only after real volume shows up and the open holds above 4.78. | Single-brain run. | 🔴 |

**Why FRSX is red, not just yellow:** the data integrity rule fires. Market cap is $954,907,718, under the $2B floor for a non-suspect swing name. That alone makes it 🔴.

The rest of the packet backs up the caution:

- 20-day average volume is 766 shares and `rvol` is null. A $955M company trading a few hundred shares a day doesn't add up.
- The same headline set includes "Foresight Autonomous Receives Nasdaq Delisting Notice and Files Appeal."
- The 200-day SMA of 1.59 against a 6.79 price, next to that delisting notice, could mean a share consolidation the SMA and the SEC share count haven't caught. The packet doesn't confirm a split either way, so treat both the cap and the 200-day as unverified.
- `prev_close` (5.09) and `prior_close` (4.78) disagree, so the 33.40% gap may not be a one-day number.

The only dollar figure in the headlines is a "$1.3 Million Conditional Order." That's an order, not reported revenue, so the revenue trigger doesn't apply here. The cap trigger is enough.

Near-misses that didn't make it:

- **SNDK** +11.84% ($13.09B): 91.97 is 60 cents under the prior-day high of 92.57. Its 200-day (1238.27) looks broken, so that check can't be trusted either way. And the lead headline is a price-target cut from $375 to $160.
- **WULF** +9.53% ($5.04B): 10.055 vs prior high 10.14, and well under the 200-day at 17.48. The set has "Anthropic Agrees to Support TeraWulf Financing for Kentucky Data Center" plus the 168 MW expansion. A bounce in a downtrend.
- **NEWTO** +36.38% ($1.02B): no catalyst, and 20-day average volume is 0.

## Market Trends of the Day

Risk-on bounce after two straight down days, with tech in front. Wednesday's proxies: QQQ +2.02%, SPY +1.10%, IWM +0.73%, DIA +0.44%. The overnight headline agrees: "Asian stock markets climb amid renewed faith in AI boom" (Al Jazeera).

The AI trade is the story both ways. On the bull side, Morningstar: "Broadcom Earnings Review: Strong AI Chip Growth Drives 2027 Guidance Higher." Nasdaq ran "Nvidia Trades for Less Than 8 Times Forward Earnings While Growing Revenue 103%." Yahoo Finance has Brent Thill's "$20 of Earnings Power" case for Oracle. Amazon's Andy Jassy says AWS can become a $1 trillion business, with MarketWatch noting the $220 billion bill attached. In the gappers, SNDK +11.84%, WULF +9.53% and INTC +4.32% all bounced on heavy rvol.

On the bear side: the AI debt market is "shaky," per MarketWatch's hedge-fund founder piece, and "Salesforce's stock could trail its rivals as AI worries turn into financial reality, analyst warns." JPMorgan says the market is pricing in almost double the recession risk economists see, citing "the decline in bank and other cyclical stocks." Reuters: "Emerging markets lose their shine as Fed tests two-year rally."

Biotech is binary this morning. MarketWatch: "Moderna's stock soars as cancer vaccine developed with Merck shows 'encouraging' results in bladder cancer." MRNA isn't in the gapper list, so no levels on it. On the other side, CUVL -33.91% on a failed vitiligo trial, and PFE -4.21% with "Goldman Sachs Adjusts Price Target on Pfizer to $24 From $28" in its set.

The micro-cap list is mostly noise: a de-SPAC, a forward split, ticker collisions and multi-day gaps. More in Skips and Traps.

## Technical Signals for Today

ETF proxy levels from the scan vs each one's `prev_close` (Tuesday). These read as Wednesday's close, not this morning's futures:

- SPY 696.11 (prev 688.52), +1.10%
- DIA 479.62 (prev 477.54), +0.44%
- QQQ 639.02 (prev 626.38), +2.02%
- IWM 258.47 (prev 256.59), +0.73%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth data in the packet. No intraday levels for any gapper.

What the packet does have: INTC (53.535) sits under its prior high of 54.5 and far under its 200-day (88.43). WULF (10.055) is 9 cents under its prior high (10.14) and under its 200-day (17.48). RKLB (53.785) slid under its prior high (56.01) and sits under its 200-day (76.32). PFE (25.47) is under its 200-day (27.1). SNDK's 200-day still looks like a split-adjustment error and shouldn't be used.

## Economic Data, Rates and the Fed

The packet's econ calendar (USD, high impact only) lists no releases for today, 2026-12-17, and none for tomorrow, 2026-12-18. The `note` field is empty, so the packet doesn't say whether the feed failed. Treat it as "nothing listed," not as confirmed quiet.

On the Fed, the only read is Reuters via Google News: "Emerging markets lose their shine as Fed tests two-year rally." The bond-side warning from MarketWatch is that bond investors aren't getting paid enough "given ballooning deficits and sticky inflation." Rates data (10Y, 3M) is null, so there's no read on yields.

## Coming Up

- **Tomorrow's events:** No high-impact USD releases on the calendar for 2026-12-18.
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Market news has Barron's: "Nike Investors Aren't Expecting a Merry Earnings Report." No date or timing in the packet.

## Skips and Traps

**No catalyst, skip:** WLDSW, JBLG, NEWTO, CBRG, CBRX and CBRZ all have `catalyst_found: false`. WLDSW and NEWTO also show a 20-day average volume of 0. JBLG, CBRG, CBRX and CBRZ have no market cap.

**Up on bad news, trap:**

- **CCOI** +36.66%: the set includes "Pomerantz LLP Investigates Cogent Communications Holdings, Inc. for Potential Securities Fraud" and "Wells Fargo Downgrades Cogent Communications to Underweight." Nothing in the set explains a pop. $171.8M cap, and `prev_close` (2.46) vs `prior_close` (3.36) says this gap spans more than one day.
- **SNDK** +11.84%: the lead headline is a Bernstein price-target cut from $375 to $160, plus "SanDisk Director Reports Insider Share Disposal." Already off the lists on the prior-high check, but don't read the bounce as news-driven.

**Other skips:**

- **SKIL** +105.06%: the earnings headline is stale. The set also has "Skillsoft to Report Third Quarter Fiscal 2027 Financial Results on December 9." $33.5M cap, and `prev_close` 1.78 vs `prior_close` 3.64 means this is a multi-day number.
- **MB** +71.90%: four of five headlines are about Mediobanca, not MasterBeef. The only on-ticker one is an AGM results notice. No real catalyst.
- **GVAI** +51.55%: "GoodVision AI and Calisa Acquisition Corp. Announce Completion of Business Combination." A fresh de-SPAC with a 291-share 20-day average. $49.6M cap.
- **HCAI** +47.37%: the $27.66M steel supply deal is real news, but the set also shows a $2.75M registered direct offering. $109.2M cap, 6,990-share average.
- **FBYD** +43.07%: a forward stock split headline, and no market cap.
- **FRSX**: on the swing list but red. See above.
- **INTC**, **WULF**: under prior-day highs and under 200-days. See the near-misses above.
- **NWGL** -37.07%: giving back yesterday's +142.06%. The $200 Million ATM headline is still in the set.
- **CUVL** -33.91%: down on a failed trial. 115-share 20-day average. Untradeable.
- **RKLB** -5.69%, **PFE** -4.21%: down-gappers under their 200-days. No setup.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
