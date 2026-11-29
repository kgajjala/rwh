# ZG raw sources log

Ingest/migration 2026-11-29. Extracted text only (R1). sec.gov Archives and the Zillow IR host (s24.q4cdn.com) return 403 to scripted fetches, so full text came from WebFetch summaries and the built-in browser; labelled extracts are in this folder.

## Stored
| File | What it is | How obtained |
|---|---|---|
| xbrl/annual.json | Annual XBRL series (revenue, op income, NI, OCF, capex, SBC, buybacks, shares, equity, cash, goodwill) | `xbrl.py` on data.sec.gov company facts |
| xbrl/submissions.json | Filing index (10-K, 10-Q, 8-K, DEF 14A accession numbers) | data.sec.gov submissions |
| press-releases/2026-11-04_Q3_release_extract.txt | Q3 2026 release tables (Exhibit 99.1) | WebFetch summary of the 8-K exhibit |
| press-releases/2026-08-05_Q2_release_extract.txt | Q2 2026 release tables | WebFetch summary |
| transcripts/2026-11-04_Q3_call_extract.txt | Q3 2026 call: prepared remarks and Q&A passages used in the report | Built-in browser read of the roic.ai transcript page (verbatim passages) |
| filings/2026-Q3_10-Q_extract.txt | Balance sheet, debt, buyback, legal, restructuring from the Q3 10-Q | WebFetch (first 100K of 118K characters) |
| filings/2026-10-27_8-K_ZO_settlement.txt, 2026-09-16_8-K_CAO.txt, 2026-08_FTC_order.txt, 2026-04-15_DEF14A_extract.txt | 8-Ks, FTC order terms, proxy compensation and ownership | WebFetch |
| appearances/2026-11-04_RealEstateNews_Wacksman.txt | CEO phone interview, Nov 4, 2026 | WebFetch summary |

## Gaps (never fabricated)
- Shareholder letters Q1-Q3 2026 and Q4 2025 (IR PDFs, 403): guidance detail taken from the call transcript instead. Pattern B 5-year letter set not stored; letters are quarterly and the Q4 letter is the annual wrap.
- Q2 2026 call transcript (Aug 5): not retrieved verbatim; Q2 facts come from the release and two trade-press summaries (Nasdaq/StockStory, CoinCentral). Treat Q2 call quotes as secondary.
- 10-K FY2025 Item 7, Item 1A (beyond the first 100K characters of 322K) and DEF 14A beyond the compensation tables: not read; FY2025 segment dollars come from the Q4 2025 release as quoted on the prior page and the Q3 10-Q comparatives. FY2024 segment revenue is derived from FY2025 growth rates.
- DEF 14A: no formal cash incentive programme (so no metric weights exist); say-on-pay for 2025 not retrieved (2024: about 78%).
- Form 4 XML: sec.gov blocked; insider activity from Stock Titan summaries and EarningsWhispers (undated). Barton and Frink Form 4s not found.
- Analyst targets: aggregators disagree (StockAnalysis: 7 analysts, Hold, mean $35.50; Benzinga snapshot: JPM $76 to $62 on Aug 11, KBW $37 to $34 on Aug 7; KeyBanc downgrade Nov 9). Not primary; context only.
- IR events page and conference calendar (403): no conference appearance found for May 10 to Nov 29, 2026 beyond the two earnings calls and a Nov 4 phone interview with Real Estate News. Earlier March 2026 CNBC and Decoder appearances pre-date the window.
- Segment profit: Zillow reports one segment; segment margins in the model are the author's allocation `[Estimate]`.
