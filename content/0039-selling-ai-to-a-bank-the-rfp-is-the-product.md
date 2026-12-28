---
title: Selling AI to a bank: the RFP is the product
group: AI PM Cases
order: 39
---
# Selling AI to a bank: the RFP is the product

## Prompt, objective and constraints

You sell an AI document-processing product to banks. A top-20 bank issues an RFP: 400 questions on security, model risk, data residency, audit rights and exit terms; a pilot in a sandbox with synthetic data; procurement wants references you do not yet have. Engineering calls it bureaucracy. You own the deal strategy. Objective: win without promising what the product cannot do, and turn RFP requirements into roadmap assets reusable for the next bank. Constraints: nine-month sales cycle, competitor is an incumbent vendor, and your team is 40 people. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Which requirements are true blockers versus scoring criteria? I assume data residency, audit logging and model-risk documentation are blockers; the rest is points.
- Who inside the bank owns the pain — operations, compliance, or IT? The RFP author and the budget owner are often different people.
- What data may the pilot touch? Synthetic-only pilots prove workflow, not accuracy on real documents.
- What is the contract value and expansion path? A $300k pilot and a $3m platform deal justify different concessions.

## Structure

1. Triage RFP items into blockers, differentiators and noise. 2. Build once for the segment: security evidence, model-risk pack, deployment options. 3. Design a pilot that can actually prove value. 4. Price the compliance burden into the deal.

## Model solution

Treat the RFP as market research the bank wrote for you. Hypothetical triage of 400 questions: 60 blockers (encryption, residency, access control, audit trails, subcontractor list, incident notification), 120 scoring items where evidence quality differentiates, 220 boilerplate answerable from a maintained library. The blockers overlap heavily across banks, so each one built properly — SSO/SAML, customer-managed keys, immutable audit logs, data-residency pinning, a model card with training-data provenance and known limitations — is a segment asset, not deal-specific cost. Assign an owner to the answer library; stale answers lose deals quietly.

The pilot must be designed to succeed measurably. Synthetic data cannot validate extraction accuracy on the bank's real document mess, so negotiate a staged pilot: synthetic for security review, then a limited production slice (one document type, one region, human-in-the-loop on every output) with success criteria signed in advance — hypothetical: ≥97% field-level accuracy on the agreed set, processing time under 4 minutes versus 2 days manual, full audit trail per document. Pre-agreed criteria protect you from 'the pilot felt inconclusive' and protect the bank from vendor theatre.

Economics: hypothetical deal $850k ARR at full rollout, pilot $120k. Compliance build-out attributable to banking — residency, audit, model-risk pack — costs roughly 2 engineer-quarters plus $90k/year in audit and certification. That pays back if it wins this bank or credibly contests the next three; it does not pay back as bespoke work for one logo. So every concession gets the test: would we build this for the segment? If yes, roadmap it; if no, price it as professional services or decline it in writing with a reason. Banks respect a reasoned no more than a desperate yes they will audit later.

Against the incumbent, do not fight on feature count. Win on the wedge: the document type where their accuracy or cycle time visibly fails, a pilot measured in weeks, and references from adjacent regulated industries while bank references build. Contract terms to settle early: audit rights scope, data-use prohibition for training, exit/data-return, and liability caps proportionate to fees — late-stage legal surprises kill more bank deals than product gaps.

## Diagram

```text
[Bank RFP] --> [Triage: blockers | differentiators | noise]
                        |
        [Build once for segment: security evidence, model-risk pack,
         single-tenant / VPC deployment, audit export]
                        |
        [Staged pilot: synthetic --> limited production slice,
         human-in-loop, signed success criteria]
                        |
        [Price compliance burden] --> [Win bank 1, contest banks 2-4]
```

## Two alternates — when each wins

**Partner with an incumbent or systems integrator.** Wins on trust, procurement fast-tracks and existing master agreements; loses margin and direct customer learning. Choose when two RFP cycles stall at vendor-risk review. **Sell to smaller banks and credit unions first.** Wins on faster cycles and reference building; loses on deal size and may not satisfy top-20 reference demands. Often the right sequencing, not a consolation prize.

## Scaling and deployment — AWS / Google Cloud / Azure

Deployment is a sales feature in banking: offer single-tenant or VPC/VNet-isolated deployment in the customer's cloud — AWS PrivateLink with customer-managed KMS keys, Google Cloud VPC-SC with CMEK, Azure Private Link with customer-managed keys in Key Vault — plus region pinning, immutable audit export to the bank's SIEM, and model-version pinning with change notification. Keep the application portable across the three so the bank's cloud choice never becomes your blocker.

## Traps

- Answering 400 questions with marketing prose; bank reviewers score evidence, not adjectives.
- Promising roadmap items as existing features — model-risk teams verify, and trust does not recover.
- A synthetic-data pilot with no path to real documents or signed success criteria.
- Building one bank's bespoke workflow free, then discovering it sells to nobody else.

## Follow-ups with model answers

**Procurement demands unlimited liability. Response?** Counter with caps tied to fees, carve-outs for data breach, and insurance evidence; escalate early with your champion rather than at signature week.

