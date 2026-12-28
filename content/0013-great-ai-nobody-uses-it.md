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

## Deep dive — sensitivity, failure drills and operating plan

### What the funnel arithmetic says under different denominators

The hypothetical funnel converts at $19{,}000/38{,}000 = 50\%$ from awareness to trial, but only $4{,}000/19{,}000 \approx 21.1\%$ from trial to weekly use, and $4{,}000/6{,}000 \approx 66.7\%$ from week-2 to week-6 retention. That shape matters: people who survive the second week mostly stay, so the leak is the first disappointed trial, not long-term churn. The retained cohort generates $4{,}000 \times 9 = 36{,}000$ uses per week; if each accepted draft saves four minutes of writing, that is $36{,}000 \times 4/60 = 2{,}400$ hours weekly already, which is why killing outright would destroy real value.

The fragile number is the eligible-agent denominator, which the case never states. Let $E$ be agents handling routine tickets. The 35% target and 15% kill gate imply:

$$
\text{target users} = 0.35E, \qquad \text{kill threshold} = 0.15E, \qquad E^{*} = \frac{12{,}000}{0.35} \approx 34{,}286
$$

If $E = 20{,}000$, the target is only 7,000 weekly users — barely above today's 4,000 — and the kill threshold of 3,000 sits *below* current usage, making the gate meaningless. If $E = 40{,}000$, target and gate become 14,000 and 6,000, a genuine test. If $E = 60{,}000$, they become 21,000 and 9,000, and hitting 35% would be a 5.25-fold increase rather than a tripling. So the recommendation flips on measurement, not effort: below roughly $E \approx 34{,}286$ eligible agents, "35% adoption" cannot also deliver "tripled retained users", and the team must either raise the percentage target or admit the wedge is a niche product to price accordingly.

Acceptance sensitivity is more forgiving economically than reputationally. Suppose a manual reply takes eight minutes, reviewing an accepted draft takes two, and rejecting one costs the two-minute review plus the full eight-minute rewrite. Expected time per ticket is $2a + 10(1-a)$ minutes at acceptance rate $a$: at $a = 0.90$ that is 2.8 minutes, at $a = 0.80$ it is 3.6, and at $a = 0.50$ it is 6.0. Pure time break-even arrives only at $a = 0.25$. Yet default-on drafts should still be withdrawn well before that, because each rejection is a visible reminder that the tool guessed wrong in front of a customer queue; the adoption threshold, not the stopwatch, binds first.

### Pre-mortem: default-on drafts escape their categories

Imagine week three: a mislabelled refund dispute is classified as a routine status query, the default draft promises a refund policy that does not apply, and a busy agent sends it with one click. Screenshots circulate internally before Support Operations notices. Detection must therefore be category-level and fast: alert if rolling acceptance over the last 500 drafts in any category falls below 75%, if opt-out of default-on exceeds 10% of exposed agents within 48 hours, or if complaint tags mentioning the assistant double week over week. Containment is to disable default-on for the offending category only — not the whole feature — revert that category to click-to-generate, and pull a same-day sample of sent drafts for human review. Rollback is a feature-flag change owned by the on-call engineer, followed by a manager-facing note naming what was sent, how many customers were affected, and which categories remain default-on and why. The drill succeeds if the blast radius stays one category; it fails if the response is a vague apology that re-teaches agents the tool cannot be trusted anywhere.

### 30-60-90 operating plan

Days 0–30, owned by the Product Manager with the Data Analyst: publish the funnel by persona and ticket category, fix the eligible denominator $E$ from roster data rather than survey guesses, and complete the fifteen cohort interviews. Gate: a written kill/continue threshold expressed in absolute users, signed by Support leadership. Days 31–60, owned by the Engineering Lead and Support Operations Lead: ship in-ticket placement, guided first success, and default-on only for categories clearing 90% acceptance in shadow mode; roll to half of support teams. Gate: time-to-first-success under five minutes for new agents and category acceptance at or above 80%. Days 61–90, owned by the Product Manager and Enablement Lead: expand or execute the maintenance decision, publish manager dashboards showing hours saved per team, and run two office-hours sessions built around agents' own edited drafts. Gate: 35% of eligible agents weekly active, or the pre-agreed redeployment happens without a relaunch debate.

### Sources
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Getting started with OpenAI evals](https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals)

## Rubric (/100)
Funnel/cohort diagnosis 30 · user-segment evidence 20 · repositioning and placement 25 · measurable target and kill gate 15 · sunk-cost handling 10.

## 60–90 second closing
"Great AI, no usage, usually means wrong job or wrong place, not wrong model. Hypothetically, 19% tried it, 4% stayed — and the stayers share one job: first drafts for routine tickets, while general-assistant marketing invited users to test it on their hardest cases and lose trust. I would reposition narrowly to that proven job, embed it in the ticket screen with default-on drafts for categories where acceptance exceeds 90%, engineer a successful first use, and be honest about categories it should not touch. Six weeks to reach 35% of eligible agents, or we cut to maintenance and redeploy the team. Adoption is a positioning and workflow problem until proven otherwise."
