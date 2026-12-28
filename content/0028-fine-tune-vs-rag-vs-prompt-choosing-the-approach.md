---
title: Fine-tune vs RAG vs prompt: choosing the approach
group: AI PM Cases
order: 28
---
# Fine-tune vs RAG vs prompt: choosing the approach

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your team must improve an AI feature's quality; options debated: prompt engineering, retrieval-augmented generation (RAG), fine-tuning. Objective: choose approach by problem type, data, cost, and maintenance — likely a sequence, not a single winner. Constraints: knowledge changes weekly, labelled data is limited, latency/cost budgets exist, team is small.

## Clarifying questions
- Failure type: missing knowledge, wrong format/style, reasoning errors, stale facts?
- How fast does underlying knowledge change; who owns source content?
- Labelled examples available: hundreds or tens of thousands?
- Latency, cost per request, privacy constraints?
- How will we measure improvement (eval set readiness)?

## Structure
1. Diagnose failure taxonomy from sampled errors.
2. Match approach to failure: prompt for behaviour, RAG for knowledge, fine-tune for style/format/skill.
3. Cost/latency/maintenance comparison.
4. Sequenced plan with eval gates.

## Model solution
Sample 300 failures and classify (hypothetical): 55% missing/stale knowledge (answers not in model, docs updated), 25% format/style violations, 12% reasoning errors, 8% refusal/over-hedging. That taxonomy decides: knowledge failures dominate → RAG first; format failures → structured outputs + prompt, fine-tune later if persistent; reasoning → larger model or decomposition, none of the three magically fixes it.

Comparison:
- **Prompt engineering:** hours-days, near-zero cost, instant iteration; limits: context stuffing expensive, brittle, cannot add knowledge beyond context, behaviour drift across model versions.
- **RAG:** days-weeks; grounds answers in current docs with citations, updates by re-indexing, access control per document; costs: retrieval infrastructure, chunking quality, latency +200–600ms hypothetical, failure mode shifts to retrieval misses.
- **Fine-tuning:** weeks; bakes style/format/domain skill, can cut prompt length and latency, smaller model may match larger; costs: training data curation, retraining as knowledge changes (bad for facts), catastrophic forgetting, eval burden, vendor lock-in to tuned weights.

Sequenced recommendation: (1) prompt + structured outputs now (fix 25% format slice cheaply); (2) RAG over governed docs for knowledge slice, with citations and freshness; (3) fine-tune only when behaviour is stable and volume justifies — e.g. classification/extraction at high volume where smaller tuned model cuts cost. Hypothetical economics: 1M requests/month; RAG adds $0.003/request retrieval+context = $3k/month; fine-tune project $25k + retraining quarterly; prompt fix is engineer-days. Fine-tune break-even needs sustained volume and stable task.

Eval discipline: frozen set sliced by failure type; each approach must improve its target slice without regressing others; measure cost/latency per successful outcome, not per request.

Decision rules to state aloud: facts that change → RAG; behaviour/format at scale → fine-tune; everything starts with prompt baseline; reasoning failures → model/decomposition review.

## Diagram

```text
[Sampled errors] --> [Failure taxonomy]
                              |
        +---------------------+---------------------+----------------+
        | behaviour/format    | missing knowledge   | stable style/skill
        v                     v                     v
 [Prompt + structured   [RAG over governed   [Fine-tune only at
  outputs]               docs + citations]    volume, stable task]
        |                     |                     |
        +---------- sequenced, eval-gated ----------+
                              |
                    [Cost / latency / maintenance check]
```

## Two alternates, and when each wins
- **Fine-tune first.** Wins if task is stable, high-volume, format-critical with abundant labelled data (e.g. ticket classification); loses for changing knowledge.
- **Long-context prompt stuffing instead of RAG.** Wins for small, stable corpora; loses on cost, latency, freshness, and access control at scale.

## Metrics and guardrails
Accuracy by failure slice, citation correctness, format validity, latency p95, cost per successful outcome, freshness lag. Guardrail: no approach ships without eval slice improvement and regression check.

## Scaling and deployment — AWS / GCP / Azure
RAG: OpenSearch/Kendra, Vertex AI Search, Azure AI Search; fine-tuning: Bedrock/SageMaker, Vertex AI, Azure OpenAI fine-tuning — availability and data terms vary, verify no-training and residency. Keep prompts/evals portable across providers.

## Traps
- Fine-tuning to teach facts that change weekly.
- RAG over ungoverned docs; garbage retrieval, cited confidently.
- Prompt tweaks without eval, chasing anecdotes.
- Ignoring latency/cost per successful outcome.
- Choosing by team fashion instead of failure taxonomy.

## Follow-ups, with answers
**Leadership wants fine-tuning as moat.** Moat is proprietary data/evals/workflow; tuned weights on commodity model are weak moat and maintenance liability.
**RAG answers cite wrong docs.** Retrieval quality problem: chunking, hybrid search, reranking, metadata filters — measure retrieval recall separately from generation.
**Labelled data is scarce.** Corrections flywheel and synthetic data with human validation; prompt/RAG need far less labelled data to start.
**Latency budget tight.** Cache, smaller model for simple cases, fine-tune small model for stable slice; measure p95 by approach.

## Rollout and decision timeline
Week 1: failure taxonomy from 300 sampled errors, eval set sliced by failure type, prompt and structured-output fixes shipped for format slice. Weeks 2–5: RAG build over governed documents — chunking, hybrid retrieval, reranking, citations, freshness pipeline — evaluated on knowledge slice with retrieval recall measured separately. Week 6: decision point on fine-tuning based on remaining stable behaviour failures and volume economics; if pursued, training data curation and retraining cadence are budgeted as ongoing costs. Ongoing: monthly error sampling refreshes taxonomy; approach mix rebalanced as failure distribution shifts. Sensitivity: if knowledge failures persist after RAG, inspect retrieval before blaming generation; if format failures persist after prompting at high volume, fine-tuning case strengthens. Every approach change reports cost and latency per successful outcome alongside quality.

