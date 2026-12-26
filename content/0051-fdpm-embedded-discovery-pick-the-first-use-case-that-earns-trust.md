---
title: FDPM: embedded discovery — pick the first use case that earns trust
group: Forward Deployed PM
order: 51
---
# FDPM: embedded discovery — pick the first use case that earns trust

## Prompt, objective and constraints

You are the forward-deployed PM embedded at a logistics enterprise that bought your AI platform. The sponsor wants a flagship forecasting agent; frontline planners want relief from spreadsheet drudgery; IT wants no new data flows. You have eight weeks to first value. Objective: pick a first use case that earns trust with users, sponsor and IT simultaneously. Constraints: data access approvals take weeks, the pod is you plus two engineers, and renewal depends on visible impact this quarter. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Whose trust is scarcest — planners, sponsor, or IT/security? I assume planners, because unused flagships renew nothing.
- What data is already approved and accessible today, versus awaiting review?
- Where is pain measured in hours or money this quarter, not in strategy decks?
- What would make the sponsor look good internally by week eight?

## Structure

1. Shadow the work before pitching use cases. 2. Score candidates on pain, data readiness, risk and visibility. 3. Pick the smallest use case with a named user group and a measurable baseline. 4. Contract the pilot: users, metric, review date.

## Model solution

Spend week one shadowing planners and support staff, logging tasks, handoffs and spreadsheet archaeology. Hypothetical candidate list: (A) flagship demand-forecasting agent — sponsor's favourite, needs 14 data sources, 3 unapproved, accuracy unprovable in eight weeks; (B) exception-triage assistant that summarises delayed shipments and drafts customer updates from already-approved tracking data; (C) document extraction for customs forms — clear pain, but forms vary by country and error cost is regulatory.

Score them openly with the sponsor: pain (hours/week), data readiness, delivery risk, visibility, and trust earned per week. B wins: planners spend a hypothetical 9 hours/week each assembling delay updates across 40 planners = 360 hours weekly; even a 40% reduction returns 144 hours, visible in the first month. Data is approved, outputs are drafts humans send, and failure mode is a mediocre draft — annoying, not dangerous. A is deferred explicitly with a data-approval workstream starting now, so the sponsor's flagship is sequenced, not rejected.

Contract the pilot in one page: 12 named planners, baseline measured week two (time per update, updates per day, customer response quality sampled), success threshold agreed (30% time reduction, no quality drop), review at week eight with sponsor and planner lead. Embed rituals: daily 20 minutes with pilot users, fixes shipped twice weekly, and a visible changelog in their channel. Trust is earned by responsiveness to small frictions — the template wording, the missing field — more than by model quality leaps.

Protect the platform: build B on standard connectors and prompts, log every bespoke request, and classify each as configuration, platform gap, or one-off. That log becomes evidence for roadmap conversations later, instead of anecdotes.

## Sensitivity — what would change the decision

Sensitivity check: if tracking data quality is worse than assumed, the triage assistant's drafts disappoint and trust burns instead of building — so week two includes a data-quality audit on real exceptions before committing the threshold. If planners' pain is actually staffing shortage rather than update assembly, no drafting tool fixes it and the honest recommendation changes. Discovery earns its keep by surfacing these flips while they are still cheap to act on.

## Diagram

```text
[Embedded pod] --> [Shadow the work before pitching]
                              |
                    [Candidate use cases scored openly:
                     pain | data readiness | risk | visibility]
                              |
              +---------------+---------------+
              | flagship,     | small, trusted,
              | data blocked  | measurable
              v               v
        [Sequence later,  [FIRST pilot: named users,
         approval work-    baseline, review date]
         stream starts]          |
                              v
                    [Trust earned --> next use case]
```

## Two alternates — when each wins

**Flagship first, as the sponsor asked.** Wins on executive excitement; loses if data approvals or accuracy stall, burning the quarter and the renewal. Choose only if data is ready and a fallback win is bundled. **IT-led infrastructure first (identity, connectors, governance).** Wins on security trust; loses user trust through invisibility. Choose when security is the true blocker, paired with one tiny user-visible win.

## Scaling and deployment — AWS / Google Cloud / Azure

Deployment inside the customer's boundary from day one: their AWS account with Bedrock/SageMaker, Google Cloud project with Vertex AI, or Azure subscription with Azure OpenAI, using their identity provider and logging. Keep the pod's tooling portable — prompts, eval sets and connectors versioned in git — so the second customer inherits the pattern, and keep customer data out of your own cloud unless contractually approved.

## Traps

- Picking the sponsor's flagship while users keep their spreadsheets.
- Discovery by interview only; stated pain and observed pain differ.
- No baseline, so week-eight impact is a matter of opinion.
- Building bespoke plumbing that the next customer cannot reuse.

## Follow-ups with model answers

**Sponsor insists on the flagship. Negotiation?** Show the scoring, commit to flagship discovery and data approvals in parallel, and tie the quick win's credibility to flagship resourcing. If forced, shrink flagship scope to one lane/region with provable accuracy.

**Planners distrust AI drafts. Adoption plan?** Co-design templates with two respected planners, keep humans sending every message, publish quality sampling, and let sceptics join the pilot review.

**Week eight: time saved 18%, under the 30% threshold. Verdict?** Report honestly, diagnose whether drafting or data quality limits gains, and agree one improvement cycle with a revised threshold — trust survives honesty, not spin.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Discovery | Shadowing and task logging before use-case pitches |
| Selection | Candidates scored on pain, data readiness, risk, visibility |
| Pilot contract | Named users, baseline, threshold, review date on one page |
| Platform discipline | Bespoke requests logged and classified from day one |

## 60–90 second closing

The first use case is a trust instrument, not a technology showcase. I would shadow planners, score candidates openly with the sponsor, and pick exception-triage drafting: approved data, human-sent outputs, and a hypothetical 144 planner-hours returned weekly at forty percent adoption of the time saving. The flagship is sequenced with its data approvals starting now, not rejected. A one-page pilot contract — named users, baseline, threshold, review date — makes week eight a measurement, not an argument. Earn trust small and visibly, then spend it on the ambitious build.
