---
title: Showing uncertainty without killing usefulness
group: AI PM Cases
order: 23
---
# Showing uncertainty without killing usefulness

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your AI assistant answers questions over company/customer data; it is sometimes wrong with total confidence. Objective: communicate uncertainty so users verify when it matters, without hedging everything into uselessness. Constraints: users skim, confidence scores from models are poorly calibrated, stakes vary from trivia to financial/medical decisions.

## Clarifying questions
- Which answer types and stakes; what does a wrong answer cost per type?
- How calibrated is any confidence signal we can compute (retrieval score, agreement, verifier)?
- User expertise: can they verify, and how long does verification take?
- What actions follow answers: read-only, send, spend, decide?
- Regulatory disclosure requirements?

## Structure
1. Tier answers by stakes and verifiability.
2. Build a real confidence signal; calibrate it.
3. UX patterns per tier: citations, ranges, abstention, verification prompts.
4. Measure trust calibration: do users check when they should?

## Model solution
Uncertainty display fails two ways: false confidence (harm) and uniform hedging (users ignore it, usefulness dies). The fix is selective, evidence-based signalling tied to stakes.

Confidence signal construction: combine retrieval quality (top source score, agreement among sources), self-consistency (sample multiple answers, measure agreement), and verifier checks (citations support claims?). Calibrate on labelled data: hypothetically, when signal says "high", accuracy is 96%; "medium" 84%; "low" 61%. Only display tiers you have measured; a raw model probability of 0.87 is theatre.

UX by tier:
- **High confidence, low stakes:** direct answer with citations; no friction.
- **Medium or high stakes:** answer with sources highlighted, key assumptions stated, and the specific thing to verify ("based on Q3 pricing doc; confirm discount still applies").
- **Low confidence:** abstain gracefully — "I found conflicting sources" showing both, or ask clarifying question, or route to human. Abstention is a feature; measure it as success when correct.
- **Numbers/dates/commitments:** always show source excerpt; never present derived numbers without showing inputs.

Language patterns: replace vague hedges ("might possibly") with concrete provenance ("According to the March policy doc…", "Two sources disagree: X says…, Y says…"). Show freshness ("updated 3 days ago"). For forecasts, show ranges with drivers, not point estimates.

Hypothetical impact target: in user testing, verification behaviour on medium/low tiers rises from 15% to 55% of cases, while task completion time on high-confidence answers is unchanged; wrong-answer action rate falls 40%. Measure trust calibration directly: fraction of wrong answers users acted on without checking, by tier.

Design details: uncertainty indicator adjacent to claim, not buried in footer; colour plus text (never colour alone); consistent tiers across product so users learn the system; explanations on demand ("why am I seeing this?").

## Diagram

```text
[Question] --> [Confidence signal + stakes tier]
                        |
        +---------------+---------------+----------------+
        | high conf.    | medium        | low / high stakes
        v               v               v
 [Direct answer]  [Answer + citations [Abstain or verify-first
                   + what to check]    prompt; show range]
        |               |               |
        +---------------+---------------+
                        v
        [Trust calibration: do users check when they should?]
```

## Two alternates, and when each wins
- **Show numeric confidence everywhere.** Wins for expert users with calibrated models (e.g. forecasting tools); loses for general users who misread 80% as certainty.
- **No uncertainty UI; improve accuracy only.** Wins if accuracy is uniformly >99%; loses everywhere else — errors remain, now with borrowed confidence.

## Metrics and guardrails
Calibration curve (stated tier vs actual accuracy), user verification rate by tier, wrong-action rate, abstention rate and correctness, task completion time, trust survey. Guardrail: high-tier accuracy must stay ≥95% or tier thresholds tighten automatically.

## Scaling and deployment — AWS / GCP / Azure
Self-consistency sampling multiplies inference cost; apply selectively to high-stakes answers. Verifier models and citation checking run on Bedrock/Vertex/Azure OpenAI; log confidence signals with outcomes to recalibrate monthly as models/data change.

## Traps
- Displaying uncalibrated model probabilities as percentages.
- Hedging every sentence until users tune out.
- Uncertainty in footer while answer looks certain.
- Abstaining so often the product feels broken; tune by stakes.
- Colour-only signals; accessibility and learning fail.

## Follow-ups, with answers
**Users ignore warnings.** Make verification one-click (source excerpt inline) and warnings specific; generic warnings train ignoring.
**Accuracy improves; can we drop tiers?** Keep tiers, thresholds recalibrate; high tier grows, friction shrinks naturally.
**Sales wants confident demo.** Demo on high-confidence slice honestly; enterprise buyers trust calibrated systems more in evaluation.
**Low-confidence answers still demanded.** Provide best-effort answer clearly labelled with conflicting sources — user chooses risk knowingly.

## Rollout and decision timeline
Weeks 1–3: build confidence signal and calibration dataset from labelled answers; publish the calibration curve internally so tiers mean something before any UI ships. Weeks 4–6: UX prototype testing with target users on high-stakes tasks, measuring verification behaviour and completion time by tier; iterate language until warnings are specific enough to act on. Launch to 10% with trust-calibration instrumentation: verification rate, wrong-action rate, abstention correctness. Gate: high-tier accuracy at or above 95%, verification on medium/low tiers materially up, task time on high tier unchanged. Sensitivity: if calibration is poor — stated tiers do not match accuracy — do not ship tiers at all; show provenance and sources only until signal quality improves. Monthly recalibration as models and data change, with automatic threshold tightening if high-tier accuracy slips.

