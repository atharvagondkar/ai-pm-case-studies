---
title: Should AI email drafts auto-send?
group: AI PM Cases
order: 7
---
# Should AI email drafts auto-send?

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your product drafts email replies; users accept 68% with minor edits. Leadership asks: why not auto-send the confident ones and save even more time? Objective: decide an autonomy policy that captures time savings without a trust-destroying incident. Constraints: emails are irreversible and attributable to the user, some contain commitments (price, dates, legal), users vary from support agents to executives.

## Clarifying questions
- Which email categories: internal, customer support, sales, executive/external?
- What error rate do accepted drafts contain today — factual, tone, commitment?
- Who bears liability for a wrong auto-sent promise?
- Can auto-send be scoped by sender, recipient, and topic, with undo windows?
- What time is actually saved vs one-click approve?

## Structure
1. Classify emails by stakes × reversibility × verifiability.
2. Quantify time saved vs expected incident cost per category.
3. Design graduated autonomy with explicit user opt-in per category.
4. Monitoring and instant revocation.

## Model solution
The key insight: acceptance rate measures drafts users *reviewed and fixed*; it says nothing about errors in drafts they would not have caught, and auto-send removes the reviewer who created that 68% statistic. Hypothetical audit of 1,000 accepted drafts: 4% contained a factual slip the user corrected, 1.5% a wrong commitment (date/price), 6% tone adjustments. Auto-sending that stream sends ~55 flawed emails per 1,000, including 15 false commitments.

Time maths: review-and-approve takes ~20 seconds; auto-send saves that. At 30 drafts/day, saving is 10 minutes/day/user. Value at $40/hour loaded ≈ $6.70/day. Incident cost: one false price commitment can cost hundreds to thousands in concessions plus trust; if probability is 1.5% per email and average cost $300, expected cost is $4.50/email — $135/day at 30 emails. Auto-send for commitment-bearing mail is wildly negative. For low-stakes categories the maths flips.

Graduated autonomy policy:
- **Tier 0 — never auto-send:** external commitments, pricing, legal, HR, apologies for failures, first contact with a new recipient.
- **Tier 1 — one-click approve (default):** most customer/sales mail; draft pre-filled, send button prominent, edits tracked.
- **Tier 2 — auto-send with 60-second undo and daily digest:** only user-opted-in categories with proven quality, e.g. meeting confirmations, document acknowledgements, internal status replies with no numbers. Requirements: category eval error <0.2%, no detected commitments/numbers/named dates, recipient previously emailed.
- **Tier 3 — full auto-send:** maybe never for person-attributed mail; reserve for clearly-labelled system notifications.

Earn autonomy per user-category: after 50 consecutive approvals with zero substantive edits in a Tier-2-eligible category, *offer* auto-send; any incident or substantive edit resets the counter. Show users a weekly digest of what was auto-sent; transparency sustains consent. Kill switch per category and global, effective immediately.

Hypothetical outcome: 25% of volume qualifies for Tier 2, saving ~2.5 min/day/user with expected incident cost near zero; Tier 1 keeps the trust and most of the time saving (drafting was the slow part, not clicking send).

## Diagram

```text
[AI email draft] --> [Classify: stakes x reversibility x verifiability]
                              |
        +---------------------+----------------------+
        | low stakes          | commitment-bearing   | sensitive
        v                     v                      v
 [Auto-send, opt-in,   [Human approve;        [Human writes;
  undo window]          price/date flags]      AI assists only]
        |                     |
        +----------+----------+
                   v
        [Audit log + incident monitor] --> [Revoke category instantly]
```

## Two alternates, and when each wins
- **Auto-send everything above a confidence threshold.** Wins only if confidence is calibrated per category and stakes are uniformly low (e.g. internal IT ticket replies); loses catastrophically on the first screenshot of a false commitment.
- **Never auto-send anything.** Wins in regulated or executive contexts and as a trust brand; loses some efficiency and may cede power users to competitors — mitigated by excellent one-click flow.

## Metrics and guardrails
Substantive-edit rate by category, auto-send incident rate, undo usage, digest open rate, opt-out rate, complaints referencing auto-sent mail. Guardrails: commitment/number detector blocks Tier 2, any Tier-2 incident pauses that category pending review.

## Scaling and deployment — AWS / GCP / Azure
Commitment detection and category classification run as small fast models; drafting on larger model. Bedrock/Vertex/Azure OpenAI equivalent; the audit log (draft, model version, detectors fired, undo window) is the product requirement — store immutably, e.g. S3 Object Lock, Cloud Storage retention, Azure Blob immutable storage.

## Traps
- Using reviewed acceptance rate to justify removing review.
- Treating model confidence as calibrated probability.
- Averaging stakes across categories; one legal email outweighs 500 confirmations.
- Opt-in buried in settings; consent must be per category and revocable.
- No digest — users discover auto-sends from recipients, not from you.

## Follow-ups, with answers
**Competitor auto-sends and markets speed.** Compete on trusted speed: one-click approve, batch approve for low-stakes; let their incident be your sales asset.
**Power users demand full auto.** Offer Tier 2 expansion with explicit risk acknowledgement for their own mailbox, still excluding commitment detection hits.
**Detector misses a commitment.** Incident process: pause category, notify affected users with the sent text, offer correction draft, add case to eval before re-enabling.
**Exec sponsor wants it for their inbox.** Their mail is highest stakes; propose chief-of-staff approve queue instead.

