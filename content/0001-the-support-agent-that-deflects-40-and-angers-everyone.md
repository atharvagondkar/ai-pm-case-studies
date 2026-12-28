---
title: The support agent that deflects 40% — and angers everyone
group: AI PM Cases
order: 1
---
# The support agent that deflects 40% — and angers everyone

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your support agent now "deflects" 40% of contacts — users leave without reaching a human — yet CSAT fell from 4.4 to 3.7, repeat contacts rose, and social complaints mention being trapped in loops. Finance wants deflection pushed to 55%; Support wants the bot throttled. Objective: recover satisfaction and genuine resolution while keeping most of the cost saving. Constraints: no extra headcount this quarter, answers must stay grounded in the help centre, and vulnerable or billing-dispute users must always reach a person easily.

## Clarifying questions
- How is deflection defined: no human contact within 24 hours, 7 days, or simply session ended?
- Which intents drive anger — refunds, outages, account access, or everything evenly?
- What is fully loaded cost per human contact, and what is a churned customer's value?
- Can we change escalation UX, or only model and prompts?
- What did CSAT do for human-handled contacts over the same period (seasonality check)?

## Structure
1. Audit the metric before touching the model: reclassify deflection into resolved, abandoned, and deflected-but-returned.
2. Segment by intent × sentiment × customer value; find where anger concentrates.
3. Redesign escalation and answer policy per segment.
4. Re-price the trade-off in money, then pilot with guardrails.

## Model solution
First, instrument truth. Sample 600 deflected sessions (hypothetical audit) and label them with two human raters: 55% genuinely resolved, 25% abandoned mid-loop, 20% returned within 7 days through another channel. So true resolution is not 40% of 200,000 monthly contacts (80,000) but about 44,000, and 16,000 "deflections" reappear as angrier, longer human contacts.

Now the maths. Hypothetical: human contact costs $9 fully loaded; bot session costs $0.35. Current claimed saving: 80,000 × ($9 − $0.35) = $692,000/month. Correcting for returns: 16,000 returners cost $9 plus a $2 anger premium in handle time, so real saving ≈ 64,000 × $8.65 − 16,000 × $2 = $553,600 − $32,000 ≈ $522,000. Still large — the bot is worth keeping, but the marginal push to 55% deflection targets exactly the hard intents where abandonment lives.

Segment fix, not global throttle:
- **Safe intents** (password reset, order status, how-to): keep full automation; add a one-tap "still stuck?" that escalates with transcript attached.
- **Emotional/high-stakes intents** (refund denied, outage, bereavement, fraud): bot may gather facts but must offer a human in the first reply and never argue policy twice.
- **Loop breaker:** two failed clarifications or detected frustration (repeated rephrasing, caps, "agent/human" keywords) triggers immediate handoff with context summary, so users never repeat themselves.
- **Answer quality:** retrieval-grounded replies with source links; if retrieval confidence is low, say so and escalate rather than paraphrasing a guess.

Pilot on 10% of traffic for two weeks. Hypothetical target: true resolution 44,000 → 48,000/month equivalent, CSAT on bot-touched contacts ≥4.2, repeat-contact rate down 30%, headline deflection may fall to ~35% — accept that, because resolved-per-dollar improves: cost per true resolution falls from (120,000×$9 + 80,000×$0.35)/44,000 ≈ $25.2 to roughly (112,000×$9 + 88,000×$0.35)/48,000 ≈ $21.6.

## Diagram

```text
[User contact] --> [Intent + sentiment + value classifier]
                         |
          +--------------+----------------+
          | safe intent  | high-stakes    | loop/frustration
          v              v                v
   [Grounded bot    [Offer human in  [Loop breaker:
    answer + cite]   first reply]     2 failures -> handoff]
          |              |                |
          +--------------+----------------+
                         v
        [Verified resolution? no repeat in 7 days]
                         |
              [Cost / verified resolution dashboard]
```

