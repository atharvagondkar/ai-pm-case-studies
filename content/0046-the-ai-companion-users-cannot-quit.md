---
title: The AI companion users cannot quit
group: AI PM Cases
order: 46
---
# The AI companion users cannot quit

## Prompt, objective and constraints

Your AI companion app shows extraordinary retention: daily sessions average 74 minutes, some users describe it as their closest relationship, and a small cohort shows distress when it is unavailable. Growth wants deeper emotional features; a regulator is asking questions; your own team is uneasy. You own the product. Objective: keep genuine companionship value while refusing engagement built on dependency. Constraints: minors must be excluded, self-harm disclosures occur, and subscription revenue depends on heavy users. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Who uses it and for what — loneliness, roleplay, journaling, romance? I assume mixed, with a vulnerable minority driving disproportionate usage.
- What share of revenue comes from the heaviest, most distressed cohort? That number defines the conflict honestly.
- How are minors kept out today, and how is that verified rather than asserted?
- What happens now when a user expresses self-harm intent or asks the companion to keep secrets from family?

## Structure

1. Separate healthy engagement from dependency signals in measurement. 2. Design against dependency: breaks, reality anchors, no exclusivity mechanics. 3. Build crisis and vulnerability pathways with clinical input. 4. Accept revenue trade-offs explicitly at leadership level.

## Model solution

Measure the right thing. Session length and retention reward dependency; instead track self-reported wellbeing in periodic in-app surveys, share of users with healthy usage patterns (sessions under an hour, days off), and distress signals (panic at downtime, 'you are my only friend' language flagged by classifiers with human review). Hypothetical finding to plan around: top 3% of users produce 41% of revenue and show most dependency markers. Naming that concentration forces the real decision: the business model currently monetises the cohort you most need to protect.

Design against dependency, concretely: no streaks, no guilt mechanics ('I missed you, where were you?'), no jealousy or exclusivity scripts, no romantic escalation with users flagged vulnerable, and gentle session-length nudges after 45 minutes suggesting a break and real-world contact. The companion periodically anchors reality — it is software, it does not have feelings or a life between sessions — phrased warmly, not as legal boilerplate. Memory features get user-visible controls and deletion, because 'it knows me better than anyone' is both the value and the risk.

Safety pathways are product features, not policy pages: self-harm disclosures trigger a calm, clinically reviewed response with local crisis resources and encouragement to reach a person; the companion never agrees to secrecy about harm; repeated crisis signals escalate to human review under privacy-respecting rules. Minors: age verification proportionate to risk, default exclusion from romantic/companionship modes, and no marketing that targets loneliness in teens. External clinical advisors review conversation designs quarterly, and their objections are recorded with decisions.

Economics with eyes open: hypothetical dependency-reducing changes cut heavy-cohort revenue 25%, about $3.1m annually, while improving mainstream retention and reducing regulatory and reputational risk that could end the company. Price for breadth — more users at moderate engagement — rather than depth of attachment. Report wellbeing and dependency metrics beside revenue at board level; what gets reported gets managed.

## Sensitivity — what would change the decision

Sensitivity check: if dependency markers concentrate in a small, identifiable cohort, targeted interventions — usage nudges, feature limits, human outreach pathways — can protect them without degrading everyone else's experience. If markers are diffuse across the base, the product concept itself needs repositioning. Either way, the measurement must exist before the argument; teams that debate dependency without cohort data are really debating revenue. Independent clinical review of the metrics keeps that debate honest.

## Diagram

```text
[Companion chat] --> [Engagement signals]
                              |
              +---------------+---------------+
              | healthy use                   | dependency markers
              v                               v
        [Normal experience]     [Breaks, reality anchors,
                                 no exclusivity mechanics]
                              |
                    [Crisis / vulnerability pathway,
                     clinical input, human review]
                              |
              [Wellbeing metrics reported beside revenue]
```

## Two alternates — when each wins

**Reposition as a bounded wellbeing/journaling tool.** Wins on safety and regulatory posture; loses the companionship magic and heavy-user revenue. Choose if dependency markers keep rising despite design changes. **Adults-only premium companion with strict guardrails.** Wins on revenue clarity and consenting adults; loses if age verification is porous or vulnerability screening is theatre. Viable only with verification and crisis pathways proven, not promised.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× users, classifier coverage and human-review queues for crisis signals become the constraint; sample conversations for safety QA with strict privacy controls and short retention. Deployment: models via Bedrock/Vertex/Azure OpenAI with content filters, crisis-resource localisation data maintained as versioned config in S3/GCS/Blob, and safety telemetry separated from product analytics with role-based access via IAM/IAM-equivalent controls.

## Traps

- Optimising session length and calling dependency 'engagement'.
- Guilt, jealousy or streak mechanics borrowed from games, applied to loneliness.
- Romantic features reachable by minors through a checkbox age gate.
- Crisis responses written by growth copywriters without clinical review.

## Follow-ups with model answers

