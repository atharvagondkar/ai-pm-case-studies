---
title: Launch metrics for an AI meeting-notes copilot
group: AI PM Cases
order: 5
---
# Launch metrics for an AI meeting-notes copilot

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
You are launching an AI meeting-notes copilot: records, transcribes, summarises, extracts action items. Leadership wants "the launch metrics". Objective: a metric system that proves real value, catches quality and trust failures early, and supports a go/no-go expansion decision after 6 weeks. Constraints: privacy-sensitive (recording consent varies by region), quality is subjective, novelty inflates early usage.

## Clarifying questions
- Who is the buyer vs user — IT, team leads, or individual professionals?
- Which meetings matter most: sales calls, standups, customer interviews, exec reviews?
- What does success replace: manual notes, a rival tool, or nothing?
- Consent and retention rules per region; can non-employees opt out?
- What decision do metrics drive at week 6: expand, price, or kill?

## Structure
1. Value chain: capture → summary quality → action follow-through → habit → revenue.
2. One north star, input metrics, quality metrics, guardrails.
3. Instrumentation and sampling plan for subjective quality.
4. Decision thresholds set before launch, not after.

## Model solution
North star: **weekly meetings with a summary that was used** — opened, shared, or action items checked off within 48 hours — per active team. Raw meetings recorded is vanity; unused summaries are cost and privacy risk with no value.

Metric tree (hypothetical targets for a 2,000-team beta):
- **Adoption:** % invited teams with ≥3 recorded meetings/week by week 3 (target 35%); activation = first summary shared within 24h of signup.
- **Quality:** action-item precision/recall from weekly human labelling of 200 summaries (target precision ≥85%, recall ≥75%); speaker-attribution error rate; summary edit rate (heavy edits signal distrust).
- **Value:** self-reported minutes saved per meeting (target ≥15), action-item completion rate vs manual-notes baseline, search/retrieval usage of past meetings.
- **Habit:** week-4 retention of teams active in week 1 (target ≥50%); meetings per active team per week trend, watching novelty decay after week 2.
- **Economics:** cost per used summary. Hypothetical: transcription + LLM $0.90/meeting-hour; if only 40% of summaries are used, effective cost is $2.25 per used summary — pricing and auto-record defaults must respect that.
- **Guardrails:** consent complaints, recording-without-notice incidents (zero tolerance), deletion requests honoured within SLA, summaries containing hallucinated commitments (sampled, target <1%), latency summary ready <5 minutes post-meeting.

Experiment design: stagger rollout by team cohort so late cohorts act as controls for action-item completion; survey both. Pre-commit decision rules: expand if week-4 team retention ≥50% and action-item precision ≥85%; iterate if retention 35–50% with quality high (distribution problem); pause if consent incidents or hallucinated commitments exceed thresholds regardless of growth.

Segment everything by meeting type: sales calls may love it while exec reviews ban it; averages will lie. Also segment by who enabled recording — organiser-enabled vs participant-enabled predicts trust complaints.

## Diagram

```text
[Meeting audio + consent] --> [Transcription + speaker ID]
                                      |
                                      v
                          [Summary + action items]
                                      |
                    +-----------------+-----------------+
                    | used/shared/checked in 48h        | unused
                    v                                   v
            [North star: used summaries]      [Cost + privacy risk]
                    |
        [Quality sample: precision/recall] --> [Expand / iterate / pause gate]
```

## Two alternates, and when each wins
- **Simple dashboard: signups, meetings recorded, NPS.** Wins for an internal pilot with friendly users; loses the moment leadership must decide pricing or expansion — it cannot distinguish novelty from value.
- **Revenue-first metrics (trial→paid only).** Wins once product-market fit is proven; loses early because monetisation lags habit and hides quality debt.

## Metrics and guardrails
Covered above as the core deliverable; add alerting: daily consent-complaint rate, summary latency p95, cost per used summary by cohort, and a weekly quality review ritual with labelled samples, not anecdotes.

## Scaling and deployment — AWS / GCP / Azure
Audio storage and transcription dominate cost and compliance: region-pinned storage, retention TTLs, redaction. AWS Transcribe + Bedrock, GCP Speech-to-Text + Vertex AI, Azure Speech + Azure OpenAI — choose by customers' existing cloud/identity; enterprise deals will ask about data residency and subprocessors before model quality.

## Traps
- Counting recorded meetings while summaries rot unread.
- NPS from enthusiasts in week 1 as proof of value.
- No human-labelled quality sample; LLM-judge scores alone drift.
- Ignoring non-users in the meeting — consent and trust live there.
- Setting thresholds after seeing results, guaranteeing a "success" story.

## Follow-ups, with answers
**Usage huge, retention weak.** Novelty or wrong segment: check which meeting types retain; narrow positioning and defaults (auto-record only recurring team meetings) rather than adding features.
**Quality scores high, users still edit heavily.** Edits may be style, not errors: classify edit types; if mostly formatting, offer templates; if factual, quality metric is wrong.
**Legal wants recording off by default.** Accept organiser opt-in per meeting series; measure activation cost honestly and sell trust as the enterprise feature.
**Cost per summary too high.** Summarise on demand for low-value meetings, small model for standups, cache transcripts; protect cost per *used* summary.

## Rollout and decision timeline
Weeks 1–2 are instrumentation before invitations: consent flows per region, used-summary event definitions, labelling rubric for action-item precision, and cohort staggering so late teams serve as controls. Beta opens to 200 teams in week 3, expanding to 2,000 by week 5 only if consent complaints stay near zero and summary latency p95 stays under five minutes. Weekly ritual: quality review of 200 labelled summaries, novelty check on meetings per team, and cost-per-used-summary by cohort — one meeting, three numbers, decisions recorded. Week 6 gate uses pre-committed thresholds: expand, iterate on distribution, or pause on trust grounds. Sensitivity: if used-summary rate is high but action-item precision is low, position as notes and search, not task management, until extraction improves; if precision is high but usage low, defaults and sharing flows are the bottleneck, not quality. Pricing research starts only after week-4 retention is known, because willingness to pay for a novelty is fiction.

## Rubric (/100)
North star tied to used value 25 · quality measurement with sampling 25 · habit/novelty handling 15 · economics per used summary 15 · guardrails and pre-committed decisions 20.

## 60–90 second closing
"I would judge launch on used summaries, not recorded meetings: weekly meetings per team whose summary is opened, shared, or whose action items get checked off. Around that: adoption by week 3, human-labelled action-item precision and recall from 200 sampled summaries a week, week-4 team retention to expose novelty decay, and cost per used summary — hypothetically $2.25 if only 40% of summaries get used. Guardrails are consent incidents at zero tolerance and hallucinated commitments under 1%. Thresholds are set before launch: expand at 50% week-4 retention with 85% precision, pause on trust failures whatever growth says. That gives leadership a decision, not a dashboard."
