::toc

::updates

On April 29, 2026, after the close, Microsoft reported a good quarter and said something that mattered more: it would spend about $190 billion on capital equipment in calendar 2026, far above what the Street had modelled. The stock closed that day at $424.46 and at $407.78 the next. Through June it fell further on the same worry (what is all that capital for, and who pays for it?) and reached $352.83 on June 25, 17% below the pre-print close. A month later Microsoft reported fiscal fourth-quarter results with Azure up 43%, and the stock rose 15.5% in one day, from $390.54 to $451.10. After a second strong quarter on October 28 it closed at $555.80 on November 4, 58% above the low, and has since slipped to [[price]].

Over the whole period a dollar put into Microsoft the day before the capex guide, with dividends reinvested, is worth about $1.17. The same dollar is worth $1.03 in the S&P 500 and 79 cents in Alphabet, the other large cloud and model company.

::chart tr_capex

The business did what the bulls asked. Revenue grew 18% for the year and Azure passed $100 billion. What it also did was ask for much more capital, and on October 29 it went to the bond market. That leaves two questions, and I think the market has only answered the first. Is demand real? Yes, and the evidence got stronger. Is it still a good price for what it costs to meet that demand? That is the stock.

This piece starts with the two segments Microsoft now reports. It then takes the debate that decides the stock, whether capex of $116 billion a year and rising earns the returns that built the franchise, from management's words and the numbers. A second chapter looks at the backlog and its largest counterparty, OpenAI. After that come management, capital allocation and incentives, then valuation. The last question is the one every chapter feeds: at [[price]], does Microsoft pay 13% a year?

## Business Overview {#overview}

Since July Microsoft has reported two segments instead of three.

- **Agents and Infra** is the cloud and the work software together: Azure (consumption of compute, storage, databases, AI models and agents), Microsoft 365 cloud (Office, Teams, security, GitHub and the Copilot seat and usage products), licensing, Dynamics and LinkedIn's business products, and consulting and support. It is 81% of revenue and 88% of operating income.
- **Devices and Consumer** is everything sold to households and the PC channel: Windows licensing to PC makers, Surface, XBOX content, hardware and Game Pass, and Bing and LinkedIn's advertising. It is where the company is shrinking, but it earns a 30% margin and about $19 billion a year.

::table segments

::chart mix

Three accounting points matter before the debate.

First, **the re-cut changed what Azure means.** Microsoft's September 2 8-K moved GitHub cloud, developer services and Security Copilot out of Azure and into Microsoft 365 cloud, and Healthcare cloud into Industry solutions. The new Azure number is purely metered consumption, and it grew 40% in FY2026 against 41% before the move. I use the new structure everywhere.

