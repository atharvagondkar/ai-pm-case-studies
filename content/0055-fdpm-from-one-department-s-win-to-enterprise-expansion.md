---
title: FDPM: from one department's win to enterprise expansion
group: Forward Deployed PM
order: 55
---
# FDPM: from one department's win to enterprise expansion

## Prompt, objective and constraints

Your pilot in claims operations beat its gates: cycle time down 62%, error rate inside guardrails, adjusters asking for more. Now the enterprise wants a rollout plan across underwriting, billing and customer service — each with different data, risk and politics. You own expansion. Objective: scale the win without diluting what made it work or promising the same numbers everywhere. Constraints: security review per department, two pods available, and the original sponsor wants credit and control. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What exactly made the pilot work — use case, data quality, champion, pod attention? I assume all four, and pod attention does not scale for free.
- Which department is closest in data and workflow to claims? Expansion order should follow similarity, not enthusiasm.
- What must be productised before scale: connectors, eval templates, training, support model?
- Who owns the enterprise relationship now — original sponsor or a new platform owner?

## Structure

1. Codify the pilot into a repeatable playbook with honest prerequisites. 2. Sequence departments by similarity and readiness. 3. Productise the repeated 80%, configure the rest. 4. Govern expansion with per-department gates, not enterprise promises.

## Model solution

Codify before scaling. The playbook documents: data prerequisites (document types, quality thresholds), integration pattern, eval-set construction, training clinics, champion model, and the metrics scorecard — with the pilot's actual numbers and the conditions that produced them. Hypothetical pilot economics: 1,800 claims/day, cycle time 26→10 hours, cost per claim $11→$4.60, saving roughly $11,500/day at full volume. Expansion business cases use each department's own baseline; importing claims numbers into underwriting is how credibility dies.

Sequence by similarity: billing document processing shares document types and error tolerance — next. Customer service summarisation is adjacent but user-facing risk differs — third, with tighter guardrails. Underwriting needs different data and model-risk review — last, with its own discovery. Each department gets a mini-pilot with signed gates (the pattern from the first pilot), a named champion, and a baseline before build. Two pods run two departments in parallel; the original claims pod transitions to a centre-of-excellence role — eval templates, training, escalation — so knowledge scales without cloning heroes.

Productise the repeated 80%: document connectors, extraction schemas as configuration, eval harness, audit logging, admin console. Department-specific needs enter the bespoke classification process; expansion is exactly when forks sneak in wearing urgency. Commercially, move from pilot pricing to enterprise agreement with per-department activation fees and usage tiers, so expansion is a contract exercise, not a renegotiation each time.

Governance: monthly steering with sponsor and department leads, scorecards per department, and a shared risk register. Protect the original win: claims metrics keep reporting, and regression there pauses expansion — the reference site must stay reference-worthy.

## Sensitivity — what would change the decision

Sensitivity check: if billing's document quality is far worse than claims', its mini-pilot gates must reflect remediation time or the expansion narrative stalls on an unfair comparison. If enterprise leadership changes mid-rollout, the playbook and per-department scorecards become the continuity asset. Expansion plans that depend on specific executives rather than documented evidence are fragile; write everything down as if the sponsor leaves next quarter.

Commercially, expansion pricing should reward the enterprise for standardising: lower per-department activation when they adopt the playbook unchanged, higher when they demand variants. That price signal does governance work no steering committee can, because departments feel the cost of uniqueness in their own budgets rather than debating it abstractly.

## Diagram

```text
[Department 1 pilot win] --> [Codify playbook: prerequisites,
                               integration, evals, training, scorecard]
                                        |
                    [Sequence departments by similarity + readiness]
                                        |
                    [Productise repeated 80%, configure rest]
                                        |
                    [Per-department baseline + gates
                     (never import pilot numbers)]
                                        |
                    [Enterprise expansion, department by department]
```

## Two alternates — when each wins

**Big-bang enterprise rollout on a fixed date.** Wins on executive simplicity; loses on per-department readiness and turns local issues into enterprise failure. Choose only where departments are near-identical. **Let each department buy independently.** Wins on local fit; loses platform leverage, pricing and shared learning. Choose if the enterprise genuinely has no central authority.

## Scaling and deployment — AWS / Google Cloud / Azure

Enterprise scale means identity, audit and data-residency consistency across departments: single sign-on, role-based access per department, central audit export, and deployment in the customer's cloud tenancy (AWS/GCP/Azure) with department-level data isolation. Version prompts, schemas and eval sets per department so one team's change cannot silently alter another's behaviour.

## Traps

- Promising claims numbers to underwriting before measuring its baseline.
- Scaling pod heroics instead of productising the repeated work.
- Expansion forks per department, discovered at upgrade time.
- Neglecting the original department until the reference win decays.

## Follow-ups with model answers

**A department head wants to skip the mini-pilot gates. Response?** Offer a compressed gate set using the playbook's eval templates; skipping measurement entirely converts expansion into faith, and the first incident will re-litigate everything.

**Original sponsor resists losing control. Handling?** Give them the centre-of-excellence chair and public credit; expansion governance needs their sponsorship, not their bottleneck.

