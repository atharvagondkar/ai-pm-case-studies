---
title: FDPM: pilot success metrics and eval gates the customer signs
group: Forward Deployed PM
order: 52
---
# FDPM: pilot success metrics and eval gates the customer signs

## Prompt, objective and constraints

Your pilot at an insurance customer processes claims documents. The customer will expand to production if it 'works'; nobody has defined works. Their operations VP cares about cycle time, their risk lead about extraction errors, finance about cost per claim. You own the pilot agreement. Objective: metrics and eval gates all three sign before the pilot starts, so the expansion decision is evidence, not negotiation. Constraints: six-week pilot, 3,000 historical claims available, production data access pending security review. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Which metric is primary, which are guardrails, and who arbitrates conflict? I assume cycle time primary, error rate and cost as guardrails with veto power.
- What is the human baseline for accuracy and cycle time on comparable claims?
- What sample size proves the error rate the risk lead needs? Rare-error claims need large samples.
- What happens on a near-miss — extend, shrink scope, or stop? Agree it now.

## Structure

1. Translate each stakeholder's concern into a metric with a baseline. 2. Build the eval set from historical claims with adjudicated labels. 3. Set gates with sample sizes that make them meaningful. 4. Sign the one-page scorecard before processing a single document.

## Model solution

The scorecard, hypothetical numbers: primary — median cycle time from document receipt to adjuster-ready summary, baseline 26 hours, gate ≤8 hours. Guardrails — critical field error rate (policy number, amount, dates) ≤0.5% against adjudicated labels, human baseline 0.8%; cost per claim ≤$4.20 all-in versus $11 manual; adjuster acceptance (summary used without major rewrite) ≥80%. Each metric names its measurement method and owner, because a metric without a method is a future argument.

Eval set design: 3,000 historical claims stratified by type, complexity and scan quality, labels adjudicated by two senior adjusters on critical fields. Sample-size honesty: to claim error rate ≤0.5% with confidence, observing zero critical errors in 600 claims bounds the true rate around 0.5% (rule of three: 3/600); the full 3,000 gives resolution to distinguish 0.5% from the 0.8% baseline. State this in the agreement so nobody over-reads a clean small sample. Hold out 20% of the eval set untouched until final scoring, preventing tuning-to-the-test.

Run the pilot in shadow for two weeks (outputs compared, not used), then assisted mode for four (adjusters use summaries, edits logged). Weekly scorecard review with all three stakeholders; no metric definitions change mid-pilot without written amendment. Pre-agree outcomes: gates met → production contract for the pilot claim types with expansion pricing; primary met but guardrail missed → scoped extension fixing the guardrail; primary missed → stop, with a joint findings document. The customer signs because the gates protect them; you insist because they protect you from moving goalposts.

## Sensitivity — what would change the decision

Sensitivity check: if claim mix shifts seasonally — storm claims, holiday travel — a six-week pilot may not represent production, so the agreement should name mix assumptions and a re-baseline trigger. If adjuster acceptance is high but cycle time barely moves, the bottleneck sits elsewhere in their workflow and expansion value must be re-argued honestly. Gates protect against self-deception only if the conditions behind them are stated alongside the numbers.

One more protection: name the data-freeze date for eval labels and the exact model/prompt version scored. Pilots quietly improved mid-flight produce results nobody can reproduce in production, and the customer's risk team will ask. Version discipline during the pilot is what makes the signed gates evidence rather than theatre, and it costs nothing beyond refusing silent tweaks.

## Diagram

```text
[Stakeholder concerns] --> [Metric + baseline + method + owner each]
                                        |
                    [Eval set: historical claims, adjudicated labels,
                     20% held out untouched]
                                        |
                    [Gates sized by sample-size maths:
                     cycle time | critical errors | cost | acceptance]
                                        |
                    [One-page scorecard SIGNED before pilot starts]
                                        |
                    [Score once, against the signed gates]
```

## Two alternates — when each wins

**Customer satisfaction as the sole criterion.** Wins on simplicity; loses when the VP loves it and Risk vetoes on unmeasured errors. Choose only for low-stakes internal tools. **Vendor-standard benchmark suite.** Wins on comparability across customers; loses relevance to this customer's claim mix. Use as a supplement, never the gate.

## Scaling and deployment — AWS / Google Cloud / Azure

Eval infrastructure must be reusable across customers: versioned eval sets and scoring pipelines deployable in the customer's AWS/GCP/Azure tenancy, results exported to their BI tool, and model/prompt versions pinned per scoring run. Store adjudicated labels with access controls — they contain claim data — in S3/GCS/Blob with retention agreed in the pilot contract.

## Traps

- Starting the pilot with 'we will know success when we see it'.
- Error-rate claims from samples too small to support them.
- Tuning on the full eval set, then reporting it as validation.
- Metrics owned by the vendor alone; the customer must co-own measurement.

## Follow-ups with model answers

**Adjusters love it, error gate misses narrowly. Expansion?** By the signed agreement: scoped extension on the error cause, production only for claim types meeting gates. Waiving guardrails under enthusiasm is how incidents get scheduled.

**Historical claims prove easier than live ones. Adjustment?** Report shadow vs assisted results separately, refresh eval set with live-sampled claims, and re-baseline gates transparently if mix shifted.

**Finance wants cost per claim including their staff time. Include?** Yes — all-in cost is the honest number; define inclusions in the scorecard so both sides compute identically.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Scorecard | Primary metric plus veto guardrails, each with method and owner |
| Eval set | Stratified, adjudicated, holdout protected from tuning |
| Statistics | Sample sizes matched to error-rate claims, limits stated |
| Pre-agreed outcomes | Expand, extend or stop decided before results arrive |

## 60–90 second closing

A pilot without signed gates is a demo with a longer runtime. I would put cycle time, critical error rate, all-in cost and adjuster acceptance on one page, each with a baseline, a measurement method and an owner, and size the eval set so the error claims actually mean something. Shadow first, then assisted, with weekly reviews and no mid-pilot redefinitions. Gates met means production; guardrail missed means a scoped fix; primary missed means we stop. All three stakeholders sign because the scorecard protects everyone — including us.
