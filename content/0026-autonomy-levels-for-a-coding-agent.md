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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: review tax and the 50-PR illusion

The headline saving is gross, not net: $30\%$ routine work, half delegated, $70\%$ accepted gives $0.30 \times 0.50 \times 0.70 = 10.5\%$ of capacity before review. Put a 40-hour week under it: routine work is $12$ hours, say six 2-hour tasks, of which the agent attempts three. Accepted tasks save $3 \times 0.70 \times 2 = 4.2$ hours, but reviewing all three PRs at 30 minutes each costs $1.5$ hours, leaving $2.7$ hours, or $6.8\%$ of the week. Net saving per attempted task is

$$
S = a\,T - R
$$

for acceptance $a$, task size $T$ and review time $R$. Break-even acceptance is $a^{*}=R/T$: with $T=2$ hours and $R=0.5$ hours, $a^{*}=25\%$, comfortably below $70\%$; but if PRs bloat review to $1$ hour, $a^{*}=50\%$, and for small 45-minute tasks with 30-minute reviews, $a^{*}=0.5/0.75 \approx 67\%$ — the current $70\%$ acceptance barely clears it, so delegating tiny tasks with fat PRs destroys value. Acceptance sensitivity at $R=0.5$, $T=2$: $a=50\%$ nets $3 \times (1.0-0.5)=1.5$ hours weekly ($3.8\%$); $a=85\%$ nets $3 \times (1.7-0.5)=3.6$ hours ($9\%$). The graduation rule is statistically weaker than it sounds: 50 clean PRs with zero escapes still permit a true escape rate near $3/50=6\%$ by the rule of three, and if the true rate were $4\%$, the chance of seeing zero in 50 is $0.96^{50} \approx 13\%$ — not rare. Proving an escape rate at or below a $2\%$ human baseline needs roughly $3/0.02=150$ clean PRs. Recommendation flips accordingly: 50 PRs may graduate docs and dependency patches, but anything whose escape costs real money needs about 150, or stays at L2.

### Failure drill: instructions hiding in an issue

Pre-mortem: a GitHub issue contains text crafted to make the agent add a plausible-looking dependency that exfiltrates environment variables in CI, and the category has just graduated to L3 auto-merge. Detection thresholds: any new dependency outside the allowlist (hard stop, not a warning); secret-scanner or egress-policy hits in sandbox logs above zero; diff touching auth, crypto or payments paths in an L3 category; test coverage of touched files falling in the PR; sampled-audit disagreement rate above $5\%$ of auto-merged PRs. Containment: revoke the agent bot's tokens for the repo, demote the category to L2 immediately, revert every auto-merge since the suspect PR, rotate any secret the CI job could have read, and pin the dependency tree to the last audited lockfile. Security Engineering owns the incident review; the category cannot re-graduate until the injection path is reproduced in a test, blocked, and the clean-PR counter restarts from zero. A sandbox escape or confirmed secret leakage anywhere freezes all L3 categories, not just the affected one, until the blast radius is known.

### 30-60-90 day operating plan

**Days 1-30 (Developer Experience PM and Platform Engineering lead; Security approves permissions):** L1/L2 in pilot repos with strong tests, sandboxing, action logs and the PR template enforced. Gate: median review time per agent PR at or below 30 minutes, zero sandbox escapes, acceptance and escape baselines measured against human PRs. **Days 31-60 (Repo Owners own graduation evidence; Platform owns metrics):** expand by test-coverage readiness, agent adds reviewed tests in weak repos, risk-tier rules for auth/payments verified by red-team injection attempts. Gate: acceptance at or above $70\%$ with review tax inside the $a^{*}=R/T$ bound per task class, escape rate no worse than human baseline. **Days 61-90 (Platform and Security jointly):** L3 auto-merge only for categories meeting the evidence bar — about 50 clean PRs for docs/dependency patches, about 150 for costlier classes — with sampled human audit and automatic demotion wired. Gate: audit disagreement under $5\%$, revert rate tracked weekly, developer trust survey not declining; any production incident demotes first and asks questions second.

### Sources
- OWASP Top 10 for Large Language Model Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- MITRE ATLAS: https://atlas.mitre.org/

## Rubric (/100)
Autonomy ladder design 30 · risk/verification gating 25 · sandbox/security/audit 20 · economics incl. review tax 15 · trust graduation/demotion 10.

## 60–90 second closing
"Autonomy is earned per repo and task type, not granted by marketing. Suggest and draft levels assist; task agents work in a sandbox, run tests, and open small, evidence-rich PRs for human merge; only proven low-risk categories like dependency patches graduate to auto-merge after fifty clean PRs with defect rates at human baseline. Auth, payments and migrations never graduate. Hypothetically, handling half of routine work at 70% acceptance returns about 10% of developer capacity, provided review tax stays low. No production credentials, secret scanning, injection defence, full action logs — and any incident demotes the category. Speed with a brake pedal."
