---
title: FDPM: turning field evidence into roadmap and playbook
group: Forward Deployed PM
order: 60
---
# FDPM: turning field evidence into roadmap and playbook

## Prompt, objective and constraints

After a year of deployments, your pods have deep field knowledge: which features customers actually use, where implementations stall, what every security review asks. It lives in heads and chat threads. Product leadership wants roadmap input; new pods reinvent solutions. You own converting field evidence into roadmap and playbook. Objective: a system that captures, weights and acts on deployment evidence without turning pods into report writers. Constraints: customer confidentiality, anecdote bias toward loud accounts, and roadmap capacity for maybe a third of requests. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What evidence exists today — tickets, eval results, bespoke-request logs, win/loss notes — and what is pure anecdote? I assume logs exist but are unaggregated.
- How do we weight evidence: revenue, frequency across customers, severity, strategic fit?
- What must never leave a customer's boundary, and how is evidence anonymised?
- Who decides roadmap trade-offs, and how do pods learn what happened to their input?

## Structure

1. Capture evidence at the moment of work, in structured form. 2. Aggregate across customers with explicit weighting. 3. Convert patterns into roadmap items or playbook updates. 4. Close the loop with pods and customers on decisions.

## Model solution

Capture inside existing workflows: every bespoke request, security finding, eval failure pattern and adoption blocker gets a structured tag (category, customer segment, severity, revenue at stake) in the tools pods already use — five fields, thirty seconds, or it will not happen. Monthly, a rotating pod lead aggregates: hypothetical quarter yields 214 tagged items; clustering shows 38% concern data connectors, 22% audit/evidence tooling, 17% eval templates, the rest scattered. Frequency across independent customers is the signal; one loud account is an anecdote with a logo.

Weight transparently: score patterns by customer count, aggregate ARR affected, severity (blocker versus annoyance) and build cost. Hypothetical result: a standard audit-evidence export requested by 9 of 12 enterprise customers, blocking 3 renewals, estimated 4 engineer-weeks — that outranks a flagship feature requested by one customer, however senior their sponsor. Publish the scoring so pods can explain decisions to customers without inventing reasons.

Convert patterns two ways. Roadmap: productised capabilities (connectors, evidence export, eval harness) with field evidence attached as the business case. Playbook: deployment patterns that work — pilot scorecard template, security pre-review checklist, adoption funnel diagnostics — versioned, owned, and updated when a deployment teaches something new. Playbook entries carry evidence ('used in 7 deployments, median time-to-value 5 weeks') so new pods trust them.

Close the loop quarterly: pods hear what shipped from their evidence, what was rejected and why, and customers see roadmap themes without other customers' confidential detail. Measure the system: repeat bespoke requests should fall quarter over quarter; time-to-value for new deployments should shrink; security-review surprises should approach zero. If evidence capture does not change those numbers, it is bureaucracy — simplify it.

## Sensitivity — what would change the decision

Sensitivity check: if deployment count is small — three customers, not twelve — frequency weighting misleads and qualitative depth matters more than counts. If evidence capture burden creeps up, participation collapses and the system selects for trivial items. Audit the capture cost itself each quarter; the mechanism must stay cheaper than the learning it produces.

Finally, retire playbook entries that evidence no longer supports. A playbook that only grows becomes a museum; pruning it quarterly, with reasons recorded, keeps pods trusting what remains and signals that field evidence genuinely governs practice.

Assign a named owner for the evidence system with time allocated monthly. Unowned aggregation stops within a quarter, and the organisation returns to roadmap by anecdote while believing it has a process.

## Diagram

```text
[Pod at customer] --> [Capture in workflow: 5 structured fields,
                        category | segment | severity | revenue]
                                        |
                    [Monthly aggregation across customers,
                     weighted, anonymised where needed]
                                        |
              +-------------------------+-------------------------+
              v                                                   v
        [Roadmap items]                               [Playbook updates]
              |                                                   |
              +-------------------------+-------------------------+
                                        v
                    [Close loop with pods + customers on decisions]
```

## Two alternates — when each wins

**Annual customer advisory board only.** Wins on executive relationships; loses operational detail and speed. Complement, never substitute, for continuous field evidence. **Let each pod optimise locally.** Wins on customer intimacy; loses compounding learning and repeats expensive mistakes. Choose only for a single-customer business.

## Scaling and deployment — AWS / Google Cloud / Azure

Evidence systems must respect boundaries: tagged metadata aggregated in your analytics (BigQuery/Snowflake/Azure Synapse Analytics), customer-identifiable detail access-controlled, playbook and templates versioned in git and deployable into customer AWS/GCP/Azure tenancies. Anonymisation is designed in, not remembered later.

## Traps

- Roadmap by loudest sponsor, with field anecdotes as decoration.
- Capture forms so heavy pods stop filling them in by week three.
- Playbook written once, never versioned, quietly rotting.
- Customer-confidential detail leaking into cross-account materials.

## Follow-ups with model answers

**A strategic customer's request scores low but they threaten churn. Override?** Leadership may override with eyes open: record the exception, price it as bespoke if needed, and keep the scoring honest for everything else.

**Pods game tags to push favourite features. Control?** Weight by independent customer count and verified severity; rotating aggregation ownership and spot audits keep the signal clean.

**Playbook entries conflict with a customer's reality. Guidance?** Playbook is default, not doctrine: deviations are allowed and logged, and repeated deviations rewrite the playbook.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Capture | Structured tags inside existing workflow, thirty seconds or less |
| Weighting | Customer count, ARR, severity and cost scored transparently |
| Conversion | Patterns become roadmap items or versioned playbook entries with evidence |
| Loop closure | Decisions and rejections reported back; repeat requests tracked |

## 60–90 second closing

Field knowledge compounds only if it is captured, weighted and acted on. I would tag bespoke requests, security findings and adoption blockers inside the tools pods already use, aggregate monthly, and score patterns by independent customer count, revenue at stake and severity — so an audit export nine customers need outranks one sponsor's flagship. Patterns become roadmap capabilities or versioned playbook entries carrying their evidence, and pods hear what shipped and what was rejected, with reasons. Success is measurable: fewer repeat requests, faster time-to-value, no security surprises. That is how deployments stop being artisanal and start being an advantage.
