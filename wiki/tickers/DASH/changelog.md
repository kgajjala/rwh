# DASH — Changelog

*Append-only. Most recent entry first.*

---

## [2026-11-29] — Instacart Financing 8-K and Price Re-Mark

**Trigger**: [Nov 23 8-K](https://www.sec.gov/Archives/edgar/data/1792789/000114036126045152/ef20086183_8k.htm): $1.792B delayed-draw term loan (SOFR+1.00%, 3-year), revolver $2.0B to $3.5B, bridge cut $13.0B to $11.208B. A debt action under CLAUDE.md §11; price $178.26 to $167.90.
**Sources**: `raw/DASH/filings/2026-11-23_8-K_financing_EXTRACT.txt`; update note `report/updates/2026-11-29.md`.

### Scorecard
- New Verticals pays for itself — 🟡 Pending — no new disclosure; Q4 letter (~mid-Feb 2027)
- Core keeps turning growth into profit — 🟡 Pending — no print in window
- Deal financed and cleared on announced terms — 🟡 Pending — term loan and revolver signed; no rating, bond financing or antitrust news

### Changed
- Spot $178.26 to $167.90 (−6%); model inputs unchanged. PW return 6.2% to 7.5%/yr; R/R 2.2 to 2.5; Bear probability implied by price 11% to 17%.
- Zones unchanged (entry ≤$131, trim $241–425). No rebuild of chapters beyond price references.
- Gaps: Form 4 amounts (16 Form 4s, 3 Form 144s) not pulled; no analyst cluster found.

### Status
- **Thesis**: Unchanged
- **PW EV**: $241 → $241 · **PW return/yr**: 6.2% → 7.5% (hurdle 13%) · **R/R**: 2.2 → 2.5 · **BAIT**: no change
- **Verbs**: non-holder Watch (entry ≤$131) · holder Hold

**Next trigger**: Q4 2026 results and FY2026 10-K (~mid-Feb 2027); Instacart debt financing, rating, vote and antitrust dates.

---

## [2026-11-12] — Migration to v7.0: Q3 2026 and the Instacart Agreement

**Trigger**: Q3 2026 results and the definitive agreement to acquire Instacart, both Oct 28–29, 2026: a material event on a v3 page, so the update was done as a v7 full deep dive.
**Sources**: [Q3 release and letter](https://www.sec.gov/Archives/edgar/data/0001792789/000179278926000062/proddashex991-pressrelease.htm), [Q3 10-Q](https://www.sec.gov/Archives/edgar/data/0001792789/000179278926000070/dash-20260930.htm), [Q3 call](https://www.investing.com/news/transcripts/earnings-call-transcript-doordash-beats-q3-2026-estimates-as-shares-jump-6-93CH-4984252), [FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1792789/000179278926000013/dash-20251231.htm); extracts and gaps in `raw/DASH/`.

### Scorecard
- Core delivers against the Q3 guide (Adj EBITDA ≥ $950M) — ✅ Pass — $1,060M, above the $1,025M midpoint
- New Verticals gross-profit positive by Q4 2026 — 🟡 Pending — "pretty close to being breakeven"
- U.S. share ≥60% and no margin compression — 🟡 Pending — contribution profit 5.2% of GOV; share not re-measured

### Changed
- **Format**: v3 page replaced by a v7 report (`report/` sources, front matter, deep dive). The Aug 26 §5A DashMart section became the grocery chapter; its MBI comparison is kept as a subsection.
- **Model rebuilt** on GAAP EPS after SBC (US and International revenue, shared gross margin, exits 28× / 24× / 18×); Instacart assumed value-neutral and outside the cases. Old Bull/Base/Bear $420/$240/$80 → **$425/$237/$64**.
- **Price** $233.50 → **$178.26** (−24%). Zones: entry $184–208 → **≤$131**; trim $245–420 → $241–425.
- **Facts corrected from the filings**: FY2025 Total Orders were 3,172M and GOV $102.0B (the v3 page carried FY2024's 2.58B orders); Q3 free cash flow was $787M, +9%, not a decline.
- **Outsider grade** kept at Outsider-leaning, on watch (Instacart is the disciplined-M&A test).

### Status
- **Thesis**: Unchanged (core stronger; capital-allocation risk up)
- **PW EV**: $245 → $241 · **PW return/yr**: ≈1.0% → 6.2% (hurdle 13%) · **R/R**: 1.2 → 2.2 · **BAIT**: Triple → Double (B+A)
- **Verbs**: non-holder Watch (entry ≤$131) · holder Hold

**Next trigger**: Q4 2026 results and FY2026 10-K (~mid-Feb 2027); Instacart vote and antitrust review.

---

## [2026-11-12] — DashMart Research Section (Q3 2026 filings + MBI comparison)

**Trigger**: User request to review [MBI Deep Dives' DashMart analysis](https://www.mbi-deepdives.com/dashmart/) and build a DashMart section from primary sources. The window contains two unscored material events: Q3 2026 earnings (Oct 29) and the **$17B Instacart agreement** (Oct 28).
**Sources**: [Q3 2026 letter / 8-K](https://www.sec.gov/Archives/edgar/data/0001792789/000179278926000062/proddashex991-pressrelease.htm), [Q3 2026 10-Q](https://www.sec.gov/Archives/edgar/data/0001792789/000179278926000070/dash-20260930.htm), [Q3 call](https://www.investing.com/news/transcripts/earnings-call-transcript-doordash-beats-q3-2026-estimates-as-shares-jump-6-93CH-4984252) — extracts in `raw/DASH/`, gaps in `raw/DASH/SOURCES.md`.

### Scorecard
Not scored: this was a research addendum, not a Workflow B update. The v3 page carries no three-test scorecard; scoring belongs to the v7 migration.

### Changed
- **§5A added**: DashMart history, disclosure table, fixed-cost quotes, size bound (≈0.4% of orders at ~100 sites × 3,000/wk, [Derived]), breakeven grid, Instacart terms and dilution (≥$12.75B cash, ≤5.5% shares), MBI reconciliation.
- **§6**: new DashMart/Instacart integration risk row; old "Instacart cross-category" row annotated as overtaken.
- **Header and Sources**: addendum note; DashMart sources and raw extracts linked.
- **Not changed**: price, scenarios, PW EV $245, zones and verbs remain the 2026-08-26 set. Spot is now $178.26 (below the $184–208 band) and the set predates Q3 and Instacart.

### Status
- **Thesis**: Unchanged pending re-underwriting
- **Verbs**: non-holder Watch · holder Hold (stale; not re-derived)

**Next trigger**: v7 migration with Instacart modeled as its own line (material event on a pre-v7 page); DoorDash's Instacart HSR clearance.

---

## [2026-08-26] — Earnings Q2 2026: Guide-Beating Print, First Buyback Execution, Scenario Set Rebuilt

**Trigger**: Q2 2026 earnings released **Aug 5, 2026** (after close) — one day later than the previously-confirmed Jul 30 date. Adjusted EBITDA landed above the top of the guide range, the $5B buyback was disclosed as executing for the first time, and DoorDash received its own FAA air-carrier certificate. Price +26.5% since the Jul 1 baseline.

**Sources reviewed**:
- [DoorDash IR — Q2 2026 Financial Results (Aug 5, 2026)](https://ir.doordash.com/news/news-details/2026/DoorDash-Releases-Second-Quarter-2026-Financial-Results/default.aspx)
- [Raw capture — Q2 2026 results extract](../../../raw/DASH/press-releases/2026-08-05-Q2-2026-results.md) *(new: `raw/DASH/` created this pass)*
- [DoorDash Q2 2026 Earnings Call Transcript — Motley Fool (Aug 12, 2026)](https://www.fool.com/earnings/call-transcripts/2026/08/12/doordash-dash-q2-2026-earnings-call-transcript/)
- [DoorDash 8-K — Q2 2026 material event](https://www.stocktitan.net/sec-filings/DASH/8-k-door-dash-inc-reports-material-event-6a29dc43ccb3.html)
- [CNBC — DoorDash launches in-house drone delivery after FAA certification (Jul 29, 2026)](https://www.cnbc.com/2026/07/29/doordash-launches-drone-delivery-faa-certification.html) · [DoorDash Air](https://about.doordash.com/en-us/news/doordash-air)
- [BusinessWire — Barnes & Noble / Carter's / Kohl's back-to-school partnerships (Aug 18, 2026)](https://secure.businesswire.com/news/home/20260818064212/en/DoorDash-Makes-Back-to-School-Shopping-Easier-with-Barnes-Noble-Carters-and-Kohls) · [Gap / Gap Factory](https://secure.businesswire.com/news/home/20260818857298/en/Gap-and-Gap-Factory-Land-on-DoorDash-Just-in-Time-for-First-Day-Fits)
- [Yahoo Finance — DASH quote](https://finance.yahoo.com/quote/DASH) (live price verified Aug 26, 2026)
- [stockanalysis.com — statistics](https://stockanalysis.com/stocks/dash/statistics/) · [forecast](https://stockanalysis.com/stocks/dash/forecast/) (multiples, short interest, consensus)
- SEC Form 4 filings: [Aug 24](https://www.sec.gov/Archives/edgar/data/0001792789/000184970926000018/form4-08242026_040807.xml), [Aug 17](https://www.sec.gov/Archives/edgar/data/0001792789/000184970926000016/form4-08172026_040801.xml), [Aug 11](https://www.sec.gov/Archives/edgar/data/0001792789/000183261726000007/form4-08112026_040802.xml)
- [TipRanks — Roth Capital PT raise to $225](https://www.tipranks.com/news/the-fly/doordash-price-target-raised-to-225-from-191-at-roth-capital-thefly)

### What Changed

- **Price**: $184.53 → **$233.50** (+26.5%); 63rd %ile of the 52-wk range (was 29th); –18.2% from the Oct 2025 high.
- **Q2 revenue**: $4.454B, +36% YoY — beat ≈$4.35B consensus by 2.5%.
- **Q2 Adj EBITDA**: $914M, +40% YoY — **above the top of the $770–870M guide** and 8.5% ahead of ≈$842M consensus. Second consecutive guide-beat.
- **Q2 Marketplace GOV**: $33.1B, +36% YoY.
- **Q2 orders**: 970M, +27% YoY.
- **Q2 contribution profit**: $1.641B = **5.0% of GOV**, up from 4.7% — the cleanest evidence of per-dollar monetization improving.
- **Q2 GAAP net income**: $200M, **–30% YoY** — fell while Adj EBITDA rose 40%. ≈$1.2–1.3B SBC + ≈$1.1–1.2B D&A sit between the two lines.
- **Q2 FCF**: $742M (OCF $944M); TTM FCF $2.1B.
- **Q3 2026 guide**: GOV $33.0–34.0B; Adj EBITDA **$950M–$1.1B** — midpoint above the quarter just printed.
- **§4 buyback**: $0 executed → **$1.049B / 6.8M shares YTD at a ≈$154 average**, $3.951B remaining. Execution landed in the March–June drawdown near the $143.30 52-wk low.
- **§4 Outsider grade**: 🟡 Ambiguous (reforming) → 🟢 **Outsider-leaning** (Rule #25 material capital-allocation event; surfaced to the §0 Summary and synced to `frameworks/outsiders.md`).
- **§5 autonomy**: **DoorDash Air** — FAA air-carrier certification (Jul 29) for in-house drone delivery, commercial service this fall. **Dot** targeted at a high-single-digit % of Phoenix orders by year-end 2026 — the first dated, quantified adoption milestone the program has carried.
- **§5 New Verticals**: Inukonda reaffirmed gross-profit positivity "in the second half of the year"; Tony Xu called grocery the fastest-growing part of the marketplace. Retail assortment expanded with Gap, Kohl's, Barnes & Noble, Carter's (Aug 18).
- **§6 risks**: three rows DE-RISKED ✅ (Q2 margin vs. guide; H2 <55% of full-year EBITDA; buyback never executed). Two rows added — **GAAP-vs-adjusted earnings-quality divergence** (not priced in) and **first-party autonomy execution/liability** now that DoorDash holds its own FAA certificate.
- **§8 multiples** at $233.50 / ≈$101B cap: EV/Adj EBITDA TTM ≈31×, FY26E ≈25×, GAAP TTM P/E ≈120×, FY26E adj P/E ≈41×, FCF yield ≈2.1%.
- **§9 analysts**: complete reversal of June's cuts — TD Cowen $225→$240 (Buy), Wedbush $205→$220 (Neutral), Roth $191→$225 (Neutral). Consensus now 44 analysts, $252.30 avg, 26 Strong Buy / 8 Buy / 10 Hold / 0 Sell. The two largest raises kept Neutral ratings — marking to price, not upgrading conviction.
- **§9 short interest**: 3.40% → **4.73% of float** (18.09M shares, 4.82 days to cover). Shorts built to ≈21.4M into the print, then covered (–12.2% at the Jul 15 settlement). Still larger than the July baseline but now covering — the short thesis was tested by the print and lost.
- **§9 insiders**: quieter and neutral. CFO Inukonda sold 19,505 sh @ $220.62 (Aug 20, mandatory RSU tax withholding) and 1,017 sh @ $213.67 (Aug 13, 10b5-1). Tony Xu's 8,159-share Aug 7 acquisition was a Sequoia in-kind fund distribution, **not** an open-market buy.
- **§10 BAIT**: B **Moderate → Weak** (the fear that made this interesting has been paid out); A Moderate (case stronger, but the market repriced on the same information); I Moderate (new under-covered evidence); T **Weak → Moderate** (live buyback = real bid). Double (B+A+I) → **Triple (A+I+T)**; conviction Low-Moderate → **Moderate**.
- **§11 scenario set rebuilt**: Bull $215→**$420** (30%→25%), Base $110→**$240** (55%→50%), Bear $50→**$80** (15%→25%). The prior terminal set had been overtaken by the business — its 2030 Base EBITDA of $2.64B sat *below* the ≈$3.21B the company already earns on a TTM basis. Rebuilt off the current run-rate and anchored to consensus FY2027 revenue of $21.47B, with terminal multiples set below the peer average to carry the SBC/D&A load.
- **§12 PW EV**: **$133 → ≈$245**. Spot is ≈5% *below* PW EV for the first time in this coverage, but the 5-year return is only ≈+4.9% (≈+1.0%/yr).
- **§12 R/R**: 0.23:1 → **≈1.2:1** (Bull +79.9% vs. Bear –65.7% from spot).
- **§13 zones**: entry $100–113 → **$184–208**; trim $133–215 → **$245–420**; exit ≥$215 → **≥$420**.

### Thesis Status

- **Overall**: 🟢 **Strengthened**. Q2 is the confirming print the page had been waiting on since Q4 2025 — operating leverage showed up in the number rather than the guide, New Verticals were reaffirmed, and the board executed a countercyclical buyback. The valuation call changes as a consequence: DASH moves out of the Trim zone and into fairly-valued dead space, not because the price fell but because the earnings power was re-underwritten.
- **BAIT delta**: Double (B+A+I, Low-Moderate) → **Triple (A+I+T, Moderate)**. B degraded Moderate→Weak; T upgraded Weak→Moderate on the live buyback.
- **Price target delta**: Bull $215 → **$420** (25%) | Base $110 → **$240** (50%) | Bear $50 → **$80** (25%). **PW EV $133 → ≈$245**. R/R 0.23:1 → ≈1.2:1.
- **Outsider delta**: 🟡 Ambiguous (reforming) → 🟢 **Outsider-leaning**, on $1.049B executed at ≈$154 into the drawdown.
- **Catalyst & Sentiment delta**: analyst actions flipped from uniform cuts to uniform raises (two of three still Neutral-rated); shorts tested the print and began covering; insider selling narrowed to mandatory/pre-arranged CFO transactions.

### Recommendation

- **For a non-holder**: 🟡 **Watch** — upgraded two notches from Avoid. The business earned its place on the buy list; the price has not. Entry zone **$184–$208**. A ≈+1%/yr expected return does not compensate a 25%-probability –66% bear outcome, and the ≈120× TTM GAAP multiple leaves no room for a stumble.
- **For a current holder**: 🟡 **Hold** — upgraded two notches from Reduce. Spot is below PW EV, the thesis strengthened materially, and the buyback works for you. Stop adding above $208; trim logic re-engages if the stock runs into the $245–420 band without a corresponding earnings-quality improvement.

**Next review trigger**: **Q3 2026 earnings, ~Nov 4, 2026** *[Estimate]*. Watch Adj EBITDA vs. the $950M–$1.1B guide, New Verticals gross-profit positivity delivered or slipped, GAAP net income direction against 40% Adj EBITDA growth, buyback pace at prices above $200, Dot's Phoenix order share vs. the year-end target, and first DoorDash Air commercial economics.

---

## [2026-07-01] — Rally Deeper Into Trim Zone + Autonomous-Delivery Funding + Gig-Worker Regulatory Tailwind

**Trigger**: Weekly update (Workflow B). No Q2 earnings this period (confirmed for Jul 30, 2026), but a +12.6% price rally with no fundamental confirmation, a newly-funded autonomous-delivery program, a federal gig-worker regulatory tailwind, and a reversing short-interest/insider-selling pattern together cross the materiality bar.

**Sources reviewed**: [TIKR — Robot Bet](https://www.tikr.com/blog/doordash-stock-is-down-21-in-2026-the-robot-bet-is-the-part-wall-street-keeps-missing); [Quiver Quantitative — spending concerns + PT cuts](https://www.quiverquant.com/news/DoorDash+slides+as+investors+weigh+2026+spending+and+a+fresh+round+of+price-target+cuts); [CNBC — AI ordering launch](https://www.cnbc.com/2026/06/11/doordash-ai-ordering-automation.html); [TechRadar — Jun 16 outage](https://www.techradar.com/news/live/spotify-and-doordash-down-june-2026); [Fast Company — DOL gig-work rule](https://www.fastcompany.com/91007559/doordash-uber-lyft-new-rule-gig-work); [GeekWire — Seattle gig-pay report](https://www.geekwire.com/2026/seattle-report-says-gig-worker-pay-law-is-working-countering-claims-by-doordash-and-uber/); stockanalysis.com (price), finviz (short interest), StockTitan (Form 4s). Yahoo/CNBC/MarketWatch/SEC EDGAR direct fetch returned 403 this pass — data cross-verified via multiple independent search queries.

### What Changed
- **Price/§9**: $163.93 → $184.53 (+12.6%), no earnings in between — driven by ads/AI/World Cup narrative, not fundamentals. Short interest reversed from covering to building (2.79%→3.40% of float, +33%). Insider selling broadened (CFO, a director, the president, the CAO, Andy Fang's trust all sold in June, mostly 10b5-1; no new offsetting buys). Analyst actions were *cuts despite the rally* (BTIG $280→$225, Argus $210→$190, both Buy-maintained) — sell-side more cautious on capex payoff timing than the share price reflects. Q2 earnings confirmed **Jul 30, 2026**.
- **§5**: Autonomous delivery moved from concept to funded program — DoorDash joined Also's (Rivian spinout) $200M Series C; Barclays frames the category as capable of cutting delivery cost toward ≈$1/order. Added Dollar Tree nationwide partnership (9,000+ stores) and "Ask DoorDash" AI ordering assistant + Spotlight ad format (both shipped, not roadmap).
- **§6**: Gig-worker reclassification probability trimmed (15%→10–12%) — DOL's Feb 26, 2026 NPRM proposes an employer-friendly independent-contractor standard, which DoorDash publicly welcomed; state/city-level risk (NYC wage law, Seattle's law "working") stays live and cuts both ways. Extended the integration-risk row to cover autonomous capex timing, the specific concern behind June's analyst target cuts.
- **§3**: Corrected/reconciled a share-methodology discrepancy — Bloomberg Second Measure still shows ≈66% (unchanged, no share-loss signal), while generic aggregators show a lower ≈56% on a different basket methodology; flagged explicitly rather than silently picking one.
- **§8/§10/§12**: Multiples, BAIT (I: unchanged Moderate but new evidence; A: gap vs. PW EV widened), and R/R all mechanically refreshed to the new spot price. R/R **0.4:1 → 0.23:1** — worse, purely because price rose with the Bull/Base/Bear scenario set unchanged (no earnings this period to justify recomputing targets).
- **§13**: Zones unchanged ($100–113 entry / $133–215 trim / ≥$215 exit); spot is now ≈63% through the Trim zone (was ≈24% in May) — sharpened "Reduce" framing for holders. Added a new thesis-break trigger for autonomous-capex cadence/timeline slippage.

### Thesis Status
- **Overall**: 🟡 **Mixed — fundamentals modestly strengthened, valuation gap widened**. The autonomous-delivery funding and gig-worker regulatory tailwind are genuine positives, but they arrived alongside a price rally that outran them; DASH is a worse risk/reward at $184.53 than at $163.93 despite better news, because PW EV did not move.
- **BAIT delta**: A and I both carry new supporting evidence but hold at Moderate (pre-P&L); B shifts from "real fear" to "cautious re-engagement, not euphoria"; T stays Weak.
- **Price target delta**: Bull $215 (30%) | Base $110 (55%) | Bear $50 (15%) — **all unchanged**; PW EV holds at ≈$133. R/R at spot: 0.4:1 → 0.23:1 (mechanical).
- **Catalyst & Sentiment delta**: Short interest +33% (covering → building); insider selling broadened; analyst targets cut despite the rally — sentiment richer in price than in estimates.

### Recommendation
- **For a non-holder**: Avoid — unchanged. Entry zone $100–113 now further from spot in dollar terms.
- **For a current holder**: Reduce — unchanged, more emphatic. Lighten into strength; spot is materially closer to the $215 Exit threshold than in May.

**Next review trigger**: Q2 2026 earnings, **July 30, 2026, after close** (confirmed). Watch adj EBITDA vs. $770–870M guide, H2 grocery/retail inflection, Deliveroo EBITDA run-rate, and first autonomous-delivery cost data.

---

## [2026-05-10] — Q1 2026 Earnings + v2.14 Schema Migration

**Trigger**: Q1 2026 earnings released May 6, 2026 (post-close). Results reviewed May 10, 2026 under Workflow B. Combined with lazy v2.13 → v2.14 schema migration overlay.

**Sources reviewed**:
- [DoorDash Q1 2026 Earnings Press Release (May 6, 2026)](https://ir.doordash.com/news/news-details/2026/DoorDash-Releases-First-Quarter-2026-Financial-Results/default.aspx)
- [DoorDash Q1 2026 Earnings Call Transcript — Motley Fool](https://www.fool.com/earnings/call-transcripts/2026/05/06/doordash-dash-q1-2026-earnings-transcript/)
- [DoorDash Q1 2026 10-Q — StockTitan](https://www.stocktitan.net/sec-filings/DASH/10-q-door-dash-inc-quarterly-earnings-report-08d7260ab854.html)
- [DoorDash IR — Wind-down of Deliveroo/Wolt in four countries (Feb 25, 2026)](https://ir.doordash.com/news/news-details/2026/DoorDash-to-Wind-Down-Deliveroo-and-Wolt-Operations-in-Four-Countries/default.aspx)
- [Post-Q1 analyst actions — 247wallst.com](https://247wallst.com/investing/2026/05/07/doordash-just-got-two-price-target-cuts-is-the-q2-gov-beat-enough-to-salvage-the-quarter/)
- [TipRanks — DASH analyst consensus post-Q1](https://www.tipranks.com/news/doordash-delivers-q1-earnings-beat-dash-stock-rallies-on-solid-order-guidance)
- [stockanalysis.com — DASH live price May 8, 2026](https://stockanalysis.com/stocks/dash/)
- [finviz.com — DASH short interest](https://finviz.com/quote.ashx?t=DASH&ta=1&p=d&ty=si)
- [MarketBeat — DASH insider activity](https://www.marketbeat.com/stocks/NASDAQ/DASH/insider-trades/)
- [MCA Insight — Deliveroo in-app reservations via SevenRooms (May 7, 2026)](https://www.mca-insight.com/delivery/deliveroo-launches-in-app-reservations/718563.article)

### What Changed

- **§0 Summary**: Full 4-part v2.14 rewrite. Thesis updated with Q1 beat; PW EV updated $130 → $133; entry zone $98–110 → $100–113; verbs unchanged (Avoid / Reduce); Next read updated to Q2 Aug 2026.
- **Header**: Schema v2.13 → v2.14; Last Updated 2026-04-29 → 2026-05-10; price $169.33 → $163.93 (May 8 close).
- **Key Stats Snapshot**: Full refresh with Q1 2026 actuals (revenue $4.04B, GOV $31.6B, orders 933M, EBITDA $754M, GAAP NI $184M, FCF $420M, record MAU); Q2 2026 guidance added; short interest updated 3.45% → 2.79%.
- **§1 Annual Financial Metrics**: Q1 2026 actuals column added to annual table; quarterly table updated with Q1 2026 actuals row; guidance context replaced with actuals context + Q2 guidance context.
- **§6 Key Risks**: "Margin disappointment vs. Q1 2026 guide" row de-risked (Q1 $754M beat); ✅ struck.
- **§8 Valuation**: Multiples refreshed to $163.93 / ≈$71B market cap; analyst consensus updated to post-Q1 ($247.89 avg, 22B/7H).
- **§9 Catalyst & Sentiment Tracker**: Full refresh — price, analyst consensus, post-Q1 analyst actions (Goldman $280 Buy, Piper $205 Neutral, BofA $272 Buy, Truist $330, Wells $200), short interest updated (2.79%), insider activity (net $33.2M sells, $0 buys past 3 mo), news events (Q1 print, Deliveroo country exits, SevenRooms integration), upcoming catalysts.
- **§10 BAIT**: B/A/I updated post-Q1. Analytical case modestly strengthened (EBITDA beat, GOV guidance beat, agentic commerce positioning). Conviction remains Low-Moderate.
- **§11 Scenarios**: Probabilities updated — Bear 20% → 15% (Q1 removes "always disappoints" narrative), Base 50% → 55%, Bull 30% unchanged.
- **§12 PW EV**: Recomputed — $130 → **≈$133** (mechanical result of probability shift). Returns: –23% → –19% (5-yr from spot). Entry zone $98–110 → $100–113.
- **§13 Recommendation**: Q1 trigger ✅ de-risked; next review trigger updated to Q2 2026 early August; zones updated ($100–$113 entry, $133–215 trim, ≥$215 exit).

### Thesis Status

- **Overall**: 🟢 **Modestly Strengthened** — Q1 EBITDA beat guide for first time in 3 quarters; Deliveroo reaffirmed at $200M FY2026 target and tracking to "highest growth rate in 4 years"; Q2 GOV guide dramatically above prior consensus; Feb 25 portfolio pruning (4-country exit) signals capital discipline. PW EV rises $130 → $133. Fundamental thesis intact; valuation discipline unchanged.
- **BAIT delta**: All three active lenses (B, A, I) remain Moderate; analytical case modestly improved by Q1 beat. T remains Weak ($0 buyback executed). Conviction: Low-Moderate (unchanged).
- **Price target delta**: Bull $215 (30%) unchanged | Base $110 (55%, up from 50%) | Bear $50 (15%, down from 20%). **PW EV: $130 → $133**.
- **Catalyst & Sentiment delta**: Short interest declined 3.45% → 2.79% (–15% MoM); stock AH +12% then settled –4.3% May 8 = classic "pop-and-fade" pattern; analysts maintained Buy consensus with modest PT trims.

### Recommendation

- **For a non-holder**: 🔴 **Avoid** at $163.93; watch for entry below $113.
- **For a current holder**: 🔴 **Reduce** — spot in Trim zone ($133 < $163.93 < Bull $215); lighten on bounces toward $180+. Q1 thesis modestly strengthened; do not exit fully, but do not add until $100–$113 entry zone.

**Next review trigger**: Q2 2026 earnings — early August 2026. Key watch: adj EBITDA vs. $770–870M guide; first evidence of H2 grocery/retail gross-profit positivity; Deliveroo quarterly run-rate; any buyback execution.

---

## [2026-04-29] — Schema v2.14 valuation lens correction (verbs flip Watch/Hold → Avoid/Reduce)

**Trigger**: Schema v2.14 (Rule #26 extension) mandates a single 5-year forward PW EV lens with mechanical zone derivation (Entry ≤ PW EV − MoS; Trim = PW EV < spot < Bull; Exit ≥ Bull). DASH was the trigger case — prior write-up's "Attractive entry zone $140–155" sat *above* PW EV $130, an internally incoherent dual-lens framing (5-yr PW EV vs. 12–18-mo trader re-rating).

**Sources reviewed**: CLAUDE.md Rule #26 (extended in same commit); §11 scenarios unchanged.

### What Changed
- §0 Summary scenario table: Entry $140–155 → **$98–110**; Trim $245–275 → **$130–215**.
- §0 Summary verbs: 🟡 Watch / 🟡 Hold → 🔴 **Avoid (Watch <$110) / 🔴 Reduce**.
- §0 Why bullets restructured — leads with structural strengths (US dominance, GAAP profitability, SBC discipline) rather than near-term catalyst chase.
- §0 Why-not bullets: explicit "PW EV $130 below spot, stock in Trim zone" as the headline objection.
- §12 Interpretation: rewritten on Rule #26 single-lens basis. Removed "tactical re-rating" / "trade vs. hold divergence" framings — incompatible with v2.14.
- §13 verbs flipped: Non-holder Watch → **Avoid** (Watch <$110); Holder Hold → **Reduce**. Entry zone $140–155 → **$98–110** (PW EV − 15-25% MoS); Trim zone $245–275 → **$130–215** (PW EV < spot < Bull); Exit zone >$300 → **≥$215** (≥ Bull).
- §11 scenarios unchanged (Bull $215 / Base $110 / Bear $50, 5-yr terminal; PW EV $130) — already on the correct horizon.

### Thesis Status
- **Overall**: 🔴 **Weakened** — not on business fundamentals (Q1 2026 print May 6 still ahead) but on valuation discipline. Prior framing concealed that DASH at $169 offers no MoS. Re-rating to ≥ entry zone requires stock to drop ~35% OR Base/Bull case to lift materially.
- **BAIT delta**: Unchanged — Double (B+A+I Mod, T Weak), Conviction Low-Moderate.
- **Price target delta**: §11 scenarios unchanged. PW EV $130 unchanged.
- **Catalyst & Sentiment delta**: Unchanged.

### Recommendation
- **For a non-holder**: 🔴 **Avoid** at $169.33; Watch for entry below $110.
- **For a current holder**: 🔴 **Reduce** — spot in Trim zone per Rule #26; lighten on bounces. Q1 print May 6 could shift the read materially in either direction.

**Next review trigger**: Q1 2026 earnings — May 6, 2026 (post-close). Hard catalyst.

---

## [2026-04-29] — Schema v2.13 Summary migration + price refresh

**Trigger**: Manual format migration to v2.13 Rule #18 Summary block (4-part structure: thesis+verbs · 8-col scenario table · 6-cell KPI strip · 3+3 Why/Why-not bullets one-per-line). Live price re-verified.

**Sources reviewed**: [stockanalysis.com — DASH live quote](https://stockanalysis.com/stocks/dash/) (intraday 2026-04-29).

### What Changed
- Header: Schema v2.9 → v2.13; Last Updated 2026-04-25 → 2026-04-29; live price $176.78 (4/24) → **$169.33 (4/29, –1.54% session)**.
- §0 Summary: rebuilt in v2.13 4-block structure. Scenario table surfaces R/R explicitly (~0.4:1 at spot, anchored to §11 Bull $215 / Bear $50 5-yr terminals per Rule #26). KPI strip slots 4–5 carry US share (60–67%) + subscriber base (35M, +59%) — most thesis-relevant for a three-sided marketplace.
- No section content (§1–§13) altered — pure format migration plus price-line refresh. Thesis, scenarios, recommendation, and zones all unchanged from 2026-04-25 baseline.

### Thesis Status
- **Overall**: Unchanged. Watch (non-holder, $140–155 entry) / Hold (current holder).
- **BAIT delta**: Unchanged — Double overlap (B+A+I Mod, T Weak), Conviction Low-Moderate.
- **Price target delta**: Unchanged — Bull $215 / Base $110 / Bear $50 (5-yr terminals); PW EV ~$130.
- **Catalyst & Sentiment delta**: Price drifted from $176.78 (4/24) → $169.33 (4/29) = –4.2% over 5 sessions; not material on its own.

### Recommendation
- **For a non-holder**: 🟡 Watch — entry $140–155 unchanged.
- **For a current holder**: 🟡 Hold — pre-Q1 (May 6) discipline unchanged.

**Next review trigger**: Q1 2026 earnings — May 6, 2026 (post-close). Hard catalyst.

---

## [2026-04-25] — v2.7+v2.8+v2.9 Combined Refactor (5-yr 10-Ks + Pattern B letters + synthesis discipline + structural consolidation)

**Trigger**: DASH selected as the second ticker (after SHOP) to validate the v2.9 13-section structure on a different business model. Combined application of v2.7 (5-year 10-K + Pattern B quarterly letter baselines), v2.8 (synthesis-over-transcription, ticker-page output discipline, materiality filter, competitive landscape integration), and v2.9 (15 → 13 section consolidation) in one pass.

### What Changed
- **Schema header bumped** from v2.6 → v2.9 (skipped v2.7+v2.8 individual stamps; one pass).
- **Summary**: Added Moat verdict bullet (Narrow); existing primary-source signal bullet preserved with cleaner phrasing.
- **Business Overview**: Bullet-ified extensively. Replaced 2 text-heavy paragraphs with structured bullets covering scale, geographic footprint, revenue model, and 2025 transformation summary. Added explicit founding-insight context that was previously buried in Section 1.
- **Standalone "Moat Assessment" block** between Business Overview and Pivotal Question: REMOVED (Rule #23). All moat content now lives in new Section 3 only.
- **Section 1 (Why Does This Company Exist? + Pivotal Investment Question)**: REMOVED per Rule #23 (v2.9). Founding insight folded into Business Overview; Pivotal Question retained as a header subsection.
- **Sections 3 + 4 merged into new Section 2 ("Revenue Mix & Geographic Split")** per v2.9 — single section with revenue streams table + key operating leverage commentary + multi-year geographic split table (FY2022–FY2026E) showing the international % step-change from 12% → 28-30% post-Deliveroo full year.
- **Section 3 (Competitive Moat & Landscape)**: New combined section per Rule #24. Moat sources table + new comprehensive Competitive Landscape subsection with US food-delivery share table (DoorDash 60-67%, Uber Eats 22-25%, Grubhub 7-10%, Instacart, Amazon Fresh) + International landscape table by region (Wolt + Deliveroo positioning vs. Just Eat, Uber Eats, Talabat, foodpanda, Meituan, Coupang Eats, etc.) + 4 evidence-backed differentiators of DASH's moat vs. peers + tail-risk read flagging Instacart cross-category escalation as the under-priced competitor risk.
- **Section 6 (Key Risks, was Section 8)**: Restructured per v2.8 Rule #25 materiality filter. Removed 7 universal corporate boilerplate rows (quarterly fluctuation, profitability sustainability, growth deceleration, systems failures, merchant dependency, third-party reliance, generic founder dependency). Renamed `Source` column → `Priced In?` column with explicit Partially / Yes / Not flagging per row. Added 2 new rows per Rule #25(d): "Multi-billion-dollar Deliveroo + SevenRooms integration with uncertain outcome" (Partially priced — Wolt precedent provides mitigation) and "Instacart cross-category escalation" (Not priced in — could acquire/partner with restaurant-delivery player). 5-Year Risk Factor Evolution Arc collapsed from table to 1-paragraph synthesis per Rule #21.
- **Sections renumbered**: old 5-15 → new 3-13.
- **Removed all "Per CLAUDE.md v2.X Core Rule #N" lines** from page body per Rule #22 (Section 2 segment detail subsection, Section 4 RMC subsection, Section 6 risks intro, Sources). Light references retained in changelog only.
- **Cross-references updated**: "Section 8 risk" → "Section 6 risk"; "see Section 11" → "see Section 9".
- **Recent Quarterly Trend table**: was already in time-in-columns / metrics-in-rows format from prior v2.6 ingest — no change needed for orientation.

### Thesis Status
- **Overall**: Unchanged. PW EV $130, Double BAIT, Low-Moderate conviction, Watch / Hold (entry $140-155) all preserved. The v2.9 refactor is a structural / quality refinement, not a thesis revision.
- **New analytical edge surfaced** by Competitive Landscape subsection: explicit framing of DASH as the only delivery platform building horizontally across food + grocery + retail + restaurant CRM simultaneously — Uber Eats is rides-led, Grubhub is restaurant-only, Instacart is grocery-only. The vertical-depth differentiator is the cleanest moat argument and is implicit in consensus models but not articulated.
- **Materiality-filtered Section 6** elevated 2 risks consensus does not assign material probability to: Deliveroo integration (Wolt precedent provides mitigation) and Instacart cross-category escalation. Both should be tracked actively.

**Next review trigger**: 📅 **May 6, 2026 — Q1 2026 earnings (post-close)**. First print under Deliveroo full consolidation; H2 2026 grocery/retail commentary will set the FY2026 thesis test.

---

## [2026-04-25] — v2.6 Primary-Source Enrichment (5 Letters + 10-K MD&A)

**Trigger**: First Workflow B refresh after CLAUDE.md v2.6 schema bump (Core Rules #19 + #20). DASH used as the test case to validate that v2.6's primary-source synthesis depth requirements work on a non-Berkshire ticker with a different management voice (Tony Xu) and a different document mix (single-segment marketplace vs. holding company).

**Sources reviewed (additions to v2.5 baseline, all primary)**:
- [Tony Xu IPO Letter / S-1 (Dec 2020)](https://www.sec.gov/Archives/edgar/data/1792789/000119312520292381/d752207ds1.htm) — founding mission verbatim
- [Tony Xu FY2022 Letter (Feb 16, 2023)](https://www.sec.gov/Archives/edgar/data/1792789/000162828023003889/dashq42022ex991.htm) — Wolt rationale verbatim
- [Tony Xu FY2024 Letter (Feb 11, 2025)](https://www.sec.gov/Archives/edgar/data/1792789/000162828025004877/dashq42024ex992-shareholde.htm) — explicit 4-principle framework
- [Tony Xu FY2025 Letter / Q4 2025 release (Feb 18, 2026)](https://ir.doordash.com/news/news-details/2026/DoorDash-Releases-Fourth-Quarter-and-Full-Year-2025-Financial-Results/default.aspx) — Deliveroo *"massive and expensive undertaking"*
- [Q4 2025 Earnings Call Transcript (Feb 18, 2026)](https://www.fool.com/earnings/call-transcripts/2026/02/18/doordash-dash-q4-2025-earnings-call-transcript/) — Deliveroo early-proof + DashPass + autonomous + AI commerce
- [DoorDash 10-K FY2024 (HTML)](https://www.sec.gov/Archives/edgar/data/1792789/000162828025005715/dash-20241231.htm) — Item 1A Risk Factors verbatim
- [DoorDash 10-K FY2025 — StockTitan summary](https://www.stocktitan.net/sec-filings/DASH/10-k-door-dash-inc-files-annual-report-16ce41338de6.html) — Item 1A Risk Factors verbatim (10 verbatim quotes)

### What Changed
- **Schema header**: Bumped DASH page to v2.6.
- **Section 2** (Annual Financial Metrics): Added `### Primary Source: 10-K Segment Detail (FY2025)` subsection per Rule #20 — verbatim 10-K MD&A commentary on segment performance, Deliveroo accounting (intangible categories), DashPass economics, New Verticals trajectory, tech-stack consolidation. Added "What this changes vs. aggregator-only data" 3-bullet synthesis flagging the Q4 FCF compression as integration cost (not deteriorating economics), Tony Xu's *"slightly higher than 2025, excluding Deliveroo"* expectation-setter, and the under-reported 35M subscriber count (+59% YoY).
- **Section 6** (Management & Leadership): Added `### Recent Management Commentary — Primary Source Synthesis` subsection per Rule #19 — verbatim quotes from 5+ letters (IPO + FY2022 + FY2024 + FY2025 + Q4 2025 call) mapped to investment relevance + 5-Year Strategic Framework Arc table + three-observation synthesis. Key insight: the Tony Xu 4-principle framework + Wolt-precedent execution + explicit 2026 expectation-setting *materially reduces* the integration-risk discount currently priced.
- **Section 8** (Key Risks): Restructured per Rule #20 — every row now has a `Source` column flagging whether it's derived from verbatim 10-K Item 1A language, MD&A commentary, or analyst speculation. Added 5 new rows from verbatim Item 1A (quarterly fluctuation, profitability sustainability, growth deceleration, systems failures, merchant dependency) that the v2.5 ingest had missed. Existing rows enriched with verbatim quotes. **Integration risk re-rated**: Wolt is now positive precedent (lowered conjunctive failure probability from 20% → 12–15%). Risks tagged `*[Analyst speculation]*` for transparency.
- **Summary**: Added new 📈 bullet calling out the primary-source signal arc (Tony Xu *"massive and expensive undertaking"* expectation-setting + Wolt precedent + Deliveroo *"growing much faster than expected"* + H2 2026 grocery/retail unit-economics inflection as dominant 2026 catalyst).
- **Sources & Citations**: Restructured into "Primary sources (per CLAUDE.md v2.6 Rules #19 + #20)" + "Tony Xu shareholder letters" + "Coverage and context" + "Live market data" buckets.

### Thesis Status
- **Overall**: 🟢 **Strengthened** vs. v2.5 — the 5-year letter arc demonstrates that the Deliveroo acquisition is internally consistent with the FY2020 founding mission and the FY2022 Wolt playbook (positive precedent), not strategy drift. The –38% drawdown is more time-discount than fundamental-deterioration.
- **BAIT lens**: B+I-Strong now slightly stronger; A unchanged; T unchanged. Conviction ticks from Low-Moderate to **Moderate**.
- **Price target**: Unchanged numerically, but the integration-risk probability re-rate suggests modest tilt to base case from bear case in Section 13/14.
- **New finding**: Tony Xu's explicit framing that FY2026 EBITDA margin will be *"slightly higher than 2025, excluding Deliveroo"* is the most precise expectation-setter in the disclosure cycle and is meaningfully more bullish than the aggregator narrative of "soft 2026 guide."

### Recommendation
- **For a non-holder**: 🟡 Watch — entry zone $140–155 unchanged; primary-source confirmation modestly tightens the entry-zone discipline.
- **For a current holder**: 🟡 **Hold (with bias-to-Add at $155 or below post-Q1)** — strengthened by primary-source confirmation but Q1 2026 print on May 6 is the binary catalyst.

**Next review trigger**: 📅 **May 6, 2026 — Q1 2026 earnings (post-close)**. First print under Deliveroo full consolidation; H2 2026 grocery/retail commentary will set the FY2026 thesis test.

### Test of v2.6 Schema
- **Rule #19 application worked cleanly on a non-Berkshire ticker**: Tony Xu's 4-principle framework + 5-year letter arc surfaced a nuance (Wolt-precedent execution as integration-risk mitigant) that the v2.5 page missed.
- **Rule #20 application worked cleanly with a non-Buffett-style 10-K**: DASH's Risk Factors are clearly enumerated; the verbatim Item 1A integration into Section 8 surfaced 5 risks the v2.5 ingest had missed and provided clean source attribution.
- **The "PDF binary fallback" path was used**: SEC HTML 10-K fetch returned 403; fall-back to StockTitan's structured 10-K summary worked, and the underlying 10-K is cited as the source per Rule #20.

---

## [2026-04-24] — v2.1 Full Re-Ingest (Workflow A) — Fresh Analysis

**Trigger**: User requested fresh report on DASH under the updated v2.1 schema (position-agnostic, single-page consolidated wiki). Prior v1 multi-file structure (overview.md, thesis.md, financials.md) consolidated and deleted; superseded by single `DASH.md`.

**Sources reviewed**:
- Yahoo Finance live chart API (live price $176.78, 52-wk $143.30–$285.50; Apr 24, 2026 intraday; previous close $187.22 = –5.6% session)
- MarketBeat, TipRanks, Public.com (analyst consensus: 34 Buy / 10 Hold / 0 Sell; median target ~$252–278)
- Recent analyst actions: Stifel PT cut $215 → $185 (Apr 10); Bernstein new Buy (Apr 13); MoffettNathanson PT cut $279 → $276 (Apr 14); JPMorgan Buy maintained (Apr 15)
- secform4.com, stocktitan.net (Form 4 filings): Stanley Tang sold 23,125 @ $150 on Apr 2 (unusual — at 52-wk low); Andy Fang, Keith Yandell, Stanley Tang RSU grants Apr 20 (routine)
- Fintel (short interest): 3.45% of float, ~13.17M shares; peer avg 11.07% (DASH is under-shorted)
- DoorDash IR (Q1 2026 earnings date: May 6, 2026 post-close; BusinessWire 2026-04-09)
- DoorDash 10-K FY2025 filed Feb 18, 2026 (SEC EDGAR CIK 1792789; 31,400+ employees, 40+ countries, 9M+ Dashers earned >$20B in 2025)
- Q4 2025 / FY2025 results: Revenue $3.96B Q4 / $13.72B FY; Adj EBITDA $780M Q4 / $2.78B FY; GAAP NI $213M Q4 / $935M FY; orders 903M Q4 (+32%); MAU 56M; subs 35M
- Prior wiki ingest (raw/analyses/DoorDash_Fundamental_Analysis.md.pdf, Mar 2026)

### What Changed from Prior Entry (2026-04-06)

- **Live price**: Unchanged net ($176 → $176.78) but with violent session (–5.6% on Apr 24 from $187.22)
- **52-week high/low**: High unchanged at ~$285 (Oct 2025). Low now $143.30 (set in March 2026) — stock has re-tested lows and recovered modestly
- **Analyst consensus**: Has meaningfully widened: Stifel now at $185 (effectively "fair value here"), median still $252–278. The dispersion signals genuine analytical disagreement, not consensus conviction
- **Insider signal**: Stanley Tang's Apr 2 sale at $150 (52-wk low) is a new data point — the cleanest negative insider signal to date. Alfred Lin's prior $100M buy still dominates in dollar terms
- **Q1 2026 earnings confirmed**: May 6, 2026 post-close
- **Short interest added**: 3.45% of float — notably under-shorted vs. 11% peer average. Reframes the behavioral setup from "bears piled in" to "longs capitulating"
- **Schema change**: Consolidated from 4 files (overview/thesis/financials/changelog) to 2 files (DASH.md + changelog.md) per v2.1 CLAUDE.md. No substantive thesis change — format migration only.

### Thesis Status
- **Overall**: **Unchanged** — same core thesis, refreshed data. Stock is *interesting* but not a high-conviction buy at $176.78
- **BAIT delta**:
  - B: Moderate (unchanged; now reinforced by Tang insider sale and –5.6% session)
  - A: Moderate (unchanged)
  - I: Moderate (unchanged; reinforced by new insider data)
  - T: Weak (unchanged; no new mechanical catalyst)
  - Overall: Double overlap (B+A+I, all Moderate). Conviction Low-Moderate.
- **Price target delta (5-yr scenarios)**: Bull $215 (30%) unchanged | Base $110 (50%) unchanged | Bear $50 (20%) unchanged. PW EV ~$130 (5-yr) — still below current $176.78
- **Catalyst & Sentiment delta**: Analyst target dispersion widened ($185 – $360). Short interest confirmed low. Stanley Tang insider sale at lows added to the watchlist.

### Recommendation
- **For a non-holder**: **Watch** — initiate only in $140–155 attractive entry zone. At $176.78 the 5-year PW EV ($130) is below spot; inadequate compensation for execution + integration + regulatory risk. Tactical trade on May 6 earnings beat is possible but sizing should reflect binary-outcome risk.
- **For a current holder**: **Hold** — do not add, do not exit pre-print. Exiting at –38% off highs forfeits the re-rating optionality on a clear H2 re-acceleration print. Add only if price drops into $140–155 AND thesis remains intact.

**Attractive entry zone**: $140 – $155
**Trim zone**: $245 – $275
**Exit / avoid zone**: >$300

**Thesis-break triggers**:
1. Q1 2026 adj EBITDA < $650M absent external shock
2. Full-year 2026 adj EBITDA guide implies H2 < 55% when refreshed at Q2
3. U.S. market share falls below 58% for two consecutive quarters
4. Gig-worker reclassification legislation advances at state or federal level
5. Advertising revenue growth <25% YoY for two consecutive quarters
6. Deliveroo FY2026 adj EBITDA < $140M (30% below $200M target)
7. New commission cap legislation in a top-10 U.S. metro
8. Tony Xu founder departure

**Next review trigger**: **Q1 2026 earnings — May 6, 2026 (post-close)**. Items to check: (1) adj EBITDA vs. $675–775M guide, (2) H2 pacing commentary + any FY guide update, (3) Deliveroo contribution toward $200M FY target, (4) advertising revenue growth rate, (5) grocery unit economics timeline.

---

## [2026-04-06] — Initial Ingest (from raw/analyses/DoorDash_Fundamental_Analysis.md.pdf)

**Trigger**: User requested DASH ingest from raw analysis PDF (analysis date: 2026-03-02).

**Data points reviewed**:
- DoorDash_Fundamental_Analysis.md.pdf (8-page Buffett/Munger framework analysis)
- Sources within PDF: DASH SEC filings, Q4 2025 earnings press release (Feb 18, 2026), Q4 2025 earnings call, analyst reports (DA Davidson, Truist, BofA, JPMorgan, Morgan Stanley, Evercore ISI)

### What Changed
- Initial compilation — no prior wiki pages existed for DASH
- Overview, thesis, financials, changelog all created from scratch
- Key developments covered in analysis: (1) Q4 2025 revenue $3.96B (+38% YoY), Adj EBITDA $780M (+38%); (2) FY2025 revenue $13.72B, first sustained GAAP profitability ($935M net income); (3) Deliveroo acquisition closed Oct 2, 2025 (~$3.9B); SevenRooms acquired 2025 (~$1.2B); (4) Q3 2025 EPS miss ($0.55 vs. $0.69 est.) + "several hundred million" incremental spend announcement triggered –17% stock drop; (5) stock –38% from $286 52-week high to ~$176; (6) 35M subscribers at year-end, 56M MAU; (7) $5B buyback authorized Feb 2025, $0 executed

### Thesis Status
- **Overall**: Initiated — Watch / Cautious Starter (not a strong buy at current $176; better entry at $140-150 or $120)
- **BAIT signal**: Double overlap (B+A), Low-Moderate conviction
  - B=Moderate (behavioral selloff real but valuation was elevated before; partial mean reversion)
  - A=Moderate (SBC halving, Deliveroo contribution, H2 2026 seasonality underweighted)
  - I=Moderate (Q4 beat, Alfred Lin purchases, Deliveroo slightly ahead of plan)
  - T=Weak (no buyback, no split, no index catalyst)
- **PW EV**: ~$130 vs. $176 price = –26% (5-year horizon) — implies stock is still slightly overvalued at current levels even after the selloff
- **Key insight**: The Buffett/Munger framing in the source analysis explicitly concludes the stock is not a strong buy at $176; better entry exists at $120-140

### Price Targets (5-year scenarios to 2030)
- Bull: ~$215 (30%) — requires revenue $25B + EBITDA margins 15%
- Base: ~$110 (50%) — revenue $22B + EBITDA margins 12%
- Bear: ~$50 (20%) — growth slows, margin pressure, regulation

### Action
- [ ] Buy — only if/when price reaches $140-150 (T2 entry); full position at $120
- [x] Watch — monitor Q1 2026 EBITDA trajectory and H2 2026 margin improvement confirmation
- [ ] Trim — not applicable (no position yet)

**Thesis-break triggers (would close even a starter position)**:
1. Q1 2026 adj EBITDA < $650M absent external shock
2. U.S. market share falls below 58% for 2 consecutive quarters
3. Gig worker reclassification legislation passed (state or federal)
4. EBITDA margin (% of GOV) does not improve in H2 2026 as guided

**Next review trigger**: Q1 2026 earnings (~May 2026); specifically: adj EBITDA vs. $675-775M guidance and H2 margin improvement commentary
