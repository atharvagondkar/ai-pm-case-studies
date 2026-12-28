---
title: The model upgrade that broke your product quietly
group: AI PM Cases
order: 20
---
# The model upgrade that broke your product quietly

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
You upgraded to a newer model version; headline metrics look fine, but weeks later you learn output style shifted, a key workflow's accuracy dropped, and enterprise customers quietly reduced usage. Objective: detect, quantify, and fix silent model regressions, and build upgrade discipline. Constraints: vendor deprecates old version soon, prompts were tuned to old model quirks, no single metric screamed.

## Clarifying questions
- What changed: model version, prompts, parameters, safety filters?
- Which workflows/customers show decline, and since exactly when?
- What eval coverage existed pre-upgrade; what slices were missing?
- Can we still run old version for comparison/A/B?
- Contractual notice period for model deprecation?

## Structure
1. Forensic timeline: correlate usage/quality shifts with change log.
2. Slice analysis by workflow, customer, output type.
3. Side-by-side eval old vs new on production-derived set.
4. Fix: prompt adaptation, routing, or rollback; then upgrade process.

## Model solution
Hypothetical forensics: overall acceptance flat at 71%, masking divergence — summarisation acceptance up 4 points, structured extraction accuracy down from 96% to 89% (new model adds explanatory text breaking JSON parsing, retries mask it as latency), tone-sensitive drafting complaints up among enterprise accounts, whose usage fell 18% over 3 weeks. Aggregate metrics hid slice regressions; revenue-weighted slices matter.

Detection system that should have existed — build it now:
- **Golden eval set:** 1,500 production-derived cases across workflows, including format-sensitive and tone-sensitive slices, run on every model/prompt change; per-slice non-regression gates, not just average.
- **Canary deployment:** new model to 5% traffic, compare acceptance, edit distance, parse-failure rate, latency, cost vs control for 1 week minimum.
- **Production quality monitoring:** sampled human review weekly, automated checks (schema validity, citation presence, length distribution), drift alerts on output characteristics.
- **Customer-signal monitoring:** usage by top accounts, support tags, churn-risk alerts joined to release timeline.

Fix decision: extraction workflow routes back to old model (or constrained decoding/structured outputs on new) while prompts are re-tuned; summarisation stays on new; drafting gets tone examples added and enterprise canary. Hypothetical cost of delay: enterprise usage decline 18% on $400k MRR segment = $72k/month at risk — canary process costing engineer-days is obviously worth it.

Upgrade discipline going forward: pin model versions, never auto-upgrade; vendor deprecation calendar with 90-day internal deadline; prompt/eval assets versioned together; upgrade = product launch with owner, gates, rollback plan. Negotiate deprecation notice and version availability in contracts.

## Diagram

```text
[Usage/quality shift] --> [Forensic timeline vs change log]
                                        |
                              [Slice by workflow / customer]
                                        |
                    [Old vs new model on production eval set]
                                        |
              +-------------------------+-------------------------+
              | workflow regressed      | workflow fine
              v                         v
        [Route back / re-tune]    [Stay on new model]
              |                         |
              +------------+------------+
                           v
        [Pinned versions + canary + rollback plan for upgrades]
```

## Two alternates, and when each wins
- **Full rollback to old model.** Wins if regressions are broad and old version remains available; loses improvements and still faces deprecation.
- **Stay and prompt-fix everything.** Wins if slices are few and fixes validate in eval; loses if new model has fundamental behaviour change for key workflow.

## Metrics and guardrails
Per-slice eval scores, parse/schema failure rate, acceptance/edit distance by workflow, enterprise usage, complaint tags, latency/cost per workflow. Guardrail: canary halt if any critical slice drops >3 points.

## Scaling and deployment — AWS / GCP / Azure
Version pinning and canary routing via model gateway on Bedrock/Vertex/Azure OpenAI; log model version on every request for forensics. Multi-model routing per workflow is normal architecture, not failure — cheapest capable model per task.

## Traps
- Aggregate acceptance hiding slice regressions.
- Auto-upgrading model versions in production.
- Eval set without format/tone-sensitive cases.
- Prompts tuned to undocumented quirks with no regression test.
- Watching new-user metrics while enterprise quietly leaves.

## Follow-ups, with answers
**Vendor forces upgrade in 30 days.** Prioritise critical slices, structured outputs, routing workarounds; communicate proactively with enterprise accounts and offer validation environment.
**Eval passes but customers still unhappy.** Eval missing what customers value (tone, verbosity); add customer-derived cases and qualitative review.
**New model is cheaper and mostly better.** Keep it where it wins, route exceptions; economics per workflow, not ideology.
**How to detect faster next time?** Canary plus drift alerts on output length/format/complaint tags joined to release markers.

## Rollout and decision timeline
Week 1 forensics: release timeline joined to slice metrics, enterprise usage, complaint tags, and parse-failure rates; old versus new scored on the golden set to confirm which workflows regressed. Week 2: routing fixes — extraction constrained or reverted, drafting prompt re-tuned with tone examples, summarisation stays on new model — each validated per slice. Enterprise accounts affected get proactive outreach with what changed and what we fixed, before their renewal conversation discovers it. Weeks 3–6: canary process, drift monitoring, and upgrade playbook institutionalised; vendor deprecation calendar and contract notice terms reviewed. Sensitivity: if golden set cannot reproduce customer complaints, the set is missing the valued dimension and customer-derived cases become the priority. Every future model change gets an owner, gates, and rollback plan, however minor the vendor calls it.

