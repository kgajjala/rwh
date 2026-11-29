# LLY source log (2026-11-29 migration to v7)

Access: sec.gov and investor.lilly.com return 403 to curl. XBRL company facts and submissions JSON (data.sec.gov) worked and were used for the annual series. 8-K exhibits, the 10-Q, 10-K and DEF 14A were read through WebFetch (summaries, with offsets). Files in this folder are labelled extracts, not verbatim copies.

Stored: Q3 2026, Q2 2026 and Q4 2025 earnings-release extracts; 10-Q (Q3) and 10-K (FY2025) and DEF 14A (2026) extracts; Q3 and Q2 call extracts.

GAPS (logged, not fabricated)
- Shareholder letters (R9): LLY has no standalone letter (Pattern C); the annual-report letter was not retrieved. Promises ledger uses the Q4 2025 / Q1 2026 / Q2 2026 / Q3 2026 releases and calls instead.
- Q3 call: the last ~35,700 characters of the third-party transcript (end of Q&A) were not read; the official Lilly transcript was not retrieved. Quotes are from the Singju Post copy and are flagged in the report.
- Q3 10-Q: the fetch ended before MD&A and Item 1A; price/volume, Medicare Bridge, IRA and tariff detail come from the release and calls. Item 1A year-over-year diff (R10) not done.
- 10-K Items 1A and 7 for FY2021-FY2024 (R10 five-year set) not pulled; five-year numbers come from XBRL company facts (some tags absent: capex, operating income, lease liabilities FY2025) and the prior wiki page.
- Form 4 XML (www.sec.gov) blocked to curl; OpenInsider not reachable. data.sec.gov shows 31 Form 4 filings since Aug 30, 2026; their contents were not read.
- Appearances (R9): the IR events calendar was not reachable. Searches found no CNBC, podcast or conference transcript dated May 1 to Nov 29, 2026; the Q2 and Q3 calls are the only primary management sources. Absence of a hit is not proof of absence.
- DEF 14A CD&A read through offset 200,000 only; the pay-mix chart was not text.
- Competitor primary sources (Novo Q3, Pfizer, Amgen, Viking, Roche) read through news summaries only; Viking status not re-checked.
- Short interest: StockAnalysis page gave no settlement date.
- Analyst targets and consensus: StockAnalysis (Nov 24) is a secondary aggregator `[Analyst consensus]`.
