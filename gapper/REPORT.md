# Premarket Report: December 25, 2026

*Single-brain pass: Claude only. Second brain not wired in yet.*

> Rules pick the watchlist. The AI judges the quality of the setups. This is not financial advice.

**The US stock market is closed today for Christmas.** Nothing here is tradable this morning. Treat this as a recap of Thursday's half day and a prep sheet for the next session.

**The gaps are Thursday's move, not this morning's.** The packet says "Scan run 2026-12-25 07:10 EST (premarket)." But `price` equals `prior_close` to the penny for seven names (NUCL, CMRC, ONDS, IREN, MSTR, IBIT, USAR), and the ETF proxies' `prev_close` values match the Wednesday levels in yesterday's report. So the gap column is roughly Thursday vs Wednesday, and the "above yesterday's high" check compares Thursday's price to Thursday's own high.

**Data gaps.** The scan logged 82 requests that failed even after retries. Yahoo was rate-limited and its news host was blocked by the network proxy, so ticker headlines come from Alpaca news (labelled fiscal.ai, no dates in the packet, so some may be old). Intraday data is `unavailable` for all 20 gappers: VWAP, HOD, LOD and premarket high are all null. `today_open`, `premarket_volume` and `next_earnings_date` are null for all 20 too. VIX, 10Y, 3M, WTI and the dollar are null. Index levels are ETF proxies (SPY, DIA, QQQ, IWM). Market cap is null for HCAC, LIS, RPGL and MSTR. `rvol` exists for only nine names, and the readings (13.72x to 6,214.49x) look inflated: the average volume comes from the IEX feed, which is only a subset of the full tape. The econ calendar failed during the scan and was filled in afterwards by re-running the scanner's own calendar step.

## Summary

- **The tape in one line:** Thursday was green across the board: DIA +0.87%, SPY +0.76%, QQQ +0.53%, IWM +0.46% (ETF proxies, Thursday vs Wednesday). No futures numbers in the packet.
- **The catch we're watching:** SPWR came back `swing_eligible: true`, and I pulled it. Its 200-day average is broken by a reverse split, so the flag isn't valid. Details in the Swing section.
- **Two-brain verdict:** Single-brain run, no second opinion.

## Pre-Market Gappers

All 20 gappers in the packet. Gap % is `price` vs `prev_close`, which reflects Thursday vs Wednesday (see above). Market cap in parentheses, all SEC-derived. The headline is the first one the packet lists for each ticker.

- **SGLY** +126.74% ($23.7M): "Notice of 2026 Class Action Settlement for Singularity Future Technology Ltd. Securities"
- **XIFR** +95.64% ($1.02B): "XPLR Infrastructure, LP Enters Definitive Merger Agreement with Ares Management"
- **NUCL** +48.12% ($105.1M): "Eagle Nuclear Energy Corp. Added to Russell Microcap Index"
- **HCAC** +33.79% (cap null): "REEcycle Holdings Achieves First Rare Earth Oxide Production Milestone"
- **JUNS** +32.99% ($5.2M): "PharmAla Biotech Terminates License Agreement with Jupiter Neurosciences"
- **SPWR** +28.62% ($1.50B, suspect): "Santa Clara University Selects SunPower Monolith Technology for Campus Facilities Building"
- **FLD** +28.1% ($539.6M): "Fold Holdings, Inc. Announces 1-for-25 Reverse Stock Split"
- **CMRC** +28.0% ($346.7M): "Halper Sadeh LLC Investigates Acquisition of Commerce.com, Inc."
- **LBGJ** +26.99% ($98.8M): "Li Bang International Corporation Inc. Announces Results of September 2026 Extraordinary General Meeting"
- **WLDSW** -26.82% ($407.1M): no headline in the packet (`catalyst_found: false`)
- **KXIN** +25.54% ($31.8M): "Kaixin Holdings Announces Acquisition of Shizong County Yida Natural Gas Co., Ltd."
- **LIS** +25.16% (cap null): "LIS Technologies Inc. Receives NRC Exemption for Early Environmental Report Submission"
- **RPGL** -23.79% (cap null): "Republic Power Group Limited Receives NASDAQ Notice Regarding Late Filing of Form 20-F"
- **CLRO** -19.67% ($11.7M): no headline in the packet (`catalyst_found: false`)
- **WTGUU** -19.21% ($20.6M): no headline in the packet (`catalyst_found: false`)
- **ONDS** +9.77% ($2.95B): "Ondas Inc. Awarded €55 Million Contract for Special Mission Aircraft Systems"
- **IREN** +8.62% ($4.91B): "Blue Owl Managed Funds Lead $2.4 Billion AI Factory Financing for IREN"
- **MSTR** +7.17% (cap null): "Strategy Inc. Announces Ex-Dividend Date for Preferred Stock"
- **IBIT** +5.25% ($40.27B): no headline in the packet (`catalyst_found: false`)
- **USAR** +5.0% ($807.8M): "USA Rare Earth Shares Decline Following U.S.-China Trade Truce Extension"

