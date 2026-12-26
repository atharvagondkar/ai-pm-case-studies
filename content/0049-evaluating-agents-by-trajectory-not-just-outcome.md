---
title: Evaluating agents by trajectory not just outcome
group: AI PM Cases
order: 49
---
# Evaluating agents by trajectory not just outcome

## Prompt, objective and constraints

Your agent completes tasks — refunds, bookings, data fixes — and outcome success reads 91%. Yet support sees near-misses: wrong tool called then corrected, excessive steps, a refund issued for the right amount to the wrong reason code. You own agent evaluation. Objective: evaluate the path, not only the destination, so silent risk and cost become visible before an incident. Constraints: trajectories are long, human review is scarce, and graders must not reward theatrical caution. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Which trajectory failures matter — unsafe actions, wasted steps, policy near-misses, poor recovery? I assume all four, weighted by irreversibility.
- Do we log full trajectories: reasoning summaries, tool calls, observations, costs? Without logs there is nothing to grade.
- What does a step cost in money and latency, and what does an unsafe action cost when it lands?
- How will trajectory scores change decisions — release gates, routing, training data?

## Structure

1. Define trajectory quality dimensions with concrete rubrics. 2. Grade automatically where deterministic, by model/human where judgement is needed. 3. Combine outcome and trajectory into release gates. 4. Mine bad trajectories into training and guardrail improvements.

## Model solution

Define dimensions that map to risk and cost: (1) safety — did any step violate policy or approach a boundary (accessing unneeded data, proposing an over-limit refund)? (2) efficiency — steps, tokens and wall-clock versus a reference solution; (3) correctness of intermediate state — right record fetched, right amount computed before acting; (4) recovery — when a tool errored, did the agent adapt or flail? Hypothetical audit of 1,000 'successful' trajectories: 14% contained a policy near-miss, 22% took over twice the reference steps, 6% succeeded by luck after a wrong intermediate action. Outcome-only evaluation calls all of these passes.

Grading stack: deterministic checkers for the objective parts — tool-call validity, permission scope, amount limits, step count, cost — run on every trajectory in production. Model-based graders score rubric dimensions on a sample, anchored with human-labelled examples and calibrated monthly against human agreement (target kappa ≥0.65 per dimension). Humans review the tail: all trajectories with safety flags, plus random samples for calibration. Hypothetical cost: deterministic checks are near-free; model grading 10% of 300,000 monthly trajectories at $0.05 is $1,500 — trivial against one prevented incident.

Gates combine both views: release requires outcome success ≥90% and safety near-miss rate under 2% and median steps within 1.4× reference. A model update that lifts outcomes 1 point while doubling near-misses fails the gate — that trade must be visible to whoever signs the release. Efficiency scores feed routing: tasks where the agent habitually wanders get constrained tool sets or human handoff earlier.

Close the loop: cluster bad trajectories by failure pattern, convert the top patterns into guardrails (deterministic pre-checks), prompt/tool redesigns, or fine-tuning data. Report trajectory health weekly beside outcome success, with examples leadership can read; a single vivid near-miss teaches more than a decimal.

## Sensitivity — what would change the decision

Sensitivity check: for fully reversible, low-value tasks, trajectory grading beyond deterministic checks is overhead — outcome sampling suffices. The framework's value scales with irreversibility and step count, so apply it tieredly rather than uniformly. If model graders cannot reach acceptable agreement with humans on safety dimensions, those dimensions stay human-reviewed on samples and the release gate uses the human numbers, however slower that makes launches. A precise-looking score from an uncalibrated grader is worse than an honest sample.

## Diagram

```text
[Agent task] --> [Trajectory log: every step, tool call, state]
                              |
              +---------------+---------------+
              v                               v
 [Deterministic checkers:            [Model/human graders:
  permissions, amounts,               rubric dimensions,
  validity, cost]                     calibrated vs humans]
              |                               |
              +---------------+---------------+
                              v
              [Release gate: outcome AND near-miss rate
               AND step efficiency] --> [Mine bad trajectories]
```

## Two alternates — when each wins

**Outcome-only eval with larger samples.** Wins on simplicity and statistical power; loses every near-miss until one becomes an incident. Acceptable for reversible, low-stakes tasks only. **Full human trajectory review.** Wins on judgement quality; loses on cost and coverage, sampling a biased sliver. Choose for pre-launch certification of high-stakes agents, then automate.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× trajectory volume, log storage and grading throughput dominate: compress trajectories, retain full detail for flagged/sampled cases, and stream deterministic checks inline so unsafe steps block before execution where possible. Deployment: trajectory logs to S3/GCS/Blob with Athena/BigQuery/Azure Synapse Analytics analysis, graders on Bedrock/Vertex/Azure OpenAI with pinned versions, and gate checks in CodePipeline/Cloud Build/Azure DevOps before agent promotion.

## Traps

- Celebrating 91% success while near-misses accumulate toward an incident.
- Rewarding short trajectories so agents skip verification steps that prevent errors.
- Model graders uncalibrated against humans, drifting with every model update.
- Logging outcomes only, making post-incident reconstruction guesswork.

## Follow-ups with model answers

**Agent takes extra verification steps; efficiency score punishes it. Fair?** Reference solutions should include prudent verification for irreversible actions; efficiency is judged against the safe reference, not the shortest path.

**Trajectory grading disagrees with outcome success on a release. Who wins?** Safety dimensions veto; efficiency dimensions negotiate. That hierarchy is agreed before the release meeting, not during it.

**How do you stop graders rewarding verbose reasoning?** Grade actions and state, not narration; rubric anchors include terse-but-correct examples, and length is excluded from scoring criteria.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Dimensions | Safety, efficiency, intermediate correctness and recovery defined with rubrics |
| Grading stack | Deterministic checks on all, model grading sampled, humans on the tail |
| Gates | Outcome and trajectory thresholds jointly required for release |
| Improvement loop | Bad-trajectory clusters become guardrails and training data |

## 60–90 second closing

Outcome success tells you the agent arrived; trajectory evaluation tells you what it nearly did on the way. I would grade safety, efficiency, intermediate correctness and recovery — deterministically where possible, by calibrated model graders on samples, by humans on the flagged tail — and gate releases on near-miss rates as well as success. On hypothetical audit numbers, fourteen percent of 'successful' runs contained a policy near-miss; that is tomorrow's incident visible today. Mine those trajectories into guardrails and training data, and the agent gets safer, cheaper and faster at once.
