# CRM sources and gaps (ingest 2026-12-02)

Salesforce, CIK 1108524, fiscal year ends Jan 31 (FY2027 = year ending Jan 31, 2027). XBRL frame CY2025 = FY2026.

## Read (text via the built-in browser on sec.gov; curl is 403 on www.sec.gov)
- Q3 FY27 release, 8-K Ex. 99.1, filed 2026-12-02 after the close: https://www.sec.gov/Archives/edgar/data/1108524/000110852426000258/crm-q3fy27xexhibit991.htm
- FY26 10-K (filed 2026-03-02), Item 1 and MD&A: https://www.sec.gov/Archives/edgar/data/1108524/000110852426000060/crm-20260131.htm
- Q2 FY27 10-Q (filed 2026-08-27), Note 8 debt, Note 9 ASR: https://www.sec.gov/Archives/edgar/data/1108524/000110852426000190/crm-20260731.htm
- 2026 proxy (DEF 14A, 2026-04-16): https://www.sec.gov/Archives/edgar/data/1108524/000110852426000085/crm-20260416.htm
- Investor Day deck, Sept 16 2026 (8-K Ex. 99.1; images + text): https://www.sec.gov/Archives/edgar/data/1108524/000110852426000210/investorday2026.htm
- 8-Ks: Braze (Oct 20), Tallapragada step-down (Aug 5), CAO appointment (Jun 2), ASR delivery (Mar 16).
- Q2 FY27 call transcript (IR PDF): transcripts/2026-08-26_Q2-FY27_call.txt
- XBRL company facts: filings/xbrl_companyfacts_series.json

## Gaps
- Q3 FY27 call (2026-12-02 5pm ET) happened after this ingest; no transcript exists yet. Q3 10-Q not yet filed. The Q3 update must read both.
- Investor Day Q&A (Sept 16) and Dreamforce keynote: slides only, no transcript fetched.
- FY2022-FY2025 10-Ks and annual letters: Salesforce publishes no shareholder letter (Pattern C); numbers come from XBRL and the FY26 10-K.
- Contentful price not found in a primary source. Fin price ($3.6B) from a third-party summary of the June 15 release.
- Form 4 XML (www.sec.gov blocked to curl) and short interest: not read; third-party ranges only.
- Appearances sweep: earnings-day CNBC with Dario Amodei (Aug 26) referenced in the Q2 transcript; no other transcripts retrieved.
