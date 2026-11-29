# CELH sources and gaps (v7 migration, 2026-11-29)

Pulled 2026-11-29. sec.gov and the IR site 403 to scripted requests; data.sec.gov XBRL and submissions JSON work, and the built-in browser reads sec.gov and the IR site. WebFetch returns summaries only.

## Stored in raw/CELH/
- transcripts/2026-08-06_Q2-2026_transcript.txt: S&P Global transcript PDF from the IR site (full text, PDFKit extraction)
- transcripts/2026-11-05_Q3-2026_transcript.txt: S&P Global transcript PDF from the IR site (full text)
- appearances/2026-06-02_conference-fireside_Fieldly-Langhans.txt: IR-hosted conference transcript (conference name not stated in the transcript; Deutsche Bank analyst Stephen Powers moderates)
- appearances/2026-09-08_conference-fireside_Fieldly-Langhans.txt: IR-hosted conference transcript (moderator unnamed)
- press-releases/2026-11-05_Q3-2026_PR_extract.txt and filings/2026-Q3_10-Q_extract.txt: labelled extracts read in the browser
- Older pointer files (10-Ks, letters, Q4 2025 and Q1 2026 items) are unchanged from the v3 page.

## Gaps
- Q2 2026 release (Ex-99.1, accession 0001341766-26-000047) not stored; Q2 numbers come from the Q2 call transcript, the 8-K summary and Zacks/Barchart coverage. CELSIUS Q2 brand revenue ($387M) is derived as total less Alani ($364M) less Rockstar ($66M).
- FY2025 10-K Item 1A not diffed against FY2024; the risks table uses the 10-K MD&A business-risk section and the 10-Q. No `[NEW]` tags are asserted.
- The second 2026 term-loan amendment (8-K 2026-07-15) was read through search-engine summaries; the 25 bp cut is unconfirmed against Exhibit 10.1.
- The 2026-08-10 8-K (Item 5.02) was read through trade-press coverage (Just Drinks, Food Business News), not the filing.
- DEF 14A (2026-04-14): ownership and CEO pay read through WebFetch summaries; no CEO pay ratio, no related-party section.
- Form 4: OpenInsider screener only (Form 4 XML on sec.gov not fetched). Short interest and analyst data from StockAnalysis (2026-11-29).
- No CEO/CFO television or print interview and no podcast with a transcript found between 2026-05-10 and 2026-11-29; the two conference appearances above are the whole record. CAGNY (Feb 19, 2026) falls before the window. A University of Tennessee podcast episode (Aug 2026) was not transcribed.
- Annual-meeting results (8-K 2026-05-28, Item 5.07) and the 2026-06-01 Item 7.01 8-K were not read.
