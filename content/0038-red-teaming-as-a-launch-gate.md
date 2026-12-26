---
title: Red-teaming as a launch gate
group: AI PM Cases
order: 38
---
# Red-teaming as a launch gate

## Prompt, objective and constraints

Your AI assistant launches in six weeks. Security wants red-team sign-off; product wants a date. Past exercises produced a PDF of scary prompts, a scramble, and no clear pass/fail. You own the launch gate. Objective: define red-teaming that produces a defensible go/no-go, covers the harms that matter for this product, and keeps working after launch. Constraints: two internal testers, a limited external budget, and a model that updates monthly. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What can the assistant do — read data, take actions, spend money? Tool access, not chat fluency, sets the harm ceiling. I assume it can read account data and initiate refunds up to a limit.
- Which harms are launch-blocking versus fix-forward? That list must exist before testing starts.
- How will findings be scored — severity, exploitability, blast radius? Unscored findings cannot gate anything.
- Who can override a failed gate, and how is that recorded?

## Structure

1. Build a threat model from capabilities and data, not generic prompt lists. 2. Score findings by severity × reachability. 3. Pre-commit gate thresholds and override process. 4. Convert findings into regression tests that run on every model update.

## Model solution

Start from capabilities. An assistant that reads account data and issues refunds has three catastrophic paths: cross-customer data disclosure, unauthorised money movement, and instruction injection via documents or tickets it reads. Harassment, misinformation and off-brand tone matter but rank below those. The red-team plan allocates effort accordingly: hypothetical 60% on data/action boundaries, 25% on injection and jailbreaks that reach tools, 15% on content harms.

Scoring makes the gate real. Each finding gets severity (1–5 impact), reachability (how many users/attempts, skill needed) and a reproducible test case. Gate rule, pre-committed: zero open severity-5, zero severity-4 reachable by an unauthenticated or ordinary user, and attack success rate under 1% on the maintained adversarial suite for data-exfiltration attempts. Numbers force the conversation from 'we found scary things' to 'these three findings block, these twelve ship with mitigations and owners'.

Budget the work: two internal testers for four weeks plus a hypothetical $60,000 external engagement scoped to the catastrophic paths, because external testers find what internal familiarity blinds. Automated attack generation (mutating seed prompts, multi-turn escalation scripts) runs nightly against staging, expanding coverage beyond human hours; humans chase the novel paths automation cannot imagine.

After launch, every confirmed finding becomes a regression test in CI, the adversarial suite version-controls with the model, and monthly model updates re-run the full gate suite before promotion. A standing bug-bounty or responsible-disclosure channel with safe harbour keeps external eyes engaged. The launch decision meeting reviews the scorecard, not anecdotes, and any override is signed by a named executive with the residual risk stated in writing.

## Sensitivity — what would change the decision

Sensitivity check: if the assistant gains payment or account-modification tools later, the threat model and gate thresholds must be re-derived, not inherited — yesterday's pass says nothing about tomorrow's capability. If external testers find nothing novel two cycles running, shift budget toward automated mutation and insider-threat scenarios rather than declaring victory. The metric to watch is time-to-fix by severity: a gate that finds issues nobody remediates is a reporting exercise, so remediation SLAs belong in the same policy as the thresholds.

## Diagram

```text
[Assistant capabilities + data] --> [Threat model: catastrophic paths]
                                                |
                    [Red-team: data/action boundaries, injection, content]
                                                |
                    [Score findings: severity x reachability]
                                                |
                    +---- gate: zero sev-5, zero reachable sev-4 ----+
                    | pass                                        | fail
                    v                                             v
              [Launch]                              [Fix + regression tests]
                                                |
                    [Adversarial suite runs on every model update]
```

## Two alternates — when each wins

**Continuous red-teaming without a hard gate.** Wins for fast-iterating internal tools where blast radius is small; loses when a launch date needs a defensible decision and accountability. **Third-party certification-style audit.** Wins for regulated buyers who need paper; loses on depth against your specific tool permissions and on speed. Combine: internal gate for the decision, external testers for blindness, audit for customers who require it.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× usage, attack telemetry matters as much as pre-launch testing: log blocked attempts, cluster novel jailbreak patterns, and alert on success-rate drift after each model change. Deployment: run adversarial suites against staging endpoints on Bedrock/Vertex/Azure OpenAI with pinned versions, store test cases and results in S3/GCS/Blob with access controls (they are an attack manual), and wire gate checks into CI/CD — CodePipeline, Cloud Build or Azure DevOps — so promotion without a passing suite is technically impossible, not just discouraged.

## Traps

- Red-teaming the chat surface while ignoring tool permissions, where real damage lives.
- A findings PDF with no severity, owner or gate — theatre that delays without protecting.
- Testing once at launch, then monthly model updates silently reopening fixed holes.
- Letting the launch owner override failures verbally; unsigned risk acceptance is unowned risk.

## Follow-ups with model answers

**Red team finds a severity-4 two days before launch. Slip?** By the pre-committed rule, yes — or ship with the vulnerable capability disabled. Deciding under deadline pressure is exactly what the gate exists to prevent.

**How do you avoid testers just replaying known jailbreaks?** Reward novel paths: scope by capability, rotate external testers, and measure coverage of the threat model rather than prompt count.

**Model provider updates the base model silently. Covered?** Pin versions where possible; where not, nightly adversarial runs against production-mirroring traffic catch drift, with rollback to the previous pinned deployment.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Threat model | Effort allocated by capability and data, not generic lists |
| Gate design | Severity × reachability scoring with pre-committed thresholds |
| Coverage | Internal, external and automated attack generation combined |
| Durability | Findings become CI regression tests; overrides signed |

## 60–90 second closing

Red-teaming earns its place when it can stop a launch. I would scope it from what the assistant can reach — customer data and refunds — score findings by severity and reachability, and pre-commit thresholds: no open severity-5, no reachable severity-4, exfiltration success under one percent. External testers attack our blind spots, automation runs nightly, and every finding becomes a regression test for monthly model updates. If we override, a named executive signs the residual risk. That turns a scary PDF into a decision the company can defend.
