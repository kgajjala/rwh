# LULU raw-source log (v7 migration, 2026-11-29)

Method: sec.gov and IR pages 403 to scripts; WebFetch summaries (not verbatim) stored as labelled extracts; data.sec.gov XBRL works.

Stored: xbrl/companyfacts.json (xbrl.py default set); proxy/2026-05_DEF14A-proxy-statement_extracted.txt (full text of the IR-hosted 2026 proxy, extracted with PDFKit; the CD&A starts near line 3900); filings/2026-Q3_8-K-and-10-K-10-Q_extracts.txt; transcripts/2026-09-03_Q2-FY26_call_extract.txt.

Gaps (Workflow A):
- 10-Ks FY2021-FY2024 not fetched; the five-year series comes from XBRL frames. FY2023 segment data (Americas / China / Rest of World) not pulled; the segment table starts FY2024.
- Q2 call: first 100K of 108K characters, via summary; no second transcript cross-check (R9). Quotes are marked as extract.
- Shareholder letters: LULU publishes none (Pattern C). The 2022 investor-day targets ("Power of Three x2") are cited from memory and tagged [Estimate]; the deck is not stored.
- Appearances sweep (R9), Sep 4 - Nov 29: no CEO or CFO conference fireside, TV or podcast located after the Sep 3 call; the IR events page was not reachable. Only O'Neill's pre-start Bloomberg interview (May 13) exists. The Q3 FY26 print is Dec 8, 2026, not yet out.
- Form 4s parsed: Frank (Oct 9, code A) and O'Neill (Sep 9, code A). No open-market purchase appears in the EDGAR filing list for Sep 4 - Nov 29. 13G and 13G/A filings (Oct 27, Nov 13) not identified.
- Short interest from StockAnalysis (13.12M sh, 12.90% of float, prior month 13.93M, 4.06 days); settlement date not shown.
- Analyst targets (BMO $70 Sep 9; Truist $82 Sell; JPM $95) come from web-search snippets and were not click-through verified; tagged [Analyst consensus].
- Wilson holds 8.7% (9,904,856 sh) per the 2026 proxy as of Apr 30. A Yahoo Scout blurb mentions a renewed activist challenge; it conflicts with the May 26 cooperation agreement and was not corroborated, so it is ignored.