Second, **reported earnings include two investment gains that I strip out.** GAAP EPS of $17.95 for FY2026 includes a $6.5 billion net gain on OpenAI (mostly a dilution gain from OpenAI's recapitalization), and the $17.28 non-GAAP figure removes it but keeps a $3.2 billion gain on Anthropic in the fourth quarter. My base-year EPS of [[Base.eps0]] removes both and uses the forward interest run-rate, because neither gain will repeat.

Third, **capex is reported two ways.** Cash additions to property and equipment ($39.4 billion last quarter) exclude finance leases; the "capital expenditures" Microsoft quotes ($45.2 billion) count finance leases when they commence. Starting in FY2027 datacenter and office lives go from 15 to 25 years, which moves some future leases from finance to operating and trims reported capex by about $15 billion for calendar 2026 without changing the spending. When I compare capex with revenue I use cash additions, because they are in the cash flow statement.

## The Capex Question: Utility or Compounder? {#debate}

Where things stand, per unit:

::table drivers

The last two rows are the debate in two numbers. Microsoft's capital intensity has gone from 12% of revenue in FY2021 to 35% last year while headcount fell 2%, and each dollar of net property and equipment now supports $1.28 of revenue against $2.96 four years ago. The company also still earns a 25% return on the capital it has invested. The question is which direction the 25% is heading, and why.

### Management's narrative

Management's case is that the spending is flexible, the demand is broad, and the efficiency gains are real. Hood, answering Bernstein on the July call, argued that most of the capex can be slowed if it has to be:

> "...a lot of the expense, especially you see it in CapEx, you've seen our CapEx really pivot toward what I would call and do call short-lived assets, which really, that's CPUs and GPUs that have relatively shorter lead times. And so, if the demand environment changes, you just slow down what is, in fact, the largest component and the driver of COGS. The investment into land and data center builds is actually quite flexible."
> — Amy Hood, CFO, Q4 FY2026 earnings call, July 29, 2026 ([transcript](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptFY26Q4.docx))

Nadella, asked at Ignite whether an "AI winter" was setting in, gave the long-run view and conceded the short-run risk:

> "There are constraints. Whether they're power constraints, supply constraints, or things that happen overbuild, underbuild, all of them can be happening simultaneously. That's the other challenge. I'm overbuilt in places. Underbuilt in places. The question for us is stay steady..."
> — Satya Nadella, Chairman and CEO, Ignite investor Q&A, November 17, 2026 ([transcript](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/Nadella_Ignite))

And Hood, at Goldman's conference seven weeks before the bond, set the test for outside capital:

> "For us, it's always been about, you know, if we need it and the ROIC is very high, that makes good sense, then we'd be happy to go to the debt market."
> — Amy Hood, Goldman Sachs Communacopia, September 9, 2026 ([transcript](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/Goldman_Hood_Transcript))

The evidence for this view improved. Azure grew 48% in the September quarter even though third-party capacity arrived late, because engineers freed capacity inside the existing fleet; Hood repeated that "customer demand continues to exceed available supply". Operating margin was 49.8%. Commercial bookings excluding OpenAI grew 18% in Q4. Management also tied free cash flow to its word: it expects to remain free cash flow positive in FY2027, and the first quarter delivered $18.6 billion.

### Poking holes in it

**The first hole is that the return on the capital is already falling, and by my arithmetic not slowly.** Incremental return on invested capital over three years was 15–17% in each of the last three years (Appendix), against a company ROIC of 25%. New dollars earn less than old dollars. With about 100% of after-tax operating profit reinvested, that math implies growth near 17% a year, which is what Microsoft is delivering; the point is that the growth is being bought at a lower price. Free cash flow, the thing the owner actually receives, fell 6% in FY2026 on 18% revenue growth, and its margin has gone from 33% to 20% in five years.

**The second hole is that "short-lived" is only part of the commitment.** Hood is right that GPUs and CPUs (about three-quarters of capex) can be slowed. But the FY2026 annual report discloses $329.1 billion of datacenter leases signed and not yet started, to begin between FY2027 and FY2033 for terms of up to 20 years, some of them conditional. That is nearly four times the $88.5 billion of lease liabilities already on the balance sheet. It is the bill for the long-lived assets Hood calls flexible, and it does not appear in capex until each lease commences.

::table funding

**The third hole is that the company has started to borrow while most of its cash flow goes to capex.** Free cash flow of $67 billion covered $48.7 billion of dividends and buybacks in FY2026 with room to spare, but the September quarter paid $4.85 billion of debt on top of $11.1 billion of returns, and cash and short-term investments fell $12 billion. Then came $25 billion of notes at an average coupon near 5.6%, the first large dollar bond since 2017 according to press reports. I do not read this as distress. The company has a top-rated balance sheet and net debt of about 0.3 times EBITDA including leases. I read it as the first time in years that the company has gone to the bond market for growth capital, which is a different company from the one that returned 68% of free cash flow for six years.

**The fourth hole is that the accounting is helping in a year when the margin is being tested.** D&A and other grew 31% in FY2026 against 18% revenue growth, and the gap will widen as FY2026's $116 billion of additions depreciate. Extending datacenter lives to 25 years offsets some of it; management says the FY2027 effect is "minimal", so I take them at their word, but a longer life lowers the hurdle every future dollar of capex has to clear. The company guides margin to fall by less than a point, and Q1 delivered 49.8% because, in Hood's account, platform efficiency gains did the work.

**The fifth hole is Azure's own margin.** Microsoft Cloud gross margin was 66% in FY2026 and is guided to about 65%, "down year-over-year", because mix is shifting to Azure. Nvidia and the memory makers take a growing share of every capex dollar ("higher memory and storage costs", in Hood's words), and management is raising prices to cover it; that works while demand exceeds supply, which is the condition that ends.

