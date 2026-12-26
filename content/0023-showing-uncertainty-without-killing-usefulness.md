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

## Rubric (/100)
Stakes tiering 20 · calibrated confidence signal 30 · UX patterns per tier 25 · trust-calibration measurement 15 · cost/latency handling 10.

## 60–90 second closing
"Uncertainty should be selective and earned. I would build a confidence signal from retrieval quality, source agreement and verifier checks, then calibrate it on labelled data so 'high' actually means about 96% accurate. High-confidence, low-stakes answers stay direct with citations; medium tier shows assumptions and the exact thing to verify; low tier abstains or shows conflicting sources instead of guessing. Numbers always show their source. Success is trust calibration: users verify when they should — hypothetically verification on risky answers rising from 15 to 55% — while fast answers stay fast. Uniform hedging and fake percentages both destroy trust; measured tiers build it."