**The bank wants to train on its data exclusively. Accept?** Offer tenant-isolated fine-tuning with clear ownership and deletion terms, priced accordingly; never quietly pool their data into the shared model.

**Security review stalls for months. Move it how?** Give the reviewer a named counterpart, a evidence room with current artefacts, and weekly 30-minute unblock sessions; silence is what stalls, not scrutiny.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: accuracy, win probability and payback

Field-level accuracy hides document-level pain. If a document has $k=40$ extracted fields and each is correct with probability $a$, the chance the whole document is clean is

$$
P(\text{clean document}) = a^{k} = 0.97^{40} \approx 29.5\%.
$$

So the pilot target of $97\%$ field accuracy still sends roughly seven in ten documents to human correction. At $a=99\%$, clean documents rise to $0.99^{40}\approx 67.0\%$; at $a=99.5\%$, to $81.8\%$; reaching $90\%$ clean requires $a=0.9^{1/40}\approx 99.74\%$. The recommendation flips on which metric the bank signs: if operations staffs for exception handling, 97% field accuracy with 4-minute processing may beat 2-day manual handling; if the business case assumes straight-through processing, the same pilot fails and must be re-scoped to fewer, higher-confidence fields or priced with human review included.

Deal economics are equally sensitive. Assume, hypothetically, a loaded engineer-quarter costs USD 60,000, so 2 engineer-quarters plus USD 90,000 annual audit and certification equals USD 210,000 first-year compliance cost, before the USD 120,000 pilot delivery effort. At USD 850,000 ARR and $70\%$ gross margin, annual gross profit is USD 595,000, so winning this bank alone repays the build in about $210{,}000/595{,}000\approx 0.35$ years of gross profit. But expected value depends on win probability $w$: break-even against first-year cost alone is $w^*=210{,}000/595{,}000\approx 35\%$ if no other bank benefits. If the same assets credibly contest three further banks at even $20\%$ win probability each, expected additional gross profit is $3 \times 0.2 \times 595{,}000=\text{USD }357{,}000$, and the build clears comfortably. At the smaller USD 300,000 deal size mentioned in discovery, gross profit is USD 210,000 and payback stretches to a full year with zero reuse — the segment test then fails unless references are the explicit return. The 400-question triage has its own arithmetic: 220 boilerplate answers maintained once, reused across four RFPs, avoid $3 \times 220=660$ rewrites; if each rewrite and review costs two hours, that is 1,320 hours saved, which is why the answer library needs an owner, not goodwill.

### Failure drill: synthetic success, production collapse

Pre-mortem: the sandbox pilot hits 98% on clean synthetic forms, then the limited production slice meets scanned, skewed, multi-language documents and field accuracy falls to 91%, with errors concentrated in amounts and account numbers. Detection thresholds: field accuracy below $95\%$ on any critical field, clean-document rate below $50\%$, human correction time above 6 minutes per document, or any audit-trail gap for a processed document. Containment: halt expansion beyond the single document type, keep human-in-the-loop on every output, notify the bank's model-risk contact within one business day with error slices by field, and freeze model version changes. The ML lead owns root-cause analysis; the Solutions Architect owns the bank-facing remediation plan. Rollback means returning that document type to manual processing while retaining the security and residency assets, then re-piloting only when a held-out set of real, consented documents shows critical-field accuracy at or above $99\%$.

### 30-60-90 day operating plan

Days 1-30, Deal PM with Security and GRC: triage all 400 questions, assign owners to the 60 blockers, and open the evidence room; gate is every blocker answered with an artefact or a dated roadmap commitment, never prose alone. Days 31-60, ML lead and Solutions Architect: run synthetic security review, then negotiate the limited production slice with signed criteria on field accuracy, clean-document rate and cycle time; gate is written success thresholds before real documents flow. Days 61-90, Legal, Sales Engineering and Finance: settle audit rights, training-data prohibition, exit terms and liability caps, and price any non-segment concession as professional services; gate is a signed pilot readout against the pre-agreed criteria and a reuse list showing which assets transfer to the next three banks.

### Sources

- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative AI Profile: https://doi.org/10.6028/NIST.AI.600-1
- Regulation (EU) 2016/679 (GDPR): https://eur-lex.europa.eu/eli/reg/2016/679/oj

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| RFP triage | Blockers, differentiators and boilerplate separated; answers maintained as assets |
| Pilot design | Staged data access with signed, measurable success criteria |
| Segment economics | Compliance build justified across banks, bespoke work priced or declined |
| Contract foresight | Audit, training-data, exit and liability settled early |

## 60–90 second closing

In banking, the RFP is not friction around the product; it is a specification of the product. I would triage its 400 questions into blockers we build once for the segment, scoring items where evidence wins, and boilerplate we answer from a maintained library. The pilot gets staged data access and success criteria signed before it starts, and every concession must pass the segment test or be priced. On hypothetical numbers, an $850k deal justifies the compliance build if it contests the next three banks too. Win the wedge, prove it in weeks, and let the paperwork become your moat.
