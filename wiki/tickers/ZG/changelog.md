# ZG — Changelog

*Append-only. Most recent entry first. Format defined in CLAUDE.md.*

---

## [2026-11-29] — Paused (Workflow C.1)

**Trigger**: User-directed pause — no longer tracking this ticker.
**Last Active Baseline**: 2026-11-29 v7 migration

### Status
- **Thesis**: Unchanged (frozen at pre-pause state)
- **Verbs at pause**: Watch (≤$27) / Hold

**Next trigger**: none while Paused; `resume {t}` runs a catch-up.

---

## [2026-11-29] — Material Events + v7 Migration

**Trigger**: Q2 2026 print (2026-08-05), FTC settlement (2026-08-24, order entered 2026-08-28), Zillow Offers securities class action settlement (2026-10-27), Q3 2026 print and flat Q4 guide (2026-11-04). Page migrated from v3.0 to a v7 full deep dive.
**Sources**: [Q3 release](https://www.sec.gov/Archives/edgar/data/0001617640/000161764026000068/q32026991.htm), [Q3 10-Q](https://www.sec.gov/Archives/edgar/data/1617640/000161764026000069/z-20260930.htm), [Q3 call](https://www.roic.ai/quote/Z/transcripts/2026-year/3-quarter), [Q2 release](https://www.sec.gov/Archives/edgar/data/0001617640/000161764026000050/q22026991.htm), [FTC order](https://www.ftc.gov/news-events/news/press-releases/2026/08/ftc-secures-order-resolving-antitrust-concerns-zillow-redfin-agreement), [8-K Oct 27](https://www.sec.gov/Archives/edgar/data/1617640/000161764026000063/z-20261027.htm), [2026 proxy](https://www.sec.gov/Archives/edgar/data/1617640/000161764026000031/z-20260415.htm); stored extracts in raw/ZG/, gaps in raw/ZG/SOURCES.md.

### Scorecard
- FTC trial forces an unwind of the Redfin rental-syndication deal — 🔴 Fail — settled before trial; nine-year non-compete removed, Redfin relaunches within six months, partnership runs to 2030; Rentals still +26% in Q3
- Revenue growth at or above 12% in Q2 and Q3 — 🔴 Fail — Q2 +18%, Q3 +7% ($724M vs. $745–760M outlook); FY guide cut from mid-teens to 10–11%
- Zillow.com visitors not down more than 10% for two quarters — ✅ Pass — unique users −2% and −3%; 77% of category visitors (Comscore)

### Changed
- Page rebuilt as a v7 deep dive; valuation now on owner earnings (SBC about $300M a year, adjusted EPS $1.93 vs. owner EPS $0.88 for 2026E).
- Scenarios (5-year, FY2031): Bull $98 (20%) / Base $54 (50%) / Bear $12 (30%); Bear probability up from 25% after the Q3 miss.
- Outsider grade Outsider-leaning → Steward (not Outsider): $846M of buybacks in 9M 2026 at about $43 average, $626M of it in Q1 near $46, only $20M in Q3; stock now $31.
- BAIT Triple (B/A/I) → Behavioral only; Informational edge gone with the FTC case closed and no disclosure of revenue per connection.
- Cash and investments $1.3B → $707M; $212.5M settlement still to be paid (about $48M insured).
- CEO start date corrected to Aug 7, 2024 (prior page said Nov 2024).

### Status
- **Thesis**: Weakened
- **PW EV**: $75 → $50 · **PW return/yr**: n/a (old page: ~13% at $41.43) → 10.0% (hurdle 13%) · **R/R**: ~4:1 → 3.6:1 · **BAIT**: Triple → B only
- **Verbs**: non-holder Watch (entry ≤$27) · holder Hold

**Next trigger**: Q4 2026 results (mid-February 2027); the 2027 guide and Preferred above 75% of connections.

---

## [2026-05-10] — Q1 2026 Earnings + v2.14 Migration

**Trigger**: Q1 2026 earnings print (2026-05-06); FTC motion-to-dismiss denied (2026-05-07); Zillow + Realtor.com Preview syndication announcement (2026-05-05). Weekly Workflow B with lazy v2.9 → v2.14 schema migration.

**Sources reviewed**:
- [Q1 2026 PR (PRNewswire)](https://www.prnewswire.com/news-releases/zillow-group-reports-first-quarter-2026-financial-results-302764351.html)
- [Q1 2026 Shareholder Letter (PDF)](https://s24.q4cdn.com/723050407/files/doc_earnings/2026/q1/presentation/Zillow-1Q26-Shareholders-Letter.pdf)
- [Q1 2026 Earnings Call Transcript (Motley Fool)](https://www.fool.com/earnings/call-transcripts/2026/05/06/zillow-zg-q1-2026-earnings-call-transcript/)
- [Q1 2026 Earnings Call Transcript (Investing.com)](https://www.investing.com/news/transcripts/earnings-call-transcript-zillows-q1-2026-earnings-beat-expectations-93CH-4666010)
- [FTC motion-to-dismiss denied — RISMedia (2026-05-07)](https://www.rismedia.com/2026/05/07/ftc-zillow-redfin-may-ruling-case-proceeds/)
- [FTC denial — Law360](https://www.law360.com/articles/2474812/zillow-redfin-can-t-escape-ftc-s-antitrust-suit-over-ad-pact)
- [Zillow + Realtor.com Preview announcement (Zillow IR)](https://investors.zillowgroup.com/investors/news-and-events/news/news-details/2026/Zillow-and-Realtor-com-set-a-new-standard-for-pre-market-transparency-extending-Preview-listings-to-buyers-across-both-platforms/default.aspx)
- [Analyst cuts — JPM ($76), KBW ($50), Mizuho ($53 Neutral), KeyCorp ($65), DA Davidson](https://www.investing.com/news/analyst-ratings/mizuho-cuts-zillow-stock-price-target-on-peer-multiple-contraction-93CH-4666630)
- [Yahoo Finance — Z live price ($41.43, May 8 2026)](https://finance.yahoo.com/quote/Z)
- [MarketBeat — ZG short interest](https://www.marketbeat.com/stocks/NASDAQ/ZG/short-interest/)
- [Nasdaq — Z insider activity](https://www.nasdaq.com/market-activity/stocks/z/insider-activity)

### What Changed

- **Header**: Schema v2.9 → v2.14; Last Updated 2026-04-26 → 2026-05-10; Live Price $45.41 → $41.43 (May 8 close, post-Q1 selloff)
- **§0 Summary**: Migrated to v2.14 4-part format (Rule #18): Thesis sentence + verb line; Scenario Table (5-yr FY2031 per Rule #26); KPI Strip; Why / Why not / Next read. Verb line updated: Non-holder Initiate below $50; Holder Hold / selectively add $38–45.
- **Business Overview**: Updated Showcase penetration 1.7% → 4.3% (Q1 2026); added Q1 actuals ($708M, 26% EBITDA margin, $46M GAAP NI); updated buyback to $626M / 13.5M shares Q1; cash $1.3B → $788M.
- **Pivotal Question**: Refreshed to reflect FTC motion denied; management "not planning for housing market to improve."
- **Key Stats Snapshot**: Fully refreshed with Q1 2026 actuals, Q2 guide, analyst post-cut targets, Showcase 4.3%, mortgage $1.5B +96%, cash $788M.
- **§1**: Added Q1 2026A column and Q2 2026E column to quarterly trajectory table; updated Mortgages and Rentals segment commentary with Q1 actuals (Mortgages +96%, Rentals +42%, multifamily +57%).
- **§2**: Added Q1 2026 segment revenue column (Residential $450M +8%, Mortgages $64M +56%, Rentals $183M +42%, Total $708M +18%).
- **§4 Management**: Added Q1 2026 letter quotes (CFO "not planning for housing to improve"; CEO platform framing; $20M Q2 legal headwind decomposed). Extended 5-yr arc table with Q1 2026 row.
- **§5 Strategic Growth**: Updated Showcase to 4.3% (from 1.7%); updated Mortgages to +96%; updated Rentals KPIs (2.7M avg monthly listings, 76K multifamily +38%); added Zillow + Realtor.com Preview syndication as new #4 growth vector.
- **§6 Key Risks**: FTC risk row upgraded from "motion-to-dismiss pending" to "motion DENIED May 7 — trial on accelerated timeline"; impact raised to High; probability raised to 55% (trial)/30% (unwind); added $20M Q2 legal cost quantification and Zillow + Realtor.com counter-moat framing.
- **§8 Valuation**: Multiples updated to $41.43 / $9.5B EV (from $45.41 / $10.5B). EV/EBITDA FY26E: 14× → 13×. Analyst consensus updated to reflect post-cut landscape (JPM $76, KBW $50, Mizuho $53, KeyCorp $65).
- **§9 Catalyst & Sentiment**: Fully refreshed. Q1 earnings event (beat on revenue and EBITDA; Q2 guide softer). FTC denial event. Preview syndication event. Analyst cuts enumerated. Short interest updated to 1.4% of float (benign). Insider selling flagged ($6.9M net). Upcoming catalysts refreshed (FTC trial, Preview launch, Q2 earnings).
- **§10 BAIT**: I downgraded from Moderate to Moderate (with qualifier) — FTC denial reduces informational edge on litigation outcome. T: updated to reflect $41 / 6% above 52-wk low. BAIT verdict: conviction Moderate (from Moderate-High) given FTC trial proceeding + $626M buyback reducing balance-sheet buffer.
- **§11 Scenarios**: Migrated from 3-year (FY28) to **5-year terminal (FY2031E)** per Rule #26. Bull $95/30% → $120/25%; Base $68/50% → $78/50%; Bear $30/20% → $25/25%. Bear probability raised (FTC trial proceeding; CSGP risk more visible). Bull probability reduced (housing still stuck).
- **§12 PW EV**: Recomputed on 5-yr basis: PW EV $75 vs. prior $68.50 (spot declined significantly). Return +81% 5-yr / ~13% annualized. R/R 190%/40% ≈ **4.8:1 rounded to ~4:1** (improved from ~3.2:1 due to lower spot price).
- **§13 Recommendation**: Thesis sentence refreshed. Non-holder: Initiate below $50 (from "at $45"). Holder: Hold / selectively add (from Add aggressively). Entry zone maintained $35–50; Trim zone $85–105 (adjusted from $80–95); Exit $120+ (adjusted from $105+). FTC forced-unwind trigger moved to #1 position. Next review trigger updated to Q2 earnings (~Aug 2026).

### Thesis Status

- **Overall**: **Weakened slightly** vs. 2026-04-26 — operating data (Q1 beat: Showcase 4.3%, Mortgages +96%) strengthens the super-app execution thesis; but FTC motion denial (trial now proceeding), $626M buyback draining cash buffer, soft Q2 guide, and multiple analyst target cuts are net thesis-weakening factors. The thesis remains intact; conviction moves to Moderate from Moderate-High.
- **BAIT delta**: B Strong (unchanged), A Strong (strengthened — Showcase + Mortgages acceleration), I Moderate (downgraded — FTC denial reduces litigation informational edge), T Weak (unchanged; deeper in downtrend).
- **Price target delta**: Bull $95 (3yr) → $120 (5yr) | Base $68 (3yr) → $78 (5yr) | Bear $30 (3yr) → $25 (5yr). PW EV $68.50 (3yr, $45 spot) → **$75 (5yr, $41 spot)** — higher PW EV dollar despite lower spot, because 5-yr horizon captures more super-app compounding. R/R 3.2:1 → **~4:1**.
- **Catalyst & Sentiment delta**: Stock –8.4% post-Q1 print (Q2 guide miss + FTC denial on same day). Multiple analyst targets cut $10–25. Short interest ~1.4% (benign). Insider selling $6.9M (modest negative signal).

### Recommendation

- **For a non-holder**: 🟢 **Initiate** below $50 — PW EV $75 (+81%), R/R ~4:1, near 52-wk low; FTC trial is the risk gate.
- **For a current holder**: 🟡 **Hold** near-term; selectively add at $38–45 if FTC dislocation creates further opportunity.

**Next review trigger**: Q2 2026 earnings (~Aug 2026); FTC trial developments (accelerated timeline = potential H2 2026 resolution).

---

## [2026-04-26] — v2.9 Schema Retrofit

**Trigger**: v2.9 schema migration (15 → 13 sections + Rules #19–#26 application). Single-ticker serial run.

**Sources reviewed**:
- [Yahoo Finance — Z](https://finance.yahoo.com/quote/Z) live price ($45.41 close 2026-04-24)
- [Q4 2025 Shareholder Letter](https://s24.q4cdn.com/723050407/files/doc_earnings/2025/q4/presentation/Zillow-4Q25-Shareholders-Letter.pdf) (saved to `raw/ZG/shareholder-letters/2025_Q4_letter.pdf`)
- [Q4 2025 PR (PRNewswire)](https://www.prnewswire.com/news-releases/zillow-group-reports-fourth-quarter-and-full-year-2025-financial-results-302684089.html)
- [10-K FY2024 (SEC EDGAR HTML)](https://www.sec.gov/Archives/edgar/data/1617640/000161764025000016/z-20241231.htm) — full fetch returned 403; secondary parsed via search results + [last10k.com](https://last10k.com/sec-filings/zg/0001617640-25-000016.htm)
- [Redfin-Zillow rental syndication news](https://www.redfin.com/news/redfin-zillow-syndication/)
- [FTC litigation tracker — Inman](https://www.inman.com/2026/04/08/over-460k-documents-and-counting-catch-up-on-the-ftcs-legal-battle-with-zillow-and-redfin/)
- [Public.com / stockanalysis.com / MarketBeat](https://stockanalysis.com/stocks/z/forecast/) (analyst consensus)
- [Fintel](https://fintel.io/ss/us/zg) (short interest)

### What Changed
- **Schema**: Migrated 15-section → 13-section v2.9. Old §1 (Why Exist) folded into Business Overview + Pivotal Question header; old §3 (Geo) + §4 (Revenue Mix) merged into new §2; standalone Moat Assessment block retired (Rule #23) — all moat content now lives in §3.
- **§3 Moat & Landscape**: Added named-competitor table (Realtor.com / CSGP / RKT-Redfin / Apartments.com / RKT / Better.com / ANGI) with market positions and threat-vector reads (Rule #24).
- **§6 Risks**: Materiality-filtered per Rule #25 — dropped boilerplate; kept (a) CSGP/Homes.com $1B marketing assault (peer-differentiated, *not fully priced in*), (b) **FTC suit over $100M Redfin rental-syndication deal** [NEW — replaces prior single-line "Rocket-Redfin disintermediation" framing], (c) housing turnover trough, (d) Rocket-Redfin mortgage-attach overlap (re-scoped post-syndication-deal), (e) NAR ARPU compression, (f) MLS termination, (g) discretionary capex bet on LO+rentals salesforce, (h) state AG suits. Replaced 5-yr Risk Factor table with synthesis paragraph (Rule #21).
- **§4 Management**: Added Recent Management Commentary subsection (Rule #19, Pattern B — quarterly letters); 5-yr strategic-framework arc covering iBuying-shutdown → super-app pivot → Wacksman-era profitability.
- **§9 Catalyst & Sentiment**: Refreshed live price ($45.41 vs prior $45.63), Q4 25 / FY25 actuals, Q1 26 guide, FY26 outlook (mid-teens revenue / ~30% Rentals / margin expansion), FTC litigation timeline, $232M Q4 buyback.
- **§11/§12 Bull/Bear/Base + PW EV**: Refined to use FY28 horizon; PW EV $68.50 (+51%); R/R **3.2:1** (Rule #26 anchored to §11 midpoints) — replaces prior unanchored framing.
- **§13 Recommendation**: Refreshed thesis-break triggers — added FTC-forced-unwind trigger, 12% revenue-deceleration trigger, Rentals-share trigger.
- **Material thesis shift**: Discovery of the **$100M Zillow-Redfin rental-syndication deal** (Feb 2025) reframes the prior "Rocket-Redfin disintermediation" as *partial competition + partial partnership*. Rentals share went 54% → 63% on this deal; FTC suit over the deal is now the live regulatory wildcard, replacing pure competitive disintermediation as the dominant near-term overhang.
- **Verified live price**: $45.41 (Z) vs prior wiki $45.63 (ZG); within rounding for ZG/Z share-class proxy.

### Thesis Status
- **Overall**: **Strengthened** vs. v2.5 — operating data (first profitable year, Mortgages +37%, Rentals +39%, FCF +36%) confirms super-app monetization is converting; competitive narrative softened by Redfin syndication-deal mitigant.
- **BAIT delta**: B Strong (unchanged), A Strong (strengthened — $420M FCF + 24% margin record), I Moderate (strengthened — FTC base-rate-dismissal signal under-modeled), T Weak (unchanged).
- **Price target delta**: Bull $95 (unchanged) | Base $68 (unchanged) | Bear $30 (unchanged). PW EV $68 (+51%, unchanged).
- **Catalyst & Sentiment delta**: Short interest 7.9% (unchanged); analyst median $81–84 (vs prior $86–92 — modest cut as targets adjusted to current spot); FTC litigation now active wildcard.

### Recommendation
- **For a non-holder**: 🟢 **Initiate** at $45 — asymmetric setup; PW EV +51%; deepest behavioral mispricing in housing complex.
- **For a current holder**: 🟢 **Add** in $40–50 zone — buy the cycle trough + FTC overhang.

**Next review trigger**: Q1 2026 earnings — early May 2026.

---

## [2026-04-24] — v2.2 Initial Ingest (Workflow A)

**Trigger**: User added ZG to wiki on 2026-04-24 as part of a 25-ticker expansion batch (Group E).

**Sources reviewed**:
- Yahoo Finance live price (2026-04-24)
- Zillow Q4 2025 / FY2025 press release (2026-02-10, PRNewswire)
- Q4 2025 earnings call transcript (Motley Fool, Seeking Alpha, 2026-02-10)
- HousingWire coverage of Rocket-Redfin combination
- MarketBeat, public.com, stockanalysis.com (analyst consensus, April 2026)
- Nasdaq, Fintel (short interest 7.89%)
- GuruFocus (April 2026 valuation update)
- Zillow IR site

### What Changed
- Initial compilation; no prior wiki content
- Live price verified $45.63 (Yahoo Finance, April 24, 2026)
- Captured –49% drawdown from $90 highs and Rocket-Redfin overhang as central setup
- Documented strong segment-level execution (Mortgages +39%, Rentals +45%)

### Thesis Status
- **Overall**: Initiated — Constructive (dominant marketplace at deep cycle trough)
- **BAIT signal**: Triple overlap (B + A Strong + I Moderate); T Weak
- **PW EV**: $69 (3-yr) vs. $45.63 spot = +51% upside

### Recommendation
- **For a non-holder**: **Initiate** — Asymmetric entry at $45.63; PW EV +51%, median analyst target +88–102%
- **For a current holder**: **Add** — Concentrate adds in $40–50 zone

**Next review trigger**: Q1 2026 earnings — early May 2026
