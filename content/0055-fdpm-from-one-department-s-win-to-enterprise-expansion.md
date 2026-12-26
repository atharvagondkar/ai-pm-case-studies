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

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Playbook | Pilot codified with prerequisites and honest conditions |
| Sequencing | Departments ordered by similarity and readiness |
| Productisation | Repeated 80% built once, configuration over forks |
| Governance | Per-department gates and scorecards, original win protected |

## 60–90 second closing

Expansion fails when companies scale the story instead of the system. I would codify the claims pilot into a playbook with prerequisites, sequence departments by similarity — billing next, underwriting last — and give each its own baseline and signed gates rather than borrowed numbers. The repeated eighty percent gets productised, the original pod becomes a centre of excellence, and claims metrics keep reporting so the reference stays true. Hypothetical savings of eleven thousand dollars a day in claims fund the journey, but each department earns its own business case. That is how a win becomes an enterprise platform.
