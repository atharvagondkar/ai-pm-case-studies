---
title: Build the eval set before replacing rules with ML
group: AI PM Cases
order: 8
---
# Build the eval set before replacing rules with ML

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
A rules engine classifies support tickets into 24 queues; accuracy is plateauing and rules are a maintenance swamp. ML team wants to replace it with a model next sprint. Objective: design the evaluation set and launch gate so you can prove the model is better — and catch where it is worse — before customers do. Constraints: historical labels are noisy (agents re-route silently), some queues are rare but critical (fraud, safety), traffic mix shifts seasonally.

## Clarifying questions
- What is the cost of each confusion pair — fraud→billing vs billing→fraud are not equal?
- How were historical labels created, and what is estimated label noise?
- Which queues are critical regardless of volume?
- What latency and cost envelope must the model meet?
- Who owns labelling budget and adjudication of disagreements?

## Structure
1. Define the decision the eval must support: ship, shadow, or stop.
2. Sampling: representative core + stratified critical slices + adversarial set.
3. Labelling protocol with agreement measurement.
4. Metrics: cost-weighted error, per-queue precision/recall, calibration.
5. Gate thresholds and ongoing drift monitoring.

## Model solution
Hypothetical volume: 300,000 tickets/month. Rules accuracy measured properly (not assumed): sample 2,000 recent tickets, dual-label with adjudication; rules score 81% exact-queue, but cost-weighted error is dominated by 1.2% of fraud/safety tickets misrouted to general queues, adding a day of delay.

Eval set construction (total ~4,000):
- **Representative core 2,000:** random sample of last 60 days, preserving natural mix — estimates headline performance.
- **Critical slices 1,200:** 200 each from fraud, safety, legal, VIP, outage, billing-dispute queues (oversampled) — estimates tail performance where cost lives.
- **Adversarial/edge 800:** multi-intent tickets, sarcasm, non-native English, pasted error logs, very short ("still broken"), tickets mentioning two products.
Freeze the set with version control; never train on it. Refresh quarterly with new samples, keeping a fixed regression subset.

Labelling: two trained labellers per ticket using a written taxonomy guide with examples; disagreements adjudicated by a senior agent. Measure inter-rater agreement (Cohen's kappa target ≥0.8); queues below that have a taxonomy problem, not a model problem — fix definitions first. Budget hypothetically: 4,000 × 2 labels × 90 seconds ≈ 200 hours; at $25/hour ≈ $5,000. Cheap insurance against a bad launch.

Metrics and gate:
- Cost-weighted error: assign each confusion pair a cost (fraud→general = 50, general→fraud = 5, billing→technical = 3...). Model must beat rules by ≥20% on cost-weighted error, not just accuracy.
- Per-critical-queue recall ≥ rules recall, with fraud recall ≥98% absolute.
- No queue precision drops >5 points (protects downstream teams from floods).
- Calibration: when model confidence <0.7, route to human triage; measure coverage vs accuracy at that threshold.
- Shadow mode 2 weeks on live traffic comparing model vs rules vs final agent routing before any customer impact.

Hypothetical result pattern to expect: model 87% accuracy, cost-weighted error down 35%, but legal recall 91% vs rules 96% — gate fails, hybrid ships: model for 22 queues, rules retained as guardrail for legal/fraud patterns. That is a success of the eval, not a failure of the model.

## Diagram

```text
[Production tickets] --> [Sampling: representative core]
                              + [critical slices oversampled]
                              + [adversarial set]
                                      |
                                      v
                    [2 labellers + adjudication, kappa check]
                                      |
                                      v
              [Frozen eval set] --> [Rules vs ML: cost-weighted error]
                                      |
                          [Ship / shadow / stop gate]
```

## Two alternates, and when each wins
- **Ship model, monitor production metrics.** Wins if misrouting cost is low and reversible; loses here because silent re-routing hides errors and critical queues are rare.
- **Keep rules, add ML only for unclassified.** Wins if rules are actually strong on critical slices; loses on maintenance and coverage of new ticket types.

## Metrics and guardrails
Gate metrics above; post-launch: re-route rate by queue, time-to-first-response for critical queues, confidence distribution drift, weekly sampled labelling of 200 live tickets. Guardrail: automatic fallback to rules if critical recall in sampled live data drops below threshold.

## Scaling and deployment — AWS / GCP / Azure
Eval harness in CI: every model/prompt change runs the frozen set. SageMaker/Bedrock evals on AWS, Vertex AI evaluation on GCP, Azure AI Foundry evaluations on Azure — or plain code in your repo, which is often better because cost matrix and slices are custom. Store eval data with PII redaction and access control.

## Traps
- Training on the eval set, or tuning until it passes, then reporting it as unbiased.
- Accuracy-only gate that hides critical-queue regressions.
- Labels copied from historical routing, importing past mistakes as ground truth.
- No adversarial slice; production will supply one anyway.
- One-time eval with no drift monitoring after launch.

## Follow-ups, with answers
**ML team says labelling delays launch 3 weeks.** Shadow mode can start now; labelling in parallel. Delay cost is small vs misrouted fraud cost — show the cost matrix.
**Kappa is 0.62 on two queues.** Taxonomy overlap; merge queues or write disambiguation rules with agents before modelling.
**Model beats rules overall but fails one slice.** Hybrid routing or targeted training data for that slice; do not average away a critical failure.
**Traffic mix shifts at launch.** Representative core re-weighted by current mix; critical slices unchanged; monitor confidence drift weekly.

## Rollout and decision timeline
Week 1: taxonomy guide and labelling pilot on 200 tickets to measure agreement; fix queue definitions where kappa is low before spending the full labelling budget. Weeks 2–3: full 4,000-ticket eval labelled and frozen, rules baseline scored, cost matrix signed off by Support and Fraud owners — the matrix is a business decision, not an ML artefact. Week 4: model scored offline; if gate passes, shadow mode on live traffic for two weeks comparing model, rules, and final agent routing. Launch is staged by queue: model takes queues where it clearly wins, rules retain critical slices until their recall proves out in production sampling. Sensitivity: if label noise is higher than expected, headline accuracy differences under three points are noise and the cost-weighted slice results carry the decision. Quarterly eval refresh with a fixed regression subset prevents the set ageing into irrelevance as ticket mix shifts.

## Rubric (/100)
Sampling design (core/slices/adversarial) 25 · labelling protocol and agreement 20 · cost-weighted metrics 25 · gate and shadow plan 20 · drift/fallback 10.

## 60–90 second closing
"Before replacing rules, we buy the ability to know. Hypothetically that is a 4,000-ticket eval: 2,000 representative, 1,200 oversampled from critical queues like fraud and safety, 800 adversarial — dual-labelled with adjudication for about five thousand dollars, frozen and never trained on. The gate is not accuracy; it is cost-weighted error down at least 20%, fraud recall at least 98%, no critical queue worse than rules, plus two weeks of shadow mode. If the model wins overall but fails legal, we ship a hybrid and keep rules as guardrail there. The eval turns an argument about models into a measured decision."
