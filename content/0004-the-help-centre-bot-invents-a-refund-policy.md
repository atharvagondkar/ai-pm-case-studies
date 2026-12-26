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

## Rubric (/100)
Containment speed 15 · root-cause diagnosis 20 · fair remediation with maths 20 · grounded redesign (source, citations, slots) 25 · eval/monitoring gates 20.

## 60–90 second closing
"This is not a prompt bug; it is unconstrained generation over badly governed content. Hour one, policy topics go extractive — quote approved text with a link or escalate. Hypothetically about 460 users saw false terms; honouring them costs under five thousand dollars and buys consistency, so with Legal we honour verified transcripts and publish a correction. Then we rebuild: versioned policy source owned by Legal, blog content excluded from policy retrieval, numbers inserted from structured fields never generated, citations mandatory, and a 400-question adversarial eval requiring 100% numeric accuracy before release. Automation survives; invented policy does not."
