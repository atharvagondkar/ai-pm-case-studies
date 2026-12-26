---
title: Your LLM judge is biased. Now what?
group: AI PM Cases
order: 33
---
# Your LLM judge is biased. Now what?

## Prompt, objective and constraints

Your team grades model answers with an LLM judge because human review is slow. A spot-check shows the judge prefers longer answers, picks the first option 58% of the time in pairwise tests, and rates its own model family's outputs higher. Releases have shipped on these scores for two quarters. You own eval quality. Objective: restore trustworthy measurement without returning to all-human grading. Constraints: 40,000 judged items a week, decisions needed within a day, and past launch calls may need revisiting. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What decisions ride on judge scores — launch gates, ranking, billing? Higher stakes demand human anchoring, not just a better prompt.
- Do we have any human-labelled gold set? I assume a few hundred items exist but are stale and unrepresentative.
- Is the judge from the same family as a candidate model? Self-preference makes that pairing suspect for close calls.
- How big are the score gaps we act on? If launches hinge on 1–2 points, measurement error swamps the signal.

## Structure

1. Quantify each bias on controlled tests. 2. Build a stratified human gold set as the anchor. 3. Debias the judging protocol, then calibrate. 4. Re-audit past decisions the biased judge touched.

## Model solution

Measure before fixing. Build controlled probes: the same answer pair in both orders (position bias), a correct concise answer against a padded verbose one (length bias), and anonymised outputs from the judge's family versus rivals (self-preference). Hypothetical findings: order flip changes the winner in 17% of pairs, verbose padding wins 64% despite equal content, and self-family answers gain +6 points on a 100-point rubric. Those numbers convert a vague worry into engineering targets: flip rate under 5%, length effect under 2 points, self-preference statistically indistinguishable from zero.

The anchor is a human gold set, designed not scraped: 1,200 items stratified by task type, difficulty and known failure modes, each double-labelled by trained raters with adjudication, refreshed monthly with 200 new items to fight staleness. Cost check, hypothetical: 1,200 items × 2 raters × 4 minutes = 160 rater-hours; at $35/hour fully loaded that is $5,600 for a full 1,200-item labelling cycle (monthly 200-item refreshes cost proportionally less) — trivial beside one bad launch. Report judge quality as agreement with this set: Cohen's kappa for categorical verdicts (target ≥0.7), mean absolute error for scores, and bias deltas on the probes above.

Protocol fixes are cheap and effective: judge every pair twice with swapped order and average; strip model identity and formatting tells; score against a rubric with anchored examples rather than free-form preference; penalise unsupported claims explicitly so verbosity without substance stops paying; and use a judge ensemble from two model families for launch-gate decisions, escalating disagreements to humans. Route by uncertainty: items where judges disagree or scores sit near the launch threshold go to human review — hypothetical 8% of 40,000 weekly items is 3,200 reviews, feasible for a small trained pool, while the clear 92% stay automated.

Finally, audit backwards. Identify launches approved on margins smaller than the measured bias (for example a +3-point win when self-preference alone was +6), re-grade those comparisons under the new protocol, and be willing to roll back or re-test. Publish an eval changelog so teams know which historical scores are comparable and which are not; silent metric changes destroy trust faster than biased ones.

## Diagram

```text
[Answer pair] --> [Bias probes: order swap | verbosity | self-family]
                                        |
                    [Human gold set: stratified, double-labelled]
                                        |
                    [Debiased protocol: judge twice, swapped order,
                     anonymised, rubric-anchored, ensemble]
                                        |
                    [Agreement vs gold: kappa, bias deltas]
                                        |
                    [Re-audit past decisions the biased judge touched]
```

## Two alternates — when each wins

**All-human grading for launch gates, judge for triage.** Wins when release cadence is low and stakes are high; loses on speed and consistency, since humans drift too. Choose it if gold-set agreement cannot reach kappa 0.6 after protocol fixes. **Train a small specialised grader on human labels.** Wins on cost, determinism and no self-preference; loses when task distribution shifts and retraining lags. Choose it once the rubric stabilises and volume justifies the ML investment.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× volume, judging cost and latency dominate: cache rubric-anchored scores for unchanged outputs, batch offline grading, and reserve ensemble judging for gate decisions. Deployment: run judges via Bedrock, Vertex AI or Azure OpenAI with pinned model versions — never a floating alias — log prompts, orderings and raw verdicts to S3/GCS/Blob for replay, and keep the gold set in a versioned dataset (SageMaker Ground Truth, Vertex AI datasets, Azure ML data assets) with rater-agreement reporting.

## Traps

- Tuning the judge prompt until scores look pleasing, without a gold set to prove improvement.
- Letting a model grade its own family's release candidate in a close decision.
- Reporting average scores while flip rate and bias deltas stay hidden in a notebook.
- Treating human labels as infallible; unadjudicated single-rater labels just swap one bias for another.

## Follow-ups with model answers

**Humans disagree with each other too. Why trust them?** Because disagreement is measurable and adjudicable: double-labelling plus adjudication gives an error rate we can state, and rubric ambiguity found in rater disputes improves the rubric itself.

**The judge disagrees with gold mainly on hard items. Problem?** Yes — hard items are where launches are decided. Stratify agreement by difficulty and weight gate decisions toward human review exactly there.

**How often do you re-validate?** Monthly gold refresh, probe suite on every judge model or prompt change, and immediate re-validation when candidate distribution shifts, such as a new task category.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Bias measurement | Controlled probes for position, length and self-preference with numeric targets |
| Gold set | Stratified, double-labelled, adjudicated and refreshed human anchor |
| Protocol | Order swapping, anonymisation, anchored rubrics, disagreement routing |
| Accountability | Back-audit of past launches and an eval changelog |

## 60–90 second closing

A biased judge is worse than no judge, because it manufactures confidence. My fix is to measure each bias on controlled probes, anchor everything to a stratified human gold set that costs a few thousand dollars a cycle, and change the protocol — swapped orders, anonymised outputs, anchored rubrics, human review where judges disagree. Then I would re-grade the launches that shipped on margins smaller than the bias we found. The goal is not a perfect judge; it is a measurement system whose error bars we know and respect when we decide.
