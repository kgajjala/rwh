::toc

::updates

On March 11, 2026, Salesforce signed accelerated share repurchase agreements for $25 billion, the largest ever, and sold $25 billion of senior notes the same week to pay for them. The first delivery was 103 million shares at $198.34 ([Q2 FY27 10-Q](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000190/crm-20260731.htm)). Salesforce started the year with $8.4 billion of senior notes and $9.6 billion of cash and securities, and it chose to borrow at 4.5% to 6.7% to retire 14% of its shares while the market was telling it that software was about to be eaten by AI. I start there because the scene holds the whole problem. The company is acting as if the stock is cheap and the business is durable. The market is acting as if neither is true.

The business case is easy to state. Revenue was $41.5 billion in fiscal 2026 (the year to January 31, 2026), up from $31.4 billion in fiscal 2023, and is guided to about $46.3 billion this year. GAAP operating margin went from 3.3% to 20.1% over the same three years, non-GAAP operating margin from 22.5% to a guided 34.3%, and free cash flow from $6.3 billion to $14.4 billion. The diluted share count is down nearly a fifth since fiscal 2023, to 807 million in the fourth-quarter guide. The stock closed at $192.37 on December 2, 2026, and a buyer in January 2023, when the activist Starboard arrived, has made about 17% in total return against 91% for the S&P 500 and about flat for ServiceNow.

::chart since_starboard

The print that arrived after the close today is the freshest reason for the question. Salesforce beat its own third-quarter guide, raised the full-year revenue midpoint by $75 million, and then guided the fourth quarter below the street. The stock fell 10.6% after hours to $171.91, according to Yahoo Finance. I do not know yet what management said on the call, which started at 5 p.m. Eastern, so this piece works from the release, the filings, the Investor Day deck and the August call.

Mr. Market is asking two questions of this company at once. The first is whether AI agents and frontier-model interfaces will shrink the number of paid seats on which the Apps business is priced, or expand the revenue per customer faster than seats fall. The second is whether Salesforce is being careful with the balance sheet it has just geared up: net debt went from $4.9 billion in January to $32.0 billion in October, $24.8 billion of it to retire shares, and more than $20 billion of deals (Informatica in November 2025, $6.2 billion of cash this year for Qualified, Contentful and Fin, and now Braze) has been added in thirteen months. I take the seat question first, then the balance sheet, then management and incentives. I finish with valuation, asking what has to be true to earn 13% a year from here and what the price already assumes. Salesforce hosts a monetization webinar on December 7 and reports the fourth quarter in late February, so the first tests are close.

## Business Overview {#overview}

Salesforce sells subscription software that runs the customer-facing side of a company: sales, service, marketing, commerce, and since 2021 Slack, where employees and now agents work. On top sits a data and integration layer (Data 360, MuleSoft, Tableau and, since November 2025, Informatica) and Agentforce, the agent product. It reports one segment, sells mostly on annual contracts invoiced in advance, and described its attrition rate, excluding Slack self-service and current-year acquisitions, as about 8% at January 31, 2026 ([FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000060/crm-20260131.htm)). Subscription and support is 95% of revenue. Since the first quarter of fiscal 2027 it splits that into two lines, Apps and Data 360, Platform and Other.

::table segments

Three things in the table matter. Informatica added $470 million of revenue in the third quarter, about 4.6 points of the 13% growth, so organic growth is closer to 9% than 13%. Data 360, Platform and Other grew 26% in constant currency, and it includes Informatica. And the Apps line, where seats are priced, grew 9% in constant currency, up from 8% last quarter and 7% a year ago, so the seat business is not shrinking.

::chart revenue_mix

A few accounting points. Non-GAAP operating margin of 34.3% excludes stock compensation (9.0% of revenue), amortization of purchased intangibles (4.4%) and restructuring and acquisition costs (about 0.9%); GAAP margin is 20.0%. Non-GAAP EPS of $17.32 for fiscal 2027 includes $3.47 a share of gains on the strategic-investment portfolio through nine months, which management does not forecast; stripped of those gains and charged for stock compensation, the number I use is $9.81 a share for the current year. Free cash flow is operating cash flow less capex and does not charge for stock compensation. And interest expense went from $202 million in the first nine months of last year to $1,257 million this year, so every comparison of this year to last carries about $1 billion of new interest.

## Seats, Agents and Consumption {#seats}

