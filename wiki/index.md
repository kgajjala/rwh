# kg-invest-wiki — Index

Master catalog of all wiki pages. Updated by the LLM agent on every ingest or
substantial wiki change. Each entry: link, one-line summary, last updated, status.

**Schema**: v7.0 (current) — one Markdown `[TICKER].md` per ticker: decision front matter plus a long-form deep dive, built from
`report/` sources by the kg-investment-analysis skill (CLAUDE.md §4), position-agnostic; v3–v6 pages migrate on their next material event.
Active / Paused status governs weekly-update coverage (R14). 4 tickers Paused (ABNB, ACLS, LNTH, MP —
user-directed, Workflow C). Per-page schema-version history lives in git.

---

## Tickers

*Alphabetical. 57 tickers covered (53 Active / 4 Paused).*

| Ticker | Status | Company | Moat | Conviction | Last Updated | Summary |
|--------|--------|---------|------|-----------|--------------|---------|
| [ABNB](tickers/ABNB/ABNB.md) | Paused | Airbnb | Wide | Moderate | 2026-05-10 | **v2.4→v2.14** + Q1 2026 — rev +18% beat, GBV +19%, FCF $1.7B, FY26 raised; cross-sell quantified; verb upgrade Watch→**Initiate**; PW EV $189 (5-yr); R/R 5.5:1 |
| [ACLS](tickers/ACLS/ACLS.md) | Paused | Axcelis Technologies | Narrow | Low-Moderate | 2026-05-10 | **v2.4→v2.14** + Q1 beat ($199M / $0.72 EPS) + Q2 guide above; FY26 reaffirmed; B. Riley PT $150→$180; PW EV $180 (5-yr); R/R ~2:1; **Watch / Hold**; entry $95–115 |
| [ACN](tickers/ACN/ACN.md) | Active | Accenture plc | Wide, narrowing on price | Moderate | 2026-10-06 | 🟡 **Watch (entry ≤$161) / Hold** — the trough buyback at ~$131 was right; at $195, ~3% organic growth, falling price and $8B of M&A pay 8.9%/yr. **PW EV $254: +30% up / −24% down.** |
| [ADBE](tickers/ADBE/ADBE.md) | Active | Adobe | Wide, narrowing | Moderate | 2026-10-21 | 🟡 **Watch (entry ≤$216) / Hold**. A free funnel and paused pricing defend the creative seat; organic ARR is slowing toward 8% and the buyback does half the compounding. **PW EV $398: +56% up / −30% down.** |
| [AKAM](tickers/AKAM/AKAM.md) | Active | Akamai | Narrow, mixed | Moderate | 2026-11-06 | 🟡 **Watch (entry ≤$64) / Hold**. $14B of seven-year AI-cloud contracts at a ~13% return, funded by $7.6B of converts and a falling cash pile. **PW EV $119: +41% up / −50% down.** |
| [AMCR](tickers/AMCR/AMCR.md) | Active | Amcor plc | Narrow-and-widening (post-Berry duopoly) | Moderate | 2026-05-10 | **v2.14 ingest** — global packaging at $39.93 / 9.4× FY26E P/E + 6.51% div (51+ yr unbroken); Berry $650M synergy bet; Double BAIT (B+A); PW EV $57 (+43%); R/R ~6:1; Initiate <$44 / Hold |
| [AMZN](tickers/AMZN/AMZN.md) | Active | Amazon | Wide | Moderate | 2026-08-19 | Q2 FY26 — revenue **$200.6B (+20%)**, op income +43%, **AWS +37%** (fastest in 18 qtrs) w/ op income +64%, 39.4% margin, **$496B backlog**, ads +26%; ⚠️ reported net income $62.6B **includes a ~$50.5B Anthropic mark** → 21.3× reported vs **~34× clean**; **FCF –$7.6B TTM**, capex $200B→**$220B**; **$50B OpenAI investment** completed vs. $100B/8-yr AWS commitment (circularity); crossed **$3T Aug 3**, now –8%; migrated to **v3.0 13-section schema**; §11 3-yr→**5-yr**; PW EV $322→**$370**; R/R 1.4:1→**2.7:1**; **Watch / Hold**; entry $230–277 |
| [BKNG](tickers/BKNG/BKNG.md) | Active | Booking Holdings | Wide | High | 2026-11-29 | 🟡 **Watch (≤$136) / Hold** — Operations intact (Q3 room nights +6.7%) but Q4 guide soft, SEO falling, $9.9B debt-funded buyback at $177. **PW EV $238: +58% up / −30% down.** |
| [BRK.B](tickers/BRK.B/BRK.B.md) | Active | Berkshire Hathaway | Wide | Moderate | 2026-05-10 | **v2.5→v2.14** + Q1 op earnings $11.35B (+18%, slight miss); cash $397B record; Q1 buyback only $235M; OxyChem closed Jan; first Abel annual mtg May 3 (no deployment target); PW EV $549 (5-yr); R/R 2.7:1; **Initiate / Hold** (softened from Hold-Add) |
| [CELH](tickers/CELH/CELH.md) | Active | Celsius Holdings | Narrow | Moderate | 2026-05-10 | **v2.4→v2.14** + Q1 (May 7) rev $782.6M (+138%, in-line) / EPS $0.41 beat; Alani Nu +60% pro forma; CELSIUS brand +6% (SKU rationalization); GM compressed 48.3% vs. 52.3%; no Q2 quant guide; PW EV $52; R/R 3.7:1; **Watch / Initiate small / Hold** |
| [CHWY](tickers/CHWY/CHWY.md) | Active | Chewy | Narrow, stable | Moderate | 2026-09-25 | 🟢 **Initiate (entry ≤$18.83) / Add** — subscription pet staples at 8× EBITDA; the return rests on margin rising to ~9%, not re-rating, with a sponsor overhang. **PW EV $34.70: +90% up / −23% down.** |
| [CMG](tickers/CMG/CMG.md) | Active | Chipotle Mexican Grill | Narrow, narrowing | Moderate | 2026-10-31 | 🟡 **Watch (entry ≤$23) / Hold** — Q3 traffic held but the restaurant margin missed and Q4 is guided under 22%; the 16% rebound leaves the price above value. **PW EV $42: +31% up / −42% down.** |
| [CPNG](tickers/CPNG/CPNG.md) | Active | Coupang | Wide | Low-Moderate | 2026-11-04 | 🟡 **Watch (entry ≤$10.42) / Hold** — customers are back and Q3 hit guidance, but free cash flow is negative and the KFTC may split WOW from Eats. **PW EV $19.20: +26% up / −51% down.** |
| [DASH](tickers/DASH/DASH.md) | Active | DoorDash | Narrow | Low-Moderate | 2026-11-12 | 🟡 **Watch / Hold.** Q3 orders +28%; the $17B Instacart bid buys volume for DashMart warehouses whose cost is undisclosed. Stock −24% since August. PW EV $241: +35% up / −64% down |
| [DELL](tickers/DELL/DELL.md) | Active | Dell Technologies | Narrow | Low-Moderate | 2026-08-02 | Q1 FY27 blowout — rev $43.8B (+88%), AI server $16.1B (+757%), backlog $51.3B, FY27 guide raised to $167B/$17.90 EPS/$60B AI server; stock $405 (+89%); PW EV $229→$366 (5-yr); R/R ≈0.8:1; BAIT Double (A+I); **Watch / Hold** |
| [DIS](tickers/DIS/DIS.md) | Active | The Walt Disney Company | Wide (bifurcated) | Moderate-High | 2026-07-01 | **v3.0 Initial Ingest** — at $98.84 (~21st %ile, –21% from 52-wk high) on sector-wide media stigma, ESPN sports-rights cost step-up (Q3 FY26 guided –14% YoY), and an escalating FCC/ABC broadcast-license dispute; Disney+/Hulu op income +88% YoY, Experiences records almost every quarter ($10.0B FY25); clean CEO handoff to Josh D'Amaro (Mar 18, 2026), Iger stays as senior advisor; buyback raised to $8B, dividend to $1.50/yr, net debt/EBITDA 1.9× (lowest since 2018). Double-Triple BAIT (A-Strong); PW EV $146 (5-yr); R/R ~4.7:1. **Initiate / Hold-Add**; spot already inside the ≤$115 entry zone; Q3 FY26 ~Aug 12 |
| [DKS](tickers/DKS/DKS.md) | Active | DICK'S Sporting Goods | Narrow, stable | Moderate | 2026-11-28 | 🟡 **Watch (entry ≤$142) / Hold** — the DICK'S guide rose and the notes bought back 7.5% of the stock, but a 23% rally left the price at my Base. **PW EV $228: +39% up / −32% down.** |
| [EBAY](tickers/EBAY/EBAY.md) | Active | eBay | Narrow, widening | Moderate-High | 2026-09-07 | 🟢 **Initiate / Add** — Q2 beat and guide raised while Focus Categories crossed 40% of GMV; the stock round-tripped a rejected $125 GameStop bid. PW EV $138: +34% up / −42% down |
| [FDX](tickers/FDX/FDX.md) | Active | FedEx Corporation | Narrow (eroding) | Moderate | 2026-06-24 | **v3.0 Initial Ingest** — post-spin parcel pure-play (FedEx Freight → FDXF, June 1, 2026; FY-end May→Dec) at ~$297 (−6% on the June 23 Q4 print). Record FY2026 ($94.7B / $20.24 adj EPS +11%) through a ~$1B trade headwind; optical FY2027 continuing-ops guide $16.90–$18.10 (Freight deconsolidation + ~$350M stranded costs + pilot-contract cost). DRIVE ($4B done) + Network 2.0 ($2B by FY27) → FY2029 ~8% margin the crux of lifting sub-WACC ROIC (~6.7%). Amazon now #1 US carrier by volume; Double BAIT (A+B-Mod); Outsider grade Reinvestor (reforming). PW EV $372 (+25% 5-yr); R/R ~3:1. **Initiate (scaled $280–300) / Hold-Add**; entry at 20%-MoS line; next read ~Sept 2026 |
| [FICO](tickers/FICO/FICO.md) | Active | Fair Isaac | Wide, narrowing | Low-Moderate | 2026-10-27 | 🟡 **Watch (entry ≤$561) / Hold** — the mortgage-score toll that lifted EPS 42% is frozen at $10 against a $1 rival; even the Base misses 13%. **PW EV $1,033: +46% up / −46% down.** |
| [FIG](tickers/FIG/FIG.md) | Active | Figma | Narrow-Emerging Wide | Moderate | 2026-05-10 | **v2.4→v2.14** + Anthropic Claude Design launch Apr 17 (named direct AI-disruption threat); FIG –16% in April; short int 20.67% (+27.5% MoM); Director Reed buy $36.5M; Q1 print May 14; PW EV ~$28 (5-yr); R/R ~5:1; **Initiate (small, contrarian) / Hold** |
| [HD](tickers/HD/HD.md) | Active | The Home Depot | Wide | Moderate-High | 2026-05-31 | **Q1 FY2026 post-print Workflow B** — binary resolved positively (adj EPS $3.43 beat, comps +0.6%, FY26 guidance reaffirmed); ~$320 (+7.5% post-print); GMS closed Sep 4, Mingledorff's HVAC closed May 11; SRS cross-sell ~$400M/yr. At $320 / ≈21× P/E (top of entry zone); PW EV $377 (+18%); R/R ~2.0:1. **🟡 Initiate/Watch** (prefer $290–305 pullback) **/ Hold, add on weakness**; Q2 FY26 ~Aug |
| [HOOD](tickers/HOOD/HOOD.md) | Active | Robinhood Markets, Inc. | Narrow, stable | Low-Moderate | 2026-11-27 | 🟡 **Watch / Hold** — Record Q3, but revenue grows slower than assets as crypto falls 55% and Kalshi turns broker; even halved, the price assumes most of the Bull. **PW EV $85: +27% up / −59% down.** |
| [INTU](tickers/INTU/INTU.md) | Active | Intuit | Wide, narrowing | Moderate | 2026-08-26 | Q4 FY26 (Aug 25) beat — rev $4.354B (+14%), NGAAP EPS $4.03 (+47%) — closing FY26 at +14% rev / +20% EPS, but the **FY27 guide reset the franchise**: revenue **+9–10%**, **TurboTax +2–3% on a deliberate entry-price cut**, Mailchimp split out at −1–0%, and the long-term **GBS CAGR cut 15–20% → 10–15%**. Customer growth stalled in *both* franchises (**QBO paying customers 8.9M, +3%**; TurboTax units −2%) → JPMorgan and BofA both to Neutral. **SBC folded into non-GAAP** (−$5.81/sh) makes the honest multiple **≈14.9× FY27E**, though like-for-like EPS growth is still ≈+18–19% *[Derived]*. 💰 $5.5B FY26 buyback (+96%) + 15% dividend raise hold the Outsider grade. BAIT Triple→**Double (B+I)**; §11 migrated to 5-yr; PW EV $521→**$529**; R/R 8:1→**≈6.5:1** (spot rallied ≈25% into the print). Offsetting and under-modelled: the August AI lineup adds **consumption-based pricing** (per-seat → per-outcome) plus **high-end price increases**, QuickBooks Workforce and an AI agent builder — a barbell, not a one-way price war. **Initiate (scaled) / Hold-Add on weakness**; entry $280–400; Investor Day Sep 17 |
| [KGS](tickers/KGS/KGS.md) | Active | Kodiak Gas Services | Narrow | Moderate | 2026-11-14 | 🟡 **Watch (entry ≤$43) / Hold**. Record Q3 and 3.1× leverage; new-build power and Texas policy still unproven. **PW EV $64: +43% up / −44% down.** |
| [LLY](tickers/LLY/LLY.md) | Active | Eli Lilly | Wide | Moderate | 2026-11-29 | 🟡 **Watch (≤$802) / Hold** — Best-run large-cap drug business, but the stock prices more than my Bull, Foundayo trails Novo's pill, net price falls ~10–15%/yr. **PW EV $1,445: +4% up / −53% down.** |
| [LOW](tickers/LOW/LOW.md) | Active | Lowe's Companies | Narrow | Moderate | 2026-05-31 | **v3.0 Initial Ingest** — #2 US home improvement at $214 (~3rd %ile, –27% from high) / ~17× FY26E P/E (6× discount to HD); housing lock-in + FBM ($8.8B, 13.4× EBITDA at construction peak) integration risk priced in; Dividend King (63 consec raises); Pro 30% of retail → FBM unlocks $250B construction TAM. Double BAIT (B+A-Mod); PW EV $322 (+50% 5-yr); R/R ~4.9:1. **Initiate / Hold-Add**; entry ≤$260; Q2 FY26 ~Aug. |
| [LNTH](tickers/LNTH/LNTH.md) | Paused | Lantheus Holdings | Narrow | Moderate | 2026-05-10 | **v2.9→v2.14** + Q1 rev $377M beat / EPS $1.46 beat; PYLARIFY –6.5% net price; FY26 reaffirmed; **strategic pivot to pure radiodiagnostics — exploring alternatives for radiotherapeutic pipeline**; LNTH-2501 PDUFA Jun 29 / MK-6240 Aug 13; PW EV $96 (5-yr); R/R 1.5:1 spot / 3.6:1 entry; **Watch / Hold**; entry $65–78 |
| [LULU](tickers/LULU/LULU.md) | Active | Lululemon Athletica | Narrow, eroding | Low-Moderate | 2026-09-04 | 🟡 **Watch / Hold** — Americas comps −12% and International rolled over to −3%, so no region is growing; new CEO arrives Sep 8. **PW EV $128: +27% up / −40% down.** |
| [MP](tickers/MP/MP.md) | Paused | MP Materials | Wide-Strategic | Moderate-High | 2026-05-10 | **v2.9→v2.14** + Q1 huge beat (rev $90.6M +49%, NdPr 917 MT Q1 record, +63% YoY; Magnetics +306%); **10X campus groundbreaking confirmed with full DoW support**; HREE separation commissioning Q2; cash $1.74B; Wedbush PT $90→$100; PW EV $86 (5-yr); R/R 2.5:1; **Initiate dips $55–68 / Hold** |
| [MSFT](tickers/MSFT/MSFT.md) | Active | Microsoft | Wide | High | 2026-05-01 | Q3 FY26 — Azure +40%, EPS +23%; FY26 capex $190B drove –5–6% sell-off to ~$414; Hold/Add <$420 |
| [NFLX](tickers/NFLX/NFLX.md) | Active | Netflix | Wide | Moderate | 2026-07-13 | Pre-Q2-earnings update — engagement deep dive + WBD break-fee correction; Triple BAIT (B+A+I-Mod); FY26 op-margin 31.5% intact; Initiate (small, scaled); entry $65–75 |
| [NKE](tickers/NKE/NKE.md) | Active | Nike | Wide, stressed | Moderate | 2026-08-19 | **WEEKLY**: FY2026 10-K (Jul 15) + China online-distributor overhaul (Jul 23, effective Jan 1 2027) + JPM downgrade to **Sell** (Aug 4) + CAO resignation → CFO Denton also interim Controller; **China re-diagnosed**: Nike –13% c-c vs. **Adidas +16% c-c**, Anta core/FILA low-single-digit (brand CEO resigned), Li-Ning +3.3% with GM down on promotions, Xtep core negative → execution, not *guochao*; China $5.85B, EBIT –20%, **digital –29% vs stores –4%**; wholesale **+6% to $27.5B**; Wembanyama extended w/ signature line; 12-yr low $38.86; §11 migrated 3-yr→**5-yr**; PW EV $60.50→**$63**; R/R **4.9:1**; **Initiate (small,scaled) / Hold-Add**; entry $38–48 |
| [NVDA](tickers/NVDA/NVDA.md) | Active | NVIDIA | Wide, narrowing at the largest buyers | Moderate (fragile) | 2026-11-17 | 🟢 **Initiate (≤$167) / Add**, probability-fragile. FY2028 raised to +75%, but every big buyer now has a second chip and Nvidia's guarantees reach $118B. PW EV $300: +84% up / −36% down |
| [NXPI](tickers/NXPI/NXPI.md) | Active | NXP Semiconductors | Narrow, stable | Moderate | 2026-10-25 | 🟡 **Watch (entry ≤$171) / Hold** — a good auto and industrial franchise, but the recovery is half cycle and 24× owner earnings already pays for it. **PW EV $292: +24% up / −42% down.** |
| [ONON](tickers/ONON/ONON.md) | Active | On Holding | Narrow | **Mod-High** | 2026-08-27 | Q2 2026 (Aug 11): **deliberate US wholesale sell-in cut to protect full-price integrity** — wholesale +12.7% c-c (from +25.1%), rev CHF 850.3M missed; **revenue guide cut to low-20s c-c while GM guide RAISED to ≥65%**; record GM **65.4%**, DTC +34.3% c-c to record **45.7%** mix, APAC +54.7%; stock **–22%** to $31.18; ⚠️ **inventory +31% vs +13.5% reported sales**; 2nd founder cluster **$4.0M at $30.67**; Outsider **Reinvestor→Outsider-leaning**; BAIT Double→**Triple**; PW EV $59→**$55.50**; R/R **8.7:1**; **Initiate / Add**; entry $28–42; Q3 ~Nov |
| [PG](tickers/PG/PG.md) | Active | Procter & Gamble | Wide | Low-Moderate | 2026-09-02 | 🟡 **Watch / Hold** — recovery stalled: FY26 organic growth was entirely price, Q4 volume 0%, FY27 core EPS guided ~1.5% against an 8% cost drag, still at 21×. **PW EV $164: +12% up / −15% down.** |
| [PEP](tickers/PEP/PEP.md) | Active | PepsiCo | Wide, narrowing | Moderate | 2026-10-14 | 🟡 **Watch / Hold** — Both Oct 8 tests failed: guidance cut to +1–2% core cc EPS, and NA snacks share gains still aren't paying. Clears 13% only at $117. **PW EV $175: +38% up / −10% down.** |
| [RH](tickers/RH/RH.md) | Active | RH (Restoration Hardware) | Narrow | Moderate | 2026-11-29 | 🟡 **Watch (≤$106) / Hold** — Estates and post-peak capex drive a recovery the price mostly assumes; Q2 profit was half tariff refund, $2.4B of loans mature Oct 2028. **PW EV $196: +76% up / −84% down.** |
| [RIVN](tickers/RIVN/RIVN.md) | Active | Rivian Automotive | Narrow, stable | Low-Moderate | 2026-10-31 | 🟡 **Watch** / 🔴 **Trim** — Record Q3 and a raised guide, but the burn is $1.1B a quarter and shares grow ~6% a year; the price needs the Bull. Clears 13% only at $5.57. **PW EV $10.26: −16% vs. spot / −84% down.** |
| [RKT](tickers/RKT/RKT.md) | Active | Rocket Companies | Narrow-Emerging Wide | Moderate-High | 2026-05-10 | **v2.9→v2.14** + Q1 most-profitable in 4 yrs — EBITDA $738M (26% margin); **Mr. Cooper $400M synergies pulled 1 yr forward to end-2026**; Redfin attach 45% w/ "line of sight to 50%"; AI capacity $300B 2 yrs early; +10.88% to $15.69; PW EV $25.80 (5-yr); R/R 3.6:1; verb upgrade **Add / Hold-Add** |
| [SBUX](tickers/SBUX/SBUX.md) | Active | Starbucks | Wide, stable | Moderate | 2026-10-31 | 🟡 **Watch (entry ≤$69) / Hold** — The margin walk is proven and FY27 is guided up 18%, but at 32× the price still needs near-Bull EPS. **PW EV $114: +10% up / −35% down.** |
| [SCHW](tickers/SCHW/SCHW.md) | Active | Charles Schwab | Wide, stable | Moderate | 2026-10-26 | 🟢 **Initiate (entry ≤$91, fragile) / Add** — record Q3, NIM exit guide cut; the 22% pullback lifts the return to 13.2%/yr. **PW EV $157: +75% up / −22% down.** |
| [SHOP](tickers/SHOP/SHOP.md) | Active | Shopify | Wide, widening | Moderate | 2026-11-05 | 🟡 **Watch (entry ≤$113) / Hold** — six quarters of 30% GMV growth and agents all check out on Shop Pay, but who pays whom inside the agent is unanswered. **PW EV $208: +36% up / −50% down.** |
| [SKYD](tickers/SKYD/SKYD.md) | Active | Skydance (Paramount + Warner Bros. Discovery) | Narrow, narrowing | Low-Moderate | 2026-11-18 | 🟡 **Watch (entry ≤$5.04) / Hold**. Six weeks after a debt-funded merger, $6B of synergies roughly pays $6B of interest while cable shrinks; the equity needs the plan in full. **PW EV $8.14: +19% up / −92% down.** |
| [SN](tickers/SN/SN.md) | Active | SharkNinja | Narrow & Widening | Moderate-High | 2026-05-10 | **v2.9→v2.14** + Q1 (May 6) beat-and-raise — rev $1.41B (+15.6%, intl +31.6% accelerating); EBITDA $235M; **FY26 raised** ($1.29–1.30B EBITDA / $6.00–6.10 EPS); SEA tariff 20%→10%; GM –100bps (1H drag, 2H recovery watch); PW EV $150 (5-yr); R/R 2.7:1; **Initiate / Hold-Add weakness**; entry $95–110 |
| [SNOW](tickers/SNOW/SNOW.md) | Active | Snowflake | Moderate; widening in context, narrowing in storage | Moderate | 2026-10-24 | 🟡 **Watch (entry ≤$131)** / 🔴 **Trim** — the agentic bear case lost and growth hit 37%, but owner earnings are still negative. **PW EV $241: −26% to PW EV / −68% to Bear.** |
| [SPCX](tickers/SPCX/SPCX.md) | Active | Space Exploration Technologies (SpaceX) | Wide (launch, Starlink) / none yet (compute) | Low-Moderate | 2026-10-21 | 🟡 **Watch / Hold** — compute rental turned profitable and Starlink ARPU rose, but the price assumes scarcity pricing lasts through a $35–40B-a-quarter build. PW EV $220: +49% up / −81% down |
| [SPOT](tickers/SPOT/SPOT.md) | Active | Spotify Technology | Wide & Widening | Moderate-High | 2026-05-22 | **v2.9→v2.14** + May 21 Investor Day (2030: 35–40% GM, >20% op margin, 1B MAU) + **landmark UMG AI-covers deal** de-risked label/AI overhang; +17% to ~$490 — thesis strengthened, entry compressed; PW EV ~$680 (+39% 5-yr); R/R ~5:1; Watch / Hold |
| [TREX](tickers/TREX/TREX.md) | Active | Trex Company | Narrow & Widening | Moderate | 2026-05-10 | **v2.9→v2.14** + Q1 beat ($343M / $0.59 EPS / GM 40.5% +100bps); FY26 reaffirmed; capex cut $224M→$100–120M; **channel inventory 30–40 days vs. 90–120 historical = thesis-break trigger DE-RISKED ✅**; Arkansas plant 2027; PW EV $58 (5-yr); R/R 3.7:1; **Initiate / Hold (add <$37)** |
| [TSLA](tickers/TSLA/TSLA.md) | Active | Tesla | Narrow, narrowing (autos) + optional Wide (autonomy) | Moderate | 2026-10-22 | 🟡 **Watch** / 🔴 **Trim** — Q3 beat on cash and margin, but robotaxi economics and Optimus units still undisclosed; $386 needs more than my Bull. PW EV $295: −24% up / −85% down |
| [UBER](tickers/UBER/UBER.md) | Active | Uber Technologies | Wide (network + scale), widening | High | 2026-09-07 | 🟢 **Initiate / Add** — bookings +22% on flat invested capital at a 6.3% FCF yield; Delivery Hero and a paused buyback are the open test. **PW EV $178: +134% up / −27% down.** |
| [UNH](tickers/UNH/UNH.md) | Active | UnitedHealth Group | Wide, narrowing | Moderate | 2026-11-19 | 🟡 **Watch / Hold** — Fell 15% on CMS's RADV clawback proposal; the bill is ≈$7/share risk-weighted, so the fall overshot, but it landed at fair, not cheap. **PW EV $471: +35% up / −20% down.** |
| [WING](tickers/WING/WING.md) | Active | Wingstop | Narrow | Lower-Moderate | 2026-05-01 | 5-firm post-Q1 analyst cluster confirms thesis-weakening (Goldman Buy→Neutral $190); zones unchanged; Watch / Reduce on bounce |
| [ZG](tickers/ZG/ZG.md) | Active | Zillow Group | Wide consumer / Narrow agent | Moderate | 2026-05-10 | **v2.9→v2.14** + Q1 (May 6) rev $708M (+18%) beat / EBITDA $182M (26%) beat; **record $626M Q1 buyback**; Showcase 4.3% (from 1.7%); mortgage +96%; Q2 guide incl. $20M FTC trial costs; **FTC motion-to-dismiss DENIED May 7** — risk escalated; Zillow+Realtor.com Preview May 5; PW EV $75 (5-yr); R/R ~4:1; **Initiate <$50 / Hold (selective add $38–45)** |

