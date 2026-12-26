---
title: Automating accounts payable with an agent
group: AI PM Cases
order: 17
---
# Automating accounts payable with an agent

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Automate accounts payable with an AI agent: invoice intake, matching to purchase orders, approval routing, payment scheduling. Objective: cut cost per invoice and cycle time without increasing erroneous or fraudulent payments. Constraints: financial controls and audit requirements, supplier diversity (PDFs, portals, email), segregation of duties, month-end peaks.

## Clarifying questions
- Invoice volume, formats, languages, and current cost/cycle time?
- Match types: 2-way/3-way match, tolerance thresholds, exception rate today?
- Fraud history: duplicate payments, bank-detail change scams?
- ERP landscape and approval policies by amount/department?
- What must remain human for control/audit reasons?

## Structure
1. Map invoice lifecycle and exception taxonomy.
2. Automate straight-through path; route exceptions by risk.
3. Controls: duplicates, bank changes, segregation, audit trail.
4. Pilot by supplier segment with finance-owned gates.

## Model solution
Hypothetical baseline: 80,000 invoices/month, cost $7.50/invoice fully loaded, cycle time 9 days, exception rate 32%, duplicate payment rate 0.4% (320 invoices, average $1,800 → $576k/month at risk, most recovered slowly). Target: straight-through processing (STP) 70%, cost $2.20/invoice, cycle 2 days, duplicates near zero.

Agent design by stage:
- **Intake/extraction:** email/portal/PDF ingestion; OCR + LLM extraction of vendor, amounts, tax, PO number, line items; confidence per field; supplier master matching with fuzzy logic.
- **Validation:** arithmetic checks, tax rules by jurisdiction, PO/goods-receipt 3-way match within tolerances (hypothetical ±2% or $25), duplicate detection on vendor+amount+date+invoice number variants.
- **Risk screening:** bank-detail changes flagged and verified out-of-band (callback to known number) — the classic invoice-fraud vector; new supplier + large amount + urgency language escalates.
- **Approval routing:** policy engine by amount/cost centre; approvers get one-click approve with exception summary, not raw PDFs.
- **Payment scheduling:** optimise for due dates and early-payment discounts; agent proposes, treasury rules dispose.

Autonomy tiers: auto-approve only matched, low-risk invoices under threshold (hypothetical $5,000, known supplier, clean history); human approval above threshold or any exception; never auto-approve bank changes. Every decision logs extracted fields, confidences, rules fired, approver — auditors get a trail, not a shrug.

Economics (hypothetical): STP 70% saves (7.50−2.20) × 80,000 ≈ $424k/month at full run; early-payment discounts captured on 10% of spend at 1% ≈ meaningful extra; duplicate prevention protects ~$500k/month exposure. Pilot: top 50 suppliers (60% volume, cleanest formats) for 6 weeks; gates: extraction field accuracy ≥99% on amounts, STP ≥60% in pilot, zero erroneous payments, auditor sign-off on trail.

## Diagram

```text
[Invoice: email/portal/PDF] --> [OCR + LLM extraction, field confidence]
                                        |
                              [Validation: arithmetic, tax,
                               3-way PO match, duplicates]
                                        |
                    +-------------------+-------------------+
                    | clean, low-risk   | exception / bank change
                    v                   v
             [Auto-approve STP]  [Human approval; out-of-band
                                  callback for bank details]
                    |                   |
                    +---------+---------+
                              v
                    [Payment scheduling + audit trail]
```

## Two alternates, and when each wins
- **Rules + OCR only, no agent.** Wins if invoices are highly standardised and exceptions rare; loses on format diversity and exception reasoning.
- **Outsource AP to a BPO.** Wins for speed without building; loses data, control, and margin, and fraud controls vary.

## Metrics and guardrails
STP rate, cost per invoice, cycle time, exception rate by type, duplicate payments, erroneous payment rate (zero tolerance), discount capture, supplier query volume. Guardrails: bank-change verification, segregation of duties, audit-trail completeness.

## Scaling and deployment — AWS / GCP / Azure
Document AI plus LLM: AWS Textract + Bedrock, GCP Document AI + Vertex AI, Azure Document Intelligence + Azure OpenAI; ERP integration (SAP/Oracle/NetSuite) and identity/approval workflow matter more. Financial data: encryption, region pinning, retention per audit law.

## Traps
- Optimising STP rate by loosening tolerances into error/fraud.
- Auto-approving bank-detail changes — the fraud door.
- Extraction accuracy averaged; amount fields need near-perfection.
- No supplier onboarding to structured formats (e-invoicing) long term.
- Auditors consulted after build, not before.

## Follow-ups, with answers
**Finance fears loss of control.** Autonomy tiers, thresholds, full audit trail, pilot gates owned by Finance; agent proposes, policy disposes.
**Supplier sends handwritten invoice.** Low-confidence extraction routes to human with pre-filled fields; still faster than today.
**Duplicate with different invoice number.** Fuzzy matching on amount/date/vendor/bank account catches variants; flag for review.
**Month-end peak 3× volume.** Elastic processing, priority queue by due date, approver nudges; STP path has no human bottleneck.

## Rollout and decision timeline
Month 1: exception taxonomy from current AP data, supplier master cleanup, and control design reviewed by Finance and auditors before build. Months 2–3: pilot top 50 suppliers with extraction, matching, and approval routing; human approval on everything while accuracy is measured, then autonomy tiers enabled category by category. Gate: amount-field accuracy at or above 99%, STP at or above 60% in pilot, zero erroneous payments, audit trail signed off. Months 4–6: expand supplier waves, push structured e-invoicing for top suppliers, and capture early-payment discounts where treasury policy allows. Sensitivity: if exception rate is driven by missing purchase orders rather than invoice formats, the fix is procurement discipline upstream, and agent scope must include PO-compliance nudges. Supplier communication is part of rollout; confused suppliers sending duplicates can erase automation gains.

A final sensitivity worth stating: if straight-through processing reaches only 50% instead of 70%, savings fall to roughly $300k a month at hypothetical volumes — still compelling, but approver capacity and exception-team staffing must be planned for that case, not the optimistic one. Conversely, if extraction accuracy on amounts cannot reach 99% for a supplier segment, that segment stays human-reviewed however attractive its volume looks; one erroneous payment erases months of per-invoice savings and, worse, finance trust in the programme. The pilot therefore reports STP and accuracy jointly by supplier, never as blended averages.

## Rubric (/100)
Lifecycle/exception mapping 20 · autonomy tiers and controls 30 · fraud prevention 20 · quantified economics 15 · pilot gates with Finance/audit 15.

## 60–90 second closing
"Automate the straight-through path, humanise the exceptions, and never automate trust changes. Hypothetically, 80,000 invoices a month at $7.50 each: extraction with per-field confidence, three-way matching within tolerance, duplicate detection, and policy-based approval routing gets straight-through processing to 70% and cost near $2.20 — about $424k a month saved. Auto-approval only for matched, known-supplier invoices under threshold; bank-detail changes always verified out-of-band, because that is where invoice fraud lives. Pilot on the top fifty suppliers with Finance-owned gates: 99% amount accuracy, zero erroneous payments, auditor-approved trail. Then scale supplier by supplier."
