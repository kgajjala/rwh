# LOW sources and gaps (migration 2026-11-29)

Fetched: data.sec.gov XBRL company facts (xbrl/xbrl.json, extra.json) and submissions index; Yahoo chart API 1y daily (xbrl/low_1y.json); WebFetch of Q3/Q2 8-K Ex-99.1, 8-Ks (Aug 28, Nov 13), DEF 14A summary page, StockAnalysis forecast and statistics, conference announcement, Retail TouchPoints Q2 coverage, Singju Post Q3 transcript.

Gaps (logged, not fabricated):
- FY2025 10-K Items 1A/7/7A and the Q3 10-Q not read in full; no new-vs-prior risk-factor tag.
- DEF 14A: only the summary section read; incentive weights, FY2025 payouts and say-on-pay result not captured. June 2, 2026 annual-meeting vote (Item 5.07) not read.
- Q2 FY2026 full transcript (LSEG PDF) did not decode; Q2 quotes are from Retail TouchPoints. Q3 quotes are from a summary of the Singju Post transcript; second-transcript cross-check pending.
- Form 4 insider filings not read.
- Letters (5 years) and 10-Ks FY2021-24 not stored as text; XBRL used for the multi-year series. FY2021-24 comparable sales and FY2025 adjusted operating margin (12.1%) carried from the prior page's cited press releases, not re-verified.
- December 2022 investor-day targets not found; December 2024 targets from secondary summaries (Retail Dive/Quartr).
- FBM/ADG sales and EBITDA not disclosed; segment split is a derived estimate.
- Analyst table limited to StockAnalysis November actions.
