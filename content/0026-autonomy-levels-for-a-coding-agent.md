---
title: Autonomy levels for a coding agent
group: AI PM Cases
order: 26
---
# Autonomy levels for a coding agent

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Design autonomy levels for an AI coding agent that can read repos, write code, run tests, and open pull requests. Objective: maximum developer time saved without production incidents or unreviewable changes. Constraints: codebases vary in test coverage and criticality, security-sensitive code exists, developers distrust black-box changes.

## Clarifying questions
- Task types: bug fixes, features, refactors, migrations, dependency updates?
- Repo criticality and test coverage; CI strength?
- What may agent access: secrets, production data, deployment pipelines?
- Review capacity: who reviews agent PRs and how fast?
- Success metric: merged PRs, cycle time, defect escape rate?

## Structure
1. Autonomy ladder tied to task risk and verification strength.
2. Sandboxing, permissions, and audit.
3. Verification: tests, static analysis, human review proportional to risk.
4. Trust earned per repo/task type from measured outcomes.

## Model solution
Autonomy should be earned per context, not granted globally. Define levels:
- **L0 Suggest:** inline completions/snippets; developer writes.
- **L1 Draft:** agent proposes patch in editor; developer applies/edits; no autonomous execution beyond lint.
- **L2 Task agent, supervised:** given a ticket, agent explores repo, writes code in sandbox, runs tests, opens PR with explanation, test evidence, and risk notes; human reviews and merges.
- **L3 Bounded autonomous:** for proven low-risk categories (dependency patch updates, flaky-test fixes, docs, codemods with full test pass), agent PRs auto-merge after CI + policy checks, with sampled human audit.
- **L4 Autonomous delivery:** agent deploys — not offered for production services; maybe for internal tools with instant rollback. Naming the level we refuse is part of design.

Gating factors per task: blast radius (files touched, critical paths), reversibility (feature flag, migration), verification strength (test coverage of touched code), security sensitivity (auth, crypto, payments code always L2 max with senior review).

Hypothetical economics: developer spends 30% of week on routine tasks (small bugs, updates, boilerplate). L2 handling half of those with 70% PR acceptance saves ~10% developer capacity; review time is the tax — agent PRs must be small, well-explained, test-evidenced or review cost eats gains. Measure review minutes per merged agent PR vs human PR.

Safety architecture: sandbox execution, no production credentials, secret scanning on diffs, dependency provenance checks, network egress restrictions, full action log (files read, commands run), PR template with intent, changes, tests, risks, rollback. Prompt-injection defence: repo content (issues, comments, READMEs) treated as untrusted data; agent instructions come only from developer/system.

Trust ladder: repo starts L1/L2; categories graduate to L3 after hypothetical 50 merged PRs with defect escape rate ≤ human baseline and review acceptance ≥80%; any production incident demotes category pending review. Developers can always lower autonomy; raising requires metrics, not enthusiasm.

## Diagram

```text
[Task] --> [Risk tier: repo + task type + verification strength]
                        |
     L0 suggest --> L1 draft --> L2 sandbox agent --> L3 auto-merge
                        |              |                  |
                        |        [Tests + static      [Only proven
                        |         analysis + PR]       low-risk classes]
                        v              v
              [Human review proportional to risk]
                        |
              [Trust earned per repo from measured outcomes]
```

## Two alternates, and when each wins
- **Fully autonomous agent, minimal review.** Wins for throwaway prototypes/internal tools; loses on production trust after first bad merge.
- **Autocomplete only.** Wins for control and simplicity; loses task-level time savings competitors will claim.

## Metrics and guardrails
PR acceptance rate, review minutes, defect escape rate agent vs human, cycle time ticket→merge, revert rate, security findings in agent PRs. Guardrails: sandbox escapes (zero), secret leakage, auto-merge only in graduated categories.

## Scaling and deployment — AWS / GCP / Azure
Sandbox compute per task (Firecracker/containers) on AWS/GCP/Azure; model via Bedrock/Vertex/Azure OpenAI or vendor; code data residency and no-training terms are enterprise gating items. CI integration and identity (agent as distinct bot identity with scoped permissions) matter more than cloud.

## Traps
- Autonomy as marketing level instead of risk policy.
- Huge PRs nobody can review properly.
- Agent with production credentials or unscoped repo access.
- Measuring lines generated instead of merged, defect-free change.
- Ignoring prompt injection via repo content.

## Follow-ups, with answers
**Developers rubber-stamp agent PRs.** Smaller PRs, risk highlighting, sampled deep audits, acceptance metrics per reviewer; review quality is a system property.
**Tests are weak in legacy repo.** Cap autonomy at L1/L2 there; agent can first add tests (reviewed) to earn higher levels.
**Agent introduces vulnerable dependency.** Provenance/allowlist checks, security scanning gate, demote category, incident review.
**Leadership wants L4 for speed.** Show defect-escape economics; offer L3 expansion for proven categories as the fast safe path.

## Rollout and decision timeline
Phase 1: L1/L2 in pilot repos with strong tests, sandbox and audit logging from day one, PR template enforced, review-time measurement baseline. Phase 2: expand repos by test-coverage readiness; agent adds tests in weaker repos under review to earn future autonomy. Phase 3: L3 auto-merge for graduated categories only, sampled human audit, automatic demotion on incidents. Developer feedback loop weekly; categories developers distrust stay supervised regardless of metrics. Sensitivity: if review minutes per agent PR exceed human PRs, scope tasks smaller and explanations better before expanding autonomy; if defect escape beats baseline in a category, graduation accelerates there. Security review gates each phase: permissions, secret handling, injection defence, dependency provenance. Autonomy roadmap is published internally so teams know what evidence earns each level.

Developer experience details decide adoption: agent PRs should state intent, list files changed with reasons, show test commands and results, flag risky areas, and keep diffs reviewable in under fifteen minutes. If reviewers must reconstruct the agent's reasoning, review tax exceeds writing the code themselves and autonomy stalls at pilot stage. Treat PR quality as a product surface with its own metrics — reviewer comments per PR, time to first review, and acceptance without changes.

## Rubric (/100)
Autonomy ladder design 30 · risk/verification gating 25 · sandbox/security/audit 20 · economics incl. review tax 15 · trust graduation/demotion 10.

## 60–90 second closing
"Autonomy is earned per repo and task type, not granted by marketing. Suggest and draft levels assist; task agents work in a sandbox, run tests, and open small, evidence-rich PRs for human merge; only proven low-risk categories like dependency patches graduate to auto-merge after fifty clean PRs with defect rates at human baseline. Auth, payments and migrations never graduate. Hypothetically, handling half of routine work at 70% acceptance returns about 10% of developer capacity, provided review tax stays low. No production credentials, secret scanning, injection defence, full action logs — and any incident demotes the category. Speed with a brake pedal."
