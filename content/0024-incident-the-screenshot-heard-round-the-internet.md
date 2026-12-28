---
title: Incident: the screenshot heard round the internet
group: AI PM Cases
order: 24
---
# Incident: the screenshot heard round the internet

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
A screenshot of your AI product giving an offensive/dangerous/absurd answer is viral. Press is calling, users are testing the product for more failures, leadership wants a response. Objective: contain harm, communicate credibly, fix root cause, and emerge with stronger safeguards. Constraints: facts incomplete in first hours, legal/reputation risk, copycat probing, team is defensive.

## Clarifying questions
- Is the screenshot authentic, current version, reproducible?
- What harm category: safety, discrimination, misinformation, privacy, absurdity?
- How many users could receive similar output; is it still live?
- What do logs show: prompt, model version, filters fired?
- Who speaks publicly; what must Legal approve?

## Structure
1. First hour: verify, contain, assign incident owner.
2. Communication: acknowledge, facts, action, timeline — no minimising.
3. Root cause: data, prompt, filter, model, adversarial input.
4. Fix, regression tests, monitored relaunch, postmortem.

## Model solution
Hour 0–1: incident owner named; reproduce from logs (exact prompt/context/model version); if reproducible and harmful, disable or constrain the feature/surface immediately — a paused feature beats a second screenshot. Preserve logs; do not delete evidence. Internal fact sheet: what happened, scope, current status, unknowns.

Communication within a few hours, before facts are perfect: acknowledge the output, state it is unacceptable by your standards, say what you have done (feature constrained, investigation open), commit to update time. Do not blame the user for adversarial prompting even if true — the public hears excuse-making; do not claim "rare" without data. Hypothetical template structure: what happened, what we did, what happens next, where affected users get help.

Scope quantification: search logs for similar outputs (pattern/classifier over last 30 days). Hypothetical: 0.003% of responses in category, 41 instances, concentrated in one prompt pattern. That number guides fix and honest disclosure; if scope is large, proactive user notification may be required with Legal.

Root cause classes and fixes:
- **Filter gap:** output classifier missed category → add/retrain filter, add eval cases.
- **Prompt/context issue:** system prompt allowed persona drift → tighten, add refusal patterns.
- **Retrieval poisoning:** bad source content → remove source, add provenance checks.
- **Adversarial jailbreak:** novel technique → add to red-team suite, layered defences; accept no single filter is perfect, monitor probing.

Relaunch: fix validated on incident regression set (the screenshot case plus 200 variants), canary with enhanced monitoring, probing detection (rate limits, abuse signals), support briefed, public update closing the loop with concrete changes. Blameless postmortem within a week: timeline, detection gaps (why users found it before monitoring), action items with owners/dates.

Longer term: pre-launch red-teaming, output monitoring classifiers on live traffic with alert thresholds, screenshot-risk review for new surfaces ("what is the worst plausible screenshot?"), incident playbook rehearsed.

## Diagram

```text
[Screenshot / report] --> [Verify + contain + incident owner]  (hour 1)
                                        |
                              [Scope search over logs: how many?]
                                        |
                    [Communicate: facts, action, timeline]
                                        |
                    [Root cause: data / prompt / filter / model]
                                        |
                    [Fix + regression tests] --> [Monitored relaunch]
                                        |
                                   [Postmortem]
```

## Two alternates, and when each wins
- **Silent fix, no statement.** Wins only if screenshot is fake or trivial and traction is minimal; loses badly once press/users are engaged — silence reads as indifference.
- **Full product shutdown.** Wins if harm is severe and unbounded (privacy leak, dangerous advice at scale); loses if scope is narrow and constraint suffices.

## Metrics and guardrails
Time to contain, time to first statement, similar-output rate in logs, probing volume, sentiment/support contacts, regression-set pass rate. Guardrail: feature stays constrained until regression set passes and monitoring alerts are live.

## Scaling and deployment — AWS / GCP / Azure
Output filtering and logging: Bedrock Guardrails, Vertex AI safety filters, Azure AI Content Safety as layers plus custom classifiers; immutable incident logs; feature flags for instant constraint per surface/region. Keep kill-switch tested, not theoretical.

## Traps
- Minimising or joking before facts known.
- Blaming adversarial users publicly.
- Deleting logs or quietly editing history.
- Fixing the exact screenshot prompt only (overfitting to incident).
- Relaunching without monitoring that would catch recurrence.

## Follow-ups, with answers
**Screenshot is partly fabricated/edited.** Verify via logs; if fake, say so with evidence calmly, still review whether similar output is possible.
**Press deadline in 30 minutes.** Holding statement with known facts and update commitment; never speculate on scope.
**Users flood product with jailbreak attempts.** Rate-limit, tighten filters temporarily, monitor; probing data becomes red-team gold.
**Employee wants to post defence personally.** Single spokesperson; internal guidance issued quickly and kindly.