**Second department's results are half the pilot's. Failure?** Compare against its own baseline and prerequisites; half of claims' gain may still clear its business case, and the gap teaches where the playbook needs strengthening.

## Deep dive — sensitivity, failure drills and operating plan

### Stress-testing the claims arithmetic before billing inherits it

The pilot saving is a product, not a constant: daily saving $S = V \times (c_0 - c_1)$, where $V = 1{,}800$ claims per day, $c_0 = \text{USD }11.00$ and $c_1 = \text{USD }4.60$. Hence $S = 1{,}800 \times 6.40 = \text{USD }11{,}520$ per day, or USD 2.88 million over an assumed 250 operating days. That annualisation is itself an assumption to state in the steering pack, because a seven-day claims operation and a weekday billing operation do not share a denominator.

Vary volume first. If only 70 percent of claims actually route through the new path, $V$ falls to 1,260 and $S = 1{,}260 \times 6.40 = \text{USD }8{,}064$ per day, USD 2.016 million annually. Vary unit economics next: if messier documents push handling cost to USD 7.50 rather than USD 4.60, the unit saving shrinks to USD 3.50 and full volume yields only $1{,}800 \times 3.50 = \text{USD }6{,}300$ per day. Combine both disappointments and $S = 1{,}260 \times 3.50 = \text{USD }4{,}410$ per day, USD 1.1025 million a year — still positive, but no longer obviously funding two pods plus a centre of excellence.

Put an explicit programme cost against it. Suppose, purely for this sensitivity, that two pods, platform run costs and the centre of excellence cost USD 1.2 million a year. Break-even then requires:

$$
S^{*} = \frac{1{,}200{,}000}{250} = \text{USD }4{,}800 \text{ per day}
$$

At 1,800 claims daily that means a unit saving of at least $4{,}800 / 1{,}800 = \text{USD }2.67$, i.e. handling cost no worse than USD 8.33. At the pilot unit saving of USD 6.40, volume could fall to $4{,}800 / 6.40 = 750$ claims per day before the programme stops covering itself. The combined downside above, USD 4,410 per day, sits below USD 4,800, so that is the flip point: pause the third department, run one pod instead of two, and spend the freed capacity on document-quality remediation in billing rather than opening customer service. Cycle time deserves the same treatment: 26 to 10 hours is a $16/26 = 61.5$ percent reduction, but if billing starts at 14 hours, promising 62 percent implies 5.3 hours, a claim nobody has measured.

### Pre-mortem: billing quietly poisons the reference story

Imagine week six in billing: a new invoice template from a major supplier shifts field positions, extraction confidence stays high, yet amounts land in the wrong fields. Adjusters in claims hear about it first and trust in the whole programme wobbles. Detection must therefore be department-local and fast: straight-through rate falling more than 5 percentage points week on week, field-level accuracy on a daily 200-document labelled sample below 97 percent for amounts or below 95 percent overall, rework queue age exceeding 24 hours, or claims cycle time regressing above 12 hours for three consecutive days. Any two triggers freeze new billing document types. Containment is to route the offending template family back to manual handling via schema version pinning, keep other templates flowing, and notify the billing champion and sponsor with counts of affected documents, not adjectives. Rollback means reverting to the previous extraction schema and prompt version, reprocessing the affected cohort, and requiring a fresh 500-document eval pass before that template re-enters automation. Claims keeps its own pinned versions throughout, so a billing incident cannot mutate the reference deployment.

### Ninety days, sequenced by similarity

Days 1–30, owner FDPM with the claims centre-of-excellence lead: publish the playbook with prerequisites, instrument billing baselines (volume, unit cost, template mix, error tolerance), and agree mini-pilot gates with the billing champion. Gate: baseline signed and document-quality sample scored; no build beyond connectors until then. Days 31–60, owner billing pod lead, security reviewer named per department: ship the billing mini-pilot on two template families, reuse eval harness and audit logging unchanged, log every requested variant with its activation-price consequence. Gate: field accuracy and rework inside guardrails for two consecutive weeks, claims metrics unregressed. Days 61–90, owner enterprise sponsor with FDPM: decide customer-service entry using billing evidence, open its security review, and price the enterprise agreement with per-department activation tiers. Gate: billing unit saving measured against its own baseline clears the USD 4,800-per-day programme logic in aggregate, or expansion slows to one pod. Underwriting discovery may start, but no date is promised.

### Sources

- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Playbook | Pilot codified with prerequisites and honest conditions |
| Sequencing | Departments ordered by similarity and readiness |
| Productisation | Repeated 80% built once, configuration over forks |
| Governance | Per-department gates and scorecards, original win protected |

## 60–90 second closing

Expansion fails when companies scale the story instead of the system. I would codify the claims pilot into a playbook with prerequisites, sequence departments by similarity — billing next, underwriting last — and give each its own baseline and signed gates rather than borrowed numbers. The repeated eighty percent gets productised, the original pod becomes a centre of excellence, and claims metrics keep reporting so the reference stays true. Hypothetical savings of eleven thousand dollars a day in claims fund the journey, but each department earns its own business case. That is how a win becomes an enterprise platform.
