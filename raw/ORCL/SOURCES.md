# ORCL raw sources and gaps

First ingest: 2026-12-15 (Workflow A, v7). The container could not reach sec.gov or Yahoo, so the SEC XBRL company-facts JSON and Yahoo price history were read through the owner's browser and reduced to the extracts below. Releases and transcripts were read through WebFetch summaries, not verbatim.

## Stored here

| File | What | Verbatim? |
|---|---|---|
| `filings/xbrl_companyfacts_extract_2026-12-15.md` | Annual FY2022–FY2026 and Q1 FY2027 series from the SEC XBRL company-facts API (CIK 1341439) | Figures exact; selection is an extract |
| `press-releases/2026-12-14_Q2FY27_release_extract.md` | Q2 FY2027 earnings release figures and guidance | Summary extract |
| `transcripts/2026-12-14_Q2FY27_call_extract.md` | Q2 FY2027 call: quotes cross-checked across Investing.com and Benzinga transcripts | Verbatim excerpts |
| `analyst-reports/2026-12-15_Bespoke_ORCL_extract.md` | Bespoke Premium items on Oracle (owner's subscription), summarized | Summary with short quotes |

## Gaps (logged, not fabricated)

- **10-Ks FY2022–FY2026**: text not stored; Item 1A not diffed year over year; multi-year numbers come from XBRL. FY2026 10-K: https://s23.q4cdn.com/440135859/files/doc_downloads/2026/09/10K_Bookmarked.pdf
- **Q2 FY2027 10-Q**: not yet filed at ingest; current RPO and uncommenced lease commitments pending.
- **Q1 FY2027 call**: read through ERP Today's summary only (management statements paraphrased there).
- **DEF 14A (Sep 25, 2026)**: incentive design read through Calcalist and StockTitan summaries, not the filing text; Ellison's ownership percentage not captured.
- **Shareholder letters**: Pattern C. Oracle publishes no standalone letter; the proxy carries the board letter (not parsed).
- **Appearances**: sweep found the Oct 28, 2026 investor day and the Dec 14 call; no December media interviews found.
- **Form 4s (90 days) and short interest**: not pulled; free short-interest pages were stale.
- **Bespoke**: earnings-call recaps are Institutional-tier teasers; Morning Lineups restricted.
