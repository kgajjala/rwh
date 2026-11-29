# FIG — Changelog

*Append-only. Most recent entry first. Format defined in CLAUDE.md.*

---

## [2026-11-29] — Paused (Workflow C.1)

**Trigger**: User-directed pause — no longer tracking this ticker.
**Last Active Baseline**: 2026-11-29 v7 migration

### Status
- **Thesis**: Unchanged (frozen at pre-pause state)
- **Verbs at pause**: Watch (≤$14.95) / Hold

**Next trigger**: none while Paused; `resume {t}` runs a catch-up.

---

## [2026-11-29] — Material Event: Q1/Q2/Q3 2026 prints; v7 migration (full deep dive)

**Trigger**: three earnings prints since the last entry ([Q1, May 14](https://www.sec.gov/Archives/edgar/data/1579878/000162828026035087/q126pressrelease.htm), [Q2, Aug 5](https://www.sec.gov/Archives/edgar/data/1579878/000162828026053331/q226pressrelease.htm), [Q3, Nov 4](https://www.sec.gov/Archives/edgar/data/1579878/000162828026070133/q326pressrelease.htm)), lock-up expiry (Aug 7), CMO and CPO departures (Aug), agent GA (Oct 6). Page rebuilt as a v7 full deep dive with the window as its first update note.
**Sources**: raw/FIG/ (Q3 and Q1 call transcripts, Q3 prepared remarks, release and 10-Q extracts, Stratechery and All-In appearance extracts, SOURCES.md gap log); [Q3 10-Q](https://www.sec.gov/Archives/edgar/data/1579878/000162828026070272/fig-20260930.htm); [2026 proxy](https://www.sec.gov/Archives/edgar/data/1579878/000162828026026641/fig-20260421.htm).

### Scorecard
- Q1 2026 revenue ≥$310M and NDR ≥120% — ✅ Pass — $333.4M, NDR 139%
- Lock-up expiries clear without a further 30%+ drawdown — 🔴 Fail — Aug 7 close $23.29 to a $15.71 low on Nov 20 (−32.5%), driven by the Q2 and Q3 prints
- No named large-enterprise displacement by Claude Design or Google — 🟡 Pending — none disclosed; NDR 139% to 131%

### Changed
- Spot $20.66 → $17.73; 52-week range $16.60–$142.92 → $15.71–$40.28 (8th percentile, −56% from high)
- Valuation basis moved to owner earnings (stock comp charged: $475M in 9M 2026, 43% of revenue); Bull/Base/Bear $55/$28/$7 at 25/45/30 → $50.39/$25.87/$11.00 at 25/45/30; single-segment model, 38× exit on FY2031 owner EPS
- FY2026 revenue guide $1.37B (inferred) → $1.497–1.499B; non-GAAP operating income guide $158–163M; NDR 139% → 136% → 131%; net new $10K customers 1,357 → 746 → 602; non-GAAP gross margin 89% → 83% (9M)
- BAIT Triple (B/A/I) → Double (B/I): analytical edge weak once stock comp is charged; Outsider grade unchanged (Reinvestor); Moat Narrow-Widening → switching costs plus collaboration, stable but contested
- Three new kill criteria (gross margin and FY2027 margin guide; NDR and $100K customer adds; SBC below 38% of revenue), all resolving with the Q4 print in February 2027

### Status
- **Thesis**: Weakened (price-adjusted: the business strengthened, the owner-earnings view is weaker than the non-GAAP view)
- **PW EV**: $28.45 → $27.54 · **PW return/yr**: 7% → 9.2% (hurdle 13%) · **R/R**: ≈5:1 → 4.9:1 · **BAIT**: Triple → Double (B/I)
- **Verbs**: non-holder Watch (entry ≤$14.95) · holder Hold (was Initiate / Hold-Add)

**Next trigger**: Q4 2026 print and FY2027 guide, February 2027 (date not announced).

---

## [2026-05-10] — Workflow B Weekly Incremental + v2.14 Full Migration

**Trigger**: Weekly incremental (baseline 2026-04-26); full v2.8 → v2.14 schema migration. Q1 2026 earnings not yet reported (confirmed 2026-05-14 post-close). Material events in window: Anthropic Claude Design launch (2026-04-17), FIG –16% in April, short interest +27.5% MoM, BTIG initiation (Hold), insider activity (CEO/CTO sales, Director $36.5M buy), Make kits/attachments product update.

**Sources reviewed**:
- [Yahoo Finance — FIG live price (2026-05-08)](https://finance.yahoo.com/quote/FIG/) — $20.66, market cap ≈$10.9B, 52-wk range $16.60–$142.92
- [Figma Q1 2026 earnings announcement date confirmation](https://investor.figma.com/news-events/news/news-details/2026/Figma-to-Announce-First-Quarter-2026-Financial-Results-on-May-14-2026/default.aspx) — confirmed May 14, 2026 post-close
- [VentureBeat — Claude Design launch (2026-04)](https://venturebeat.com/technology/anthropic-just-launched-claude-design-an-ai-tool-that-turns-prompts-into-prototypes-and-challenges-figma)
- [Gizmodo — Claude Design / Figma stock –7% (2026-04)](https://gizmodo.com/anthropic-launches-claude-design-figma-stock-immediately-nosedives-2000748071)
- [Motley Fool — Why Figma fell 16% in April (2026-05-03)](https://www.fool.com/investing/2026/05/03/why-figma-fell-16-in-april/)
- [MarketBeat short interest (Apr 15, 2026)](https://www.marketbeat.com/stocks/NYSE/FIG/short-interest/) — 20.67% float, +27.5% MoM
- [StockAnalysis analyst forecast](https://stockanalysis.com/stocks/fig/forecast/) — Hold consensus, median $50.50, 5 Buy / 8 Hold / 0 Sell
- [MarketBeat insider trades](https://www.marketbeat.com/stocks/NYSE/FIG/insider-trades/) — Field $15M sale; Rasmussen $12M sale; Reed $36.5M buy
- [StockTitan CTO Form 4 (2026-05-01)](https://www.stocktitan.net/sec-filings/FIG/form-4-figma-inc-insider-trading-activity-cf03a1fbf0a5.html)
- [Figma release notes — Make kits/attachments (April 2026)](https://www.figma.com/release-notes/)
- [IndexBox — FIG April 2026 decline context](https://www.indexbox.io/blog/figma-stock-drops-16-in-april-2026-as-ai-competition-fears-intensify/)

### What Changed

- **Header**: Schema v2.8 → **v2.14**; Last Updated 2026-04-26 → **2026-05-10**; Live Price $17.47 (April 24) → **$20.66** (May 8)
- **Summary** (Rule #18 full 4-part): Rebuilt with thesis line + verb line + Scenario Table (5-yr terminal per Rule #26) + KPI Strip + Why/Why not/Next read. Claude Design added to thesis; verb line: 🟢 Non-holder: Initiate · 🟡 Holder: Hold/Add
- **Pivotal Question**: Updated to name Claude Design specifically as the most concrete AI threat
- **Key Stats Snapshot**: Price/mkt cap updated; short interest added (20.7%); analyst consensus added (Hold, 5/8/0); 52-wk low revised to $16.60
- **§1 (Annual Financial Metrics)**: No new earnings data (Q1 not yet printed); table format preserved
- **§2 (Revenue Mix & Geographic Split)**: Renamed and merged from prior §3 + §4 per v2.14 schema; forward-looking AI credit regime-shift language added
- **§3 (Competitive Moat & Landscape)**: Full v2.14 migration — moat standalone block retired (Rule #23); Competitive Landscape table updated with Claude Design as new highest-severity row (Rule #24); moat vulnerability section updated to lead with Claude Design / Krieger departure sequence
- **§4 (Management & Leadership)**: Krieger departure upgraded from "modest negative signal" to "material negative — governance-level competitive-intent signal"; Director Reed $36.5M buy added; CEO/CTO open-market sales documented
- **§5 (Strategic Growth Initiatives)**: Make kits/attachments (April 2026) added
- **§6 (Key Risks)**: AI-native disruption probability upgraded 35% → 45% post-Claude Design; Claude Design named specifically as highest-severity threat; short interest risk row added (binary pre-earnings dynamic); risk factor evolution synthesis updated
- **§7 (Industry Macro)**: April 2026 sector selloff context added; FIG-specific underperformance vs. S&P noted
- **§8 (Valuation)**: Multiples updated for $20.66 price (EV/FY26E +6.7× vs. +5.5× prior)
- **§9 (Catalyst & Sentiment Tracker)**: Full refresh — price/range updated; analyst consensus (Hold, 5/8/0, $50.50 median); BTIG initiation added; RBC/Stifel/WF target cuts documented; short interest 20.67% +27.5% MoM; insider activity (Field $15M sale, Rasmussen $12M sale, Reed $36.5M buy, CTO tax-withhold); Claude Design event documented; Make kits/attachments documented; upcoming catalysts updated
- **§10 (BAIT)**: BAIT verdict downgraded from Moderate-High → Moderate; T downgraded from Weak-to-Moderate → Weak; A analytical edge noted as narrower post-Claude Design
- **§11 (Bull/Bear/Base)**: Horizon extended 3-yr → **5-yr** per Rule #26; Bull probability stepped down 30% → 25%; Base stepped up 40% → 45%; terminal prices held; CAGR/return figures recalculated
- **§12 (PW EV)**: Recomputed for 5-yr horizon — PW EV ≈$28.45 vs. ≈$28.60 (minor shift); 5-yr annualized return 7%/yr vs. 18%/yr prior (horizon extension effect); R/R articulation updated
- **§13 (Recommendation)**: Entry zone updated to $16–22 (from $15–18) reflecting recovery from $16.60 low; thesis-break triggers updated to include Claude Design enterprise adoption and transcript tone; verb updated to Hold/Add for holder (from Hold/Add on dips — now conditional on dips into $16–18 vs. broader hold)
- **Section numbering**: Renumbered to match v2.14 schema (§1–§13)

### Thesis Status

- **Overall**: **Weakened** — AI-disruption thesis upgraded from generic fear to named direct competitor (Claude Design); short interest +27.5% MoM confirms professional consensus the risk is real. Fundamentals unchanged (Q1 not yet reported). Recommendation verbs unchanged (Initiate small / Hold-Add) but confidence level reduced.
- **BAIT delta**: Triple overlap preserved but conviction downgraded from Moderate-High → Moderate. T downgraded Weak-to-Moderate → Weak.
- **Price target delta**: Bull $55 / Base $28 / Bear $7 (terminal prices unchanged; horizon extended to 5-yr). PW EV ≈$28.45 (≈unchanged). Bull probability 30% → 25%; Base 40% → 45%.
- **Catalyst & Sentiment delta**: Claude Design (2026-04-17) is the defining event of this cycle. Short interest at 20.67% of float / +27.5% MoM is the most significant technical development. Director Reed $36.5M buy is the primary bullish signal.

### Recommendation

- **For a non-holder**: Initiate (small, contrarian) — entry below $22; explicit recognition AI risk more concrete than at ingest; await Q1 print before adding.
- **For a current holder**: Hold / Add on conviction — add on dips into $16–18; hold at cost below $20; trim into $35+.

**Next review trigger**: 📅 Q1 2026 earnings — **2026-05-14 post-close**. Key items: (1) revenue vs. $315–317M, (2) NDR ≥125%, (3) Make weekly adoption + AI credit revenue first disclosure, (4) FY26 guide, (5) management commentary on Claude Design, (6) lock-up release dynamics.

---

## [2026-04-26] — v2.6+v2.7+v2.8 Retrofit — Primary-source synthesis + output discipline pass

**Trigger**: Per CLAUDE.md retrofit batch — apply v2.6 (shareholder-letter + 10-K MD&A primary-source synthesis), v2.7 (5-year baselines / quarterly-letter substitution), and v2.8 (synthesis discipline + ticker-page output discipline + competitive landscape + risk-factor materiality filter + R/R discipline). Sub-5-year coverage acknowledged: Figma IPO'd 2025-07-31, so available primary-source set is one 10-K (FY2025), three quarterly prints (Q2 stub / Q3 / Q4 2025), and the S-1 founder letter — fetched all available since IPO per Rule #19 sub-5-year provision.

**Sources reviewed**:
- [Figma S-1 prospectus (2025-07)](https://www.sec.gov/Archives/edgar/data/1579878/000162828025033742/figma-sx1.htm) + [S-1/A amendment](https://www.sec.gov/Archives/edgar/data/1579878/000162828025035381/figma-sx1a.htm)
- [Figma IPO founder letter (blog excerpt)](https://www.figma.com/blog/figma-ipo-founder-letter/) — Dylan Field's S-1 letter
- [Figma FY2025 10-K (2026-02-18)](https://s206.q4cdn.com/973901332/files/doc_financials/2025/q4/fig-20251231.pdf) — first 10-K as a public company
- [Figma Q4 2025 / FY2025 release](https://investor.figma.com/news-events/news/news-details/2026/Figma-Announces-Fourth-Quarter-and-Fiscal-Year-2025-Financial-Results/default.aspx) and [Q4 2025 transcript via Yahoo](https://finance.yahoo.com/news/figma-fig-q4-2025-earnings-234316909.html)
- [Figma Q3 2025 transcript (Motley Fool)](https://www.fool.com/earnings/call-transcripts/2025/11/05/figma-fig-q3-2025-earnings-call-transcript/) and [Q3 2025 10-Q](https://s206.q4cdn.com/973901332/files/doc_financials/2025/q3/FIG-Q3-2025-10Q.pdf)
- [Yahoo Finance live price (2026-04-24)](https://finance.yahoo.com/quote/FIG)
- [Fortune Dylan Field volatility commentary (2025-09)](https://fortune.com/2025/09/25/dylan-field-figma-stock-share-price-volatility-ipo/)

### What Changed (vs. v2.5 baseline)
- **Header**: Schema v2.5 → **v2.8**; Last Updated 2026-04-25 → 2026-04-26.
- **Summary**: Refreshed; moat-verdict line elevated (Rule #23) — "Narrow but Widening" with explicit drivers; R/R figure (~5:1) now anchored to Section 13 Bull/Bear (Rule #26).
- **Business Overview**: Rule #23 — standalone Moat Assessment block retired; moat content consolidated into §5. Added Q3 2025 + Q4 2025 + S-1 primary-source detail (Make adoption progression, customer cohort growth, $1B termination-fee history).
- **§2**: Added `### Primary Source: 10-K / S-1 Segment Detail (FY2025)` per Rule #20 — verbatim FY26 op-margin guidance framed against Field's S-1 *"AI spend will potentially be a drag on our efficiency for several years"* commitment; quarterly trajectory table reformatted with time in columns (Rule #22). Adds Q3 2025 row that v2.5 was missing.
- **§5**: Added required `### Competitive Landscape` subsection (Rule #24) — 7-row peer comparison (Adobe / Canva / Microsoft Designer / Sketch / Penpot / Cursor-v0-Lovable-Stitch / Miro-Mural) with explicit moat-differentiator framing and honest tail-risk read on Canva + Google Stitch.
- **§6**: Added `### Recent Management Commentary — Primary Source Synthesis` per Rule #19 — 7 verbatim Field quotes (S-1 founder letter + Q3 + Q4 transcripts + Fortune Sept 2025 interview) mapped to investment relevance + 3-print Strategic Framework Arc (synthesis paragraph per Rule #21, not table).
- **§8**: Refactored under Rule #25 materiality filter — dropped boilerplate; kept AI-disruption (not priced in), lock-up cascade, Adobe/MSFT/GOOG bundle competition (not priced in), FY26 op-margin compression (Rule #25(d) discretionary-investment risk), Krieger departure, recession, dual-class governance. Replaced 5-Year Risk Factor Evolution Arc table with synthesis paragraph (Rule #21 — public history is one 10-K, table would be misleading bulk).
- **§11**: Refreshed to 2026-04-26; lock-up final-expiration date called out as proximate technical inflection.
- **§13/§14**: Scenarios preserved (Bull $55 / Base $25 / Bear $7; PW EV $28.60). **§14 Interpretation now explicitly states R/R = ~5:1** anchored to Section 13 (Rule #26) — fixes v2.5 surface that did not state R/R figure.
- **Cleanup**: Removed all "v2.X" / CLAUDE.md self-references from page body per Rule #22 (light references retained in changelog only); removed retrospective "corrected from" framing per Rule #22; tables reoriented to time-in-columns convention.

### Thesis Status
- **Overall**: **Unchanged** — recommendation verbs hold (Initiate small / Hold-Add).
- **BAIT delta**: Triple overlap preserved (B Strong + A Moderate + I Moderate; T Weak-Moderate). Conviction Moderate-High.
- **Price target delta**: Bull $55 / Base $25 / Bear $7 unchanged; PW EV $28.60 unchanged.
- **Catalyst & Sentiment delta**: No new events vs. v2.5 entry — refresh primarily synthesis-discipline, not data-driven.

### Recommendation
- **For a non-holder**: Initiate (small, contrarian) — entry $15–18.
- **For a current holder**: Hold / Add — add on dips into $14–16; trim into $35+.

### Data Gaps Persisting
- Precise diluted share count and fully-diluted market cap
- Specific firm-by-firm analyst rating cadence
- Exact short interest %
- Country-level geographic revenue split
- Specific Form 8-K URL for Krieger board resignation

**Next review trigger**: 📅 Q1 2026 earnings — 2026-05-14 (post-close).

---

## [2026-04-24] — v2.2 Initial Ingest (Workflow A) — ⚠️ Limited Public History

**Trigger**: User added FIG to wiki on 2026-04-24 as part of a 25-ticker expansion batch. Note: FIG IPO'd July 31, 2025 — limited multi-year public-company data.

**Sources reviewed**:
- Figma Q4 2025 / FY2025 press release and earnings call transcript (~2026-02-17, IR / Yahoo Finance / Stocktitan / Fortune)
- Figma IPO disclosures (S-1, July 31, 2025)
- Perplexity Finance / IPOScoop / InvestorPlace coverage of post-IPO price action
- Sherwood News on lock-up expiration mechanics
- Yahoo Finance JSON API live price (2026-04-24)
- News reports on Mike Krieger board resignation (April 14, 2026)

### What Changed
- Initial compilation; no prior wiki content for this ticker.
- Live price verified at $17.47 (Yahoo Finance, April 24, 2026) — **–88% from $142.92 first-day post-IPO peak**, –47% from $33 IPO price.
- FY2025 confirmed: revenue $1.056B (+41%), Q4 NDR 136% (highest in 10 quarters), 67 customers >$1M ARR (+68% YoY).
- FY26 guide: Q1 $315–317M (+38% midpoint); FY $1.366–1.374B (+30% midpoint).
- 8 products (from 4); Make weekly adoption >50% of $100K+ customers.
- Mike Krieger (Anthropic CPO) resigned from Figma board April 14, 2026 — modest negative signal.
- Lock-up dynamics dominant: 54.1% of shares under extended lock-ups expiring in tranches through August 2026.
- 3-year PW EV ~$28.60 vs. spot $17.47 = +64% return — high asymmetry, high AI-disruption tail risk.

### Thesis Status
- **Overall**: Initiated — Initiate (small, contrarian) for non-holder; Hold/Add for holder.
- **BAIT signal**: Triple-overlap (B Strong + A Moderate + I Moderate); Conviction Moderate-High but elevated existential risk.
- **PW EV**: $28.60 vs. spot $17.47 (+64% over 3 years, ~18%/yr).

### Recommendation
- **For a non-holder**: Initiate (small) — entry zone $15–18; explicitly contrarian; AI-disruption tail risk real.
- **For a current holder**: Hold / Add — fundamentals don't support price collapse this severe. Add on $14–16; trim into $35+.

### Data Gaps Flagged
- Precise diluted share count and resulting market cap
- Exact short interest % (likely elevated given lock-up dynamics)
- Geographic revenue split (full disclosure pending FY26 10-Q)
- Insider activity Form 4 cadence not retrieved

**Next review trigger**: Q1 2026 earnings on May 14, 2026 (post-close). Key items: revenue vs. guide, NDR ≥125%, Make adoption metrics, FY26 guide reaffirmation, AI competitive commentary.