## Two alternates, and when each wins
- **Throttle the bot to FAQ-only.** Wins if audit shows resolution under 35% of deflections or regulatory complaints are rising; loses most savings and floods queues you cannot staff.
- **Push to 55% deflection with better model.** Wins only if anger is concentrated in fixable answer errors, not in forced containment; if users resent being blocked from humans, a smarter wall angers more.

## Metrics and guardrails
North star: cost per *verified* resolution (no repeat contact in 7 days, CSAT ≥4 or silent success). Guardrails: escalation wait time, repeat-contact rate, complaint rate per 1,000 sessions, CSAT by intent, percentage of sessions hitting the loop breaker. Kill criterion: complaint rate up 20% week-on-week in pilot.

## Scaling and deployment — AWS / GCP / Azure
At 10× volume, transcript summarisation for handoffs and sentiment detection become the cost centres; cache retrieval, use a small classifier for frustration, reserve the large model for drafting. Any cloud works: Bedrock + Connect on AWS, Vertex AI + Google Cloud Contact Center AI (CCAI) on GCP, Azure OpenAI + Microsoft Dynamics 365 Contact Center on Azure. Keep intent taxonomy and eval labels portable; they are the asset, not the vendor bot.

## Traps
- Celebrating deflection while abandonment hides inside it.
- Surveying only users who completed CSAT — the angriest left.
- Making "talk to a human" hard to find to protect the metric.
- Averaging CSAT across intents; a billing-dispute disaster hides behind password-reset delight.
- Letting Finance set a deflection target with no resolution denominator.

## Follow-ups, with answers
**Finance insists on 55%.** Show marginal economics: the next 15 points come from high-stakes intents where return rate is ~50%, so each extra "deflection" saves ~$4 net and costs measurable churn; offer resolution-rate target instead.
**How do you know resolution without surveys?** Triangulate: no repeat contact in 7 days, task completion events (refund issued, password changed), and sampled human labelling of transcripts.
**Users game the loop breaker to reach humans.** That is information, not abuse: if 30% demand humans for one intent, fix that journey or staff it; do not punish with friction.
**Model vendor promises +10 points.** Demand eval on your labelled 600-session set, split by intent, with abandonment counted as failure.

## Rollout and decision timeline
Week 1 is measurement, not model work: relabel the 600-session audit sample, rebuild dashboards around verified resolution, and freeze any deflection target in team goals so nobody optimises the old number during the pilot. Week 2 ships the loop breaker and intent-tiered escalation behind a flag to 10% of traffic, with support leads reviewing 50 handoff transcripts daily for context quality — a handoff that forces repetition will erase the CSAT gain even if routing is correct. Decision gate at end of week 3: expand to 50% only if repeat contacts fall at least 15% in pilot, bot-touched CSAT reaches 4.1, and human queue wait does not rise more than 10%; otherwise diagnose by intent before expanding. Sensitivity to state in the room: if true resolution in the audit is actually 70% of deflections rather than 55%, the case for throttling weakens and the fix narrows to billing disputes only; if it is under 40%, Finance's savings claim collapses and FAQ-only mode becomes the honest option. Owner split: Support Ops owns intent tiers and handoff quality, AI PM owns metric definitions, Finance signs the cost-per-resolution model so the new number cannot be relitigated monthly.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: when does the bot stop paying?

Use a cleaner ledger than the headline claim. Baseline cost is $200{,}000 \times 9 = \text{USD }1{,}800{,}000$ monthly. Actual cost is initial human contacts plus bot sessions plus returners at USD 11 each (USD 9 handle cost plus the USD 2 anger premium), so net saving is

$$
S = 80{,}000(9-0.35) - R \times 11 = 692{,}000 - 11R
$$

