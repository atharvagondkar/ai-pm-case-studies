---
title: Cold start: an AI tutor with no data
group: AI PM Cases
order: 10
---
# Cold start: an AI tutor with no data

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Launch an AI tutor for school maths with no proprietary data, no users, and entrenched free alternatives. Objective: first 10,000 retained learners and evidence of actual learning, within two terms. Constraints: child safety and curriculum alignment are non-negotiable, parents/teachers are gatekeepers, you cannot train on children's data casually, budget is startup-scale.

## Clarifying questions
- Which age band and curriculum, and which topic slice first (e.g. fractions, algebra)?
- Buyer/user split: parents, schools, or students directly?
- What evidence of learning will gatekeepers demand?
- Devices and connectivity in target homes/schools?
- Safeguarding, privacy, and content-approval requirements?

## Structure
1. Narrow wedge: one age band, one painful topic, one gatekeeper.
2. Content from curriculum structure, not user data.
3. Pedagogy: diagnose → hint ladder → practice → mastery check.
4. Cold-start distribution and evidence generation.

## Model solution
Wedge: ages 10–12, fractions-to-algebra bridge — where hypothetical teacher surveys say confidence collapses and parents cannot help. Narrow beats broad: a tutor that is excellent at one term's maths earns trust; a shallow everything-tutor competes with free chatbots and loses.

No-data content strategy: the curriculum is public structure. Build a skill graph (e.g. 120 micro-skills from equivalent fractions to linear equations), each with: diagnostic items, worked examples, common misconceptions (adding denominators!), hint ladders, and mastery checks. Items are generated from templates with parameterised numbers, then reviewed by two teachers — template generation gives thousands of items with known answers, no user data needed. The LLM's job is Socratic dialogue constrained to the current skill: ask, hint, never just answer; a verifier checks any maths the model states against symbolic computation before display.

Pedagogy loop: 8-minute diagnostic places the learner on the skill graph; sessions are 10 minutes, one skill, retrieval practice mixed with new material (spaced repetition); mastery = 4/5 correct across two sessions, not one lucky streak. Parent dashboard shows skills mastered and misconceptions fixed — the retention artefact parents pay for. Teacher mode: assign skill, see class misconception heatmap.

Hypothetical funnel: partner with 40 schools/tutoring centres for free pilot (gatekeeper distribution beats ads); 40 × 150 students = 6,000 learners; if 55% weekly active in pilot and parent conversion to $9/month is 12% of active households, ≈ 400 paying families initially — small revenue, but the asset is evidence: pre/post assessment on aligned items, target effect size +0.25 SD vs waitlist classes over 8 weeks. That evidence unlocks school contracts (hypothetical $6/student/year × 5,000 students = $30k per district) and parent trust.

Safety by design: no open chat, topic-constrained dialogue, no personal data collection beyond progress, parental consent, human-reviewed content templates, escalation if a child discloses harm (route to safeguarding guidance, never counsel). Data flywheel later: misconception frequencies improve hint ladders — aggregated, consented, never raw child text training by default.

## Diagram

```text
[8-min diagnostic] --> [Skill graph placement]
                              |
                              v
              [10-min session: one skill, hint ladder]
                              |
                    [Retrieval practice + new material]
                              |
                    [Mastery: 4/5 across 2 sessions]
                       | yes              | no
                       v                  v
                [Next skill]      [Misconception targeted]
                              |
              [Parent/teacher dashboard: skills + evidence]
```

## Two alternates, and when each wins
- **General homework helper (photo a question, get steps).** Wins on viral acquisition; loses on learning evidence, school trust, and cheating concerns.
- **Sell to schools first, top-down.** Wins on contract size; loses on sales cycle length — a startup dies waiting for procurement without pilot evidence.

## Metrics and guardrails
Learning: mastery progression, pre/post gain vs control, misconception resolution rate. Engagement: weekly active learners, session completion, streaks (careful: streak pressure on children). Business: parent conversion, school pilot→contract. Guardrails: off-topic/safeguarding incidents, wrong-maths display rate (verifier catches), time-on-app caps.

## Scaling and deployment — AWS / GCP / Azure
Template item generation and symbolic verification run cheaply anywhere; LLM dialogue is the cost — small model with tight prompts, cached hints. AWS/GCP/Azure choice follows school data-residency demands; keep student data minimal, encrypted, deletable, with region pinning. Offline worksheets export helps low-connectivity classrooms.

## Traps
- Broad curriculum coverage with shallow pedagogy.
- Giving answers instead of hints — engagement up, learning down.
- Open-ended chat for children without safeguarding design.
- Measuring time-on-app as success for kids.
- Building for students while ignoring parent/teacher gatekeepers.

## Follow-ups, with answers
**Free chatbot does maths already.** It answers; we diagnose, sequence, and prove mastery to parents/teachers within curriculum and safety constraints.
**Pilot learning gains are small.** Check dosage (sessions/week) and placement accuracy before blaming pedagogy; narrow skill scope and increase retrieval practice.
**Schools want whole-curriculum coverage.** Roadmap by term, expanding skill graph with teacher review; sell depth plus evidence, not coverage claims.
**Parents churn after exam season.** Position around confidence and next-term readiness; pause-not-cancel option for holidays.

## Rollout and decision timeline
Term 1 is evidence, not scale: recruit 40 pilot schools or tutoring centres through teacher champions, run pre-assessments, and place learners with the diagnostic before any marketing claims exist. Weekly teacher feedback reviews misconception heatmaps and hint quality; content templates are revised where learners stall, because early stall data is the real curriculum research. Mid-pilot check at week 4: session completion and placement accuracy; if dosage is under two sessions a week, fix scheduling with teachers before judging learning impact. End of term: post-assessment against waitlist classes, parent conversion test at $9/month, and school contract conversations armed with effect-size evidence. Sensitivity: if gains concentrate in already-confident learners, the wedge topic or placement is wrong for struggling students — the segment that matters most. Expansion to a second topic only after mastery progression in the first is proven; breadth before evidence repeats the everything-tutor trap.

## Rubric (/100)
Wedge selection 20 · no-data content strategy 25 · pedagogy loop 25 · distribution and evidence plan 20 · safety/privacy 10.

## 60–90 second closing
"Cold start is solved by narrowing, not by data. I would pick ages ten to twelve and the fractions-to-algebra bridge, build a 120-skill graph from the public curriculum, and generate practice from teacher-reviewed templates with known answers — no user data required. The tutor diagnoses, hints Socratically, and checks mastery across sessions, with a verifier ensuring displayed maths is correct and no open chat for children. Distribution comes through forty pilot schools; hypothetically six thousand learners producing pre/post evidence of a quarter standard-deviation gain is worth more than ads. That evidence converts parents and unlocks school contracts, and aggregated misconception data improves hints later."