## Rollout and decision timeline
Phase 1 (weeks 1–3): category classification and commitment detection run in shadow on drafts, measuring detector precision/recall against human labels; no behaviour change yet. Phase 2: one-click approve becomes the polished default everywhere, with edit tracking by category to identify Tier-2 candidates from real data rather than opinions. Phase 3: invite opt-in users whose categories show fifty clean approvals; auto-send with undo and digest for meeting confirmations and acknowledgements only, capped at 5% of volume. Gate to expand categories: incident rate zero in pilot, undo rate under 2%, digest open rate above 40% proving users actually monitor. Sensitivity: if commitment detector recall is under 99% on labelled data, Tier 2 does not launch at all — the expected-value maths depends on that detector. Any incident pauses the category automatically and triggers user notification with the sent text; trust recovery is designed before it is needed.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: when does auto-send flip?

The case values review at 20 seconds and USD 40 per loaded hour, so the gross saving from removing review is $v=\frac{20}{3600}\times 40=\text{USD }0.222$ per email, or $\text{USD }6.67$ across 30 drafts a day. Auto-send only wins when $p \times c < v$, where $p$ is the flawed-send probability and $c$ is the average incident cost. The break-even error rate is therefore:

$$
p^{*}=\frac{v}{c}=\frac{0.222}{c}
$$

For commitment-bearing mail at $c=\text{USD }300$, $p^{*}=0.074\%$. The audited wrong-commitment rate is $1.5\%$, roughly twenty times too high, giving expected incident cost $0.015\times300=\text{USD }4.50$ per email and a net of about $-\text{USD }4.28$ per email, or $-\text{USD }128$ per user-day before counting the smaller factual slips. Scenario two is a genuinely low-stakes acknowledgement: if $p=0.2\%$ and $c=\text{USD }5$ for a corrected confirmation, expected cost is $\text{USD }0.01$ and the net is $+\text{USD }0.212$ per email, so Tier 2 wins comfortably. Scenario three sits near the flip point: an internal status reply with $p=0.5\%$ and $c=\text{USD }50$ in rework costs $\text{USD }0.25$ in expectation, slightly more than the $\text{USD }0.222$ saved, so one-click approval should stay. Sensitivity to labour cost does not rescue commitments: even at USD 100 per hour, $v=\text{USD }0.556$ and $p^{*}$ at $c=\text{USD }300$ is only $0.185\%$, still far below $1.5\%$. If review actually takes 60 seconds for executives, $v$ triples to $\text{USD }0.667$, yet the commitment stream still loses about $\text{USD }3.83$ per email. Conversely, the Tier 2 slice in the case, 25% of 30 drafts, saves $7.5\times20=150$ seconds, matching the stated 2.5 minutes a day, and only needs its incident cost kept below $\text{USD }1.67$ per user-day to stay positive. The recommendation flips by category, never by a global confidence score.

### Failure drill: the waived-fee email

Pre-mortem: a support user has earned Tier 2 for acknowledgements, but a draft saying "we will waive the fee and confirm by Friday" is misclassified as a document acknowledgement, the commitment detector misses the implied promise, and the 60-second undo expires while the user is in a meeting. Detection must not wait for the recipient's reply. Signals are detector-score distribution drift, any Tier 2 send containing numerals, currency words, dates or promise verbs in post-send scanning, undo rate above 2%, digest open rate below 40%, opt-outs above 1% of enrolled users in a week, and complaints tagged to auto-sent mail. The hard threshold is one confirmed commitment incident: the category pauses automatically, the kill switch revokes Tier 2 for that category for all users, and affected senders receive the exact sent text plus a correction draft within one business hour. Containment then freezes new Tier 2 enrolments, replays the last 30 days of auto-sends through the improved detector to find siblings, and requires the incident example, plus near-miss paraphrases, to pass the category eval before re-enabling. Rollback is to Tier 1 one-click approval, which preserves drafting value while review is restored; re-launch needs detector recall at least 99% on labelled commitments and a fresh 50-clean-approval streak per user-category.

### 30-60-90 day operating plan

Days 0-30, owner Product Manager with ML Engineering: run classification and commitment detection in shadow, label at least 1,000 drafts per candidate category, and gate on detector recall $\geq 99\%$ and category error below $0.2\%$; no user sees auto-send. Days 31-60, owner Trust and Safety with Support Operations: pilot Tier 2 with opted-in users only, capped at 5% of volume, measuring incident rate, undo rate under 2%, digest opens above 40%, and substantive-edit rate in Tier 1 as the counterfactual. Days 61-90, owner Product Manager with Customer Success: expand only categories with zero commitment incidents and stable opt-outs, publish a weekly transparency report to enrolled users, and review whether the 25% eligible-volume assumption held. Any gate failure returns that category to one-click approval rather than lowering the threshold.

### Sources
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/

## Rubric (/100)
Stakes classification 25 · expected-value maths 25 · graduated autonomy design 25 · consent/transparency/revocation 15 · monitoring and incident plan 10.

## 60–90 second closing
"Acceptance rate is the wrong evidence: it exists because a human reviewed and fixed drafts. Hypothetically, 1.5% of accepted drafts had a wrong commitment corrected by the user; auto-sending converts that into false promises costing far more than the twenty seconds saved per email. So autonomy graduates by stakes: commitments, pricing, legal and apologies never auto-send; most mail gets one-click approve; only proven low-stakes categories like meeting confirmations can auto-send, after fifty clean approvals, with a sixty-second undo and a daily digest. That captures the safe quarter of volume, keeps trust intact, and any incident pauses the category automatically."
