# MSFT source log (v7 migration, 2026-11-29)

Stored in raw/MSFT/:
- transcripts/2026-10-28_Q1-FY27_earnings-call.txt and transcripts/2026-07-29_Q4-FY26_earnings-call.txt: full text of Microsoft's IR transcripts (cdn-dynmedia-1.microsoft.com .docx files linked from aka.ms/transcriptfy27q1 and aka.ms/transcriptfy26q4; downloaded with curl and a browser User-Agent, text extracted with the Python standard library).
- appearances/2026-09-09_Goldman-Communacopia_Hood.txt, 2026-11-17_Ignite_Nadella.txt, 2026-09_Citi-Global-Tech_Spataro.txt, 2026-09_Deutsche-Bank-Tech_Duff.txt: IR conference transcripts from the same CDN (Citi and Deutsche Bank dates are "September" on the IR list; exact days not confirmed). Spataro and Duff were stored but not read closely.
- shareholder-letters/2026_letter.txt: FY2026 annual report letter, extracted from microsoft.com/investor/reports/ar26 (opens to curl). FY2021-25 letters were stored in the earlier pass.
- press-releases/2026-07-29_Q4-FY26_release_extract.txt, 2026-10-28_Q1-FY27_release_extract.txt: WebFetch summaries of the IR release pages (not verbatim).
- filings/: WebFetch summaries (not verbatim) of the 2026-09-02 segments 8-K Ex-99.1, the 2026-11-04 notes 8-K, the three Item 5.02 8-Ks, the 2026-10-21 DEF 14A (first 200K characters) and the FY2026 10-K (first ~130K characters).

Read but not stored (links in the report): SEC XBRL company facts (curl to data.sec.gov, generic User-Agent); the FY2026 annual report text (lease, other-income and cash-flow notes); Yahoo chart API (prices.py); StockAnalysis statistics and forecast (WebFetch); OpenInsider MSFT page (curl); FRED DGS10 (curl).

Gaps:
- www.sec.gov Archives pages return 403 to curl; everything from EDGAR came through WebFetch summaries, which drop verbatim text. The Q1 FY2027 10-Q and the 10-K Items 1A, 7A and notes were not read in full; the Item 1A year-over-year comparison (R10) was not completed, and risk flags come from the 10-K excerpt, the annual report and the calls.
- DEF 14A: the Summary Compensation Table totals and CEO/CFO share holdings were not read. Form 4 XML was not read; insider data is from OpenInsider.
- Deal prices (LinkedIn, GitHub, Nuance, Activision) and the cumulative OpenAI investment are carried from the prior page and not re-verified; cash acquisitions for FY2021-23 were not extracted.
- Secondary-only items, marked in the report: the OpenAI stake of about 24% and the $38B revenue-share cap (press), OpenAI at about 11% of Q1 revenue (an analyst's figure on the Q1 call), Anthropic's reported $44.9B Azure commitment (press), the first large dollar bond since 2017 (press), the November 10 stock move attributed to an Anthropic spreadsheet product (press), the cause of the November 4 rally (disputed: market-wide rally versus company news; no company announcement found). The $250B OpenAI Azure commitment is cited from OpenAI's October 2025 statement via a search snippet and the page was not opened.
- Appearance sweep: IR events list, call transcripts and conference transcripts were found. No earnings-day CEO/CFO television or print interview and no podcast were located. The Q2 FY2027 report date (late January 2027) is not yet announced.
- Net debt and EV on the sentiment table are StockAnalysis figures; this report's own net debt (incl. leases) is derived from XBRL balance-sheet items.