---

## Ticker Summary

| Ticker | Price (4/24–4/26/26) | vs. 52-wk High | BAIT | Recommendation (non-holder / holder) |
|--------|-----------------|----------------|------|--------------------------------------|
| ABNB | *(Paused 2026-05-18)* | — | — | — |
| ACLS | *(Paused 2026-05-18)* | — | — | — |
| ACN | **$195.05** (10/5/26) | **−33.0%** (~44th %ile) | **Double (B+A)** | 🟡 **Watch / Hold**; entry ≤$161; PW EV $254; 8.9%/yr vs 13% hurdle |
| ADBE | **$255.69** (10/21/26) | **−29.7%** (~38th %ile) | **Double (B+A)** | 🟡 **Watch / Hold**; entry ≤$216; PW EV $398; 9.2%/yr vs 13% hurdle |
| AKAM | **$84.00** (11/6/26) | −49.2% (8th %ile) | **Single (B)** | 🟡 **Watch / Hold**; entry ≤$64; PW EV $119; 7.2%/yr vs 13% hurdle |
| AMZN | **$264.16** (8/19/26) | –8.0% | Triple (A-Mod-Strong, I+T-Mod; **B-Weak**) | **Watch / Hold**; entry $230–277; R/R 2.7:1 |
| BKNG | **$150.39** (11/27/26) | −31.9% (near 52-wk low) | Triple (B+A-Strong) | 🟡 **Watch (entry ≤$136) / Hold**; PW EV $238; 10.7%/yr vs 13% hurdle |
| BRK.B | $469.32 | –13.4% (52-wk low band) | Triple (B+I-Strong, A-Mod) | **Initiate (small/scaled) / Hold-Add** (Abel succession discount; March buyback at zone) |
| CELH | $35.25 | –47% | Triple (B-Strong) | Initiate small / Hold-Add |
| CHWY | **$18.27** (9/25/26) | −54.9% (~4th %ile) | **Double (B+A)** | 🟢 **Initiate / Add**; entry ≤$18.83; PW EV $34.70; 13.7%/yr vs 13% hurdle |
| CMG | **$31.89** (10/30/26) | −23.0% (32nd %ile) | **Single (B)** | 🟡 **Watch / Hold**; entry ≤$23; PW EV $42; 5.6%/yr vs 13% hurdle |
| CPNG | **$15.23** (11/3/26) | −53% (~10th %ile) | Single (B) | 🟡 **Watch / Hold**; entry ≤$10.42; PW EV $19.20; 4.7%/yr vs 13% hurdle |
| DASH | **$178.26** (11/11/26) | –25.4% | Double (B+A; Low-Mod) | **Watch / Hold** — PW EV $241 (6.2%/yr vs 13% hurdle); entry ≤$131; ≈21× TTM Adj EBITDA; R/R 2.2:1 |
| DELL | $405.37 | –14% | Double (A+I) | Watch / Hold |
| DIS | $98.84 (7/1/26) | –21% | Double-Triple (A-Strong) | Initiate / Hold-Add |
| DKS | **$164.41** (11/27/26) | **−32.7%** (~36th %ile) | **Double (A+T)** | 🟡 **Watch / Hold**; entry ≤$142; PW EV $228; 9.8%/yr vs 13% hurdle |
| EBAY | $103.41 (9/4/26) | –13.3% | Single (A-Strong) | **Initiate / Add**; entry ≤$117 |
| FDX | ~$297 (6/24/26) | –14% (post-spin band) | Double (A+B-Mod) | Initiate (scaled $280–300) / Hold-Add |
| FICO | **$708.07** (10/26/26) | −61.9% (10th %ile) | **Single (B)** | 🟡 **Watch (entry ≤$561) / Hold**; PW EV $1,033; 7.8%/yr vs 13% hurdle |
| FIG | $17.47 | –88% (post-IPO) | Triple (B+A+I) | Initiate (small, contrarian) / Hold-Add |
| HOOD | **$67.12** (11/27/26) | −52.0% (7th %ile) | **Single (B), Low** | 🟡 **Watch (entry ≤$46) / Hold**; PW EV $85; 5.0%/yr vs 13% hurdle |
| INTU | **$341.75** (8/26/26) | **–51.5%** | Double (B+I-Mod-Strong) | **Initiate (scaled) / Hold-Add on weakness**; entry $280–400; ≈14.9× FY27E (SBC-incl.), ≈9.2% FCF yld; R/R ≈6.5:1 |
| KGS | **$44.69** (11/13/26) | **−42.5%** (~27th %ile) | **Double (B+A)** | 🟡 **Watch / Hold**; entry ≤$43; PW EV $64; 11.9%/yr vs 13% hurdle |
| LLY | **$1,392.38** (11/27/26) | −5.6% (87th %ile) | Single (A), Moderate | 🟡 **Watch (entry ≤$802) / Hold**; PW EV $1,445; 1.2%/yr vs 13% hurdle |
| LNTH | *(Paused 2026-05-10)* | — | — | — |
| LOW | ~$214 (5/30/26) | –27% | Double (B+A-Mod) | Initiate / Hold-Add; entry ≤$260 |
| LULU | **$100.25** (9/4/26) | **–55.6%** (~2nd %ile) | **Triple (B+A+T)** | 🟡 **Watch / Hold**; entry ≤$96; PW EV $128; R/R 3.2:1 |
| MP | *(Paused 2026-05-18)* | — | — | — |
| MSFT | $424.62 | –23.5% | **Quadruple (B+A+T-Strong, I-Mod)** | Initiate / Hold-Add; entry $380–440 |
| NFLX | $73.37 (post-split) | –42.6% | Triple (B+A+I-Mod) | Initiate (small, scaled); entry $65–75 |
| NKE | **$40.96** (8/19/26) | –48.9% (12-yr low) | Triple (B-Strong, A-Mod, I-Mod) | Initiate (small,scaled) / Hold-Add; entry $38–48; R/R 4.9:1 |
| NVDA | **$162.98** (11/17/26, after hours, post-print) | −33.0% (15th %ile) | Double (B+A; Mod) | 🟢 **Initiate (≤$167) / Add**, fragile; PW EV $300; 13.6%/yr vs 13% hurdle; R/R 6.4:1 |
| NXPI | **$234.92** (10/23/26) | −30.9% (33rd %ile) | **None** | 🟡 **Watch (entry ≤$171) / Hold**; PW EV $292; 6.2%/yr vs 13% hurdle |
| ONON | **$29.10** (8/27/26) | –43.0% | **Triple** (B-Strong, A/I-Mod-Strong) | **Initiate / Add**; entry $28–42; R/R 13.6:1 ⚠️ spot-driven |
| PG | **$147.40** (9/2/26) | –11.9% (~33rd %ile) | **Single (A-Mod)** | 🟡 **Watch / Hold**; entry ≤$132; PW EV $164; R/R 2.6:1 |
| PEP | **$127.30** (10/13/26) | **−25.8%** (~8th %ile) | **Single (B)** | 🟡 **Watch / Hold**; entry ≤$117; PW EV $175; 11.3%/yr vs 13% hurdle |
| RH | **$111.10** (11/27/26) | −53.6% (near 52-wk low) | Double (B-Strong, T-Mod via 35.6% short) | 🟡 **Watch (entry ≤$106) / Hold**; PW EV $196; 12.0%/yr vs 13% hurdle |
| RIVN | **$12.16** (10/30/26) | **−46%** (7th %ile) | **Single (B)** | 🟡 **Watch** / 🔴 **Trim**; entry ≤$5.57; PW EV $10.26; −3.4%/yr vs 13% hurdle |
| RKT | $15.60 | –35.9% | Double (B+A-Mod-Strong) | Initiate Spec. / Hold-Add; entry $11–14 |
| SBUX | **$103.67** (10/30/26) | −6.2% (79th %ile) | **Single (A)** | 🟡 **Watch / Hold**; entry ≤$69; PW EV $114; 4.4%/yr vs 13% hurdle |
| SCHW | **$89.73** (10/26/26) | −21.7% (19th %ile) | **Double (B+A)** | 🟢 **Initiate / Add**; entry ≤$91; PW EV $157; 13.2%/yr vs 13% hurdle, probability-fragile |
| SHOP | **$153.03** (11/4/26) | −15.4% (68th %ile) | **Single (A)** | 🟡 **Watch / Hold**; entry ≤$113; PW EV $208; 6.4%/yr vs 13% hurdle |
| SKYD | **$6.83** (11/18/26, intraday) | −60.2% (2nd %ile) | **Single (B)** | 🟡 **Watch / Hold**; entry ≤$5.04; PW EV $8.14; 6.5%/yr vs 13% hurdle |
| SNOW | **$325.43** (10/23/26) | −15.4% (78th %ile) | **Single (A)** | 🟡 **Watch (entry ≤$131)** / 🔴 **Trim**; PW EV $241; −5.8%/yr vs 13% hurdle |
| SN | $115.74 | –13.6% | Triple (A-Mod-Strong; B+I+T-Mod) | Initiate; entry $95–105 |
| SPCX | $147.79 (10/20/26) | −34.5% | Single (I) | Watch / Hold; entry ≤$120 |
| SPOT | $489.93 (5/21/26) | –37.6% | Double (A-Mod-Strong, B+I+T-Mod) | Watch / Hold; entry $400–540 |
| TREX | $41.90 | –39% | Double (B+A-Mod) | Initiate (patient) / Hold; entry $30–42 |
| TSLA | $386.47 (10/21/26) | −22.5% | None | Watch / Trim; entry ≤$160 |
| UBER | **$75.76** (9/4/26) | –25.7% (~28th %ile) | Triple (B+A+I; T Weak) | 🟢 **Initiate / Add**; entry ≤$96; PW EV $178; R/R 12.2:1 |
| UNH | **$349.91** (11/18/26) | −24.2% (46th %ile) | **Double (B+A; Mod)** | 🟡 **Watch / Hold**; entry ≤$288; PW EV $471; 8.8%/yr vs 13% hurdle |
| WING | $165.64 | –57% | Triple (B-Strong, A-Mod, T-Weak) | Watch / Reduce on bounce >$180; entry $135–150 |
| ZG | $45.41 | –51.6% | Triple (B+A-Strong, I-Mod) | Initiate / Add; entry $38–50 |

