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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: where the band breaks

Take the blended standard price as the test case: $N=20{,}000$ tickets monthly, resolution rate $r$, price $p=\text{USD }5$, platform fee $F=\text{USD }4{,}000$, and attempt cost $c=\text{USD }0.85$. Monthly vendor gross profit before overheads is

$$
\Pi = F + prN - cN = 4{,}000 + 100{,}000r - 17{,}000.
$$

At the modelled $r=45\%$, revenue is USD 49,000 and gross profit USD 32,000, a $65.3\%$ margin. At $r=30\%$, revenue falls to USD 34,000 and profit to USD 17,000; at $r=20\%$, profit is only USD 7,000. Break-even is $r^*=(17{,}000-4{,}000)/100{,}000=13\%$, so the hybrid survives weak resolution provided attempt cost stays near USD 0.85. That proviso matters: if longer contexts and tool calls double $c$ to USD 1.70, delivery cost becomes USD 34,000 and $r^*$ rises to $(34{,}000-4{,}000)/100{,}000=30\%$. The recommendation then flips for any customer resolving below 30%: raise the platform fee, move that account to per-conversation pricing, or exclude expensive intents until automation improves.

The customer's flip point is different. Their avoided cost is $rN \times h$, where $h$ is human cost per ticket. At $r=45\%$ and $h=\text{USD }14$, avoided cost is USD 126,000 against a USD 49,000 invoice. Break-even human cost is $h^*=49{,}000/9{,}000=\text{USD }5.44$. With offshore support at $h=\text{USD }6$, avoided cost is only USD 54,000, leaving USD 5,000 before their integration effort; a modest CSAT dip erases the case. Tier mix creates a third sensitivity: shifting 1,000 resolutions from standard (USD 5) to complex (USD 11) adds USD 6,000 revenue, but if those tickets need three attempts each, extra delivery cost is $2{,}000 \times \text{USD }0.85=\text{USD }1{,}700$, still profitable; shifting them to simple (USD 2) instead removes USD 3,000. Quarterly re-baselining therefore protects margin only if intent classification accuracy is audited, not merely reported. The cap and floor also need stress-testing together: on a USD 45,000 outcome forecast, the 70% floor guarantees USD 31,500 and the 130% cap limits outcome fees to USD 58,500, so finance can model a USD 27,000 band rather than an open-ended exposure in either direction.

### Failure drill: the outage invoice

Pre-mortem: the customer's release breaks checkout, ticket volume triples for nine days, the agent confidently closes password and order-status tickets, but reopens spike on day eight, just outside a naive reporting view. Detection thresholds: reopen rate above $8\%$ of claimed resolutions in any rolling seven days, dispute rate above $2\%$, negative CSAT above $5\%$ of surveyed resolutions, or resolution rate moving more than 10 percentage points week on week. Any two triggers freeze outcome invoicing at the pre-incident forecast, switch the account to shadow billing, and page the Pricing PM and Customer Success lead. Containment is contractual and technical: declare the incident window, apply the 130% cap, credit disputed resolutions automatically, and suppress agent auto-close for incident-linked intents. Rollback means reverting that account to platform-fee-only billing until reopen rate stays below $5\%$ for fourteen consecutive days and a sampled audit of 200 tickets agrees with the meter on at least $98\%$ of cases.

### 30-60-90 day operating plan

Days 1-30, Pricing PM with RevOps and Finance: freeze the resolution definition, instrument reopen, human-touch and CSAT joins, and shadow-bill three design partners; gate is meter-to-CRM agreement above $98\%$ on sampled tickets. Days 31-60, Data Engineering and Support Operations: launch tier classification, per-account attempt-cost attribution and anomaly alerts; gate is classification precision above $90\%$ per tier and no account with negative gross margin unexplained. Days 61-90, Customer Success and Sales Engineering: convert partners whose $r$ exceeds $30\%$ and whose $h^*$ headroom is at least twofold, publish dispute-credit reports, and set quarterly re-baselining; gate is forecast error within $\pm 15\%$ and dispute rate below $2\%$. Accounts failing either economic gate stay hybrid-lite rather than forcing outcome pricing.

### Sources

- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Resolution definition | Auditable composite with reopen window and no-human-touch clause |
| Value pricing | Priced vs avoided human cost, tiered by complexity |
| Risk bounds | Platform fee, floor and cap making revenue forecastable |
| Trust mechanics | Shadow billing, audit logs, automatic dispute credits |

## 60–90 second closing

Outcome pricing works only if 'outcome' survives audit. I would define resolution with a reopen window and no human touch, tier price by ticket complexity, and bound the whole thing with a platform fee, floor and cap so neither finance team is gambling. On hypothetical numbers the customer pays $45,000 for work that cost $126,000, and we earn margin that grows when resolution improves. Shadow-bill a quarter first, publish the audit log, and let the definition earn trust before the contract depends on it.
