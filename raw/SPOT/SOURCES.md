# SPOT source log (v7 migration, 2026-11-29)

Stored in raw/SPOT/:
- shareholder-letters/2026-Q2_deck.txt and 2026-Q3_deck.txt: full text of Spotify's Q2 (Aug 4) and Q3 (Oct 22) 2026 shareholder decks, which carry the financial statements, segment data, KPIs and guidance. Q3 deck downloaded from https://investors.spotify.com/files/content_files/Q3-2026-Shareholder-Deck-FINAL.pdf, Q2 from s29.q4cdn.com (curl with a browser User-Agent); text extracted with PDFKit.
- xbrl/ifrs_annual_extract.json: annual IFRS values (EUR) from the SEC XBRL company-facts API (data.sec.gov, CIK 1639920): revenue, gross profit, operating income, net income, operating cash flow, capex, SBC, shares, buybacks, balance-sheet items, FY2019-FY2025.

Read but not stored (links in the report): Spotify newsroom Q2 and Q3 2026 earnings pages and the Investor Day recap (WebFetch); Motley Fool Q2 2026 transcript and the EarningsWhispers Q3 2026 transcript page (WebFetch summaries with attributed short quotes, not verbatim); Fortune's May 26 Investor Day CFO article; Music Business Worldwide's Q3 and Q2 write-ups; Yahoo Finance quote page and chart API (prices.py, EUR/USD); StockAnalysis statistics and forecast pages.

Gaps:
- The 2026-02-10 and 2025-11-04 transcript files in transcripts/ were placeholders from the earlier page (155 bytes) and are not full transcripts. No verbatim Q2 or Q3 2026 transcript was retrieved; quotes below come from WebFetch extracts and are short and attributed. Q&A pushback is therefore thin.
- Spotify files 6-K and 20-F; www.sec.gov Archives pages were not opened. The FY2025 20-F Items 1A, 7 and 6 (compensation) were not re-read in this pass; the Item 1A year-over-year comparison (R10) was not redone, and risk flags come from the deck forward-looking-statement list, the calls and the earlier page. Executive pay structure and performance metrics were not found (the 2026 AGM filing covers director pay only); the incentive table says so.
- Form 4: Spotify is a foreign private issuer; Section 16 reports are not filed. Insider data is limited to the earlier page's Form 4/Form 144 notes (April 2026) and was not refreshed.
- Appearance sweep: IR events (Investor Day May 21, Q2 and Q3 calls, webcasts) found. No Ek interview, earnings-day television interview or podcast was located in the window; a Stocktwits item describes a co-CEO "Spotify is an AI agent" remark that was not traced to a venue and is not used.
- Segment history before 2023 is on the old basis; FY2025 segment split (Premium 15.4B, Ad-Supported 1.8B) is derived from quarterly reclassified figures and the Q1 2025 split is an estimate.
- Short interest, analyst consensus and EPS estimates are StockAnalysis figures (S&P Global); consensus EPS is in EUR on that page.
