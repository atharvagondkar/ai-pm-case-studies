---
title: Acceptance rate is lying to you
group: AI PM Cases
order: 30
---
# Acceptance rate is lying to you

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your AI feature reports 78% acceptance rate and leadership is delighted, yet downstream outcomes (CSAT, conversion, error reports) are flat or worse. Objective: expose why acceptance misleads and build a truthful quality measurement system. Constraints: acceptance is easy to instrument, outcome data is delayed and confounded, teams have targets tied to acceptance.

## Clarifying questions
- Acceptance definition: clicked accept, sent unedited, kept after edits, not rejected?
- What outcome should acceptance predict, and does it correlate historically?
- User behaviour: rubber-stamping, default bias, time pressure?
- Segment mix: easy cases dominating volume?
- What decisions ride on this metric: launch, pricing, autonomy?

## Structure
1. Decompose acceptance: by segment, edit distance, downstream outcome.
2. Identify gaming/default effects and selection bias.
3. Build triangulated quality system: outcome, sampled human review, edit analysis.
4. Reset targets and incentives.

## Model solution
Hypothetical decomposition: headline acceptance 78%. By segment: routine cases (70% of volume) acceptance 92%; complex cases 45%. Edit analysis: 31% of "accepted" outputs were heavily edited (>40% characters changed) — acceptance counted them anyway. Time-to-accept median 1.8 seconds for long outputs — physically too fast to read; rubber-stamping under workload pressure. Downstream: CSAT for AI-assisted interactions 4.1 vs 4.3 human-only; error reports up 12%. Acceptance rose after UI change making Accept the default highlighted button — metric improved, quality unchanged.

Why acceptance lies: it measures user behaviour under defaults and time pressure, on a case mix skewed easy, with no outcome verification. It is a process metric masquerading as quality.

Truthful system, triangulated:
- **Outcome metrics:** CSAT, resolution/repeat-contact, conversion, error/complaint rate for AI-assisted vs control; lagged but real.
- **Sampled human review:** weekly stratified sample (hypothetical 400 outputs) rated blind by trained reviewers on accuracy, tone, completeness; inter-rater agreement tracked. This is the quality ground truth; cost ~$2k/month hypothetical, trivial vs decisions riding on it.
- **Edit-distance analysis:** accepted-unedited, lightly edited, heavily edited, rejected — distribution matters more than binary acceptance; heavy-edit rate is a quality signal.
- **Behavioural integrity checks:** time-to-accept vs output length, default-button experiments, segment mix monitoring.
- **Eval set:** frozen cases including complex slice, run on every change; acceptance in production never substitutes.

Redefine headline: "quality-adjusted acceptance" = accepted with light/no edits AND no downstream error/complaint within window. Hypothetical recalculation: 78% → 49% quality-adjusted; complex slice 22%. That number, trended, can carry targets. Remove acceptance-only targets from team goals; replace with outcome + sampled quality; keep raw acceptance as diagnostic.

Decision implications: autonomy expansion (auto-send/auto-apply) gated on sampled quality and outcomes by segment, never raw acceptance; pricing claims based on outcome evidence.

## Diagram

```text
[AI output] --> [Accepted?] ---- raw acceptance (diagnostic only)
                      |
        +-------------+--------------+----------------+
        v             v              v                v
 [Edit distance] [Downstream    [Sampled human   [Segment:
  analysis]       error/complaint] review, blind]  routine vs complex]
        |             |              |                |
        +-------------+--------------+----------------+
                      v
        [Quality-adjusted acceptance] --> [Targets + incentives reset]
```

## Two alternates, and when each wins
- **Keep acceptance, add caveats.** Wins for internal diagnostics; loses when targets/money ride on it — caveats lose to incentives.
- **Outcome metrics only.** Wins on truth; loses speed — outcomes lag weeks and confound; sampled review bridges the gap.

