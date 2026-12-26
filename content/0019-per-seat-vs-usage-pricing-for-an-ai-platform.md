---
title: Per-seat vs usage pricing for an AI platform
group: AI PM Cases
order: 19
---
# Per-seat vs usage pricing for an AI platform

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your AI platform (APIs + workspace for building internal AI apps) must choose pricing: per-seat, usage-based, or hybrid. Objective: pricing that grows with customer value, protects margin against inference cost, and does not throttle adoption. Constraints: usage per seat varies 100×, enterprise procurement loves predictability, developers hate surprise bills, model costs fall over time.

## Clarifying questions
- Who is the buyer: IT platform team, department, developers?
- Value metric: seats, apps deployed, tasks automated, tokens?
- Cost structure: inference per request, support per account, platform fixed costs?
- Customer segments: SMB self-serve vs enterprise contracts?
- Competitive pricing anchors customers will compare against?

## Structure
1. Map value, cost, and predictability per segment.
2. Model revenue/margin under seat, usage, hybrid with usage distribution.
3. Design hybrid: platform fee + included usage + overage, with caps.
4. Migration and grandfathering plan.

## Model solution
Hypothetical usage distribution across 1,000 accounts: median account 20 seats, 50k requests/month; p90 account 80 seats, 2M requests/month (automation-heavy); inference cost $0.004/request average. Median inference cost $200/month; p90 $8,000/month. Pure per-seat at $30: median account pays $600 (healthy margin), p90 pays $2,400 against $8,000 cost — the best customers bankrupt you. Pure usage at $0.01/request: median pays $500, p90 pays $20,000 — margin safe, but procurement cannot budget and developers ration experiments, killing platform adoption.

Hybrid design:
- **Platform/seat base:** $25/seat/month for workspace, governance, support — predictable, aligns with human value.
- **Included usage pool:** e.g. 2,000 requests/seat/month pooled at account level (pooling smooths individual variance).
- **Overage:** $0.008/request, volume-tiered down to $0.005 at scale, with budget alerts, hard caps optional, and committed-use discounts (prepay pool at 20% off) for enterprise predictability.
- **Outcome tier later:** per resolved task for agent products once attribution is trusted.

Hypothetical revenue: median account 20×$25 + overage (50k − 40k included)×$0.008 = $500+$80=$580, cost $200 inference + support allocation — margin healthy. P90: 80×$25=$2,000 + (2M−160k)×~$0.006 tiered ≈ $11,040 → $13,040 revenue vs $8,000 inference — margin protected, customer still pays less than pure usage list. Adoption protected because included pool makes experimentation feel free at the margin for typical teams.

Governance features are pricing features: real-time usage dashboard, per-app/per-team budgets, alerts at 80%, sandbox credits. Enterprise: annual commit with true-up, price protection 12 months, model-cost pass-through clause capped.

Test: new self-serve cohorts randomised seat-heavy vs hybrid framing; enterprise via deal-desk pilots. Metrics: revenue per account, gross margin by decile, adoption (apps deployed), bill-shock tickets, expansion rate.

## Diagram

```text
[Account] --> [Seat base: workspace + governance]
                    |
                    v
        [Included usage pool, pooled per account]
                    |
          +---------+----------+
          | within pool        | over pool
          v                    v
   [Experiment freely]  [Tiered overage + budget alerts + caps]
                    |
        [Margin by account decile] --> [Committed-use discounts]
```

## Two alternates, and when each wins
- **Pure per-seat, unlimited.** Wins if inference cost per seat is tiny and uniform (lightweight copilot); loses catastrophically with automation-heavy accounts.
- **Pure usage (token/request).** Wins for developer APIs with no human workspace; loses predictability and experimentation incentives in enterprise platform sales.

## Metrics and guardrails
Gross margin by usage decile, revenue retention, apps per account, overage share of revenue, budget-alert engagement, churn by pricing cohort. Guardrail: no account margin-negative for 2 consecutive months without a plan conversation.

## Scaling and deployment — AWS / GCP / Azure
Metering pipeline is core infrastructure: idempotent request counting, per-tenant attribution, near-real-time billing data. Cloud marketplaces (AWS/GCP/Azure) can be a channel for enterprise commits; model serving costs differ by cloud/region and must feed tier pricing.

## Traps
- Pricing seats while costs scale with automation.
- Token pricing customers cannot forecast or control.
- No pooling, so one power user triggers overage resentment.
- Unlimited promises in enterprise contracts without fair-use.
- Ignoring falling model costs — build margin sharing into renewals.

## Follow-ups, with answers
**Enterprise demands flat fee.** Offer committed pool with overage cap and true-up; flat unlimited only with usage ceiling in contract.
**Developers ration usage anyway.** Included pool, sandbox credits, and per-team budgets with alerts reduce fear; show cost per app value.
**Model costs drop 50%.** Share via larger included pools at renewal; keep margin, buy loyalty.
**Competitor is pure seat.** Compete on total cost for automation-heavy accounts and governance; do not match a model that loses money on your best customers.

## Rollout and decision timeline
Month 1: metering and usage dashboards for existing accounts in shadow billing mode — show customers what hybrid pricing would have charged, gather reaction before money moves. Month 2: new self-serve signups on hybrid with framing test; enterprise pilots with committed pools and caps negotiated deal by deal. Month 3: migration offer for existing accounts with grandfathering window and margin analysis by decile; nobody's bill jumps without notice and a usage explanation. Gate metrics: gross margin by decile, adoption of apps per account, bill-shock tickets, expansion revenue. Sensitivity: if inference costs fall faster than expected, included pools grow at renewal rather than prices dropping mid-contract; if a few accounts dominate cost, committed-use tiers convert them from risk to anchor revenue. Pricing council reviews decile margins quarterly.

Pricing communication deserves the same rigour as pricing maths: customers should be able to predict next month's bill from this month's usage dashboard within a narrow band. Publish worked examples for small, median, and heavy accounts; show included-pool consumption in real time; and make overage opt-in with caps the default for self-serve. Every surprise bill creates a support ticket and a churn conversation, while predictable overage from genuine growth is usually accepted — the difference is whether the customer felt in control before the invoice arrived.

## Rubric (/100)
Value/cost/predictability mapping 25 · distribution-based modelling 30 · hybrid design with pooling/caps 25 · testing and migration 10 · margin guardrails 10.

## 60–90 second closing
"Seats predict revenue, usage predicts cost, and they vary independently — hypothetically a p90 account costs $8,000 a month in inference while paying $2,400 in seat fees, so pure seat pricing loses money on your best customers, while pure usage scares procurement and throttles experimentation. Hybrid wins: $25 per seat for the platform, a pooled included-usage allowance so typical teams experiment freely, tiered overage with budgets, alerts and optional caps, and committed-use discounts for enterprise predictability. Median and p90 accounts both stay margin-positive, adoption is protected, and metering plus dashboards make the bill feel controlled rather than surprising."
