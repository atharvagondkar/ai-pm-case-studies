---
title: Novelty or value? Long-term holdouts for AI
group: AI PM Cases
order: 42
---
# Novelty or value? Long-term holdouts for AI

## Prompt, objective and constraints

Your AI summary feature launched with a two-week A/B test: engagement up 11%. Three months later the lift looks like 2%, and leadership asks whether the feature earns its inference cost. You own measurement. Objective: design a long-term holdout that separates novelty from durable value without permanently denying users a good feature. Constraints: users share content across groups, the feature improves monthly, and the team resists withholding anything. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What is the durable value metric — retention, task success, revenue — and over what horizon? I assume 90-day retention and weekly task completion, not clicks.
- How much cross-contamination exists between treatment and control via sharing? That decides randomisation unit.
- Is the feature still changing monthly? A holdout against a moving treatment measures a programme, not a version.
- What decision rides on the result — keep, kill, charge for it? The stakes set holdout size and duration.

## Structure

1. Define durable value and the decision threshold in advance. 2. Size and randomise the holdout to survive contamination and attrition. 3. Track novelty decay explicitly with cohort curves. 4. Pre-commit readout dates and what each outcome triggers.

## Model solution

Name the decision: if durable lift in 90-day retention is under 0.5 percentage points, the feature moves behind the paid tier; above 1 point, it stays free and gets more investment. Hypothetical economics: inference costs $0.9m a year at current usage; a retained user is worth $26 a year; with 4m monthly users, 0.5 points of retention is 20,000 users × $26 = $520k — below cost — while 1 point is $1.04m, above it. That arithmetic sets the effect size worth detecting.

Design: hold out 5% of users (200,000) from the feature for two quarters, randomised at account level, stratified by tenure and activity so heavy users do not skew arms. Five percent is large enough to detect ~0.4-point retention differences with reasonable power, small enough to defend ethically and commercially — and holdout users get the feature at readout, with the delay disclosed internally as a measurement cost. Contamination via shared summaries: tag shared artefacts, measure control-group exposure, and if exposure exceeds roughly 10%, switch analysis to cluster randomisation by team/workspace.

Read novelty decay directly: plot weekly engagement lift by cohort week since exposure. Hypothetical pattern: +11% week one, +6% week four, +2.5% week twelve, flattening — the flattening level, not the launch spike, is the value estimate. Pair with task-success sampling (did the summary save a meeting, answer the question) so engagement is not just curiosity clicks, and watch guardrails: complaint rate, summary-error reports, and support contacts.

Governance: pre-register metrics, thresholds and readout dates; freeze major feature changes during the holdout or version the treatment and analyse by version; report interim results only on guardrails, not the primary metric, to avoid peeking-driven decisions. When the holdout ends, ramp the feature to holdout users and keep a small rolling 1% holdout if the feature keeps changing — measurement as infrastructure, not a one-off trial.

## Sensitivity — what would change the decision

Sensitivity check: if inference cost halves through smaller models, the retention threshold for keeping the feature free falls to roughly 0.25 points, and the same holdout result flips the decision. If retained-user value is mostly advertising rather than subscription, value estimates get noisier and thresholds need wider confidence bands. State both sensitivities in the readout so leadership sees the decision as a function of costs they control. A holdout that only answers keep-or-kill, without the cost curve, wastes half its information.

## Diagram

```text
[Users] --> [Randomise: 95% feature / 5% long-term holdout]
                        |
              [Pre-registered threshold: retention lift
               that covers inference cost]
                        |
              [Cohort curves: novelty decay week 1 -> 12]
                        |
              [Contamination check: shared artefacts]
                        |
        +---------------+---------------+
        | lift > threshold              | lift < threshold
        v                               v
 [Keep free, invest]             [Move behind paid tier]
```

## Two alternates — when each wins

**Short A/B tests only, decide fast.** Wins on speed and team morale; loses exactly the novelty question, and you will fund decaying features. Fine for reversible UI tweaks, wrong for costly AI. **Staggered rollout by region as a natural experiment.** Wins when withholding is politically impossible; loses cleanliness — regions differ in seasonality and mix. Choose with difference-in-differences analysis and honest caveats.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× scale, holdout infrastructure must be platformised: assignment service with consistent hashing, exposure logging, and experiment registries so teams do not run overlapping holdouts on the same users. Deployment: feature flags via AppConfig/LaunchDarkly-style tooling, assignment and events into S3/GCS/Blob-backed warehouses (Athena/BigQuery/Azure Synapse Analytics), and inference cost attribution per arm from Bedrock/Vertex/Azure OpenAI usage logs so value and cost share one dashboard.

## Traps

- Reading a two-week novelty spike as durable value and staffing to it.
- Peeking weekly and stopping when the chart looks good.
- Holdout so small it can only detect effects larger than the decision threshold.
- Control users exposed via sharing, silently shrinking the measured lift toward zero.

## Follow-ups with model answers

**Team says withholding a loved feature is unethical. Answer?** Five percent for two quarters, with guardrails and guaranteed later access, is how we avoid charging everyone — or killing the feature — on a guess. The unethical option is deciding blind.