## Metrics and guardrails
Quality-adjusted acceptance, sampled review scores by segment, edit-distance distribution, outcome metrics vs control, rubber-stamp indicators. Guardrail: divergence between acceptance and sampled quality >10 points triggers metric audit.

## Scaling and deployment — AWS / GCP / Azure
Instrumentation joins AI outputs, edits, outcomes in warehouse (BigQuery/Snowflake/Redshift); sampled review workflow tooling; eval harness in CI. Cloud-agnostic; privacy controls on sampled content review (access, redaction, retention).

## Traps
- Binary acceptance hiding heavy edits.
- Default UI inflating acceptance without quality change.
- Easy-case mix flattering the average.
- Targets tied to a gameable metric.
- No blind sampled review because acceptance is cheaper.

## Follow-ups, with answers
**Team resists losing their headline metric.** Show decomposition and downstream divergence; offer quality-adjusted acceptance as new headline with same dashboard placement.
**Sampled review is subjective.** Rubrics, blind rating, agreement measurement, adjudication; imperfect ground truth beats precise nonsense.
**Outcomes confounded by seasonality.** Control groups/holdouts and segment-level comparisons; triangulation across three imperfect measures.
**Acceptance falls after UI default fix.** Expected and healthy; communicate before change so it is not read as quality collapse.

## Rollout and decision timeline
Week 1: acceptance decomposition — segment, edit distance, time-to-accept, downstream outcomes — presented with the UI-default experiment that inflated the metric. Weeks 2–4: sampled human review programme stood up with rubrics, blind rating, agreement measurement; quality-adjusted acceptance defined and backfilled for trend. Week 5: dashboard and team targets switch to the new headline, with raw acceptance retained as diagnostic; autonomy and pricing decisions re-gated on sampled quality. Ongoing: monthly metric-integrity audit checking divergence between acceptance, sampled quality, and outcomes. Sensitivity: if sampled quality and outcomes actually track acceptance in some segments, acceptance can remain a local proxy there — with evidence, segment by segment. Communication frames the change as measurement maturity, not team failure, or the next metric will be gamed in self-defence.

Incentive repair is part of measurement repair: if bonuses or performance reviews referenced raw acceptance, explicitly retire that linkage and restate baselines so teams are not punished for honest numbers. Otherwise the rational response is to defend the old metric or game the new one. Leadership should publicly credit the team that surfaced the divergence; the next misleading metric will only be reported early if reporting it is safe.

Honest measurement is slower to build and far cheaper than confident decisions built on a flattering click.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: mix shift, edit depth and sample size

Check the headline's construction: routine cases are $70\%$ of volume at $92\%$ acceptance and complex cases $30\%$ at $45\%$, so $0.70 \times 0.92 + 0.30 \times 0.45 = 0.644 + 0.135 = 77.9\%$, the reported $78\%$. That identity means mix alone moves the metric without any quality change: if complex share rises to $50\%$, acceptance falls to $0.5 \times 0.92 + 0.5 \times 0.45 = 68.5\%$; if a campaign floods routine cases to $85\%$ of volume, acceptance rises to about $85.0\%$ while complex-case quality is untouched. Any target on raw acceptance therefore rewards attracting easy work. Edit depth cuts deeper: $31\%$ of accepted outputs were heavily edited, so accepted-with-light-edits is $0.78 \times 0.69 \approx 53.8\%$ of all outputs, and the quality-adjusted figure of $49\%$ implies a further $(53.8-49)/53.8 \approx 8.9\%$ of lightly edited acceptances still produced a downstream error or complaint. For complex cases the fall is $45\%$ raw to $22\%$ quality-adjusted, so an autonomy gate set at, say, $85\%$ quality-adjusted acceptance is not close in either slice — the honest answer to "can we auto-send?" is no, by a wide margin. Rubber-stamping is measurable: a $180$-word output needs roughly $54$ seconds to read at $200$ words a minute, against a $1.8$-second median time-to-accept, a $30\times$ gap that no reading-speed story explains. Sampled review precision also needs honesty: with $400$ reviews a week at $p \approx 0.49$, the standard error is