Here is what one unit of new capacity would earn under different assumptions. The columns are illustrations, not forecasts.

::table unit

The table is the whole debate in one row. If a hundred dollars of new capacity supports $60 of revenue a year and the costs I assume, it earns about 20% after tax, which is what Microsoft earns today. At $40 of revenue it earns 10%, which is what a utility earns, and the company's margin falls to the high 30s. The record says revenue per dollar of net property is trending toward the weak column. Hood's Q1 comment that revenue benefited from "higher token pricing than we expected" cuts both ways: it is a gift this year and the first thing to reverse in a glut.

Where I come out: management is right that the franchise is intact, that the capital is more flexible than the leases make it look, and that a company with $155 billion of operating income can fund a large build. It is wrong, or at least not yet right, that the capital is earning its old return. I think the capital will earn something between my Weak and Mid columns, so the Base lets the segment margin ease from 50.9% to 48% and company growth fall from 18% to the low teens. The stock is priced for the Mid column or better.

### Rings of profit {#rings}

::table rings

The rings show that the risk is real but concentrated. About four-fifths of operating income comes from seats, licensing and the broad Azure customer base, where the capital earns something near its historical return or the business is not capital-hungry at all. About a twentieth comes from the frontier labs, where the counterparty is a single company and the capital is the least reversible. If the debate is lost, what is lost first is the growth rate and the multiple, not the franchise.

## The Backlog and the OpenAI Question {#openai}

The reason Microsoft can plan this much capacity is the backlog: contracted revenue that has been signed and not yet recognized. It reached $678 billion in June, up 84%, and was $677 billion in September, up 73%. About 30% converts to revenue within a year. The quality of that number depends on who signed it.

::table backlog

### Management's narrative

Nadella's answer, on the Q1 call to Bernstein, is that the backlog is broad and that he has refused the other kind of business:

> "The enterprise stuff is not a quarter over quarter. It's a decade-long thing, and that's what I've been waiting for, as opposed to four customers who buy a lot of capacity from you, and you can show a few quarters of growth. And that's not a business, as far as I'm concerned. I want the breadth. We are well positioned on the breadth, and we have large customers who want to buy from us. And we're open for business with it. And as long as the pricing is right, we may sell them some. If not, we will be patient about building the breadth business."
> — Satya Nadella, Q1 FY2027 earnings call, October 28, 2026 ([transcript](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptQandAFY27Q1.docx))

Hood put numbers on it in July: backlog excluding OpenAI grew 25%, "all sequential commercial RPO growth was driven by commitments from customers outside of frontier model companies", and nearly 90% of the $214.4 billion of Microsoft Cloud revenue came from outside the frontier labs.

### Poking holes in it

**The first hole is that the growth in the backlog is mostly one customer's, and the breadth is slower.** Total backlog grew 84% and 25% without OpenAI. That is a healthy 25% for a $678 billion book; it is also a third of the headline. Hood warned in July that "the significant OpenAI contracts signed in the prior year will result in some quarterly volatility" in bookings and backlog growth, which is how a company with a $250 billion Azure commitment from OpenAI on the books (announced in October 2025, [OpenAI](https://openai.com/index/next-phase-of-microsoft-partnership), not re-verified) describes it. Management has not given the dollar split.

**The second hole is that Microsoft's position with OpenAI has become weaker than the headline suggests, and it still owns about a quarter of it `[secondary]`.** After the April 27 amendment OpenAI can sell through any cloud, Microsoft's license to its models is non-exclusive, and Microsoft stopped paying OpenAI a revenue share while OpenAI's payments to Microsoft run through 2030 at a capped total. Goldman's Borges said OpenAI was about 11% of Q1 revenue and management did not dispute it. The stake is real value (a $6.5 billion gain in FY2026), but it is also exposure to the same company's ability to raise money to honour its Azure commitments.

**The third hole is that the seat business, the other half of the backlog, is growing slowly and the model is changing under it.** Paid Microsoft 365 commercial seats grew 5%, and Hood said results were "partially offset by weaker sales execution in our M365 E3 and standalone SKUs". Copilot has over 30 million paid seats and its revenue growth is accelerating, but Nadella's description of the model ("expanding from per-seat subscriptions to include consumption") means that an increasing share of revenue will be priced per token, and per-token prices fall. That is the right move for the TAM and a bad one for pricing power if tokens commoditize.

