---
title: RAG at scale: freshness, cost and quality
group: AI PM Cases
order: 43
---
# RAG at scale: freshness, cost and quality

## Prompt, objective and constraints

Your support copilot answers from 2 million help articles, tickets and docs. Answers cite stale policies, the index rebuild takes nine hours, and inference plus retrieval costs tripled as usage grew. You own the RAG platform. Objective: keep answers grounded and current while bending the cost curve, without a quality regression users notice. Constraints: policy docs change daily, some content is permission-restricted, and p95 answer latency must stay under 4 seconds. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What freshness does each content type need — policy today, archived tickets whenever? I assume tiered freshness, not uniform real-time.
- Where do wrong answers come from: retrieval misses, stale chunks, or generation ignoring context? Each has a different fix and budget.
- What is cost per answered question today, split retrieval versus generation? Optimising the wrong half wastes a quarter.
- Which content is permission-scoped, and must retrieval enforce it before ranking?

## Structure

1. Diagnose errors by stage with a labelled failure set. 2. Tier freshness and index incrementally. 3. Cut cost via routing, caching and chunk discipline. 4. Gate changes on groundedness evals, not vibes.

## Model solution

Build the failure taxonomy first. Hypothetical audit of 600 bad answers: 38% retrieval missed the right doc, 27% retrieved a stale version, 20% retrieved correctly but generated beyond the context, 15% permission or formatting issues. That split directs spend: retrieval and freshness are two-thirds of the problem, so a bigger generation model — the usual request — addresses the smallest slice at the highest price.

Freshness by tier: policy and pricing docs stream into the index within 5 minutes via change-data-capture; help articles hourly; historical tickets nightly. Incremental indexing with document versioning and tombstones replaces the nine-hour rebuild; every chunk carries source, version and effective date, and the answer cites them, so staleness is visible rather than silent. Deletions propagate as fast as additions — a removed policy that still answers questions is a compliance incident.

Retrieval quality: hybrid BM25+vector with metadata filters (product, region, permission) applied before ranking, rerank top 50 to top 6, and tune chunking by content type — 300–500 tokens with heading context for articles, smaller for policy clauses. Evaluate with a golden set of 800 questions with known source docs: recall@6 and groundedness (claims supported by cited chunks) as release gates.

Cost: hypothetical 3m questions/month at $0.021 each = $63k monthly. Levers: semantic cache for repeated questions (28% hit rate saves ~$17k), small-model routing for simple lookups (40% of traffic at a fifth of generation cost), context trimming from 6 chunks to 4 where reranker confidence is high, and embedding-model right-sizing. Combined, cost per question falls toward $0.011 — roughly $30k/month saved — while groundedness gates prove quality held. Latency budget: retrieval 250ms, rerank 150ms, generation streaming first token under 900ms.

## Sensitivity — what would change the decision

Sensitivity check: if policy documents change hourly rather than daily, streaming ingestion moves from optimisation to prerequisite, and cache invalidation must be version-driven or caching gets disabled for policy content. If question volume is mostly long-tail unique queries, semantic cache hit rates collapse and routing savings must carry the cost case. Measure cacheability and change rates per content tier in the first month; the architecture should follow those distributions rather than a uniform freshness promise nobody needs.

## Diagram

```text
[Documents] --> [Tiered freshness: incremental indexing]
                        |
[Question] --> [Semantic cache] --hit--> [Cached answer]
                    | miss
                    v
              [Retrieval: permission-filtered] --> [Rerank]
                    |
                    v
              [Small/large model routing] --> [Grounded answer + cites]
                    |
              [Failure taxonomy + groundedness eval gate]
```

## Two alternates — when each wins

**Fine-tune a model on the corpus instead of RAG.** Wins on latency and fluency for stable knowledge; loses on freshness, citations and permission scoping — fatal when policies change daily. **Long-context stuffing: skip retrieval, send whole docs.** Wins for small, stable corpora; loses on cost and latency at 2m documents and still needs permission filtering. Revisit if context costs fall another order of magnitude.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× corpus or traffic, index sharding, embedding refresh pipelines and cache invalidation dominate; version embedding models with dual-index cutover and monitor recall per shard. Deployment: OpenSearch/Kendra with Bedrock on AWS, Vertex AI Search/Vector Search with Gemini on Google Cloud, Azure AI Search with Azure OpenAI on Azure; stream changes via Kinesis/Pub/Sub/Event Hubs, store chunks and golden sets in S3/GCS/Blob, and enforce permissions in the retrieval layer using IAM/IAM-equivalent identities, never in the prompt.

## Traps

- Upgrading the generation model while retrieval misses cause most failures.
- Indexing deletions slowly; stale policy answers are compliance exposure, not a quality bug.
- Permission filtering after ranking, leaking restricted titles into context.
- Caching without invalidation tied to document versions, serving yesterday's policy confidently.

## Follow-ups with model answers

**Reranker adds latency. Worth it?** Measure recall@6 and groundedness with and without; hypothetical gain of 9 points recall for 150ms is worth it inside a 4-second budget, and streaming hides generation time.

