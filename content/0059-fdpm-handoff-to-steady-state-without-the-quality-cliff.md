---
title: FDPM: handoff to steady state without the quality cliff
group: Forward Deployed PM
order: 59
---
# FDPM: handoff to steady state without the quality cliff

## Prompt, objective and constraints

Your deployment succeeded; the pod is scheduled to leave in six weeks. The customer's operators are willing but have never run evals, handled an incident, or tuned a prompt. Past handoffs at your company produced a quality cliff at month three. You own the transition. Objective: transfer capability, not just documents, so quality holds after the pod leaves. Constraints: customer team is two operators and a part-time PM, model updates continue monthly, and support contract is standard tier. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What does the pod do weekly that nobody has written down — judgement calls, data fixes, stakeholder management? I assume tacit work is half the value.
- Which failures must operators handle alone: drift, bad data feed, model regression, user complaints?
- What quality metrics define 'holding' — accuracy, cycle time, acceptance — and who watches them?
- How much overlap time is funded, and what does post-handoff support actually include?

## Structure

1. Inventory tacit work and convert it into runbooks, automation or training. 2. Reverse-shadow: operators lead, pod observes and coaches. 3. Drill incidents before they happen. 4. Taper support against demonstrated capability, with quality gates.

## Model solution

Inventory the tacit layer first. Hypothetical pod week: 30% planned improvements, 25% eval review and prompt tuning, 20% data-issue firefighting, 15% stakeholder reporting, 10% incident response. Each category gets a transfer path: automate (data-quality checks, drift alerts), runbook (incident playbooks with decision trees), train (eval interpretation, prompt change process), or explicitly stop (bespoke reports nobody reads). The inventory itself usually shocks the sponsor — that shock is useful; it prices the capability being transferred.

Reverse-shadowing for four weeks: operators run the weekly eval review, triage data issues and present the scorecard; the pod observes, coaches and intervenes only on safety. Competency is demonstrated, not attended: each operator must run a model-update evaluation, execute a rollback drill, and handle a simulated incident (poisoned data feed, accuracy drop) against the clock. Gaps found in drills become training or automation before departure, not surprises after.

Quality gates for taper: accuracy and acceptance metrics within agreed bands for four consecutive weeks under operator leadership; incident drill passed; eval ownership and change log maintained without pod edits. Support then tapers — daily office hours, weekly review, monthly health check — with a defined escalation path and response times in the support contract. Hypothetical cost of doing this properly: pod at 50% for six weeks, roughly $105k; cost of the cliff: quality drop, user abandonment and a renewal at risk on a $1.2m account. The maths is not close.

Leave behind living artefacts: runbooks in the customer's wiki, eval sets versioned with owners, dashboards in their BI tool, and a decision log explaining why thresholds and prompts are as they are — future operators need reasoning, not just settings.

## Sensitivity — what would change the decision

Sensitivity check: if operator turnover is high, capability lives in runbooks and automation rather than individuals, and training must be repeatable in days. If the customer's usage grows sharply post-handoff, support tiers need volume triggers agreed in advance. Design the steady state for the organisation as it is — part-time PM, two operators — not the one the org chart promises.

Schedule the first post-handoff health check before the pod leaves, with the scorecard agenda fixed. A dated commitment prevents the slow drift where nobody reviews quality until users complain, by which point the cliff has already happened and trust must be rebuilt rather than maintained.

## Diagram

```text
[Pod's tacit work] --> [Inventory: improvements | eval tuning |
                         data firefighting | reporting | incidents]
                                        |
                    [Each: automate | runbook | train | stop]
                                        |
                    [Reverse-shadow: operators lead, pod coaches]
                                        |
                    [Incident drill passed + quality bands held 4 wks]
                                        |
                    [Taper: daily -> weekly -> monthly, escalation path]
```

## Two alternates — when each wins

**Permanent managed service by the vendor.** Wins on quality continuity; loses customer capability and margin structure, and may breach their operating model. Choose where the customer explicitly wants outcome-as-service, priced accordingly. **Hard exit on contract date.** Wins on pod availability for the next deal; loses the reference when quality cliffs. Choose only if capability transfer is genuinely complete early.

## Scaling and deployment — AWS / Google Cloud / Azure

Steady state needs customer-owned observability: dashboards and alerts in their cloud (CloudWatch/Cloud Monitoring/Azure Monitor), eval pipelines runnable by operators without vendor credentials, model/prompt versioning with rollback in their tenancy, and audit logs retained per their policy. If operators need your login to see quality, handoff has not happened.

## Traps

- Document dumps nobody has practised, mistaken for capability transfer.
- Pod keeps 'helping' informally, so operators never take real ownership.
- No incident drills; first real failure arrives after departure.
- Quality metrics unwatched once the pod stops reporting them.

## Follow-ups with model answers

**Operators are not ready at week six. Extend?** Extend against specific competency gaps with a revised gate date, priced transparently; leaving on schedule into a known cliff costs more than the extension.

**Customer PM role is part-time and overloaded. Mitigation?** Automate reporting, shrink the change cadence, and agree which decisions truly need the PM versus operator authority.

**Model provider ships a major update post-handoff. Who evaluates?** Operators run the eval gate they were drilled on; support contract includes advisory review for major updates in the first two quarters.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Tacit inventory | Unwritten pod work converted to automation, runbooks, training |
| Reverse-shadowing | Operators lead for four weeks, pod coaches |
| Drills | Rollback, incident and model-update competency demonstrated |
| Taper gates | Quality bands held under operator leadership before support steps down |

## 60–90 second closing

Handoff fails when documents transfer and capability does not. I would inventory the pod's tacit work, automate or runbook what can be, then reverse-shadow for four weeks while operators run evals, incidents and reporting with the pod coaching. Competency is drilled — rollback, poisoned data, model update — and support tapers only after quality holds under their leadership for four straight weeks. Six weeks at half pod cost is cheap insurance on a seven-figure renewal. The goal is a customer who no longer needs us daily and knows exactly when to call.
