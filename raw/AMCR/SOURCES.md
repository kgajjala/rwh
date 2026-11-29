# AMCR source log (v7 migration, 2026-11-29)

Stored in raw/AMCR/ (labelled extracts: sec.gov Archives pages were read through the WebFetch tool, which returns summaries, not verbatim text):
- press-releases/2026-08-12_Q4-FY2026_release_extract.txt (8-K Ex-99.1)
- press-releases/2026-11-04_Q1-transition_release_extract.txt (8-K Ex-99.1)
- transcripts/2026-08-12_Q4-FY2026_call_extract.txt (Webull/Motley Fool transcript, summarized)
- transcripts/2026-11-04_Q1-transition_call_extract.txt (MarketBeat and Nasdaq highlights; no full transcript found)
- filings/2026-08-14_10-K-FY2026_extract.txt, filings/2026-11-05_10-Q-Sep2026_extract.txt, filings/2026-09-29_DEF14A_extract.txt
- filings/xbrl_annual_facts.json (10-K annual values pulled from data.sec.gov company facts, CIK 1748790)

Read but not stored: Yahoo chart API (prices.py), StockAnalysis statistics page, Form 4 XML for Scherger (11/10) and Galvez (11/22) via WebFetch.

Gaps:
- No full call transcript for Q4 FY2026 or the Q1 transition quarter: both come from summaries, so quotes are limited to the lines the summaries reproduce. Q&A pushback is paraphrase.
- The 10-K and 10-Q were read in 100K-character WebFetch windows; the 10-K debt note by instrument, pension liability, goodwill headroom and an Item 1A new-versus-prior diff were not read verbatim. Maturities come from XBRL tags. Item 1A Middle East, AI, ESG and tariff risks are noted as present, not diffed against FY2025.
- DEF 14A: STI metric weights, CEO total pay and pay mix were not in the text read (excerpt cut off in the ownership table). Metrics come from the proxy summary only.
- Shareholder letters FY2021-25 (Pattern C, ARS): not fetched; the ARS filed 2026-09-29 is not read. The promises ledger uses the Berry merger targets carried from the prior page and the Q3/Q4 calls.
- Appearances sweep (R9): the IR events page was not reachable; web searches found no CEO/CFO conference, media or podcast appearance from May to November 2026 other than the earnings calls. Not exhaustive.
- Form 4: only Scherger (11/10) and Galvez (11/22), both vest plus tax withholding, were read. The Sept 17 batch of eight, Oct 8 and Nov 12 filings were not opened; no open-market purchase or sale was identified.
- Short interest from StockAnalysis only (MarketBeat returned 403; OpenInsider not reachable).
- Q1 transition-quarter synergy figure conflicts: the release says about $50M, a call summary says $60M. The release is used.
- North America Beverage: no 2026 article naming a bidder; status from the Q1 call summary.
- Sealed Air: the Yahoo chart call returned no data, so it is excluded from the charts; I did not establish why.