Let me start with where things stand. The seat business is Sales and Service Cloud, where the Investor Day deck puts annual order value at about $9 billion and $10 billion respectively, against about $1 billion for Data 360. Those two clouds are the heart of the profit pool and the target of every "SaaSpocalypse" argument.

### Management's narrative

Management's answer is that agents increase the value of a system of record rather than replace it. Marc Benioff opened the August 26 call with the checklist of what skeptics had predicted:

> “Skeptics said customers would leave, but attrition was near its lowest level ever. Skeptics said pricing power would erode and A1E and A4X bookings more than doubled quarter over quarter, and contract length terms improved across all segments and new business, and renewals ... Apps are not dying. In fact, they're growing.”
> — Marc Benioff, Chair and CEO, Q2 FY27 earnings call, August 26, 2026

Robin Washington, President and Chief Operating and Financial Officer, tied that to the numbers and made a promise about the second half:

> “Half one net new AOV growth significantly outpaced AOV growth, keeping us on track for second half organic revenue re-acceleration. Contract length terms for new business and renewals are increasing across all segments.”
> — Robin Washington, Q2 FY27 earnings call, August 26, 2026

The third quarter delivered what she described. The release headline says subscription and support growth "accelerates Y/Y, excluding Informatica", premium license mix rose nearly 30% quarter over quarter to about 6% of Sales and Service Cloud licenses, and customers with new bookings over $10 million were up 167%. Benioff's best anecdote came from his guest, the investor David Friedberg, who said his company's sales lead vibe-coded a CRM over a weekend, found maintenance, accounts and security were "much more to it," and bought Salesforce:

> “We're not going to vibe code Slack. We're not going to vibe code CRM.”
> — David Friedberg, Ohalo, guest on the Q2 FY27 earnings call, August 26, 2026

I take the company's case seriously. Attrition of about 8% on a customer base this large is a real moat number, the premium editions are a price increase that customers are accepting, and contract lengths are rising, which is not what a customer planning to leave does.

### Poking holes in it

The first hole is that the growth is bought as well as built. Informatica contributed 4.6 points of third-quarter growth, and Contentful and Fin closed in the quarter for $4.7 billion in cash, which management said added about $200 million to this year's revenue guide. Management gave a revenue raise of $75 million in nominal currency for the full year, and in August it described only $100 million of that as organic. The fourth-quarter guide of $12.14 to $12.29 billion is 8% to 10% growth, and the cRPO guide is about 9% (10% in constant currency). Informatica is mostly in the base by then, so that is close to the organic rate, and it is not an acceleration from the 9% Apps growth of the third quarter.

The second hole is that nobody outside the company can see seats. Benioff says that "Agentforce sales, service, and Slack all saw year-over-year growth" in seats, but the company does not disclose seat counts, net seat adds or a dollar retention rate. Attrition counts lost contract value, and it excludes acquisitions and Slack self-service. A customer that cuts 20% of its seats at renewal and stays shows up as retention and not as attrition. The upgrade story is harder to check too: premium editions are 6% of Sales and Service licenses, so the 30% quarterly gain is on a small base.

The third hole is that agents change who pays. Benioff cited a six-fold increase in Model Context Protocol and command-line calls from agents hitting Salesforce, which is usage, not revenue, and on December 2 the company published "headless platform access pricing", a price list for letting Claude, Copilot and ChatGPT use Salesforce data without a Salesforce seat ([Q3 FY27 release](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000258/crm-q3fy27xexhibit991.htm)). That is the right defensive move, and it also concedes that a growing share of the work will be done by software that does not hold a seat. Whether a headless call earns as much as the seat it replaces is the question the whole debate turns on, and no figure is disclosed. Agentforce ARR was $1.5 billion in the second quarter (a definition widened in that quarter to include Slackbot and headless), about 3% of revenue.

The fourth hole is cash. Operating cash flow in the third quarter was $1.63 billion, down 29%, and free cash flow $1.47 billion, down 33%. Most of that is new interest on the debt, taken up in the next chapter, but management guides free cash flow growth to only 4% to 5% for the year, against 15% in fiscal 2026.

Here is the arithmetic of the debate for one illustrative customer. I use a $1.0 million annual contract today and let seats fall, price per seat rise with premium editions, and agent consumption replace some of it. These are my assumptions, labelled in the note.

::table unit_economics

