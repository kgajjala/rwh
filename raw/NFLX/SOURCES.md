# NFLX raw-source log (Workflow A migration, 2026-11-29)

Fetch constraints: www.sec.gov documents came back from WebFetch as summaries only; data.sec.gov XBRL and submissions JSON worked with curl.

| Item | Status | Where |
|---|---|---|
| 10-K FY2023-FY2025 | have (HTML) | filings/ |
| Q3 2026 8-K + letter (Oct 20) | WebFetch summary only | press-releases/2026-10-20_Q3-2026_letter_extract.txt |
| Q2 2026 letter (Jul 16) | WebFetch summary only | press-releases/2026-07-16_Q2-2026_letter_extract.txt |
| Q3 2026 10-Q | partial (balance sheet, content, debt, tax); Note 9 and MD&A not read (GAP) | same extract file |
| Q3 2026 call transcript | GAP: no full transcript; notes from secondary write-ups | transcripts/2026-10-20_Q3-2026_call_notes.txt |
| Q2 2026 call / Q&A video transcript | GAP | |
| DEF 14A 2026 (Apr 16) | CD&A read (comp design and metrics); ownership table not read | cited in report |
| 8-Ks: Jul 22 ($1B notes), Jul 30 (Sweeney resignation) | read; Jun 5 (annual meeting 5.07) not read | |
| XBRL company facts | have | xbrl/ |
| Shareholder letters | have 2021Q4, 2022Q4, 2024Q4, 2025Q2-Q4, 2026Q1; Q1 2025 and Q4 2023 missing (GAP) | shareholder-letters/ |
| Appearances Jul 13-Nov 29 | secondary reports only; Deadline paywalled | appearances/ |
| Form 4s | filing list from submissions JSON; XML not parsed; Sarandos Nov 4 sale via Investing.com (secondary) | GAP |
| Short interest / consensus | sources disagree (1.5-2.4% of float; average target ~$96-103); tagged [Analyst consensus] | GAP |
| Investor day | none (Netflix holds none); promises ledger from letters | |