**Users ask questions the corpus cannot answer. Behaviour?** Say so, offer the nearest source and a human path; an honest 'not in our docs' beats a fluent invention and the gap log becomes a content roadmap.

**Embedding model upgrade: how do you ship it?** Dual-index, shadow queries comparing recall on the golden set, gradual traffic shift, old index kept for rollback until metrics settle.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis

The audit split is the first lever: of 600 bad answers, retrieval misses are $0.38 \times 600 = 228$, stale chunks $0.27 \times 600 = 162$, generation beyond context $120$, and permission or formatting faults $90$. If streaming ingestion eliminates 80% of stale-chunk failures, bad answers fall by $0.27 \times 0.80 = 21.6\%$ overall; if it eliminates only 30%, the fall is just $8.1\%$. To buy a 15% overall reduction from freshness alone requires cutting stale failures by $0.15 / 0.27 = 55.6\%$. Below that threshold, the next unit of spend flips from ingestion plumbing to hybrid retrieval and reranking, because the 228 misses are the larger pool.

Cost is equally conditional. At 3 million questions monthly and USD 0.021 each, spend is USD 63,000. Semantic-cache savings at hit rate $h$ are approximately:

$$
\text{cache saving} = 3{,}000{,}000 \times 0.021 \times h
$$

At $h = 10\%$ that is USD 6,300 monthly; at the assumed $28\%$, USD 17,640; at $45\%$, USD 28,350. So the headline move toward USD 0.011 per question depends heavily on repeated-question share: a long-tail corpus with a 10% hit rate leaves roughly USD 11,300 monthly of the claimed saving unrealised, and routing plus context trimming must carry the case instead. Volume creates a second flip. Even if unit cost reaches USD 0.011, total spend passes today's USD 63,000 once volume exceeds $63{,}000 / 0.011 \approx 5.73$ million questions, a 91% rise. Past that point the recommendation changes from celebrating unit economics to imposing per-team budgets, stricter cache eligibility and small-model defaults, because finance experiences the total, not the ratio. Conversely, if volume stays near 3 million but cache hits reach 45%, deferring the embedding-model migration is defensible: the cheaper win has already landed.

### Failure drill

Pre-mortem: a refund policy is withdrawn at 09:00 on a Monday, the tombstone event is dropped, and the semantic cache keeps serving the old answer through peak traffic. Detection must be version-based, not complaint-based: alert if policy-tier index lag exceeds 5 minutes at p95, if any served citation carries a superseded document version, if cache entries survive their source version, or if recall@6 on the 800-question golden set drops more than 3 points after a release. Permission leakage is a zero-tolerance tripwire — one restricted chunk in a trace freezes rollout. Containment is to bypass the semantic cache for the policy tier, purge cache keys tied to the withdrawn document family, force retrieval against the last verified index snapshot, and place a dated correction banner in support tooling. Rollback means reverting the ingestion change that dropped tombstones, replaying deletion events from the change log, and re-running the golden set plus a deletion-specific probe set before cache re-enablement. The incident closes only when stale-citation rate is zero for 24 hours, not when the pipeline merely looks green.

### 30-60-90 day operating plan

Days 0–30, owner Search Engineering Lead with the PM: instrument failure taxonomy on live traffic, publish cost per answered question split by retrieval and generation, and measure cacheability and change rate per content tier. Gate: at least 95% of sampled bad answers classified by stage. Days 31–60, owners Data Platform Lead and Security Engineer: ship streaming ingestion for policy content, versioned chunks with tombstones, and permission filtering before ranking. Gates: policy freshness p95 under 5 minutes, zero permission leaks in adversarial tests, p95 latency still under 4 seconds. Days 61–90, owners PM, Support Operations Lead and SRE Lead: enable semantic cache and small-model routing behind groundedness gates, with weekly cost and quality review. Gates: cost per question at or below USD 0.014 without groundedness falling more than 1 point, cache invalidation lag under 5 minutes, and a rehearsed cache-bypass drill completed in under 30 minutes.

### Sources

- [Retrieval-augmented generation for knowledge-intensive NLP tasks](https://arxiv.org/abs/2005.11401)
- [Getting started with OpenAI evals](https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals)

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Diagnosis | Failure taxonomy by stage directing spend |
| Freshness | Tiered streaming index, versioned chunks, fast deletions |
| Quality gates | Golden set recall and groundedness as release blockers |
| Cost curve | Cache, routing and context discipline with quality held |

## 60–90 second closing

Most bad answers are retrieval and freshness failures wearing a model costume. I would tier freshness — policies in minutes, tickets nightly — index incrementally with versioned, cited chunks, and enforce permissions before ranking. Hybrid retrieval with reranking fixes the misses; semantic caching and small-model routing roughly halve cost per question on hypothetical numbers. Every change passes golden-set recall and groundedness gates before users see it. RAG at scale is a data-engineering discipline with a model attached, and budgeting it that way is what keeps answers current, grounded and affordable.
