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

## Deep dive — sensitivity, failure drills and operating plan

### Weighting 214 tagged items without worshipping the loudest logo

The hypothetical quarter yields 214 items: connectors at 38 percent is $0.38 \times 214 \approx 81$ items, audit and evidence tooling at 22 percent is about 47, eval templates at 17 percent about 36, leaving roughly 50 scattered elsewhere. Tag percentages measure pod pain, not customer value; weighting must convert counts into independent customers. The audit-evidence export illustrates the conversion: requested by 9 of 12 enterprise customers, blocking 3 renewals, costing an estimated 4 engineer-weeks. At an assumed USD 9,000 per engineer-week, build cost is USD 36,000. If it saves each adopting customer one engineer-week of bespoke evidence assembly per review cycle, nine adopters save $9 \times 9{,}000 = \text{USD }81{,}000$ per cycle, a net USD 45,000 before renewal protection. Break-even adoption is $36{,}000 / 9{,}000 = 4$ customers; if only three actually adopt, the export loses USD 9,000 per cycle on effort alone and must justify itself purely through the three blocked renewals. That prediction is testable next quarter.

Scoring sensitivity shows where judgement hides. Define a simple score, where $C$ is independent customer count, $A$ is affected ARR in millions of USD, and $B$ is renewals blocked:

$$
S = 10C + A + 20B
$$ The audit export, assuming USD 6 million affected ARR, scores $90 + 6 + 60 = 156$. A flagship feature from one large customer with USD 3 million ARR and one threatened renewal scores $10 + 3 + 20 = 33$. The flagship flips ahead only if ARR weight grows roughly fortyfold or its blocked-renewal count reaches seven — conditions nobody would defend aloud, which is the point of publishing weights. Capture cost is the final sensitivity: 214 items at 30 seconds each is $214 \times 0.5 = 107$ minutes per quarter, trivial. Let the form creep to 10 minutes per item and capture costs $214 \times 10 = 2{,}140$ minutes, about 35.7 hours, at which point pods rationally stop tagging and the dataset selects for whoever has spare time. The mechanism's budget is therefore a hard design constraint: five fields, thirty seconds, audited quarterly.

### Drill: the evidence system leaks, or learns to lie

Pre-mortem two corruptions. First, confidentiality: an aggregated roadmap deck includes a distinctive deployment detail that identifies a customer's unannounced programme to another account. Detection: pre-publication review checklist with a named privacy reviewer, automated flagging of customer names and rare segment combinations in exported materials, and a rule that no cell describing fewer than three customers leaves the building. Containment: withdraw the deck, notify the affected account team and privacy owner within one business day, and record exactly who received which version. Rollback means reverting to the last reviewed aggregation, re-issuing with coarser segments, and suspending that export path until the review step is enforced by tooling rather than memory. Second, gaming: pods inflate severity to push favourite features. Detection thresholds: any single customer contributing over 30 percent of a pattern's items, severity distributions diverging sharply between pods, or blocker tags that never correspond to a stalled milestone. A rotating aggregator spot-audits 10 percent of tags monthly; patterns failing audit lose their severity bonus for that cycle. Both protect belief that the system is honest.

### Ninety days to an evidence loop that changes numbers

Days 1–30, owner named evidence-system lead with allocated monthly time, product leadership sponsoring: ship the five-field capture inside existing pod tools, define anonymisation and minimum-cell rules with privacy, and backfill one quarter of bespoke-request logs as a baseline. Gate: median capture time measured under 30 seconds in real pod workflows. Days 31–60, owner rotating pod lead aggregating, FDPM reviewing: publish the first weighted pattern list with scoring inputs visible, convert the top patterns into roadmap candidates with build estimates, and version the first playbook entries carrying deployment evidence such as median time-to-value. Gate: every top-ten pattern has a customer count, ARR figure and disposition. Days 61–90, owners product lead and evidence lead jointly: close the loop with pods and customers — shipped, scheduled, rejected with reasons — prune playbook entries evidence no longer supports, and report the system's own metrics. Gate: repeat bespoke requests trending down against baseline, security-review surprises counted explicitly, and capture-cost audit completed. If repeat requests do not fall within two quarters, simplify the taxonomy before adding fields.

### Sources

- NIST Privacy Framework: https://www.nist.gov/privacy-framework
- EU General Data Protection Regulation: https://eur-lex.europa.eu/eli/reg/2016/679/oj

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Capture | Structured tags inside existing workflow, thirty seconds or less |
| Weighting | Customer count, ARR, severity and cost scored transparently |
| Conversion | Patterns become roadmap items or versioned playbook entries with evidence |
| Loop closure | Decisions and rejections reported back; repeat requests tracked |

## 60–90 second closing

Field knowledge compounds only if it is captured, weighted and acted on. I would tag bespoke requests, security findings and adoption blockers inside the tools pods already use, aggregate monthly, and score patterns by independent customer count, revenue at stake and severity — so an audit export nine customers need outranks one sponsor's flagship. Patterns become roadmap capabilities or versioned playbook entries carrying their evidence, and pods hear what shipped and what was rejected, with reasons. Success is measurable: fewer repeat requests, faster time-to-value, no security surprises. That is how deployments stop being artisanal and start being an advantage.
