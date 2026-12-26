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

## Rubric (/100)
Stakes classification 25 · expected-value maths 25 · graduated autonomy design 25 · consent/transparency/revocation 15 · monitoring and incident plan 10.

## 60–90 second closing
"Acceptance rate is the wrong evidence: it exists because a human reviewed and fixed drafts. Hypothetically, 1.5% of accepted drafts had a wrong commitment corrected by the user; auto-sending converts that into false promises costing far more than the twenty seconds saved per email. So autonomy graduates by stakes: commitments, pricing, legal and apologies never auto-send; most mail gets one-click approve; only proven low-stakes categories like meeting confirmations can auto-send, after fifty clean approvals, with a sixty-second undo and a daily digest. That captures the safe quarter of volume, keeps trust intact, and any incident pauses the category automatically."
