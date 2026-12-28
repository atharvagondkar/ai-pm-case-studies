---
title: The help-centre bot invents a refund policy
group: AI PM Cases
order: 4
---
# The help-centre bot invents a refund policy

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Screenshots circulate: your help-centre bot promised a 90-day no-questions refund; real policy is 30 days with conditions. Some users now demand the invented policy. Objective: stop policy hallucination, handle affected users fairly, and restore trust without killing automation. Constraints: legal exposure if promises are honoured inconsistently, support already strained, help-centre content is partly outdated.

## Clarifying questions
- How many users received the false policy, over what period, in which markets?
- Was it retrieval failure, stale content, or model invention with no source?
- What does consumer law in our markets say about honouring stated terms?
- Which topics are "policy-grade" (refunds, warranties, pricing, safety) vs informational?
- Can we freeze bot answers on policy topics today, and what queue impact follows?

## Structure
1. Contain: freeze or constrain policy answers immediately.
2. Diagnose root cause with transcript and retrieval logs.
3. Remediate affected users consistently, with Legal.
4. Rebuild with grounded, cited, versioned policy answers and evals.

## Model solution
Hour one: switch policy intents (refund, warranty, cancellation, price) to extractive mode — the bot may only quote approved policy text with a link, or escalate. This is a product decision, not a prompt tweak: generative paraphrase of binding terms is the defect.

Diagnosis (hypothetical): 4,200 sessions received refund answers in 3 weeks; sampling 300 transcripts shows 11% stated wrong terms, mostly when retrieval returned a marketing blog post ("love it or return it") ranked above the policy page, and the model blended both. So root causes stack: content governance (blog outranks policy), retrieval ranking, and unconstrained generation.

Remediation maths: ~460 users plausibly saw false terms (11% of 4,200). Honouring 90-day refunds for that identifiable cohort, hypothetically 12% claim rate × $85 average refund ≈ $4,700 — trivial versus legal/reputational cost of refusing people holding screenshots. Agree with Legal: honour for users with transcripts in the window, publish a correction, brief support with one script. Consistency is the fairness principle; do not make users argue.

Rebuild:
- **Single source of truth:** policy content in a versioned repository, owned by Legal/Ops, with effective dates; blog content excluded from policy retrieval index.
- **Grounded answers:** retrieval over approved chunks only; answer must cite chunk ID; if top retrieval score below threshold, escalate instead of answering.
- **Verbatim for numbers:** days, amounts, percentages inserted from structured policy fields, never generated — template slots filled from data.
- **Eval gate:** 400-question policy eval set including adversarial phrasing ("my friend got 90 days, right?"); release requires 100% on numeric terms, ≥98% overall, re-run on every content or model change.
- **Monitoring:** daily sampled transcript review, alert on policy answers without citations, screenshot/complaint listening.

Hypothetical cost: 3 engineer-weeks + content cleanup; queue impact of extractive mode is small because policy intents are 9% of volume and most resolve via quoted text plus link.

## Diagram

```text
[User policy question]
          |
          v
[Retrieval over versioned policy store]
   filters: doc type + jurisdiction + effective date
          |
     +----+----+
     | hit     | no confident hit
     v         v
[Cited answer, [Abstain + route to human,
 policy version] never improvise terms]
     |
     v
[Audit log: chunk IDs] --> [Eval: invented-policy probes]
```

## Two alternates, and when each wins
- **Disable the bot entirely until rebuilt.** Wins if false answers span safety/legal topics or logs cannot bound the affected cohort; loses deflection and floods support.
- **Prompt-only fix ("only use provided context").** Wins never as sole fix for policy; acceptable as same-day mitigation while extractive mode ships, but prompts are not controls.

## Metrics and guardrails
Policy-answer accuracy on eval and sampled production transcripts (target ≥99.5%, numeric terms 100%), citation coverage 100% on policy intents, escalation rate on policy topics, complaint rate. Guardrail: any uncited policy answer pages the on-call owner.

## Scaling and deployment — AWS / GCP / Azure
Versioned policy store with approval workflow: AWS (S3 + Bedrock Knowledge Bases with metadata filters), GCP (Cloud Storage + Vertex AI Search), Azure (Blob + Azure AI Search). The cloud matters less than metadata discipline: document type, jurisdiction, effective date as retrieval filters, plus audit logs of which chunk grounded each answer.

## Traps
- Blaming "the model" when content ranking fed it a blog post.
- Quietly fixing without honouring screenshots — users compare notes publicly.
- Paraphrasing binding numbers in friendly tone; friendliness is not worth variance.
- Eval set written by the same team that wrote the prompt, with no adversarial cases.
- No owner for help-centre content freshness after launch.

## Follow-ups, with answers
**Legal says honour nothing.** Present cohort maths and screenshot evidence; inconsistent refusal creates the story. If Legal still refuses, at minimum offer goodwill credits and a public correction — and record the decision owner.
**Users fabricate screenshots now.** Verify against transcript logs by account/session; honour verified, politely decline unverifiable with the real policy linked.
**Marketing wants the blog post kept.** Keep it for humans, exclude from policy retrieval by metadata; ranking for binding answers is a safety property.
**How fast can generative answers return?** When eval passes 100% numeric accuracy across two content releases and sampled production accuracy holds ≥99.5% for a month.

