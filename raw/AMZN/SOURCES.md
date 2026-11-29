# AMZN source log (v7 migration, 2026-11-29)

Stored this pass (labelled extracts, R1): press-releases/2026-10-29-Q3-FY2026-results.txt; transcripts/2026-10-29-Q3-FY2026-call-extract.txt; filings/AMZN-10Q-Q3-2026-extract.txt; filings/AMZN-8K-2026-09-08-Mandia.txt; xbrl/AMZN-xbrl.json and xbrl/AMZN-bs.json (data.sec.gov company facts, CIK 1018724).
Method: sec.gov Archives pages 403 to curl but open in the built-in browser; read with document.body.innerText. The Q3 call transcript is the Motley Fool page (cross-checked with MarketBeat highlights); Amazon's IR transcript was not fetched (IR pages 403).

Read but not stored: Yahoo chart API (price $254.12 close Nov 27, 52-week range $196.00-$287.20), StockAnalysis forecast and statistics pages (Nov 25 data), OpenInsider Form 4 screener (180 days), TechCrunch Nov 17 on Anthropic's amended S-1 (Amazon about 14.7% after IPO), search summaries on the 2026 proxy and the Mandia 8-K.

Gaps:
- FY2025 10-K and 2026 DEF 14A: not read in full this pass. Item 1A was not diffed against FY2024 (R10); the Q3 10-Q risk-factor section was not diffed either. CEO pay structure (salary $365,000; the 2021 RSU grant vesting over 2026-2031) comes from the proxy cover plus secondary summaries; the metric table was not read ([2026 proxy](https://s2.q4cdn.com/299287126/files/doc_financials/2026/ar/Amazon-2026-Proxy-Statement.pdf)).
- FY2021-FY2023 net property and equipment (160.3, 186.7, 204.2) and AWS segment operating income for FY2021-FY2023 are from the 10-Ks as recalled, not from the XBRL pull (frames missing); reported FCF for FY2021-FY2024 likewise. Marked in the report as [Derived] from filings.
- Raw 10-K index covers FY2020-FY2024 pointers only; FY2025 10-K and the Q1/Q2 2026 10-Qs were not stored. Q2 figures are from the Q3 release's six-quarter table.
- Appearances (R9): no podcast or conference transcript was fetched; the IR events page 403s. Jassy's and Garman's public statements in the window are covered only through the Oct 29 call. Stated as a gap in the update note.
- Anthropic S-1: read only through TechCrunch (Nov 17); Anthropic IPO date and price not known as of 2026-11-29.
- Short interest: StockAnalysis (101.2M shares, 1.03% of float, +7.2% vs prior month). Form 4 data is from OpenInsider, not XML.
- Q3 stock reaction: closing prices from Yahoo (Oct 28 $254.60, Oct 29 $243.79, Oct 30 $240.35); the call was after the close on Oct 29, so the Oct 29 close is pre-print; the first reaction day was Oct 30 (-1.4%).
