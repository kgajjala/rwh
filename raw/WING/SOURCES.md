# WING — Raw Source Index

This index records primary sources fetched / referenced during the v2.9 retrofit (2026-04-26). Several SEC EDGAR direct fetches were rate-limited (HTTP 403/503); URLs are recorded as `[link pending]` for next pass.

## 10-K Filings (last 5 fiscal years)

| Fiscal Year | Period End | Filed | Accession # | URL |
|---|---|---|---|---|
| FY2025 | 2025-12-27 | 2026-02-18 | 0001636222-26-000008 | [SEC EDGAR](https://www.sec.gov/Archives/edgar/data/1636222/000163622226000008/wing-20251227.htm) (rate-limited, [link pending]) |
| FY2024 | 2024-12-28 | 2025-02 | 0001636222-25-000008 | [SEC EDGAR](https://www.sec.gov/Archives/edgar/data/1636222/000163622225000008/wing-20241228.htm) (rate-limited, [link pending]) |
| FY2023 | 2023-12-30 | 2024-02 | — | [link pending] |
| FY2022 | 2022-12-31 | 2023-02 | — | [link pending] |
| FY2021 | 2021-12-25 | 2022-02 | — | [link pending] |

## Shareholder Letters (Pattern C — annual report front matter)

| Fiscal Year | Source | Status |
|---|---|---|
| FY2025 | [2025 Annual Report PDF](https://ir.wingstop.com/wp-content/uploads/2026/04/2025-Annual-Report.pdf) | Fetched (5.3MB binary; CEO letter front matter not text-extractable; quotes pulled from earnings call + press release as fallback) |
| FY2021–FY2024 | Wingstop annual reports archive | Available on IR site but PDFs are non-text-extractable; treating as Pattern C with proxy/earnings-call fallback per Rule #19 |

**Gap log**: WING is a Pattern C company with no traditional standalone CEO shareholder letter. Front-matter "letter from CEO" exists in annual reports but is brief. Primary management synthesis pulled from (a) earnings call transcripts, (b) DEF 14A introductory matter, (c) press release management commentary across the 5-year window.

## Recent Earnings

- **Q4 2025 / FY2025 results** — released 2026-02-18; [Wingstop IR](https://ir.wingstop.com/wingstop-inc-reports-fourth-quarter-and-fiscal-year-2025-financial-results/); [Motley Fool transcript](https://www.fool.com/earnings/call-transcripts/2026/04/21/wingstop-wing-q4-2025-earnings-call-transcript/)
- **Q1 2026** — scheduled 2026-04-29 ([StockTitan](https://www.stocktitan.net/news/WING/wingstop-inc-to-announce-fiscal-first-quarter-2026-financial-results-2wdwdx66t0ij.html))

## Aggregator References

- [Yahoo Finance](https://finance.yahoo.com/quote/WING)
- [stockanalysis.com — WING forecast](https://stockanalysis.com/stocks/wing/forecast/)
- [Fintel — WING short interest](https://fintel.io/ss/us/wing)
- [MarketBeat — WING](https://www.marketbeat.com/stocks/NASDAQ/WING/)

---

## Addendum 2026-11-29 (v7 migration, Workflow A; window 2026-05-01 to 2026-11-29)

Fetched by the built-in browser (www.sec.gov blocks scripts) and data.sec.gov JSON; extracts are labelled and stored beside this file.

| Document | Where | Status |
|---|---|---|
| Q3 FY2026 release (8-K Ex-99.1, 2026-10-28) | filings/2026-10-28_8-K_Q3-2026-release_extract.txt | Read in full; tables extracted |
| Q3 FY2026 10-Q | filings/2026-10-28_10-Q-Q3-2026_extract.txt | MD&A liquidity, segment note, debt, repurchases read; Item 1A refers back to the FY2025 10-K |
| Q2 FY2026 release (8-K Ex-99.1, 2026-07-29) | filings/2026-07-29_8-K_Q2-2026-release_extract.txt | Read; Q2 10-Q not read [gap] |
| Q1 FY2026 10-Q (2026-04-29) | not re-read | The Q1 figures come from raw/WING/press-releases/2026-04-29_Q1-2026-results-notes.md (secondary aggregators) and the 10-Q YTD columns [gap: no primary Q1 release read] |
| 2026 DEF 14A (2026-04-02) | filings/2026-04-02_DEF-14A_extract.txt | CD&A metrics, retention award, summary compensation table read |
| 8-Ks Aug 6, Aug 25, May 22 (director, officer departure, annual-meeting votes) | filings/2026-08-06_8-K_director-and-2026-08-25_8-K_officer_notes.txt | WebFetch summaries, not verbatim |
| Q3 call (2026-10-28) | transcripts/2026-10-28_Q3-2026_call_extract.txt | One automated transcript (Benzinga) read in full; a second independent transcript not obtained [gap] |
| Q2 call (2026-07-29) | transcripts/2026-07-29_Q2-2026_call_extract.txt | One transcript (ROIC.AI) read in full; second source not obtained [gap] |
| Q1 call (2026-04-29) | not read | Quoted only through trade press (Yahoo Finance, NRN, Restaurant Dive) [gap] |
| Appearances | appearances/ | One off-script interview (NRN, 2026-07-10); IR events page not reachable [gap] |
| Form 4 / 144 | filings/2026-Form4_insider_activity_note.txt | Partial read [gap] |
| XBRL company facts | xbrl/companyfacts_CIK1636222.json, xbrl/companyfacts_series.json | data.sec.gov, complete through the Q3 10-Q |
| FY2021-FY2024 10-Ks, 10-K Item 1A/7 for FY2025 | not read in this pass | Multi-year series from XBRL; risk factors from the 10-K were not re-read [gap]; the Item 1A "new vs prior" diff was not done |
| Shareholder letters (R9) | not fetched | Pattern C company; the FY2025 annual report letter is not text-extractable (see above); promises ledger uses the 2024-25 call commitments recorded in the prior page's changelog |
| Anticipated repayment dates of the 2022 and 2024 notes | not retrieved | 2020-1 notes: December 2027 per the FY2020 10-K |

Price and market data (2026-11-27 close): Yahoo Finance quote and chart API; StockAnalysis statistics and forecast pages; FRED DGS10 4.85% (2026-11-25).
