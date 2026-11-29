# ABNB raw-source log (Resume catch-up and v7 migration, 2026-11-29)

Method: data.sec.gov XBRL JSON via `skills/kg-investment-analysis/scripts/xbrl.py` (xbrl/companyfacts.json) and the EDGAR submissions API for the filing list; www.sec.gov filings (8-K exhibits, 10-K, 10-Q, DEF 14A) and the Motley Fool call transcripts read in the built-in browser pane (document.body.innerText), then transcribed as labelled extracts (R1). WebSearch and WebFetch were used for analyst actions, peer data, press and the StockAnalysis/Yahoo market data; those are summaries, not primary text.

Stored:
- xbrl/companyfacts.json (default series, FY2019-FY2025 plus Q3 2026 balance-sheet instants)
- press-releases/2026-11-05_Q3-2026-shareholder-letter_EXTRACT.txt; 2026-08-06_Q2-2026-shareholder-letter_EXTRACT.txt; 2026-05-20_Summer-Release_and-market-data_EXTRACT.txt
- transcripts/2026-11-05_Q3-2026-call_EXTRACT.txt (full page read, quotes copied); 2026-08-06_Q2-2026-call_EXTRACT.txt (prepared remarks and keyword passages)
- filings/2026-11-05_10-Q-Q3_EXTRACT.txt; filings/2026-Q2-Q4_Form4-sweep_EXTRACT.txt; proxy/2026-04-24_DEF14A_incentives_EXTRACT.txt
- appearances/2026-05-10_to_2026-11-29_sweep_EXTRACT.txt
- shareholder-letters/2026_Q1_letter_url.txt (pre-existing)

Gaps (Workflow A / Resume):
- 10-Ks FY2021-FY2024 not read; the five-year series comes from XBRL frames. FY2025 10-K read for geography, key metrics, Adjusted EBITDA and FCF reconciliations; Item 1A was searched by keyword, not read in full, so no year-over-year Item 1A diff and no "[NEW in FY25 10-K]" tags beyond the targeted checks.
- Q1 2026 letter and call, the Q2 and Q3 10-Q segments other than Q3, and the Q2 10-Q were not re-read; Q1 figures come from the prior page's transcription (the Q1 letter URL is in shareholder-letters/). FY2022-23 GBV and Adjusted EBITDA come from the prior page.
- Letters (R9 pattern B: 5 fiscal years): FY2021-FY2025 letters not fetched. The promises ledger therefore uses the oldest verifiable commitments (Feb 2026 loyalty comment, 2025 launches, the FY2026 outlook) and not a 3-5 year look-back.
- Q2 call: prepared remarks read, Q&A searched by keyword only. Both calls are single secondary transcripts (Motley Fool); no second transcript cross-check and no audio.
- Appearances (R9): IR events page not reachable; no earnings-day CNBC or Bloomberg interview located for Aug 6 or Nov 5; no conference fireside transcript located. Chesky's How I Built This appearance (~Nov 2) is known only through a Fortune summary (WebFetch); Skift's Jun 17 AI-lab article was paywalled and read only in part.
- Form 4 XML on www.sec.gov not fetched; the insider table is OpenInsider's aggregation (41 rows, Jun 1 - Nov 20). Plan adoption details come from the 10-Q. Blecharczyk's reported 91,000-share gift (Yahoo Scout blurb) not verified. About 50 Form 144s not read. Schedule 13G/A filings (Aug 14, Nov 16) and the Jun 11 8-K (Item 5.07 annual meeting) not read.
- Analyst actions are from search-result summaries (Barchart, Stocktwits, TIKR, Coincentral, Benzinga); only the aggregate consensus and targets were checked on StockAnalysis. A reported Nov 9 upgrade (Sell to Neutral, $190) is from a German-language site and the firm is unconfirmed; one Citi item (target $158 from $135) was undated and left out.
- Booking Q3 2026 figures (Q4 room-night guide +1% to 3%, 37% alternative-accommodations mix) are from search summaries of its Nov 3 call; Expedia and Vrbo not reviewed. Booking multiples are StockAnalysis (Nov 29).
- Short interest from StockAnalysis (settlement date not shown).
- Summer Release (May 20) detail from Airbnb's newsroom headline and TechCrunch snippets, not a full read.
- Prior-page claims not re-verified: HotelTonight price, ~90% direct traffic, A-/Baa1 ratings, prior analyst list.
