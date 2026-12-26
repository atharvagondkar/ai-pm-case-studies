---
title: Great AI, nobody uses it
group: AI PM Cases
order: 13
---
# Great AI, nobody uses it

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your AI feature demos beautifully, eval scores are strong, yet weekly usage is 4% of target users and falling. Objective: diagnose adoption failure and decide fix, reposition, or kill. Constraints: team morale and sunk cost, leadership visibility, no budget for a big relaunch campaign.

## Clarifying questions
- Funnel: awareness → tried once → repeat use; where is the cliff?
- Who was it built for, and did they ask for it or was it pushed?
- What workflow moment should trigger use, and what do users do instead today?
- Quality in production vs demo: latency, failure modes, trust incidents?
- What would kill criteria have been at launch?

## Structure
1. Funnel diagnosis with cohort data, not opinions.
2. Talk to non-users, one-time users, and retained users separately.
3. Classify cause: discovery, activation, value, trust, or workflow fit.
4. Smallest intervention per cause; pre-agreed kill/continue gate.

## Model solution
Hypothetical funnel of 100,000 target users: 38% aware, 19% tried once, 6% used in week 2, 4% weekly by week 6. Retained 4% love it (NPS 62) and use it 9×/week. So the product works for a niche; the failure is breadth. Interviews (hypothetical pattern): non-users "didn't know it existed in our plan"; one-timers "tried it on a hard case, it failed, never returned"; retained users share a specific job — drafting first responses to routine tickets.

Diagnosis by segment: value is concentrated in one job and one persona; marketing sold a general assistant, so users tested it on hard, unsuitable cases, failed publicly, and generalised distrust. Discovery inside the workflow is weak: feature lives in a separate tab, while the job happens in the ticket screen.

Interventions, sequenced:
- **Reposition to the proven job:** "first-draft responses for routine tickets", in the ticket screen, one click, with the 5 routine categories it handles at ≥90% acceptance pre-selected; hard categories show "not recommended" honestly.
- **Fix first-use experience:** guided first success on an easy case; never let the first trial be the hardest ticket in the queue.
- **Distribution in workflow:** keyboard shortcut, default-on draft for eligible categories (review before send), manager dashboard showing team time saved.
- **Trust repair:** show sources, confidence, and easy correction; publish category-level quality honestly.

Hypothetical target: eligible-category adoption from 4% of all users to 35% of support agents handling routine tickets within 6 weeks; weekly retained users triple; acceptance ≥80% in positioned categories. Cost: mostly repositioning and placement — 3 engineer-weeks, no new model work.

Kill/continue gate agreed now: if positioned adoption stays under 15% of eligible agents after 6 weeks despite placement and onboarding, the job value is weaker than interviews suggest; cut to maintenance and redeploy team. Sunk cost is not a strategy.

## Diagram

```text
[100k target users] --> [Aware] --> [Tried once] --> [Week-2 use]
                                                            |
                                                     [Weekly retained]
                              |
              [Diagnose drop: discovery / activation / value /
               trust / workflow fit]  (interview each cohort)
                              |
              [Reposition to proven job, in-flow placement]
                              |
                    [Kill / continue gate at 6 weeks]
```

## Two alternates, and when each wins
- **Big relaunch campaign, same positioning.** Wins if funnel shows pure awareness failure with strong trial→retention; loses here because trial already happened and disappointed.
- **Add more AI capabilities to broaden appeal.** Wins if retained users churn for missing features; loses when core job adoption is unproven — breadth before depth repeats the original error.

## Metrics and guardrails
Funnel by persona/job category, week-2/4 retention of triallists, acceptance in positioned categories, time-to-first-success, repeat-use frequency. Guardrails: quality complaints in newly exposed categories, opt-out rate of default-on drafts.

## Scaling and deployment — AWS / GCP / Azure
Adoption work is product-surface, not infrastructure; keep model serving as is (Bedrock/Vertex/Azure OpenAI). Instrument events per category/persona in your analytics warehouse; ensure feature flags allow per-team rollout and quick rollback of default-on behaviour.

## Traps
- Demo quality mistaken for production value.
- Interviewing only fans; non-users hold the diagnosis.
- General-assistant positioning inviting hardest-case trials.
- Feature in a separate destination from the job.
- No kill criteria because the team built it with love.

## Follow-ups, with answers
**Leadership wants more marketing.** Show funnel: awareness is not the cliff, trial→repeat is; marketing more trials into a disappointing first use burns trust faster.
**Retained niche is small but valuable.** Price/position for the niche (team plan for support orgs) — a profitable wedge beats a failed platform.
**Users say they don't trust AI generally.** Trust is category-specific: prove it on routine cases with sources and corrections; do not argue philosophy.
**Competitor usage is high.** Study their placement and job focus, not their model; adoption is usually workflow position.

## Rollout and decision timeline
Weeks 1–2: funnel and cohort analysis plus fifteen interviews split across non-users, one-timers, and retained users; no roadmap commitments until the cliff is located. Weeks 3–5: repositioning sprint — in-ticket placement, eligible-category defaults, guided first success, honest category quality labels — shipped to half of support teams as a controlled rollout. Week 6: read adoption among eligible agents, acceptance in positioned categories, and opt-out rates against pre-agreed gates. If gates pass, expand and let manager dashboards spread the practice; if they fail, maintenance mode and team redeployment are executed without a second relaunch debate. Sensitivity: if interviews show retained users value a different job than data suggests, trust behaviour over testimony and test both positionings in small cells. Sunk-cost language is banned from the decision meeting; the question is future value per future engineer-week.

## Rubric (/100)
Funnel/cohort diagnosis 30 · user-segment evidence 20 · repositioning and placement 25 · measurable target and kill gate 15 · sunk-cost handling 10.

## 60–90 second closing
"Great AI, no usage, usually means wrong job or wrong place, not wrong model. Hypothetically, 19% tried it, 4% stayed — and the stayers share one job: first drafts for routine tickets, while general-assistant marketing invited users to test it on their hardest cases and lose trust. I would reposition narrowly to that proven job, embed it in the ticket screen with default-on drafts for categories where acceptance exceeds 90%, engineer a successful first use, and be honest about categories it should not touch. Six weeks to reach 35% of eligible agents, or we cut to maintenance and redeploy the team. Adoption is a positioning and workflow problem until proven otherwise."
