# Capital One Financial (COF)

**Schema** kg-investment-analysis v7.0 · **Updated** 2026-12-03 · **Status** Active (first report)
**Price** $184.31, Dec 2, 2026 intraday ([StockAnalysis](https://stockanalysis.com/stocks/cof/history/)); Dec 1 close $182.54. Yahoo Finance was stale (cached Oct 22, $203.43), so the cross-check source is used. · **52-wk** $174.24–$259.64 (13th percentile, −29% from the Jan 6 high)
**Type** Consumer lender + card network · **Stage** Mature, post-merger integration · **Cyclical** Yes · **Competence** Edge · 🔁 No

> **Build note.** This report was assembled by hand in the v7 front-matter shape. `xbrl.py`, `prices.py` and `build_report.py` could not run: the cloud shell blocks SEC/Yahoo, and running on your Mac was declined. `model.py` *did* run: `report/model.json` → `report/model_out.json`. Charts, the 10-year XBRL record and the DEF 14A/Form 4 pulls are logged as gaps below.

---

## Verdict

**A well-run card franchise that the market is pricing at roughly its no-growth earnings power. But the probability-weighted return is 11.9%/yr, short of the 13% hurdle, and the call is probability-fragile.**

| | Non-holder | Holder |
|---|---|---|
| Verb | 🟡 **Watch** (Initiate ≤ $175) | 🟡 **Hold** |

| PW EV | PW return/yr | Compounding/yr | R/R | Entry | Trim | Avoid | Multiple | Yield | BAIT | Moat | Next |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $299 | 11.9% 🔴 <13% | 6.7% | 6.2 ⚠️ flattered | **$175** | $299 | $456 | 1.79× TBV · 8.5× norm. adj EPS | 1.7% | B+T (moderate) | Narrow, widening | 📅 Late Jan 2027 (Q4 print) |

**Breaks if:** the card delinquency rate in the Q4 2026 print comes in above ~4.0% (Dec 2025 level). That would mean the fall rise was a credit turn, not seasonality.

## The Call

At $184 the stock trades at 1.79× tangible book ($102.72) and 8.5× normalized adjusted EPS (~$21.6 [Derived]). Normalized earnings power capitalized at 12% with zero growth (EPV) is **$180**, so the market is paying only ~2% of the price for growth.

In scenario terms, the price implies a **24% chance of the Bear**, which is the same as the 25% assigned here. The market is not wrong about the odds. It is fairly pricing a real two-sided bet:
- Upside: Discover synergies and the network turn into a 25% ROTE franchise.
- Downside: a credit cycle plus APR/interchange regulation reset ROTE to the low teens.

To clear 13%, the Bear can be no more than 18% likely, or the price must fall to ~$175. That makes the verb **probability-fragile**. Test 1 (Q4 card delinquency, late Jan 2027) settles it.

## What I'd Have To Be Wrong About

| # | Claim | Test (source, date) | If it fails (pre-committed) |
|---|---|---|---|
| 1 | The fall delinquency rise is seasonal, not a credit turn | Domestic card 30+ delinquency ≤ ~4.0% at Dec 31, 2026, and FY2027 card NCO ≤ 6.0% (Q4 2026 release, Jan 2027; 10-K) | Move 10 pts Base→Bear. PW EV $283, 10.7%/yr. **Hold / Watch**; Entry falls to $166 |
| 2 | Discover earnings power survives the interchange settlement and the 2027 marketing step-up | Synergies at the $2.5B run-rate by Q2 2027, and adjusted efficiency ratio ≤ 50% for FY2027 (quarterly releases) | Move 10 pts Bull→Base. PW EV $283, 10.7%/yr. Entry $166 |
| 3 | No binding APR cap or card-routing mandate | No enacted federal APR cap and no Credit Card Competition Act–style routing law by Dec 31, 2027 (Congress.gov) | Any cap 15–18%: move 15 pts Bull→Bear. PW EV $252, 8.1%/yr. **Watch**, Entry $148. A cap ≤ 12% enacted: **Exit** |

## Latest update — 2026-12-03 (initiation)

Scorecard: all three tests **pending**.

The stock fell ~13% in the past month while XLF was flat. Nothing in reported credit explains it:
- Card NCOs fell to about 4%, and provisions dropped from $4.1B to $2.9B ([Trefis, Dec 3](https://www.trefis.com/stock/cof/articles/630895/own-capital-one-its-bad-loan-set-asides-are-shrinking/2026-12-03)).
- The drop tracks the September Fed hike, weak consumer sentiment and peer weakness (SYF, SOFI).
- Berkshire cut its stake 62% to 1.15M shares in Q3 ([The Edge/Reuters, Nov 16](https://theedgemalaysia.com/node/826037)). Context only.

---

# Deep Dive: The Network Bank at a No-Growth Price

## Opening

On October 20, 2026, Capital One reported adjusted EPS of $6.69 against a $5.45 consensus. Management said the Discover deal's earnings power was "now visible in the results" ([Q3 release](https://www.sec.gov/Archives/edgar/data/0000927628/000092762826000142/ex991q32026earningsrelease.htm); [Finviz recap](https://finviz.com/news/405162/capital-ones-discover-payoff-arrives-early-as-669-beat-shows-earnings-power-but-interchange-and-marketing-headwinds-loom)). Six weeks later the stock is ~10% lower, down ~23% year to date versus the S&P 500 up ~9%.

Three things moved together in 2026 and need separating:
- **What the business did:** synergies came early and credit improved.
- **What the market fears:** a consumer-credit turn and regulation.
- **What is permanent:** the interchange settlement and marketing spend that will eat part of the synergies.

## Business Overview

| $B, Sep 30 2026 | Loans HFI | Share |
|---|---|---|
| Credit Card (Domestic $260.3B) | 276.4 | 60% |
| Consumer Banking (Auto $92.9B) | 94.0 | 20% |
| Commercial Banking | 92.1 | 20% |
| **Total** | **462.5** | |
| Deposits | 480.7 | |

*Source: [Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0000927628/000092762826000142/ex991q32026earningsrelease.htm).*

Q3 2026 numbers:
- Net revenue $16.34B; NIM 8.41%.
- CET1 13.8%, down from 14.4% a year earlier.
- Q3 segment income from continuing ops: Card $2.86B of $3.54B total ([IR deck](https://investor.capitalone.com/static-files/36a3bfb0-0fb4-4a31-b153-bedfa4b9cbdd)). Card is ~80% of profit.

**Unit of value.** The unit is the card account:
- Revenue comes from APR × revolving balances, plus interchange.
- Costs are charge-offs, marketing, and (now owned) network processing.

Owning Discover turns Capital One from a network renter into a network owner, which matters most for debit. Debit is fully on Discover rails, with synergies at full run-rate ([TIKR](https://www.tikr.com/blog/capital-one-just-became-the-largest-credit-card-issuer-in-america-the-stock-is-still-down-16)).

## The Key Debate: how much Discover earnings power survives?

**Management's case.** Combined synergies are about $1.8B annualized against a $2.5B target, ahead of the mid-2027 schedule ([Finviz](https://finviz.com/news/405162/capital-ones-discover-payoff-arrives-early-as-669-beat-shows-earnings-power-but-interchange-and-marketing-headwinds-loom)). Integration progress:
- All Discover front-book originations now run on Capital One's stack.
- Back-book conversion finishes in Q1 2027.
- Fairbank: "The Discover integration continues to go well and we're making good progress on delivering the expected synergies" (Q3 release, Oct 20, 2026).

**The holes.**
1. **Interchange settlement.** Management expects the Visa/Mastercard merchant settlement to cut interchange revenue by about the size of the *remaining* synergies. The last ~$0.7B of upside is roughly spoken for.
2. **Marketing.** Spend steps up in Q4 and again in 2027. The Q3 marketing dip is not a trend.
3. **Q3 was flattered:**
   - a $225M reserve release;
   - seasonally best credit;
   - diluted shares down 5% year over year.

   Annualized adjusted EPS (~$27) overstates normalized power. This report uses **~$21.6** (21% adjusted ROTE × $102.72 TBV) [Derived].
4. **Discover balances are still shrinking** for several more quarters.

**Rings of profit.** Value builds in three rings:
- **Core:** card lending economics, structurally ~20%+ ROTE in a normal credit year.
- **Second ring:** network ownership on debit (done) and on credit (gradual, with merchant acceptance as the constraint).
- **Third ring:** Brex. The $5.15B cash-and-stock deal closed Apr 7, 2026, giving a commercial-payments foothold. It is unproven, and is treated as Bull-case texture, not a separate optionality line.

## The Second Debate: credit cycle and regulation

**Credit.** Today's credit is benign:
- Card delinquency ~3.7% at Sep 30, up from ~3.4% in June (seasonal per management) and below a year earlier ([Trefis](https://www.trefis.com/stock/cof/articles/630895/own-capital-one-its-bad-loan-set-asides-are-shrinking/2026-12-03)).
- Total 30+ delinquency 3.41%, down 9 bps year over year ([Zacks](https://zacks.com/stock/news/3032659/why-is-capital-one-cof-down-10-8-since-last-earnings-report)).

The 10-year Treasury is **5.06%** (FRED DGS10, Dec 1). The Fed hiked in September and could hike again Dec 8–9. History is a warning: in 2022, the first-hike year, COF lost ~30% versus AXP's ~10%.

**Regulation.** In January the President proposed a one-year 10% APR cap. The stock fell 6.6% that day ([Finviz](https://finviz.com/news/274215/why-capital-one-cof-stock-is-trading-lower-today)). Average card APR is ~21%, so a binding cap would roughly halve lending margin. Congress has not acted. This is Test 3.

## Management, Capital Allocation and Incentives

**Who runs it.** Richard Fairbank co-founded the company and has been CEO for three decades. His record:
- Data-driven underwriting through the 2008 and 2020 cycles.
- Deposit-franchise M&A (ING Direct 2012).
- Two transformative deals in 12 months: Discover ($35.3B, all stock, May 2025) and Brex ($5.15B, 2026).

**Capital return.** Buybacks of $2.6B in Q3 and $7.9B year to date, plus a $3.20 dividend. Repurchasing at ~1.8–2.0× TBV is why TBV/share fell 2% to $102.72 in Q3; it also reflects Discover intangible amortization ([Investing.com](https://www.investing.com/news/company-news/capital-one-q3-2026-slides-credit-trends-improve-nim-rises-40bps-93CH-4961336)).

**Grades (committed before valuation):**
- Management: A−. Strong operator and underwriter; risk is empire-building, with two integrations at once.
- Capital allocation: B+.
- **Gap:** DEF 14A incentive metrics not pulled [link pending].

## Valuation and Model Assumptions

**Method:** justified P/TBV = (ROTE − g) ÷ (r − g), per `valuation.md` §6. Inputs:
- Adjusted ROTE (Q3 GAAP ROTE was 21.1%; quarterly GAAP ROTE ran 18.8 → 9.7 → 12.2 → 18.0 → 21.1% from Q3'25 to Q3'26).
- r = **12%**, above the skill's 10–11% cyclical band. COF's own history (~9–10× P/E on ~20% ROTE) implies the market charges card lenders ~12.5%, and 11% would value every case above anything COF has sustained. This is a flagged deviation.
- Cyclical = Yes: terminal ROTEs are through-cycle levels, not 2026's benign credit.

| Case | Prob | Terminal adj. ROTE | TBV/sh 2031 | Justified P/TBV | FY2031 EPS × P/E | Value | Return/yr | Implied g | Tier |
|---|---|---|---|---|---|---|---|---|---|
| 🐂 Bull | 25% | 25% (synergies + network, card NCO ~5%, no cap) | $144 (7%/yr) | 3.17× | $36.02 × 12.7 | **$456** | 21.6% | 3.8% | Plausible |
| 📊 Base | 50% | 21% (synergies net of interchange cut + marketing) | $131 (5%/yr) | 2.29× | $27.53 × 10.9 | **$300** | 11.9% | 2.6% | Probable |
| 🐻 Bear | 25% | 14% (2027–28 credit cycle with card NCO 7%+, plus APR/interchange reset) | $113 (2%/yr) | 1.24× | $15.88 × 8.8 | **$140** | −3.6% | 0.6% | Probable |
| Priced-in (12%) | — | — | — | — | $27.60 × 10.9 | $300 | 12.0% | — | ≈ Base |
| Hurdle (13%) | — | — | — | — | $28.88 × 10.9 | $314 | 13.0% | — | EPS +6.0%/yr vs Base +5.0% |

Return = price change to the 2031 value plus the 1.74% yield. Source: `report/model_out.json`. Competence = Edge: credit-cycle timing and regulation are the parts not judged with confidence.

**Return math**

| Row | Result |
|---|---|
| PW return vs hurdle | 11.9% 🔴 <13%. Entry $175. 10-yr UST 5.06%, a spread of ~7.9 pts to the hurdle |
| Compounding at a flat multiple | 6.7%/yr (5.0% EPS/TBV growth + 1.7% yield). Re-rating supplies 44% of the Base return (<50%, so no re-rating flag) |
| Optionality | None (Brex is inside the Bull) |
| Price-implied expectations | The price assumes ~Base: $27.6 EPS in 2031 (+5.1%/yr) at 10.9×. The price-implied Bear probability is 24% |
| EPV floor | $180/share (normalized $21.6 ÷ 12%). Growth share of price ~2%. The Bear ($140) sits below EPV because it names damage: a credit reset plus regulation cutting ROTE to 14% |
| Base rate | The Bull's 6% nominal (~3–4% real) revenue growth sits below the ≥5% real line that ~27% of >$50B companies clear: plausible |
| Terminal-growth check | Implied g of 3.8% / 2.6% / 0.6%, all below the 5.06% risk-free rate ✅ |
| Break-even Bear odds | **18%** at 13%, against 25% assigned. ⚠️ **Probability-fragile** |
| Year ten | Still growing at card-loan growth plus network share. The multiple does not do the work in Base |
| R/R | 6.2, mechanically flattered by the far-away Bull. The cleaner read is Bear −24% vs Base +63% |

## Premortem (five years, zero return)

1. A 2027–28 consumer-credit downturn after the Fed hikes. Discover's back book and higher-APR borrowers drive card NCO above 7%, and reserve builds erase two years of earnings.
2. Regulation: an APR cap or a routing mandate, on top of the settlement's interchange cut.
3. A marketing arms race with JPM/AXP turns the synergies into customer acquisition, not ROTE.
4. Buybacks well above TBV plus Brex integration leave TBV/share flat.

## Final Words

Capital One is cheap on normalized earnings, roughly at EPV, but not cheap enough for this framework. The price already discounts about the Bear odds assigned here. The edge has to come from timing: the November–December drawdown plus tax-loss season (BAIT **B + T**, moderate) could push the stock into the **≤ $175 Initiate zone**.

The Q4 print in late January is the cleanest information event:
- If delinquency holds at or below ~4%, Bear odds fall toward the 18% break-even and the verb flips to Initiate near today's price.
- If it breaks above, Entry drops to ~$166.

## Appendix: The Numbers

| Quarter | Q3'25 | Q4'25 | Q1'26 | Q2'26 | Q3'26 |
|---|---|---|---|---|---|
| GAAP EPS | $4.83 | — | — | $4.73 | $5.61 |
| Adjusted EPS | — | $3.86 | $4.42 | $5.81 | $6.69 |
| ROTE (GAAP) | 18.82% | 9.74% | 12.20% | 18.04% | 21.12% |
| TBV/share | $105.18 | $107.72 | $107.76 | $105.21 | $102.72 |

*Sources: [Q3 2026 release](https://www.nasdaq.com/press-release/capital-one-reports-third-quarter-2026-net-income-35-billion-or-561-share-2026-10-20); [Finviz](https://finviz.com/news/405162/capital-ones-discover-payoff-arrives-early-as-669-beat-shows-earnings-power-but-interchange-and-marketing-headwinds-loom). The 5-/10-year XBRL record is a gap [link pending].*

**Moat (7 Powers): Narrow, widening.**
- Scale economies in card underwriting data and marketing.
- Cornered resource: one of four U.S. card networks.
- Deposit franchise funding.
- Trend: widening as debit and credit volume move onto Discover rails.

**Risks**
- Credit cycle.
- APR cap / routing mandate.
- Interchange settlement.
- Integration execution (Discover back book Q1 2027, Brex).
- Buybacks above book.
- Reflexive loops: none material (deposit-funded; CET1 13.8%). Ruin paths: none identified.

**Catalysts**
- Fed meeting Dec 8–9.
- Q4 2026 print, late Jan 2027 (Test 1).
- Discover back-book conversion, Q1 2027.
- 2027 marketing guidance.

**Sentiment**
- Consensus Buy (24 analysts), average target ~$255 ([StockAnalysis](https://stockanalysis.com/stocks/cof/statistics/)).
- Short interest 1.5% of float (not elevated).
- Berkshire cut its stake 58% in Q2 and 62% in Q3 to 1.15M shares. Third Point added in Q2. Context, not thesis.
- Form 4 (90-day) not pulled [link pending].

## Sources
- [Capital One Q3 2026 earnings release (8-K Ex. 99.1)](https://www.sec.gov/Archives/edgar/data/0000927628/000092762826000142/ex991q32026earningsrelease.htm)
- [Capital One Q3 2026 results deck](https://investor.capitalone.com/static-files/36a3bfb0-0fb4-4a31-b153-bedfa4b9cbdd)
- [StockAnalysis: price history](https://stockanalysis.com/stocks/cof/history/) · [statistics](https://stockanalysis.com/stocks/cof/statistics/)
- [FRED DGS10](https://fred.stlouisfed.org/series/DGS10)
- [Trefis, Dec 3 2026](https://www.trefis.com/stock/cof/articles/630895/own-capital-one-its-bad-loan-set-asides-are-shrinking/2026-12-03)
- [Finviz Q3 recap](https://finviz.com/news/405162/capital-ones-discover-payoff-arrives-early-as-669-beat-shows-earnings-power-but-interchange-and-marketing-headwinds-loom)
- [Zacks, Nov 19 2026](https://zacks.com/stock/news/3032659/why-is-capital-one-cof-down-10-8-since-last-earnings-report)
- [The Edge / Reuters on Berkshire Q3 13F](https://theedgemalaysia.com/node/826037)

*This is analysis, not personal investment advice.*
