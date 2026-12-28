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

## Deep dive — sensitivity, failure drills and operating plan

### Expected value, not volume of complaint, sets the queue

The three stakes total $900{,}000 + 400{,}000 + 1{,}400{,}000 = \text{USD }2.7$ million of ARR, but ARR alone does not allocate a week; expected loss avoided does. Put explicit, challengeable probabilities on the hypothetical. Customer A's integration blocker: if unattended, assume a 50 percent chance of missing Friday's contractual milestone, triggering credits and escalation conservatively valued at USD 180,000, so expected loss is $0.50 \times 180{,}000 = \text{USD }90{,}000$. Customer C's intermittent data issue: assume diagnosis this week cuts renewal-loss probability from 25 percent to 10 percent on USD 1.4 million, an expected saving of $0.15 \times 1{,}400{,}000 = \text{USD }210{,}000$. Customer B's demo polish: assume it lifts expansion probability by 15 percentage points on USD 400,000, worth $0.15 \times 400{,}000 = \text{USD }60{,}000$. The ranking C, then A, then B follows from arithmetic a sponsor can argue with productively, because each input is visible.

Now find where it flips. B outranks C only if C's diagnosis reduces churn probability by less than:

$$
\Delta p_C^{*} = \frac{60{,}000}{1{,}400{,}000} \approx 4.3 \text{ percentage points}
$$

That is implausible if the data issue truly threatens renewal, but it is the right question for C's sponsor. A outranks C if the milestone consequence exceeds $210{,}000 / 0.50 = \text{USD }420{,}000$, for example if Friday's date carries termination rights rather than credits. Capacity is the second constraint: three people at an assumed 30 productive hours each give 90 hours, and the stated 30 percent context-switching tax cuts effective throughput to $90 \times 0.70 = 63$ hours. If honest demand is A 40 hours, C 35 hours and B 20 hours, total demand of 95 hours exceeds even untaxed capacity. Descoping B to a 6-hour stable-build rehearsal brings demand to 81 hours, still above 63, which forces sequencing across the week rather than parallel heroics. Vary the switching tax: at 15 percent, capacity is 76.5 hours and the descoped plan nearly fits; at 45 percent, capacity collapses to 49.5 hours and even A plus C cannot both finish, so leadership must choose which contract to disappoint. That threshold — switching cost, not effort — is the hiring and ratio-cap argument.

### Drill: fixing A breaks C on renewal eve

Pre-mortem a plausible cascade: the integration fix for A touches a shared connector library, ships Friday, and C's intermittent data issue becomes constant over the weekend, sixty days before renewal. Detection thresholds: per-customer error rate above 2 percent of transactions for 30 minutes, data-freshness lag beyond twice its seven-day median, queue age for blocker-class tickets exceeding four working hours, or any shared-component change deployed without a per-customer canary. Containment: halt further shared-library releases, pin C to the previous connector version — version pinning per customer is what makes this possible — and staff C's diagnosis from the FDPM plus one engineer while A moves to monitored stability. Rollback: revert the connector release for all customers not yet dependent on it, replay C's failed transactions from the dead-letter queue, and send C's sponsor a factual timeline before their own monitoring team escalates. The allocation log then records the correlated risk, strengthening the case for canary discipline.

### Ninety days from triage week to a defensible staffing model

Days 1–30, owner FDPM: survive the collision week with the published allocations, then instrument escalation load, switching cost and queue age per customer; every allocation decision enters the internal log with stakes and rationale. Gate: four consecutive weeks of load data, no sustained overtime used as the balancing mechanism. Days 31–60, owners delivery leadership and sales operations: introduce capacity tiers — dedicated, shared-priority with response-time commitments, advisory — and price dedicated pods at true cost; productise the shared connector, eval template and status-reporting work the three customers have in common. Gate: new contracts carry a tier and an escalation definition distinguishing blocker from urgency theatre. Days 61–90, owner FDPM with finance: enforce the cap of two enterprise deployments per pod in active build, present throughput evidence for the next hire, and renegotiate any legacy named-pod promise that implies exclusivity. Gate: no pod carries three active builds. A customer still generating most escalations gets its own remediation plan, not a larger share of others' capacity.

### Sources

- Google SRE Book, service best practices: https://sre.google/sre-book/service-best-practices/
- Google SRE Workbook, error budget policy: https://sre.google/workbook/error-budget-policy/

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Triage | Allocation by value at risk and deadline hardness, communicated early |
| Focus protection | Focus blocks, visible queues, explicit displacement rules |
| Model fix | Capacity tiers, ratio caps, productised repeat work |
| Pricing honesty | Dedicated pods priced at true cost |

## 60–90 second closing

Three sponsors cannot each have a dedicated pod when there is one pod; pretending otherwise is how all three get failed. I would triage by value at risk — renewal and contractual go-live ahead of demo polish — tell each sponsor their allocation and reasoning before they hear it elsewhere, and protect focus blocks so the work actually lands. Then fix the model: capacity tiers in contracts, a cap on concurrent deployments per pod, and dedicated pricing at true cost. Heroics solve a week; honest capacity solves the quarter.