## Rollout and decision timeline
First day: containment, holding statement, log preservation, support briefing, and a single incident channel with decision log. Days 2–3: scope quantification from logs, root-cause hypothesis tested, fix developed with regression variants, Legal and policy review of disclosure. Relaunch only through canary with enhanced output monitoring and probing detection; public update when fix is live, describing concrete changes without overclaiming perfection. Week 2: blameless postmortem, detection-gap actions (why monitoring missed what users found), red-team suite updated, playbook rehearsed with the next on-call rotation. Sensitivity: if scope analysis shows widespread similar output, disclosure and user notification expand accordingly; if the screenshot proves fabricated, evidence is shared calmly and the review still happens. Trust metrics — support contacts, sentiment, churn signals — tracked for a month, not a news cycle.

Prepare the internal side with equal care: employees will see the screenshot before leadership does, and their social posts can become the second story. A short internal note within the first hour — facts known, feature constrained, single spokesperson, where to direct press and user reports — prevents well-meaning improvisation. Support and community teams need approved language for affected users, including how to get help or refunds where relevant, before the public statement drives contact volume their way.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the case numbers

The scope figure quietly implies total volume. Forty-one instances at $0.003\%$ of responses means roughly:

$$
N = \frac{41}{0.00003} \approx 1{,}370{,}000 \text{ responses over 30 days}
$$

That is about 45,600 responses daily, so the harmful pattern occurred a little over once a day on average, concentrated in one prompt pattern rather than spread evenly. Scenarios change the response posture. If probing after virality multiplies attempts twentyfold and the underlying rate per attempt holds, expected similar outputs jump toward twenty-plus daily unless the feature is constrained, which is why containment precedes perfect root-cause knowledge. If the true rate were ten times higher, $0.03\%$, the same traffic yields about 410 instances monthly, crossing from embarrassing pattern into proactive user-notification territory with Legal. If it were ten times lower, roughly four instances monthly, a targeted filter fix plus monitoring could justify keeping the feature live with constraints.

Regression-set maths also bounds what relaunch can claim. Passing the screenshot case plus 200 variants with zero failures still permits an upper failure bound near $3 / 201 \approx 1.5\%$ on that variant family by the rule of three; it proves the specific pattern is handled, not that the category is solved. If the fix cuts the original rate by $90\%$, expected residual instances fall from 41 to about four monthly; at $99\%$ reduction, to roughly 0.4 monthly, where monitoring sensitivity becomes the limiting factor. The decision flips from constrain to full shutdown when scope search shows the pattern is not concentrated, when harm involves privacy or dangerous advice, or when similar-output rate in live monitoring stays above an agreed threshold such as $0.001\%$ after the fix. Conversely, if logs prove fabrication and no similar output exists across the full 1.37M-response window, a calm evidence-based correction replaces feature constraint, while the hardening work still proceeds.

### Failure drill: second screenshot during relaunch

Pre-mortem: the feature returns behind a canary, copycat probing surges, and a variant phrasing slips past the new filter, producing a second viral screenshot within hours. Detection thresholds: output-classifier hits above baseline for fifteen minutes, probing volume triple the pre-incident rate, any confirmed harmful output in canary traffic, or support contacts mentioning the category doubling hour on hour. The Incident Commander re-constrains the surface immediately without waiting for a leadership meeting; the Trust and Safety Lead owns classifier thresholds. Containment includes rate-limiting probing accounts, tightening filters temporarily even at some false-refusal cost, preserving logs immutably, and issuing a holding update that acknowledges recurrence plainly. Rollback means returning to the constrained state, expanding the regression set with the new variant family, and requiring a fresh canary period with enhanced monitoring before relaunch. The postmortem then examines why variant generation missed that phrasing, not merely why the filter did.

### 30-60-90 day operating plan

Days 0-30, Incident Commander with Communications and Legal: contain, quantify scope across thirty days of logs, ship the root-cause fix, and relaunch via canary; gates are regression-set pass, live output monitoring alerting within minutes, and a public update describing concrete changes. Days 31-60, Trust and Safety Lead with Red Team: expand adversarial suites from probing data, add screenshot-risk review to launch checklists, and rehearse the playbook with the next on-call rotation; gate is a game-day containing a simulated viral failure within one hour. Days 61-90, AI PM with Support: track trust metrics, similar-output rate, and false-refusal cost, and close postmortem actions; gates are similar-output rate at or below $0.001\%$, no overdue incident actions, and kill-switch tests passing per surface and region.

### Sources
- [Google SRE Book: service best practices](https://sre.google/sre-book/service-best-practices/)
- [MITRE ATLAS](https://atlas.mitre.org/)

## Rubric (/100)
Containment speed 20 · communication quality 25 · scope quantification 20 · root-cause fix and regression 25 · postmortem/prevention 10.

## 60–90 second closing
"First hour: verify from logs, name an incident owner, and constrain the feature if the output is reproducible — a paused feature beats a second screenshot. Communicate within hours: acknowledge, state our standard, say what we have done and when we will update; no minimising, no blaming the user. Then quantify scope in logs, fix the root-cause class — filter, prompt, retrieval or jailbreak — and validate on the incident case plus two hundred variants before canary relaunch with live output monitoring. Close with a public update and a blameless postmortem. Credibility comes from speed, honesty and demonstrable change, in that order."
