# HD raw source log (migration to v7, 2026-11-29)

Access notes: sec.gov Archives pages were read with WebFetch (summaries, not verbatim); data.sec.gov XBRL and submissions JSON were fetched with curl and are stored under xbrl/. Existing index of older filings: filings/SOURCES.md.

## Stored (labelled extracts, not verbatim)
- xbrl/xbrl.json, xbrl/companyfacts_usgaap.json, xbrl/submissions.json — SEC XBRL company facts and submissions (CIK 0000354950), pulled 2026-11-29.
- filings/2026-11-17_Q3FY2026_release_extract.txt, filings/2026-11-17_Q3FY2026_10Q_extract.txt, filings/2026-08-18_Q2FY2026_release_extract.txt, filings/8K_leadership_extracts.txt
- transcripts/2026-11-17_Q3FY2026_call_notes.txt — call details from published summaries (no verbatim transcript).
- appearances/2026-11-18_McPhail_Fortune_notes.txt

## Gaps
- Full Q2 and Q3 FY2026 call transcripts not retrievable (Fortune, Quartr pages returned headers only; Motley Fool 2026 transcript not found). Quotes come from the release and from Fortune's reporting.
- FY2025 10-K and 2026 proxy read only in part (WebFetch ~100K-char windows); CD&A metrics read from proxy offset 200000. Debt maturity schedule, segment note and adjusted EPS reconciliation not read.
- Form 4s: only the Campbell Nov 25 filing read; Nov 20, Sep 22, Sep 11 and Aug filings not read. Short interest and consensus from StockAnalysis.
- IR events calendar page not fetched; no podcast or conference transcripts found for Jun-Nov 2026. Annual shareholder letters (Pattern C) not re-pulled; the prior page notes the annual-report PDFs do not parse.
- Q1 FY2025 and Q3 FY2025 comps in the earlier page conflict with a search result (Q3 FY2025 comps +0.2%); prior-year comps omitted from the rebuilt tables.
