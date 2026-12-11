# Best AI FinOps Agent for AWS: Is AWS's Own Agent Enough? Preview Limits, Unpublished Pricing, and Five Questions That Decide It

For most AWS teams, the strongest starting point is now AWS's own agent. AWS Ops Agent for FinOps (preview) investigates cost anomalies, answers cost questions in plain language, and delivers scheduled reports built from the same Cost Explorer and Cost Anomaly Detection data your FinOps team already trusts. If every account you care about sits inside one AWS Organization and your engineers work in Jira and Slack, that covers the core loop without a third-party contract.

Two facts decide whether it is enough for you: it exists only as a preview in a single AWS Region, and AWS has not published a price for it. So "best" comes down to constraints you can check in an afternoon, not to a longer feature list.

What follows is a decision guide built from AWS's current documentation: what the agent does, where its reach stops, which teams it fits, and what to confirm before you plan a rollout around a preview service.

> **Quick answer**
> - **One AWS Organization, US-based data, Jira/Slack shop:** start with AWS Ops Agent for FinOps (preview), and get a written price quote from AWS before you build a process on it.
> - **Accounts spread across several organizations, or held by an MSP:** organization-wide coverage stops at your organization boundary.
> - **Cost data outside AWS** (Azure, GCP, SaaS contracts): the agent reads AWS cost services only.
> - **You need idle resources shut down, not a ticket about them:** look at execution-oriented tooling.
> - **The tool linked on this page is Wivy, an AI video, image and audio API — not a FinOps product.** I explain what it actually does further down, and why it is not ranked in this comparison.

## What AWS Ops Agent for FinOps is today

The product was renamed on 2 December 2026: AWS FinOps Agent became AWS Ops Agent for FinOps. The new name describes the architecture. It is a FinOps specialist that sits inside AWS Ops Agent, is built on Amazon Bedrock, and can be used two ways. You can work in its own console, create an agent space, chat with it, run automations and recurring reports, and connect Jira and Slack. Or, if your team already uses AWS Ops Agent, you add the FinOps specialist to an existing agent space and engineers ask cost questions in that chat instead of switching tools. Answers follow the connected agent space's permissions.

The same December update added organization-wide coverage. One agent, set up from the management account or a delegated administrator account, gets read-only access to cost and usage data in member accounts plus CloudWatch metrics and CloudTrail activity for investigations. It answers questions from Cost and Usage Report data at line-item detail, so cost by resource and cost by tag are both answerable. Savings Plans recommendations and Savings Plans purchase analysis arrived in the same release.

| Capability | What it does | What has to be true |
| --- | --- | --- |
| Event-triggered investigation | Listens for Cost Anomaly Detection events or AWS Budgets alert thresholds, correlates the cost change with CloudTrail API activity, returns likely root cause and responsible owner, optionally files a Jira ticket or posts to Slack | CloudTrail permissions enabled; you can filter on dollar thresholds in the automation prompt |
| Natural-language cost questions | Breakdowns by service, account, Region or tag, period comparisons, Savings Plans and Reserved Instance utilization | Cost Explorer data access |
| Recurring reports | Daily, weekly or monthly reports in HTML, PDF or PPT with summaries, breakdowns, trends, month-over-month comparisons and forecasts; defaults to HTML; runs a quality check before delivery | A schedule; sample reports can be uploaded as context files to match your format |
| Optimization aggregation | Pulls Cost Optimization Hub and Compute Optimizer recommendations into a Jira ticket, each with affected resource, current vs recommended configuration, estimated monthly savings, effort and guidance | Jira connection if you want the ticket |
| Resource-level attribution | Data Hub connects cost to individual resources, supports chargeback and unit-cost tracking | A Data Hub dataset |

The integration list is short and entirely AWS-native: Cost Explorer, Cost Anomaly Detection, Cost Optimization Hub, Compute Optimizer, CloudTrail, Organizations, Data Hub, and AWS Ops Agent itself.

## The three limits that decide the purchase

Feature lists rarely mention these, and each one can send you looking elsewhere.

**Preview status and a single Region.** AWS states the agent is available in preview in US East (N. Virginia). For a US-based team with centralized billing, that is a minor detail. For a European company with data-residency commitments, or a team whose engineers need answers inside a latency-sensitive incident channel, it is a blocker until AWS expands availability. Preview also means no general-availability commitment: feature names, permissions setup and API behavior can change between now and launch.

**Everything it knows comes from AWS cost services.** Cost Explorer, Cost Anomaly Detection, Cost Optimization Hub, Compute Optimizer, CloudTrail, the Cost and Usage Report, CloudWatch, Organizations. Cross-account visibility depends on Organizations, so accounts in a separate organization, accounts a consultancy manages for you, and spend that never appears on an AWS bill are outside its field of view. The documentation describes AWS accounts only; I would not claim it can never handle another cloud, but nothing in the current material suggests it does.

**No published price.** The product page, the What's New announcement and the user guide describe capabilities and permissions in detail, and none of them states a price, a free allowance or a billing model. That is normal for a preview, and it means you cannot compare this agent on cost until someone at AWS tells you. Ask for the number in writing, along with what happens to it at general availability.

## Where it actually earns its place

The value is delivery into the tools engineers already open, not another dashboard nobody checks. AWS publishes five customer statements on its product page, and they all describe the same pattern: the investigation ends in a Jira ticket or a Slack message aimed at the person who owns the resource.

