# BKNG source log (v7 migration, 2026-11-29)

Stored in raw/BKNG/:
- transcripts/2026-08-04_Q2-2026_earnings-call_FactSet.txt: full text of the FactSet corrected transcript (IR PDF at s25.q4cdn.com, downloaded with curl and a browser User-Agent, text extracted with PDFKit).
- transcripts/2026-11-03_Q3-2026_earnings-call_extract.txt: labelled extract from a third-party full-text transcript (tradingkey.com), read in the built-in browser.
- filings/2026-11-03_10-Q-Q3-2026_extract.txt: labelled extract of the Q3 10-Q, read through the built-in browser (www.sec.gov Archives pages open there, not to curl).

Read but not stored (links in the report): DEF 14A filed 2026-04-21 (CD&A metrics); 8-K filed 2026-11-13 (EUR 3.55B notes, via WebFetch); XBRL company facts (via scripts/xbrl.py); Yahoo chart API (prices.py); StockAnalysis statistics and forecast pages (WebFetch); OpenInsider Form 4 screener (browser); TIKR articles (WebFetch, secondary).

Gaps:
- The Q3 2026 press release (8-K Ex-99.1) and the supplement were not fetched; the 8-K main document has no exhibit text. Q3 figures come from the 10-Q and the call. The IR PDF path used for Q2 (s25.q4cdn.com/383369491/.../q3/BKNG-Q3-2026-Earnings-Call-Transcript.pdf and the release PDFs) returned 404 for Q3 and for both releases.
- Q2 2026 press release, 8-K and 10-Q were not stored; Q2 figures come from the Q2 transcript and web summaries (Q2 revenue $7.35B, adjusted EPS $2.54: search snippets, not primary).
- FY2025 10-K Item 1A/7 and the 10-K MD&A for FY2021-24 were not re-read in this pass (R10); risks are from the Q3 10-Q and the earlier page. Form 4 XML on www.sec.gov was not read; insider data is from OpenInsider.
- Shareholder letters FY2020-24 (Pattern A, CEO letter in the ARS): not fetched; links on raw/BKNG/shareholder-letters/README.md remain pending. The 9/9/15 framework and the $700M reinvestment are carried from the prior page's synthesis of the Feb 2026 call.
- Fogel's JPMorgan conference remarks (May 20, 2026) are known only from a TIKR summary. The IR events calendar was not reachable; no earnings-day media interview or podcast was searched for beyond a web search.
- Deal prices for Booking.com (2005), Agoda, KAYAK and OpenTable are from memory/earlier page, `[link pending]`.
- Short interest 2.11% of float is StockAnalysis only (Benzinga listed 2.2%); not cross-checked against FINRA.