Data governance can veto an approach before quality is considered: fine-tuning on customer data may breach contracts or residency rules, RAG indexes inherit document permissions that must be enforced at retrieval, and prompt context may leak data to a provider without appropriate terms. Check consent, retention, and no-training clauses for each option during selection, not after the architecture is chosen. The best technical approach that legal cannot approve is not an approach.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: slice arithmetic and the fine-tune break-even

The 300 sampled failures split into $165$ knowledge, $75$ format, $36$ reasoning and $24$ refusal cases. Expected failures removed per 300 depend on fix rates within each slice: if prompting with structured outputs fixes $80\%$ of format failures, that is $60$ cases; if RAG fixes $70\%$ of knowledge failures, that is about $116$ cases; together about $176$ of $300$, a $58.5\%$ failure reduction, leaving reasoning and refusal largely untouched — which is why no single approach "wins". Retrieval quality is the swing variable: at $50\%$ knowledge-fix rate RAG removes about $83$ cases, at $90\%$ about $149$, a spread larger than the entire format slice, so chunking, hybrid search and reranking deserve budget before any training run. Fine-tuning economics flip on volume and retraining cadence. Annualised cost is roughly

$$
C_{\text{ft}} = 25{,}000 + 4R
$$

in USD, for quarterly retraining cost $R$; at an assumed USD $6{,}000$ per retrain, $C_{\text{ft}} \approx \text{USD }49{,}000$ a year. At $1$M requests a month ($12$M a year), a tuned smaller model must save at least $49{,}000/12{,}000{,}000 \approx \text{USD }0.0041$ per request to break even; saving only USD $0.002$ returns USD $24{,}000$ and loses money. At $5$M requests a month the threshold falls to about USD $0.0008$ per request and fine-tuning a stable slice becomes attractive. Knowledge churn flips it back: if weekly-changing facts force monthly retraining, $C_{\text{ft}} = 25{,}000 + 12 \times 6{,}000 = \text{USD }97{,}000$, doubling the required saving — exactly why facts belong in RAG, whose USD $0.003$ per request (USD $3{,}000$ a month at current volume) buys freshness by re-indexing. Latency is the other constraint: RAG adding $200$-$600$ ms against a hypothetical $900$ ms base and $1{,}500$ ms p95 budget leaves the top of that range with zero headroom, so retrieval must be budgeted like a model call, not treated as free.

### Failure drill: confident citations to a document nobody may see

Pre-mortem: the RAG index inherits a permissions bug, and answers begin citing a restricted document — correctly retrieved, correctly quoted, and a data leak. A quieter variant: a superseded policy stays indexed, so answers cite last quarter's rule with perfect formatting. Detection thresholds: any ACL test case returning a document the test user cannot open (zero tolerance, blocks release); citation-correctness on the frozen eval below $95\%$; retrieval recall on the knowledge slice dropping more than $5$ points week over week; freshness lag for changed documents exceeding $24$ hours; answers citing documents older than their supersession date above $1\%$ of sampled responses. Containment: disable the affected index version and fall back to the previous snapshot, purge answer caches, revert to prompt-only behaviour for the affected surface if no clean index exists, and notify Data Governance with the list of exposed documents and querying users. Fine-tuned models get the symmetric drill: if a tuned model memorises training examples, it is withdrawn rather than patched, because unlearning cannot be verified. Re-release requires the ACL test suite green and citation correctness back above threshold on the frozen set.

### 30-60-90 day operating plan

**Days 1-30 (AI PM owns taxonomy; Eval Lead owns the frozen set):** classify 300 fresh failures, ship prompt and structured-output fixes for the format slice, instrument cost and latency per successful outcome. Gate: format validity measurably up on its slice, no regression elsewhere, p95 inside budget. **Days 31-60 (Search/RAG Engineering leads; Data Governance approves sources):** governed-document RAG with chunking, hybrid retrieval, reranking, citations, freshness pipeline and ACL enforcement at retrieval time. Gate: knowledge-slice accuracy up with retrieval recall reported separately, citation correctness at or above $95\%$, freshness lag under $24$ hours. **Days 61-90 (AI PM and ML Lead jointly; Finance checks unit economics):** fine-tune decision on evidence — only a stable, high-volume behaviour slice whose per-request saving clears the break-even above, with retraining cadence budgeted. Gate: monthly error sampling refreshes the taxonomy; if knowledge failures persist, retrieval is fixed before generation is blamed; if format failures persist at volume, the fine-tune case is re-run with real numbers.

### Sources
- Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks: https://arxiv.org/abs/2005.11401
- Amazon Bedrock documentation: https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html

## Rubric (/100)
Failure taxonomy diagnosis 30 · approach matching 30 · cost/latency/maintenance 20 · sequencing with eval gates 20.

## 60–90 second closing
"Choose by failure type, not fashion. Hypothetically, sampling failures shows 55% missing or stale knowledge, 25% format problems, 12% reasoning errors. Knowledge that changes weekly means RAG with citations; format means prompt plus structured outputs today; fine-tuning waits until behaviour is stable and volume justifies training and retraining costs. Reasoning failures need model or decomposition changes, none of the three fixes them by magic. Sequence prompt, then RAG, then selective fine-tuning, each gated on a frozen eval sliced by failure type and judged on cost per successful outcome. That spends weeks where the errors actually are."
