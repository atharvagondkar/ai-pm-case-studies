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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the audit numbers

The case audit found, among $1{,}000$ nominally successful trajectories, a $14\%$ policy near-miss rate, $22\%$ taking over twice the reference steps, and $6\%$ succeeding by luck after a wrong intermediate action, against $91\%$ outcome success and $300{,}000$ monthly trajectories. Monthly successful runs are therefore $300{,}000 \times 0.91 = 273{,}000$, of which near-misses number $273{,}000 \times 0.14 = 38{,}220$. What that means depends entirely on the conversion rate $c$ at which a near-miss becomes a real incident. At $c = 0.01\%$ the expectation is $38{,}220 \times 0.0001 \approx 3.8$ incidents a month; at $c = 0.1\%$ it is $\approx 38$; at $c = 1\%$ it is $\approx 382$. The recommendation to grade trajectories is insensitive across that whole range, because even the mildest case produces several preventable incidents monthly, but the urgency and the case for inline blocking (rather than after-the-fact sampling) flip around $c \approx 0.1\%$: below it, weekly mining suffices; above it, deterministic pre-checks must block before execution.

Grading cost is the other lever. Model-grading a fraction $f$ of trajectories at USD 0.05 each costs $300{,}000 \times f \times 0.05$ dollars monthly: $f = 2\%$ gives USD 300, the case's $f = 10\%$ gives USD 1,500, and $f = 25\%$ gives USD 3,750. Sample size, however, is not the binding constraint on the $2\%$ near-miss gate. The standard error of an estimated rate $\hat{p}$ is:

$$
\mathrm{SE}(\hat{p}) = \sqrt{\frac{\hat{p}(1-\hat{p})}{n}} = \sqrt{\frac{0.02 \times 0.98}{1{,}000}} \approx 0.44 \text{ percentage points}
$$

so even $n = 1{,}000$ graded trajectories locate a $2\%$ rate within roughly $\pm 0.9$ points at $95\%$ confidence; grading $30{,}000$ mostly buys grader-bias exposure, not precision. The flip point is therefore grader quality, not volume: if agreement with humans falls below $\kappa = 0.65$, extra model grades add false confidence and spend should move to human review of a smaller sample. Efficiency has a similar threshold. If the wandering $22\%$ average $2.5\times$ an $8$-step reference, excess steps per successful task are $0.22 \times 12 \approx 2.6$; halving wandering to $11\%$ saves about $1.3$ steps per task, worth pursuing only while the saved tool and token cost exceeds the verification steps the efficiency score might discourage — hence judging against the safe reference, never the shortest path.

### Failure drill: the quiet refund-reason drift

Pre-mortem: a prompt update lifts outcome success from $91\%$ to $92\%$, leadership celebrates, but the agent has begun issuing refunds under a permissive reason code that bypasses a documentation check. Detection: the deterministic checker flags reason-code distribution shift (any code's share moving more than $3$ percentage points week on week), near-miss rate in the graded sample crossing $2\%$ on a rolling $1{,}000$ trajectories, and $\kappa$ on the safety dimension dropping below $0.65$ at monthly calibration. Any two firing together freeze promotion automatically. Containment within one hour: pin the previous prompt and model version for refund tasks, route refunds above the documentation threshold to human approval, and quarantine trajectories since the suspect deploy for review. Rollback is a config revert, rehearsed quarterly, with a target of restoring the prior near-miss rate within one release cycle; affected refunds are sampled for remediation before customers complain. The drill passes only if the freeze happens without a meeting — the gate, not a hero, stops the release.

### 30-60-90 day operating plan

Days 1–30 (AI PM with Trust and Safety lead): ship trajectory logging and deterministic checkers on every run; publish the first near-miss baseline beside the $91\%$ outcome figure. Gate: $100\%$ of trajectories logged with tool calls and state, checker coverage on permissions, amounts and step count. Days 31–60 (ML engineering lead with human-labelling lead): launch model grading on a $10\%$ sample, calibrate against human labels, and cluster the top bad-trajectory patterns into guardrail tickets. Gate: $\kappa \geq 0.65$ per dimension or that dimension stays human-graded; median steps within $1.4\times$ reference. Days 61–90 (AI PM with Support Operations): enforce the joint release gate in the deployment pipeline, add inline blocking for the highest-conversion near-miss pattern, and report trajectory health weekly to leadership. Gate: near-miss rate under $2\%$ for four consecutive weeks with outcome success held at or above $90\%$; any release failing either leg is blocked and the trade-off minuted.

### Sources

- OpenAI, getting started with OpenAI Evals: https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Dimensions | Safety, efficiency, intermediate correctness and recovery defined with rubrics |
| Grading stack | Deterministic checks on all, model grading sampled, humans on the tail |
| Gates | Outcome and trajectory thresholds jointly required for release |
| Improvement loop | Bad-trajectory clusters become guardrails and training data |

## 60–90 second closing

Outcome success tells you the agent arrived; trajectory evaluation tells you what it nearly did on the way. I would grade safety, efficiency, intermediate correctness and recovery — deterministically where possible, by calibrated model graders on samples, by humans on the flagged tail — and gate releases on near-miss rates as well as success. On hypothetical audit numbers, fourteen percent of 'successful' runs contained a policy near-miss; that is tomorrow's incident visible today. Mine those trajectories into guardrails and training data, and the agent gets safer, cheaper and faster at once.