Also examine parameter and filter changes shipped alongside the model: temperature, max tokens, safety thresholds, and system-prompt edits are frequently bundled into an "upgrade" and later misattributed to the model itself. The forensic timeline should list every change in the window, and the golden-set comparison should toggle them independently where possible. Otherwise the team may roll back a better model to fix a prompt error, or keep a worse model because a parameter change masked its regression.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the case numbers

Aggregate acceptance stuck at $71\%$ while extraction fell from $96\%$ to $89\%$ is arithmetically easy to hide: a seven-point loss on a slice that is, say, one fifth of traffic subtracts only $0.2 \times 7 = 1.4$ points overall, which summarisation gaining four points on another slice can fully offset. The revenue exposure is equally concrete. An $18\%$ usage decline across three weeks on a USD 400k monthly recurring revenue segment puts $0.18 \times 400{,}000 = \text{USD } 72{,}000$ per month at risk; if that decline merely persists for a quarter, exposure reaches roughly USD 216k, dwarfing engineer-days spent canarying.

Eval size determines whether the gate could have caught this. If extraction contributes 300 of the 1,500 golden cases, the standard error near $p = 0.93$ is approximately:

$$
SE = \sqrt{\frac{p(1-p)}{n}} = \sqrt{\frac{0.93 \times 0.07}{300}} \approx 0.015
$$

So a seven-point drop is over four standard errors, unmistakable, while the three-point halt threshold is about two standard errors, a sensible tripwire rather than noise. Shrink that slice to 75 cases and $SE$ doubles to roughly $0.03$, making a real three-point regression statistically murky; slice minimums therefore matter more than total set size. Scenarios: if enterprise usage decline is only $6\%$ rather than $18\%$, monthly exposure falls to USD 24k and a prompt-fix path without routing back becomes defensible; if decline reaches $30\%$, exposure hits USD 120k monthly and immediate rollback plus executive outreach outrank saving the summarisation gain. If extraction accuracy recovers to $94\%$ with structured outputs, residual failures are 60 per 1,000 calls versus 40 originally, a $50\%$ relative increase in parse retries that may still breach latency budgets for format-sensitive customers. The recommendation flips from selective routing to full rollback when two or more critical slices breach the three-point gate, or when vendor deprecation leaves under 30 days to validate fixes.

### Failure drill: the polite regression returns

Pre-mortem: a minor vendor patch reintroduces explanatory prose around JSON, parse failures climb, retries inflate latency, and enterprise drafting tone drifts again, yet headline acceptance barely moves. Detection thresholds: any critical slice down more than three points on the golden set, schema-validity below $98\%$ for extraction over a rolling hour, output-length median shifting $15\%$ week on week, or top-account usage down $5\%$ within seven days of a release marker. The Model Platform Lead freezes promotion automatically; the Workflow PM decides routing. Containment is pinning extraction to the previous version or constrained decoding within one hour, halting canary expansion, and flagging affected enterprise tenants proactively. Rollback means restoring the prior model, prompt, and parameters as one versioned bundle, then replaying the golden set plus the last 500 production failures before any re-promotion. Communication goes out before customers rediscover the issue themselves. A named enterprise liaison tracks the ten largest affected accounts individually until their usage recovers to the pre-upgrade baseline for two consecutive weeks, because aggregate recovery can again conceal one strategic account still quietly disengaging.

### 30-60-90 day operating plan

Days 0-30, AI Platform PM with ML Engineering: complete forensics, route regressed workflows, and ship per-slice dashboards; gate is extraction back within one point of $96\%$ or explicitly waived by affected customers. Days 31-60, Eval Lead with Support: expand golden cases for tone and format, automate canary comparison at $5\%$ traffic, and join complaint tags to release markers; gate is detection of an injected three-point regression in a game-day. Days 61-90, Vendor Manager with Legal: secure deprecation notice terms, publish the upgrade calendar with a 90-day internal deadline, and rehearse rollback; gate is a timed rollback under two hours and zero auto-upgraded production endpoints.

### Sources
- [Getting started with OpenAI evals](https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals)
- [Amazon Bedrock user guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)

## Rubric (/100)
Forensic slice analysis 25 · eval/canary/monitoring system 30 · fix routing decision 20 · upgrade discipline and contracts 15 · customer communication 10.

## 60–90 second closing
"Silent regressions hide in aggregates: hypothetically acceptance stayed at 71% while extraction accuracy fell seven points and enterprise usage dropped 18%. The fix is slice-level discipline — a 1,500-case production-derived golden set with per-workflow non-regression gates, canary deployment to 5% before full rollout, drift monitoring on format and tone, and enterprise usage joined to the release timeline. For this incident, route extraction back or constrain its output, keep the new model where it wins, and re-tune drafting with enterprise validation. Pin versions, treat every upgrade as a launch, and negotiate deprecation notice — models are dependencies, and dependencies get change management."
