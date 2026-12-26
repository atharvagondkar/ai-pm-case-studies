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

## Rubric (/100)
Failure taxonomy diagnosis 30 · approach matching 30 · cost/latency/maintenance 20 · sequencing with eval gates 20.

## 60–90 second closing
"Choose by failure type, not fashion. Hypothetically, sampling failures shows 55% missing or stale knowledge, 25% format problems, 12% reasoning errors. Knowledge that changes weekly means RAG with citations; format means prompt plus structured outputs today; fine-tuning waits until behaviour is stable and volume justifies training and retraining costs. Reasoning failures need model or decomposition changes, none of the three fixes them by magic. Sequence prompt, then RAG, then selective fine-tuning, each gated on a frozen eval sliced by failure type and judged on cost per successful outcome. That spends weeks where the errors actually are."
