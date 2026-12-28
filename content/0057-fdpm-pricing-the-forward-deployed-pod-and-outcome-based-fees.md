---
title: FDPM: pricing the forward-deployed pod and outcome-based fees
group: Forward Deployed PM
order: 57
---
# FDPM: pricing the forward-deployed pod and outcome-based fees

## Prompt, objective and constraints

Your company sells AI deployments with forward-deployed pods — a PM and two engineers embedded per enterprise customer. Finance says pods destroy margin; sales gives them away to close platform deals; customers ask to pay on outcomes. You own pod pricing. Objective: a pricing model that funds excellent deployment, aligns incentives, and does not turn you into a body shop. Constraints: pod cost is mostly senior salaries, outcomes depend partly on customer effort, and platform ARR is the valuation story. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What does a pod fully cost per quarter, including management and travel? I assume roughly $210k for a PM plus two engineers.
- What outcome can both sides measure and attribute — cycle time, cost per case, revenue? Vague outcomes cannot carry fees.
- How long should a pod stay? Permanent embedding is services; time-boxed with handoff is product leverage.
- What do customers actually value: speed to value, risk transfer, or scarce expertise?

## Structure

1. Cost the pod honestly and price deployment as a product. 2. Blend fixed deployment fee with bounded outcome component. 3. Time-box pods with handoff milestones. 4. Protect platform margin and learning reuse in contract terms.

## Model solution

Start with unit economics. Hypothetical pod cost $210k/quarter fully loaded. If deployment is 'free' inside a $600k ARR platform deal, year-one margin is fiction and every customer demands a pod forever. Price deployment explicitly: a fixed implementation fee covering discovery, pilot and production rollout — hypothetical $350k over two quarters — with defined deliverables and exit criteria. Customers who balk at paying for deployment are telling you how they value it; discounting it to zero teaches them it is worth zero.

Outcome component, bounded: tie 20–30% of deployment fees to a signed scorecard (the pilot gates pattern) — for example, cycle-time reduction and error-rate guardrails measured against baseline. Cap upside and downside so neither side gambles the relationship: earn back up to 130% of the outcome portion for exceeding targets, floor at 60% for partial delivery, zero only for vendor-caused failure. Attribution rules are contractual: customer obligations (data access timelines, named champion, user availability) are listed, because outcomes co-produced cannot be solely vendor-guaranteed. Measurement method and data source are named in the contract, with joint review cadence.

Time-box and hand off: pod intensity tapers by design — full embed two quarters, advisory third, on-call fourth — with handoff milestones (customer operators trained, runbooks delivered, eval ownership transferred). Renewal of full pod intensity is priced at a premium, encouraging graduation. This protects margin and forces productisation: anything the pod does twice becomes platform, playbook or training.

Guard the model: platform licence priced separately so ARR quality is visible; pod learnings feed roadmap with customer-data boundaries respected; sales compensation rewards profitable deployment, not just signature. Report pod margin, time-to-value and outcome-fee realisation per account quarterly.

## Sensitivity — what would change the decision

Sensitivity check: if outcomes are strongly measurable and largely vendor-controlled — document processing accuracy, for instance — a higher outcome share is fair and differentiating. If outcomes depend heavily on customer change management, outcome fees punish the vendor for the customer's organisation and should shrink. Match fee structure to control, and revisit after the first deployment when attribution data exists rather than negotiating from theory.

Reference rights belong in this negotiation too: a customer paying full deployment fees may still grant a logo and case study in exchange for outcome-fee upside. Price that exchange explicitly instead of begging for references after signature, when leverage has moved.

## Diagram

```text
[Pod cost, fully loaded] --> [Deployment priced as a product]
                                        |
                    [Fixed implementation fee: discovery -> pilot
                     -> production, exit criteria defined]
                                        |
                    [Outcome component 20-30%, bounded:
                     cap 130% / floor 60% of that portion]
                                        |
                    [Attribution rules + customer obligations]
                                        |
                    [Time-boxed pod --> handoff milestones]
```

## Two alternates — when each wins

**Pure time-and-materials services.** Wins on simplicity and margin predictability; loses outcome alignment and invites body-shop comparisons. Choose for genuinely exploratory work with no measurable baseline. **Free deployment, platform-only pricing.** Wins deals fast; loses margin and pod discipline, and attracts customers who under-invest. Choose only for strategic logos with explicit subsidy approval and expiry.

## Scaling and deployment — AWS / Google Cloud / Azure

Deployment pricing must include cloud reality: customer-tenancy deployment on AWS/GCP/Azure, model inference pass-through or caps, and evidence/audit tooling. Contract who pays inference during pilot versus production, with usage dashboards both sides see; surprise inference bills poison outcome conversations.

## Traps

- Free pods that never leave, converting product margin into services cost.
- Outcome fees on metrics neither side can attribute or audit.
- Sales discounting deployment to close, then delivery inheriting the loss.
- No handoff milestones, so customer capability never develops.

## Follow-ups with model answers

**Customer wants 100% outcome pricing. Response?** Offer a higher outcome share with a correspondingly higher upside cap and strict customer-obligation clauses; pure outcome without control is insurance, priced like it.

**Outcome missed because customer data arrived late. Fee?** Contractual attribution handles it: milestones shift, outcome window extends, and the joint review records cause — agreed before anyone is disappointed.

