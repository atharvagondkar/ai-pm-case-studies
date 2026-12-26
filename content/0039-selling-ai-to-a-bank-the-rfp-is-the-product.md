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

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| RFP triage | Blockers, differentiators and boilerplate separated; answers maintained as assets |
| Pilot design | Staged data access with signed, measurable success criteria |
| Segment economics | Compliance build justified across banks, bespoke work priced or declined |
| Contract foresight | Audit, training-data, exit and liability settled early |

## 60–90 second closing

In banking, the RFP is not friction around the product; it is a specification of the product. I would triage its 400 questions into blockers we build once for the segment, scoring items where evidence wins, and boilerplate we answer from a maintained library. The pilot gets staged data access and success criteria signed before it starts, and every concession must pass the segment test or be priced. On hypothetical numbers, an $850k deal justifies the compliance build if it contests the next three banks too. Win the wedge, prove it in weeks, and let the paperwork become your moat.
