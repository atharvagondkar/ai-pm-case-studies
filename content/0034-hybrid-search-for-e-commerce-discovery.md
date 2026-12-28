---
title: Hybrid search for e-commerce discovery
group: AI PM Cases
order: 34
---
# Hybrid search for e-commerce discovery

## Prompt, objective and constraints

A marketplace search team replaced keyword search with pure vector embeddings. Semantic queries improved, but exact-model searches ('iPhone 15 Pro 256GB'), SKU lookups and brand+size queries got worse, and conversion dipped 3%. You own discovery. Objective: design hybrid retrieval that keeps semantic gains without losing exact-match precision. Constraints: p95 latency under 300ms, catalogue of 40 million listings with hourly churn, and ranking must respect stock, price and seller quality. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What share of queries are exact-intent (model, SKU, brand+attribute) versus exploratory? I assume roughly 45/55, which forbids a vector-only design.
- Where did conversion fall — head queries or long tail? The fix differs: head needs precision, tail needs recall.
- What signals may ranking use beyond relevance — margin, ads, seller rating — and which are policy-constrained?
- How fresh must listings be? Hourly churn means indexing lag is a relevance bug, not an ops detail.

## Structure

1. Segment queries by intent and measure each segment separately. 2. Retrieve with BM25 and vectors in parallel, fuse, then re-rank with business signals. 3. Evaluate offline with judged sets and online with conversion guardrails. 4. Tune fusion weights per intent segment, not globally.

## Model solution

Architecture: two retrievers, one candidate pool. BM25 over title, brand, attributes and SKU fields returns top 200; a vector index over listing embeddings returns top 200; reciprocal rank fusion merges them — score = Σ 1/(60 + rank) across lists — which needs no score normalisation and degrades gracefully when one retriever whiffs. A lightweight re-ranker (gradient boosting or a small cross-encoder for the top 50) then applies stock, delivery time, price competitiveness and seller quality. Query understanding routes intent: detected SKUs and model numbers boost exact-field BM25 weight; vague queries ('gift for a runner') raise vector weight and diversity.

Why fusion beats either alone, hypothetical judged set of 3,000 queries: BM25 NDCG@10 = 0.71 overall but 0.52 on exploratory; vectors 0.68 overall, 0.78 exploratory, 0.49 exact; hybrid 0.79 overall with no segment below 0.74. That segment floor is the metric I would gate on, because averages hid the original regression.

Economics: hypothetical 120m searches a month, 4.0% search-to-order conversion, $9 contribution per order. Recovering the 3% relative conversion dip is worth 120m × 4.0% × 3% × $9 ≈ $1.3m a month. Costs: dual retrieval adds roughly 35ms p95 and, at $0.0004 extra compute per query, $48k a month — two orders of magnitude below the prize, so latency engineering, not cost, is the constraint. Cache embeddings for stable listings, precompute attribute tokens, and keep the cross-encoder off the long tail of queries where fusion alone suffices.

Evaluation discipline: maintain judged query sets per segment with weekly refresh from real logs (privacy-filtered), run interleaving or A/B with conversion and zero-result rate as primaries, and guardrail exact-match success ('did the SKU query return that SKU first?') as a release blocker. Personalisation enters only after relevance is stable, and never overrides exact intent.

## Sensitivity — what would change the decision

Sensitivity check: if exact-intent queries were only 15% of traffic rather than 45%, the vector-only design's conversion penalty shrinks and fusion complexity is harder to justify; conversely, if average order value doubles, even a 1% exact-match regression pays for the hybrid stack many times over. The two numbers to validate in week one are therefore intent mix by revenue, not by query count, and NDCG by segment on judged sets. I would also watch seller behaviour: once ranking rewards attribute completeness, sellers stuff attributes, so attribute-quality scoring must evolve with the ranking it feeds.

## Diagram

```text
[Shopper query] --> [Intent router: exact SKU vs exploratory]
                              |
                    +---------+----------+
                    v                    v
             [BM25: title/brand/SKU]  [Vector index: embeddings]
                    |                    |
                    +-- reciprocal rank fusion --+
                              |
                    [Re-ranker: stock, delivery, price, seller]
                              |
                    [NDCG per segment + conversion guardrail]
```

## Two alternates — when each wins

**Vector-only with better embeddings and query rewriting.** Wins on simplicity and exploratory delight; loses wherever users type identifiers, which in commerce is nearly half of revenue-bearing queries. Revisit if exact-intent share falls below ~15%. **BM25 with synonyms and rules, no vectors.** Wins on predictability, cost and debuggability; loses on vocabulary mismatch ('sofa' vs 'couch', misspellings, intent queries). Right for a narrow catalogue with disciplined taxonomy; wrong for a 40m-listing marketplace.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× catalogue size, sharding, embedding refresh and index freshness dominate: stream listing changes into both indexes with sub-minute lag, version embedding models with dual-index cutover, and monitor recall per shard. Deployment: OpenSearch or Kendra with SageMaker embeddings on AWS, Vertex AI Search/Vector Search on Google Cloud, Azure AI Search hybrid (BM25 + vector with RRF built in) on Azure; keep query logs and judged sets in S3/GCS/Blob with the fusion weights versioned as config, not code.

## Traps

- Celebrating average NDCG while exact-match queries — the highest-intent traffic — regress.
- Letting sponsored or margin boosts bury the exact product the user named.
- Embedding-model upgrades without re-indexing plan or segment-level regression tests.
- Zero-result pages with no fallback; a relaxed hybrid query beats an apology.

