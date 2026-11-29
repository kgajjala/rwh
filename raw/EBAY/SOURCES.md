# EBAY raw sources and gaps (migration to v7, 2026-11-29)

www.sec.gov and investors.ebayinc.com return 403 to scripted fetches. data.sec.gov JSON works; the built-in browser can read www.sec.gov pages and Form 4 XML. Extracts are labelled.

## Stored
- `xbrl/annual.json`: SEC company-facts annual series, CIK 1065088.
- `press-releases/2026-10-28_Q3-2026-results_EXTRACT.txt`: Q3 2026 release, via a Finviz copy (WebFetch summary) of [the 8-K Ex-99.1](https://www.sec.gov/Archives/edgar/data/1065088/000106508826000209/exhibit991erebayq32026.htm).
- `press-releases/2026-10-22_8-K_restructuring-and-Q3-preannouncement_EXTRACT.txt`: [Oct 22 8-K](https://www.sec.gov/Archives/edgar/data/1065088/000106508826000205/ebay-20261020.htm) (WebFetch summary).
- `transcripts/2026-10-28_Q3-2026-call_EXTRACT.txt`: verbatim prepared remarks from [Benzinga](https://www.benzinga.com/news/26/10/62680567/ebay-q3-2026-earnings-call-transcript), read in the browser.
- `filings/2026-Q3_Form4-sweep_EXTRACT.txt`: 25 Form 4s, Aug 4 to Nov 25.
- Earlier files (Q2 release, Fortune interview, GameStop timeline, annual meeting) from the prior page.

## Gaps (not fabricated)
- **Q&A of the Q3 call**: the Benzinga transcript carries prepared remarks only. Analyst questions come from a trade-press summary (Value Added Resource); not verbatim.
- **Q3 10-Q**: WebFetch cut off in Note 7. Risk-factor changes, debt maturities, remaining authorization and legal proceedings were not read; Depop purchase accounting, equity investments and share counts were. Risk table is built from the FY2025 10-K items on the prior page plus the release and call.
- **Q3 earnings-release exhibit directly**: summary via a Finviz copy, not the SEC exhibit.
- **DEF 14A (2026) CD&A**: not read in this refresh; incentive table carries what is known from the prior page and says n/d for the metrics.
- **Letters**: eBay files no shareholder letter (Pattern C; see `shareholder-letters/PATTERN_C_NOTE.md`).
- **Appearances**: a sweep for Iannone or Alford interviews between Sep 7 and Nov 29 found none beyond the Q3 call; the IR events page was not retrievable. Treat as "none found", not "none".
- **Invested-capital history**: XBRL has no cash and long-term-investment series for 2023 to 2025 and no debt total for 2024 to 2025 (principal only). ROIC is computed for the Sep 30, 2026 balance sheet only; earlier years n/d.
- **GameStop**: no 13D/A after July 17 found in the SEC filing list through Nov 27; Cohen's current intent is unknown.
- **Why the stock fell 11% from the Nov 5 high**: no cause identified in primary sources; the note says so. Also the Oct 15 +5.2% day.
- **Short interest** from StockAnalysis (13.58M shares, Nov 2026); no second source.
- Price: StockAnalysis and Yahoo chart API show $113.33 at the 1:00 PM EST close on Nov 27, 2026 (shortened session after Thanksgiving); after-hours $113.52.
