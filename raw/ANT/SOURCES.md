# ANT — Sources and gaps (first ingest, 2026-12-16)

Anthropic, PBC · CIK 2130357 · Nasdaq: ANT · IPO Nov 19, 2026 at $83.

## Filings (EDGAR)
- S-1 (Oct 26, 2026): https://www.sec.gov/Archives/edgar/data/2130357/000162828026067168/anthropicpbc-sx1.htm
- S-1/A-1: https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/anthropicpbc-sx1ax1.htm
- S-1/A-2: https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm
- S-1/A-3 (Q3 2026 results): https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm
- S-1MEF: https://www.sec.gov/Archives/edgar/data/2130357/000162828026074904/anthropic-sx1mef.htm
- IPO website FWP: https://www.sec.gov/Archives/edgar/data/2130357/000162828026072949/anthropicpbc-fwpipowebsi.htm

## Gaps (log, never fabricate)
- www.sec.gov and data.sec.gov are blocked from the cloud container; the S-1/A was read through a web fetcher that stops at ~120,000 characters, so the full MD&A tables, the complete Item 1A text and the Q3 cash-flow statement were not stored. Several figures (quarterly splits, H1 cost lines, revenue mix, commitments by counterparty) come from third-party reads of the S-1 (sec-api.io, DataStudios, TechFlow) and are cited as such.
- No 10-K yet (first one ~Feb–Mar 2027); no DEF 14A (compensation from the S-1); no investor day; no shareholder letters (R9 pattern C gap: none exist yet).
- 424B4 final prospectus not read.
- Form 4 XML not pulled; short interest not yet reported in a source read.
- Since-IPO total-return chart pulled from Yahoo on the owner's Mac (Yahoo blocked from the container).
- XBRL company facts: none yet useful (first periodic report not filed).
