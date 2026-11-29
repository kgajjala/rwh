# DELL raw sources and gaps (migration to v7, 2026-11-29)

www.sec.gov and investors.delltechnologies.com return 403 to scripted fetches. data.sec.gov JSON works. Filing text came from WebFetch (summaries) and the built-in browser (verbatim transcripts). Extracts are labelled.

## Stored
- `xbrl/annual.json`: SEC company-facts annual series, CIK 1571996 (frames labelled by calendar year of fiscal-year end: 2025 = fiscal 2026, ended Jan 30, 2026).
- `press-releases/2026-11-24_Q3FY27_release_extract.txt`: Q3 FY27 EX-99.1 (WebFetch summary of [the release](https://www.sec.gov/Archives/edgar/data/0001571996/000157199626000050/exhibit991earnings8kq3fy27.htm)).
- `press-releases/2026-09-01_Q2FY27_release_extract.txt`: Q2 FY27 EX-99.1 (WebFetch summary of [the release](https://www.sec.gov/Archives/edgar/data/0001571996/000157199626000039/exhibit991earnings8kq2fy27.htm)).
- `transcripts/2026-11-24-Q3-FY2027-transcript_EXTRACT.txt`: verbatim passages from the full Q3 call, read in the browser from [StockAnalysis/Quartr](https://stockanalysis.com/stocks/dell/transcripts/742337-q3-2027/).
- `appearances/2026-09-09_Goldman-Communacopia_MichaelDell_EXTRACT.txt`: Michael Dell at Goldman Sachs Communacopia, from [StockAnalysis/Quartr](https://stockanalysis.com/stocks/dell/transcripts/739640-goldman-sachs-communacopia-technology-conference-2026/).
- Prior filings and letter summaries from the earlier ingest remain in `filings/` and `shareholder-letters/`.

## Gaps (not fabricated)
- **Q3 FY27 10-Q** not yet filed at 2026-11-29 (the Q2 10-Q was filed Sep 8). Balance-sheet figures come from the release.
- **DEF 14A (May 15, 2026) CD&A**: WebFetch returned the proxy only to the start of the compensation section; incentive metrics, weights, CEO pay and say-on-pay result were not read. The incentive table says so.
- **FY2026 10-K Item 1A, Item 7, debt maturity note**: not read in this refresh; the risks table uses the Q3 call, the releases and the prior page's filtered list; nearest maturity and interest coverage are shown n/d.
- **Q2 FY27 call, Q1 FY27 call, Citi (Sep 10) and Six Five (Aug 25) appearances, AGM (Jun 25)**: transcripts exist on StockAnalysis but were not read. Q2 figures come from the release and trade-press accounts (Next Platform, Network World) surfaced by search.
- **Letters**: only the FY2025 open letter (prior ingest) is stored; FY2022 to FY2024 letters and the FY2026 letter (in the ARS, [d341553dars.pdf](https://www.sec.gov/Archives/edgar/data/0001571996/000119312526226755/d341553dars.pdf)) not read.
- **Form 4 / insider data**: OpenInsider and MarketBeat blocked or failed; no 90-day insider read. StockAnalysis shows 47.08% insider ownership.
- **Segment history FY2022 to FY2025** by AI/traditional/storage not stored; FY2026 segment figures are derived from nine-month comparatives in the Q3 release plus Q4 FY26 figures from trade press (Q4 ISG $19.6B, AI $9.0B, CSG $13.5B).
- Price: Yahoo/StockAnalysis show $316.96 "at close" timestamped 1:00 PM EST Nov 27, 2026 (shortened session after Thanksgiving). Dollar prices for earlier dates in the update note are the dividend-adjusted series from `scripts/prices.py` scaled to the Nov 28, 2025 base, so they can differ from raw closes by under 1%.
- Reasons for the Oct 30 and Nov 5 drops (about -11% and -15%) were not identified in primary sources; the note says so.
