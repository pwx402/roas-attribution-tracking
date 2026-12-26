# ROAS Tracking Tool: What Actually Makes One Accurate, What Cometly Costs, and How to Choose Without Overpaying

If you are comparing a ROAS tracking tool for subscriptions, B2B sales, or a business where revenue arrives after the first click, **Cometly is a serious option**. Its strengths are first-party and server-side tracking, connecting leads and sales back to their original marketing source, and sending conversion data to advertising platforms. It is less straightforward as an instant, self-service purchase: Cometly does not publish a price list, and its current offer combines attribution software with optional AI marketing agents.

For a Shopify-only store that mainly wants order-level attribution and profit reporting, another tool may be faster and cheaper to adopt. For mobile apps, a specialist built around app-store and subscription revenue may fit better. The right choice depends less on whose dashboard looks most convincing and more on **where your revenue is recorded, how sales are closed, and whether the reported numbers reconcile with your finance data**.

Disclosure: I use affiliate links on this page. If you become a Cometly customer through one, I may earn a commission. My incentive is for you to pick a setup you keep, not one you cancel after the first invoice.

👉 [Open Cometly’s official site to request pricing and see the current plans](https://www.cometly.com/?fpr=li-d48998)

## Cometly plans and current pricing

Cometly’s official pricing page describes three tiers. It does **not** publish dollar amounts, a standard billing cycle, or a self-service checkout for these plans. Pricing is tailored to each business and quoted before you start.

| Plan | Price and billing | Key differences | Official link |
| --- | --- | --- | --- |
| **Pro** | Custom quote. Priced according to the traffic you track. Billing period is not published. | The data platform on its own: accurate tracking, every lead, call and sale tied to its source, plus dashboards and reports. Setup is done with Cometly’s team. | [ Get a Pro quote on Cometly’s official site](https://www.cometly.com/?fpr=li-d48998) |
| **Core** | Custom quote. Cometly says pricing depends on traffic tracked and the agents it runs. Billing period is not published. | Everything in Pro, plus the marketing agent platform: Henry, Cometly’s AI agent, and marketing agents built and run with Cometly’s team. Includes strategy, implementation, shared memory and ongoing tuning. Cometly says the first agents are live in **7 to 10 days**. | [ Ask for a Core quote and agent scope](https://www.cometly.com/?fpr=li-d48998) |
| **Enterprise** | Custom quote. Higher traffic and AI usage are included in the tier description; billing period is not published. | Everything in Core, plus agents for every department, custom internal apps, custom agent and integration builds, a dedicated solutions engineer and success manager, SSO, two-factor authentication, and data warehouse sync with Snowflake or BigQuery. | [ Request an Enterprise quote](https://www.cometly.com/?fpr=li-d48998) |

The most important buying distinction is between **Pro and Core**. Pro is the tracking and attribution data platform. You are not required to buy AI agents merely to get Cometly’s underlying marketing and sales data. Core adds the agents and the team work around them. Enterprise is for company-wide agent deployment, heavier security and data requirements, and deeper implementation support.

Before accepting a quote, ask for these items in writing:

- Whether the quoted price is monthly or annual, and the minimum contract length.
- The traffic allowance, how traffic is measured, and what happens when you exceed it.
- For Core or Enterprise, which agents are included, how AI usage is metered, and what additional agents cost.
- Whether implementation is included and exactly what “done with you” covers.
- Renewal pricing, notice deadlines, cancellation terms and any price increases after the first term.
- Which integrations, attribution models and server-side destinations are included in that specific quote.

Cometly’s pricing page mentions approval before anything goes out from its agents. That is worth preserving in your agreement: define which actions require human approval, including sending messages, publishing content and making changes to campaigns.

## Why the ROAS in your ad account often disagrees with your bank balance

ROAS is simple arithmetic:

**ROAS = attributed revenue ÷ advertising spend**

Spend $20,000 and attribute $80,000 in revenue to those ads, and the result is **4.0x**. The hard part is not division. It is deciding which revenue belongs in the numerator, which costs belong in the denominator, and which sales were genuinely caused by advertising.

Each ad platform has an incentive and a technical reason to report credit generously:

- Meta may count a conversion after a view as well as a click, depending on the attribution settings.
- Different platforms use different attribution windows.
- A customer may click a Google ad, later click a Meta ad, and finally convert. Both platforms can claim the same order.
- Browser pixels lose data to consent choices, browser privacy restrictions and ad blockers.
- A browser purchase event and a server purchase event can be counted twice unless they are properly deduplicated.
- A dashboard may record the first payment while subscription renewals, upsells or refunds appear somewhere else.

This is why summing the revenue claimed by Meta, Google and TikTok can produce more revenue than your store or payment processor actually received. It does not prove that every individual platform number is useless. It proves that their reports are not additive.

A credible ROAS tracking tool should therefore answer five questions clearly:

1. **What is the denominator?** Does revenue begin with actual orders, signed contracts or collected payments, or with browser events?
2. **What happens to unmatched revenue?** Good reporting distinguishes revenue attributable to advertising from revenue it could not match. Hiding the unmatched share makes attribution look cleaner than it is.
3. **Which touch gets credit?** First touch, last touch, linear and other models distribute credit differently. Changing the model should redistribute credit, not magically increase total company revenue.
4. **Can it handle the sales cycle?** For a subscription or B2B business, a lead may become a customer weeks later and then generate renewals. Connecting the original click to closed revenue is much harder—and more useful—than merely reporting cost per lead.
5. **Does it feed better data back to ad platforms?** Server-side conversion delivery and deduplication can help ad platforms optimize using sales they would otherwise miss. That does not make the platform’s own attribution report an independent measurement of causality.

### ROAS is not profit

A campaign with positive revenue ROAS can still lose money. Product costs, fulfillment, shipping, payment processing, refunds, agency fees and sales commissions all sit between revenue and profit.

A more useful starting point is break-even ROAS based on your pre-ad contribution margin:

**Break-even ROAS = 1 ÷ pre-ad contribution margin**

If you keep 60 cents of each revenue dollar before advertising costs, your break-even is approximately **1 ÷ 0.60 = 1.67x**. At that margin, a campaign reporting 1.2x ROAS is not “close to break-even”; it is losing money on each sale. A blanket rule that labels everything below 1.0x as unprofitable is only revenue-based arithmetic, not business economics.

You should also look alongside ROAS at:

- **Blended revenue ROAS or MER:** total revenue divided by total advertising spend. It avoids giving one channel sole credit for a sale another channel influenced, but it can rise or fall for reasons unrelated to ad efficiency.
- **New-customer CAC:** advertising and acquisition costs divided by new customers. ROAS can look healthy when existing customers dominate a retargeting campaign.
- **Profit or contribution after ad spend:** closer to what finance cares about than revenue alone.
- **LTV and payback period:** especially important for subscriptions, where first-month revenue may understate the value of a customer—or overstate it if churn is high.
- **Incremental return:** revenue caused by advertising, not merely revenue correlated with an ad interaction. Attribution models estimate credit; incrementality tests try to establish causation. They answer different questions.

## Where Cometly fits in that picture

Cometly’s current positioning is broader than an ecommerce ROAS dashboard. Its official information describes a marketing and sales data platform that connects website tracking, ad accounts, CRM and payments so leads, calls and sales can be tied to their source.

Its tracking combines a **first-party Cometly Pixel** with **server-side event delivery**. The stated purpose of the server-side component is to keep tracking working where browser-only approaches face ad blockers and browser privacy limits. Cometly also describes cross-domain journey handling, so a customer moving between domains does not necessarily fragment into separate, disconnected journeys.

For businesses with a CRM or payment-led revenue model, the relevant question is not only “which ad got the form fill?” It is “which marketing source preceded the customer who actually paid?” Cometly’s Stripe and CRM orientation supports that kind of reporting. Third-party comparisons of the platform also describe native Stripe revenue attribution and mapping for HubSpot and Salesforce lifecycle stages through to closed revenue. If closed-won revenue or recurring revenue is a deciding requirement for you, confirm the exact stages, fields and revenue events supported in your Cometly demo rather than relying on a generic integration logo.

Cometly can send deduplicated conversions back to advertising platforms through server-side connections. Third-party reporting specifically identifies Meta, Google, LinkedIn and TikTok. This closed-loop step matters because there are two separate jobs a ROAS tracking tool can perform:

- **Measurement:** giving your team reports you can reconcile with revenue.
- **Activation:** sending conversion information back so ad-platform algorithms can optimize toward valuable outcomes.

A tool can do one well and the other poorly. During an evaluation, ask Cometly to demonstrate both with your own stack. For example, trace one test lead from its original ad click through CRM stages to a closed sale, then verify what conversion event was sent back to each ad platform and how duplicates were prevented.

## What Cometly’s AI-agent tiers change—and what they do not

Cometly’s official material makes a deliberate distinction between an AI assistant and its agent offering. An assistant waits for someone to start a chat and supply context. Cometly’s agents are described as ongoing workers operating on shared marketing and sales data, with goals, schedules and a common memory of business rules and preferences.

Its implementation process has five stages:

1. **Strategy:** Cometly’s team learns the business, goals and economics, then identifies where agents could add revenue.
2. **Data:** tracking is configured on the site and server, and ad accounts, CRM and payments are connected.
3. **Systems:** tools, rules, approval requirements and team preferences are placed into shared memory.
4. **Agents:** individual agents are built with a job, goal and schedule, then tested with the customer.
5. **Growth:** Cometly reviews what the agents contribute, tunes them and proposes further agents.

The stated **7 to 10 days** refers to getting the first agents live after this setup process. It is not a promise that your historical attribution will be complete, every integration will be finished, or incremental revenue will be proven within that period. Independent review data also suggests budgeting more flexibility: Cometly’s G2 listing shows an average reported implementation time of **one month**. That is an average based on user reviews, not a contractual delivery time.

G2 currently lists Cometly at **4.8 out of 5 from 36 reviews**, and reviewers’ perceived-cost indicator is **$$$$$**. The review base is relatively small, and much of the visible review text dates from 2023 and 2024, with only one review shown from the last 12 months. Treat the rating as a positive but limited signal—not a substitute for references from businesses with your sales model and current product setup.

For a buyer interested mainly in attribution, the presence of AI agents should not be the deciding factor. A good data platform remains valuable if you never use an AI agent. Conversely, an agent cannot repair ambiguous revenue definitions, poor UTM discipline or a CRM full of unassigned leads. Cometly itself emphasizes that agents depend on clean underlying data.

## When Cometly is likely to be worth a quote

Cometly deserves to be near the top of your list if several of these describe your business:

- Revenue comes from **subscriptions, demos, sales calls or closed-won deals**, rather than only immediate ecommerce checkout orders.
- Stripe, a CRM and multiple advertising channels all hold pieces of the customer journey.
- Leads convert days or months after the original click, making simple last-click platform reports misleading.
- You need first-party and server-side tracking without building and maintaining the whole pipeline internally.
- Your team wants attribution reports connected to downstream revenue, and you are willing to pay for implementation support.
- You see potential value in managed marketing agents, or you want the option to add them later without replacing your tracking foundation.

It is a weaker fit if you need a public monthly price you can put on a card in five minutes, want to test extensively without a sales process, or run a very small account where custom software plus implementation cannot be justified by the expected improvement.

Spending level matters less than **economics**. A company spending $15,000 a month but earning little from incremental attribution improvements should be cautious about a costly platform. A company spending the same amount on leads that close three months later may benefit substantially from even a modest improvement in budget allocation. Before signing, estimate value using your own numbers: media spend influenced, expected waste reduction, gross margin per customer, implementation fees and subscription cost. Do not use a generic “average lift” claim as your business case.

## Fair alternatives, and when another tool makes more sense

No single ROAS tracking tool is best for every revenue model. These alternatives are worth knowing about; pricing details below are only included where the vendor publishes them.

| Tool | Strongest fit | Useful details and trade-offs |
| --- | --- | --- |
| **TrueROAS** | Shopify and WooCommerce stores focused on order-level attribution and ad-platform feedback | Matches reporting to store orders and counts each order once. The vendor states free-forever access at any store size, roughly **3-minute** setup, backfilling of the previous **30 days** of orders and updates every **6 minutes**. It offers MER, creative reporting and, on paid tiers, LTV and profit-related reporting. Paid plans are described as roughly half Triple Whale’s price, but an exact paid price is not given in the material reviewed. Its free offer and store-centric focus can be more attractive than a custom-quote platform for a straightforward ecommerce operation. |
| **RedTrack** | Teams running many ad networks, native ads, upsells or subscription funnels | Pulls spend from **20+** ad platforms and reports ROAS by campaign, ad set and ad, with native performance down to site or widget. It includes purchase revenue, upsells and subscriptions on the ad that won the original order, plus rules and MCP access on every plan. Its FAQ gives normal spend updates of roughly **30–60 minutes**, with **5-minute** updates through a cost-update add-on. It offers a **14-day** free trial with no credit card and a separate Relay free-forever option. Stronger for media buyers needing granular native-ad and funnel reporting than for someone whose main problem is CRM lifecycle revenue. |
| **ROASSensor** | App-first teams, subscription apps and smaller teams wanting a free attribution product | Currently free with all features included, no credit card and no caps on apps, ad accounts or teammates. Supports spend from Meta, Google Ads, TikTok, Apple Ads, AppLovin, Unity Ads and Mintegral, with revenue from Stripe, RevenueCat, App Store, Google Play or a server. Offers last-touch, first-touch, linear and time-decay models and explicitly reports unmatched revenue. Its standard break-even warning uses **1.0x ROAS**, so apply your own margin-based break-even before cutting campaigns. Cometly confirms future pricing has not been decided; ROASSensor likewise says its future paid plans and prices are undecided, so free should not be treated as a permanent contractual guarantee. |
| **AnyTrack** | Ecommerce, affiliate marketing and lead-generation businesses needing server-side revenue connected to ad spend | Connects spend from platforms including Meta, Google and TikTok with revenue from Shopify, CRMs and affiliate networks. Its affiliate focus includes commissions from ClickBank, CJ Affiliate, ShareASale and Impact. It describes spend syncing hourly and revenue returning to ad platforms through Conversion APIs. That makes affiliate commission reconciliation a central strength. Pricing is not provided in the reviewed official feature material, so it requires a separate pricing check. |

If your store is Shopify and your primary question is “which ad produced this order?”, TrueROAS may give you a more direct answer with less implementation overhead. If your funnel includes native advertising, upsells and rebills, RedTrack’s reporting granularity may matter more. If you are an app publisher and budget is the constraint, ROASSensor’s current free terms are unusually broad. Cometly becomes more compelling when the difficult part is the **multi-step revenue journey across website, CRM and payment systems**, or when you also want its managed agent offering.

## A practical way to evaluate Cometly before signing

Ask Cometly to run a demonstration using a sample of your actual funnel, not only its standard dashboard. Bring these scenarios:

**One lead with a delayed sale.** Show an ad click that creates a lead today and a closed deal 45 days later. Can Cometly retain the original source through the CRM stages and report revenue against the original campaign? Can it also show later touchpoints without destroying the original-source view?

**One purchase with recurring revenue.** Confirm which events count as new revenue, renewals and churn-related losses. Ask whether you can view ROAS using first-payment revenue and separate views including lifetime or cohort revenue.

**One order seen by both a pixel and a server.** Ask how deduplication works and how you can verify it. Check event IDs, event timestamps and the reporting visible inside the ad platform, not merely a success message in Cometly.

**One sale with an attribution dispute.** Have Cometly show last-touch and another model on the same dataset. Total attributed revenue should reconcile according to the model’s rules; only the distribution of credit should change.

**One unmatched sale.** Ask how revenue is treated when identity cannot be connected confidently. A trustworthy system does not force every dollar into a campaign merely to make attribution look complete.

**One privacy-sensitive visitor.** Confirm what is collected before and after consent, how consent integrations work, what happens when a visitor opts out, and how deletion requests are handled. If you operate in multiple countries, have the relevant settings reviewed by your own legal or privacy team.

Finally, ask for a report you can reconcile monthly. It should show total ad spend, total revenue from your financial source of truth, matched revenue, unmatched revenue and revenue claimed by each ad platform. Those figures will not always produce one beautiful number—but seeing the differences is the point.

## My recommendation

Choose **Cometly Pro** as your starting point for a quote if your main need is reliable marketing and sales attribution. Make the vendor demonstrate revenue reconciliation and CRM or payment tracking with your stack. Only add **Core** if you can name specific marketing jobs you want the agents to perform, assign owners to review them and attach measurable business outcomes to their work. **Enterprise** is for organizations that genuinely need company-wide agents, custom internal systems, dedicated support, SSO and warehouse-level data integration.

If your needs are mostly immediate Shopify order attribution, compare the free or self-service ecommerce options first. If you are app-first, test an app-focused alternative. There is no prize for buying the most complex platform.

If Cometly’s tracking model, revenue integrations and sales-assisted implementation match how you make money, the next step is to get a written quote for Pro and Core side by side. That lets you price attribution separately from AI agents instead of discovering the difference in your renewal bill.

👉 [Go to Cometly’s official site and request a Pro and Core quote](https://www.cometly.com/?fpr=li-d48998)
