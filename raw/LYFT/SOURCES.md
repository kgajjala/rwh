# LYFT raw set: sources and gaps (ingest 2026-12-01)

Extracts below are labelled excerpts of primary documents read on 2026-12-01 (sec.gov 403s scripted fetches, so documents were read in the built-in browser; see memory note sec-fetch-workflow). Original documents are public at the links.

## Stored here
| File | Source |
|---|---|
| press-releases/2026-11-05_Q3-2026_release_extract.txt | [Q3 2026 earnings release (8-K Ex. 99.1)](https://www.sec.gov/Archives/edgar/data/1759509/000162828026071043/lyft-20260930xpressrelease.htm) |
| shareholder-letters/2026-11-05_Q3-2026_prepared_remarks_extract.txt | [Lyft Q3 2026 prepared remarks](https://www.lyft.com/blog/posts/lyft-q3-2026-earnings-prepared-remarks) |
| transcripts/2026-11-05_Q3-2026_call_extract.txt | [Motley Fool Q3 2026 call transcript](https://www.fool.com/earnings/call-transcripts/2026/11/06/lyft-lyft-q3-2026-earnings-call-transcript/) (Q&A extracts) |
| filings/FY2025_10-K_extract.txt | [FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1759509/000162828026006960/lyft-20251231.htm) |
| filings/FY2023_10-K_extract.txt | [FY2023 10-K](https://www.sec.gov/Archives/edgar/data/1759509/000175950924000019/lyft-20231231.htm) |
| filings/DEF14A_2026_extract.txt | [2026 proxy (DEF 14A)](https://www.sec.gov/Archives/edgar/data/1759509/000162828026024680/lyft-20260410.htm) |
| filings/xbrl_companyfacts_series.json | [SEC XBRL company facts](https://data.sec.gov/api/xbrl/companyfacts/CIK0001759509.json) via scripts/xbrl.py |
| investor-day/2024-06-06_targets.txt | [Investor Day 2024 8-K](https://www.sec.gov/Archives/edgar/data/1759509/000175950924000087/pressrelease.htm), [Business Wire](https://www.businesswire.com/news/home/20240606350279/en/Lyft-Provides-2027-Financial-Targets-at-First-Investor-Day) |

## Gaps (logged, not fabricated)
- Full 5-year 10-K set, last 4 transcripts, 12 months of 8-Ks: only the FY2025 and FY2023 10-Ks, the Q3 2026 release, remarks and call, and the 2026 proxy were read in full or in extract. Q1 and Q2 2026 and Q4 2025 results are cited from Lyft's own releases and press summaries ([Q2 2026 release](https://www.lyft.com/blog/posts/lyft-reports-strong-q2-2026-financial-results), [Q4 2025 prepared remarks](https://www.lyft.com/blog/posts/lyft-q4-and-full-year-2025-results-prepared-remarks)); not stored.
- Q3 2026 10-Q (Nov 6) not read; debt, lease and legal detail come from the FY2025 10-K and the Q3 release balance sheet.
- Shareholder letters: Lyft publishes no standalone annual letter (Pattern C); the CEO letter in the annual report and quarterly prepared remarks were used. Gap logged.
- Appearances sweep: the Q3 call Q&A was the substantive off-script disclosure. A Benzinga/Yahoo write-up of the call was read ([link](https://finance.yahoo.com/technology/articles/robotaxis-arent-killing-lyfts-business-013005093.html)). I found no earnings-day CNBC/Bloomberg hit, podcast or conference transcript for the window; absence of search hits, not proof of none. IR events page not confirmed for upcoming dates; Q4 print estimated Feb 10, 2027 per Yahoo (not company-confirmed).
- Form 4: read from the OpenInsider table (6 months), not the XML.
- Short interest: StockAnalysis (FINRA settlement data), read in the browser.
- Third-party data (Waymo ride counts, Uber figures) are tagged [Third-party] in the report.
