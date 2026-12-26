---
title: A copilot sales reps actually open
group: AI PM Cases
order: 16
---
# A copilot sales reps actually open

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Design an AI copilot for B2B sales reps that they voluntarily open daily. Previous CRM AI features died from extra clicks and generic summaries. Objective: daily active usage by 60% of reps within a quarter, tied to pipeline outcomes. Constraints: reps live in email/calendar/CRM, managers want visibility reps fear as surveillance, data quality in CRM is poor.

## Clarifying questions
- Rep segment: SDRs, account executives, or both; deal cycle length?
- Where does the rep's day start, and what is the first painful task?
- What data can we access: email, calls, CRM, product usage signals?
- What do managers get to see, and what is explicitly private to reps?
- Success: usage, meetings booked, pipeline, forecast accuracy?

## Structure
1. Find the daily job with immediate personal payoff.
2. Design zero-extra-work capture and in-flow delivery.
3. Trust contract: rep-private vs manager-visible data.
4. Adoption loop and outcome measurement.

## Model solution
Reps adopt what helps them hit quota today, not what helps forecasting tomorrow. The daily painful jobs: preparing for calls (who, what happened, what to ask), following up after calls (notes, CRM updates, next-step email), and deciding who to contact today. A copilot that does those three inside existing flow earns the open.

Design:
- **Morning brief (2 minutes):** today's meetings with account context, last interaction, open commitments, one suggested opening question each; top 5 accounts to contact with reason (usage spike, champion changed jobs, renewal in 45 days). Delivered where reps start — email/Slack/CRM home — not a new tab.
- **Post-call autopilot:** call recording → summary, CRM fields filled, follow-up email drafted in rep's voice; rep reviews and clicks send. Target: 12 minutes of admin per call → 2 minutes review.
- **In-call assist (optional, rep-controlled):** objection handling cards and competitor mentions; off by default for senior reps who hate it.
- **Trust contract, published:** managers see team aggregates and CRM completeness; they do not see rep-private notes, draft edits, or copilot queries. Surveillance fear kills adoption faster than bad AI.

Hypothetical economics: rep does 6 calls/day; saving 10 min/call = 1 hour/day. If half converts to selling time and a rep carries $1.2M quota, even 2% attainment lift = $24k/rep/year vs licence $600/year. Adoption target: 60% daily active by week 12; leading indicator is post-call review completion within 1 hour (habit formation), lagging is pipeline created per rep vs control group.

Rollout: pilot with 30 volunteer reps across 3 teams (including one sceptical top performer — convert them and the org follows), weekly feedback, kill features reps ignore. Manager enablement: coach on brief usage in pipeline reviews, never punish copilot data. CRM data quality improves as by-product of autopilot, not as rep homework.

Quality: summaries must cite call timestamps; commitments extracted with owner/date; drafts never auto-send. Accuracy target: CRM field accuracy ≥95% sampled; wrong next-step dates are the trust killer, so dates require explicit confirmation in review.

## Diagram

```text
[Sales call] --> [Zero-extra-work capture: recording + CRM context]
                              |
                              v
              [Copilot: summary, next steps, follow-up draft]
                              |
                    [Rep reviews within 1 hour]
                              |
              +---------------+---------------+
              | rep-private data              | manager-visible (agreed)
              v                               v
        [Trust contract enforced]     [Pipeline / coaching view]
                              |
                    [Daily-active + attainment vs control]
```

## Two alternates, and when each wins
- **Manager-first forecasting copilot.** Wins if leadership is buyer and reps are mandated users; loses voluntary adoption and data honesty.
- **Standalone AI sales platform.** Wins for greenfield teams; loses for reps embedded in existing CRM/email — another login, another death.

## Metrics and guardrails
Daily/weekly active reps, brief open rate, post-call review completion, admin minutes saved, pipeline/meetings vs control, CRM completeness. Guardrails: draft factual errors, manager-access violations of trust contract, rep opt-out rate.

## Scaling and deployment — AWS / GCP / Azure
Integrations dominate: CRM, email, calendar, call recording, enrichment. LLM on Bedrock/Vertex/Azure OpenAI; choose by enterprise customers' cloud and data-residency needs. Per-rep voice/style data and call recordings need strict access control and retention policies.

## Traps
- Building for managers and calling it a rep copilot.
- Generic summaries with no next action.
- Extra clicks to feed the AI; capture must be automatic.
- Surveillance ambiguity — reps assume the worst.
- Measuring licences deployed instead of daily opens.

## Follow-ups, with answers
**Top reps refuse.** They need least help; win the middle 60% whose attainment moves the number, and let peer results recruit holdouts.
**CRM data is garbage.** Copilot reads email/calls as source of truth and writes back; garbage-in is the problem it fixes, not a blocker.
**Managers demand individual dashboards.** Offer aggregates plus coaching views reps can see too; breaking trust contract for one dashboard costs adoption everywhere.
**Drafts sound generic.** Voice profile from sent mail, account-specific context, edit-learning; measure edit distance by rep.

## Rollout and decision timeline
Weeks 1–4: pilot with 30 volunteer reps, morning brief and post-call autopilot only; weekly sessions where reps watch their own edit patterns and tell us which brief items they ignored. Weeks 5–8: expand to three full teams, add in-call assist as opt-in, publish the trust contract with sales leadership signatures, and instrument pipeline comparison against matched control teams. Week 12 gate: 60% daily active among pilot population, post-call review completion above 70% within an hour, CRM completeness up, zero trust-contract violations. Sensitivity: if brief open rate is high but pipeline does not move, we built a pleasant newspaper, not a copilot — shift investment to post-call and next-action quality. Manager coaching materials ship with expansion; a copilot managers misuse in reviews will be abandoned by reps within a month.

## Rubric (/100)
Daily-job selection 25 · in-flow, zero-extra-work design 25 · trust contract 20 · adoption rollout 15 · outcome metrics 15.

## 60–90 second closing
"Reps open what helps them hit quota today. I would build three things in their existing flow: a two-minute morning brief with meeting prep and who to contact, post-call autopilot that fills the CRM and drafts the follow-up for one-click review, and optional in-call assist. Hypothetically that returns an hour a day of admin; even a 2% attainment lift dwarfs licence cost. The trust contract is explicit — managers get aggregates, never rep-private notes or queries — because surveillance fear kills adoption. Pilot with volunteers including a sceptical top performer, target 60% daily active in a quarter, and judge on pipeline versus control, not licences deployed."
