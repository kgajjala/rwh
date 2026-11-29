# ONON source log (migration to v7, 2026-11-29)

| Item | Status |
|---|---|
| SEC submissions + XBRL company facts (IFRS, CIK 1858985) | Saved to xbrl/ (curl worked on data.sec.gov). IFRS tags (ifrs-full), not us-gaap, so scripts/xbrl.py default tag list does not apply; annual series read directly (revenue, gross profit, operating profit, OCF, capex, SBC, inventories, cash, leases, equity). No diluted-share or net-income tags in facts; net income and EPS from the prior page and the release. |
| Q3 2026 6-K, press release (Ex 99.1) and MD&A (Ex 99.2), filed 2026-11-10 | www.sec.gov via WebFetch worked; summarized extract saved. Not verbatim. |
| Q3 2026 call transcript | GAP: no verbatim transcript (Motley Fool 404; Zacks bot-check). Secondary summaries only. |
| Investor Day 2026-09-22 deck and 6-K | GAP: deck not retrieved; targets from three secondary sources that agree on the 2029 figures. |
| 20-F FY2021-FY2025 Item 1A/7 text | GAP: 20-F not re-read this pass; risk evolution carried from the prior page. |
| Incentive metrics | GAP: Swiss company, no US proxy; compensation report (annual report) not retrieved. The incentive table says so. |
| Form 4 | Sept 24 2026 filing read (Durkin, tax withholding on RSU release, code F). EDGAR submissions list shows no open-market buys since the Aug 14 founders cluster; other Sept 23/28 Form 4s not individually opened. |
| Short interest | stockanalysis.com 2026-11-27: 24.76M shares, 7.41% of shares outstanding, 9.96% of float. |
| Appearances (R9) | Q3 call (secondary), Investor Day 9/22. No CNBC/Bloomberg earnings-day interview found for Nov 10 (searched), no podcast, no broker conference in window; IR calendar is JS-rendered. |
| Q3 2025 inventory | GAP: year-over-year inventory growth at Q3 not obtained; sequential vs year-end used. |
| Analyst actions after Q3 | GAP: only partial (UBS $73 to $65 on 11/11 per Yahoo; Cantor initiation Overweight $46; Jefferies Underperform $20). No full action table. |