**Pod member becomes indispensable to the customer. Risk?** Rotate knowledge into playbooks and customer operators from month one; indispensability is a handoff failure, not a compliment.

## Deep dive — sensitivity, failure drills and operating plan

### The uncomfortable arithmetic inside a USD 350,000 deployment fee

A pod at USD 210,000 per quarter costs $2 \times 210{,}000 = \text{USD }420{,}000$ across the two full-embed quarters. Against a USD 350,000 implementation fee, deployment alone therefore loses USD 70,000 before inference, travel overruns or management time. Splitting the fee at the midpoint of the proposed range makes the gap clearer: with 25 percent outcome-linked, the fixed portion is USD 262,500 and the outcome portion is USD 87,500. Even at the 130 percent cap, outcome revenue is $1.30 \times 87{,}500 = \text{USD }113{,}750$, for a total of USD 376,250 — still USD 43,750 short of pod cost. At the 60 percent floor the total is $262{,}500 + 52{,}500 = \text{USD }315{,}000$, a USD 105,000 shortfall, and a vendor-caused zero leaves USD 262,500 against USD 420,000 of cost.

The break-even outcome multiplier $m$ would need to satisfy:

$$
262{,}500 + m \times 87{,}500 = 420{,}000 \quad\Rightarrow\quad m = \frac{157{,}500}{87{,}500} = 1.80
$$

That is 180 percent of the outcome portion, above the 130 percent cap: no outcome performance covers the pod. The model only works if platform margin subsidises deployment deliberately: a USD 600,000 ARR licence at an assumed 80 percent gross margin contributes USD 480,000, which absorbs the deployment gap in year one but must be named as a subsidy with an expiry, not discovered by finance later. Sensitivity to pod cost is brutal: a 15 percent rise in senior salaries takes quarterly cost to USD 241,500 and two-quarter cost to USD 483,000, widening the at-cap shortfall to USD 106,750. Conversely, raising the fee to USD 450,000 changes the character of the deal: fixed USD 337,500, outcome USD 112,500, break-even multiplier $(420{,}000 - 337{,}500)/112{,}500 = 0.733$, so the floor outcome of 60 percent nearly covers cost and the cap yields USD 483,750, a 13.2 percent deployment margin. That is the flip threshold to take to finance: below roughly USD 450,000, sell deployment as a priced subsidy against platform ARR; at or above it, deployment stands alone. A one-quarter extension at full intensity adds USD 210,000 of cost, which is why graduation pricing must exceed that figure or the taper is fictional.

### Drill: the outcome metric improves while the service rots

Pre-mortem the first outcome review. Cycle time is down 40 percent, the cap looks reachable, but operators are quietly closing cases early and error guardrails were measured on a sample the customer team selected. Detection: independent audit sample of at least 300 cases monthly, reopen rate rising above its baseline by 2 percentage points, complaint rate per 1,000 cases up 25 percent, or divergence between the contractual metric and the guardrail metric for two consecutive measurement windows. Any trigger suspends outcome payment calculation — not the deployment — pending joint review. Containment: freeze the scorecard definition, re-measure the disputed window from raw system logs with the method named in the contract, and expand the audit sample to 1,000 cases at vendor cost if the discrepancy exceeds 3 percentage points. Rollback, in commercial terms, means reverting that quarter to the fixed portion only, resetting the baseline with both signatures, and adding the gamed pathway to the guardrail set. Co-produced outcomes create co-produced temptation; a fee without an audit right invites it.

### Ninety days to a price finance and sales both defend

Days 1–30, owner FDPM with finance partner: publish fully loaded pod cost, model fee scenarios at USD 350,000 and USD 450,000, and agree which accounts qualify for explicit deployment subsidy against platform ARR. Gate: no proposal leaves without deployment margin shown separately from licence. Days 31–60, owners sales leadership and delivery lead: rewrite contract templates with outcome caps, floors, attribution rules, customer obligations, measurement source and audit rights; retrain sellers on graduation pricing. Gate: two live deals priced under the new template, with discount authority for deployment separated from licence discounting. Days 61–90, owner FDPM: first quarterly per-account report covering pod margin, time-to-value, outcome realisation against the $m = 0.733$ style break-even for each fee level, and taper adherence. Gate: any account still at full pod intensity beyond two quarters carries a signed extension price or a handoff plan with dates. If outcome realisation clusters at the floor across accounts, the metric — not the pod — gets redesigned next quarter.

### Sources

- OpenAI Evals getting-started guide: https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Pod economics | Fully loaded cost priced explicitly, not hidden in licence |
| Outcome design | Bounded share, caps/floors, attribution and measurement contractual |
| Time-boxing | Tapering intensity with handoff milestones and graduation pricing |
| Margin protection | Licence separated, sales incentives aligned, per-account reporting |

## 60–90 second closing

Pods are too valuable to give away and too expensive to keep forever. I would price deployment explicitly against its fully loaded cost, tie a bounded twenty to thirty percent to a signed outcome scorecard with caps, floors and customer obligations, and taper pod intensity against handoff milestones so customers graduate. Platform licence stays separate so ARR quality is visible. On hypothetical numbers, a $350k two-quarter deployment fee funds excellent work without fiction. Alignment comes from shared measurement, not from absorbing all the risk or none of it.
