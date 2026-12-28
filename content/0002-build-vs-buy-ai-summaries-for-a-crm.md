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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: three ways the build case breaks

Monthly build cost at 2.1M summaries is token spend plus fixed burden: $2.1\text{M} \times 0.012 = \text{USD }25{,}200$ tokens, plus USD 18,000 infra, USD 11,250 maintenance (USD 135,000 yearly) and USD 3,194 build amortisation (USD 115,000 over 36 months), totalling about USD 57,600 against USD 126,000 for the vendor. Break-even volume is

$$
V^{*} = \frac{18{,}000 + 11{,}250 + 3{,}194}{0.06 - 0.012} = \frac{32{,}444}{0.048} \approx 676{,}000 \text{ summaries/month}
$$

Scenario one, volume: on-demand generation cutting volume 40% gives 1.26M summaries; buy costs USD 75,600, build costs $1.26\text{M} \times 0.012 + 32{,}444 \approx \text{USD }47{,}600$, so build still wins. At 500,000 summaries, buy is USD 30,000 versus build at USD 38,400 — buy wins, as the formula predicts. Scenario two, vendor price: at USD 0.03 per summary the vendor bill is USD 63,000, barely above build; the flip price is $57{,}600/2.1\text{M} \approx \text{USD }0.027$ per summary, so any quote under roughly 2.7 cents reverses the decision on cost and speed then argues for buying. Scenario three, token inflation: if longer threads double unit token cost to USD 0.024, build rises to $50{,}400 + 32{,}444 \approx \text{USD }82{,}800$, still cheaper; token cost would need to reach $(126{,}000 - 32{,}444)/2.1\text{M} \approx \text{USD }0.045$ per summary — nearly quadruple — before buy wins at current volume. Even doubling maintenance to 0.6 engineer only lifts build to about USD 68,900. The fragile assumption is therefore volume, not engineering overrun: a summary nobody requests is the one input that flips the answer.

### Failure drill: the summary invents a discount

Pre-mortem: a rep pastes a summary stating the customer agreed to a 20% discount; the thread only discussed 20% as a hypothetical. The customer forwards it back during renewal and Procurement asks why an AI commitment exists in writing. Detection: sampled factual-error rate above 2% of claims in the weekly 100-summary review, citation precision below 95%, rep major-edit rate above 30%, or any single error involving price, dates or contractual terms reported through the in-product flag. That last trigger is severity-one regardless of averages. Containment: disable auto-insert into customer-facing fields while keeping internal drafts, pin the previous prompt and model version, and search logs for summaries containing discount or commitment language sent externally in the last 30 days so account owners can correct them before customers do. Rollback means reverting the model route behind the abstraction layer — the reason the abstraction exists — and re-running the 500-thread eval set; generative summaries return only when factual errors are back under 2% and price/commitment errors are zero across two consecutive weekly samples.

### 30-60-90 day operating plan

Days 0-30, owner AI PM with Sales Ops: build the 500-thread labelled eval set, ship redaction and citation anchoring, and instrument cost per accepted summary. Gate: citation precision at least 95% in shadow mode and EU region pinning verified by Security. Days 31-60, owner ML Engineer with CRM Platform lead: email-thread summaries on demand for two sales teams, weekly review of 100 sampled summaries, small-model routing for short threads. Gate: factual errors under 2%, rep acceptance above 70%, p95 latency under 8 seconds, volume tracked against the 676,000 monthly break-even line. Days 61-90, owner AI PM with Procurement: decide expansion to call transcripts, renegotiate the warm vendor quote using real volume, and publish the reversal trigger. Gate: if trailing volume falls below break-even for two consecutive months, or the vendor quotes under USD 0.027 per summary with no-training and residency terms, the plan flips to buy while keeping the owned eval and citation layer.

### Sources
- Amazon Bedrock documentation: https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html
- EU General Data Protection Regulation: https://eur-lex.europa.eu/eli/reg/2016/679/oj

## Rubric (/100)
Volume and 3-year economics 25 · break-even/sensitivity 20 · owned-vs-commodity layering 20 · quality gates and data terms 20 · rollout and reversal trigger 15.

## 60–90 second closing
"At a hypothetical 2.1 million summaries a month, buying costs about $1.5 million a year in fees; building on a hosted model costs roughly $650k a year all-in after a $115k build, with break-even near 0.7 million summaries a month. So I would build the layer we must own — redaction, citations, evals, UX — and rent the model behind an abstraction, launching email-thread summaries on demand within six weeks. Launch gates: under 2% factual errors, 95% citation precision, 70% rep acceptance. If volume falls below break-even or the vendor halves price, the same maths flips me to buy, and owning the eval set keeps that switch cheap."