The table makes the point that matters. A customer who cuts a fifth of its seats is a 20% revenue loss for Salesforce, and 8% of the contract in agent and headless consumption replaces only part of it. The business is whole again only with a price uplift near 10% on the remaining seats and consumption of about 10% of the old contract, which together would be the company's stated plan. Nothing in the disclosures lets me say which row Salesforce is living in, but the Apps growth of 9% and attrition near 8% are what the "seats hold, price rises" row would show.

Where I come out: the seat model is more durable than the market fears over three years, and less certain over ten. I give the Bear a 35% chance, higher than I would for most software companies, because the mechanism (seats shrink faster than consumption grows) is invisible until it happens and the company has chosen not to disclose the data that would show it. That is a call within my competence only up to a point. I do not know how quickly agents will be trusted with unattended work in a customer service queue, so this is an Edge, not a Core, call.

### Rings of profit {#rings}

Salesforce does not report profit by product, so I sort revenue by exposure to the seat question. The shares use the Investor Day annual order values and the third-quarter revenue split, and they are estimates.

::table rings

The rings show a risk that is real and concentrated. Roughly two fifths of revenue is seat-priced sales and service software, and that is where a bear case lives. A third is data and integration infrastructure, which AI usage should lift, and the balance is Slack, marketing, commerce and services, where AI is as likely to help as to hurt.

## The Balance Sheet Bet {#balance}

### Management's narrative

Management frames the $25 billion repurchase as a return on investment. The Investor Day deck says the average price was expected to be $182 a share, against a close of $194.49 the day before today's print, and calls that "over 40% return on our investment" on the August 31 price. Washington, on the August call: "We expect to repurchase at least 14% of shares outstanding through this program, thus far at an average price of $176 per share." On December 2 the company said the final settlement was complete, with 133 million shares retired, which works out to about $188 a share on the $25 billion paid.

::table leverage

### Poking holes in it

The first hole is the size of the pivot. In nine months Salesforce took debt from $14.4 billion to $39.3 billion, cash and securities from $9.6 billion to $7.3 billion, and equity from $59.1 billion to $41.0 billion. Net debt is now about 2.0 times non-GAAP EBITDA by my estimate and 2.6 times after charging stock compensation. That is not distressed. The nearest maturity is $6.0 billion in fiscal 2029 (the two years from February 2028), the revolver of $5 billion is undrawn until October 2029, and interest of about $1.9 billion a year is covered about 5 times by GAAP operating income and about 8 times by non-GAAP. But it is a different company from the one that began the year with $8.4 billion of senior notes.

The second hole is price. Salesforce bought 50 million shares for $12.7 billion in fiscal 2026 at about $254 a share and 30 million for $7.8 billion in fiscal 2025 at about $261. The $25 billion of ASR at $188 was a better price than any of those, and the stock traded at $192 on December 2 before the after-hours fall, so the largest single repurchase in the company's history sits roughly at breakeven. Buying at $254 for two years and at $188 once is not a countercyclical record, though it is a better last decision than most boards make.

The third hole is that the buyback is borrowed while deal spending continues. Since January 2026 the company has paid $6.2 billion for businesses in nine months, signed Braze for $5.66 billion of enterprise value (closing in fiscal 2028), and still returns $1.5 billion a year in dividends. The framework slide says acquisitions will use the "balance sheet / non-dilutive form of consideration", which is a precise description of what has happened. The history of the larger deals is mixed (the deal table below), and the Q3 free cash flow shows how much the new interest costs.

Here is the free cash flow bridge I use. Free cash flow of $14.4 billion is real cash, and owner earnings after stock compensation are $10.0 billion.

::table fcf_bridge

Where I come out: the borrowing is affordable, the share count at 807 million for the fourth quarter makes every future dollar of earnings worth 16% more per share than it was in fiscal 2026, and the choice to buy near $188 is defensible. What I cannot defend is doing it at the same time as more than $20 billion of acquisitions in thirteen months. My view is that the repurchase is the better capital allocation, and the acquisitions are where I want discipline. That is why the third test below is about Braze and leverage.

## Benioff, Capital Allocation and Incentives {#mgmt}

Marc Benioff founded Salesforce in 1999 and has been Chair and CEO since. That makes the useful comparison his own record, before and after January 2023, when Starboard and others pressed for margin and Salesforce's board added a more disciplined plan. The table runs the record by fiscal year.

::table prior

