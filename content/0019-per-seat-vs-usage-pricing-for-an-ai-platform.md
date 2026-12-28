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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the case numbers

The hybrid recommendation survives plausible swings, but the p90 account, not the median, sets the safety limit. At the stated inference cost of USD 0.004 per request, pure per-seat pricing at USD 30 breaks even at $30 / 0.004 = 7{,}500$ requests per seat monthly. The median account uses $50{,}000 / 20 = 2{,}500$ requests per seat, comfortably inside that line, whereas the p90 account uses $2{,}000{,}000 / 80 = 25{,}000$, more than triple it. That ratio, rather than seat count alone, is the early-warning variable to plot by decile.

Under the proposed hybrid, median revenue is USD 580 against USD 200 inference cost, so break-even inference cost is $580 / 50{,}000 = \text{USD } 0.0116$ per request, almost triple today's cost. The p90 account yields roughly USD 13,040 against USD 8,000, giving a much thinner ceiling:

$$
c^{*} = \frac{\text{revenue}}{\text{requests}} = \frac{13{,}040}{2{,}000{,}000} \approx \text{USD } 0.0065 \text{ per request}
$$

Three scenarios show where advice flips. First, if inference cost halves to USD 0.002, p90 cost falls to USD 4,000 and gross margin before support rises to about $69\%$; keeping overage unchanged would invite a competitor to undercut, so the right move is enlarging included pools at renewal. Second, if inference cost doubles to USD 0.008, median cost becomes USD 400 and margin shrinks to USD 180, while p90 cost becomes USD 16,000, exceeding USD 13,040 revenue by USD 2,960; tiered overage near USD 0.006 then sits below unit cost and must be repriced or capped by committed-use terms. Third, if median usage doubles to 100k requests with seats unchanged, revenue becomes $500 + 60{,}000 \times 0.008 = \text{USD } 980$ against USD 400 cost, so growth remains profitable; if p90 usage instead halves to 1M requests, revenue is about $2{,}000 + 840{,}000 \times 0.006 = \text{USD } 7{,}040$ against USD 4,000 cost. Recommendation flips only when sustained unit cost approaches USD 0.0065 for heavy accounts, or when requests per seat stay below roughly 7,500 across nearly all deciles, making simpler seat pricing viable.

### Failure drill: the automation whale

Pre-mortem: one enterprise customer wires a nightly batch job into the workspace, requests jump tenfold within a week, the pooled allowance evaporates by day three, and an uncapped overage invoice triggers a procurement dispute plus emergency churn threat. Detection thresholds: requests per seat above 15,000 monthly run-rate, pool consumption above $80\%$ before mid-cycle, any account forecast margin-negative, and bill-shock tickets above two per 100 accounts. The Pricing PM owns the alert review; Platform Engineering verifies metering idempotency so retries are not double-counted. Containment within four hours means pausing overage accrual at the agreed cap, switching the account to committed-pool pricing, and issuing a shadow invoice explaining the batch job's share by app. Rollback is contractual as well as technical: credit the disputed overage above cap, restore prior tier for one cycle, and require budget owners per app before uncapping. If metering is at fault, freeze invoices for affected accounts until recount variance falls below $0.1\%$.

### 30-60-90 day operating plan

Days 0-30, Pricing PM with Finance: shadow-bill all 1,000 hypothetical accounts, publish decile margin and requests-per-seat distributions, gate on metering accuracy above $99.9\%$ and dashboard forecast error within $10\%$. Days 31-60, Growth PM with Sales Engineering: launch hybrid to new self-serve cohorts and five enterprise pilots; gates are apps deployed per account not falling, overage share of revenue tracked weekly, and zero uncapped surprise bills. Days 61-90, Pricing PM with Customer Success: migrate existing accounts with grandfathering, review every margin-negative account, and decide pool size for renewal; gate is no decile margin-negative for two consecutive months and expansion revenue at least matching the seat-only control.

### Sources
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)

## Rubric (/100)
Value/cost/predictability mapping 25 · distribution-based modelling 30 · hybrid design with pooling/caps 25 · testing and migration 10 · margin guardrails 10.

## 60–90 second closing
"Seats predict revenue, usage predicts cost, and they vary independently — hypothetically a p90 account costs $8,000 a month in inference while paying $2,400 in seat fees, so pure seat pricing loses money on your best customers, while pure usage scares procurement and throttles experimentation. Hybrid wins: $25 per seat for the platform, a pooled included-usage allowance so typical teams experiment freely, tiered overage with budgets, alerts and optional caps, and committed-use discounts for enterprise predictability. Median and p90 accounts both stay margin-positive, adoption is protected, and metering plus dashboards make the bill feel controlled rather than surprising."