## Rollout and decision timeline
Day 1: extractive mode for policy intents, support script, and a log search bounding the affected cohort; Legal and Support agree the honour-verified-transcripts rule before any public wording. Days 2–5: publish correction, proactively email identifiable affected users, and freeze help-centre publishing until policy ownership and metadata tagging are in place. Weeks 2–4: rebuild retrieval with policy-only index, structured numeric slots, and the 400-question adversarial eval; shadow-test generative answers against extractive ones without showing them to users. Relaunch gate: 100% numeric accuracy on eval, citation coverage at 100% in shadow, and two weeks of sampled production accuracy at or above 99.5% in extractive mode. Sensitivity: if log search shows the false policy reached ten times the sampled estimate, proactive notification and honouring costs rise but the principle holds; if retrieval logs cannot bound the cohort at all, broader goodwill is cheaper than arguing with screenshots. Content governance gets a named owner and quarterly review, because the next stale blog post is already being written.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: honouring the invented policy is cheap at almost any scale

The sampled wrong-answer rate is 11% of 300 transcripts, so the standard error is $\sqrt{0.11 \times 0.89/300} \approx 1.8\%$ and the 95% interval is roughly 7.5% to 14.5%. Applied to 4,200 refund sessions, the affected cohort is plausibly 315 to 609 users, centred on 462. Honouring cost follows

$$
C = N_{\text{affected}} \times p_{\text{claim}} \times 85
$$

At the central estimate, $462 \times 12\% \times 85 \approx \text{USD }4{,}700$. Scenario sweep: a 5% wrong rate gives $210 \times 0.12 \times 85 \approx \text{USD }2{,}100$; a 25% wrong rate gives $1{,}050 \times 0.12 \times 85 \approx \text{USD }10{,}700$; even a 30% claim rate at the central cohort costs only $462 \times 0.30 \times 85 \approx \text{USD }11{,}800$, and a 100% claim rate caps at USD 39,300. Against a hypothetical USD 50,000 legal-and-reputation budget for refusing, the flip claim rate is $50{,}000/(462 \times 85) = 127\%$ — impossible, so honouring wins unconditionally at this cohort size. Scale changes the answer only at ten times the cohort: 4,620 affected users flip at a claim rate of $50{,}000/(4{,}620 \times 85) \approx 12.7\%$, near the assumed 12%, which is exactly why bounding the cohort from logs on day one matters more than debating the principle. Queue sensitivity cuts the other way: policy intents are 9% of volume, and if extractive mode escalates 20% of the 4,200 refund sessions, that is 840 extra human contacts over three weeks, about 40 per day; at a 50% escalation rate it is 100 per day, which support cannot absorb without deflecting elsewhere. The design target is therefore an escalation rate under roughly 25% while numeric accuracy stays at 100%.

### Failure drill: a second invented policy, this time on warranties

Pre-mortem: six weeks after relaunch, a content editor publishes a warranty FAQ with marketing copy, metadata tagging is skipped, and the bot blends it into a two-year warranty promise against a real one-year term. Detection thresholds: any policy answer without a citation ID pages on-call immediately; sampled production accuracy below 99.5% on the daily transcript review; eval numeric accuracy below 100% on the 400-question set after any content publish; complaint mentions of warranty terms above 3 per day. Containment within one hour: freeze help-centre publishing, switch warranty intents to extractive quote-or-escalate, quarantine the untagged document from the retrieval index, and search logs to bound the exposed cohort before any public statement. Rollback: restore the previous versioned policy index snapshot — retrieval rollback, not model rollback — and verify with the adversarial eval set, including the exact phrasing from the incident. Generative warranty answers resume only after two clean content releases and a month of sampled accuracy at or above 99.5%, the same gate as refunds, applied without exception because the second incident is the one that proves the system, not the editor, is broken.

### 30-60-90 day operating plan

Days 0-30, owner Support Ops lead with Legal: extractive mode live, cohort bounded from logs, correction published, affected users emailed proactively, content publishing frozen until metadata tagging exists. Gate: citation coverage 100% on policy intents, escalation rate under 25%, honouring claims processed without users having to argue. Days 31-60, owner AI PM with Content Governance owner: policy-only retrieval index, structured numeric slots, 400-question adversarial eval in CI on every content or model change. Gate: 100% numeric accuracy, at least 98% overall, shadow generative answers matching extractive ones on terms. Days 61-90, owner Trust and Safety lead: gradual generative relaunch by intent, daily sampled review, quarterly content-freshness audit scheduled with a named owner per policy area. Gate: sampled production accuracy at or above 99.5% for four consecutive weeks and zero uncited policy answers; any miss returns that intent to extractive mode automatically, no meeting required.

### Sources
- NIST Generative AI Profile (AI 600-1): https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/

## Rubric (/100)
Containment speed 15 · root-cause diagnosis 20 · fair remediation with maths 20 · grounded redesign (source, citations, slots) 25 · eval/monitoring gates 20.

## 60–90 second closing
"This is not a prompt bug; it is unconstrained generation over badly governed content. Hour one, policy topics go extractive — quote approved text with a link or escalate. Hypothetically about 460 users saw false terms; honouring them costs under five thousand dollars and buys consistency, so with Legal we honour verified transcripts and publish a correction. Then we rebuild: versioned policy source owned by Legal, blog content excluded from policy retrieval, numbers inserted from structured fields never generated, citations mandatory, and a 400-question adversarial eval requiring 100% numeric accuracy before release. Automation survives; invented policy does not."
