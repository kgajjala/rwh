# FDX — Changelog

Append-only. Most recent entry first.

---

## [2026-11-29] — Paused (Workflow C.1)

**Trigger**: User-directed pause — no longer tracking this ticker.
**Last Active Baseline**: 2026-11-29 v7 migration

### Status
- **Thesis**: Unchanged (frozen at pre-pause state)
- **Verbs at pause**: Watch (≤$229) / Hold

**Next trigger**: none while Paused; `resume {t}` runs a catch-up.

---

## 2026-11-29 — Migration to v7 (Q3 calendar-2026 print, guide raise, buyback, InPost, CFO)

**Trigger**: First print on the new December fiscal year ([Q3 CY2026 release, Oct 28](https://www.sec.gov/Archives/edgar/data/1048911/000104891126000128/fdx-earningsreleasety2026q3.htm)), with a guide raise, a $2.0B buyback, a $1.4B Supply Chain sale, a $2.5B InPost stake and a new CFO. Material event on a pre-v7 page, so done as a v7 full deep dive (Workflow A) with the window as its first update note.
**Sources**: raw/FDX/ (release, recast exhibit, call extract, Investor Day targets, 8-K extracts, XBRL); gaps in raw/FDX/SOURCES.md. Price [Yahoo Finance](https://finance.yahoo.com/quote/FDX/) $311.60, Nov 27, 2026 (cross-checked [StockAnalysis](https://stockanalysis.com/stocks/fdx/statistics/)).

### Scorecard
- Operating margin progress toward ~8% by FY2027–28 — 🟡 Pending — Q3 adjusted margin 5.2% vs 5.1%; U.S. margin slipped 20 bp
- Network 2.0 pace and the $2B-by-2027 lever — ✅ Pass — ~$1B on track for end 2026; >260 stations closed
- Permanent CFO and trade headwind anniversaried — ✅ Pass — Jackson named (starts Nov 30); International adjusted operating income +52%

### Changed
- Page migrated from v3 to v7; the earlier PW EV $372 (Bull $500 / Base $380 / Bear $230) is replaced by a segment model on continuing operations: Bull $620 (20%), Base $390 (50%), Bear $182 (30%), plus $20 of optionality (FDXF stake, InPost stake); PW EV $394
- Entry moves from the 20%-margin-of-safety ≈$298 to the hurdle-derived $229; return at spot is 6.3% a year against the 13% hurdle, so the non-holder verb moves from Initiate to Watch while the business case improved (guide $16.90–$18.10 to $18.00–$18.60)
- Stock $316.83 (Jun 24) to $311.60; 52-week range $214.34–$345.37, 9.8% below the high
- BAIT Double (A-Mod, B-Mod) to Single (A, Moderate); moat Narrow, eroding to Narrow, stable; Outsider grade unchanged (Reinvestor): $2.0B bought near $317 within 8% of the high
- Three new tests: Q4 EPS and 2027 guide; U.S. Domestic margin ≥8.3% and the $2B Network 2.0 target; Q4 International margin ≥5.0%

### Status
- **Thesis**: Unchanged (business better, price needs more than the Base)
- **PW EV**: $372 → $394 · **PW return/yr**: n/a → 6.3% (hurdle 13%) · **R/R**: ~3:1 → 2.4:1 · **BAIT**: Double → Single
- **Verbs**: non-holder Watch (entry ≤$229) · holder Hold

**Next trigger**: Q4 CY2026 results and CY2027 outlook, late January to February 2027 (date not announced).

---

## 2026-06-24 — v3 Initial Ingest

**Trigger**: User requested first-run wiki ingest ("Add a new ticker FDX and run analysis"); no prior FDX page existed. Workflow A per CLAUDE.md. Timing is material — FedEx reported Q4/FY2026 on **June 23, 2026** and completed the **FedEx Freight spin-off (FDXF) on June 1, 2026**.
**Sources reviewed**: Live price via [Google Finance](https://www.google.com/finance/quote/FDX:NYSE) (after-hours $296.74) / [MacroTrends](https://www.macrotrends.net/stocks/charts/FDX/fedex/stock-price-history) (Yahoo & CNBC 403); [FY2026 Q4 8-K](https://www.sec.gov/Archives/edgar/data/0001048911/000104891126000050/fdx-earningsreleasefy2026q4.htm); [BusinessWire FY2026 release](https://www.businesswire.com/news/home/20260623242679/en/FedEx-Reports-Strong-Fourth-Quarter-and-Full-Year-Results); [Investing.com Q4 slides](https://in.investing.com/news/company-news/fedex-q4-fy26-slides-beats-estimates-but-shares-fall-on-outlook-93CH-5467646); [FY2025 10-K (IR PDF)](https://s21.q4cdn.com/665674268/files/doc_financials/2025/q4/FedEX-10K-Form.pdf); [Freight spin completion](https://newsroom.fedex.com/newsroom/global-english/fedex-completes-spin-off-of-fedex-freight); [Q1 FY26 transcript (trade headwind)](https://s21.q4cdn.com/665674268/files/doc_financials/2026/q1/FDX-Q1-FY26-Earnings-Call-Transcript.pdf); [Fred Smith obituary](https://newsroom.fedex.com/newsroom/global-english/frederick-w-smith-visionary-founder-of-fedex-dies-at-80); [2025 Pitney Bowes Index](https://www.investorrelations.pitneybowes.com/news-releases/news-release-details/pitney-bowes-parcel-shipping-index-us-carrier-disruption); [Cass April 2026](https://www.cassinfo.com/freight-audit-payment/cass-transportation-indexes/april-2026); White House EO 14256/14324; [pilot CBA ratification](https://www.supplychaindive.com/news/fedex-pilots-union-tentative-contract-pay-2026/817073/); MarketBeat (consensus / short interest / insiders); stockanalysis.com (UPS comp). Built from parallel research-agent fan-out (market data / financials / strategy-moat / de-minimis-tariff / risks).

### What Changed
- **New page** — v3.0 initial ingest; no prior state.
- **Live price**: ~$297 (June 24, post-print) — June 23 close $317.24 (−3.5%), −6% after-hours on the Q4 reaction. 52-wk range $174.13–$345.37 is **spin-distorted** (June 1 Freight spin); post-spin band ≈ $300–345; all-time closing high $337.49 (June 15, 2026).
- **Structural reset**: FedEx Freight **spun off June 1, 2026** as NYSE: FDXF (1 FDXF per 2 FDX; FedEx retained 19.9%; ~$4.1B cash dividend to parent). FDX is now a parcel/express pure-play. FedEx also **changing fiscal year-end May 31 → Dec 31** effective June 1, 2026.
- **FY2026 (record)**: revenue $94.7B (+8%), adjusted EPS $20.24 (+11%, GAAP $18.55), capex $3.8B (4.0% of rev, company-low) — printed *while absorbing a ~$1B de-minimis/trade headwind*.
- **Q4 FY2026**: rev $25.0B (+13%), adj EPS $6.31 (beat $5.92), adj op margin 8.4% (−70 bps). Stock fell on **FY2027 continuing-ops guide $16.90–$18.10** (optical decline = Freight deconsolidation + ~$350M stranded costs + new pilot-contract cost), not organic weakness.
- **Self-help thesis**: DRIVE $4.0B cost-out achieved (FY2025); Network 2.0 targets +$2B by FY2027; FY2029 Investor-Day target ~8% margin / ~$8B op income / $6B FCF — the re-rating anchor.
- **Management**: founder **Fred Smith died June 21, 2025**; R. Brad Martin chairman; CEO Raj Subramaniam ("profit over volume"); **CFO Dietrich stepped down June 1, 2026** (interim Claude Russ) — succession overhang. ROIC chronically below WACC (~6.7% TTM); TNT (2016) value-destructive. **Outsider grade: Reinvestor (reforming)** — spin = value-unlock + capex discipline, but FY2026 buyback cut to $776M (from $3.0B) is anti-countercyclical.
- **Moat**: Narrow (eroding edges) — world's largest air cargo fleet (~700 aircraft), >220 countries, ~17M pkgs/day, Memphis superhub; RLA labor structure (~1% unionized vs. UPS Teamsters >half) a cost edge; but Amazon now #1 US carrier by volume and secular Express/air decline cap returns.
- **Pilots (ALPA) CBA ratified June 9, 2026** — de-risks a 5-year overhang (cost step-up). ISP joint-employer tail: FedEx won *Doyle/Aleyne* dismissal Jan 2026, but Network 2.0 raises exposure.
- **Scenarios built**: Bull $500 (25%) / Base $380 (50%) / Bear $230 (25%); PW EV $372; R/R ~3:1. Entry (20% MoS) ≈ $298 → post-print dip sits *at* entry.
- **Raw data gaps**: SEC EDGAR / CNBC / Yahoo / BusinessWire 403 on automated fetch — figures cross-verified via IR-hosted PDFs + trade press. FY2025 GAAP EPS, FY2026 FCF, exact Pitney Bowes FedEx/USPS revenue-share %, and verbatim FY2021–FY2026 shareholder letters not directly fetched [link pending]. Spin stranded-cost figure (~$350M) from call coverage, not yet confirmed in filings.

### Thesis Status
- **Overall**: Initiated at Strengthened-leaning — credible de-conglomeration + cost-out + turning freight cycle; gated on FY2029 margin execution vs. a 10-year sub-WACC base rate.
- **BAIT delta**: New — Double (A-Mod, B-Mod); I and T Weak. Moderate conviction, execution-dependent (not a deep-value contrarian setup; +40% YTD).
- **Price target delta**: New — Bull $500 / Base $380 / Bear $230; PW EV $372.
- **Catalyst & Sentiment delta**: New — Moderate Buy (18B/9H/2S), avg PT ~$358, unusually wide $155–$479 dispersion as the Street re-models post-spin; short interest benign ~1.5%; insiders net sellers (Apr 2026 cluster).

### Recommendation
- **For a non-holder**: 🟢 Initiate (scaled, ~$280–300) — at the 20%-MoS entry on PW EV $372; scale, not all-in (execution-dependent, volatile trade backdrop).
- **For a current holder**: 🟡 Hold-Add on weakness — thesis strengthened with the spin; guidance dip is transition optics; you also hold FDXF separately.

**Next review trigger**: First earnings print under the new December fiscal year (~Sept 2026) — clean continuing-ops margin trajectory, Network 2.0 conversion pace, $1B trade headwind anniversaried, permanent-CFO news.
