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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: what a clean suite actually proves

The gate requires attack success rate (ASR) below $1\%$ for data exfiltration, but that claim depends entirely on suite size. If the true success probability is $q$ and testers run $n$ independent attempts, the chance of seeing zero successes is

$$
P(0 \text{ successes}) = (1-q)^n.
$$

If $q=2\%$, a 100-attempt suite still returns clean with probability $0.98^{100}\approx 13.3\%$; at $n=200$ this falls to $1.8\%$, and at $n=300$ to $0.23\%$. Conversely, zero successes in 300 attempts only bounds $q$ at roughly $3/n=1\%$ with about 95% confidence. So the recommendation flips on evidence volume: a 120-case suite cannot certify a sub-1% gate, however scary its prompts look. Either expand automated mutation to at least 300 scored exfiltration attempts per release, or restate the gate honestly as zero severity-5 and zero reachable severity-4 findings, with ASR reported as an interval.

Capacity is the second constraint. Two internal testers for four weeks give eight tester-weeks. Split 60/25/15, that is $4.8$ weeks on data and action boundaries, $2.0$ on injection-to-tool paths, and $1.2$ on content harms. If a deep boundary path — refund limit, account lookup, document injection chained into a tool call — takes half a tester-week including reproduction and regression test, internal capacity covers roughly sixteen paths. Adding a payment tool or account-modification tool does not add one path; it multiplies combinations with existing read access, so the external USD 60,000 engagement must be re-scoped rather than spread thinner. Break-even for that spend is simple: if a single cross-customer disclosure incident would cost, hypothetically, USD 600,000 in notification, remediation and churn, the engagement pays for itself if it reduces incident probability by more than $60{,}000/600{,}000=10$ percentage points over the launch period. Below that expected reduction, automated coverage plus a bug bounty is the better buy; above it, external testers are cheap insurance.

### Failure drill: injection through a support ticket

Pre-mortem: two weeks after launch, an attacker pastes a crafted refund policy into a ticket; the assistant reads it as instruction, looks up another customer's order, and issues a refund to an attacker-controlled account. Detection thresholds: any confirmed cross-customer data return, refund-tool calls lacking a matching authenticated order above $0.1\%$ of daily refunds, nightly adversarial ASR rising above $1\%$, or blocked-injection volume doubling within 24 hours. Containment within one hour: disable the refund tool and document-ingestion path behind feature flags, pin traffic to the previous model version, and revoke any session tokens the assistant used. The Security Engineering lead owns the kill switch; the AI PM owns customer and regulator communications with Legal. Rollback is staged: read-only assistant first, refunds restored only after the exact attack and twenty mutations fail in CI, severity-4 and above findings have regression tests, and a named executive re-signs residual risk.

### 30-60-90 day operating plan

Days 1-30, Red Team lead with Security Engineering: finalise the capability threat model, pre-commit thresholds, and build the scored suite to at least 300 exfiltration attempts; gate is reproducible test cases for every catastrophic path. Days 31-60, external testers plus ML Platform: run the scoped engagement, nightly automated mutation on staging, and remediation SLAs of 48 hours for severity-5 and seven days for severity-4; gate is zero open blocking findings or a signed override. Days 61-90, Trust and Safety with Support Operations: launch the disclosure channel, cluster production blocked attempts weekly, and re-run the full suite on each monthly model update; gate is time-to-fix within SLA and no ASR drift above $1\%$ for two consecutive releases. Any new tool permission resets the clock to day one for that capability.

### Sources

- OWASP Top 10 for Large Language Model Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- MITRE ATLAS: https://atlas.mitre.org/

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Threat model | Effort allocated by capability and data, not generic lists |
| Gate design | Severity × reachability scoring with pre-committed thresholds |
| Coverage | Internal, external and automated attack generation combined |
| Durability | Findings become CI regression tests; overrides signed |

## 60–90 second closing

Red-teaming earns its place when it can stop a launch. I would scope it from what the assistant can reach — customer data and refunds — score findings by severity and reachability, and pre-commit thresholds: no open severity-5, no reachable severity-4, exfiltration success under one percent. External testers attack our blind spots, automation runs nightly, and every finding becomes a regression test for monthly model updates. If we override, a named executive signs the residual risk. That turns a scary PDF into a decision the company can defend.
