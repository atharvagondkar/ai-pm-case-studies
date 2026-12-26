---
title: Outcome-based pricing for a support agent
group: AI PM Cases
order: 37
---
# Outcome-based pricing for a support agent

## Prompt, objective and constraints

You sell an AI support agent to mid-market SaaS companies. Prospects resist per-seat pricing ('your agent replaces seats') and per-conversation pricing ('you profit when our product breaks'). Sales proposes charging per resolved ticket. You own pricing design. Objective: align price with customer value while keeping revenue predictable and the metric ungameable — by either side. Constraints: resolution is partly outside your control, customers' ticket mixes differ wildly, and finance needs forecastable ARR. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- How is 'resolved' defined and verified — customer confirmation, no reopen in 7 days, agent action completed? I assume a composite with a reopen window.
- What share of tickets can the agent plausibly resolve per customer? Pricing must survive mix differences.
- What does a human-resolved ticket cost the customer today? That anchors willingness to pay.
- Who bears risk when the customer's product outage floods tickets? Pure outcome pricing can punish or enrich randomly.

## Structure

1. Define a resolution both sides can audit. 2. Price against the customer's avoided cost, with floors and caps. 3. Segment by ticket complexity so easy tickets do not subsidise hard ones. 4. Pilot with shadow billing before contracts depend on it.

## Model solution

Define resolution contractually: ticket closed by agent action or answer, no customer reopen within 7 days, no human agent touch, and CSAT not negative where surveyed. Each clause blocks a gaming path — closing fast and hoping, deflecting to a help article, or resolving angrily. Publish a per-ticket audit log the customer can sample; disputes get credited automatically below a threshold rather than argued.

Price against avoided cost. Hypothetical customer: 20,000 tickets/month, fully loaded human cost $14 per ticket, agent resolves 45% = 9,000 tickets. At $5 per resolution, customer pays $45,000 versus $126,000 human cost for those tickets — a clear win — while your delivery cost at $0.85 per attempted conversation across 20,000 attempts is $17,000, leaving healthy margin. But mix matters: password resets and complex billing disputes cannot share one price, or you will cherry-pick easy intents and the customer will route hard ones to you. Tier by intent complexity agreed at onboarding: $2 simple, $5 standard, $11 complex, with the tier mix re-baselined quarterly from actuals.

Predictability: add a platform fee (hypothetical $4,000/month) covering integration and minimums, plus a monthly cap at, say, 130% of forecast so an outage-driven ticket flood does not produce a shocking invoice — and a floor at 70% so your revenue survives their quiet month. Cap and floor convert outcome pricing from a gamble into a band both finance teams can model. Expansion then comes from resolution-rate improvement you can prove: if tuning lifts resolution from 45% to 52%, revenue grows because value grew, which is the story sales wants to tell.

Shadow-bill for one quarter: invoice on the old model, report the outcome model alongside, reconcile discrepancies with the customer weekly. Most pricing disputes are definition disputes discovered too late; shadow billing surfaces them while they are cheap.

## Sensitivity — what would change the decision

Sensitivity check: if resolution rate plateaus at 30% rather than 45%, outcome revenue per customer falls by a third while delivery cost barely moves, so the platform fee and floor carry the model. If human ticket cost is $6 rather than $14 — offshore or heavily templated support — willingness to pay per resolution compresses and tier prices must fall or the segment is wrong. Validate both numbers per prospect during discovery; pricing designed on the average customer fails at both tails of the mix.

## Diagram

```text
[Customer tickets] --> [Agent attempts resolution]
                              |
                    [Auditable resolution definition:
                     resolved + no reopen in window]
                              |
                    [Tiered price: simple / standard / complex]
                              |
                    [Platform fee + cap/floor band]
                              |
                    [Shadow billing pilot] --> [Contract on outcomes]
```

## Two alternates — when each wins

**Per-conversation pricing with resolution SLA.** Wins on simplicity and forecastability; loses the alignment story and invites 'you profit from our failures'. Choose for customers whose finance teams refuse variability. **Hybrid: platform fee plus outcome tiers (my recommendation).** Wins on alignment with bounded variance; loses on contract complexity and needs audit tooling. Pure outcome with no floor wins only when landing a flagship logo whose reference value exceeds revenue risk.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× customers, metering integrity is the product: immutable event logs per resolution, idempotent billing keys, and anomaly alerts when a customer's resolution rate jumps implausibly (gaming or a broken integration). Deployment: event pipeline through Kinesis/EventBridge, Pub/Sub, or Event Hubs into S3/GCS/Blob-backed billing stores; agent serving on Bedrock/Vertex/Azure OpenAI with per-customer cost attribution so margin per account is visible before the invoice is.

## Traps

- Defining resolution as 'chat ended', which rewards abandonment and deflection.
- One flat price across intents, guaranteeing cherry-picking accusations and mix disputes.
- No cap, so the customer's worst outage month becomes your best revenue month — and churn trigger.
- Letting the agent mark its own homework without customer-auditable logs.

## Follow-ups with model answers

**Customer routes only hard tickets to the agent, keeping easy ones for humans. Fair?** That is their right; tiered pricing and quarterly re-baselining handle it, and resolution rate by tier keeps the value story honest.

**Resolution rate drops because the customer's product shipped a bug. Who pays?** The floor protects you partially; beyond that, a shared-fate clause pausing outcome fees for declared incidents builds the trust that renewals need.

**How do you prevent your own team gaming resolution?** Reopen window, CSAT clause, customer audit rights and internal incentives tied to retained revenue, not raw resolution count.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Resolution definition | Auditable composite with reopen window and no-human-touch clause |
| Value pricing | Priced vs avoided human cost, tiered by complexity |
| Risk bounds | Platform fee, floor and cap making revenue forecastable |
| Trust mechanics | Shadow billing, audit logs, automatic dispute credits |

## 60–90 second closing

Outcome pricing works only if 'outcome' survives audit. I would define resolution with a reopen window and no human touch, tier price by ticket complexity, and bound the whole thing with a platform fee, floor and cap so neither finance team is gambling. On hypothetical numbers the customer pays $45,000 for work that cost $126,000, and we earn margin that grows when resolution improves. Shadow-bill a quarter first, publish the audit log, and let the definition earn trust before the contract depends on it.