Where I come out: the backlog is real and long enough to carry the next two years of revenue, so I give the Base 14% growth in Agents and Infra with confidence for FY2027–28. I do not trust it to protect FY2029–31, because that is where the OpenAI contracts, the lease commencements and the depreciation wave all land at once. That is the shape of the Bear.

## Management, Capital Allocation and Incentives {#mgmt}

Satya Nadella has been CEO since 2014 and chairman since 2021; Amy Hood has been CFO since 2013. Their record is one of the best in large-cap technology: revenue doubled from $168 billion in FY2021 to $332 billion in FY2026 and operating margin rose from 41.6% to 46.8%, while the company moved from subscriptions to cloud consumption. The reasonable fear is that the same team that built a capital-light business is now building the most capital-intensive one in its history, and the incentive plan does not tell them to care.

### The deals

::table deals

LinkedIn, GitHub and Nuance were bought at strategic prices and have paid. Activision is the one with a mixed record: it cost $68.7 billion, and XBOX content and services revenue fell 5% in FY2026 and 10% in the fourth quarter, with severance and impairment charges. OpenAI is the biggest bet of the era, and it has worked financially so far, but it is now both Microsoft's largest customer and a competitor to Microsoft's own models.

### The cash

::table capital

Over six years Microsoft generated $393 billion of free cash flow and returned $267 billion of it, 68%, through $127 billion of dividends and $140 billion of buybacks. Capex absorbed $298 billion of operating cash flow, and 39% of that came in FY2026 alone. Free cash flow has been flat to down since FY2024 while operating cash flow grew 54%.

The buyback is not an Outsider's buyback. Repurchases ran at 1.5 to 1.8 times stock compensation in the last three years, which holds the share count flat (7.47 billion to 7.45 billion over three years) rather than shrinking it. In the fourth quarter of FY2026 Microsoft bought 8.4 million shares at monthly averages of $396 to $417, while the stock fell to its low, at an ordinary pace. In the September quarter it bought $4.4 billion, down from $5.65 billion a year earlier as the stock rose. The notes closed after the quarter ended and the 8-K states no use; Hood tied outside funding to the return on capex. I keep the grade at **Steward (not Outsider)**: excellent per-share execution, programmatic buybacks, a dividend raised every year, and capital allocation that now runs through the capex line.

### The incentives

::table incentives

Nadella's pay is 95% performance-based and the stock awards pay on revenue growth in the very lines the capex builds: 35% on Azure growth, 35% on the rest of Microsoft Cloud, plus a relative-TSR modifier. The annual bonus pays on revenue and operating income and on operating scorecards in which security paid 160% of target. Nothing pays for return on capital or free cash flow. A plan like that rewards growing the segments that the capex serves and is indifferent to what the capex earns, which is exactly the risk in the debate chapter. Hood's remark that "the ROIC is very high" must be the test is a statement of practice, not a contract.

### The promises

::table promises

**Guidance grade: Consistent beater.** Q4 FY2026 beat the April outlook on revenue, operating income and EPS even after taking out the discrete items, and Azure came in at +48% in Q1 against a restated guide of +44–45% in constant currency. Is this the right team? For running the franchise, yes: few executives have a longer record of choosing the next platform early. For allocating this much capital, the record is short and the plan is silent. I trust their judgment about demand more than I trust anyone's judgment about the price of a GPU in 2029.

## Valuation and Model Assumptions {#val}

I value Microsoft on GAAP EPS five years out, FY2031, built from the two segments. Net other income and expense is about $(1.0) billion a year, tax is 20% as guided, and the share count moves with stock compensation (0.7% a year) less buybacks (0.7–1.2% a year). The business is a contracted annuity, not a cyclical, so margins are not normalized. The growth in profit turns on the cost of AI hardware and power, a subject where I have an edge on the filings but not on the engineering, so I treat the Bear as a real possibility and not an aberration.

::model_build Base