## Day Trading Watchlist

The bar is Trend Join Long: gap > 3%, price > $3, market cap > $1B, premarket RVOL > 1.5, and price already breaking above yesterday's high.

No names cleared the day-trading bar today. Every gapper is `day_eligible: false`, and there's no session to trade anyway.

Three near-misses. Each clears gap, price, cap and RVOL as reported, and misses only on yesterday's high:

- **XIFR** 10.78 vs a 10.86 high (8 cents short). This is a buyout, not a momentum setup.
- **ONDS** 5.17 vs a 5.28 high (11 cents short)
- **IREN** 13.74 vs a 13.95 high (21 cents short)

These are Thursday's prices against Thursday's highs, so that check can hardly pass. Look again with live quotes when the market reopens.

## Swing Watchlist

The bar is: gap >= 8%, price > $3, open above yesterday's high, open above the 200-day SMA, market cap >= $800M, and a real catalyst (earnings on the gap day, or news with no earnings). Before 9:30 the scanner uses the current price as a stand-in for the open.

No names on the list today. One came back `swing_eligible: true`, and I pulled it:

- **SPWR** 7.19, +28.62%. Two problems:
  - **The flag isn't valid.** The packet has the 200-day SMA at 1.12 against a 7.19 price. A separate check of the price feed, outside the packet, confirmed a recent reverse split that the scanner doesn't adjust for. Adjusted, the stock is below its 200-day and fails the rule. The $1.50B cap is suspect for the same reason.
  - **The news doesn't back the pop.** The one weighty headline is bad: "SunPower Receives Nasdaq Deficiency Notice for Delayed Q3 2026 Filing." The rest is a campus install, an office install, a new accounting chief and a China unit.
  - Even at face value it would be an automatic 🔴, with a cap under $2B.

Two near-misses:

- **XIFR** 10.78, +95.64%: has the merger headline, a $1.02B cap, and sits above its 200-day (10.29). Misses only on the 10.86 high. Under $2B, it would be an automatic 🔴.
- **LIS** 9.825, +25.16%: above both its prior high (9.71) and its 200-day (9.44), with an NRC exemption headline. Market cap is null, so the flag can't come back true.

## Market Trends of the Day

Bitcoin-linked names had a good Thursday. IBIT gained 5.25%, MSTR 7.17% and IREN 8.62%. The packet has no crypto prices and no headline that explains the move. IREN also has its own story in AI financing.

Deals showed up too. XIFR nearly doubled with an Ares Management merger agreement in its headlines, and CMRC rose 28% with "Commerce.com, Inc. to be Acquired by Haveli Investments for $380 Million."

AI power is the one theme with fresh press behind it. MarketWatch: "SpaceX’s big spending is key to revving power stocks once more, according to Jefferies analysts."

Overseas, AFP has "Asian markets mixed as US-China trade truce offsets chip tensions." The rest of the feed is holiday filler.

## Technical Signals for Today

ETF proxy levels vs each one's `prev_close` (Wednesday). These read as Thursday's close:

