---
title: Build vs buy: AI summaries for a CRM
group: AI PM Cases
order: 2
---
# Build vs buy: AI summaries for a CRM

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your CRM serves 40,000 sales seats. Reps want AI summaries of calls and email threads inside the account page. A vendor offers a summarisation API at $0.06 per summary; your ML team estimates 10 weeks to build on a hosted LLM. Objective: ship something reps trust within one quarter without creating a permanent cost or lock-in problem. Constraints: customer data cannot train third-party models, summaries must cite source messages, EU data residency required, two engineers available.

## Clarifying questions
- Volume: summaries per seat per day, and peak burst after call blocks?
- What quality bar — factual error rate reps will tolerate before abandoning?
- Is summarisation the product differentiator, or table stakes beside pipeline data?
- Vendor terms: retention, sub-processors, price escalation, exit/export of prompts and evals?
- Build estimate includes evals, redaction, and on-call, or only the happy path?

## Structure
1. Size volume and unit economics for both paths over 3 years.
2. Separate commodity layer (LLM call) from owned layer (data, evals, UX, citations).
3. Score build vs buy on cost, speed, control, risk — with sensitivity.
4. Decide, with a reversal trigger.

## Model solution
Hypothetical volume: 40,000 seats × 60% weekly active × 4 summaries/day × 22 days ≈ 2.1M summaries/month. Buy: 2.1M × $0.06 = $126k/month, $1.51M/year, before your integration and support. Build on hosted LLM: tokens per summary ~3,000 in / 300 out; at hypothetical blended $0.012 per summary plus $18k/month infra and observability, run cost ≈ $43k/month. Build cost: 2 engineers × 10 weeks fully loaded ≈ $115k, plus 0.3 engineer ongoing ≈ $135k/year maintenance.

Three-year comparison (hypothetical): Buy ≈ $4.54M fees + $0.2M integration. Build ≈ $0.115M + 3 × ($0.52M run + $0.135M maintenance) ≈ $2.08M. Build wins on cost at this volume by ~$2.6M — but only if quality parity holds and the 10-week estimate is honest. Break-even volume: buy premium per summary is $0.06 − $0.012 = $0.048; the *fixed* build burden is infra $216k/year + maintenance $135k/year + build amortised over 3 years (~$38k/year) ≈ $389k/year (token cost is variable, already in the $0.048), so break-even ≈ 8.1M summaries/year ≈ 0.68M/month. Below that, buy; above, build. We are at 2.1M/month, roughly 3× break-even.

Recommendation: **build the thin owned layer, rent the model.** Own ingestion, PII redaction, citation anchoring, prompt/eval set (500 labelled threads), and UX; call a hosted LLM behind an abstraction so the model is swappable. This is "build" where differentiation and data control live, "buy" where commodity compute lives. Ship MVP in 6 weeks by cutting scope: email threads first (cleaner than call transcripts), summaries on demand rather than auto-generated for every account (cuts volume ~40% and cost with it).

Quality gate before launch: factual-error rate under 2% of claims on the eval set, citation precision above 95%, rep acceptance (kept without major edit) above 70% in beta. Contract protections if any vendor component remains: no-training clause, EU region pinning, 90-day price-change notice, deletion certificates.

## Diagram

```text
[CRM thread] --> [Owned layer: redact PII + anchor citations]
                         |
                         v
                 [Hosted LLM via abstraction] <-- swappable model
                         |
                         v
        [Summary + citations] --> [Rep accepts / edits]
                         |
        [Eval set: factual errors, citation precision]
                         |
        [Volume vs break-even] --below--> [Reversal trigger: buy]
```

## Two alternates, and when each wins
- **Pure buy, launch in 3 weeks.** Wins if a competitor launch makes this quarter existential, or volume is under ~0.7M/month; loses on margin and roadmap control, and citations/residency may be roadmap promises.
- **Build with self-hosted open model.** Wins at very high volume or strict data-sovereignty deals; loses on GPU ops, model-upgrade lag, and scarce ML hiring — rarely right for summaries.

## Metrics and guardrails
Adoption: weekly active summariser seats; value: minutes saved per rep-week (survey + edit distance); quality: factual errors per 100 summaries from sampled review; economics: cost per accepted summary. Guardrails: PII leakage incidents (zero tolerance), latency p95 under 8 seconds, EU data never leaving region.

## Scaling and deployment — AWS / GCP / Azure
At 10× seats, token cost dominates: cache thread summaries, summarise incrementally (only new messages), route short threads to a small model. AWS Bedrock, GCP Vertex AI, or Azure OpenAI all satisfy residency with region pinning; choose by where CRM data already sits to avoid egress and cross-cloud identity pain. Keep evals in CI on whichever cloud.

## Traps
- Comparing vendor fee to token cost only, forgetting maintenance, evals, on-call.
- Treating the 10-week estimate as certain; add contingency and scope cuts.
- Letting summaries train a vendor model that later serves competitors.
- Auto-generating summaries nobody opens — volume without value.
- No citation requirement until the first hallucinated commitment to a customer.

## Follow-ups, with answers
**Vendor drops price 50%.** Recompute break-even: premium falls to $0.018, break-even rises to ~1.8M/month, close to our 2.1M volume — build still wins narrowly on cost, but speed and risk now argue for buy; keep the owned eval/citation layer so switching either way stays cheap.
**Reps say summaries miss deal risk.** That is a prompt/eval problem, not build-vs-buy: add risk-flag section, label 200 threads for missed risks, gate release on recall of risk mentions.
**Legal blocks hosted LLM entirely.** Then self-host in your VPC or buy vendor with dedicated tenancy; cost model changes, timeline slips a quarter — surface that trade explicitly.
**Usage triples after launch.** Good problem: incremental summarisation and small-model routing cut unit cost ~60%; renegotiate or accelerate build.

## Rollout and decision timeline
Weeks 1–2: instrument current manual summarisation time with 30 beta reps, build the 500-thread eval set with sales ops labelling factual errors and missed risks, and implement redaction plus citation anchoring — the unglamorous layers that decide trust. Weeks 3–5: email-thread summaries on demand for two sales teams, weekly quality review of 100 sampled summaries, and a kill-switch if factual errors exceed 3% in any week. Week 6 decision: expand if acceptance with minor edits exceeds 70% and cost per accepted summary stays under a hypothetical $0.05; if quality passes but adoption lags, the problem is placement inside the account page, not the model. Sensitivity: the build case depends on volume staying above roughly 0.7M summaries a month and maintenance staying near 0.3 engineer; if either breaks — volume halves or the owned layer needs a full-time team — rerun break-even and be willing to buy. Procurement keeps the vendor quote warm as leverage and fallback, with data terms already negotiated so switching is a decision, not a project.

## Rubric (/100)
Volume and 3-year economics 25 · break-even/sensitivity 20 · owned-vs-commodity layering 20 · quality gates and data terms 20 · rollout and reversal trigger 15.

## 60–90 second closing
"At a hypothetical 2.1 million summaries a month, buying costs about $1.5 million a year in fees; building on a hosted model costs roughly $650k a year all-in after a $115k build, with break-even near 0.7 million summaries a month. So I would build the layer we must own — redaction, citations, evals, UX — and rent the model behind an abstraction, launching email-thread summaries on demand within six weeks. Launch gates: under 2% factual errors, 95% citation precision, 70% rep acceptance. If volume falls below break-even or the vendor halves price, the same maths flips me to buy, and owning the eval set keeps that switch cheap."