## Follow-ups with model answers

**How do you tune fusion weights?** Grid-search per intent segment on judged sets, validate online with interleaving, and prefer flat optima — weights that only work at one precise value will not survive catalogue drift.

**Cold-start listings have no clicks. Buried forever?** Give new listings an exploration budget in re-ranking and rely on content signals (attributes, embeddings) rather than click history until they earn behavioural data.

**Latency budget blown by the cross-encoder?** Apply it to top 50 only, distil it, or trigger it conditionally for ambiguous queries; exact-intent queries skip it entirely.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the prize is so large that latency, not compute, is the risk

Monthly contribution at stake is $120\text{m} \times 4.0\% \times \text{USD }9 = \text{USD }43.2\text{m}$. Recovering the full 3% relative conversion dip is worth $43.2\text{m} \times 3\% \approx \text{USD }1.30\text{m}$, against USD 48,000 of extra compute. Break-even recovery is therefore tiny:

$$
\frac{48{,}000}{43{,}200{,}000} \approx 0.11\%
$$

Hybrid retrieval pays for itself if it recovers just 0.11% relative conversion — one twenty-seventh of the observed dip. Stress it harder. If contribution per order falls to USD 2, monthly contribution becomes USD 9.6m, full recovery is worth USD 288,000, and break-even recovery rises to $48{,}000/9{,}600{,}000 = 0.50\%$ relative — still comfortably below the dip. If compute per query rises tenfold to USD 0.004, monthly cost becomes USD 480,000 and break-even recovery at USD 9 contribution is $480{,}000/43{,}200{,}000 \approx 1.11\%$; now the design only wins if it recovers at least a third of the dip, and a cross-encoder applied to every query could plausibly eat that margin. Intent mix cuts the other way: if exact-intent share is 15% rather than 45% and the conversion penalty scales with share, the dip shrinks to about 1% and recovery value to roughly USD 432,000 — still nine times base compute cost. The real flip risk is latency: dual retrieval adds about 35ms p95, so if baseline p95 is already 285ms against a 300ms budget, hybrid breaches the budget and any conversion loss from slowness lands on all 120m searches, not just exact ones. A 0.2% relative latency-driven conversion loss costs $43.2\text{m} \times 0.2\% = \text{USD }86{,}400$ monthly, nearly double the compute bill. That is why the cross-encoder stays conditional and exact-intent queries skip it.

### Failure drill: an embedding upgrade buries exact matches during a sale

Pre-mortem: a new embedding model is cut over before a peak sale; exploratory NDCG improves, but model-number queries start returning near-miss variants, and the segment floor quietly drops from 0.74 to 0.61 while the average still looks healthy. Detection is segment-first: exact-match success rate (the named SKU ranked first) alerting below 98%, NDCG@10 per intent segment on the judged set with a hard floor of 0.74, zero-result rate up more than 0.5 percentage points, index freshness lag beyond 5 minutes against hourly catalogue churn, and p95 latency above 300ms. Containment does not wait for a root cause: the intent router sends detected SKU and model-number queries to BM25-only results, fusion weights revert to the last known-good configuration, and the cross-encoder is disabled if latency is implicated. Rollback is a dual-index cutover back to the previous embedding version, which is why the old index is kept warm for one full sale cycle rather than deleted at launch. Search Quality and Marketplace Trust then audit whether sponsored placements amplified the regression by filling the vacated top slots, and seller attribute-stuffing checks run before the new embeddings are re-attempted with a segment-level regression suite as the entry ticket.

### 30-60-90 day operating plan

- **Days 0–30 — measure by segment.** Owner: Search Product Manager, with Data Analytics. Validate intent mix by revenue, build judged sets per segment, baseline exact-match success and zero-result rate. Gate: segment NDCG floors published; no launch decision on averages alone.
- **Days 31–60 — hybrid in shadow, then interleaving.** Owner: Retrieval Engineering Lead, with Ranking ML. Run BM25 plus vector retrieval with reciprocal rank fusion, tune weights per intent segment, keep p95 under 300ms. Gate: no segment below NDCG@10 of 0.74, exact-match success at or above 98%.
- **Days 61–90 — ramp with guardrails.** Owner: Search Product Manager, with Site Reliability Engineering and Catalogue Data. Ramp traffic in steps, stream listing changes with sub-minute index lag, rehearse embedding rollback. Gate to full traffic: conversion recovery tracking above the 0.11% break-even with latency and freshness inside budget for two consecutive weeks.

### Sources

- [Retrieval-augmented generation paper](https://arxiv.org/abs/2005.11401)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Intent segmentation | Exact vs exploratory measured and gated separately |
| Retrieval design | Parallel BM25 + vector, RRF fusion, business-aware re-ranking |
| Economics | Conversion recovery valued against compute and latency cost |
| Evaluation | Judged sets, segment floors, exact-match release blocker |

## 60–90 second closing

Pure vectors traded the queries that pay for the queries that impress. My design runs BM25 and embeddings in parallel, fuses them with reciprocal rank fusion, routes by detected intent, and re-ranks with stock, delivery and seller quality — gating releases on the worst segment, not the average. On hypothetical numbers, recovering the conversion dip is worth about $1.3m a month against roughly $48k of extra compute. Search quality in commerce is precision where intent is exact and recall where it is vague; hybrid retrieval is how you refuse to choose.
