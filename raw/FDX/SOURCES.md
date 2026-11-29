# FDX raw sources: gap log (ingest 2026-11-29)

www.sec.gov Archives pages and IR pages were read with WebFetch (summaries, not verbatim); data.sec.gov JSON was pulled with curl. Files here are labelled extracts, not verbatim copies.

## Stored
- xbrl/fdx_xbrl.json, xbrl/facts.json, xbrl/submissions.json: SEC XBRL company facts and submissions (CIK 0001048911). Annual frames follow the fiscal year ending May 31 (frame CY2025 = FY ended May 2026); the fiscal-year series in the report is read from 10-K facts by period end date.
- press-releases/2026-10-28_CY26Q3_release_extract.txt: extract of the Oct 28, 2026 8-K Ex-99.1 (Q3 of the new calendar year, quarter ended Sep 30, 2026).
- press-releases/2026-10-28_recast_Q1Q2_extract.txt: extract of the recast continuing-operations Q1 and Q2 CY2026 exhibit (8-K accession 0001048911-26-000126).
- transcripts/2026-10-28_CY26Q3_call_extract.txt: summary of the Oct 28 call (Motley Fool transcript read via WebFetch, which summarizes).
- investor-day/2026-02-12_targets_extract.txt: 2029 targets from the FedEx newsroom release.
- filings/: one-line extracts of the Sep 14, Sep 29, Oct 26 and Nov 9, 2026 8-Ks.

## Gaps (logged, not fabricated)
- Verbatim Q3 CY2026 call text: WebFetch summarizes; the Benzinga page returned 403 and Investing.com was not read. Quotes in the report are limited to those the release and the Fortune interview support. [link pending] for a verbatim read.
- 10-K for the fiscal year ended May 31, 2026 (filed Jul 20, 2026, accession 0001048911-26-000105): not read in full; financials come from XBRL. No Item 1A year-over-year diff, so no [NEW in FY26 10-K] tags.
- DEF 14A (Aug 17, 2026): CD&A metrics and weights read from the summary section; CEO total pay, payout percentages and the ROIC goal level were not reached (document is 226K characters; read to offset 200K).
- Shareholder letters FY2021 to FY2026 (pattern C, annual-report letter): not fetched.
- Form 4 XML: not read (www.sec.gov blocks scripts); insider activity from web search only, partial. No October or November 2026 sales found; the April 2026 cluster and a June 30 director sale are the latest seen.
- Appearances sweep: the IR events page was not fetched. Found: Fortune interview with Subramaniam (interviewed June 2026, published Aug 27, 2026). No CEO or CFO conference, podcast or business-channel appearance between Jun 24 and Nov 29 was found by search; that is an unchecked absence, not a confirmed one.
- Analyst actions after the Oct 28 print: no dated list found; consensus and average target from StockAnalysis (Nov 27, 2026) and MarketBeat (Nov 4, 2026, via a search snippet).
- Continuing-operations (ex-Freight) history before CY2026: not found in anything fetched; the five-year record is consolidated as reported (Freight included) through FY2026 (May).
- The FDX price history shows no step down on the June 1, 2026 FDXF distribution date; it could not be reconciled and is disclosed in the chart note.
- IEEPA refund amount (about $2.7B held in cash) is from the release as summarized; the pledge to pass refunds on is from February 2026 press coverage.