---

## Frameworks

| Framework | Description | File |
|-----------|-------------|------|
| Compounding | Driver tree, ROIIC × reinvestment, return decomposition, 13% hurdle, implied expectations, base rates | [frameworks/compounding.md](frameworks/compounding.md) |
| 7 Powers | Helmer moat mechanism, trend, profit pool, customer block | [frameworks/powers.md](frameworks/powers.md) |
| BAIT | Mauboussin Behavioral/Analytical/Informational/Technical | [frameworks/bait.md](frameworks/bait.md) |
| Moneyball | Probability-weighted scenario scoring | [frameworks/moneyball.md](frameworks/moneyball.md) |
| Asset Types | Unit of value, per-unit metrics and valuation primary by business model; ticker map | [frameworks/asset-types.md](frameworks/asset-types.md) |
| Outsiders | Thorndike §4 capital-allocation grade (countercyclical buyback discipline) | [frameworks/outsiders.md](frameworks/outsiders.md) |

*(Position Sizing framework retired in v2 — wiki is position-agnostic per Core Rule #3.)*

---

## Other Pages

| Page | Description |
|------|-------------|
| [watchlist.md](watchlist.md) | Cross-ticker attractiveness ranking (no allocation) |
| [/README.md](../README.md) | Top-level repo orientation + ticker table (Core Rule #13) |

---

## Pending Data Gaps (flag for next session)

| Ticker | Gap | Source Needed |
|--------|-----|--------------|
| PEP | 2026 DEF 14A incentive metrics and weightings (CD&A): SEC HTML truncates in the fetcher; SEC and IR PDFs exceed size limits or return 403 | Local parse of `pep_courtesy-pdf.pdf` (SEC accession 0001308179-26-000169) |
| DKS | House of Sport / Field House capex per store and four-wall return (year-one sales and EBITDA margin now disclosed); Q3 FY2026 10-Q (share count, cash bridge); 2026 DEF 14A incentive weightings | Q3 10-Q (early Dec 2026); FY2026 10-K and 2027 proxy |
| ADBE | Freemium-to-paid conversion, paid Firefly subscribers, NRR / gross retention; official FactSet transcripts and 2021–25 letters (Adobe CDN returns 403 to scripted fetch) | MAX (Nov 10–12), Q4 FY26 (Dec 9); manual download of IR PDFs |
| AKAM | Q3 10-Q (not yet filed); Form 4 XML (www.sec.gov blocks scripts, OpenInsider used); IR events page; Q1 2026 release and call read only via secondary reports; segment profit (single segment) | Q3 10-Q (Nov 2026); Q4 print (Feb 2027) |
| ACN | Utilization and attrition (not disclosed in FY26 releases); FY26 10-K Item 1A diff | FY26 10-K, due mid-October 2026 |
| CHWY | Customer retention/churn, CAC and LTV; Chewy+ membership count; FY2024–25 shareholder letters (none published); Dec 2023 Investor Day deck; J.P. Morgan (May 19) and Morgan Stanley (Mar) conference transcripts | Q3 FY2026 call; IR events archive; paywalled transcripts |
| UBER | Q2 2026 segment Adjusted EBITDA (remarks give segment OI margins only); AV fleet commitments by partner | Q2 2026 supplemental slides |
| LLY | FCF, operating cash flow, capex from 10-K | SEC EDGAR / investor.lilly.com |
| LLY | Precise drug revenue breakdown FY2025 full year | LLY 10-K or Q4 press release |
| LLY | Geographic revenue by region (exact %) | LLY 10-K segment note |
| WING | FCF, operating cash flow from 10-K | SEC EDGAR / ir.wingstop.com |
| UNH | FY2025 10-K Item 1A diff and RADV disclosure; non-CEO incentive metrics and weights (DEF 14A); five years of chairman's letters; 90-day Form 4s; post-CRUSH analyst estimates | EDGAR 10-K and DEF 14A HTML; annual reports page; MarketBeat after indexing |
| HOOD | 10-K Item 1A diff and MD&A (FY2021–25 not re-read); DEF 14A CD&A bonus weights; official Q3 transcript cross-check; Form 4 XML; HOOD Summit keynote; CTO successor; primary source for Q4 buyback ($100M+ at ≈$79) | EDGAR 10-K and DEF 14A HTML in the built-in browser; IR transcript PDF; Q4 release (Feb 2027) |
| SCHW | Q3 2026 10-Q (not filed); second Q3 call transcript; Q1 2026 release text (PDF would not extract); IR events page (403); Wurster Bloomberg TV transcript (Oct 16) | 10-Q early November; Investing.com or Seeking Alpha transcript; browser read of the IR events page |
| FICO | FY2026 Q4 release and 10-K (Nov 4, mid-Nov); a second Q3 call transcript; FHFA, GSE and Preferred Program primary documents (secondary write-ups used); Q1–Q2 FY2026 releases; short interest; no letters or investor-day targets exist; no CEO/CFO appearance found since Jul 29 | Nov 4 release; fico.com IR (events and Preferred Program release, 403 to scripts); FHFA and Fannie/Freddie letters; browser read |
| SNOW | AI revenue is never quantified (no dollar figure, no AI net revenue retention, no share of the $6,070M guide); no shareholder letter exists (Pattern C — none in the 10-K or proxy); no earnings-day CEO/CFO media appearance found for the Q1 or Q2 FY2027 prints | Q3 FY2027 call (Dec 2, 2026); FY2027 10-K (~Mar 2027) |
| SPCX | GPU depreciation life; cloud revenue by customer; 2027 capex and funding mix for the 10 GW plan; EchoStar spectrum price (primary link); no shareholder letters exist (Pattern C, first proxy due 2027) | Q4 2026 10-K and call; 2027 DEF 14A |
| TSLA | Full Q3 2026 call transcript (call details rest on one press recap); robotaxi fleet size and paid miles; Optimus unit count; 2019 Autonomy Day primary link; FY2021–25 Item 1A diff | Q3 transcript (ir.tesla.com replay); Q4 Update; 10-K |
| SBUX | Uplift-store return (sales lift vs. control, payback on ~$150K); FY2026 10-K (owner earnings, ROIC); post-print analyst targets | FY2026 10-K mid-November; Q1 FY27 call Jan 27 |
| NVDA | First ingest from XBRL and extracts: 10-Ks FY2022–25 not read, Item 1A not diffed, no letter (ARS not parsed), Form 4s not read (see `raw/NVDA/SOURCES.md`) | EDGAR 10-K text; Form 4 XML; annual report PDF |
| NXPI | Full-text filings, transcripts and 8-Ks could not be stored (SEC and the IR site returned 403 to scripted fetches; extracts only, see `raw/NXPI/SOURCES.md`); no shareholder letter exists (Pattern C); monthly buyback tables (shares and average price); short-interest date and month-over-month change; the 2021 and 2024 Analyst Day decks (targets taken from press summaries); no earnings-day CEO/CFO media hit found for Q2 2026 | Q3 2026 call (Oct 27) and 10-Q; IR events page via browser; Investor Day deck |
| SHOP | Executed insider sales behind the Aug–Sep Form 144 notices (SEDI); merchant count; agent-originated GMV and any agent fee share; Goldman Sachs Sep 10 transcript | SEDI; Q4 2026 call |
| SKYD | IR site not fetched (shareholder letter, trending schedules, official transcript); 10-K Items 1A/7 FY2021–25 unread; DEF 14A CD&A incentive metrics; 90-day Form 4s; no combined pro forma financials yet (FY2026 base is an estimate) | Q4 2026 call and pro forma financials (~Mar 2027); EDGAR |
| RKT | Short interest % of float | Fintel / aggregator |
| RKT | Insider activity (last 90 days) | OpenInsider / SEC Form 4 |
| RKT | Full FY2025 adj revenue (post-acquisition, full year) | RKT 10-K |
| Multiple (v2.4 batch) | Specific short interest %, insider Form 4 cadence, geographic revenue mix detail flagged in 25-ticker batch ingest | Per-ticker raw fetches in subsequent passes |
| INTU, KGS, MSFT | Specific 2026 short interest figures | Aggregator pull |
| FDX | FY2025 GAAP diluted EPS; FY2026 free cash flow; Q4 FY2026 GAAP line items | SEC 8-K (fdx-earningsreleasefy2026q4) — 403 to automated fetch |
| FDX | Verbatim FY2021–FY2026 annual shareholder/Chairman letters (Rule #18) | investors.fedex.com annual reports |
| FDX | Freight-spin stranded-cost figure (~$350M from call coverage, not yet in filings) | FDXF Form 10 information statement |
| FDX | Exact FedEx & USPS US parcel revenue-share %; raw 10-K/transcript PDFs not stored locally | 2025 Pitney Bowes Index PDF; SEC EDGAR |
| Multiple (v2.4 batch) | Yahoo Finance chart-API stale-price issue noted by 2 of 5 ingest agents | Cross-verify prices on next refresh; consider using `/quote/[TICKER]/` HTML scrape as fallback |

---

*Last updated: 2026-11-28*