$$
\sqrt{\frac{p(1-p)}{n}} = \sqrt{\frac{0.49 \times 0.51}{400}} \approx 2.5 \text{ points}
$$

so weekly quality-adjusted acceptance carries a $95\%$ interval near $\pm 4.9$ points, and the complex slice ($n \approx 120$) nearer $\pm 8.9$ points. Detecting a $3$-point improvement needs roughly $1{,}067$ reviews per period; at the hypothetical USD $2{,}000$ a month for about $1{,}732$ reviews (roughly USD $1.15$ each), even tripling reviewer cost to make ratings careful stays trivial against autonomy and pricing decisions.

### Failure drill: the new metric gets gamed instead

Pre-mortem: quality-adjusted acceptance becomes the target, so teams optimise its inputs — outputs get shorter and vaguer (fewer heavy edits, fewer complaints), reviewers drift lenient under workload, and complex cases get reclassified as routine. Detection thresholds: divergence between raw acceptance and sampled quality exceeding $10$ points (the stated audit trigger); inter-rater agreement falling below the programme's floor for two consecutive weeks; segment mix shifting more than $5$ points without a product explanation; median time-to-accept falling while output length rises; complaint-window gaming, such as errors surfacing just after the measurement window closes. Containment: freeze autonomy expansion and any pricing claim resting on the metric, re-blind and re-calibrate reviewers with seeded gold cases, audit segment reclassifications, and extend the downstream-error window to check for displaced complaints. Rollback here means returning to the last trusted measurement configuration — previous rubric, previous segment definitions — and restating the trend, publicly inside the company, so nobody is rewarded for the artefact. The drill's real lesson: every replacement metric needs its own integrity checks from day one, because Goodhart pressure moves, it does not retire.

### 30-60-90 day operating plan

**Days 1-30 (Analytics Lead owns decomposition; Product owns the leadership narrative):** segment, edit-distance, time-to-accept and downstream-outcome cuts published, including the default-button experiment that inflated acceptance. Gate: leadership agrees raw acceptance is diagnostic only, in writing, before targets are touched. **Days 31-60 (QA Operations runs sampled review; Analytics defines quality-adjusted acceptance):** blind weekly review of $400$ stratified outputs with rubrics, agreement tracking and adjudication; headline backfilled for trend; sample size reviewed against the $\pm 4.9$-point precision limit. Gate: agreement at or above the set floor, complex slice reported separately with its wider interval shown. **Days 61-90 (Product and Support Operations jointly; Finance informed on pricing claims):** dashboard and team targets switch to quality-adjusted acceptance plus outcomes, autonomy and pricing decisions re-gated on sampled quality by segment, incentive linkages to raw acceptance explicitly retired and baselines restated. Gate: monthly metric-integrity audit scheduled, divergence trigger at $10$ points wired to an owner, and the team that surfaced the problem credited by name.

### Sources
- NIST AI 600-1, Generative AI Profile: https://doi.org/10.6028/NIST.AI.600-1
- OpenAI Evals cookbook, getting started: https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals

## Rubric (/100)
Acceptance decomposition 30 · bias/default/rubber-stamp diagnosis 20 · triangulated measurement system 30 · incentive/target reset 10 · decision gating 10.

## 60–90 second closing
"Acceptance measures behaviour under defaults and time pressure, not quality. Hypothetically, 78% acceptance hides 92% on routine cases and 45% on complex ones, a third of accepted outputs heavily edited, median accept time under two seconds for long text, and CSAT actually below human-only. I would triangulate: downstream outcomes versus control, weekly blind sampled human review as ground truth, and edit-distance distribution instead of a binary click. Headline becomes quality-adjusted acceptance — lightly edited and no downstream error — which recalculates to about 49%. Targets and autonomy decisions ride on that, never on raw acceptance again."
