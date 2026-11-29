# FIG sources and gaps (v7 migration, 2026-11-29)

Pulled 2026-11-29. sec.gov HTML and the IR site 403 to scripted curl; data.sec.gov XBRL and submissions JSON work. The built-in browser reads sec.gov pages and returned verbatim press-release and 10-Q text; WebFetch returns summaries only.

## Stored in raw/FIG/
- transcripts/2026-11-04_Q3-2026_transcript.txt: S&P Global edited transcript PDF from the IR CDN (full text, PDFKit extraction)
- transcripts/2026-11-04_Q3-2026_prepared-remarks.txt: IR prepared remarks PDF (full text)
- transcripts/2026-05-14_Q1-2026_transcript.txt: S&P Global edited transcript PDF (full text)
- press-releases/: labelled extracts for FY2025 (Feb 18), Q1 (May 14), Q2 (Aug 5), Q3 (Nov 4) 2026 releases
- filings/2026-Q3_10-Q_extract.txt: labelled extract of the Q3 2026 10-Q
- appearances/: Stratechery interview (2026-06-25) and All-In podcast (late Oct 2026) extracts

## Gaps
- Q2 2026 call transcript not stored (IR PDF exists at s206.q4cdn.com/973901332/files/doc_financials/2026/q2/); Q2 facts come from the Q2 release, trade-press call summaries (Nasdaq/Zacks, TNW, ValueAdd) and the Q3 call's references. FY2025 and Q4 2025 call transcripts not re-read (the v3 page used Motley Fool and Yahoo copies).
- FY2025 10-K Items 1, 1A, 7 not re-read in this migration; the risks table draws on the 10-Q risk language, the Q1-Q3 calls and the v3 page's risk synthesis. No [NEW] tags asserted. 10-Ks for FY2022-FY2024 do not exist (IPO 2025-07-31); only the FY2025 10-K and the S-1 exist.
- DEF 14A (2026-04-22) read through WebFetch (first 100K of 143K characters): CEO pay and awards read; annual-bonus metrics, weights and Field's voting percentage not disclosed in what was read.
- Letters: only the S-1 founder letter (July 2025) exists; no annual shareholder letter.
- Q2 call (Aug 5): CMO Sheila Vashee and CPO Yuhki Yamashita departures reported by trade press (ValueAdd, TNW citing The Information), not from an 8-K item.
- Form 4: OpenInsider screener only (Form 4 XML on sec.gov not fetched). Short interest and consensus from StockAnalysis (2026-11-29; the consensus page was last updated 2026-11-06). The short-interest as-of date is not stated on the page.
- Appearances: Stratechery (2026-06-25) read through WebFetch summary; All-In (late Oct 2026) read from a HappyScribe transcript with no exact date. No CNBC/Bloomberg earnings-day hit found for Q3. Config 2026 keynote not transcribed.
- Adobe, Canva, Google and Anthropic product facts are from Figma's own calls and press coverage; no competitor filings pulled.
