# Richer Wiser Happier (rwh)

Personal investment knowledge base — maintained by Claude Code following the
[Karpathy LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## What This Is

A structured, compounding wiki of investment analyses. Unlike RAG or chat history,
knowledge accumulates here permanently — every earnings update, every new article,
every thesis revision is integrated into the wiki and versioned with Git.

The wiki is **position-agnostic** — it analyzes companies, not portfolio holdings.
Recommendations split into "for a non-holder" vs. "for a current holder" framings.
Schema and operating rules live in [`CLAUDE.md`](CLAUDE.md).

## How It Works

1. **Add raw sources** → drop earnings transcripts, 10-Ks, or clipped articles into `raw/`
2. **Claude Code compiles** → reads `raw/`, updates `wiki/` with structured analysis
3. **Obsidian displays** → open this folder as a Vault to browse with graph view + backlinks
4. **Git tracks everything** → full diff history of every thesis change
5. **Weekly incremental** → run Workflow B ("weekly update") to scan every Active ticker for material events and refresh its page + `changelog.md` in place

## Tickers Covered

*Alphabetical. Maintained per CLAUDE.md Core Rule #13 — every Workflow A ingest, Workflow B material update, or ticker removal must update this table in the same commit.*

| Ticker | Status | Last Updated | Punchline |
|--------|--------|--------------|-----------|
| [ABNB](wiki/tickers/ABNB/ABNB.md) | Paused | 2026-05-10 | Q1 2026 rev $2.68B (+18%) beat guide ~2pts; GBV $29.2B (+19%); FCF $1.7B; FY26 guide raised to low-to-mid teens / ≥35% EBITDA margin. Letter quantified cross-sell (25% Experiences → stays; 55% hotel → home) — multi-vertical evidenced. v2.14 migration + verb upgrade: **Initiate / Hold**. PW EV $189 (5-yr); R/R ~5.5:1; May 20 Summer Release next read. |
| [ACLS](wiki/tickers/ACLS/ACLS.md) | Paused | 2026-05-10 | Q1 rev $199M beat (one-time settlement absorbed); EPS $0.72 beat; Q2 guide ≈$205M / ≈43% GM / $0.90 EPS *above consensus*; FY26 $839M reaffirmed. SiC H2 inflection commentary + memory growth; Veeco merger awaits China SAMR. v2.4→v2.14 migration; B. Riley PT $150→$180. PW EV $180 (5-yr); R/R ~2:1 spot / ~3:1 at entry. **Watch / Hold**; entry $95–115. |
| [ACN](wiki/tickers/ACN/ACN.md) | Active | 2026-10-06 | Bought back 3% of itself at ~$131 in the trough; at $195, ~3% organic growth and falling price pay 8.9%/yr vs the 13% hurdle. **Watch**; entry ≤$161. |
| [ADBE](wiki/tickers/ADBE/ADBE.md) | Active | 2026-10-21 | Pricing paused and creative tools given away; the buyback carries a 9.2%/yr return, below the 13% hurdle. **Watch**; entry ≤$216. |
| [AKAM](wiki/tickers/AKAM/AKAM.md) | Active | 2026-11-06 | 🟡 **Watch (entry ≤$64) / Hold**: $14B of AI-cloud contracts earn about 13% at best pricing, but the probability-weighted case returns 7.2%/yr vs 13%. |
| [AMCR](wiki/tickers/AMCR/AMCR.md) | Active | 2026-05-10 | v2.14 ingest — global packaging duopoly post-$8.4B Berry merger at $39.93 / 9.4× FY26E P/E with **6.51% div yield** (51+ yrs unbroken); short int 7.85% / 9.0 days-to-cover at 1-yr high. Double BAIT (B+A); $650M synergy bet (FY28 run-rate); PW EV $57 (+43% / ~$70 incl. div); R/R ~6:1 (Bull $85 / Bear $28). **Initiate <$44 / Hold**; Q4 FY26 ~Aug. |
| [AMZN](wiki/tickers/AMZN/AMZN.md) | Active | 2026-08-19 | Q2 FY26 (Jul 30) was the best operating quarter in this page's history — revenue **$200.6B (+20%)**, op income **+43%**, **AWS +37%** (fastest in 18 quarters) with op income +64% at a 39.4% margin and a **$496B contracted backlog**, advertising +26%. But reported net income of **$62.6B included a ~$50.5B non-cash Anthropic mark** — ~2× the quarter's entire operating profit — so the stock screens at 21× trailing and is **~34× on operating earnings**; consensus FY27E EPS ($10.40) sits *below* FY26E ($12.46) as the marks roll off. **FCF turned negative (–$7.6B TTM)** with 2026 capex raised $200B → **$220B** partly on memory-price inflation, and Amazon completed a **$50B OpenAI investment** against OpenAI's $100B/8-yr AWS commitment — real demand, but not independent of Amazon's balance sheet. Crossed **$3T on Aug 3**, since –8%. Migrated to the v3.0 13-section schema; §11 to a 5-yr terminal; PW EV $322→**$370**; R/R 1.4:1→**2.7:1**. **Watch / Hold**; entry $230–277; Q3 Oct 29. |
| [BKNG](wiki/tickers/BKNG/BKNG.md) | Active | 2026-11-29 | Watch/Hold. AI-agent toll fear has the stock at $150, but PW EV $238 returns only 10.7%/yr against the 13% hurdle; entry ≤$136. |
| [BRK.B](wiki/tickers/BRK.B/BRK.B.md) | Active | 2026-05-10 | Q1 2026 operating earnings $11.35B (+18% YoY, slight consensus miss); cash $397B record (+$24B QoQ despite $9.7B OxyChem close Jan 2). Q1 buyback only **$235M** (signal, not deployment); GEICO segment was the miss. First annual meeting under Abel May 3 — framed cash as "flexibility in uncertain markets," no deployment target. v2.5→v2.14 migration; PW EV $549 (5-yr); R/R ~2.7:1. **Initiate / Hold** (softened from Hold-Add on GEICO + cash). |
| [CELH](wiki/tickers/CELH/CELH.md) | Active | 2026-05-10 | Q1 rev $782.6M (+138%) in-line, adj EPS $0.41 beat (+37%); Alani Nu **+60% pro forma YoY** with ~$50M synergies achieved (June shelf reset). But CELSIUS brand only +6% (SKU rationalization); GM 48.3% vs. 52.3% prior; no Q2 quant guide; stock –5.6% post-print to $32.29. Cannibalization Q&A deflected. v2.4→v2.14 migration. PW EV $52; R/R ~3.7:1. **Watch / Initiate small / Hold**. |
| [CHWY](wiki/tickers/CHWY/CHWY.md) | Active | 2026-09-25 | Autoship-driven pet e-commerce at 8× EBITDA; 13.7%/yr just clears the 13% hurdle if margins keep expanding. **Initiate**; entry ≤$18.83. |
| [CMG](wiki/tickers/CMG/CMG.md) | Active | 2026-10-31 | Q3 traffic held (+0.8%) but restaurant margin missed (23.3%, Q4 guided <22%); after a 16% rebound PW return is 5.6%/yr vs 13%. **Watch / Hold**; entry ≤$23. |
| [CPNG](wiki/tickers/CPNG/CPNG.md) | Active | 2026-11-04 | 🟡 **Watch (entry ≤$10.42) / Hold** — Q3 hit guidance and customers are back, but cash and the KFTC moved the wrong way; PW EV $19.20 pays 4.7%/yr, under the 13% hurdle. |
| [DASH](wiki/tickers/DASH/DASH.md) | Active | 2026-11-12 | Instacart's $17B buys DashMart the volume it needs; Q3 orders +28%, Adj EBITDA $1.06B. PW EV $241 returns 6.2%/yr against the 13% hurdle: **Watch** (entry ≤$131) / Hold. |
| [DELL](wiki/tickers/DELL/DELL.md) | Active | 2026-08-02 | Q1 FY27 blowout — revenue $43.8B (+88%), AI server $16.1B (+757%), backlog $51.3B, FY27 guide raised to $167B / $17.90 EPS / $60B AI server. Stock +89% to $405; consensus reversed $185→$503. PW EV $229→**$366** (5-yr); R/R ≈0.8:1 at spot — fundamentals strengthened but price has captured the upside. **Watch / Hold**. |
| [DIS](wiki/tickers/DIS/DIS.md) | Active | 2026-07-01 | **v3.0 Initial Ingest** — at $98.84 (~21st %ile, –21% from 52-wk high) on sector-wide media stigma, an ESPN sports-rights cost step-up, and an escalating FCC/ABC broadcast-license dispute, even as streaming turns into a real profit engine (Disney+/Hulu op income +88% YoY) and Experiences prints a record almost every quarter. Clean CEO handoff to Josh D'Amaro (Mar 18, 2026); buyback raised to $8B, dividend to $1.50/yr; net debt/EBITDA at a post-Fox low 1.9×. Double-Triple BAIT (A-Strong); PW EV $146 (5-yr); R/R ~4.7:1. **Initiate / Hold-Add**; spot already inside the ≤$115 entry zone; Q3 FY26 ~Aug 12. |
| [DKS](wiki/tickers/DKS/DKS.md) | Active | 2026-11-28 | Q3 proved the core and the buyback ($903M at $134), but at $164 the PW case returns 9.8%/yr vs the 13% hurdle. **Watch**; entry ≤$142. |
| [EBAY](wiki/tickers/EBAY/EBAY.md) | Active | 2026-09-07 | Q2 beat and guide raised; Focus Categories crossed **40% of GMV** (+26%). Stock round-tripped a rejected **$125** GameStop bid to flat. **Initiate / Add**; PW EV $138. |
| [FDX](wiki/tickers/FDX/FDX.md) | Active | 2026-06-24 | **v3.0 Initial Ingest** — post-spin parcel pure-play (FedEx Freight spun off June 1, 2026 as FDXF; FY-end moving May→Dec) at ~$297 (−6% on the June 23 Q4 print). Record FY2026 ($94.7B / $20.24 adj EPS, +11%) printed *through* a ~$1B de-minimis/trade headwind; stock fell on the optical FY2027 continuing-ops guide ($16.90–$18.10 = Freight deconsolidation + ~$350M stranded costs + pilot-contract cost, not organic). Thesis = DRIVE ($4B, done) + Network 2.0 ($2B by FY27) lifting chronically sub-WACC returns (ROIC ~6.7%) to the FY2029 ~8%-margin target. Narrow moat, eroding (Amazon now #1 US carrier by volume); Double BAIT (A+B-Mod); Outsider grade Reinvestor (reforming). PW EV $372 (+25% 5-yr); R/R ~3:1. **Initiate (scaled $280–300) / Hold-Add on weakness**; the post-print dip sits at the 20%-MoS line; next read ~Sept 2026. |
| [FICO](wiki/tickers/FICO/FICO.md) | Active | 2026-10-27 | Mortgage-score toll frozen at $10 against a $1 rival; even the Base misses the hurdle. PW return 7.8%/yr vs 13%. **Watch / Hold**; entry ≤$561. |
| [FIG](wiki/tickers/FIG/FIG.md) | Active | 2026-05-10 | **Anthropic Claude Design launch (Apr 17)** — prompt-to-prototype, direct Claude Code handoff — upgraded AI-disruption risk from generic to named direct competitor; FIG –16% April vs. S&P +10.4%; Mike Krieger resigned FIG board 3 days prior. Short int 20.67% (+27.5% MoM). Director Reed bought $36.5M @ $24–26 (bullish offset). Q1 print May 14. v2.4→v2.14 migration. PW EV ~$28 (5-yr); R/R ~5:1. **Initiate (small, contrarian) / Hold**. |
| [HD](wiki/tickers/HD/HD.md) | Active | 2026-05-31 | Q1 FY2026 binary resolved positively — adj EPS $3.43 beat, comps +0.6%, FY26 guidance reaffirmed, stock +7.5% to ~$320. GMS closed Sep 4 2025; Mingledorff's HVAC closed May 11 2026; SRS cross-sell ~$400M/yr. At $320 / ≈21× FY26E P/E (top of $280–$320 entry zone); PW EV $377 (+18%); R/R ~2.0:1. **🟡 Initiate/Watch** (prefer $290–305 pullback for better MoS) **/ 🟡 Hold, add on weakness**; Q2 FY26 ~Aug 2026. |
| [HOOD](wiki/tickers/HOOD/HOOD.md) | Active | 2026-11-27 | Halved since December, but 33× adjusted EPS still prices most of the Bull: PW return 5.0% misses 13%. **Watch / Hold**; entry ≤$46. |
| [INTU](wiki/tickers/INTU/INTU.md) | Active | 2026-08-26 | Q4 FY26 (Aug 25) **beat** — revenue **$4.354B (+14%)**, non-GAAP EPS **$4.03 (+47%)** — closing FY2026 at **+14% revenue / +20% EPS** with **$8.838B of operating cash flow**. The stock fell anyway because the **FY2027 guide reset the franchise**: revenue **+9–10%** (below the 11–12% pre-guide and ≈$23.72B consensus), **TurboTax +2–3% *because Intuit is deliberately cutting entry-level DIY prices*** — Goodarzi: *"price is now the number one reason customers leave TurboTax"* — **Mailchimp carved out as its own segment at −1% to 0%**, and the long-term **GBS growth algorithm cut from 15–20% to 10–15%**. The number that actually moved the thesis: **customer growth stalled in *both* franchises** — QuickBooks online paying customers **8.9M, +3%**, TurboTax units **−2%** — taking **JPMorgan ($605→$331) and BofA ($400→$360) to Neutral** the same morning, alongside Goldman (Sell), Piper Sandler (UW $250) and Truist (Hold). Intuit also moved **share-based comp inside non-GAAP** (−$5.81/sh), so the honest multiple is **≈14.9× FY27E**, not ≈12× — though like-for-like the EPS guide is still **≈+18–19%** *[Derived]*, above the "mid-teens" commitment. 💰 Offsetting: **$5.5B of FY26 buybacks (+96%, $2.1B in Q4)** and a **15% dividend raise** hold the **Outsider** grade, and **IES annualized revenue passed $145M (4× YoY)** with TurboTax now distributed **through "leading LLM experiences"**. BAIT Triple→**Double (B+I)**; §11 migrated to a 5-yr terminal; PW EV $521→**$529** but expected return **+88%→+55%** and R/R **8:1→≈6.5:1** — the stock had rallied ≈25% into the print. Under-modelled offset: the August AI lineup adds **consumption-based pricing** (per-seat → per-outcome) and **high-end price increases** — a pricing *barbell*, not a one-way cut. **Initiate (scaled) / Hold-Add on weakness**; entry $280–400; 📅 **Investor Day Sep 17**. |
| [KGS](wiki/tickers/KGS/KGS.md) | Active | 2026-11-14 | Record Q3 and 3.1× leverage, but power is unproven on new-build terms and Texas policy is a risk. PW return 11.9%/yr misses the 13% hurdle. **Watch / Hold**; entry ≤$43. |
| [LLY](wiki/tickers/LLY/LLY.md) | Active | 2026-05-01 | Q1 2026 print confirmed franchise build-out — revenue +56% to $19.8B, **Mounjaro $8.66B (+125%)**, EPS $8.55 (+25% beat); FY26 guide raised to $82–85B / $35.50–$37.00 EPS. Triple BAIT (A+I-Strong); PW EV $1,264 (+30% 18mo); +10% post-print to ~$974. **Initiate / Hold-Add**; entry $830–900. |
| [LNTH](wiki/tickers/LNTH/LNTH.md) | Paused | 2026-05-10 | Q1 rev $377M (+1.2%) beat / adj EPS $1.46 beat ($59M SPECT gain inflated GAAP); PYLARIFY $241M (–6.5% net price, doses +5.8%); FY26 reaffirmed. **Strategic pivot announced: narrowing to pure radiodiagnostics — evaluating "value-maximizing alternatives" for radiotherapeutic pipeline ex-PNT2003**. CEO search continues. v2.9→v2.14; LNTH-2501 PDUFA Jun 29 / MK-6240 Aug 13. PW EV $96; R/R 1.5:1 spot / 3.6:1 at entry. **Watch / Hold**; entry $65–78. |
| [LOW](wiki/tickers/LOW/LOW.md) | Active | 2026-05-31 | #2 US home improvement at $214 near 52-wk low — ~17× FY26E P/E (6× discount to HD); housing lock-in + FBM ($8.8B, 13.4× EBITDA at construction peak) integration risk priced in; Dividend King (63 consec. raises); Pro 30% → FBM unlocks $250B construction TAM. PW EV $322 (+50%); R/R ~4.9:1. **Initiate / Hold-Add**; entry ≤$260; Q2 FY26 ~Aug. |
| [LULU](wiki/tickers/LULU/LULU.md) | Active | 2026-09-04 | Both regions now shrinking; the real FY guide cut was −21%, not −13%, once the tariff refund inside it is stripped. **Watch**; entry ≤$96. |
| [MP](wiki/tickers/MP/MP.md) | Paused | 2026-05-10 | Q1 huge beat — rev $90.6M (+49%, beat $75M by 21%); adj EPS $0.03 vs. –$0.01; consolidated rev+PPA $132.9M; adj EBITDA $36.6M (2nd consecutive positive). NdPr 917 MT Q1 record (+63% YoY, annualizes to 3,668 MT vs. 2,599 FY25). Magnetics +306% YoY. **10X campus groundbreaking confirmed Q1 with full DoW support**; HREE separation commissioning Q2; cash $1.74B. Wedbush PT $90→$100. v2.9→v2.14. PW EV $86 (5-yr); R/R 2.5:1. **Initiate dips $55–68 / Hold**. |
| [MSFT](wiki/tickers/MSFT/MSFT.md) | Active | 2026-05-01 | Q3 FY26 print confirmed Azure +40% / EPS $4.27 (+23%) but FY26 capex guide ~$190B (vs. ~$80–90B Street) drove –5–6% post-print sell-off to ~$414; Q3 thesis-break trigger DE-RISKED ✅. Quadruple BAIT preserved; PW EV $499 (+20% 3yr); R/R 1.7:1. **Initiate / 🟢 Hold-Add below $420**. |
| [NFLX](wiki/tickers/NFLX/NFLX.md) | Active | 2026-07-13 | Wide-moat global streaming at $73.37 (–43% post-split, below its own 2028 bear case); confirmed US engagement decline (Nielsen 8.8%→7.8%) alongside the closed $82.7B WBD bid ($2.8B break fee collected); FY26 op-margin guide 31.5% intact; Triple BAIT; PW EV $105 (+43%, 3yr); R/R ~5.7:1. **Initiate (small, scaled)**; entry $65–75; size through the Jul 16 earnings print. |
| [NKE](wiki/tickers/NKE/NKE.md) | Active | 2026-08-19 | At a **12-year low ($40.96)**, the FY2026 10-K (Jul 15), a China distributor overhaul (Jul 23) and Chinese peers' own H1 prints together **re-diagnose the China problem as Nike-specific execution, not structural *guochao* substitution**: Nike –13% c-c while **Adidas grew +16% c-c in Greater China**, and the domestic champions supposedly taking the share stalled (Anta core brand low-single-digit with its CEO resigning; Li-Ning +3.3% with margin *down* on heavier promotions; Xtep core negative). China: $5.85B, EBIT –20%, **digital –29% vs. stores –4%** — a broken online marketplace, not consumers walking away, which is what severing thousands of China online distributors (effective Jan 1, 2027) targets. Offsets: NIKE Brand wholesale **+6% to $27.5B**, Wembanyama locked long-term with a signature line. Costs: the reset guarantees a deeper FY2027 trough; J.P. Morgan capitulated to **Sell**; new CFO Denton also becomes interim Controller Sept 4. §11 migrated to a 5-yr terminal; PW EV $60.50→**$63**; R/R **4.9:1**. **Initiate (small, scaled) / Hold-Add**; entry $38–48; Q1 FY27 Sep 29, then the Nov 16–17 Investor Day. |
| [NVDA](wiki/tickers/NVDA/NVDA.md) | Active | 2026-11-17 | Q3 beat, FY2028 raised to ~75%, but share falls as custom chips scale; PW EV $300 returns 13.6%/yr at $162.98: **Initiate** (≤$167) / Add, probability-fragile. |
| [NXPI](wiki/tickers/NXPI/NXPI.md) | Active | 2026-10-25 | Content or cycle: the recovery is half each, and $235 already pays for it. PW return 6.2%/yr misses the 13% hurdle. **Watch / Hold**; entry ≤$171. |
| [ONON](wiki/tickers/ONON/ONON.md) | Active | 2026-08-27 | Q2 2026 (Aug 11): On **deliberately cut US wholesale sell-in rather than discount** into a promotional marketplace — wholesale +12.7% c-c (halved from +25.1%), revenue CHF 850.3M missed, and the **revenue guide was cut to low-20s c-c while the gross-margin guide was *raised* to ≥65%**. GM printed a record **65.4%**; DTC +34.3% c-c to a record **45.7%** of sales; APAC +54.7%. Market took it as demand destruction (**–22%**, since drifting to a new low of **$28.55**); the margin direction says otherwise — and an appearance sweep recovered the disclosure that **SS27 Cloudsurfer 3 orders DOUBLED from the top-100 run-specialty partners** after On's June Paris summit, the one piece of evidence sourced from the channel rather than management. **Inventory +31% YoY vs. +13.5% reported sales** remains the number that contradicts the discipline read. Coppetti and Bernhard bought **$4.0M at $30.67** three days later (≈$10.6M across two clusters); Outsider grade → **Outsider-leaning**. BAIT **Triple**; PW EV **$55.50** held; R/R **13.6:1** (⚠️ improvement is entirely spot-driven — spot is now only 14% above the Bear anchor). **Initiate / Add**; entry $28–42; **October Cloudsurfer 3 scaling** is the new first read, Q3 ~Nov the resolution point. |
| [PG](wiki/tickers/PG/PG.md) | Active | 2026-09-02 | Recovery stalled — FY26 organic growth was all price, Q4 volume 0%, FY27 core EPS guided ~1.5% against an 8% cost drag. **Watch / Hold**; entry ≤$132. |
| [PEP](wiki/tickers/PEP/PEP.md) | Active | 2026-10-14 | Both Oct 8 kill criteria failed: guide cut to +1–2% core cc EPS, NA snacks revenue down despite share gains. PW return 11.3% misses 13%. **Watch**; entry ≤$117. |
| [RH](wiki/tickers/RH/RH.md) | Active | 2026-11-29 | Watch/Hold: PW EV $196 returns 12.0%/yr at $111.10 against the 13% hurdle; Q2 beat was a $55M tariff refund and $2.4B of loans fall due Oct 2028; entry ≤$106. |
| [RIVN](wiki/tickers/RIVN/RIVN.md) | Active | 2026-10-31 | Record Q3, R2 the best seller, guide raised; but ~6%/yr dilution and a $1.1B quarterly burn mean $12.16 needs the Bull. PW return −3.4%. **Watch / Trim**; entry ≤$5.57. |
| [RKT](wiki/tickers/RKT/RKT.md) | Active | 2026-05-10 | **Most profitable quarter in 4 years** — Q1 adj rev $2.82B / adj EBITDA $738M (26% margin, +25% QoQ) / EPS $0.15 beat / GAAP NI $297M; GOS ex-correspondent 322bps. Mr. Cooper $400M synergy target pulled **1 year forward to end-2026**; **Redfin attach 45% with "line of sight to 50%"**; $300B origination capacity hit 2 yrs ahead. Stock +10.88% to $15.69. v2.9→v2.14. PW EV $25.80 (5-yr); R/R 3.6:1. **Add / Hold-Add** (verb upgrade Speculative→Add). |
| [SBUX](wiki/tickers/SBUX/SBUX.md) | Active | 2026-10-31 | Q4 cleared every bar and FY27 EPS is guided $3.15–3.25, but at 32× the price still needs near-Bull margins. PW return 4.4% vs 13%. **Watch / Hold**; entry ≤$69. |
| [SCHW](wiki/tickers/SCHW/SCHW.md) | Active | 2026-10-26 | Record Q3 but the NIM exit guide fell; after the 22% pullback the PW case returns 13.2%/yr, a thin pass. **Initiate** (fragile); entry ≤$91. |
| [SHOP](wiki/tickers/SHOP/SHOP.md) | Active | 2026-11-05 | 🟡 **Watch (entry ≤$113) / Hold** — Q3 grew 32% and every new agent checks out on Shop Pay, but ≈80× owner earnings pays 6.4%/yr vs 13%. |
| [SKYD](wiki/tickers/SKYD/SKYD.md) | Active | 2026-11-18 | Bought Warner Bros. Discovery with $87B of debt; synergies roughly cover the new $6B interest bill. PW return 6.5%/yr vs 13%. **Watch / Hold**; entry ≤$5.04. |
| [SN](wiki/tickers/SN/SN.md) | Active | 2026-05-10 | Q1 (May 6) beat-and-raise — net sales $1.41B (+15.6%), intl +31.6% accelerating; adj EBITDA $235M (+17.5%), 16.7% margin; adj EPS $1.09 (+25%) beat $1.01. **FY26 guide raised**: +11.5–12.5% rev / $1.29–1.30B EBITDA / $6.00–6.10 EPS. SEA tariff 20%→10%. GM –100 bps (1H tariff/resin drag — 2H recovery is central watch). Slow buyback pace ($18.5M). v2.9→v2.14. PW EV $150 (5-yr); R/R 2.7:1. **Initiate / Hold-Add on weakness**; entry $95–110. |
| [SNOW](wiki/tickers/SNOW/SNOW.md) | Active | 2026-10-24 | AI didn't eat the warehouse, it fed it — growth went 29%→37%. But owner earnings are still negative and PW return is −5.8%/yr. **Watch / Trim**; entry ≤$131. |
| [SPCX](wiki/tickers/SPCX/SPCX.md) | Active | 2026-10-21 | Compute turned profitable and Q1 2027 is guided to $33–37B, but $148 already pays for my Base; PW return 8.3%/yr. **Watch / Hold**; entry ≤$120. |
| [SPOT](wiki/tickers/SPOT/SPOT.md) | Active | 2026-05-22 | **May 21 Investor Day** (2030 targets: 35–40% GM, >20% op margin, 1B MAU) + **landmark UMG AI-covers licensing deal** de-risked the label/AI overhang; stock +17% to ~$490. Thesis strengthened but the $400–450 deep-value entry closed. v2.9→v2.14 (5-yr terminal); PW EV ~$680 (+39%); R/R ~5:1. **Watch / Hold**. |
| [TREX](wiki/tickers/TREX/TREX.md) | Active | 2026-05-10 | Q1 (May 7) beat — rev $343M (slight miss), EPS $0.59 beat (+$0.08), GM 40.5% (+100bps vs. plan); adj EBITDA $103M (+2%). FY26 reaffirmed ($1.185–1.230B / $315–340M EBITDA). Capex cut to $100–120M (from $224M). **Channel inventory 30–40 days vs. 90–120 historical = thesis-break trigger DE-RISKED ✅**. Arkansas plant 2027. Stock +6.2%; short int 6.5% (bears adding). v2.9→v2.14. PW EV $58 (5-yr); R/R ~3.7:1. **Initiate / Hold (add <$37)**. |
| [TSLA](wiki/tickers/TSLA/TSLA.md) | Active | 2026-10-22 | Q3 beat on cash (FCF +$1.5B, capex cut to ≈$20B) but robotaxi economics still undisclosed; $386 needs more than my Bull. PW EV $295. **Watch / Trim**; entry ≤$160. |
| [UBER](wiki/tickers/UBER/UBER.md) | Active | 2026-09-07 | Bookings +22% on flat invested capital at a 6.3% FCF yield; Delivery Hero and a buyback cut 83% are the test. PW EV $178, 18.6%/yr clears the hurdle. **Initiate/Add**. |
| [UNH](wiki/tickers/UNH/UNH.md) | Active | 2026-11-19 | CRUSH sell-off (−15%) is two-thirds fear, but the price only reached fair: PW return 8.8% misses 13%. **Watch / Hold**; entry ≤$288. |
| [WING](wiki/tickers/WING/WING.md) | Active | 2026-05-01 | Post-Q1 5-firm analyst cluster confirms thesis-weakening (Goldman Buy→Neutral $190; Mizuho/BMO/Wells Fargo PT cuts); consensus center-of-gravity reset to $190–$200, aligning with already-cut §11 Base. EBITDA/EPS resilience preserved but cyclical-vs-structural debate intact. **Watch / Reduce on bounce >$180**; next read = Q2 print late July. |
| [ZG](wiki/tickers/ZG/ZG.md) | Active | 2026-05-10 | Q1 (May 6) rev $708M (+18%) beat / adj EBITDA $182M (26% margin) beat / GAAP NI $46M; Showcase 4.3% penetration (from 1.7%); mortgage origination +96% to $1.5B. **$626M record Q1 buyback** (13.5M shares). Q2 guide $750–765M / $150–165M EBITDA incl. $20M FTC trial costs. **FTC motion-to-dismiss DENIED May 7** — risk escalated. Zillow+Realtor.com Preview syndication May 5 (75% portal reach). v2.9→v2.14. PW EV $75 (5-yr); R/R ~4:1. **Initiate <$50 / Hold (selective add $38–45)**. |

*55 tickers (51 Active / 4 Paused).*

## Frameworks Used

- **BAIT** (Mauboussin) — Behavioral / Analytical / Informational / Technical
- **Moneyball** — Probability-weighted scenario scoring (5-year terminal Bull/Base/Bear)
- **Outsiders** (Thorndike) — §4 capital-allocation grade (countercyclical buyback discipline)
- **13-Section thesis** — Full bottoms-up equity analysis framework
- **Asset Type Rules** — Valuation primary varies by business model (capital-light platform, three-sided marketplace, financial / brokerage, pharma / biotech, managed care, mortgage / housing, consumer staples, semiconductor capital equipment, real-estate marketplace, EV / auto, hyperscaler, etc.)

See `wiki/frameworks/` for full detail and `CLAUDE.md` for the schema.

## Quick Start (Claude Code)

Open this folder in Claude Code and say:
> "Read CLAUDE.md, then ingest [TICKER] under Workflow A."

Or for a specific update:
> "Refresh [TICKER] with the latest earnings transcript I dropped in raw/[TICKER]/transcripts/."

## Updates

Updates are run on demand via **Workflow B** ("weekly update" or
"update [TICKER]"): scan every Active ticker for material events, refresh its
page + `changelog.md` in place, commit, push. Paused tickers are skipped.

There is no separate weekly-summary document: each ticker's `changelog.md` is
the per-ticker event log, and `git log` is the cross-ticker record.

## Repo Map

```
rwh/
├── CLAUDE.md                     ← Schema and operating rules. Read first.
├── README.md                     ← This file. Top-level orientation + ticker table.
├── raw/                          ← Immutable source material (filings, transcripts, clippings)
└── wiki/                         ← LLM-owned. The ticker page is the deliverable.
    ├── index.md                  ← Master ticker catalog
    ├── watchlist.md              ← Cross-ticker attractiveness ranking
    ├── tickers/[TICKER]/         ← One folder per ticker ([TICKER].md + changelog.md)
    └── frameworks/               ← BAIT, Moneyball, Asset Types, Outsiders
```

---
