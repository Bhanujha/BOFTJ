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