Convera's infrastructure and operations leader, Ramesh Singaraj, describes the target as small unintended cost changes caught before they compound, with a ticket going to the owning engineering team "instead of a shared queue that nobody watches." AVIV Group's FinOps director, Jordi Espasa, runs a central team supporting hundreds of accounts and describes the agent answering engineer questions about on-demand versus Savings Plans pricing and why an anomaly fired, using the company's own account-to-business-unit mapping. Workday's Serjesh Sharma says monthly report assembly that used to take hours of dashboard work now starts from a natural-language prompt. Those are vendor-published quotes, not independent reviews, and they describe early-adopter experience rather than measured savings.

The mechanism behind the first quote is worth knowing: when CloudTrail permissions are on, the agent searches event history for API activity correlated with the cost change, works out whether the increase came from higher usage, higher rates or both, and reports the change that likely caused it along with the responsible owner.

## Five questions that settle the choice

1. **Are all your accounts inside one AWS Organization?** If yes, one agent set up from the management account covers member accounts, including ones you add later. If your accounts live in several organizations, or a partner owns the payer account, the coverage stops at the boundary and you are back to stitching data together yourself.
2. **Do you want investigation or remediation?** The agent investigates, attributes and files tickets. Turning off an idle EC2 instance remains a workflow outside it. Teams whose main pain is unfinished cleanup work need something that executes, not something that reports.
3. **Where can the data sit, and where are your engineers?** Preview availability in US East (N. Virginia) is the constraint to check against your residency policy and your incident response expectations.
4. **Is Jira or Slack where work actually happens?** The closed loop is the selling point. If your tickets live in ServiceNow and your chat in Teams, you keep the investigation quality but lose the delivery advantage that makes the agent worth adopting.
5. **Do you need cost data from outside AWS?** Committed cloud spend across two providers, SaaS line items, or vendor contracts that never touch an AWS bill require a different data layer.

## Who should skip it

A team with one or two AWS accounts, a stable bill, and a monthly review that already happens will spend more time on IAM permissions, agent space setup and anomaly detector configuration than it saves. Cost Explorer, Budgets alerts and a short monthly meeting cover that shape of estate.

The same applies to teams that need a working GA product with a contract and a support tier today. Running a preview is a deliberate choice to accept change.

## FAQ

**Is the AWS FinOps agent free?**
No price, free tier or billing model appears in AWS's product page, What's New post or user guide, so nobody outside AWS can answer this from public sources. Treat it as unpriced until your account team gives you a figure, and ask specifically how preview usage is billed and what changes at launch.

**Does it work across multiple AWS accounts?**
Yes, since 2 December 2026. One agent configured from the management account or a delegated administrator gets read-only access to cost and usage data in member accounts, plus CloudWatch metrics and CloudTrail activity for investigations, including accounts added afterward.

**Can it open Jira tickets automatically?**
Yes. Anomaly investigations can file a Jira ticket or post to Slack, and optimization recommendations from Cost Optimization Hub and Compute Optimizer can be summarized into a Jira ticket for the engineering team.

**What is the difference between AWS FinOps Agent and AWS Ops Agent for FinOps?**
They are the same product. AWS renamed it on 2 December 2026 to reflect that FinOps is now a specialist inside AWS Ops Agent, and shipped organization-wide coverage, Data Hub attribution, the AWS Ops Agent integration, Budgets threshold triggers and Savings Plans analysis in the same release.

**Does it cover Azure or Google Cloud?**
The documentation describes AWS accounts, AWS Organizations and AWS cost services only. There is no multi-cloud coverage described anywhere in the current material.

**What reports does it produce?**
HTML, PDF or PPT, scheduled daily, weekly or monthly, with cost summaries, breakdowns by service, account, Region or tag, trends, month-over-month comparisons and forecast projections. HTML is the default when you do not specify a format.

## About the tool linked on this page

Wivy is an AI media platform, not a FinOps product. It puts video, image and audio models behind one account, with a web app, an API key and an MCP connector that lets Claude, ChatGPT and Cursor call it. A third-party review published in December 2026 describes the entry point as a pay-as-you-go pack of 2,000 credits for $15, subscription plans from $39 a month, or $21 a month when billed yearly, with the same reviewer reporting no free trial and a no-refund policy on payments. Credit expiry is described differently on the pricing page and in the terms, so check what checkout says before you top up.

It does not read Cost Explorer, does not touch Cost Anomaly Detection, and cannot file a ticket against a cost spike. If your problem is AWS spend governance, it will not solve it, which is why it does not appear in the comparison above.

Where it does fit: marketing and product teams generating ad creative, product shots or demo video who want one API across several models instead of a separate account per vendor.

👉 [See Wivy's current plans and credit pricing](https://wivy.ai/?ref=likk)

## The final rules

**One to two AWS accounts, simple bill, no engineering capacity for setup:** stay with Cost Explorer and Budgets, and revisit when the account count grows.

**All accounts in one AWS Organization, engineers in Jira, US-based data:** AWS Ops Agent for FinOps (preview) covers anomaly investigation, cost questions and scheduled reporting with no third-party contract. Confirm the price before you commit a process to it, since nothing public states one.

**Accounts outside your organization, cost data from more than one cloud, or a requirement to remediate rather than report:** you need a third-party platform, and the evaluation should start with how it ingests non-AWS billing data and whether it can act, not with how its chat interface looks.

Three things to confirm before any purchase, including the free-looking one: the price in writing, what the preview-to-GA transition does to that price, and whether billing scales with account count or with data volume. Those three answers change the total far more than the feature comparison does.

If what you actually came for was the video and image generation API linked on this page rather than an AWS cost agent, 👉 [start with Wivy's credit pack and plan options](https://wivy.ai/?ref=likk).