Revenue grew 57% from fiscal 2022 to fiscal 2026, GAAP operating income grew from $0.5 billion to $8.3 billion, and diluted shares fell 2% before this year's retirement. These are the numbers that make the turnaround case, and management deserves the credit. Benioff also said on the August call that "this nonsense of this SaaS apocalypse, I think it's time for it to stop," and blamed shorts spreading "misinformation." Management is entitled to its view, but a CEO who answers a debate about seats by questioning the motives of skeptics has not answered it.

### Promises and deals

::table promises

::table deals

The deals list is long and mixed. MuleSoft and Slack are credited, by me and by Benioff ("the best acquisition we ever made"), though Slack at $27.7 billion needed the AI interface shift to earn its price. Tableau has not obviously earned $15.7 billion. Informatica at $9.6 billion for about $1.9 billion of annual revenue is five times sales, and the list will lengthen with Contentful, Fin and Braze before any of them can be graded.

### The cash

::table capital

Over the five fiscal years the company generated $47.9 billion of free cash flow, paid $27.5 billion for acquisitions, $32.0 billion for buybacks and $3.1 billion in dividends, and issued $15.5 billion of stock compensation, a third of the cash it created. The $32 billion of buybacks cut diluted shares by only 2% over the period, because they mostly absorbed issuance and were done at $250 or more. Dividends began in fiscal 2025 at $1.5 billion a year, about 10% of free cash flow, and buybacks were $12.6 billion in fiscal 2026. I grade the capital allocation a Reinvestor: it reinvests heavily in acquisitions, returns capital as a second priority, and pays generous stock compensation. The $25 billion repurchase at $188 is the best single decision on the table and does not change the grade.

### The incentives

::table incentives

Benioff's pay was $49.4 million in fiscal 2026 per the summary compensation table, entirely in performance-based equity: 67% performance restricted stock units paid on subscription and support growth, non-GAAP operating margin and relative total return (target requires the 60th percentile, and payout is capped at 100% if absolute return is negative), and 33% performance options with a $280.62 strike tied to Agentforce and Data 360 ARR. Those options are far out of the money at $192. The annual bonus pays on revenue and non-GAAP operating income with a strategic modifier. Nothing in the plan measures return on invested capital or free cash flow per share, though the deals and the repurchase are where per-share value is decided, and non-GAAP operating income is before stock compensation. Say-on-pay support was 77% in 2025, up from 46% in 2024.

Is Benioff the right manager? He is the architect of the platform, has delivered the margin, and has been a consistent beater on revenue: the third quarter revenue of $11.63 billion was above a guide of $11.42 to $11.50 billion, and the second was above the high end. This quarter's fourth-quarter guide is the exception. The flags are the pace of deals and the departure of the engineering and customer-success president Srini Tallapragada on August 6 (the 8-K calls it a transition to special advisor). Washington holds the chief operating and chief financial roles together since Amy Weaver left as CFO. The new Chief Accounting Officer, Guy Wanger, joined on June 15 after serving as Salesforce's lead EY audit partner from 2016 to 2021 ([8-K](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000138/crm-20260527.htm)), which is a closeness between auditor and company that I note and do not weigh.

## Valuation and Model Assumptions {#val}

I ask what has to be true to earn 13% a year from today's price, and what the price assumes at a 9% discount rate, which is what I use for a platform with a quality franchise. I value the company on earnings per share after stock compensation and before the amortization of purchased intangibles and restructuring, taxed at a normal 22%, because that charges for people and still lets the acquired franchises show their earning power. I add strategic investments, which stand at $12.2 billion at fair value, as a separate line. The fiscal 2027 base year is calibrated to the nine months reported and the fourth-quarter guide: revenue of about $46.3 billion, a margin after stock compensation of 25.3% (the 34.3% non-GAAP margin less 9.0% of stock compensation), net interest cost of $1.55 billion, and 807 million diluted shares, which is the fourth-quarter guide and the first share count after the ASR. The FY2032 value is EPS times an exit multiple. Here is the Base case, with inputs highlighted:

::model_build Base

In the Base case, Apps grow 6% a year, Data 360, Platform and Other 12%, and the margin after stock compensation rebuilds from 25.3% to 28.5%, about 37% to 38% non-GAAP. That is a little under management's 50 framework, in which growth plus non-GAAP margin reaches 50 by FY2030. Revenue reaches about $67 billion, below the pace of the $63 billion-plus fiscal 2030 target, and the share count falls 1.5% a year as about $9 billion a year of repurchases outruns 2.7% gross dilution. EPS grows from [[Base.eps0]] to [[Base.eps]], [[Base.cagr]] a year. At 18 times, below today's 19.6 times on the same earnings, the stock is worth [[Base.value]] in FY2032.

