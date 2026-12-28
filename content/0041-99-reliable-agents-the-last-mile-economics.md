---
title: 99% reliable agents: the last mile economics
group: AI PM Cases
order: 41
---
# 99% reliable agents: the last mile economics

## Prompt, objective and constraints

Your agent automates invoice processing: read, match to purchase order, code, approve, pay. Each step tests at roughly 99% accuracy, yet end-to-end success disappoints and finance still reviews everything. Leadership asks what it takes to remove the human. You own the roadmap. Objective: explain the reliability maths, decide where human review stays, and price the last mile honestly. Constraints: payment errors are expensive and sometimes irreversible, volumes are 200,000 invoices a month, and auditors require an accountable approver. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- How many steps must all succeed, and are errors independent? I assume five steps with partly correlated failures on messy invoices.
- What does an error cost by type — duplicate payment, wrong coding, late payment? Averages hide the tail.
- What does human review cost and catch today? Reviewers also err, especially when bored by mostly-correct work.
- Which invoices are low-risk enough for straight-through processing? Segmentation is the whole game.

## Structure

1. Compound step reliability into end-to-end success. 2. Segment by value and risk; automate the safe slice fully. 3. Put humans where expected error cost exceeds review cost. 4. Buy reliability with verification and reversibility, not only better models.

## Model solution

The maths first: five steps at 99% each, if independent, give 0.99^5 ≈ 95.1% end-to-end success. At 200,000 invoices a month, that is roughly 9,800 failures monthly — not a rounding error. Worse, failures correlate: a badly scanned invoice hurts reading, matching and coding together, so the tail is fatter than the independence assumption. And step accuracy measured on clean test sets overstates messy production reality.

Segment instead of chasing uniform perfection. Hypothetical mix: 70% of invoices are low-value, known supplier, exact PO match; 20% medium; 10% high-value or anomalous. Straight-through process the 70% with deterministic checks (duplicate detection, bank-detail change alerts, tolerance limits) and post-hoc sampling. Route the 20% to human review of agent-prepared work — reviewer confirms rather than creates, cutting handle time from 6 minutes to 90 seconds. Keep the 10% human-led with agent assistance.

Price the last mile. Hypothetical: average invoice $2,400; a payment error costs $180 in recovery, rework and supplier friction (excluding rare fraud). For the low-risk slice, error rate after checks is 0.4%, so expected error cost is 0.004 × $180 = $0.72 per invoice, versus $4.50 to review each one. Automation wins clearly. For high-value invoices averaging $38,000 with error cost $2,600 and error rate 2.5%, expected cost is $65 per invoice versus $9 review — humans win clearly. The crossover, not a reliability slogan, decides each segment. Pushing step accuracy from 99% to 99.9% across the board might cost a year of model work; verification layers — independent re-extraction, rule checks, supplier confirmation for bank changes — buy most of the risk reduction in a quarter.

Design for reversibility and audit: payment holds above thresholds, dual approval for bank-detail changes, every agent action logged with inputs and confidence, and a daily exception queue owned by a named finance lead. Report straight-through rate, error cost per 1,000 invoices and reviewer catch rate together; any one alone misleads.

## Sensitivity — what would change the decision

Sensitivity check: the segmentation boundary moves with error cost. If supplier relationships are fragile and an error costs $600 rather than $180, the medium segment stays human-reviewed longer; if payment rails make reversal cheap and instant, straight-through expands. Recompute expected error cost quarterly from actual incident data, not launch assumptions, and move segments deliberately. I would also track near-misses caught by deterministic checks — a rising catch rate signals upstream data decay that step-accuracy metrics will miss until errors escape.

## Diagram

```text
[Invoice] --> [Step1 read] --> [Step2 match] --> [Step3 code]
              --> [Step4 approve] --> [Step5 pay]
                        |
              [End-to-end success = product of step rates]
                        |
        +---------------+---------------+----------------+
        | low value,    | medium        | high value /
        | known supplier|               | anomalous
        v               v               v
 [Straight-through  [Human review]  [Human decides;
  + sampling]                        verification layers]
                        |
        [Expected error cost vs review cost decides segment]
```

## Two alternates — when each wins

**Full automation with insurance-style reserves.** Wins on unit cost at huge volume for tiny invoices; loses when errors are irreversible or auditors demand an accountable human. Viable for micro-payments, not supplier payments. **Human review of everything, agent as preparer.** Wins on control and audit comfort; loses most of the savings and breeds rubber-stamping. Choose during the first quarter while error rates are unproven, then segment.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× volume, exception-queue staffing and supplier-master data quality break before model capacity; invest in duplicate detection and bank-change verification as shared services. Deployment: document AI via Textract/Bedrock, Document AI/Vertex, or Azure Document Intelligence; workflow on Step Functions, Workflows or Durable Functions; payments behind IAM/service-account/managed-identity scoped credentials with immutable action logs in S3/GCS/Blob for auditors.

## Traps

- Quoting per-step accuracy as if it were end-to-end success.
- Removing reviewers whose catch rate you never measured, then discovering errors via suppliers.
- Treating all invoices alike; the safe 70% subsidises caution about the dangerous 10%.
- Chasing model accuracy while deterministic checks would catch the expensive errors today.

## Follow-ups with model answers

