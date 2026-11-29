# DIS source log (v7 migration, 2026-11-29)

Stored in raw/DIS/ this pass (text extracts, R1):
- press-releases/2026-11-17-Q4-FY2026-results.txt: full text of the Q4/FY2026 earnings release and shareholder letter (8-K Ex-99.1, `fy2026_q4xerxex991.htm`), fetched with curl from sec.gov Archives (this worked with a declared User-Agent, unlike earlier ingests).
- press-releases/2026-08-05-Q3-FY2026-results.txt: full text of the Q3 FY2026 release and letter (`fy2026_q3xerxex991.htm`).
- transcripts/2026-08-05-Q3-FY2026-transcript.txt: Disney's own IR-hosted PDF transcript (s206.q4cdn.com), extracted with PDFKit.
- transcripts/2026-11-17-Q4-FY2026-transcript.txt: Singju Post transcript of the Nov 17 call (unofficial, not checked against Disney's IR PDF, whose URL returned 404). Quotes are attributed to it.
- filings/DIS-10K-FY2026-full.txt: full text of the FY2026 10-K (accession 0001744489-26-000066, filed 2026-11-17).
- xbrl/annual.json, xbrl/extra.json: annual series from data.sec.gov company facts (CIK 1744489).
- Form 4 transactions Jul-Nov 2026 were read from the XML on sec.gov and summarized in the update note, not stored.

Read but not stored: Yahoo Finance quote page (price, range), StockAnalysis statistics and forecast pages, TIKR Nov 18 analyst-target article (WebFetch), search summaries on the FCC lawsuit, the CNBC D23 interview and Netflix-WBD status.

Gaps:
- Item 1A of the FY2026 10-K was not diffed paragraph by paragraph against FY2025 (R10). Flagged from search: the August 2026 FCC lawsuit (Note 14), the April 2026 early-renewal order, the AI-efficiency language. The FY2026 10-K was only grepped, not read in full.
- DEF 14A: the 2027 proxy is not filed yet (due January). Incentive-table figures come from the 2026 proxy as summarized in raw/DIS/filings/DIS-DEF14A-2026-notes.md (secondary sources); the metric weights were not re-verified.
- Appearance sweep: the IR events page 403s; the August CNBC interview with D'Amaro (D23) was found only through search summaries (wdwmagic returned 403). No earnings-day Nov 17 television interview was found. A May 2027 investor event was announced on the Q4 call.
- Subscriber counts: Disney stopped reporting them after FY2025; SVOD operating income will stop after FY2026.
- FCC lawsuit: hearing was set for the week of Oct 5, 2026; no ruling or later docket entry was found.
- Analyst consensus is StockAnalysis (S&P Global) and TIKR; the TIKR article named only two of ten firms. Short interest is StockAnalysis (21.78M shares).
- Segment OI by quarter for Q1 and Q2 FY2026 is rounded from the earlier page; FY2021-22 segment history is on the old two-segment basis.
- Netflix's Warner Bros. bid was withdrawn in Feb 2026 per search results; the Paramount Skydance deal's status in November 2026 was not confirmed.
