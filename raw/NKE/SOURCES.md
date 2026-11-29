# NKE raw-source log

Updated 2026-11-29 (v7 migration, window 2026-08-19 to 2026-11-29). sec.gov HTML and IR pages 403 to scripted fetch; what worked and what did not is logged here.

## Stored
- `transcripts/2026-10-01_Q1-FY2027_call_OFFICIAL_transcript.txt`: official Q1 FY2027 transcript, downloaded from the IR-hosted PDF with a browser User-Agent and extracted with PDFKit (verbatim).
- `transcripts/2026-10-01_Q1-FY2027_call_transcript.txt`: prepared remarks PDF (verbatim).
- `investor-day/2026-11-17_Investor-Day_transcript.txt`: full Investor Day transcript from the IR page (HTML saved with curl and a browser UA, tags stripped; includes navigation text at the top).
- `press-releases/*_extract.txt`: labelled WebFetch summaries (Q1 FY2027 release and 10-Q, Q4 FY2026 release and FY2026 10-K items, Investor Day release). Not verbatim.
- `xbrl/nke_annual.json`, `xbrl/nke_companyfacts.json`: SEC XBRL company facts (data.sec.gov). Note `xbrl.py` frame labels run one year behind Nike's fiscal year (label 2025 = FY2026, year ended May 31, 2026); instants are read by end date.

## Gaps
- Pre-existing `filings/NKE-10K-FY2021..2025.txt`, `NKE-DEF14A-*.txt` and `shareholder-letters/*` are 113-byte stubs (earlier ingest could not fetch them). FY2026 10-K and 2026 DEF 14A were read through WebFetch in pieces (first ~300K characters of the 10-K; first 100K characters of the proxy); the 10-K financial statements and notes (debt maturities, lease totals, SBC note) and the proxy compensation tables were not parsed. FY2022-24 short-term investments were not available from XBRL tags and use 10-K balance-sheet values from memory of the filings, flagged as approximate in the five-year table.
- Q1 FY2027 10-Q: MD&A truncated in the fetch; the segment table came from Note 10. Tariff commentary and IEEPA receivable detail not read.
- Form 4: the November 13 and 16 and October 16 filings were read; the September 3 and September 10 batches (16 filings, probably annual awards) were not.
- Q1 FY2027 call reaction day (Oct 2) price move from Yahoo daily bars only; no analyst-note text for Oct 2.
- November dividend declaration (usually the annual raise) not found; the forward rate on Yahoo is still $1.64.
- Short interest and analyst counts from StockAnalysis (S&P Global data); the Stocktwits write-up was the only source for post-Investor Day target changes (Morgan Stanley, BofA, Truist, RBC, Barclays, JPM).
- Adidas Q3 2026 Greater China +13% is as reported in euros by The Star; whether currency-neutral is not stated. A second source gave +9% c-n (unverified date).
- No earnings-day CNBC/Bloomberg Hill interview and no podcast found for the window.
- IR events calendar page 403s; Q2 FY2027 earnings date not confirmed.
