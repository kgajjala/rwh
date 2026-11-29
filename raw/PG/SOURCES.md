# PG raw-source log (Workflow A migration to v7, 2026-11-29)

Fetch constraints: www.sec.gov returned summaries only via WebFetch; data.sec.gov XBRL and submissions JSON worked with curl.

| Item | Status | Where |
|---|---|---|
| XBRL company facts (FY2021-FY2026) | have | xbrl/pg_companyfacts.json, xbrl/pg_annual.json |
| Q1 FY27 release (Oct 22) | WebFetch summary only (segment table, guide); labelled extract | press-releases/2026-10-22_Q1-FY27_earnings_extract.txt |
| Q1 FY27 call | full Benzinga transcript read in the browser; extracts stored | transcripts/2026-10-22_Q1-FY27_call_extract.txt |
| Q1 FY27 10-Q (Oct 22) | GAP: not read; balance sheet, MD&A and Item 1A diff not done | cited by URL only |
| Q1 FY27 8-K exhibit 99.1 (slides) | GAP: only the cover read | |
| Oct 13 annual meeting 8-K (filed Oct 16) | read (vote counts) | cited |
| Oct 30, Nov 2, Nov 3 note offerings 8-Ks | read (series and amounts); pricing and use of proceeds not disclosed | cited |
| FY2026 10-K (Aug 4) | not re-read; FY26 segment data from the Q4 release in raw/, balance sheet from XBRL; Item 1A diff GAP | |
| DEF 14A (Aug 28) | summary read: salary, STAR payout, LTI mix, PSP categories; CD&A weights and PSP results GAP | cited |
| Thorne deal | trade press only ($3.8B, $0.5B revenue); no 8-K or deal release read | cited |
| Barclays fireside chat Sep 10 (Schulten) | announcement only; transcript/write-up GAP | |
| Jejurikar interview (reprint Oct 4) | GAP: fetch timed out | |
| Earlier shareholder letters FY2021-FY2024 | GAP (only FY2025 excerpt and FY2026 letter on file) | |
| Form 4 XML (Aug-Nov 2026) | GAP: list from submissions JSON only | |
| Short interest / consensus | StockAnalysis statistics page (1.18% of float, target $176.70); Stocktwits for post-print targets | |
| IR events page | GAP: not fetched; Q2 FY27 date unannounced as far as found | |
