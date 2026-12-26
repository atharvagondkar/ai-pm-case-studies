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

## Rubric (/100)
Containment speed 20 · communication quality 25 · scope quantification 20 · root-cause fix and regression 25 · postmortem/prevention 10.

## 60–90 second closing
"First hour: verify from logs, name an incident owner, and constrain the feature if the output is reproducible — a paused feature beats a second screenshot. Communicate within hours: acknowledge, state our standard, say what we have done and when we will update; no minimising, no blaming the user. Then quantify scope in logs, fix the root-cause class — filter, prompt, retrieval or jailbreak — and validate on the incident case plus two hundred variants before canary relaunch with live output monitoring. Close with a public update and a blameless postmortem. Credibility comes from speed, honesty and demonstrable change, in that order."