**Reviewers approve 99.8% of agent work. Are they adding value?** Test with seeded errors: if reviewers catch under half of planted mistakes, review is theatre — redesign the queue to show only genuine uncertainty, or automate with sampling.

**A duplicate payment slips through. Systemic fix?** Duplicate detection on supplier+amount+date fuzzy keys, payment-run reconciliation before release, and a post-incident review that adds a regression test, not just an apology.

**When can the medium segment go straight-through?** When measured error cost per invoice, over a full quarter including month-end messiness, sits comfortably below review cost with margin for drift.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: compounding and the crossover rate

End-to-end success across five steps at per-step accuracy $a$ is $a^5$, and small per-step changes move monthly failures at 200,000 invoices sharply:

$$
\text{failures} = 200{,}000 \times (1-a^5).
$$

At $a=99\%$, success is $95.1\%$ and failures are about 9,800 monthly. At $a=98\%$, success falls to $0.98^5\approx 90.4\%$, or roughly 19,200 failures — one point of step accuracy doubles the exception queue. At $a=99.5\%$, failures drop to about 4,950; at $a=99.9\%$, to roughly 1,000. Correlation makes this worse on messy invoices, because one bad scan degrades reading, matching and coding together, so planning staffing on the independence figure understates month-end peaks.

Segment decisions flip at the crossover error rate $p^*$, where expected error cost equals review cost: $p^*=\text{review cost}/\text{error cost}$. For the low-risk slice, $p^*=4.50/180=2.5\%$, and the measured $0.4\%$ error rate sits far below it; straight-through processing of 140,000 invoices saves $(4.50-0.72)\times 140{,}000=\text{USD }529{,}200$ monthly versus reviewing each one. If error cost rises to USD 600 through fragile supplier relationships, $p^*$ falls to $4.50/600=0.75\%$; the low-risk slice at $0.4\%$ still automates, but a medium segment erring at $1\%$ flips back to human review. For high-value invoices, $p^*=9/2{,}600\approx 0.35\%$, far below the $2.5\%$ error rate, so human leadership is not close. Reviewer quality is the hidden variable: if reviewers catch only half of errors, effective error cost after review is $0.5 \times p \times \text{error cost}$, and review must be compared on that basis; a rubber-stamp queue costing USD 4.50 while halving a USD 0.72 expected loss destroys value. Seeded-error tests therefore belong in the economics, not just in quality assurance. Sampling the straight-through slice has similar arithmetic: auditing $2\%$ of 140,000 invoices means 2,800 checks monthly, and at the $0.4\%$ error rate that sample should surface about eleven errors, enough to estimate drift before suppliers report it, provided the sample is stratified by supplier and value rather than drawn from the cleanest traffic.

### Failure drill: duplicate payment and bank-detail fraud

Pre-mortem: a supplier resubmits an invoice with a new invoice number, and separately a spoofed email changes bank details; the agent pays twice, once to the wrong account, inside the straight-through slice. Detection thresholds: duplicate-detection catch rate rising above $0.5\%$ of invoices, any bank-detail change without out-of-band confirmation, payment-run reconciliation variance above USD 10,000, or exception queue ageing beyond 48 hours. Containment: freeze the payment run, place holds on all payments to affected suppliers, and require dual approval for every bank-detail change until cleared; the Finance Operations lead owns the freeze, Treasury owns bank recall attempts. Rollback means moving the affected supplier cohort — and any segment sharing the failure pattern — back to human review, adding fuzzy duplicate keys on supplier, amount and date as a regression test, and restoring straight-through status only after a full month, including month-end, with error cost per 1,000 invoices back below the segment threshold.

### 30-60-90 day operating plan

Days 1-30, AI PM with AP Manager: instrument per-step and end-to-end accuracy on production invoices, measure reviewer catch rate with seeded errors, and cost errors by type; gate is a trusted baseline for the 70/20/10 mix. Days 31-60, Finance Operations and Controls: launch straight-through processing for the low-risk slice behind duplicate, tolerance and bank-change checks, with post-hoc sampling; gate is measured error rate below $1\%$ and expected error cost below half the review cost. Days 61-90, Treasury and Internal Audit: review exception ageing, near-miss catch rates and audit-log completeness, then decide whether any medium-segment cohort crosses to straight-through; gate is a full quarter, including month-end messiness, below the crossover rate with margin for drift. Segments move only on measured incident economics, recomputed quarterly.

### Sources

- Google SRE Workbook, Error Budget Policy: https://sre.google/workbook/error-budget-policy/
- Google SRE Book, Service Best Practices: https://sre.google/sre-book/service-best-practices/

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Reliability maths | Step accuracy compounded, correlation and tail acknowledged |
| Segmentation | Straight-through, review and human-led slices by expected error cost |
| Verification | Deterministic checks and reversibility bought before model perfection |
| Auditability | Action logs, dual approval for bank changes, named exception owner |

## 60–90 second closing

Ninety-nine percent per step sounds excellent and still fails one invoice in twenty end-to-end. So I would not chase uniform perfection; I would segment. The low-risk seventy percent goes straight-through behind deterministic checks, because expected error cost of about seventy cents beats four-fifty of review. High-value invoices stay human-led, because sixty-five dollars of expected error beats nine dollars of review. Verification and reversibility buy reliability faster than model gains, and every action stays auditable. The last mile is an economics problem wearing a reliability costume — price it segment by segment.
