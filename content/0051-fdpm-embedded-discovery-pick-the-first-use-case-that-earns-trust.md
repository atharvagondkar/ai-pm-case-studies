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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the triage maths

Candidate B's promise is $40$ planners spending $9$ hours a week each on delay updates: $40 \times 9 = 360$ hours weekly. Returned time is the product of two fractions the pilot must prove separately — adoption $a$ (share of planners actually using drafts) and per-user saving $s$ (share of assembly time removed):

$$
H(a,s) = 360 \times a \times s \text{ hours per week}
$$

The case's illustration, $a = 100\%$ and $s = 40\%$, returns $144$ hours. More realistic early scenarios: $a = 60\%$, $s = 40\%$ returns $86.4$ hours; $a = 25\%$, $s = 20\%$ returns only $18$ hours — visible to nobody and fatal to the renewal story. The pilot contract's $30\%$ time-reduction threshold applies to the $12$ named planners, whose baseline is $12 \times 9 = 108$ hours, so success means $32.4$ hours a week returned within that cohort. Suppose the sponsor needs at least $60$ hours a week returned across all $40$ planners to call the quarter a win; then $a \times s \geq 60/360 \approx 16.7\%$. If drafting only achieves $s = 15\%$ because planners heavily rewrite, adoption would need to exceed $100\%$ — impossible — and the honest move flips from pushing adoption to fixing draft quality or data. Conversely if $s = 50\%$, adoption of just $34\%$ clears the bar, and effort should go to rollout rather than model tuning. The flagship comparison is equally stark: candidate A needs $14$ data sources with $3$ unapproved, so even if each approval independently lands within eight weeks with probability $70\%$, all three land with probability $0.7^3 \approx 34\%$ — before any accuracy proof. That arithmetic, shown to the sponsor, is what makes sequencing rather than rejecting the flagship defensible.

### Failure drill: the stale-tracking draft that gets sent

Pre-mortem: the tracking feed silently lags by six hours; drafts confidently tell customers a shipment is on time when it is not, two planners send without checking, and the planner lead concludes the tool lies. Detection: feed-freshness monitoring alerting when the newest tracking event is over $15$ minutes old, draft-acceptance rate (sent with minor edits) falling below $50\%$ over a rolling week, and customer complaint tags mentioning wrong ETAs. Containment: drafts for affected lanes pause automatically and are replaced with a visible stale-data banner, planners revert to manual updates for those lanes, and the pod notifies the planner lead before customers escalate — the order of who hears first matters for trust. Rollback means reverting to the previous template and prompt version and, if the feed is the culprit, keeping drafting disabled until freshness holds for a full day. Recovery is a same-week post-mortem with the $12$ pilot planners, showing the freshness check now in place; a trust-earning pilot survives a disclosed failure far better than a concealed one.

### 30-60-90 day operating plan

Days 1–30 (forward-deployed PM with planner lead): shadow planners, score candidates openly with the sponsor, audit tracking-data quality on real exceptions, and sign the one-page pilot contract with baseline and $30\%$ threshold. Gate: baseline time-per-update measured, not estimated; flagship data-approval workstream formally started so sequencing is credible. Days 31–60 (pod engineers with pilot planners): ship exception-triage drafting on approved data, daily $20$-minute user sessions, twice-weekly fixes, visible changelog. Gate: draft acceptance at or above $50\%$ and rising, time reduction tracking toward $30\%$ in the cohort, zero stale-data drafts sent. Days 61–90 (forward-deployed PM with sponsor and IT/security lead): week-eight review against the signed threshold, expand from $12$ planners toward the full $40$ if gates hold, and convert the bespoke-request log into a classified roadmap input. Gate: $a \times s$ across the wider population on trajectory to the $16.7\%$ product the sponsor's win requires; if time saved lands near $18\%$ instead of $30\%$, report it plainly with a diagnosed cause and one agreed improvement cycle rather than redefining success.

### Sources

- AWS, Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- European Union, Regulation (EU) 2016/679 (GDPR): https://eur-lex.europa.eu/eli/reg/2016/679/oj

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Discovery | Shadowing and task logging before use-case pitches |
| Selection | Candidates scored on pain, data readiness, risk, visibility |
| Pilot contract | Named users, baseline, threshold, review date on one page |
| Platform discipline | Bespoke requests logged and classified from day one |

## 60–90 second closing

The first use case is a trust instrument, not a technology showcase. I would shadow planners, score candidates openly with the sponsor, and pick exception-triage drafting: approved data, human-sent outputs, and a hypothetical 144 planner-hours returned weekly at forty percent adoption of the time saving. The flagship is sequenced with its data approvals starting now, not rejected. A one-page pilot contract — named users, baseline, threshold, review date — makes week eight a measurement, not an argument. Earn trust small and visibly, then spend it on the ambitious build.
