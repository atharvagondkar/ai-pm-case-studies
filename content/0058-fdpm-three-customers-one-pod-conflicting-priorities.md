---
title: FDPM: three customers, one pod, conflicting priorities
group: Forward Deployed PM
order: 58
---
# FDPM: three customers, one pod, conflicting priorities

## Prompt, objective and constraints

One pod — you and two engineers — serves three enterprise customers. All three have escalations this week: a go-live blocker, a board demo, and a data issue threatening renewal. Each sponsor believes they bought dedicated attention. You own allocation. Objective: serve all three honestly, protect the most value at risk, and fix the staffing model that created the collision. Constraints: no hiring this quarter, contracts promise 'named pod' support, and context-switching is already taxing quality. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What is actually at stake per customer this week — revenue, renewal, reference, contractual penalty? I assume renewal risk outranks demo polish.
- What did contracts promise: dedicated, named, or shared-with-priority? The words matter when expectations collide.
- Which work can be sequenced, delegated to customer teams, or descoped without harm?
- How much pod capacity is consumed by unplanned work historically? That is the systemic number.

## Structure

1. Triage by value at risk and deadline hardness, transparently. 2. Communicate allocations and trade-offs to each sponsor before they discover them. 3. Protect focus blocks; batch the rest. 4. Renegotiate the model: capacity tiers, escalation rules, productisation of repeat work.

## Model solution

Triage with numbers. Hypothetical stakes: Customer A go-live blocker — $900k ARR, contractual milestone Friday, blocker is ours to fix (integration defect). Customer B board demo — $400k ARR, demo Thursday, needs data polish that is cosmetic. Customer C data issue — $1.4m ARR, renewal in 60 days, issue is intermittent and needs diagnosis. Allocation: engineer 1 on A's blocker until fixed; you plus engineer 2 diagnose C (renewal risk is the largest value); B gets a time-boxed half-day and an honest conversation that the demo uses last week's stable build with a rehearsed narrative. Each sponsor hears their allocation, the reason in business terms, and what they get by when — before rumours fill the gap. Sponsors accept trade-offs they understand; they escalate surprises.

Protect execution: two focus blocks daily with no cross-customer meetings, a single visible queue per customer, and a rule that new escalations displace named work explicitly. Context-switching cost is real: hypothetical pod throughput drops 30% when juggling three active builds versus two; make that cost visible to leadership with data, not complaints.

Fix the model after the week: capacity tiers in contracts (dedicated, shared-priority with defined response times, advisory), escalation definitions that distinguish blocker from urgency theatre, and a pod-to-customer ratio cap — hypothetical maximum two enterprise deployments per pod in active build phase. Productise the repeat work the three customers share (connectors, eval templates, status reporting) to buy back capacity. Price dedicated pods at their true cost so sales stops selling one pod three times.

## Sensitivity — what would change the decision

Sensitivity check: if one customer consistently generates most escalations, the issue is that deployment's health or fit, not pod capacity, and it needs its own remediation plan. If escalations are evenly spread, the ratio cap is the binding constraint. Track escalation load per customer monthly so staffing arguments rest on data leadership can act on.

Document allocation decisions in a brief internal log — stakes, choice, rationale — so leadership reviews patterns rather than relitigating weeks. Over a quarter, that log becomes the evidence base for hiring, ratio caps and pricing changes that anecdotes cannot support.

Protect the pod itself in the plan: no sustained overtime as the balancing mechanism. Burned-out engineers make the errors that create next month's escalations, so capacity honesty is also quality control.

## Diagram

```text
[Customer A: go-live blocker] --+
[Customer B: board demo] --------+--> [Triage: value at risk
[Customer C: renewal risk] ------+     x deadline hardness]
                                        |
                    [Allocate pod explicitly, protect focus blocks]
                                        |
                    [Tell each sponsor the trade-off early]
                                        |
                    [New escalation displaces named work, visibly]
                                        |
                    [Renegotiate: capacity tiers + productise repeats]
```

## Two alternates — when each wins

**Hire/contract surge capacity immediately.** Wins on relief; loses on ramp time and quality if strangers touch regulated deployments. Choose for well-scoped work packages, not customer relationships. **Drop or pause the smallest customer.** Wins focus; loses revenue and reference, possibly contractually. Choose only if the account is structurally unprofitable and exit is negotiated honestly.

## Scaling and deployment — AWS / Google Cloud / Azure

Shared tooling reduces collision cost: common deployment templates, monitoring and eval pipelines across AWS/GCP/Azure customer tenancies, with strict data isolation per customer. A single internal status system — never customer data pooled — lets leadership see pod load and escalation patterns across accounts.

## Traps

- Promising all three sponsors full attention and delivering diluted everything.
- Letting the loudest sponsor, rather than value at risk, set priorities.
- Context-switching hourly until quality and morale both crack.
- Solving this week heroically and leaving the staffing model untouched.

## Follow-ups with model answers

**Sponsor B threatens escalation over the demo. Response?** Acknowledge stakes, show the allocation logic without naming other customers' details, offer the stable-build demo plus executive rehearsal support, and commit the polish date in writing.

**All three truly block in the same week again next month. Then?** That is the model failing, not the week: enforce capacity tiers, pause new deployment starts, and take the ratio cap to leadership with throughput data.

**How do you keep customer knowledge from living in one head?** Per-customer runbooks, decision logs and paired coverage on critical paths; the pod's bus factor is part of the service design.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Triage | Allocation by value at risk and deadline hardness, communicated early |
| Focus protection | Focus blocks, visible queues, explicit displacement rules |
| Model fix | Capacity tiers, ratio caps, productised repeat work |
| Pricing honesty | Dedicated pods priced at true cost |

## 60–90 second closing

Three sponsors cannot each have a dedicated pod when there is one pod; pretending otherwise is how all three get failed. I would triage by value at risk — renewal and contractual go-live ahead of demo polish — tell each sponsor their allocation and reasoning before they hear it elsewhere, and protect focus blocks so the work actually lands. Then fix the model: capacity tiers in contracts, a cap on concurrent deployments per pod, and dedicated pricing at true cost. Heroics solve a week; honest capacity solves the quarter.
