# INTU — Changelog

*Append-only. Most recent entry first. Format defined in CLAUDE.md.*

---

## [2026-11-29] — Migration to v7: Investor Day (Sep 17), Q1 FY2027 and the Mailchimp sale (Nov 19)

**Trigger**: Material events since the 2026-08-26 baseline: the Sep 17 Investor Day, the FY2026 10-K (Sep 9), Q1 FY2027 with a Credit Karma-driven revenue guide cut (stock -12.8% on Nov 20), an agreement to sell Mailchimp to Bending Spoons, and the DEF 14A (Nov 25). Page migrated from v3 to a v7 deep dive.
**Sources**: [Q1 FY2027 release](https://www.sec.gov/Archives/edgar/data/896878/000089687826000043/fy27q1earningspressrelease.htm) · [prepared remarks](https://investors.intuit.com/_assets/_7a9f62942b3b9f5151594b96c12aa9df/intuit/db/946/10425/webcast_transcript/Q1_FY27_Earnings_Script.pdf) · [Mailchimp 8-K](https://www.sec.gov/Archives/edgar/data/896878/000119312526468834/d182669d8k.htm) · [FY2026 10-K](https://www.sec.gov/Archives/edgar/data/896878/000089687826000037/intu-20260731.htm) · [DEF 14A](https://www.sec.gov/Archives/edgar/data/896878/000089687826000053/intu-20261125.htm). Raw: raw/INTU/press-releases/2026-11-19_Q1-FY27_earnings.txt, raw/INTU/transcripts/2026-11-19_Q1-FY27_prepared-remarks.txt, raw/INTU/investor-day/, raw/INTU/xbrl/, raw/INTU/SOURCES.md (gaps).

### Scorecard
- FY27 revenue growth at or above the 9% floor (Aug page) — 🔴 Fail — guide cut to 8% to 9%, all of it Credit Karma
- Credit Karma not at single-digit growth for two consecutive quarters — 🔴 Fail — Q1 +9%, Q2 Consumer guided down, FY guide 3% to 7%
- QuickBooks paying customers ≤3% for two more quarters with Online Accounting <15% — 🟡 Pending — customers not disclosed; Online Accounting +19%
- TurboTax units not down again in the FY27 season — 🟡 Pending — season Jan to Apr 2027
- Buyback pace holds — ✅ Pass — $1.5B in Q1 (+73%), $6.4B authorized

### Changed
- Spot $341.75 → $271.94 (-20%); 52-wk range $252.84-$681.20, 60% below the high
- Model rebuilt on the SBC-inclusive non-GAAP basis (FY27 guide midpoint $22.97): Bull $835 (25%) / Base $535 (45%) / Bear $218 (30%); Bear cut from $265 as Consumer shrinks in the Bear
- Mailchimp sale ($3.68B, $3.31B cash, close early 2027) left out of the model as roughly neutral; guidance to be updated at close
- Outsider grade Outsider → Outsider-leaning (countercyclical buyback is real and recent; five-year share-count record is weak)
- Competence set to Edge (AI consumer-behavior shift); Bear probability held at 30%
- Three new kill criteria written (Credit Karma, TurboTax, business-platform growth)

### Status
- **Thesis**: Unchanged overall; the Consumer leg Weakened, the price fell further
- **PW EV**: $529 → $515 · **PW return/yr**: n/a (v3 +9.1%) → 19.3% (hurdle 13%) · **R/R**: 6.5:1 → 10.4:1 · **BAIT**: Double (B+I), unchanged
- **Verbs**: non-holder Initiate (entry ≤$340) · holder Add

**Next trigger**: Q2 FY2027 report (Feb 2027): Credit Karma at least +3%, business platform at least +12%; tax season from late January.

---

## [2026-08-26] — Addendum: C-suite appearance sweep (owner-prompted) — consumption-based AI pricing recovered; price re-marked

**Trigger**: Owner asked whether C-suite public appearances (events, podcasts, media) had been considered in the same-day Q4 FY26 update. They had not — the earlier pass sourced the press release, prepared remarks, secondary call transcripts, sell-side reaction and market data, but never swept management media/conference appearances. This entry records what that sweep found and what it changed. Schema fix landed in the same commit (CLAUDE.md Rule #18 broadened to cover management public appearances).

**Sources reviewed**:
- [CNBC *Mad Money* — Goodarzi post-print exclusive with Jim Cramer, Aug 25, 2026](https://www.cnbc.com/video/2026/08/25/we-need-to-grow-faster-and-take-more-market-share-in-diy-taxes-says-intuit-ceo-sasan-goodarzi.html)
- [Constellation Research — Intuit plots AI agent expansion in August with consumption model](https://www.constellationr.com/insights/news/intuit-plots-ai-agent-expansion-august-consumption-model)
- [PYMNTS — Intuit says 75% of enterprise customers deploy AI agents monthly](https://www.pymnts.com/earnings/2026/intuit-says-75-of-enterprise-customers-deploy-ai-agents-monthly/)
- [Intuit IR calendar](https://investors.intuit.com/news-events/ir-calendar) (event coverage check across the lookback window)
- [Intuit + Anthropic partnership press release](https://investors.intuit.com/news-events/press-releases/detail/1305/intuit-and-anthropic-partner-to-bring-trusted-financial-intelligence-and-custom-ai-agents-to-consumers-and-businesses)
- [Google Finance — INTU](https://www.google.com/finance/quote/INTU:NASDAQ) ($341.75, Aug 26, 10:42 a.m. ET)

### What Changed
- **Appearance coverage (the gap)**: one C-suite appearance in the window was missed — **CNBC *Mad Money*, Aug 25, Goodarzi post-print**. IR-calendar check confirms the only other appearances (Mizuho Technology + Nasdaq Investor conferences, Jun 9) pre-date the FY27 reset, and **no Goldman Sachs Communacopia 2026 appearance is scheduled** (the 2025 CFO fireside does not carry forward) — so Investor Day Sep 17 remains the correct next catalyst.
- **Material disclosure recovered — the barbell**: the prepared remarks carry a **consumption-based pricing model for AI and human-expert services** launching in August (per-seat → per-outcome) plus explicit **"pricing actions at the higher end of our portfolio,"** with strongest test adoption in Advanced/Plus tiers. The prior entry described only the *cut* half of the pricing strategy. Also recovered: **QuickBooks Workforce**, an **AI agent builder** for industry-specific KPIs, an Intuit business credit card, and Goodarzi's outcome metrics (*"getting paid four days faster and reducing manual work by 30%"*).
- **Summary**: thesis paragraph now carries the barbell; a fourth 🟢 Why bullet added for the consumption-pricing vector
- **§2**: new revenue-lever bullet — the high end is being repriced *up* while the entry tier is cut
- **§4 RMC**: two additions — the consumption-pricing quote, and Goodarzi's CNBC self-diagnosis that the customer-growth slowdown came from Intuit's own focus shift to the agentic platform and three Big Bets (Assisted Tax, Money, Mid-market), not competitive loss. Flagged as a claim to hold management to, not evidence.
- **§5**: initiative 3 rewritten from "agentic AI, monetization indirect" to the pricing-architecture change it actually is — named as the most under-modelled item in the FY27 guide
- **§9**: new **Management Appearances (Last 90 Days)** subsection; forward-event coverage confirmed
- **§10**: A-lens gains the barbell as a second analytical edge; I-lens gains the consumption-pricing disclosure (present in prepared remarks, near-absent from the coverage that set the tape)
- **§8 / §11 / §12 / §13**: re-marked from $346.93 (9:47 a.m.) to **$341.75** (10:42 a.m.; session range $322.57–$351.39) — ≈14.9× FY27E (≈11.9× ex-SBC), ≈9.2% FCF yield, ≈$93.5B cap; expected return +52% → **+55%**; R/R ≈6:1 → **≈6.5:1**

### Thesis Status
- **Overall**: **Unchanged from this morning's entry — Weakened vs. the June baseline.** The recovered disclosures do not move the guided arithmetic (FY27 still +9–10%, TurboTax still +2–3%, GBS algorithm still cut) and so do not move PW EV, scenarios, probabilities or verbs. They do materially improve the *interpretation*: this is a two-sided pricing architecture change, not a one-way price war, and that is a better-supported base case than the prior entry conveyed.
- **BAIT delta**: verdict held at **Double (B+I) / Moderate**. A-lens content strengthened (second edge added) without changing its Moderate rating; I-lens content strengthened within Moderate-Strong.
- **Price target delta**: none. Bull $845 / Base $530 / Bear $265 and PW EV ≈$529 all unchanged; R/R ≈6:1 → ≈6.5:1 is purely the lower spot mark.
- **Catalyst & Sentiment delta**: Management Appearances subsection added; no Goldman Communacopia 2026 appearance to add; Investor Day Sep 17 confirmed as the sole scheduled forward event.

### Recommendation
- **For a non-holder**: 🟢 **Initiate (scaled)** — unchanged.
- **For a current holder**: 🟡 **Hold-Add on weakness** — unchanged; prefer adds below ≈$320.

**Next review trigger**: **Investor Day — Sep 17, 2026**, where the consumption-pricing model and the FY27 revenue contribution assumed from it should be sized. Unchanged otherwise.

---

## [2026-08-26] — Earnings: Q4 FY26 beat, but the FY27 guide resets the franchise (9–10% revenue, TurboTax repriced down, GBS algorithm cut 15–20% → 10–15%, SBC folded into non-GAAP)

**Trigger**: Q4 FY2026 earnings reported 2026-08-25 (post-close) — Intuit's fiscal year ends July 31. Material event under Workflow B. Accompanied by two accounting changes (share-based compensation enters non-GAAP from FY2027; Mailchimp becomes a separate reportable segment), a 15% dividend raise, and same-morning downgrades from JPMorgan and Bank of America.

**Sources reviewed**:
- [Intuit — Q4 and Full Year FY2026 Results; Sets FY2027 Guidance (Aug 25, 2026)](https://investors.intuit.com/news-events/press-releases/detail/1320/intuit-reports-fourth-quarter-and-full-year-fiscal-2026-results-sets-fiscal-2027-guidance) · [PDF](https://investors.intuit.com/_assets/_ebf221201360a81ed3f472a03a3a5850/intuit/news/2026-08-25_Intuit_Reports_Fourth_Quarter_and_Full_Year_1320.pdf) · [BusinessWire](https://www.businesswire.com/news/home/20260825805841/en/Intuit-Reports-Fourth-Quarter-and-Full-Year-Fiscal-2026-Results-Sets-Fiscal-2027-Guidance)
- [Intuit — Q4 FY26 prepared remarks (PDF)](https://investors.intuit.com/_assets/_cbcc21959b1d1fa6fe15e8e5b43cc3a2/intuit/db/946/10378/webcast_transcript/Q4+FY26+Earnings+Script.pdf); [Q4 FY26 call transcript — Investing.com](https://uk.investing.com/news/stock-market-news/earnings-call-transcript-intuit-beats-q4-2026-estimates-but-shares-fall-on-softer-outlook-93CH-4846801); [Benzinga transcript](https://www.benzinga.com/news/26/08/61424191/transcript-intuit-q4-2026-earnings-conference-call); [AlphaStreet transcript](https://news.alphastreet.com/intuit-inc-intu-q4-2026-earnings-call-transcript/)
- [Investing.com — Wall Street downgrades Intuit after earnings (JPMorgan → Neutral $331; BofA → Neutral $360)](https://www.investing.com/news/stock-market-news/wall-street-downgrades-intuit-after-earnings-as-reset-signals-broader-challenges-4876818)
- [Yahoo Finance — Truist cuts to Hold, PT $350 (Aug 4)](https://finance.yahoo.com/markets/stocks/articles/intuit-cut-hold-truist-softening-132526441.html); [Yahoo Finance — Piper Sandler initiates Underweight, PT $250 (Jul 14)](https://finance.yahoo.com/markets/stocks/articles/intuit-shares-slip-piper-sandler-110934932.html); [Benzinga — pre-print cuts (Citi/Mizuho/Deutsche Bank/Jefferies)](https://www.benzinga.com/analyst-stock-ratings/price-target/26/08/61377093/intuit-gears-up-for-q4-print-here-are-the-recent-forecast-changes-from-wall-streets-most-accurate-analysts)
- [PRNewswire — *Baldwin v. Intuit* securities class action filed; Sep 8, 2026 lead-plaintiff deadline](https://www.prnewswire.com/news-releases/intu-shareholder-alert-september-8-2026-lead-plaintiff-deadline-in-intuit-inc-securities-class-action---contact-suewallst-302851153.html)
- [Google Finance — INTU](https://www.google.com/finance/quote/INTU:NASDAQ) ($346.93, Aug 26 9:47 a.m. ET); [Yahoo Finance](https://finance.yahoo.com/quote/INTU/) (Aug 25 close $357.46); [stockanalysis.com](https://stockanalysis.com/stocks/intu/) · [statistics](https://stockanalysis.com/stocks/intu/statistics/) · [forecast](https://stockanalysis.com/stocks/intu/forecast/)
- [SECForm4 — INTU insider transactions](https://www.secform4.com/insider-trading/896878.htm); [GuruFocus — July rebound](https://www.gurufocus.com/news/8951715/intuit-intu-rebounds-in-july-after-significant-firsthalf-decline)
- Raw saved: `raw/INTU/press-releases/2026-08-25_Q4-FY26_earnings.txt`, `raw/INTU/transcripts/2026-08-25_Q4-FY26_transcript-notes.txt`

### What Changed
- **Header**: Last Updated 2026-06-15 → 2026-08-26
- **Live price**: $276.73 → **$346.93** (Aug 26, 9:47 a.m. ET intraday; Aug 25 close $357.46, overnight low ≈$320.60, Aug 26 open gap $322.73)
- **52-wk range**: $268.01–$813.70 → **$252.84–$705.08**; –66.0% → **–50.8%** from high; +3.3% → **+37.2%** above low
- **Summary**: Rewritten around the Q4 print and the FY27 reset; verb line downgraded to 🟢 Initiate (scaled) / 🟡 Hold-Add; scenario table rebased; KPI strip now leads with the SBC-inclusive FY27E P/E
- **Business Overview**: Rewritten — FY26 actuals, the deliberate DIY price cut, QuickBooks Free/Lite, LLM distribution, and the two accounting changes
- **Pivotal Question**: Re-anchored on the two customer numbers (QBO paying customers +3%, TurboTax units −2%) as the J-curve-vs-disruption test
- **Key Stats**: Full refresh — FY26 actuals, FY27 guide (incl. the ex-SBC equivalent), dividend $4.80 → **$5.52 (+15%)**, buyback, net debt, consensus, short interest
- **§1 Financials**: FY2021 column dropped, **FY2026 actuals column added** (rev $21.448B +14%; GAAP op inc $5.884B, 27.4% margin; GAAP EPS $16.46; non-GAAP EPS $24.27; OCF $8.838B; buybacks $5.5B); FY2027 guide column added; **Q4 FY26 quarter row added**; new paragraph reconciling the SBC definitional break ($5.81/sh → ex-SBC equivalent ≈$28.69–$28.93, ≈+18–19% *[Derived]*)
- **§2 Revenue Mix**: Segment table rebuilt to FY2026 actuals + FY2027 guidance; **Mailchimp broken out as a separate segment (−1% to 0%)**; revenue levers rewritten around QBO paying customers 8.9M (+3%), Online Accounting +23%, QuickBooks Free/Lite (>20K in month one), mid-market +39% / customers +28% / IES >$145M annualized (4× YoY), Desktop (~25% of GBS) declining, TurboTax units 39.0M (−2%), Credit Karma ≈2× cross-sell ARPC
- **§3 Moat & Landscape**: Moat rating **Wide → Wide, narrowing**; TurboTax brand row downgraded Strong → Moderate-Strong; QuickBooks funnel stall added as the top vulnerability; competitor tables refreshed (Cash App Taxes promoted as proximate cause of the unit decline; an "AI-native / LLM filing" row added as the key unquantified input); OpenAI reframed from named entrant to **distribution channel**
- **§4 Management**: Goodarzi accountability + "creating the pressure" quotes added; Aujla's SBC and margin rationale added; capital allocation refreshed ($5.5B FY26 / $2.1B Q4 buybacks, +15% dividend, $293M Q4 restructuring, $7.9B remaining); **Outsider grade held at Outsider** and surfaced to the Summary per Rule #25 (material capital-allocation event); RMC rebuilt around the price concession, AI-as-channel, and the algorithm reset
- **§5 Growth**: Reordered — "funnel reconstruction" promoted to the #1 initiative; IES/agent metrics updated; LLM distribution added as a new vector; Mailchimp reframed as managed cash flow
- **§6 Risks**: FY27-deceleration risk marked ~~struck~~ **MATERIALIZED [2026-08]**; **new top risk — QuickBooks funnel stall (High/40%)**; AI-native DIY share loss 35% → **45%**; new "price-for-volume reset fails" row (40%); Mailchimp impairment 30% → **40%**; securities probe escalated to a **filed class action** (*Baldwin v. Intuit*, No. 26-cv-7086, N.D. Cal.); IES-vs-NetSuite 25% → 20% on traction; evolution summary rewritten
- **§7 Macro**: AI-macro paragraph rewritten with both sides' FY26 evidence; de-rating restated on the SBC-inclusive basis (≈35× → ≈15×); ≈7% TAM penetration added
- **§8 Valuation**: Fully rebased to $346.93 — **≈15.1× FY27E SBC-inclusive** (≈12.0× ex-SBC), ≈17.1× GAAP, ≈4.1× EV/Rev, **≈9.0% FCF yield** (≈6.5% treating SBC as cash); peer table to FY27E; assessment rewritten to retire the "priced like a no-growth utility" framing; fair value $440–520 → **$420–500**
- **§9 Catalyst & Sentiment**: Full refresh — price path Jun 12 → Aug 26 including the ≈25% pre-print rally; **JPMorgan Overweight → Neutral ($605 → $331)** and **BofA Buy → Neutral ($400 → $360)**; Truist Buy → Hold (Aug 4); Piper Sandler initiates Underweight $250 (Jul 14); pre-print cut cluster (Citi/Mizuho/DB/Jefferies); consensus median ≈$447 → **≈$408**; short interest 10.4M/3.89% → **12.14M/4.54%** off a 15.82M peak; Prabhu $541K open-market buy added; catalysts reset to **Investor Day Sep 17**, FY26 10-K (~Sep), Q1 FY27 (~late Nov)
- **§10 BAIT**: **Triple overlap / Moderate-High → Double overlap (B+I) / Moderate**. B Strong → Moderate-Strong (25% pre-print rally removed the capitulation setup); **A Strong → Moderate** (Q4 supplied the fundamentals and they were worse); I Moderate → Moderate-Strong (SBC bridge, IES/agent metrics, Free/Lite proof points); T Weak → Moderate (higher-low structure, shorts covering, buyback bid)
- **§11 Scenarios**: **Migrated 3-year → 5-year terminal per Rule #24** (mid-2031) and restated on the SBC-inclusive EPS basis; Bull $720 (30%) → **$845 (25%)**; Base $555 (45%) → **$530 (45%)**; Bear $220 (25%) → **$265 (30%)**
- **§12 PW EV**: $521 → **≈$529**; expected return +88% → **+52%** (≈8.8%/yr); R/R ≈8:1 → **≈6:1**
- **§13 Recommendation**: Thesis sentence rewritten; holder verb **Add → Hold-Add on weakness**; entry zone $268–360 → **$280–400**; trim $521–720 → **$529–845**; exit ≥$720 → **≥$845**; thesis-break triggers rebuilt around QBO paying-customer growth, FY27 TurboTax units despite lower pricing, a further algorithm cut at Investor Day, and buyback-pace erosion; next review → **Investor Day, Sep 17, 2026**

### Thesis Status
- **Overall**: 🔴 **Weakened** (direction preserved, conviction and asymmetry both cut). The quarter beat, FY2026 delivered +14% revenue / +20% EPS, and the buyback nearly doubled — but the forward picture deteriorated on four fronts at once: FY27 revenue guided to **9–10%** (below the 11–12% pre-guide), TurboTax guided to **+2–3% *because Intuit is cutting entry-level prices***, the long-term **GBS algorithm cut from 15–20% to 10–15%**, and customer growth stalled in **both** franchises (QBO paying customers +3%, TurboTax units −2%). The FY27-deceleration risk this page carried at 30% has materialized. Partially offsetting: the headline FY27 EPS "decline" is a **definitional artifact** — SBC now sits inside non-GAAP, and on a like-for-like basis the guide is ≈+18–19% *[Derived]*, above the CFO's mid-teens commitment. No thesis-break trigger has fired.
- **BAIT delta**: **Triple overlap / Moderate-High → Double overlap (B+I) / Moderate.** The A-lens carried this thesis and Q4 removed most of its foundation.
- **Price target delta**: Bull $720 → **$845** | Base $555 → **$530** | Bear $220 → **$265**; horizon migrated 3-yr → **5-yr terminal**; PW EV $521 → **≈$529**; R/R ≈8:1 → **≈6:1**. PW EV is roughly flat because a higher realized FY26 earnings base offsets a lower growth algorithm — the asymmetry compressed because the *stock* rallied ≈25% into the print, not because the target moved.
- **Catalyst & Sentiment delta**: Two same-morning bulge-bracket downgrades to Neutral (JPMorgan, BofA) on top of Goldman (Sell), Piper Sandler (Underweight) and Truist (Hold) — five firms now off the bull case. Consensus median ≈$447 → ≈$408 and still resetting. Short interest built to 15.82M then covered to 12.14M. Securities probe → **filed class action**. Next catalyst Q4 FY26 → **Investor Day Sep 17**.

### Recommendation
- **For a non-holder**: 🟢 **Initiate (scaled)** — $346.93 sits inside the entry zone, ≈34% below a ≈$529 PW EV, at ≈15.1× FY27E with a ≈9% FCF yield. Scale rather than commit: Investor Day (Sep 17) can reset the long-term framing either way.
- **For a current holder**: 🟡 **Hold-Add on weakness** *(downgraded from Add)* — franchise intact and the buyback is retiring ~6% of the cap a year, but the asymmetry compressed ≈8:1 → ≈6:1 and the compounder framing narrowed. Prefer adds below ≈$320 (the post-print gap level) over adds at spot.

**Next review trigger**: **Investor Day — Sep 17, 2026** (long-term targets after the algorithm cut + the promised full FY2024–FY2026 segment-margin recast). Interim pull-forward on the FY2026 10-K Item 1A diff (~Sep) or any disclosed competitive share data.

---

## [2026-06-15] — Post-Earnings Weakness: –13% further slide on Goldman→Sell + OpenAI entry + $1.75B debt + securities-fraud probe

**Trigger**: User requested a post-earnings re-evaluation of INTU's continued weakness. No new earnings since Q3 FY26 (next is Q4 FY26, Aug 2026), but the stock fell a further ≈13% (from $319.45 on May 22 to **$276.73** on June 12, a fresh 52-wk low of $268.01) on a cluster of non-earnings events. Material event under Workflow B.

**Sources reviewed**:
- [stockanalysis.com — INTU](https://stockanalysis.com/stocks/intu/) (live $276.73, June 12 close; mkt cap $75.7B; P/E TTM 16.9; 52-wk low $268.01)
- [GuruFocus — Goldman Sachs downgrade Neutral→Sell, PT $519→$276 (June 2)](https://www.gurufocus.com/news/8895705/intu-downgraded-by-goldman-sachs-price-target-lowered-to-276); [GuruFocus — –6.86% reaction](https://www.gurufocus.com/news/8896109/intuit-intu-faces-downgrade-from-goldman-sachs-shares-drop-686?mobile=true); [Yahoo — Goldman cites AI tax rivals + Mailchimp decline](https://finance.yahoo.com/markets/stocks/articles/goldman-sachs-downgrades-intuit-ai-104654463.html)
- [Simply Wall St — OpenAI launches consumer personal-finance tool overlapping TurboTax + Credit Karma; remains paid Intuit model partner (May 27)](https://simplywall.st/stocks/us/software/nasdaq-intu/intuit/news/intuit-faces-turbotax-pricing-probe-as-openai-enters-persona)
- [Yahoo — Intuit –8.8% on $1.75B senior notes (4.950% 2031 + 5.500% 2036)](https://finance.yahoo.com/markets/stocks/articles/intuit-intu-down-8-8-081011424.html)
- [PRNewswire — securities-fraud investigation into TurboTax 2026-season pricing disclosures](https://www.prnewswire.com/news-releases/stock-drop-alert-intuit-intu-20-stock-drop-on-pricing-issues-trigger-securities-fraud-investigation-on-behalf-of-investors-302794408.html)
- [Fintel — short interest 3.89% of float, 10.4M shares, 2.2 DTC (June 11)](https://fintel.io/ss/us/intu)

### What Changed
- **Header**: Last Updated 2026-05-22 → 2026-06-15; Live Price $319.45 → **$276.73** (June 12 close); 52-wk low $302.36 → $268.01; –60.7% → –66.0% from high
- **Summary**: Thesis rewritten — the further ≈13% slide attributed to Goldman Sell + OpenAI entry + debt raise + fraud probe (not earnings); scenario table rebased (Now $277 ≈2%ile, Bear $220, PW EV $521, R/R ≈8:1); KPI strip FY26E P/E 13.4× → 11.6×, FCF yld 7% → 8%; Why/Why-not refreshed; verb line gains "opportunity with an escalating tail" caveat
- **Business Overview**: Added OpenAI "frenemy" personal-finance entry paragraph as proximate slide driver
- **Pivotal Question**: Rebased to $277; OpenAI direct entry added as the third structural-risk pillar
- **Key Stats**: Price/cap/52-wk/P-E/short-interest refreshed; new debt row ($1.75B notes); consensus median $502 → ~$447; Goldman Sell flagged
- **§3 Moat**: Added OpenAI direct-entry vulnerability (named, 700M+ weekly-user entrant) as top of the vulnerabilities list
- **§4 Management**: Added $1.75B June debt raise to capital allocation (net cash → ~$1.1B net debt; term-funds buyback; –8.8% market reaction)
- **§6 Risks**: AI-commoditization probability 30% → 35% (OpenAI makes it concrete); added securities-fraud class-action row (Low-Med/30%); evolution summary rewritten to add OpenAI + litigation
- **§7 Macro**: AI-macro paragraph adds OpenAI consumer entry; de-rating updated 60% → 67% (35× → 11.6×)
- **§8 Valuation**: Rebased to $277 — ~11.6× FY26E, ~10.1× FY27E, ~3.6× EV/Rev, ~8% FCF yld, $75.7B cap; fair value trimmed $480–560 → $440–520 (OpenAI overhang on terminal multiple); Goldman Sell PT $276 = spot noted
- **§9 Catalyst/Sentiment**: Full refresh — Goldman Sell (June 2), OpenAI tool (May 27), $1.75B debt, fraud probe, short interest 3.89%, consensus median ~$447; upcoming catalysts add OpenAI-traction + fraud-probe watch
- **§10 BAIT**: B (deeper drawdown on no data) and A (Goldman target at spot) refreshed with honest OpenAI counterweight; T notes fresh $268 low + weak-tape-into-August; verdict held Triple overlap / Moderate-High but explicitly flagged higher-variance
- **§11 Scenarios**: Rebased to $277; **bear deepened $270 → $220 and re-weighted 20% → 25%** (OpenAI entry); Bull 33% → 30%, Base 47% → 45%; Bull/Base terminals held ($720/$555)
- **§12 PW EV**: $552 → **$521** (bear deepening offsets lower spot); expected return +73% → **+88%**; R/R 8.1:1 → **~7.8:1**
- **§13 Recommendation**: Added explicit "mispricing vs. risk" verdict (on-balance opportunity, higher-variance); entry zone $300–415 → $268–360; trim $555–720 → $521–720; thesis-break triggers add OpenAI/AI-native share loss (promoted to #1) + fraud-probe escalation

### Thesis Status
- **Overall**: **Unchanged direction (Initiate/Add), wider but higher-variance asymmetry**. The continued slide is ~70% sentiment/positioning against a still-rising earnings stream, but OpenAI's direct entry is a genuine new fundamental that fattens the bear tail — hence PW EV ticked down ($552 → $521) even as the entry price improved. No thesis-break trigger has fired.
- **BAIT delta**: Verdict held (Triple overlap; Moderate-High), now explicitly higher-variance. B strengthened (deeper drawdown on no data); A gains "Goldman target at spot" but adds OpenAI terminal-multiple caveat.
- **Price target delta**: Bull $720 (33%→30%) | Base $555 (47%→45%) | Bear $270→**$220** (20%→25%); PW EV $552 → **$521**; R/R ~8:1.
- **Catalyst & Sentiment delta**: Goldman → Sell (first bulge-bracket Sell; PT at spot); OpenAI personal-finance launch; $1.75B debt; securities-fraud probe; consensus median $502 → ~$447; short interest 3.73% → 3.89%.

### Recommendation
- **For a non-holder**: 🟢 **Initiate** (incrementally) — $277; PW EV ~$521 (+88%); ~8:1 R/R; pay-you-to-wait multiple, size for a weak tape into August
- **For a current holder**: 🟢 **Add** — sub-$300 is the most attractive entry in INTU's history; company repurchasing into the low. Aug Q4 + FY27 guide is the decision gate

**Next review trigger**: Q4 FY26 earnings + first formal FY27 guide — Aug 2026. Interim pull-forward on securities-fraud escalation or any OpenAI-traction disclosure.

---

## [2026-05-22] — Earnings: Q3 FY26 (beat-and-raise, –20% reaction) + 17% restructuring + Direct File de-risk

**Trigger**: Q3 FY26 earnings reported 2026-05-21 (post-close) — Intuit's tax-season quarter. Material event under Workflow B. Coincides with a ~17% workforce reduction announcement and the confirmed permanent termination of IRS Direct File.

**Sources reviewed**:
- [Intuit Q3 FY26 press release (IR)](https://investors.intuit.com/news-events/press-releases/detail/1312/intuit-reports-strong-third-quarter-results-and-raises-full-year-revenue-guidance)
- [Q3 FY26 earnings transcript — Globe and Mail](https://www.theglobeandmail.com/investing/markets/stocks/INTU/pressreleases/2049766/intuit-intu-q3-2026-earnings-transcript/)
- [Q3 FY26 earnings transcript — Insider Monkey](https://www.insidermonkey.com/blog/intuit-inc-nasdaqintu-q3-2026-earnings-call-transcript-1766470/)
- [Q3 FY26 transcript — Motley Fool](https://www.fool.com/earnings/call-transcripts/2026/05/20/intuit-intu-q3-2026-earnings-transcript/)
- [CNBC — 17% workforce cut "nothing to do with AI"](https://www.cnbc.com/2026/05/20/intuit-ceo-says-companys-17percent-workforce-cut-had-nothing-to-do-with-ai.html); [TechCrunch — 3,000+ layoffs](https://techcrunch.com/2026/05/20/intuit-to-lay-off-over-3000-employees-to-refocus-on-ai/)
- [Federal News Network — IRS Direct File terminated for 2026](https://federalnewsnetwork.com/it-modernization/2025/11/irs-direct-file-will-not-be-available-in-2026-agency-tells-states/)
- [Benzinga — post-Q3 analyst target cuts](https://www.benzinga.com/analyst-stock-ratings/price-target/26/05/52723048/these-analysts-cut-their-forecasts-on-intuit-after-q3-results)
- [stockanalysis.com — INTU price/consensus](https://stockanalysis.com/stocks/intu/) (live $319.45, May 22 intraday); [Fintel — short interest](https://fintel.io/ss/us/intu)
- Raw saved: `raw/INTU/press-releases/2026-05-21_Q3-FY26_earnings.txt`, `raw/INTU/transcripts/2026-05-21_Q3-FY26_transcript.txt`

### What Changed
- **Schema/Header**: v2.9 → v2.14 (lazy migration); Last Updated 2026-04-26 → 2026-05-22; Live Price $395.95 → **$319.45** (May 22 intraday); 52-wk low $342.11 → $302.36; –51% → –60.7% from high
- **Summary**: Rebuilt to v2.14 four-part structure (thesis + verbs / 8-col scenario table / 6-cell KPI strip / Why·Why not·Next read)
- **§1**: Added Q3 FY26 quarter (rev $8.56B +10%, GAAP EPS $11.09, non-GAAP $12.80); raised FY26 guide column ($21.341–21.374B rev; $23.80–23.85 non-GAAP EPS); added FY27 prelim (+11–12% rev, "mid-teens" EPS); Q3 read paragraph on the beat-vs-(–20%) gap
- **§2**: Segment growth refreshed to Q3 (GBSG +15%, Online Ecosystem +19%, QBO Advanced+IES ~+38%, TurboTax +7%, Credit Karma +15%, ProTax flat); TurboTax Live now ~53% of TurboTax revenue; Mailchimp "evaluated a sale, retained as cash-flow asset"
- **§3**: IRS Direct File row struck (✅ terminated); value-tier price competition (Cash App Taxes/FreeTaxUSA) elevated as the active consumer-tier vulnerability; moat-differs paragraph updated
- **§4**: Capital allocation updated ($1.6B Q3 buyback + $8B new authorization; 17% workforce cut; Mailchimp sale evaluation); RMC refreshed with Q3 quotes ("customers buy confidence not code", "we lost on price", CFO "at least mid-teens EPS growth")
- **§5**: IES +37% QoQ contracts; TurboTax Live +36%/53% of revenue; Credit Karma +15%/decel; AI "clear net tailwind"
- **§6**: **Dropped IRS Direct File risk (✅ resolved — terminated)**; added two new rows — FY27 revenue deceleration (Medium-High/30%) and TurboTax DIY value-tier price competition (Medium/35%); evolution summary rewritten
- **§7**: Direct File macro/regulatory paragraphs rewritten (program terminated); AI-macro multiple updated 17× → 13.4×
- **§8**: Multiples rebased to $319.45 (~13.4× FY26E, ~11.7× FY27E, ~4.1× EV/Rev, ~7% FCF yield); assessment + fair value ($480–560) refreshed
- **§9**: Full refresh — price/positioning, post-Q3 analyst cut cluster table (RBC→$500, KeyBanc→$450, Barclays→$443, Oppenheimer→$406, Stifel→$375; Freedom Broker downgrade→Hold), median ~$502; short interest 3.73% (+39% MoM, flagged); $1.6B/$8B buyback; news (Q3, 17% layoff, Direct File, Apr-28 mgmt reorg); upcoming catalysts reset to Q4 FY26 (Aug) + Investor Day (Sep 17)
- **§10 BAIT**: Refreshed — B/A strengthened on beat-and-raise + Direct File de-risk; honest A-lens caveat on FY27 decel; T notes new 52-wk low + buyback bid. Verdict held Triple overlap / Moderate-High
- **§11**: Scenarios rebased to $319.45 spot, Direct File removed from all cases — Bull $720 (33%) / Base $555 (47%) / Bear $270 (20%)
- **§12**: PW EV $566 → **$552**; expected return +43% → **+73%**; R/R 4.7:1 → **~8.1:1** (bear terminal now only ~15% below spot)
- **§13**: Zones rederived per Rule #26 (entry $300–415, trim $555–720, exit ≥$720); thesis-break triggers swapped (removed Direct File >10%; added FY27 <10% growth + value-tier price-spread); next review → Q4 FY26 (Aug 2026)

### Thesis Status
- **Overall**: **Unchanged direction, strengthened asymmetry** — Initiate/Add maintained. Net of this print: a major structural risk (Direct File) was *removed* and FY26 guidance/buyback *improved*, while the price fell ~19% — widening the PW EV gap. Offsetting negative: FY27 revenue decel to 11–12% is a genuine new concern that caps the bull's top-line ceiling.
- **BAIT delta**: None to the verdict (Triple overlap; Moderate-High). A-lens gains the Direct File de-risk but adds a deceleration caveat.
- **Price target delta**: Bull $750 → $720 | Base $550 → $555 | Bear $280 → $270; PW EV $566 → $552 (3-yr). R/R 4.7:1 → ~8.1:1.
- **Catalyst & Sentiment delta**: Consensus median $700 → ~$502 (post-Q3 cuts, all ratings held bar one small-broker downgrade); short interest +39% MoM (flagged, absolute modest); next catalyst Q3 FY26 → Q4 FY26 (Aug 2026).

### Recommendation
- **For a non-holder**: 🟢 **Initiate** — $319.45; PW EV ~$552 (+73%); ~8:1 R/R; structural picture improved this cycle
- **For a current holder**: 🟢 **Add** — sub-$360 is the most attractive entry in INTU's public history; company repurchasing $1.6B/qtr into the low

**Next review trigger**: Q4 FY26 earnings + first formal FY27 guide — Aug 2026.

---

## [2026-04-26] — v2.9 Schema Retrofit

**Trigger**: Schema upgrade from v2.5 to v2.9 — full page rewrite applying 13-section structure, competitive landscape (Section 3), management commentary synthesis (Section 4), materiality-filtered risk table (Section 6), and all visual/source-linking rules.

**Sources reviewed**:
- [stockanalysis.com — INTU](https://stockanalysis.com/stocks/intu/) (live price, market cap, financials; April 24, 2026)
- [Motley Fool — INTU Q2 FY26 earnings call transcript](https://www.fool.com/earnings/call-transcripts/2026/02/26/intuit-intu-q2-2026-earnings-call-transcript/) (February 26, 2026)
- [stockanalysis.com — INTU forecast](https://stockanalysis.com/stocks/intu/forecast/) (analyst consensus; April 2026)
- [Fintel — INTU short interest](https://fintel.io/ss/us/intu) (April 24, 2026)
- [6sense — QuickBooks market share](https://6sense.com/tech/accounting/quickbooks-market-share)
- [stockanalysis.com — HRB](https://stockanalysis.com/stocks/hrb/) (H&R Block competitive data)
- [Intuit IR — investors.intuit.com](https://investors.intuit.com) (FedNow certification Apr 9; Investor Day Sep 17, 2026; Q3 FY26 earnings May 21, 2026)
- [SEC EDGAR — CIK 0000896878](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000896878&type=10-K) (10-K reference; direct access rate-limited — EDGAR blocked during session)

### What Changed
- **Schema**: Upgraded v2.5 → v2.9; full rewrite to 13-section structure
- **Section 1** (Annual Financial Metrics): Retained and expanded with quarterly trajectory table; FCF and buyback data added from cash flow statement; non-GAAP EPS estimates tagged [Estimate] per Rule #6
- **Section 2** (Revenue Mix & Geographic Split): New merged section from prior §3+§4; segment growth rates from Q2 FY26 transcript integrated; Mailchimp underperformance candidly noted
- **Section 3** (Competitive Moat & Landscape): **New mandatory §3 per v2.9** — added Competitive Landscape subsection with named peers (H&R Block, TaxAct/Cash App Taxes, IRS Direct File, FreeTaxUSA for tax; NetSuite, Xero, FreshBooks for SMB accounting); market share data sourced from 6sense and stockanalysis; how-INTU-differs analysis for both segments
- **Section 4** (Management & Leadership): Added Pattern C determination for shareholder letters (Intuit does not publish annual letters); synthesized management commentary from Q2 FY26 primary transcript; key Goodarzi quotes on AI+HI framing, data wall, Direct File, Mailchimp candor
- **Section 5** (Strategic Growth Initiatives): Updated with FedNow certification, IES 50% QoQ new contract growth, 5.1M service center touchpoints
- **Section 6** (Key Risks): Rebuilt with Rule #25 materiality filter; risk table now focuses on differentiated/unpriced/thesis-break risks; FTC case resolution noted as ✅ de-risked; 5-year evolution as synthesis paragraph (Rule #21)
- **Section 7** (Industry-Specific Macro): Expanded TAM sections; IRS Direct File scope limitation analysis added
- **Section 8** (Valuation): Updated peer table; fair value range articulated as $480–$560 on 12-month NTM basis; H&R Block added as contrast
- **Section 9** (Catalyst & Sentiment Tracker — *new numbering*): Refreshed with May 21, 2026 Q3 FY26 earnings date confirmed; FedNow cert, FTC dismissal, Rothschild upgrade added; Investor Day Sep 17, 2026 added
- **Section 10** (BAIT): Unchanged thesis direction; updated with IES accountant-channel data as I-lens evidence
- **Section 11** (Bull/Bear/Base): Scenarios unchanged from v2.5 — $750/35%, $550/45%, $280/20% — still valid given current price and fundamentals
- **Section 12** (PW EV): Renumbered from §14; R/R calculation per Rule #26 added (4.7:1 Bull/Bear)
- **Section 13** (Recommendation — *renumbered from §15*): Refreshed with May 21 earnings as next review trigger; CEO sales halt added as alignment signal
- **Summary**: Refreshed per Rule #18; moat verdict updated; next catalyst date confirmed May 21, 2026
- **Header block**: Schema v2.5 → v2.9; Last Updated bumped to 2026-04-26

### Thesis Status
- **Overall**: **Unchanged** — Constructive/Initiate framing maintained; Q2 FY26 primary-source data continues to support wide-moat compounder thesis at trough multiple
- **BAIT delta**: None — still triple-overlap (B Strong + A Strong + I Moderate; T Weak); IES accountant-channel data slightly strengthens A lens
- **Price target delta**: None — Bull $750 / Base $550 / Bear $280 maintained (PW EV ~$566; 3-year horizon)
- **Catalyst & Sentiment delta**: Q3 FY26 earnings date confirmed May 21, 2026 (was "late May est."); Investor Day Sep 17, 2026 added; FTC case resolved; Rothschild upgrade confirmed

### Recommendation
- **For a non-holder**: **Initiate** — $395.95 entry; 4.7:1 R/R; May 21 Q3 print within 4 weeks is an accelerated thesis-test
- **For a current holder**: **Add** — $342–$420 remains the entry zone; $961M Q2 buyback + CEO sales halt signal management conviction

**Next review trigger**: Q3 FY26 earnings — May 21, 2026 (post-close)

---

## [2026-04-24] — v2.2 Initial Ingest (Workflow A)

**Trigger**: User added INTU to wiki on 2026-04-24 as part of a 25-ticker expansion batch (Group E).

**Sources reviewed**:
- Yahoo Finance live price (2026-04-24)
- Intuit Q2 FY26 press release (2026-02-26)
- Intuit Q2 FY26 earnings call transcript (Motley Fool, 2026-02-26)
- Intuit FY26 guidance reaffirmation coverage (Seeking Alpha, Feb 2026)
- MarketBeat, public.com, stockanalysis.com, MarketScreener (analyst consensus, April 2026)
- Trefis support-zone analyses (April 22-24 2026)
- Yahoo Finance / CNBC coverage of AI/Anthropic concerns (April 2026)
- Intuit 10-K FY2025 (SEC EDGAR)

### What Changed
- Initial compilation; no prior wiki content
- Live price verified $395.95 (Yahoo Finance, April 24, 2026)
- Captured –51% drawdown from $813 highs and AI-narrative pressure as central setup

### Thesis Status
- **Overall**: Initiated — Constructive (wide-moat compounder at value multiple)
- **BAIT signal**: Triple overlap (B Strong + A Strong + I Moderate); T Weak
- **PW EV**: $566 (3-yr) vs. $395.95 spot = +43% upside

### Recommendation
- **For a non-holder**: **Initiate** — Asymmetric entry at $395; PW EV +43%, median analyst target +49–75%
- **For a current holder**: **Add** — Concentrate incremental adds below $400

**Next review trigger**: Q3 FY26 earnings — late May 2026 (post-close)