The Base grows Agents and Infra 14% a year to about $516 billion, slowing from today's 25% as the backlog converts and the base gets large, while the segment margin eases from 50.9% to 48% as depreciation arrives. Devices and Consumer shrinks 1% a year, as Windows OEM and XBOX fall faster than search and advertising grows. Company operating margin stays near 46%, the FY2027 guide. EPS reaches [[Base.eps]] in FY2031, [[Base.cagr]] a year from the base year, and at 25 times that is [[Base.value]].

::scenarios

::return_math

**What the price assumes.** To earn an ordinary 9% a year from [[price]], Microsoft needs FY2031 EPS of [[Priced-in.eps]] at 25 times, [[Priced-in.cagr]] a year. That is slightly above my Base. A buyer at [[price]] is already underwriting a company that compounds earnings at about 12% a year for five years with the multiple unchanged.

**What the hurdle needs.** To earn 13% a year it needs [[Hurdle.eps]], [[Hurdle.cagr]] a year at the same multiple, nearly my Bull. That needs Agents and Infra to grow about 17% a year through FY2031 at a 51% margin, which means every dollar of the capex earns something near the Mid column of the unit table and nothing goes wrong with the backlog. It is possible. I do not think the stock offers a margin of safety for it.

The probability-weighted value is **[[pw_ev]]**, which returns **[[pw_return]] a year**. The entry price that returns 13% on the same case is **[[entry]]**. The price-implied Bear odds are [[implied_bear]] against my 25%: the market is pricing a Bear that is much less likely than I think it is.

The business compounds at [[compounding]] a year at a flat multiple, which is within a point of the hurdle. The return falls short for two reasons: the stock starts at 29.5 times my base-year EPS (24.6 times FY2027 consensus) and I exit at 25 times, so the re-rating line is [[rerating]] a year; and the dividend adds less than 1%. A holder earns the compounding rate only if the market keeps paying today's multiple for a company growing about 10% in 2031. It is not unreasonable, and 25 times is the most the terminal-growth check allows.

The earnings-power floor in the return-math table, $190–220 a share, is far below today's price, so more than half of the price pays for growth.

## Final Words {#final}

The market was wrong in April and June, and has since corrected it. It treated the capex guide as a verdict on demand, and demand turned out to be the one thing that got better: Azure accelerated, the backlog grew, margins held, and the company said it still cannot build enough.

The market has now moved on to treating demand as the whole story. The part I do not think is priced is the cost: a capex bill that is a third of revenue and rising, leases that have been signed and not started, a first large bond since 2017, a return on new capital below the return on old, and a customer relationship with OpenAI that is more concentrated, more capped and less exclusive than it was a year ago. None of this makes Microsoft a bad business. It makes it a fair price at [[price]], not a cheap one. Non-holders should wait for [[entry]], a 24% lower price, or for evidence that moves my Bull toward my Base; holders should hold, because the franchise compounds near the hurdle and nothing in the record says to sell.

Three things would change my mind, all on the Q2 FY2027 report in late January: whether Azure holds near 50% growth, whether operating margin holds at about 46% with depreciation climbing, and whether backlog excluding OpenAI keeps growing at 25% while free cash flow stays positive.

::tests

## Appendix: The Numbers {#numbers}

### Five-year record

::table five_year

**Cycle position (Cyclical: No)**: revenue grew in every year of the record, but the capital cycle is the risk. Invested capital has grown 5.3 times in five years while after-tax operating profit has doubled, which is why ROIC fell from 64% to 25% and the 3-year incremental return sits at about 17%, below the 20% a no-Trim compounder needs.

### Growth levers

::table levers

### Moat, customer and profit pool

::table moat

### Competitors

::table competitors

### Risks and triggers

::table risks

**Reflexive loop**: a falling Microsoft stock does not force financing, but a falling AI sentiment would raise OpenAI's and Anthropic's cost of capital, which are Microsoft's two largest AI counterparties. **Ruin path**: none visible. Debt is $35 billion before the new notes with $64.5 billion of cash and investments, and the business generates $18.6 billion of free cash flow a quarter; the leases are the fixed cost a failed buildout would leave behind.

### Catalysts

::table catalysts

### Sentiment and positioning

::table sentiment

## Sources {#sources}

::sources

::disclaimer
