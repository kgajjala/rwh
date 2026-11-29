# SN — Changelog

*Append-only. Most recent entry first. Format defined in CLAUDE.md.*

---

## [2026-11-29] — Q2 and Q3 2026 earnings, v7 migration

**Trigger**: Q2 2026 (Aug 5) and Q3 2026 (Nov 4) beat-and-raise prints, with the stock up 112% since the May 10 page. Material event on a pre-v7 page, so the update was done as a full v7 deep dive with these events as its first update note ([update note](report/updates/2026-11-29.md)).
**Sources**: [Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0001957132/000195713226000055/exhibit991pressreleaseofsh.htm), [Q3 10-Q](https://www.sec.gov/Archives/edgar/data/1957132/000195713226000056/sharkninja-20260930.htm), [Q2 2026 release](https://www.sec.gov/Archives/edgar/data/1957132/000195713226000047/exhibit991pressreleaseofsh.htm), [FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1957132/000195713226000015/sharkninja-20251231.htm), [DEF 14A](https://www.sec.gov/Archives/edgar/data/1957132/000195713226000022/sharkninja-20260427.htm), Form 4s, AGM and waiver 8-Ks; extracts and gap log in `raw/SN/` (SOURCES.md).

### Scorecard
- Q2 adjusted gross margin recovers above Q1's 49.2% — 🔴 Fail — 48.7% in Q2; Q3's 55.9% was refund-lifted, about −100 bps without it
- No two consecutive quarters below 8% growth; adjusted EBITDA margin ≥15% — ✅ Pass — +22.2% and +21.2%; 15.0% and 23.3%
- No controlling-holder secondary above $1B below $110 — ✅ Pass — private sale by Chairman Wang on Jul 10 near $150, size undisclosed

### Changed
- Page migrated from v3 (v2.14 layout) to v7; one-segment company modelled by four categories; valued on owner earnings because adjusted EPS excludes SBC; legacy sections replaced by the deep dive.
- Price $111.67 → $236.98 (Nov 27 close; 52-week $94.94–$237.69, 0.3% below the high). Multiple on FY2026 adjusted EPS about 18.5× → 35×.
- FY2026 guide: sales +11.5–12.5% → +18–19%; adjusted EPS $6.00–6.10 → $6.65–6.75.
- Scenarios (5-year, FY2031): Bull $210 → $287, Base $145 → $188, Bear $75 → $67 (probabilities 30/50/20 → 25/50/25); margin carried at 15.5% in the Base because Q3's gross margin was refund-lifted.
- Moat trend Narrow, widening → Narrow, stable (ex-refund gross margin −100 bps). BAIT Triple → Double (B+A). Outsider grade unchanged (Outsider-leaning; buyback was countercyclical).
- New flags: material weaknesses in internal control (FY2025 10-K), receivables at 95 days, nine-month OCF $107M vs net income $590M, SBC 2.3% of sales, CEO sale of 113,156 shares at ~$221 on Nov 6.

### Status
- **Thesis**: Weakened on valuation, strengthened on growth; business quality unchanged to better, margin of safety gone
- **PW EV**: $150 → $182 · **PW return/yr**: +6.0% → −5.1% (hurdle 13%) · **R/R**: 2.7 → 0.3 · **BAIT**: Triple → Double
- **Verbs**: non-holder Watch (entry ≤$99) · holder Trim. Change driven by price (zone crossed) and by new evidence on margin and cash conversion.

**Next trigger**: Q4 FY2026 release and FY2027 guide (Feb 2027, date TBA); FY2026 10-K (Mar 2027).

---

## [2026-05-10] — Earnings Q1 2026 + v2.14 Schema Migration

**Trigger**: Q1 2026 earnings reported May 6, 2026 (beat + raise). Lazy migration from v2.9 → v2.14 per user request.

**Sources reviewed**:
- [SharkNinja Q1 2026 press release](https://ir.sharkninja.com/news/news-details/2026/SharkNinja-Reports-First-Quarter-2026-Results/default.aspx) (May 6, 2026)
- [Q1 2026 earnings call transcript — Motley Fool](https://www.fool.com/earnings/call-transcripts/2026/05/06/sharkninja-sn-q1-2026-earnings-call-transcript/)
- [Investing.com Q1 2026 transcript summary](https://www.investing.com/news/transcripts/earnings-call-transcript-sharkninja-beats-q1-2026-earnings-expectations-93CH-4671757)
- [Yahoo Finance — SN](https://finance.yahoo.com/quote/SN) (live price $111.67, May 9, 2026)
- [stockanalysis.com forecast + statistics](https://stockanalysis.com/stocks/sn/forecast/) (consensus + short interest)
- [Canaccord PT raise — Investing.com](https://www.investing.com/news/analyst-ratings/canaccord-raises-sharkninja-stock-price-target-on-q1-expectations-93CH-4656074)
- [MarketBeat — SN forecast](https://www.marketbeat.com/stocks/NYSE/SN/forecast/) (Oppenheimer PT raise)
- [stocktitan.net Form 4 / OpenInsider](https://www.stocktitan.net/sec-filings/SN/) (insider activity)

### What Changed

- **Schema header**: v2.9 → v2.14; Last Updated 2026-04-26 → 2026-05-10.
- **Summary (Rule #18 v2.14)**: Fully rewritten as 4-part block — thesis sentence + verb line, scenario table (5-yr terminal), KPI strip (6 cells), Why/Why not/Next read bullets. Replaced 12-bullet v2.9 blob.
- **Business Overview**: Updated to reflect Q1 2026 as the current reporting period; added new Q1 products (Shark ChillPill, BlastBoss, Ninja Luxe Café, Crispi); noted "39 total subcategories" as of Q1 2026; updated FY26 guide to raised range.
- **Pivotal Investment Question**: Updated to reflect tariff de-escalation (SEA 20% → 10%) and Q1 international re-acceleration (+31.6%) as new data points; bear-case pivot from tariff to product-cycle-execution.
- **Key Stats Snapshot**: Full refresh — price $111.67, 52-wk range updated ($80.69–$133.99), market cap $15.8B, Q1 2026 actuals, raised FY26 guide, short interest updated (4.0%), analyst consensus updated (Strong Buy, median $145, Canaccord $161 high).
- **§1 Annual Financial Metrics**: Added Q1 2026 column to quarterly table (+15.6% / $235.4M EBITDA / $1.09 EPS / intl +31.6%); updated FY26 guide column to raised +11.5–12.5% / $1.29–1.30B / $6.00–6.10; annual table capex + shares updated.
- **§4 Management Commentary**: Added Q1 2026 call verbatim quotes (Barrocas tariff-tailwind, international confirmation; Quigley buyback pace / guidance); retained Q4 2025 quotes for arc context.
- **§5 Strategic Growth Initiatives**: Updated #1 (SEA tariff now 10%); #2 (Mexico + UK Q1 data); #3 (ChillPill + BlastBoss launched, 39 subcategories); #5 (beauty +40.8% Q1); #6 (buyback pace context).
- **§6 Key Risks**: Removed "tariff escalation" as primary risk; added "GM recovery fails in 2H 2026" as new Medium-High / not-priced-in risk; added "buyback pace de minimis" as Low-Medium / priced risk; re-rated tariff re-escalation to 20% probability (down from 25%) given SEA rate cut.
- **§8 Valuation**: Refreshed to $111.67 / $15.8B cap; updated multiples (P/E ~18.5×, EV/EBITDA ~12.0×); updated analyst consensus (median $145, high $161 Canaccord, low $101).
- **§9 Catalyst & Sentiment**: Full refresh — price $111.67, 52-wk range, analyst actions (JPM $144→$146, Canaccord $160→$161, Oppenheimer $140→$145); short interest 4.0% / 5.72M sh; insider table updated (CEO + CLO RSU vest/tax-cover Feb 28); Q1 earnings marked Delivered ✅; upcoming catalysts updated to Q2 ~Aug 2026.
- **§10 BAIT**: B-lens updated to reflect post-Q1 sell-on-news opportunity; A-lens updated (international re-acceleration and SEA tariff tailwind as new under-modeled analytical edges); I-lens updated with Q1 Mexico/UK details; T-lens updated ($111.67 below prior $115 support).
- **§11 Scenarios**: Migrated from 3-year (2028) to **5-year (2030E)** terminal per Rule #26. Bull raised from $185 → $210; Bear adjusted from $80 → $75; Base unchanged at $145. Probabilities 30/50/20 unchanged.
- **§12 PW EV**: Recomputed on 5-yr terminal — PW EV ~$150 vs. $111.67 spot (+34% / ~6%/yr). R/R improved from ~1.9:1 to ≈2.7:1 on 5-yr scenarios. Prior $144 PW EV was on 3-yr basis; noted for continuity.
- **§13 Recommendation**: Thesis sentence updated; entry zone widened slightly ($95–110 now includes current price at top edge); trim zone extended to $165–210; exit >$210; thesis-break triggers updated (GM-recovery failure added as new primary watch; JS Global secondary now flagged at <$110 = current price; buyback-removal de-prioritized).
- **Sources**: Added Q1 2026 PR + transcript + analyst action sources.

### Thesis Status

- **Overall**: 🟢 **Strengthened** — Q1 2026 delivered a beat + raise, international re-accelerated above plan (+31.6%), and SEA tariff rates halved. GM –100bps is real but explicable (1H tariff + resin); 2H recovery thesis is now the central watch. No thesis-break triggers activated.
- **BAIT delta**: A-lens strengthened (international re-acceleration + SEA tariff cut are newly under-modeled); B-lens opportunity opened (post-Q1 sell-on-news). Triple-lens maintained.
- **Price target delta**: Bull $185 (3-yr) → $210 (5-yr) | Base $145 (unchanged) | Bear $80 (3-yr) → $75 (5-yr) | PW EV $144 (3-yr) → $150 (5-yr)
- **Catalyst & Sentiment delta**: Q1 2026 earnings delivered (beat + raise); JPM + Canaccord + Oppenheimer raised PTs; short interest up modestly to 4.0%.

### Recommendation

- **For a non-holder**: 🟢 Initiate — at $111.67, post-Q1 sell-off is the entry; PW EV $150 (+34%, ≈2.7:1 R/R). Entry zone $95–110 = at or below current price.
- **For a current holder**: 🟢 Hold / Add on weakness — below $105 (200DMA) is a Add zone.

**Next review trigger**: Q2 2026 earnings (~Aug 2026). Primary watches: (1) adj GM recovery vs. Q1's 49.2%, (2) international growth pace vs. +31.6%, (3) second 2026 new-category reveal, (4) buyback deployment pace.

---

## [2026-04-26] — v2.9 Retrofit (Schema Migration + Primary-Source Refresh)

**Trigger**: Single-ticker serial v2.9 retrofit run. Migration from v2.5 (15 sections + standalone Moat block) → v2.9 (13 sections; old §1 retired; old §3 + §4 merged into new §2; Moat consolidated into §3 with mandatory Competitive Landscape per Rule #24).

**Sources reviewed**:
- [SharkNinja Q4 2025 / FY2025 press release](https://newsroom.sharkninja.com/sharkninja-reports-fourth-quarter-and-full-year-2025-results/) (Feb 11, 2026)
- [SharkNinja Q4 2025 earnings call transcript](https://www.fool.com/earnings/call-transcripts/2026/02/11/sharkninja-sn-q4-2025-earnings-call-transcript/) — Mark Barrocas + CFO Adam Quigley prepared remarks + Q&A
- [SharkNinja Q4 2024 / FY2024 release](https://newsroom.sharkninja.com/sharkninja-reports-fourth-quarter-and-full-year-2024-results/) (FY2024 verified: net sales $5.53B +30%, adj EBITDA $951M, 17.2% margin)
- [Yahoo Finance live price](https://finance.yahoo.com/quote/SN) (2026-04-24 close $115.74; markets closed weekend Apr 25–26)
- [SEC EDGAR FY2024 20-F HTML](https://www.sec.gov/Archives/edgar/data/1957132/000195713225000006/sharkninja-20241231.htm) — direct fetch returned 403; tagged `[link pending]`
- [stockanalysis.com / MarketBeat / TipRanks / Daily Political](https://www.marketbeat.com/stocks/NYSE/SN/) — analyst consensus, short interest, insider activity refresh
- Pattern note + Q4 2025 quote file written to `raw/SN/shareholder-letters/PATTERN-NOTE.md` and `raw/SN/transcripts/Q4-2025-call-2026-02-11-key-quotes.md`

### What Changed (mirroring v2.9 §1–§13 refresh)

- **Schema header**: v2.5 → v2.9; Last Updated 2026-04-25 → 2026-04-26.
- **Summary**: rewritten to ≤10 emoji-tagged bullets per Rule #18; added moat verdict line + capital-allocation signal line (inaugural $750M buyback).
- **Business Overview**: clarified SN is a Cayman foreign private issuer (files 20-F, not 10-K) — public since July 2023 spin from JS Global Lifestyle. Brand-level franchise expanded.
- **Pivotal Investment Question**: re-framed around the *operationally de-risked* China overhang ("~100% US volume can now be made outside China") rather than open-ended tariff risk.
- **§1 Annual Financial Metrics**: refreshed FY2024 to verified $5.53B / $951M / 17.2% margin (prior wiki had ~$5.5B / ~$890M / ~16% — now corrected to primary-source numbers); added cash $777M and inaugural buyback row to Key Stats.
- **§2 Revenue Mix & Geographic Split** (merged from old §3 + §4): added forward-looking direct-operator transitions + 2H 2025 intl +23.2% vs 1H +17.3%.
- **§3 Competitive Moat & Landscape**: NEW combined section per Rule #24. Added named-peer table (NWL, HELE, WHR, IRBT, BRG, COOK, Dyson, De'Longhi, Conair) with category overlap, share, threat vector, and explicit "how SN's moat differs" framing.
- **§4 Management & Leadership**: 🔴 **CFO correction — was incorrectly listed as "Patraic Reagan" in v2.5; corrected to Adam Quigley** (verified from Q4 2025 call). Added CJ Xuning Wang chairperson role. Added Recent Management Commentary subsection with verbatim Barrocas quotes from Q4 2025 call (Pattern C — no standalone letter; sub-5-yr coverage applies). Added multi-year strategic-framework arc (FY2023 → FY2026 guide).
- **§5 Strategic Growth Initiatives**: re-anchored to "manufacturing diversification — already executed" (top initiative) rather than "in progress."
- **§6 Key Risks**: Rule #25 materiality filter applied. **Down-weighted tariff escalation** (Medium-High vs. prior High; explicitly noted operational pivot has neutralized most of risk). **Added supply-chain transition cost-overrun** as a Rule #25(d) "large discretionary investment" risk and tagged "not priced in" in Notes. Replaced 5-year RF evolution table with 2–4 sentence synthesis paragraph (Rule #21).
- **§7 Industry Macro**: re-framed China-tariff sensitivity given operational pivot.
- **§8 Valuation**: refreshed comp set with tickers (NWL / HELE / WHR / YETI / COOK / BRG); EV/EBITDA at ~12.5× (vs prior ~13×) reflecting cash-buildup.
- **§9 Catalyst & Sentiment Tracker**: refreshed price/52-wk/short interest (corrected: ~3.7% per stockanalysis.com — prior 9.6% likely a labeling artifact); insider activity (added Quigley March 2026 small open-market sale); upcoming catalysts. Q4 2025 buyback authorization moved into Recent Corporate News.
- **§10 BAIT**: A lens upgraded to Moderate-Strong on the supply-chain-out-of-China analytical edge being structurally under-modeled by sell-side.
- **§11 Bull / Bear / Base**: probabilities preserved (30 / 50 / 20). Bull narrative now includes "$750M buyback executed at <$130 average" as a precondition.
- **§12 PW EV**: PW EV ~$144 (unchanged); added Rule #26-compliant R/R interpretation (~1.9:1 Bull/Bear; honest framing — favorable but not extreme).
- **§13 Recommendation**: thesis sentence rewritten to highlight the de-risked China pivot + inaugural buyback. Thesis-break triggers updated: dropped pure tariff trigger; added "Pause / removal of $750M buyback authorization" + tariff trigger now compound-conditional.

### Thesis Status

- **Overall**: 🟢 **Strengthened** vs. pre-v2.9 baseline. Same Initiate verb, same price targets — but the underlying support is materially better understood: the central thesis-risk (China-tariff overhang) has been operationally neutralized in a way the multiple does not yet reflect.
- **BAIT delta**: A lens upgraded Moderate → Moderate-Strong (sell-side under-modeling of supply-chain pivot). Triple-lens overlap retained; conviction Moderate-High.
- **Price target delta**: Bull / Base / Bear unchanged at $185 / $145 / $80; PW EV ~$144 unchanged.
- **Catalyst & Sentiment delta**: Inaugural $750M buyback (new); CFO correction (Quigley); short-interest figure corrected to 3.7%.

### Recommendation

- **For a non-holder**: 🟢 Initiate — preferred at $115.74; entry zone $95–105 for adding on weakness.
- **For a current holder**: 🟢 Hold / Add on weakness <$105.

**Next review trigger**: Q1 2026 earnings (early May 2026, estimated). Key items: tariff impact on 1H GM; buyback execution detail; international growth rate vs 2H 2025 +23.2%; commentary on two new 2026 categories.

---

## [2026-04-24] — v2.2 Initial Ingest (Workflow A)

**Trigger**: User added SN (SharkNinja) to wiki on 2026-04-24 as part of a 25-ticker expansion batch.

**Sources reviewed**:
- SharkNinja Q4 2025 / FY2025 press release (IR, February 11, 2026)
- Q4 2025 earnings call transcript (Motley Fool, Investing.com)
- Yahoo Finance live price (2026-04-24)
- MarketBeat short interest data (April 2026)
- Public.com / TipRanks / WallStreetZen / Investing.com analyst consensus
- JPMorgan PT cut to $144 (April 17, 2026)
- Jefferies $200 Buy reaffirmation
- stocktitan.net Form 4 filings (April 16, 2026; Feb 28, 2026)

### What Changed
- Initial compilation; no prior wiki content
- Live price verified $115.74 (Yahoo Finance, April 24, 2026 close)

### Thesis Status
- **Overall**: Initiated — Initiate verdict for non-holders; Hold/Add on weakness for holders
- **BAIT signal**: Triple-lens (A moderate-strong; B + I + T moderate); Conviction Moderate-High — strongest setup in the 5-ticker Group C batch
- **PW EV**: ~$144 (3-yr) vs. $115.74 spot → +24% (~7.5%/yr) — favorable asymmetry

### Recommendation
- **For a non-holder**: Initiate; $95–105 attractive entry on weakness
- **For a current holder**: Hold / Add on weakness below $105

**Next review trigger**: Q1 2026 earnings (early May 2026, estimated)