- SPY 740.08 (prev 734.48), +0.76%
- DIA 504.51 (prev 500.17), +0.87%
- QQQ 680.77 (prev 677.21), +0.53%
- IWM 268.02 (prev 266.80), +0.46%

VIX, 10Y, 3M, WTI and the dollar all came back null. No breadth figures. No intraday levels for any gapper.

All five most-actives names are still below their 200-day: ONDS 5.17 vs 7.88, IREN 13.74 vs 38.50, MSTR 65.79 vs 124.30, IBIT 28.08 vs 39.74, USAR 6.09 vs 16.25. These are bounces inside downtrends.

Don't trust the 200-day averages on SPWR (1.12 vs a 7.19 price), FLD (0.79 vs 9.80), SGLY (1.26 vs 4.24), JUNS (1.56 vs 3.91) or LBGJ (1.61 vs 5.27). FLD, SGLY, JUNS and LBGJ all have reverse split headlines in the packet, so their history probably isn't split-adjusted either.

## Economic Data, Rates and the Fed

Nothing listed for today, Friday, 2026-12-25 (USD, high impact only). Rates data (10Y, 3M) is null and there's no Fed news in the packet.

## Coming Up

- **Tomorrow's events (Saturday, 2026-12-26):** Weekend. Nothing on the packet's calendar, which only covers today and tomorrow, so there's no read on next week's data.
- **Next session:** Monday, December 28.
- **Earnings:** `next_earnings_date` is null for all 20 gappers. Nothing to list.

## Skips and Traps

**No catalyst, skip:** WLDSW, CLRO, WTGUU and IBIT all have `catalyst_found: false`.

- WLDSW's numbers don't agree with each other: price 141.20 vs a 23.70 prior close, with zero average volume. Ignore it.
- WTGUU also shows zero average volume.

**Up on bad news, trap:**

- **SPWR** +28.62%: a Nasdaq deficiency notice over a late Q3 filing, plus a broken flag. See the Swing section.
- **SGLY** +126.74%: a class action settlement, a 1-for-14 reverse split and a $5.0 million registered direct offering. There are data center and development agreements in there too, but it closed well under its 5.68 high.
- **JUNS** +32.99%: a terminated license, a 1-for-75 reverse split and a $2.0 million registered direct offering. $5.2M cap.
- **USAR** +5.0%: the lead headline says the shares declined, and another is a $300 million registered direct offering. A director's $2.796 million share purchase is the one good item. 8 cents under yesterday's high.

**Buyouts, skip:**

- **XIFR** and **CMRC**: once a deal is announced, price usually pins near the offer. That's a merger-arb trade, not a gap trade. The packet doesn't give XIFR's deal price, so there's no way to judge what's left in it.

**Other skips:**

- **ONDS** +9.77%: real contracts in the headlines, but also "Aston Martin Aramco Formula One Team Terminates Sponsorship with Ondas." Mixed.
- **IREN** +8.62%: the best headline set of the bunch, but far below its 200-day and under Thursday's high.
- **MSTR** +7.17%: a routine dividend date and a bitcoin purchase, plus the CFO stepping down. Cap is null, so it can't qualify either way.
- **NUCL** +48.12%: an index add and a $500,000 bridge loan don't explain 48%. The EagleOne Metals headline in its set looks like a different company.
- **HCAC** +33.79%: a pre-merger SPAC averaging 482 shares a day.
- **FLD** +28.1%: the lead headline is a 1-for-25 reverse split.
- **LBGJ** +26.99%: repeated reverse splits, 317-share average volume.
- **KXIN** +25.54%: an acquisition headline, but also a 1-for-30 reverse split and a $296M mixed shelf. 2,677-share average volume.
- **LIS** +25.16%: recent IPO, 15,459-share average volume, cap unknown.
- **RPGL** -23.79%: late filing notice and serial reverse splits. 440-share average volume.

## Where the Two Brains Landed

Single-brain run, second brain not wired in yet.

---

**Conviction key:** 🟢 high conviction &nbsp;&nbsp; 🟡 mixed signals, size down &nbsp;&nbsp; 🔴 low conviction, watch only
