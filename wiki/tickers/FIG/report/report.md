::toc

::updates

Figma priced its IPO on July 30, 2025 at $33 a share (derived from $393 million of net proceeds on 12.5 million shares, [Q3 2026 10-Q](https://www.sec.gov/Archives/edgar/data/1579878/000162828026070272/fig-20260930.htm)) and closed its first day, July 31, at $115.50. The next day it touched $142.92. By August 4 it was $88.60. Today it is $17.73, 46% below the IPO price and 85% below that first close. Over the same fifteen months the business did what a growth company is supposed to do. Quarterly revenue went from $274 million to $391 million, up 43%, and growth accelerated for three straight quarters before this one.

The stock tells a different story from the business. Adobe, whose $20 billion purchase of Figma was announced in 2022 and abandoned in 2023, is down 34% over the same period. The S&P 500 is up 17%.

::chart since_ipo

Mr. Market has been consistent about one thing. Each of the last three prints beat the top of guidance by $16 to $20 million, and the stock fell after two of them: 15% in August, 17% in November. The question under the sell-off is narrow. Figma has changed what it sells, from a seat that a designer pays for to a seat plus AI credits that an agent burns. Inference is a cost the old business did not have, and stock compensation is a second cost that the headline margins leave out. The market's worry is that the new revenue arrives with a bill attached that eats the profit it creates, and that frontier labs building design tools of their own will cap the seats. My question is what $17.73 already assumes about both.

This piece starts with the business and how it makes money, then takes the margin debate first (who pays for the inference, and how much of the profit is real once stock comp is counted), then the competitive debate (does the canvas survive the agents). After that I go through management, capital allocation and the CEO's unusual pay package, and finish with valuation: what has to be true to earn 13% a year from here. Figma next reports in February (the date is not yet announced), and the three tests at the end resolve there.

## Business Overview {#overview}

Figma sells a browser-native, multiplayer canvas where product teams design, prototype and now build software. Founded in 2012 by Dylan Field and Evan Wallace, it grew from a design tool into a platform: Figma Design, FigJam whiteboards, Dev Mode for engineers, Slides, Sites, Buzz, Draw, and the AI products Make, Weave and the Figma agent. It reports one segment. The unit of value is the seat, plus the AI credits that seats and add-ons consume.

::table overview

Three facts from the table matter for everything that follows. First, the customer base is deep rather than broad: about 70% of annual recurring revenue (ARR) now comes from the 16,566 customers paying more than $10,000 a year, up from 64% at the time of the IPO, according to CFO Praveer Melwani on the November 4 call. Second, retention is high. Net dollar retention (NDR) has been above 130% for five straight quarters and gross retention is in the "mid-to-high 90s". Third, the business is global: 53% of revenue is billed outside the United States.

::chart cost_structure

A few accounting points before the debate. Figma reports non-GAAP results that leave out stock-based compensation (SBC), employer payroll taxes on stock events and acquired intangibles. SBC is the large one. In the third quarter of 2025 the IPO triggered a one-time $975.7 million charge for restricted stock units that had been waiting for a liquidity event, which is why FY2025 shows a GAAP operating loss of $1.29 billion. The run rate since is the more useful number, and I come back to it in the margin debate. Net income and earnings per share below are non-GAAP unless I say otherwise, and in the valuation I charge SBC as the cost it is.

The balance sheet is clean. There is no debt, $1.7 billion of cash and marketable securities (including a Bitcoin ETF and some USDC, a minor but unusual treasury choice), and deferred revenue of $627 million, which means customers pre-fund the operations. Invested capital, built as equity plus leases minus cash and investments, is about negative $100 million. Return on invested capital is not meaningful, and I do not pretend it is.

## The Margin Debate: Who Pays for the Inference? {#margin}

Let me start with where things stand.

::table drivers

Revenue growth has been 38%, 40%, 46%, 48% and 43%, with a guide for 33% next quarter. Retention peaked in March and has slid eight points since. The number of new $10,000 customers each quarter fell from 1,357 in Q1 to 602 in Q3. Gross margin dropped from 85% to 82% in a single quarter. The operating margin, 12%, is exactly where it was a year ago on revenue 43% higher.

### Management's narrative

Management's case is that Figma is deliberately investing ahead of AI monetization, and that gross profit dollars, not gross margin, are what matter. CFO Praveer Melwani put it plainly on the November 4 earnings call:

> "Our priority remains maximizing gross profit dollars over the long term. ... If that means trading off near-term growth, for that long-term growth durability, we will do that. And so yes, there is a potential impact there to near-term NDR."
> Praveer Melwani, CFO, Q3 2026 earnings call, November 4, 2026

He explained the Q3 gross margin drop as a choice. In the prepared remarks he said Figma "made the decision in Q3 to cover the cost of inference for the Figma agent ahead of its GA launch on October 6th." After the launch, credit consumption on the agent rose 2.5 times through October 31, and the share of work run on Figma's own post-trained design model more than doubled, which lowers the cost per message. The repriced credit add-ons, launched in August, include more credits for the same price, and utilization of those add-ons has risen about 40% since.

Dylan Field's framing is that the product is moving up the stack as code gets cheap:

> "For decades, writing code was the bottleneck of the product development process. As coding models improve, that is no longer true. Value is moving up the stack to design, and demand for great design is growing."
> Dylan Field, CEO, Q3 2026 prepared remarks, November 4, 2026

There is evidence behind it. Customers described on the call expanded their AI credit commitments to between six and eight times their initial purchase within six months. A Q1 data point supports the mechanism: Pro teams that bought credit add-ons had more seats per team and more than three times the average ARR of teams that had not.

### Poking holes in it

The first hole is that gross profit dollars have not kept pace with revenue. Revenue in the first nine months grew 45.6%. Non-GAAP gross profit grew 35.8%, because gross margin fell from 89.1% to 83.1%. The operating margin held at about 12% only because operating costs fell from 77.7% of revenue to 70.7%, and most of that was general and administrative cost, which went from 14.4% to 10.6%. Tal Liani of Bank of America asked the question directly: "You grew your revenues by 42%. Your operating margin went down. ... what's your plan?" Melwani's answer was "we're going to stick by our guns on this one." That is a stance, not an explanation of when the leverage arrives. Each point of gross margin on FY2026 revenue is about $15 million, or about 9% of the $160 million operating income guide.

The second hole is stock compensation, which the non-GAAP margin ignores and the cash flow statement adds back. In the first nine months of 2026 Figma earned $135 million of non-GAAP operating income and $183 million of free cash flow, and issued $475 million of stock compensation. Free cash flow after stock comp was about negative $292 million. Employees were paid 2.6 times the free cash flow. The share count rose 4.3% in nine months, from 513.0 million to 535.05 million, even though Figma spent $211 million of cash settling employee taxes on vesting shares, which retired about a quarter of gross issuance. Management says SBC as a share of revenue will fall as pre-IPO grants amortize, and the 10-Q shows $1.4 billion of unrecognized RSU expense over a weighted 3.4 years, so a decline is plausible. But SBC was about 23% of revenue in the first nine months of 2025 (excluding the IPO charge) and it is 43% this year. It went up after listing, and the filings do not separate how much is the amortization of pre-IPO grants and how much is new grants. A buyer today is paying for a profit that only exists if that ratio comes back.

The third hole is the revenue itself. Revenue conversion from the new credits is slower than consumption. Melwani acknowledged that Q4 still carries pricing changes made in Q1 of 2025, which "will completely flow out of our model by Q1 of '27." Pay-as-you-go credits do not flow through NDR, so the headline retention metric will understate AI revenue and overstate seat strength at the same time. And the credit repricing transferred value to customers on purpose: more credits for the same price raises utilization, which raises Figma's cost, before it raises Figma's revenue. Citi's Tyler Radke noted that remaining performance obligations ($677.5 million) fell slightly from the prior quarter, which Melwani put down to seasonality and monthly billing. It is a small number, but it is the one disclosed number that does not point up.

The fourth hole is that the cost to serve is partly a toll paid to competitors. Figma's AI features run on third-party models, and the 10-Q says that in February Figma replaced Anthropic's Claude in its government offerings after the US government labelled Anthropic a supply-chain risk. The company that supplies some of the intelligence also sells a design product. Figma's answer is its own post-trained model, which is why that share doubling matters more to the margin than any pricing change.

Let me turn the debate into arithmetic. This table follows $100 of revenue down to the profit an owner keeps, using disclosed figures for the actual periods and my model's inputs for the future cases.

::table unit

On those numbers, the debate is a question about the bottom row. In 2026 the business keeps about minus 31 cents of each revenue dollar after charging stock compensation. My Base case needs that to be plus 12 cents by 2031: 30 points of non-GAAP margin minus 18 points of SBC. Moving from minus 31 to plus 12 takes two things at once. Gross margin has to recover toward the high 80s as inference gets cheaper, and operating expenses, now 70.7% of revenue, have to fall to about 58%. SBC has to fall from 43% of revenue to 18%, which at 19% annual revenue growth means stock compensation dollars barely rise in five years.

Where I come out: management is right that gross profit dollars are growing, and right that the Q3 margin was a choice and not a surprise. What the quarter did not show is the exit. The business converted a 43% revenue gain into a flat margin, with stock comp at 40% of revenue, and the explanation depends on a cost curve (a first-party model, cheaper inference, smaller teams) that is shown in usage statistics and not yet in the margin. I give the margin walk the benefit of the doubt in my Base case, but I do not give it the price.

### Rings of revenue {#rings}

Figma reports one segment, so profit by ring is not disclosed. I can sort revenue by how exposed each part is to the debates, using what the company has said.

::table rings

The inner ring is the strength. Customers above $10,000 are about 70% of ARR, gross retention is in the high 90s and, in a company that sells per seat, each seat is the working surface of a team's design system, which is the thing a prompt box cannot replace. The outer ring is where the AI-native tools bite first: roughly 690,000 paid customers in total, mostly small teams that can try a free alternative on a Tuesday. Management says new Pro conversions grew more than 150% in Q1 and that about half of new Pro teams used the MCP server in Q3, so the outer ring is growing for now.

## The Second Debate: Does the Canvas Survive the Agents? {#canvas}

The Anthropic question has been settled by neither side. On April 17, 2026 Anthropic launched Claude Design, a prompt-to-prototype tool, three days after Mike Krieger, then Anthropic's chief product officer, left Figma's board. The stock fell 7% that day and ended April down 16%. Four months later Figma printed 48% growth. Field was asked about it on the All-In podcast in late October:

> "I think it's easy to mistake model progress for product progress. ... a tool like Figma has taken a very long time to build, and a very long time to make sure that we get the workflows right for our users."
> Dylan Field, CEO, All-In podcast, late October 2026 (episode date not shown on the transcript page)

He also told Ben Thompson on Stratechery on June 25 that "Anthropic's going through a similar pattern, we'll see what lasts and what ends up persisting," and added about the board seat only that "it's complicated." On the first-quarter call in May he was more guarded than he was on podcasts: "When it comes to Anthropic, obviously, we can't dismiss them. ... They have the ability to train in first-party models and couple those with their own products if they choose to."

Management's strategy is to make Figma the place where agents and humans meet, not to out-prompt the labs. The numbers they give are real. The Figma MCP server, which lets outside agents such as Claude Code, Cursor and Codex read from and write to Figma files, has about 1 million weekly active users, grew 3 times quarter on quarter, and drives 5% of credit consumption. Code Layers brings working code onto the canvas. 65% of customers above $10,000 use the Figma agent weekly. In the prepared remarks Field described the theory: "the faster AI can help you generate prototypes, the more teams need a shared place to see them side by side and decide which ones are worth developing, and which deserve to ship."

I find that argument persuasive and incomplete. It is persuasive because the thing that makes a design tool sticky is shared state: libraries, components, comments and years of files that a team does not move on a whim, and agents that generate ten prototypes in an hour increase the need to compare and choose. It is incomplete in three ways. One, much of the evidence is usage, not revenue: MCP traffic grew and the share of credits it drives is small. Two, the product is widening into building code, the territory of Cursor, Claude Code and Lovable, which is a fight with better-capitalized rivals who can choose to give design away. Three, the people closest to the product have changed: the CMO and chief product officer both left in August, which trade press reported alongside the Q2 print. I do not read a thesis into two departures, but a company at its most contested point has lost its product chief.

What the data say so far is mixed in a way I would expect from an incumbent under attack and not yet losing. Revenue accelerated after Claude Design, but net retention has fallen from 139% to 131%, and new large customers slowed. Management attributes some of the NDR change to the credit repricing, which could be right. I cannot prove either reading from outside, which is why this ticker is flagged Edge, not Core, and why the Bear carries 30%.

## Management, Capital Allocation and Incentives {#mgmt}

Dylan Field co-founded Figma at 20, is 34 now, and controls the company. He is chair, CEO and president, and the proxy states that he "is entitled to vote shares representing a majority of our outstanding voting power," which makes Figma a controlled company with a nine-person board that has since shrunk to eight. His record as a capital allocator is short. The best decision was the one he did not make. In 2022 he agreed to sell the company to Adobe for $20 billion, and when regulators in Britain and the European Union made the deal unachievable in December 2023, Adobe paid Figma a $1.0 billion termination fee, which is why FY2023 shows operating cash flow of $1.05 billion on $505 million of revenue. The company then went public on its own, at a price well above where the stock trades today.

::table deals

### The cash

::table capital

Figma has never bought back stock, never paid a dividend and carries no debt. For a company that generates $250 million of free cash flow, that is a choice with a cost. The only capital-return mechanism is the net settlement of employee taxes on vesting shares, which is not discretionary, and the net share count rose steadily in 2026. Cash sits in short-term securities that I estimate earn about $70 million a year [Estimate], which offsets some of the dilution cost, though not most of it.

I grade Figma a Reinvestor. It plows its cash into product and AI, has the balance sheet to survive a downturn, and has not yet had to decide between a buyback at a low price and another use. The test comes now. At $17.73 the company has traded below $16 and has $1.7 billion in the bank, and it has chosen to use the cash for operations. That is defensible for a business growing 40%. It becomes harder to defend if it stays unwilling to retire any of the 22 million shares it issues net each nine months.

### The incentives

From the [2026 proxy](https://www.sec.gov/Archives/edgar/data/1579878/000162828026026641/fig-20260421.htm):

::table incentives

The structure of Field's pay matters more than its size. Of the $864 million total, nearly all is the grant-date value of two awards made in June 2025 just before the IPO. The service award vests over five years from July 2026. The stock-price award has seven hurdles between $60 and $130, measured on a 60-day average price, and each tranche vests in a step. The first three, at $60, $70 and $80, were met in the third quarter of 2025 and cover 45% of the award. The other 55% starts at $90, which is five times today's price, and runs to $130. Field's largest remaining payout depends on the stock reaching levels it saw only in the first weeks after the IPO.

This does two things. It aligns him strongly with a much higher price, so he has every reason to think big. It also does not reward return on capital, in a business that so far needs little capital, and it gives the other 55% of the award a value that depends on a very high price in the future, which is a reason to chase growth in the products and the market rather than margin. Executive annual bonuses target 40% of base salary on undisclosed "company performance metrics." I could not read the weights.

Insiders have been sellers. In the last 90 days, the general counsel sold $6.3 million at $29.79 on August 28 (23% of his holdings) and another $2.8 million on September 3, and the CFO sold 141,562 shares for $2.5 million on November 18 at $17.67, two weeks after the print. No officer or director bought in the open market. The only meaningful purchase I know of is director Andrew Reed's $36.5 million in February at $24 to $26, which is before the window and is now under water ([MarketBeat](https://www.marketbeat.com/stocks/NYSE/FIG/insider-trades/)).

So is Field the right manager? On product, yes. He has built the leading collaborative design tool, the revenue is growing at 40%, and the AI pivot is being run aggressively, with a first-party model, MCP and pricing experiments within a year. On capital allocation he is untested and the one visible signal, the pay package and the repeated net share issuance, lean toward growth over per-share returns. I would want to see SBC fall before I would call the incentive structure friendly to a holder.

## Valuation and Model Assumptions {#val}

I value Figma as an early-growth software company that is profitable before stock compensation and loss-making after it. The model takes 2026 revenue of $1.498 billion (the guide midpoint) and a non-GAAP operating margin of 10.7%, charges stock compensation as a real cost, adds interest income, taxes it, and divides by 551 million diluted shares. The terminal value is 2031 owner earnings per share (earnings after SBC) times 38. That multiple looks high, so let me justify it. In 2031 the Base business is still growing in the low teens and its owner margin is still rising, so the 2031 profit is well below what the business earns at maturity. A 38 times multiple on that profit is about 3.5 times 2031 revenue on an enterprise basis, which is well below the 5.3 times 2026 revenue the market pays for Figma today.

Here is the Base case with inputs highlighted:

::model_build Base

In the Base case revenue grows 19% a year to about $3.6 billion, non-GAAP margin rises to 30% as inference costs fall and operating leverage arrives, and SBC falls from 42% of revenue to 18%. Owner earnings per share turn positive in 2030 and reach [[Base.owner_eps]] by 2031, against non-GAAP EPS of [[Base.eps]]. At 38 times the stock is worth about [[Base.value]] in 2031. The Bull case compounds revenue 24%, reaches a 34% margin with SBC at 14%, and is worth [[Bull.value]]. The Bear has revenue growth fading to 8% as AI-native tools cap seats, a 15% margin that inference cost does not let rise, and SBC stuck at 25%, so owner earnings never turn positive. I value it at 2.3 times sales, plus about $1.5 billion of cash, or [[Bear.value]].

::scenarios

::return_math

Probabilities are 25% Bull, 45% Base and 30% Bear. I am above the usual Bear weight because the Competence flag is Edge: the outcome turns on what frontier labs choose to ship, which I cannot judge, so I widened the tails. A confidence note belongs here, so I will say it: I cannot assess the quality of Figma's first-party model, the unit cost of an agent message, or whether Anthropic and Google treat design as a product or a demonstration.

What does $17.73 assume? To earn an ordinary 9% a year at a 38 times exit, the price needs 2031 non-GAAP EPS of about [[Priced-in.eps]], which is my Base case ([[Base.eps]]) with a little more growth. It is a Base-case price, not a gloomy one. The market has not given up on Figma. It has priced the central case and none of the stock-comp or competitive risk.

To earn 13% a year, Figma needs about [[Hurdle.eps]] of EPS in 2031 and a stock worth about [[Hurdle.value]]. That sits about a third of the way from my Base to my Bull: roughly 21% revenue growth, a 31% non-GAAP margin and SBC near 17%. Weighting the three cases gives [[pw_ev]] and an annual return of [[pw_return]], and the price at which the same weighting clears 13% is [[entry]]. Because owner earnings are still negative in the base year, a "compounding at a flat multiple" figure is not meaningful. The Base return comes from earnings turning positive, not from re-rating, which is why the verb is a matter of price and not of the re-rating test.

The earnings-power floor is thin. Capitalizing the nine-month non-GAAP operating income with no growth at 9% gives about $3 a share, and after SBC the figure is below zero. Add net cash of about $3 a share and the floor is $3 to $6 against a $17.73 price, so between two-thirds and 83% of the price pays for growth. The Bear at $11 sits above that floor because it keeps 8% growth and 2.3 times sales.

## Final Words {#final}

Figma is a better business than the stock suggests, and a more expensive one than the headline margins suggest. Revenue growth has accelerated for three quarters out of four, retention is above 130%, the balance sheet has no debt, and four of four prints have beaten the top of guidance. The stock lost 85% from its first close for reasons the business partly explains: AI costs that have not yet found a model, and a competitive threat that the company itself says it cannot dismiss.

What the market has right is the margin. Inference is a real cost, and a company that earns a 12% operating margin before paying employees in stock does not yet earn an owner's profit. What the market has wrong, in my view, is the pessimism about seats: the customers above $10,000 are 70% of ARR, keep nearly all their spend, and are expanding it. I would not underwrite Figma at the price at which the stock first listed, and I would not call it broken at $17.73. At the Base case it returns about [[Base.return]] a year, short of 13%, and the probability-weighted case returns [[pw_return]]. The price at which the numbers work is [[entry]], slightly below the 52-week low of $15.71.

Three results, all due by the Q4 print in February, would change my mind. If non-GAAP gross margin recovers to at least 82% and the FY2027 guide implies a margin of 12% or better, the inference cost curve is real. If NDR holds at 125% or above and new customers above $100,000 keep arriving at 80 a quarter, the seat base is intact. If Q4 SBC drops below 38% of revenue, the amortization story is working. Here are the three tests written as kill criteria, each with its consequence fixed in advance:

::tests

## Appendix: The Numbers {#numbers}

The tables below carry the framework's required numbers. The argument for each is made in the chapters above.

### Five-year record

Figma has been public since July 31, 2025, so only three fiscal years and the current year to date exist.

::table five_year

Cycle position: not applicable (not cyclical). Invested capital is about negative $100 million (equity plus leases minus cash and investments), so ROIC and three-year ROIIC are not meaningful, and the reinvestment rate, which would be capex plus capitalized software over NOPAT, is not defined while NOPAT after SBC is negative [Derived].

### Growth levers

::table levers

### Moat, customer and profit pool

::table moat

### Competitors

::table competitors

### Promises ledger

::table promises

### Risks and triggers

::table risks

Reflexive loop: talent. SBC is a large share of revenue, so a falling share price means either more shares or more cash to pay the same people, and a stock-price award worth $862 million to the founder starts five times above spot. No funding loop: there is no debt and $1.7 billion of cash. No ruin path: no maturities, no covenants, and the revolving credit facility was drawn and repaid within a quarter in 2025.

### Catalysts

::table catalysts

### Sentiment and positioning

::table sentiment

## Sources {#sources}

::sources

::disclaimer
