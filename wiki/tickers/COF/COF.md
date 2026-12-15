# Capital One Financial (COF)

**Schema** kg-investment-analysis v7.0 · **Updated** 2026-12-15 · **Status** Active
**Price** $168.14, Dec 14, 2026 close ([Yahoo Finance](https://finance.yahoo.com/quote/COF/history/)) · **52-wk** ~$168.10–$259.64 (at the low; −35% from the Jan 6 high)
**Type** Consumer lender + card network · **Stage** Mature, post-merger integration · **Cyclical** Yes · **Competence** Edge · 🔁 No

> **Build note.** This report is still assembled by hand in the v7 front-matter shape. `xbrl.py`, `prices.py` and `build_report.py` have not run (no `report.md` sources yet); `model.py` did: `report/model.json` → `report/model_out.json`. Charts, the XBRL record and the DEF 14A/Form 4 pulls are logged as gaps.

---

## Verdict

**The price fell to the hurdle line, but the odds of a binding APR cap rose by about as much. At $168 the probability-weighted return is 12.9%/yr, a hair under 13%: still Watch, with Entry now $167.**

| | Non-holder | Holder |
|---|---|---|
| Verb | 🟡 **Watch** (Initiate ≤ $167) | 🟡 **Hold** |

| PW EV | PW return/yr | Compounding/yr | R/R | Entry | Trim | Avoid | Multiple | Yield | BAIT | Moat | Next |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $283 | 12.9% 🔴 <13% | 6.9% | 10.3 ⚠️ flattered | **$167** | $283 | $456 | 1.64× TBV · 7.8× norm. adj EPS | 1.9% | B+T (moderate) | Narrow, widening | 📅 Mid-Jan 2027 (new Congress; Q4 print late Jan) |

**Breaks if:** a federal APR cap at or below 12% is enacted (Exit), or card 30+ delinquency at Dec 31, 2026 prints above ~4.0%.

## The Call

At $168 the stock trades at 1.64× tangible book ($102.72) and 7.8× normalized adjusted EPS (~$21.6 [Derived]), below the $180 no-growth earnings-power value (EPV at 12%). The market now prices **a 35% chance of the Bear**, up from 24% two weeks ago.

What moved is regulation, not credit:
- Democrats take both chambers in January. On Nov 21 the President said of a card-rate cap, "I would do it", and Sen. Warren, in line to chair Senate Banking, said she was ready to pass one ([StockAnalysis/news, Nov 21](https://stockanalysis.com/news/trump-joins-democrats-credit-card-rate-cap/)). I moved 5 points from Bull to Bear (now 20/50/30).
- Credit is flat, not turning: October card NCO 4.02%, 30+ delinquency 3.87% ([Oct monthly 8-K](https://www.stocktitan.net/sec-filings/COF/8-k.html)), and Fairbank called it "stability rather than continuing improvement" on Dec 8.

The break-even Bear is 29% against 30% assigned, so the verb is **probability-fragile** and sits at the line. Half of the Base return is re-rating (51%), which is why this stays a Watch rather than an Initiate at $168 even though the gap is a tenth of a point. The cap is the variable now; the Q4 print is second.

## What I'd Have To Be Wrong About

| # | Claim | Test (source, date) | If it fails (pre-committed) |
|---|---|---|---|
| 1 | The fall delinquency rise is seasonal, not a credit turn | Domestic card 30+ delinquency ≤ ~4.0% at Dec 31, 2026, and FY2027 card NCO ≤ 6.0% (Q4 2026 release, Jan 2027; 10-K) | Move 10 pts Base→Bear. PW EV $267, 11.6%/yr. **Hold / Watch**; Entry falls to $158 |
| 2 | Discover earnings power survives the interchange settlement and the 2027 marketing step-up | Synergies at the $2.5B run-rate by Q2 2027 (a Dec 8 write-up cites ~$2.5B annualized against the $2.8B target, but also a conflicting 1.8; confirm in the Q4 release), and adjusted efficiency ratio ≤ 50% for FY2027 (quarterly releases) | Move 10 pts Bull→Base. PW EV $267, 11.6%/yr. Entry $158 |
| 3 | No binding APR cap or card-routing mandate | No enacted federal APR cap and no Credit Card Competition Act–style routing law by Dec 31, 2027 (Congress.gov). Early read: whether a cap bill clears Senate Banking in Q1 2027 | Any cap 15–18%: move 15 pts Bull→Bear. PW EV $236, 8.9%/yr. **Watch**, Entry $139. A cap ≤ 12% enacted: **Exit** |

## Latest update — 2026-12-15 (bank selloff, rate-cap odds)

Scorecard: all three tests **pending**. Test 3 is the one whose odds moved. Full note: [report/updates/2026-12-15.md](report/updates/2026-12-15.md).

- COF fell 8.8% since Dec 2, to a 52-week low, during a record 11-day losing streak for bank stocks (KBE −11%, the KBW Bank Index −23% from its August high: a bear market). COF is the worst of the large banks, about −35% from its high.
- The sector drivers are the Dec 9 Fed hike to 4.00–4.25%, softer credit-financed spending, and worries about AI-driven fraud and encryption risk. COF's extra leg is the cap.
- Insiders sold ~$67M over 12 months with no buys; Fairbank sold ~$26M in late Oct–early Nov near $200 ([Finexus, Dec 14](https://api.finexus.net/api/news/earnings/137219/html)). Context only.

Earlier: [2026-12-03 initiation](changelog.md) (PW EV $299, 11.9%/yr at $184.31).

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

The 10-year Treasury is **5.06%** (FRED DGS10, Dec 1). The Fed hiked in September and again on Dec 9, to 4.00–4.25%. October card NCO was 4.02% and 30+ delinquency 3.87%, and Fairbank said on Dec 8 the trend "more looks like a stability rather than continuing improvement", with real wage growth turning negative ([Goldman Sachs conference, Dec 8](https://www.investing.com/news/transcripts/capital-one-at-goldman-sachs-conference-discover-deal-gains-pace-93CH-5074521)). History is a warning: in 2022, the first-hike year, COF lost ~30% versus AXP's ~10%.

**Regulation.** In January the President proposed a one-year 10% APR cap. The stock fell 6.6% that day ([Finviz](https://finviz.com/news/274215/why-capital-one-cof-stock-is-trading-lower-today)). Average card APR is ~21%, so a binding cap would roughly halve lending margin. The odds changed in November: Democrats won both chambers, the President said he would work with them on a cap, and Sen. Warren, the likely Senate Banking chair, said she was ready to pass one. No bill has passed. A cap still needs 60 Senate votes or a reconciliation path, and the bank lobby argues it would cut credit to riskier borrowers. This is Test 3, and it is now the decisive variable.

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
| 🐂 Bull | 20% | 25% (synergies + network, card NCO ~5%, no cap) | $144 (7%/yr) | 3.17× | $36.02 × 12.7 | **$456** | 24.0% | 3.8% | Plausible |
| 📊 Base | 50% | 21% (synergies net of interchange cut + marketing) | $131 (5%/yr) | 2.29× | $27.53 × 10.9 | **$300** | 14.2% | 2.6% | Probable |
| 🐻 Bear | 30% | 14% (2027–28 credit cycle with card NCO 7%+, plus an APR cap in the 15–18% range or an interchange reset) | $113 (2%/yr) | 1.24× | $15.88 × 8.8 | **$140** | −1.7% | 0.6% | Probable |
| Priced-in (12%) | — | — | — | — | $24.99 × 10.9 | $272 | 12.0% | — | EPS +3.0%/yr, below Base |
| Hurdle (13%) | — | — | — | — | $26.15 × 10.9 | $285 | 13.0% | — | EPS +3.9%/yr vs Base +5.0% |

Return = price change to the 2031 value plus the 1.90% yield at $168.14. A cap at or below 12% is not a scenario here; it is the Exit trigger in Test 3, because it would take terminal ROTE below the Bear's 14%. Source: `report/model_out.json`. Competence = Edge: credit-cycle timing and regulation are the parts not judged with confidence.

**Return math**

| Row | Result |
|---|---|
| PW return vs hurdle | 12.9% 🔴 <13% (PW EV $283, Bull 20 / Base 50 / Bear 30). Entry $167. 10-yr UST 5.06%, a spread of ~7.9 pts to the hurdle |
| Compounding at a flat multiple | 6.9%/yr (5.0% EPS/TBV growth + 1.9% yield). Re-rating supplies 51% of the Base return: half the return is the multiple recovering, so the thesis is re-rating-heavy |
| Optionality | None (Brex is inside the Bull) |
| Price-implied expectations | The price assumes EPS of $25.0 in 2031 (+3.0%/yr) at 10.9×, below Base. The price-implied Bear probability is 35% |
| EPV floor | $180/share (normalized $21.6 ÷ 12%). The price is 7% below EPV, so the market pays nothing for growth. The Bear ($140) sits below EPV because it names damage: a credit reset plus regulation cutting ROTE to 14% |
| Base rate | The Bull's 6% nominal (~3–4% real) revenue growth sits below the ≥5% real line that ~27% of >$50B companies clear: plausible |
| Terminal-growth check | Implied g of 3.8% / 2.6% / 0.6%, all below the 5.06% risk-free rate ✅ |
| Break-even Bear odds | **29%** at 13%, against 30% assigned. ⚠️ **Probability-fragile** |
| Year ten | Still growing at card-loan growth plus network share. The multiple does not do the work in Base |
| R/R | 10.3, mechanically flattered: the far-away Bull, and a Bear that excludes a ≤12% cap. The cleaner read is Bear −17% vs Base +78% |

## Premortem (five years, zero return)

1. A 2027–28 consumer-credit downturn after the Fed hikes. Discover's back book and higher-APR borrowers drive card NCO above 7%, and reserve builds erase two years of earnings.
2. Regulation: an APR cap or a routing mandate, on top of the settlement's interchange cut.
3. A marketing arms race with JPM/AXP turns the synergies into customer acquisition, not ROTE.
4. Buybacks well above TBV plus Brex integration leave TBV/share flat.

## Final Words

Capital One is now below EPV, and the price sits at the edge of the Initiate zone (≤ $167). It got there because the regulatory odds moved, not because the franchise weakened. The edge is behavioral and technical (BAIT **B + T**, moderate): a record bank-stock losing streak and tax-loss season, against credit that is flat.

Two events in January decide it:
- Whether a cap bill moves in the new Senate Banking Committee. A bill marked up at 10% pushes the Bear toward 40% and Entry toward $158.
- The Q4 print. If delinquency holds at or below ~4%, the verb flips to Initiate at today's price. If it breaks above, Entry drops to ~$158.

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
- ✅ ~~Fed meeting Dec 8–9~~ (hiked to 4.00–4.25%).
- New Congress seated Jan 2027; any APR-cap bill in Senate Banking (Test 3).
- Q4 2026 print, late Jan 2027 (Test 1).
- Discover back-book conversion, Q1 2027.
- 2027 marketing guidance.

**Sentiment**
- Consensus Buy (24 analysts), average target ~$255 ([StockAnalysis](https://stockanalysis.com/stocks/cof/statistics/)).
- Short interest 1.5% of float (not elevated).
- Berkshire cut its stake 58% in Q2 and 62% in Q3 to 1.15M shares. Third Point added in Q2. Context, not thesis.
- Insiders: ~$67M sold over 12 months, no buys; Fairbank ~$26M in late Oct–early Nov ([Finexus, Dec 14](https://api.finexus.net/api/news/earnings/137219/html)). Form 4 XML not pulled [link pending].
- Sector: KBE fell 11 straight sessions through Dec 14, a record (prior record 8) ([Bespoke, Dec 14](https://www.bespokepremium.com/interactive/posts/think-big-blog/the-banks-spinal-tap-streak-this-one-goes-to-11)).

## Sources
- [Capital One Q3 2026 earnings release (8-K Ex. 99.1)](https://www.sec.gov/Archives/edgar/data/0000927628/000092762826000142/ex991q32026earningsrelease.htm)
- [Capital One Q3 2026 results deck](https://investor.capitalone.com/static-files/36a3bfb0-0fb4-4a31-b153-bedfa4b9cbdd)
- [StockAnalysis: price history](https://stockanalysis.com/stocks/cof/history/) · [statistics](https://stockanalysis.com/stocks/cof/statistics/)
- [FRED DGS10](https://fred.stlouisfed.org/series/DGS10)
- [Trefis, Dec 3 2026](https://www.trefis.com/stock/cof/articles/630895/own-capital-one-its-bad-loan-set-asides-are-shrinking/2026-12-03)
- [Finviz Q3 recap](https://finviz.com/news/405162/capital-ones-discover-payoff-arrives-early-as-669-beat-shows-earnings-power-but-interchange-and-marketing-headwinds-loom)
- [Zacks, Nov 19 2026](https://zacks.com/stock/news/3032659/why-is-capital-one-cof-down-10-8-since-last-earnings-report)
- [The Edge / Reuters on Berkshire Q3 13F](https://theedgemalaysia.com/node/826037)
- [Capital One October 2026 monthly credit metrics (8-K, Nov 13)](https://www.stocktitan.net/sec-filings/COF/8-k.html)
- [Fairbank at the Goldman Sachs U.S. Financial Services Conference, Dec 8 2026](https://www.investing.com/news/transcripts/capital-one-at-goldman-sachs-conference-discover-deal-gains-pace-93CH-5074521)
- [Trump and Warren on a card-rate cap, Nov 21 2026](https://stockanalysis.com/news/trump-joins-democrats-credit-card-rate-cap/)
- [Yahoo Finance COF history](https://finance.yahoo.com/quote/COF/history/)

*This is analysis, not personal investment advice.*
