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

## 2026-12-21 update (Mode C)
- `corporate-actions/2026-12-10_GameStop-424B5-ATM_EXTRACT.txt`: GameStop's 424B5 (600M-share at-the-market offering; eBay stake 43.39M shares at Dec 9; proceeds may fund part of a bid's cash). SEC primary.
- `appearances/2026-11-30_CNBC-Squawk-on-the-Street_Iannone.txt`: write-up only, no transcript.
- `press-releases/2026-12-08_Depop-CEO-exit_TRADE-PRESS.txt`: trade press; no eBay release found.
- Price: Yahoo Finance quote page, Dec 21, 2026 4:00 PM EST close $99.05 (previous close $101.08, day range $96.00–$101.13, market cap $43.48B), read in a browser.
- Gaps: no GameStop 13D/A read (the 424B5 carries the stake); the IR events page not checked; holiday-spending commentary is from Zacks/Visa/Mastercard summaries via Finexus, not primary.
