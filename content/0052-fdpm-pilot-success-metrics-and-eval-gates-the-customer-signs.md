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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the signed gates

The four gates interact, and acceptance is the hinge. Cycle time must fall from a $26$-hour baseline to at most $8$ hours, cost from USD 11 to at most USD 4.20 per claim, critical-field errors to at most $0.5\%$ against a $0.8\%$ human baseline, with adjuster acceptance at least $80\%$. Treat assisted cycle time illustratively as a mean: accepted summaries flow in $8$ hours, rejected ones fall back to the $26$-hour manual path, so blended time at acceptance $a$ is:

$$
T(a) = 8a + 26(1-a) = 26 - 18a
$$

At $a = 80\%$, $T = 11.6$ hours; at $a = 60\%$, $T = 15.2$ hours; holding blended time at or below $12$ hours requires $a \geq 14/18 \approx 77.8\%$ — which is why the $80\%$ acceptance gate is load-bearing rather than cosmetic, and why the scorecard should state whether the $8$-hour gate is a median on assisted claims or a blended figure, since the two diverge exactly when acceptance disappoints. Cost sensitivity is linear and forgiving: saving per claim is $11 - c$, so at the gate $c = 4.20$ the saving is USD 6.80, or USD 20,400 across the $3{,}000$ pilot claims; if all-in cost drifts to USD 7.00, saving falls to USD 4.00 per claim but the case survives until $c = 11$, the true break-even. Error-rate sensitivity is the unforgiving one. On $3{,}000$ claims, $9$ critical errors is $0.3\%$ (pass), $15$ is exactly $0.5\%$ (borderline), and $24$ is $0.8\%$ (human parity, gate failed). The standard error at $p = 0.5\%$ is $\sqrt{0.005 \times 0.995 / 3{,}000} \approx 0.13$ percentage points, so an observed $0.5\%$ is consistent with a true rate near $0.75\%$ — close to the human baseline the risk lead wants beaten. The untouched $600$-claim holdout is weaker still: zero errors there bounds the true rate only around $3/600 = 0.5\%$ by the rule of three. The recommendation flips accordingly: a borderline error result should trigger the pre-agreed scoped extension with a larger adjudicated sample, not a production signature argued from a point estimate.

### Failure drill: storm-season mix shift

Pre-mortem: a storm surge floods the pilot with water-damage claims whose scanned documents are far messier than the historical mix; extraction errors on amounts climb while headline cycle time still looks fine, and adjusters quietly stop trusting summaries. Detection: critical-error rate above $0.5\%$ on a rolling $600$ adjudicated claims, acceptance below $70\%$ for two consecutive weeks, cost per claim above USD 5.50 as retries multiply, and claim-mix monitoring showing any stratum's share moving more than $10$ percentage points from the eval-set composition. Containment: route the affected claim types back to manual processing, freeze model and prompt versions (no silent mid-pilot fixes), and notify the operations VP, risk lead and finance owner the same day with the stratified numbers. Rollback is to shadow mode for those strata while a refreshed eval set is adjudicated from live claims; production expansion proceeds, if at all, only for claim types still meeting every gate. Because outcomes were pre-agreed, this is executing the contract, not renegotiating it under pressure.

### 30-60-90 day operating plan

Days 1–30 (forward-deployed PM with operations VP, risk lead and finance owner): agree the one-page scorecard with baselines, methods and owners; build the stratified $3{,}000$-claim eval set with two-adjuster adjudication and a sealed $20\%$ holdout; run shadow mode. Gate: all three stakeholders sign before any output is used; shadow error and cycle-time results reported against gates without tuning on the holdout. Days 31–60 (pod engineers with senior adjusters): assisted mode with edits logged, weekly scorecard reviews, no metric redefinitions without written amendment. Gate: acceptance tracking to $80\%$, blended cycle time consistent with the $T(a)$ arithmetic, error rate inside $0.5\%$ on accumulating adjudicated samples. Days 61–90 (forward-deployed PM with the three signatories): final scoring including the untouched holdout, then execute the pre-agreed outcome — production for passing claim types, scoped extension for a missed guardrail, or stop with a joint findings document. Gate: the decision cites the signed numbers, including confidence limits on the error rate, so expansion is evidence the customer's own risk lead can defend internally.

### Sources

- NIST, Artificial Intelligence Risk Management Framework: Generative AI Profile: https://doi.org/10.6028/NIST.AI.600-1
- OpenAI, getting started with OpenAI Evals: https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Scorecard | Primary metric plus veto guardrails, each with method and owner |
| Eval set | Stratified, adjudicated, holdout protected from tuning |
| Statistics | Sample sizes matched to error-rate claims, limits stated |
| Pre-agreed outcomes | Expand, extend or stop decided before results arrive |

## 60–90 second closing

A pilot without signed gates is a demo with a longer runtime. I would put cycle time, critical error rate, all-in cost and adjuster acceptance on one page, each with a baseline, a measurement method and an owner, and size the eval set so the error claims actually mean something. Shadow first, then assisted, with weekly reviews and no mid-pilot redefinitions. Gates met means production; guardrail missed means a scoped fix; primary missed means we stop. All three stakeholders sign because the scorecard protects everyone — including us.
