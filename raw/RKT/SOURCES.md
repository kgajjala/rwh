# RKT sources and gaps (ingest 2026-11-29)

Stored: Q2 2026 call corrected transcript (FactSet, IR-hosted PDF, extracted with PDFKit): transcripts/2026-08-06_Q2-2026_earnings-call.txt. Release, 10-Q, 8-K and proxy extracts (WebFetch summaries, labelled non-verbatim) in press-releases/ and filings/. XBRL company facts pulled via data.sec.gov (CIK 1805284); Yahoo chart API for prices; FRED DGS10 4.85% (Nov 25) and MORTGAGE30US 7.21% (Nov 25).

Gaps (R1/R9/R10 log):
- sec.gov Archives returned only WebFetch summaries; no verbatim 10-K Item 1A/7/7A text, no Item 7A MSR rate sensitivities, no 10-Q legal-proceedings or buyback-authorization text.
- DEF 14A CD&A metric weights and CEO total pay not captured (excerpt truncated at 100K characters).
- No verbatim Q3 2026 call transcript; Q4 expense guide and synergy figures are from trade-press paraphrase (RISMedia, Earnings Whispers).
- Only FY2025 and FY2024 adjusted revenue, EBITDA and net income captured; FY2021-23 adjusted figures not re-pulled, so the five-year record uses XBRL GAAP series there.
- Form 4 XML blocked; insider list from OpenInsider (four sales, all by Bray).
- Analyst actions: only the stockanalysis consensus (15 analysts, Buy, mean target $14.65) is dated; individual target changes from search snippets were undated and are not used.
- Shareholder letters: Rocket publishes no standalone annual letter (Pattern C); proxy and 10-K used. Investor-day deck not located; the 2025 Redfin and Cooper deal targets come from the prior wiki page and call remarks.
- Appearances sweep: IR events page loads dynamically (no dates retrievable); no CNBC, Bloomberg or podcast hit found after the Q3 print (last confirmed CEO TV hit: CNBC, Feb 2026). Earnings-day interview captured via a Real Estate News write-up.
- Short interest from StockAnalysis (169.62M shares, 23.57% of float, +20% on the prior month); not checked against FINRA or Fintel.
