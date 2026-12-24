# Bhanu Order Flow Trading Journal (BOFT)
A standalone mobile-first, local-first journal. No accounts, paid services, third-party scripts, or financial data APIs. No actual performance is preloaded.

## Deploy free on GitHub Pages
1. Create a new public GitHub repository (e.g. BOFTJ), separate from BGFIS.
2. Upload the contents of this folder (not the outer folder) to the main branch.
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
4. Open the Pages URL once online in Safari, then Share → Add to Home Screen.
No trade records are uploaded to the public repository. Never commit JSON backups or screenshots.

## Workflow
Select all 13 observation sections, save every analysis, and log qualified entries/exits. A follow-up creates a fresh observation rather than rewriting an older one. Chart time defaults to current IST and is editable; recorded time is generated on save. Screenshots are compressed to 1800px maximum and saved with the record; unsaved screenshots do not survive reload. Draft selections survive reload. IndexedDB persists records on the browser/device; use full JSON export to transfer and merge across devices. No automatic cloud sync. Browser storage can be evicted. Private browsing is not recommended.

## Rules and limits
BOFT-1.0 is an initial operational interpretation, not proven. Qualification requires aligned VWAP, profile level/reaction, high or normal bar volume, directional bar delta and delta profile, directional footprint evidence, aligned power trades, and a confirmed retest. Missing signals remain journalable; they cannot open a qualified trade. Use paper trading first. No live market feed, broker integration or automated signal detection.
Position sizing caps estimated risk at 1% of entered capital, using stop distance × instrument point value per unit plus estimated round-trip costs per unit. Quantity is rounded down by valid increment. Actual losses can exceed planned risk due to gaps, slippage, fees or leverage. Verify the instrument multiplier/lot increment and capital currency yourself. Entry/exit logging supports a single fill/exit (weighted average prices for multiple fills), no partial exits. Actual costs are total costs in the capital currency.

Validation uses only self-reported closed trades, segregated by mode and cohort. Treat comparisons as exploratory. Freeze definitions, include all eligible observations, use chronological out-of-sample testing, avoid overlapping trades where possible. No claim of edge or authentic exchange data.

## V2 guided analysis
Symbol is the only required text field. Ten steps record VWAP position, slope and test; previous profile/zone; reaction and close; total volume, delta, delta %, CVD; delta profile; absorption, exhaustion and imbalances; sweep and trapped traders; optional retest and power trades; your decision. BOFT-2.0 scores directional coherence as an experimental rule, not a validated prediction. Retest/power trades are optional. Prior V1 records stay in IndexedDB and separate validation cohorts.

Directory snapshot: NSE equity list, Nasdaq Trader US listed/other-listed securities, and MCX contracts from Dhan public instrument master (downloaded 2026-12-24), plus Binance spot exchangeInfo where available and popular symbols; not a complete global exchange directory. Any exact symbol can be typed. MCX/US/NSE order flow requires an authorized feed, not provided by the directory.

Binance public spot snapshots: last price; UTC-session VWAP calculated as sum quote volume / sum base volume for completed 1-minute candles; slope compared with VWAP five completed minutes earlier; last completed chart-timeframe bar volume, base-asset delta (2× taker-buy base volume − total base volume), delta percentage and session CVD; CVD direction is last five completed 1-minute deltas. 20-bar relative volume compares last completed bar to previous 20 bars. Price-near VWAP within 0.05%, flat VWAP threshold 0.01%. Large-trade tilt is the largest 5% of up to 1000 recent aggregate trades, not GoCharting Power Trades. These are snapshots, not guaranteed live execution feeds. Refresh data; outage and missing data are clearly flagged. Footprint, trap and delta profile are manual chart observations, not automatically determined from OHLC.

Optional profile import: CSV with headers timestamp,price,quantity (ISO timestamp or Unix ms). User must confirm complete trade history; current week is developing and previous period coverage is not independently verified. Time zones: UTC crypto, America/New_York US, Asia/Kolkata other markets. Previous session is the last local trading date in the file before today, not an independently verified market calendar. POC is maximum volume at traded price; value area uses adjacent traded price rows until >=70% of total, lower-price tie break; LVNs are up to 3 lowest strict local minima. Results may differ from GoCharting row-size/session settings. No profile values generated without actual trades. No broker integration; exact trade entry/exit fills remain optional separately from the tap-only decision.
