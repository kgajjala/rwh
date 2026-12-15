# Capital One Financial (COF)

**Schema** kg-investment-analysis v7.0 · **Updated** 2026-12-15 · **Status** Active
**Price** $165.24, Dec 15, 2026 intraday ([Yahoo Finance](https://finance.yahoo.com/quote/COF/)); Dec 14 close $168.14 · **52-wk** ~$165–$259.64 (at the low; −36% from the Jan 6 high)
**Type** Consumer lender + card network · **Stage** Mature, post-merger integration · **Cyclical** Yes · **Competence** Edge · 🔁 No

> **Build note.** This report is still assembled by hand in the v7 front-matter shape. `xbrl.py`, `prices.py` and `build_report.py` have not run (no `report.md` sources yet); `model.py` did: `report/model.json` → `report/model_out.json`. Charts, the XBRL record and the DEF 14A/Form 4 pulls are logged as gaps.

---

## Verdict

**The market is pricing Capital One as if the Discover deal, the network and a 10%-a-year buyback pace add nothing. At $165 the probability-weighted return is 15.2%/yr against the 13% hurdle, even with a 30% Bear for an APR cap. Initiate below $182.**

| | Non-holder | Holder |
|---|---|---|
| Verb | 🟢 **Initiate** (≤ $182) | 🟢 **Add** (≤ $182) |

| PW EV | PW return/yr | Compounding/yr | R/R | Entry | Trim | Avoid | Multiple | Yield | BAIT | Moat | Next |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $308 | 15.2% 🟢 ≥13% | 8.6% | 14.1 ⚠️ flattered | **$182** | $308 | $520 | 1.61× TBV · 7.7× norm. adj EPS | 1.9% | B+T (moderate) | Narrow, widening | 📅 Jan 2027 (cap bill in new Congress; Q4 print late Jan) |

**Breaks if:** a federal APR cap at or below 12% is enacted (Exit), or card 30+ delinquency at Dec 31, 2026 prints above ~4.0%.

## The Call

At $165 the stock trades at 1.61× tangible book ($102.72) and 7.7× normalized adjusted EPS (~$21.6 [Derived]), below the $180 no-growth earnings-power value (EPV at 12%). The market prices **a 47% chance of the Bear**. I assign 30%.

Two things moved the call this month:
- **Regulation raised the Bear.** Democrats take both chambers in January. On Nov 21 the President said of a card-rate cap, "I would do it", and Sen. Warren, in line to chair Senate Banking, said she was ready to pass one ([StockAnalysis/news](https://stockanalysis.com/news/trump-joins-democrats-credit-card-rate-cap/)). I moved 5 points from Bull to Bear (now 20/50/30).
- **The buyback was under-modeled.** Capital One repurchased $7.9B in the first nine months of 2026. That is about $10.5B a year, which retires roughly 10% of the shares a year at today's price. The model had assumed 3.5%. It now assumes 5% in Base and 6% in Bull, still well below the actual pace. At 7.7× earnings, every buyback dollar buys a 13% earnings yield. That is the most under-appreciated part of the case.

Credit is flat, not turning: October card NCO was 4.02% and 30+ delinquency 3.87% ([Oct monthly 8-K](https://www.stocktitan.net/sec-filings/COF/8-k.html)). Compounding at a flat multiple is **8.6%/yr**, and re-rating supplies 47% of the Base return. The break-even Bear is 42% against 30% assigned, so the verb is no longer fragile. The cap is the one risk that can break it, which is why a cap at or below 12% is an Exit, not a scenario.

## What I'd Have To Be Wrong About

| # | Claim | Test (source, date) | If it fails (pre-committed) |
|---|---|---|---|
| 1 | The fall delinquency rise is seasonal, not a credit turn | Domestic card 30+ delinquency ≤ ~4.0% at Dec 31, 2026, and FY2027 card NCO ≤ 6.0% (Q4 2026 release, Jan 2027; 10-K) | Move 10 pts Base→Bear. PW EV $290, 13.8%/yr. Entry falls to $171; buybacks likely slow |
| 2 | Discover earnings power survives the interchange settlement and the 2027 marketing step-up | Synergies at the $2.5B run-rate by Q2 2027 ($1.8B annualized at Q3 2026), and adjusted efficiency ratio ≤ 50% for FY2027 (quarterly releases) | Move 10 pts Bull→Base. PW EV $289, 13.7%/yr. Entry $171 |
| 3 | No binding APR cap or card-routing mandate | No enacted federal APR cap and no Credit Card Competition Act–style routing law by Dec 31, 2027 (Congress.gov). Early read: whether a cap bill clears Senate Banking in Q1 2027 | Any cap 15–18%: move 15 pts Bull→Bear. PW EV $251, 10.7%/yr. **Watch**, Entry $149. A cap ≤ 12% enacted: **Exit** |

## Latest update — 2026-12-15 (bank selloff, cap odds, strategy review)

Scorecard: all three tests **pending**. Test 3 is the one whose odds moved. Full note: [report/updates/2026-12-15.md](report/updates/2026-12-15.md).

- COF fell to a 52-week low during a record 11-day losing streak for bank stocks (KBE −11%; the KBW Bank Index −23% from its August high). It is the worst of the large banks, about −35% from its high. The sector drivers are the Dec 9 Fed hike to 4.00–4.25%, softer credit-financed spending, and worries about AI-driven fraud. COF's extra leg is the cap.
- A review of what management has said since the Discover close is in a new chapter, *What Management Is Building*. It is the source of the buyback change.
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

## What Management Is Building, and What the Price Leaves Out

Fairbank has run one strategy for three decades: build a technology company that happens to be a bank, grow organically, and spend heavily on things that look expensive in the year they are paid for. In 2025 and 2026 he made three acquisitions in its service:
- **Discover** (closed May 2025, $35.3B in stock): a network.
- **Brex** (closed Apr 7, 2026, $5.15B in cash and stock): business payments and spend-management software.
- **Hopper's travel technology and ~150 engineers** (closed April 2026): full ownership of the Capital One Travel platform ([Skift](https://skift.com/2026/04/22/capital-one-closed-acquired-hopper-tech-employees-deal/)).

**The network is the centerpiece.** On the Q3 call he said: "The Discover Network is a rare and valuable asset and the crown jewel of the acquisition... I do not know if I have seen a more scale-sensitive business than this one" ([Q3 2026 call, Oct 20](https://www.fool.com/earnings/call-transcripts/2026/10/20/capital-one-cof-q3-2026-earnings-call-transcript/)). Debit moved onto it in early 2026, and network volume rose 25% to ~$191B in Q3. Credit is next, but slowly: "This is not going to be a big bang thing like you saw on the debit side. But we want to make very clear this is what we're working backwards from." The plan has four parts:
- grow Discover-branded cards;
- originate Capital One cards on the Discover network;
- convert existing Capital One cards;
- invest in global acceptance and the Discover brand.

Venture X and the large co-brands stay on Visa for now ([PaymentsJournal, Jul 22](https://www.paymentsjournal.com/after-moving-debit-cards-to-discover-capital-one-turns-to-credit-card-migration/)).

**Brex is the business-payments ring.** In January Fairbank said that "payments will be the tip of the spear in the transformation of banking," and that Brex would dilute earnings at first but bring "significant accretion over time" ([Q4 2025 call, Jan 22](https://www.fool.com/earnings/call-transcripts/2026/01/22/capital-one-cof-q4-2025-earnings-call-transcript)). By October he described an "add water" phase. Brex now funds at Capital One's cost and receives leads from across the bank. Three things come later: Capital One's marketing machine, Brex's spend tools for Capital One's small-business cardholders, and the travel portal "probably a next year kind of thing." Brex's founder, Pedro Franceschi, said that inside Capital One he can reach R&D and marketing budgets of about $6B each ([TBPN, Jan 22](https://www.tbpndigest.com/story/2026-01-22/brex-ceo-pedro-franceschi-on-the-515b-capital-one-deal-one-plus-one-equals-five)). He described the deal as "one plus one equals five."

**Marketing is framed as investment.** Marketing grows faster than revenue because the growth businesses are marketing-heavy: heavy spenders at the top of the market, Capital One Shopping, and a national bank built without branches. Fairbank: "These businesses take a lot of marketing to build, but are great franchises with lower risk, lower capital, and long-term revenue annuities." He judges them on what he calls "horizontal" returns over a cohort's life, not on the current year.

**What the price leaves out.** At 7.7× normalized earnings and below EPV, the market pays nothing for any of this. Four pieces stand out:
1. **The buyback.** CET1 is 13.8% after $7.9B of 2026 repurchases. Management said Brex "doesn't change the expected pace or magnitude" of buybacks. At $165, the 2026 pace retires about 10% of shares a year. This is the largest unpriced lever, and the only one that needs no new strategy to work.
2. **The end of the Discover "brownout."** Discover card loans were −2.9% year over year in Q3. The back book moves onto Capital One's stack by Q1 2027. Fairbank expects that to "unleash our models, full spectrum underwriting, and spender capabilities." Q3 was the first quarter since the close with new Discover originations up year over year.
3. **Credit cards on the network.** Each Capital One card moved off Visa or Mastercard keeps network economics in-house. It also adds scale to a network that Fairbank says Discover could never fill on its own. Nothing is in the model for this beyond the synergy target.
4. **Resilience.** The book is more spender-heavy and has fewer high-balance revolvers than in 2008. Reserves under CECL are already on balance sheet.

**Where I don't follow management.** The network's economics on credit are not disclosed. Merchant acceptance abroad is a multi-year build, and the interchange settlement takes back roughly the remaining synergies. Marketing returns measured "horizontally" are hard to check from outside. And Fairbank's reply to the cap is a forecast that credit would shrink, not a plan. His view in January was that a cap "would make credit much less available for consumers."

## The Second Debate: credit cycle and regulation

**Credit.** Today's credit is benign:
- Card delinquency ~3.7% at Sep 30, up from ~3.4% in June (seasonal per management) and below a year earlier ([Trefis](https://www.trefis.com/stock/cof/articles/630895/own-capital-one-its-bad-loan-set-asides-are-shrinking/2026-12-03)).
- Total 30+ delinquency 3.41%, down 9 bps year over year ([Zacks](https://zacks.com/stock/news/3032659/why-is-capital-one-cof-down-10-8-since-last-earnings-report)).

The 10-year Treasury is **5.06%** (FRED DGS10, Dec 1). The Fed hiked in September and again on Dec 9, to 4.00–4.25%. October card NCO was 4.02% and 30+ delinquency 3.87%, and Fairbank said on Dec 8 the trend "more looks like a stability rather than continuing improvement", with real wage growth turning negative ([Goldman Sachs conference, Dec 8](https://www.investing.com/news/transcripts/capital-one-at-goldman-sachs-conference-discover-deal-gains-pace-93CH-5074521)). History is a warning: in 2022, the first-hike year, COF lost ~30% versus AXP's ~10%.

**Regulation.** In January the President proposed a one-year 10% APR cap, and the stock fell 6.6% that day ([Finviz](https://finviz.com/news/274215/why-capital-one-cof-stock-is-trading-lower-today)). The odds changed in November. Democrats will hold 56 Senate seats and about 259 House seats in January ([Yahoo News](https://www.yahoo.com/news/politics/article/final-2026-midterm-election-results-democrats-clinch-56-seat-senate-majority-with-peltolas-alaska-win-what-they-can--and-cant--do-next-184618858.html)). The President has said "I would do it." Sen. Warren, the likely Senate Banking chair, plans to introduce a cap in January ([AP via PBS, Dec 13](https://www.pbs.org/newshour/economy/banks-scramble-to-block-a-credit-card-rate-cap-as-washington-eyes-a-crackdown)). Sen. Hawley co-wrote the 10% Sanders bill ([S.381](https://www.congress.gov/bill/119th-congress/senate-bill/381/history)) and had earlier proposed an 18% cap. This is Test 3, and it is now the decisive variable.

*How it could pass.* The House is not the obstacle; the Senate filibuster is. Cloture needs 60 votes, which means all 56 Democrats plus four Republicans. Hawley is one, and a President who campaigns on the cap can supply others. Reconciliation would avoid the filibuster, but under the Byrd rule a rate cap's budget effect is "merely incidental," so I'd expect it to be struck. A must-pass vehicle (appropriations, the debt limit) is the other route. A statute would survive in court: state usury limits are old law, and national-bank rate exportation rests on a statute Congress can amend. A cap by executive order or CFPB rule would not survive, and CFRA judges the President lacks the authority ([CFRA](https://www.cfraresearch.com/insights/proposed-10-credit-card-rate-cap-impact-analysis/)).

*Why it hasn't passed before.* Congress has voted on a card-rate cap twice, and each time the obstacle was the senators who should have been allies, not the filibuster.
- **1991:** The Senate passed a 14% cap with wide bipartisan support after about 30 minutes of debate. The Dow fell 120 points the next day. The Treasury Secretary called the bill "wacky." Within days senators who had voted for it were looking for a way out, and the House slow-tracked it until it died ([CSM, Nov 1991](https://csmonitor.com/1991/1121/21203.html)).
- **2009:** Sanders offered a 15% cap as an amendment to the CARD Act. Democrats then held about 60 seats, and it still got only **33 votes**; Grassley was the only Republican ([Mother Jones](https://www.motherjones.com/politics/2009/05/who-killed-credit-card-interest-rate-cap/)). More than twenty Democrats voted no.
- **2019–2025:** A run of bills got no committee action: the Sanders–Ocasio-Cortez 15% bill (2019), Hawley's 18% bill (2023), and the Sanders–Hawley 10% bill ([S.381](https://www.congress.gov/bill/119th-congress/senate-bill/381/history), 2025).

In 2021–22, with a 50–50 Senate, it never came up. Cloture needed ten Republicans, and none was on offer. Manchin and Sinema would not touch the filibuster, and a cap does not qualify for reconciliation. Banking Chair Sherrod Brown's rate bill was a 36% cap on all consumer loans, which got a hearing and no vote ([Senate Banking, Jul 2021](https://www.banking.senate.gov/newsroom/majority/brown-passing-36-rate-cap-bill-would-protect-americans-from-debt-traps)). Biden never asked for a card cap; his administration pursued a CFPB late-fee rule instead. When Trump asked for a 10% cap in January 2026, Thune and Speaker Johnson both expressed doubt, and nothing moved. On Dec 1, Sen. Cotton argued against price controls at the GOP lunch ([Axios, Dec 2](https://axios.com/2026/12/02/cotton-trump-economics-credit-card-rates)).

*What is different in 2027.* Three things have never lined up before:
- **The arithmetic.** Cloture now needs four Republicans, not ten. Axios names four populists willing to work with Democrats: Hawley, Moreno, Banks and Schmitt.
- **The President.** For the first time he asks for a cap and says he would sign one. In 1991 the White House killed it.
- **The floor.** The Senate majority leader will be a Democrat, Schumer, so floor time is no longer the obstacle.

What has not changed is the 2009 lesson: Democrats are not unified. Card issuers anchor the economies of Virginia (Capital One's home state, with two Democratic senators), Delaware and other states. Every Democrat who defects needs another Republican to replace them, and the lobby's case that a cap shuts off subprime credit lands hardest on moderates. The 1991 lesson also applies: a sharp market reaction can reverse a Senate vote within days.

The history shifts the odds within the "passes" outcomes more than it shifts the odds of passage. A permanent 10% cap has never come close, even with 60 Democrats. A time-limited 10% cap matching Trump's own proposal, or a higher compromise, is what a deal between a populist President and 60 senators would most likely produce. I moved 5 points from permanent caps (D, E) to the temporary and compromise outcomes (B, C).

*What a cap costs, and who pays.* APRs are risk prices. Revolving credit for near-prime and subprime borrowers is profitable only because the rate covers losses of 6–10% a year on those accounts. A cap below that line does not lower their rate. It ends their credit.
- **At 10%:** The Vanderbilt study finds every FICO tier below 780 loses money before cost cuts, about −5% ROA at 600 ([Vanderbilt Policy Accelerator, 2025](https://cdn.vanderbilt.edu/vu-URL/wp-content/uploads/sites/412/2025/10/01144344/Capping-Credit-Card-Rates.pdf)). Issuers covering ~75% of the market told the ABA they would close or sharply cut 74–85% of open accounts, 137–159 million cardholders ([ABA, Jan 2026](https://www.aba.com/news-research/analysis-guides/impact-of-credit-card-interest-rate-cap)). That figure is issuer-supplied and disputed. Even Vanderbilt, the cap's main academic support, expects lending below FICO 600 to fall.
- **At 15–18%:** Vanderbilt finds every tier stays profitable at 18% and expects no fall in lending volumes at 15% or 18%. The cost there is mostly rewards and promotional pricing, not access.
- **The macro feedback** [Estimate]: US revolving credit is about $1.3T. If a 10% cap removed $200–300B of near-prime and subprime borrowing capacity over a year or two, and half of it had funded spending, consumer spending would fall about 0.5–0.8% (~$100–150B). That is a 0.3–0.5% hit to GDP, enough to turn slow growth into a mild recession. Fairbank's warning in January, that a cap "would make credit much less available for consumers up and down the credit spectrum," is self-interested but points the same way ([Bloomberg Law, Jan 22](https://news.bloomberglaw.com/banking-law/capital-one-ceo-says-capping-card-rates-threatens-recession)).

*Thomas Sowell's view.* Sowell has made this argument for decades. In his framing, an interest rate is a price for risk, and capping it does not remove the risk. It removes the lender.
- In a 2007 column he wrote that "prices convey a reality that is not subject to political control." He warned that rate caps sold as protection against predatory lending would quickly cut credit to low-income borrowers and push some toward illegal loan sharks ([Priceless Politics, Part III](https://www.creators.com/read/thomas-sowell/02/07/priceless-politics-part-iii)).
- In 2014 he grouped rate caps with rent control and minimum wages: price controls whose costs fall on the people they are meant to help. He argued that annualized rates on short loans overstate the real cost, and that caps leave poor borrowers with even fewer options ([Predatory Journalism, Oct 2014](https://www.creators.com/read/thomas-sowell/10/14/predatory-journalism)).
- In *Basic Economics* (chapter "Investment") he argues that ceilings shut higher-risk borrowers out of legal credit, and that treating high rates in poor neighborhoods as greed drives out the lenders who serve them.

His prediction matches the Vanderbilt and ABA numbers above. The disagreement is over size, from Vanderbilt's "some reduction below FICO 600" to the ABA's 159 million cards. For Capital One, Sowell's point cuts both ways. It is the best argument the industry has against a cap. But if a cap passes anyway, the borrowers he says get shut out are disproportionately Capital One's.

This cost is the strongest argument against passage, and the one most likely to move moderate Democrats. It is the same dynamic that reversed the Senate within days in 1991, and it is why a permanent 10% cap carries the lowest odds here. A cap at 15–18%, which avoids most of the access cost, is politically easier for the same reason. The argument was already part of the odds above, so it does not move them further. It does change what a cap means for Capital One:
- **Capital One is more exposed than its large peers.** Subprime (FICO below 660) was about 32% of its card loans against ~14% at JPMorgan and ~20% at Discover in the FY2023 filings ([American Economic Liberties Project, citing the 10-Ks](https://www.economicliberties.us/wp-content/uploads/2024/03/2024-03-20-Capital-One-Discover-Brief-post-design-FINAL.pdf)). American Express lends mainly to prime spenders and earns most of its revenue from fees and interchange. A 10% cap would hit Capital One's mix hardest: the accounts that close are disproportionately its own.
- **The second-order hit is volume.** Subprime closures plus a spending slowdown would cut purchase volume, interchange and Discover network volume together. The recession that follows would raise losses on the prime book that survives.
- **There is a partial offset.** Losses on the closed accounts disappear, reserves release, and capital that backed subprime receivables could be bought back. Under a 15–18% cap that reshaping is gradual and manageable. That is why scenario D is a value reset to ~$160, not a collapse.

*Does the President mean it?* The skeptical reading is that the cap is a headline. The evidence for it is strong:
- In 2026, with his own party running both chambers, he asked for a cap in January and again at Davos, and nothing moved. Thune and Speaker Johnson said they doubted it, and he did not press them.
- His call for the Credit Card Competition Act the same month also went nowhere.
- Bank CEOs have direct access to him.
- In 1991 it was a Republican White House that killed a cap the Senate had passed.
- A Democratic bill gives him a choice he did not have in 2026: sign a win for Warren, or veto it and blame the banks. A veto is sustained unless 67 senators vote to override.

The case against the skeptical reading is that he has repeated the idea since 2024, most recently after his party's midterm losses. A one-year cap is a cheap affordability win going into 2028. I give the skeptical reading partial weight and moved the base odds of no cap from 50% to 55%.

| Odds set | No cap (A) | Any cap (B–E) | Value/share | Return/yr at $165 | Double in 3 yrs | Double in 5 yrs |
|---|---|---|---|---|---|---|
| Before this review | 50% | 50% | $295 | 14.2% | 17% | 59% |
| **Base (now)** | **55%** | **45%** | **$302** | **14.8%** | **18%** | **62%** |
| Senate harder to clear (no-cap 60%) | 60% | 40% | $309 | 15.3% | 19% | 65% |
| President may not sign (signs 80% of compromises, 60% of hard caps) | 66% | 34% | $314 | 15.7% | 21% | 68% |
| Both (Karthik's view) | 70% | 30% | $320 | 16.1% | 22% | 71% |

*Values use the scenario values in the table above. The doubling odds are [Estimate].*

The verdict does not depend on which view is right. Every row clears the 13% hurdle. The skeptical view mainly removes the left tail: a permanent cap (D or E) falls from 12% to 7%.

*What each outcome does to Capital One* [Estimate, calibrated to Morgan Stanley's 2027 EPS estimates for COF: −16% at a 25% cap and −54% at 20% before cost offsets, −8% and −27% after]:

| Scenario | Odds | Card economics | Credit and volume | Network and Brex | EPS vs. no cap | Value/share 2031 |
|---|---|---|---|---|---|---|
| A. Nothing passes by end-2028 | 55% | Unchanged | Unchanged | Unchanged | — | ~$350 (Bull/Base/credit-Bear mix) |
| B. Compromise: cap ≥ 24% or limited to new accounts, or fee and disclosure rules instead | 21% | Yield −1 to −2 pts on the highest-APR balances | Some subprime line cuts | No effect | −5 to −15% | ~$290 |
| C. One-year 10% cap on new balances, then sunset | 12% | New-balance yields reset for a year; back book grandfathered | Sharp subprime origination halt; purchase volume −5–10% | Network volume dips; Brex untouched (business cards are outside consumer-credit caps) | ~−40% for one year | ~$270 (one lost year plus extension risk) |
| D. Permanent cap at 15–18% | 8% | Card NII −20–30%; rewards and marketing cut; annual fees rise | Below-660 FICO originations mostly stop; losses fall | Fewer accounts on Discover rails; Brex and debit become a bigger share | −35 to −50% after offsets | ~$160 |
| E. Permanent cap at 10% | 4% | Revolving lending economics broken | Card book shrinks toward prime transactors | Network scale thesis set back years | −60 to −80% | ~$95 (near tangible book) |

These odds weight to about **$302 a share**, against $308 from the three-case model. The difference is the explicit 4% on scenario E, which the model leaves to the Exit trigger. At $165 that is **14.8%/yr**, above the hurdle. The cap is priced, but not as a certainty. The tells, in order, are:
- the bill text: level, sunset, new versus existing balances;
- the number of Republican co-sponsors (four are needed);
- whether Sen. Thune grants floor time or the cap rides a must-pass bill;
- a Senate Banking markup date.

## Management, Capital Allocation and Incentives

**Who runs it.** Richard Fairbank co-founded the company and has been CEO for three decades. His record:
- Data-driven underwriting through the 2008 and 2020 cycles.
- Deposit-franchise M&A (ING Direct 2012).
- Two transformative deals in 12 months: Discover ($35.3B, all stock, May 2025) and Brex ($5.15B, 2026).

**Capital return.** Buybacks of $2.6B in Q3 and $7.9B year to date under the $16B authorization of October 2025 ([TipRanks/TheFly](https://www.tipranks.com/news/the-fly/capital-one-authorizes-repurchase-of-up-to-16b-of-shares-thefly)), plus a $3.20 dividend. Repurchasing at ~1.8–2.0× TBV is why TBV/share fell 2% to $102.72 in Q3; it also reflects Discover intangible amortization ([Investing.com](https://www.investing.com/news/company-news/capital-one-q3-2026-slides-credit-trends-improve-nim-rises-40bps-93CH-4961336)).

**Grades (committed before valuation):**
- Management: A−. Strong operator and underwriter; risk is empire-building, with two integrations at once.
- Capital allocation: B+.
- **Gap:** DEF 14A incentive metrics not pulled [link pending].

## Valuation and Model Assumptions

**Method:** each case's terminal P/E comes from justified P/TBV = (ROTE − g) ÷ (r − g) (per `valuation.md` §6) and is applied to FY2031 EPS, which carries the case's buyback. Inputs:
- Adjusted ROTE (Q3 GAAP ROTE was 21.1%; quarterly GAAP ROTE ran 18.8 → 9.7 → 12.2 → 18.0 → 21.1% from Q3'25 to Q3'26).
- r = **12%**, above the skill's 10–11% cyclical band. COF's own history (~9–10× P/E on ~20% ROTE) implies the market charges card lenders ~12.5%, and 11% would value every case above anything COF has sustained. This is a flagged deviation.
- Cyclical = Yes: terminal ROTEs are through-cycle levels, not 2026's benign credit.

| Case | Prob | Terminal adj. ROTE | TBV/sh 2031 | Justified P/TBV | FY2031 EPS × P/E | Value | Return/yr | Implied g | Tier |
|---|---|---|---|---|---|---|---|---|---|
| 🐂 Bull | 20% | 25% (synergies + network, card NCO ~5%, no cap; buybacks 6%/yr) | — | — | $41.07 × 12.7 | **$520** | 27.7% | 3.8% | Plausible |
| 📊 Base | 50% | 21% (synergies net of interchange cut + marketing; buybacks 5%/yr) | — | — | $29.77 × 10.9 | **$324** | 16.4% | 2.6% | Probable |
| 🐻 Bear | 30% | 14% (2027–28 credit cycle with card NCO 7%+, plus an APR cap in the 15–18% range or an interchange reset) | $113 (2%/yr) | 1.24× | $15.88 × 8.8 | **$140** | −1.3% | 0.6% | Probable |
| Priced-in (12%) | — | — | — | — | $24.52 × 10.9 | $267 | 12.0% | — | EPS +2.6%/yr, below Base |
| Hurdle (13%) | — | — | — | — | $25.66 × 10.9 | $279 | 13.0% | — | EPS +3.5%/yr vs Base +6.7% |

Return = price change to the 2031 value plus the 1.94% yield at $165.24. Bull and Base are valued on FY2031 EPS × P/E; the justified-P/TBV columns no longer apply once buybacks above book shrink TBV/share. At 12% cost of equity, buybacks at ~8× earnings are value-neutral to slightly accretive. The gain in PW EV comes from deploying capital the earlier model left idle. A cap at or below 12% is not a scenario here; it is the Exit trigger in Test 3, because it would take terminal ROTE below the Bear's 14%. Source: `report/model_out.json`. Competence = Edge: credit-cycle timing and regulation are the parts not judged with confidence.

**Return math**

| Row | Result |
|---|---|
| PW return vs hurdle | 15.2% 🟢 ≥13% (PW EV $308, Bull 20 / Base 50 / Bear 30). Entry $182. 10-yr UST 5.06%, a spread of ~7.9 pts to the hurdle |
| Compounding at a flat multiple | 8.6%/yr (6.7% EPS growth, of which ~5 pts is buybacks, + 1.9% yield). Re-rating supplies 47% of the Base return (<50%) |
| Optionality | None (Brex is inside the Bull) |
| Price-implied expectations | The price assumes EPS of $24.5 in 2031 (+2.6%/yr) at 10.9×, which is less than the buyback alone delivers. The price-implied Bear probability is 47% |
| EPV floor | $180/share (normalized $21.6 ÷ 12%). The price is 8% below EPV, so the market pays nothing for growth. The Bear ($140) sits below EPV because it names damage: a credit reset plus regulation cutting ROTE to 14% |
| Base rate | The Bull's 6% nominal (~3–4% real) revenue growth sits below the ≥5% real line that ~27% of >$50B companies clear: plausible |
| Terminal-growth check | Implied g of 3.8% / 2.6% / 0.6%, all below the 5.06% risk-free rate ✅ |
| Break-even Bear odds | **42%** at 13%, against 30% assigned. Not fragile |
| Year ten | Still growing at card-loan growth plus network share. The multiple does not do the work in Base |
| R/R | 14.1, mechanically flattered: the far-away Bull, and a Bear that excludes a ≤12% cap. The cleaner read is Bear −15% vs Base +96% |

## Premortem (five years, zero return)

1. A 2027–28 consumer-credit downturn after the Fed hikes. Discover's back book and higher-APR borrowers drive card NCO above 7%, and reserve builds erase two years of earnings.
2. Regulation: an APR cap or a routing mandate, on top of the settlement's interchange cut.
3. A marketing arms race with JPM/AXP turns the synergies into customer acquisition, not ROTE.
4. Buybacks well above TBV plus Brex integration leave TBV/share flat.

## Final Words

Capital One is below EPV and inside the Initiate zone (≤ $182). It got there because the regulatory odds moved, not because the franchise weakened, and the price ignores a buyback that by itself delivers more per-share growth than the market implies. The edge is behavioral and technical (BAIT **B + T**, moderate): a record bank-stock losing streak and tax-loss season, against credit that is flat.

Two events in January decide it:
- Whether a cap bill moves in the new Senate Banking Committee. A bill marked up at 10% pushes the Bear toward 45% and Entry toward $149.
- The Q4 print. If delinquency breaks above ~4%, Entry drops to ~$171 and buybacks likely slow.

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