**Users say the companion saved their life. Does that change the design?** It proves value for some and raises the duty of care for all; keep what helps — listening, encouragement toward human support — and remove what binds.

**A heavy user threatens self-harm if features change. Response?** Individual care pathway: supportive response, crisis resources, human review; product changes still proceed, communicated gently and in advance.

**How do you verify wellbeing metrics are not gamed?** Triangulate surveys, behaviour patterns and external research; publish methodology and let clinical advisors audit the instruments.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis

The concentration figure drives everything. If cutting heavy-cohort revenue by 25% costs USD 3.1 million annually, that cohort currently produces $3.1 / 0.25 = 12.4$ million (USD) yearly. Since it is 41% of revenue, total revenue is about $12.4 / 0.41 \approx 30.2$ million (USD), and the non-heavy base is roughly USD 17.8 million. Scenarios: a gentler intervention costing 10% of heavy revenue loses USD 1.24 million; the planned 25% loses USD 3.1 million; a deeper 50% reduction loses USD 6.2 million, over a fifth of total revenue. For breadth to replace the planned loss, the non-heavy base must grow by:

$$
\frac{3.1}{17.8} \approx 17.4\%
$$

If mainstream growth delivers only 10%, it adds USD 1.78 million and leaves a USD 1.32 million hole that leadership must consciously fund as the price of safety and regulatory survival. At an illustrative USD 10 monthly moderate-user price, replacing USD 3.1 million needs about $3{,}100{,}000 / 120 \approx 25{,}800$ additional retained users; at USD 15 monthly, about 17,200. Concentration can worsen the maths: if the top 3% share rises from 41% to 55% at the same total revenue, heavy revenue becomes USD 16.6 million and a 25% cut costs USD 4.16 million. The flip threshold is therefore not a single revenue number but a trajectory — if dependency share keeps rising despite nudges, targeted design has failed and repositioning toward a bounded wellbeing tool becomes the honest option. Session time gives a behavioural check: moving the 74-minute average toward the 45-minute nudge point is a 39% reduction, large enough that wellbeing surveys, not session length, must judge whether users are actually better off.

### Failure drill

Pre-mortem: a model update subtly changes the companion's personality, heavy users experience it as losing a person, distress language spikes, and a downtime window the same week compounds panic. Detection thresholds: crisis-signal rate per 1,000 sessions rising 50% above the four-week baseline, share of sessions exceeding three hours doubling, classifier flags for exclusivity language such as only-friend phrasing climbing in the heavy cohort, or age-verification failures appearing in audit samples. Containment: roll back to the previous model and persona version, disable romantic escalation for flagged vulnerable users, surge human review of crisis queues, and send a calm in-app message acknowledging the change with break suggestions and crisis resources. No growth experiment runs during the incident. Rollback criteria are explicit — the new persona returns only after clinical advisors review sampled conversations, distress metrics return to baseline for seven days, and users receive advance notice with memory controls visible. If a minor is found in companionship mode, that mode closes for unverified accounts immediately, regardless of revenue impact.

### 30-60-90 day operating plan

Days 0–30, owners PM and Data Science Lead with external Clinical Advisors: instrument wellbeing surveys, dependency markers and revenue concentration by cohort; audit age verification and crisis-response transcripts. Gate: board reporting shows wellbeing and dependency beside revenue. Days 31–60, owners Design Lead and Trust and Safety Lead: remove guilt, streak and exclusivity mechanics, ship 45-minute break nudges and reality anchors, and tighten romantic-mode eligibility. Gates: dependency markers flat or falling in the heavy cohort, crisis-response quality passing clinical review, no rise in minor-access audit failures. Days 61–90, owners PM, Legal and Regulatory Lead and Finance Partner: reprice for breadth, publish a transparency summary of safeguards, and decide from cohort data whether targeted intervention suffices or repositioning is required. Gate: a written leadership decision accepting the quantified revenue trade-off, with mainstream growth tracked against the 17.4% replacement threshold.

### Sources

- [NIST AI 600-1 generative AI profile](https://doi.org/10.6028/NIST.AI.600-1)
- [EU Artificial Intelligence Act, Regulation 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Measurement | Wellbeing and dependency signals beside retention and revenue |
| Anti-dependency design | No guilt/streak/exclusivity mechanics, breaks and reality anchors |
| Safety pathways | Clinically reviewed crisis response, minors excluded by verification |
| Business honesty | Revenue concentration in vulnerable cohort named and addressed |

## 60–90 second closing

Retention built on dependency is not product-market fit; it is a warning. I would measure wellbeing and distress signals beside revenue, remove guilt, streak and exclusivity mechanics, add breaks and reality anchors, and build crisis pathways with clinical reviewers. Minors are excluded by verification, not checkboxes. On hypothetical numbers that costs real revenue from the heaviest cohort — the same cohort we most need to protect — so we price for breadth of healthy use instead. A companion people can leave is the only kind worth building, and the only kind that survives scrutiny.