Accessibility and language matter in uncertainty design: tiers must not rely on colour alone, wording should survive translation without becoming either alarmist or dismissive, and screen-reader order should present provenance before or alongside the claim, not after it. Test with non-native speakers and domain novices specifically, because calibrated signalling that only experts interpret correctly widens the gap between confident and cautious users. Uncertainty UX is part of the product's safety case, and should be reviewed like one.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the case numbers

Calibrated tiers let us price errors instead of arguing about wording. High means $96\%$ accurate, medium $84\%$, low $61\%$. Suppose a hypothetical mix of 1,000 answers splits 700 high, 200 medium, and 100 low. Expected wrong answers are $700 \times 0.04 = 28$, $200 \times 0.16 = 32$, and $100 \times 0.39 = 39$, totalling 99. The smallest tier contributes the most errors, which is why abstention there buys disproportionate safety. If high-tier accuracy slips to $92\%$, breaching the $95\%$ guardrail, high-tier errors double to 56 and total errors rise to 127; tightening thresholds to move borderline answers into medium is then worth real friction.

Verification behaviour converts accuracy into acted-on harm. If users check $55\%$ of medium and low answers and checking catches the error, unverified wrong answers from those tiers fall from $71 \times 0.85 \approx 60$ at the old $15\%$ verification rate to $71 \times 0.45 \approx 32$, roughly the targeted $40\%$ reduction once high-tier errors are included. The abstention break-even depends on stakes:

$$
\text{abstain if } P(\text{wrong}) \times C_{\text{error}} > C_{\text{delay}}
$$

For a low-tier answer, $P(\text{wrong}) = 0.39$, so abstention wins whenever error cost exceeds about $1 / 0.39 \approx 2.6$ times the delay cost; for high tier, error cost must exceed $25$ times delay cost before friction pays. Scenarios: if low-tier share grows from $10\%$ to $30\%$ because source quality decays, expected errors jump even with unchanged tier accuracy, signalling a retrieval problem rather than a UX problem. If verification rises only to $30\%$ instead of $55\%$, unverified medium/low errors stay near 50 per 1,000 and the design, not the model, needs another iteration. Recommendation flips to provenance-only display, with no tiers, if measured tier accuracy diverges from stated tiers by more than five points on fresh labelled data.

### Failure drill: confident, cited, and wrong

Pre-mortem: a pricing answer carries a high-confidence label and a citation, but the cited March policy was superseded in June; a sales user quotes the stale discount to a customer, and screenshots circulate internally. Detection thresholds: high-tier accuracy below $95\%$ on weekly labelled samples, citation-support failures above $2\%$ in verifier checks, freshness lag beyond policy age limits, or verification rate on medium tier falling back under $30\%$. The Assistant PM immediately tightens high-tier thresholds and forces source-excerpt display for numbers and dates; the Retrieval Lead audits stale-document ranking. Containment includes banner-correcting affected answer patterns, notifying users who received the stale figure where logs allow, and demoting superseded documents. Rollback restores previous thresholds only after recalibration on fresh labels shows high tier back at or above $95\%$ for two consecutive evaluations, with the incident cases added permanently to the calibration set. Product analytics separately reports how often users override or ignore the corrected tier, since a technically recalibrated signal that nobody acts on has not actually restored trust in practice.

### 30-60-90 day operating plan

Days 0-30, AI PM with Data Science: build the confidence signal and labelled calibration set, publish the calibration curve internally; gate is tier accuracy within three points of stated values. Days 31-60, Design Lead with User Research: prototype tier UX, test verification behaviour and completion time by stakes; gates are medium/low verification materially above the $15\%$ baseline and high-tier task time unchanged. Days 61-90, Assistant PM with Support: launch to $10\%$, instrument wrong-action rate and abstention correctness, and begin monthly recalibration; gates are high-tier accuracy at or above $95\%$, verification approaching $55\%$ on risky tiers, and accessibility checks passing with text-plus-colour signalling.

### Sources
- [WCAG standards and guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [NIST AI 600-1, Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

## Rubric (/100)
Stakes tiering 20 · calibrated confidence signal 30 · UX patterns per tier 25 · trust-calibration measurement 15 · cost/latency handling 10.

## 60–90 second closing
"Uncertainty should be selective and earned. I would build a confidence signal from retrieval quality, source agreement and verifier checks, then calibrate it on labelled data so 'high' actually means about 96% accurate. High-confidence, low-stakes answers stay direct with citations; medium tier shows assumptions and the exact thing to verify; low tier abstains or shows conflicting sources instead of guessing. Numbers always show their source. Success is trust calibration: users verify when they should — hypothetically verification on risky answers rising from 15 to 55% — while fast answers stay fast. Uniform hedging and fake percentages both destroy trust; measured tiers build it."