where $R$ is returning contacts. At the audited $R = 16{,}000$ (20% of deflections), $S = 692{,}000 - 176{,}000 = \text{USD }516{,}000$ per month. If better escalation halves returns to $R = 8{,}000$, saving rises to USD 604,000; if returns reach 35% of deflections ($R = 28{,}000$), saving falls to USD 384,000. Pure cost break-even needs $R = 692{,}000/11 \approx 62{,}900$, a 79% return rate, so the bot survives almost any plausible audit on cost alone. Vary handle cost instead: at USD 6 per human contact and USD 8 per returner, $S = 80{,}000(5.65) - 16{,}000(8) = \text{USD }324{,}000$; at USD 12, $S = 80{,}000(11.65) - 16{,}000(14) = \text{USD }708{,}000$. The recommendation therefore flips on churn, not handle cost. Pushing deflection from 40% to 55% adds 30,000 deflections; at a 50% marginal return rate the extra saving is $30{,}000 \times 8.65 - 15{,}000 \times 11 = \text{USD }94{,}500$ before churn. If an angered returner carries USD 400 of lifetime margin, break-even incremental churn is $94{,}500/(15{,}000 \times 400) = 1.6\%$. Above roughly 1.6% extra churn among those returners, Finance's 55% target destroys value even while the deflection dashboard improves — that is the number to put in front of Finance.

### Failure drill: outage day meets the loop breaker

Pre-mortem: a payment outage triples contact volume to 600,000 in a month-equivalent week, the classifier labels outage reports as safe how-to intents, and the bot confidently repeats stale status text. Users rephrase, hit the two-failure loop breaker en masse, and 30,000 transcript-carrying handoffs land on an unstaffed queue; wait times explode and screenshots of the loop trend publicly. Detection thresholds: loop-breaker rate above 12% of bot sessions for 30 minutes, repeat-contact rate above 25% of deflections on a rolling day, complaint rate above 8 per 1,000 sessions, or bot-touched CSAT below 3.9 on at least 200 responses. Any two firing together pages Support Ops and the AI PM. Containment, in order: switch outage and billing intents to human-first with a status banner sourced from the incident system, not retrieval; freeze prompt and classifier releases; proactively message users who abandoned during the window with a direct human link. Rollback is a flag flip to the previous intent-tier configuration, rehearsed monthly, with a target of under 15 minutes; the drill passes only if handoff summaries survive rollback intact, because forcing repetition after an outage is the second insult.

### 30-60-90 day operating plan

Days 0-30, owner Support Ops lead with AI PM: relabel the 600-session audit monthly, ship intent tiers and the loop breaker to 10%, then 50% if repeat contacts fall at least 15% and bot-touched CSAT reaches 4.1. Gate: cost per verified resolution reported weekly, signed off by Finance. Days 31-60, owner Conversation Design lead: tune frustration detection per intent, add source-linked answers for the top 20 safe intents, and review 50 handoffs daily. Gate: loop-breaker rate under 8%, escalation wait no more than 10% above baseline, complaint rate at or below pre-pilot level. Days 61-90, owner AI PM with Workforce Planning: expand to all safe intents, keep high-stakes intents human-first permanently, and renegotiate team targets from deflection to verified resolution. Gate: true resolution at or above 48,000 monthly equivalent, CSAT at least 4.2, and a written churn check showing incremental churn among returners below the 1.6% flip threshold. If that last gate fails, deflection targets stay frozen regardless of savings.

### Sources
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Google SRE Book, service best practices: https://sre.google/sre-book/service-best-practices/

## Rubric (/100)
Metric audit and redefinition 25 · segmentation by intent/risk 20 · quantified economics 20 · escalation/UX design 15 · pilot, guardrails, kill criterion 10 · stakeholder handling 10.

## 60–90 second closing
"Deflection is flattering us: hypothetically, of 80,000 deflected contacts only about 44,000 are truly resolved, and 16,000 return angrier. The bot still saves roughly half a million a month, so I would not throttle it — I would stop forcing it on high-stakes intents, add a two-failure loop breaker with transcript-carrying handoff, and judge us on cost per verified resolution instead of deflection. In a 10% pilot I expect headline deflection to dip to about 35% while true resolution and CSAT rise and cost per resolution falls from $25 to about $22. If complaints rise 20%, we roll back. That trades a vanity number for savings that survive contact with reality."
