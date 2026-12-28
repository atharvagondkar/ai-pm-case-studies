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

## Deep dive — sensitivity, failure drills and operating plan

### Pricing the cliff against six weeks at half a pod

The stated hypothetical puts proper handoff at roughly USD 105,000 against a USD 1.2 million account. The break-even question is how much cliff probability that spend must remove. If the cliff costs the full renewal, the required reduction is $105{,}000 / 1{,}200{,}000 = 8.75$ percentage points. If quality decay costs only 30 percent of ARR through downgrade and churned seats, the loss is USD 360,000 and the required reduction rises to $105{,}000 / 360{,}000 = 29.2$ percentage points — a much harder claim. On margin rather than revenue, at an assumed 75 percent gross margin the renewal contributes USD 900,000, so the threshold is $105{,}000 / 900{,}000 = 11.7$ percentage points. Anyone calling the handoff expensive must argue it buys under a 9-to-12-point reduction in cliff probability, given the month-three history.

Operator capacity is the quieter sensitivity. The pod week splits 30 percent improvements, 25 percent eval and prompt tuning, 20 percent data firefighting, 15 percent reporting and 10 percent incidents. On an assumed 90-hour pod week that is 27, 22.5, 18, 13.5 and 9 hours respectively. Two operators plus a part-time PM might realistically offer 35 focused hours weekly for this system. Automating data checks could halve firefighting to 9 hours, stopping bespoke reports could cut reporting to 4 hours, and pausing improvements during steady state removes 27 hours, leaving $22.5 + 9 + 4 + 9 = 44.5$ hours — still above 35. The gap closes only if eval review is partly automated or the support contract absorbs incident load, which is a design decision to make before departure, not a hope. Measurement sensitivity completes the picture: to detect accuracy falling from 92 to 89 percent, the standard error at sample size $n$ is $\sqrt{p(1-p)/n}$. At $n = 100$ that is about 2.7 percentage points, so a real 3-point drop hides inside noise; at $n = 400$:

$$
\sqrt{\frac{0.92 \times 0.08}{400}} \approx 1.36 \text{ percentage points}
$$

so the same drop is a roughly 2.2-sigma signal operators can act on. Eval sample size is therefore a handoff deliverable, not a statistical nicety.

### Drill: the month-three poisoned feed, rehearsed in week five

Simulate the known failure before it schedules itself: an upstream feed begins sending duplicated records with subtly stale fields, accuracy holds, but acceptance and cycle time decay as operators rework outputs. Detection thresholds on operator-owned dashboards: duplicate-record rate above 1 percent of daily intake, input-field completeness below 98 percent, acceptance rate down 5 percentage points week on week, or eval accuracy outside its agreed band on the 400-case sample. Containment, executed by operators while the pod only observes: quarantine the suspect feed partition, switch processing to the last known-good snapshot, and post the incident note to stakeholders using the runbook template. Rollback: revert to the previous prompt and model version if the eval gate also fails, replay quarantined records after the feed owner confirms correction, and log every decision in the change log. Passing means detection inside four working hours, containment without pod hands on keyboards, and a written post-incident note within two days. Failing any leg extends reverse-shadowing for that specific competency, priced transparently, rather than extending everything vaguely.

### Ninety days across the departure boundary

Days 1–30, owner FDPM with customer operations lead: complete the tacit-work inventory, convert each category to automation, runbook, training or explicit stop, and start reverse-shadowing with operators chairing the eval review. Gate: every pod activity has a named customer owner or a stop date. Days 31–60, owners the two operators, pod coaching: run the rollback, poisoned-feed and model-update drills, hold quality bands for four consecutive weeks under operator leadership, and move dashboards and alerts into the customer's cloud tenancy. Gate: drills passed and eval ownership demonstrated on a live monthly model update. Days 61–90, owner customer part-time PM with vendor support lead: pod departs, support tapers from daily office hours to weekly review, first health check held on the pre-booked date with the fixed scorecard agenda. Gate: acceptance, accuracy and incident response inside bands without pod intervention; any breach triggers the agreed escalation path, not informal pod resurrection. If operator turnover strikes inside this window, repeatable training inside five days is the test of whether capability lives in the system or in two individuals.

### Sources

- OpenAI Evals getting-started guide: https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals
- Microsoft Azure Well-Architected Framework: https://learn.microsoft.com/en-us/azure/well-architected/

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Tacit inventory | Unwritten pod work converted to automation, runbooks, training |
| Reverse-shadowing | Operators lead for four weeks, pod coaches |
| Drills | Rollback, incident and model-update competency demonstrated |
| Taper gates | Quality bands held under operator leadership before support steps down |

## 60–90 second closing

Handoff fails when documents transfer and capability does not. I would inventory the pod's tacit work, automate or runbook what can be, then reverse-shadow for four weeks while operators run evals, incidents and reporting with the pod coaching. Competency is drilled — rollback, poisoned data, model update — and support tapers only after quality holds under their leadership for four straight weeks. Six weeks at half pod cost is cheap insurance on a seven-figure renewal. The goal is a customer who no longer needs us daily and knows exactly when to call.