::scenarios

::return_math

The price is gloomier than my Base. To earn 9% at an 18 times exit, Salesforce needs FY2032 EPS of about [[Priced-in.eps]], roughly [[Priced-in.cagr]] a year, which is Apps growth near 4.5%, Data growth near 11% and a margin near 27%. That is a path between my Bear and my Base, and as odds the price implies a [[implied_bear]] chance of the Bear against the 35% I assign.

To earn 13% a year, Salesforce would need about [[Hurdle.eps]] of EPS in FY2032, which is approximately my Base. Weighting the cases 20% Bull, 45% Base and 35% Bear gives a core value of [[core_pw_ev]], plus [[optionality_value]] for the strategic-investment portfolio (80% of $11 a share after tax), for a probability-weighted value of about [[pw_ev]] and an annual return of [[pw_return]] at the December 2 close. The price at which the same case clears 13% is about [[entry]]. The cross-check is earnings power value, which values today's normalized earnings at no growth: $110 a share on earnings after stock compensation, $139 on owner earnings, so between 28% and 43% of the price pays for growth. The Bear of [[Bear.value]] sits at the top of that range because it still assumes 3.6% growth. Competence is Edge: I cannot judge how fast agents will do unattended work, and the Bear carries that.

## Final Words {#final}

Salesforce is a better business than the stock suggests and a riskier balance sheet than the margin story suggests. The market has two things right. The seat model is under real threat from agents, and the numbers that would settle it are not disclosed. And $39 billion of debt plus a continuing deal program is a different risk from the one Salesforce carried in 2023. The market has one thing wrong, which is how little it asks for. After the fall in after-hours trading, the price implies about a 46% chance of the Bear, against the 35% I assign, and the company has just retired 14% of its shares at about the price it trades at.

The verb at the $192.37 close is Watch, because the probability-weighted return of [[pw_return]] is just under 13% and the entry price is [[entry]]. The after-hours price of $171.91 is below that entry, and if it holds at the open the same model gives about 14% a year, which makes it an Initiate. I would not argue with either reading. The verb is probability-fragile, because the break-even odds of the Bear are [[breakeven_bear]] against the 35% I assign, and the Bull value of [[Bull.value]] against the Bear of [[Bear.value]] gives a reward-to-risk ratio of [[rr]] at the close.

What would change my mind comes in three parts, each with its date. First, the fourth-quarter print in late February: cRPO growth of at least 9% and revenue at or above the low end of the guide, with a first-quarter guide for organic subscription growth of at least 9%. Second, the fiscal 2028 guide in the same release: non-GAAP margin at least 34.3% and free cash flow growth of at least 4%, with GAAP margin no lower than 20%. Third, Braze closing in fiscal 2028 without a new debt-funded buyback, with diluted shares no higher than 810 million. Here are the three tests written as kill criteria, each with its consequence fixed in advance:

::tests

## Appendix: The Numbers {#numbers}

The tables below carry the framework's required numbers. The argument for each is made in the chapters above.

### Five-year record

::table five_year

Return on invested capital on a financing-side build is about 10% GAAP and 12% core, with a large goodwill base ($62.7 billion). The three-year incremental figure is distorted: invested capital was flat over fiscal 2023 to 2026 because buybacks shrank equity as fast as acquisitions added goodwill, and the rise in NOPAT is margin recovery, not return on new capital. The reinvestment rate is under 25%, so the compounder flag does not apply. Cycle position: not applicable, since the margin trend is structural, not cyclical; GAAP margin of 20.1% is at the top of its ten-year range because fiscal 2020 to fiscal 2022 were depressed by acquisition amortization and stock compensation.

### Growth levers

::table levers

Price and mix and the data layer carry the Base, and Apps seat growth is close to zero in it. The Bull adds agent consumption at scale and Braze and Slack cross-sell. Adjacency: Informatica, Fin and Braze share customers and the data layer with the core, so they are adjacencies and not diversification.

### Moat, customer and profit pool

::table moat

### Competitors

::table competitors

### Risks and triggers

::table risks

Reflexive loop: none at the company level, because Salesforce has no funding need. Ruin path: none inside five years; the nearest maturity is $6.0 billion in fiscal 2029 against $14 billion of annual free cash flow.

### Catalysts

::table catalysts

### Sentiment and positioning

::table sentiment

## Sources {#sources}

::sources

::disclaimer
