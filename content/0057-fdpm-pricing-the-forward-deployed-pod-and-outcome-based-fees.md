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

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Pod economics | Fully loaded cost priced explicitly, not hidden in licence |
| Outcome design | Bounded share, caps/floors, attribution and measurement contractual |
| Time-boxing | Tapering intensity with handoff milestones and graduation pricing |
| Margin protection | Licence separated, sales incentives aligned, per-account reporting |

## 60–90 second closing

Pods are too valuable to give away and too expensive to keep forever. I would price deployment explicitly against its fully loaded cost, tie a bounded twenty to thirty percent to a signed outcome scorecard with caps, floors and customer obligations, and taper pod intensity against handoff milestones so customers graduate. Platform licence stays separate so ARR quality is visible. On hypothetical numbers, a $350k two-quarter deployment fee funds excellent work without fiction. Alignment comes from shared measurement, not from absorbing all the risk or none of it.
