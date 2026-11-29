# INTU source log (v7 migration, 2026-11-29)

Stored in raw/INTU/ this pass (R1):
- press-releases/2026-11-19_Q1-FY27_earnings.txt: Intuit Q1 FY2027 earnings release (IR page 1331), HTML stripped to text with curl and a browser User-Agent.
- press-releases/2026-11-19_Q1-FY27_fact-sheet.txt: IR fact sheet PDF text via PDFKit; the financial tables in it are images and did not extract.
- transcripts/2026-11-19_Q1-FY27_prepared-remarks.txt: IR prepared-remarks PDF (Q1_FY27_Earnings_Script.pdf), full text via PDFKit. This is the script, not the live Q&A.
- investor-day/2026-09-17_investor-day_notes.txt: labelled extract from the guidance release and a Quartr summary.
- xbrl/annual.json, xbrl/extra.json: data.sec.gov company facts (CIK 896878).

Read through WebFetch (summaries, not stored): the Q1 8-K and Ex. 99.01 on sec.gov, the Mailchimp 8-K (Bending Spoons), the recast 8-K, FY2026 10-K characters 0-300,000 (segment operating income, debt, repurchases, restructuring), DEF 14A characters 0-200,000, Yahoo Finance and StockAnalysis quote and statistics pages, Yahoo Finance and Investing.com analyst pieces, Panabee and BigGo summaries of Q1.

Gaps:
- www.sec.gov Archives pages 403 to curl; the Q1 10-Q was not read (the credit-loss allowance and nonaccrual figures come from a third-party AI summary and are tagged).
- No Q1 FY2027 live-call Q&A transcript was found; quotes are from the IR prepared remarks. Analyst questions are from a BigGo summary.
- FY2026 10-K Item 1A was read in part and not diffed paragraph by paragraph against FY2025 (R10). Item 7 MD&A customer metrics (QuickBooks paying customers, TurboTax units) were not found in the portion read; the FY2026 figures are from the Q4 FY2026 call.
- DEF 14A: the beneficial-ownership table and PSU metric weights beyond relative TSR were not read.
- Investor Day: no slides or transcript retrieved; long-term ranges and customer metrics rest on a Quartr summary. IR events page not fetchable; appearance sweep found no media, podcast or conference transcripts in the window.
- Shareholder letters: Pattern C (no standalone CEO letter), so no five-year letter arc.
- Form 4: November 2026 filings were not retrieved (search found none); the January 2026 sale is from search results.
- Segment recast: the August 2026 recast of FY2024-FY2026 segment margins is in the 8-K Ex. 99.01 and the fact sheet images; not extracted, so segment tables use pre-recast figures.
- Short interest and consensus are from StockAnalysis (Nov 27). The class action (Baldwin v. Intuit) is carried forward from the August entry.
- Mailchimp operating income: only a third-party summary of the 10-Q ($202M Q1 segment profit before unallocated costs); the 10% of earnings estimate in the Valuation chapter is the author's.