**Feature improves mid-holdout. Restart?** Version the treatment; if the improvement is material, extend the holdout and analyse by version rather than pretending it is one feature.

**Lift lands at 0.7 points, between thresholds. Decide how?** Pre-committed middle action: keep free, cut inference cost via smaller models, re-read in a quarter. Ambiguity planned for is not indecision.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: break-even lift, power and contamination

The decision arithmetic is a break-even retention lift. With 4 million monthly users, retained-user value of USD 26 yearly, and inference cost of USD 0.9 million yearly, the lift $\Delta$ that exactly covers cost satisfies

$$
4{,}000{,}000 \times \Delta \times 26 = 900{,}000
\quad\Rightarrow\quad
\Delta^* = \frac{900{,}000}{104{,}000{,}000} \approx 0.87 \text{ percentage points.}
$$

That sits between the pre-committed 0.5-point and 1-point thresholds, which is why the middle action exists. Sensitivities move it a lot: halving inference cost to USD 0.45 million drops $\Delta^*$ to about $0.43$ points, so a 0.5-point result now keeps the feature free; halving retained-user value to USD 13 doubles $\Delta^*$ to $1.73$ points, beyond what the novelty-decayed lift plausibly delivers, and the feature should be paid or cut. Reporting the readout as a function of these two inputs, rather than a single verdict, is the honest output.

Power must match the threshold. With a 5% holdout, arms are 200,000 and 3.8 million users. Assuming baseline 90-day retention near $40\%$, the standard error of the difference is approximately $\sqrt{0.4 \times 0.6 \times (1/200{,}000 + 1/3{,}800{,}000)} \approx 0.00112$, or $0.11$ percentage points, giving a minimum detectable effect near $2.8 \times 0.11 \approx 0.31$ points at conventional power. That resolves the 0.5-versus-1-point decision, but a 1% holdout would roughly double the standard error and blur exactly the region that matters. Contamination dilutes the signal: if $10\%$ of control users see shared summaries, observed lift is about $0.9$ of true lift, so a true $0.87$-point effect reads as $0.78$ points; at $25\%$ exposure it reads as $0.65$ points and risks a false paid-tier decision. Exposure measurement is therefore not hygiene; it is bias correction. Novelty decay compounds this: engagement falling from $+11\%$ to $+2.5\%$ by week twelve suggests fitting the flattening level, because annualising week-one lift overstates value roughly fourfold.

### Failure drill: the holdout leaks

Pre-mortem: shared summaries spread through team workspaces, control exposure reaches $30\%$, a mid-holdout model improvement lifts treatment quality, and an interim peek shows a flattering but meaningless gap. Detection thresholds: measured control exposure above $10\%$, arm imbalance in tenure or activity beyond $0.5$ percentage points, guardrail complaint or error-report rate up $20\%$ versus baseline, or treatment version changing without a version tag. Containment: stop interim primary-metric reporting immediately, switch analysis to cluster randomisation by workspace for the remaining period, extend the holdout by one quarter to recover power, and version the treatment so pre- and post-improvement cohorts are analysed separately. The Experimentation lead owns the call; the PM owns stakeholder communication that the readout date moves. Rollback, if guardrails breach rather than merely measurement quality, means releasing the feature to holdout users early and accepting a staggered-rollout analysis with difference-in-differences caveats instead of pretending the experiment survived.

### 30-60-90 day operating plan

Days 1-30, Experimentation lead with Data Science and Finance: pre-register the primary metric, $\Delta^*$ under cost and value scenarios, thresholds and readout dates, and instrument shared-artefact exposure; gate is signed decision rules before assignment begins. Days 31-60, PM with ML Engineering: launch the 5% account-level holdout stratified by tenure and activity, freeze or version major feature changes, and attribute inference cost per arm; gate is exposure below $10\%$ and arm balance within tolerance. Days 61-90, Data Science with Support Operations: report guardrails only, plot cohort novelty-decay curves, and sample task success qualitatively; gate is no peeking at the primary metric and a contamination-corrected power check confirming the holdout can still resolve 0.5 points. At two quarters, holdout users receive the feature, and a rolling 1% holdout continues only if the feature keeps changing materially.

### Sources

- OpenAI Cookbook, Getting Started with OpenAI Evals: https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Decision framing | Thresholds tied to inference cost vs retained-user value |
| Design | Account-level holdout sized for the effect that matters, contamination measured |
| Novelty analysis | Cohort decay curves, task success beside engagement |
| Governance | Pre-registration, guardrail-only interim reads, versioned treatment |

## 60–90 second closing

A two-week test measured curiosity, not value. I would hold out five percent of accounts for two quarters, sized to detect the retention lift that actually covers inference cost, and read the cohort decay curve until it flattens. Thresholds are committed in advance: under half a point, the feature goes paid; over a point, it stays free and grows. Holdout users get it at readout. That is the honest price of knowing whether we built durable value or a novelty — and it is cheaper than funding the wrong answer for years.
