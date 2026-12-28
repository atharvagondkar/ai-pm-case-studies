---
title: Search got worse after the embeddings upgrade
group: AI PM Cases
order: 11
---
# Search got worse after the embeddings upgrade

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
You upgraded the embedding model for product/help search; offline benchmarks improved, but click-through fell 12%, zero-result complaints rose, and support tickets mention "search can't find anything". Objective: diagnose, decide rollback vs fix-forward, and prevent recurrence. Constraints: re-indexing takes 9 hours, the old model is deprecated by the vendor in 60 days, traffic peaks in 3 weeks.

## Clarifying questions
- Which queries degraded: exact-match/SKU, navigational, long-tail, non-English?
- What changed besides embeddings: chunking, index, ranking weights, filters, UI?
- Offline benchmark: whose queries, labelled how, and did it include exact-match cases?
- Can we run old and new indexes side by side for A/B?
- What is revenue/support cost per failed search?

## Structure
1. Verify the regression is real and localise it by query class.
2. Compare old vs new on a labelled query set drawn from production.
3. Decide rollback, hybrid retrieval, or fix-forward with dates.
4. Institutionalise search evals and shadow evaluation for model changes.

## Model solution
First, segment before theorising. Hypothetical analysis of 2 weeks of logs: overall CTR down 12%, but exact-match queries (SKUs, error codes, product names — 28% of volume) CTR down 31%; semantic long-tail queries CTR up 6%. Zero-result rate flat, but "reformulation rate" (user searches again within 60s) up from 18% to 27%. Conclusion: the new embeddings are better at meaning, worse at exact tokens — classic dense-retrieval weakness when lexical signals are diluted.

Why offline missed it: benchmark was 500 semantic questions written by the team; no SKUs, no error codes, no misspellings. The eval measured the thing the new model is good at.

Fix: **hybrid retrieval** — BM25/lexical plus dense vectors, fused with reciprocal rank fusion, plus exact-match boosting for SKUs/codes and title matches. Keep new embeddings for semantic strength; restore lexical precision. Hypothetical labelled set: 1,500 production queries stratified by class, graded relevance by two raters. Targets: nDCG@10 overall ≥ old system +3 points, exact-match slice ≥ old system, zero-result rate no worse, p95 latency <300ms.

Decision maths: failed searches hypothetically 180,000/month extra reformulations; if 4% of those become support tickets at $9, that is ~$65k/month, plus conversion loss. Rollback costs 9-hour re-index and re-upgrade before vendor deprecation; hybrid fix is ~2 engineer-weeks and keeps semantic gains. Choose fix-forward with a rollback trigger: if hybrid A/B (10% traffic, 1 week) does not restore exact-match CTR to within 2 points of old, roll back and re-plan migration.

Rollout: shadow-evaluate hybrid against live queries (no user impact) for 3 days, then A/B 10% → 50% → 100% with guardrails on reformulation rate, CTR by query class, and latency. Communicate to support with known-issue note and workaround (quote SKU) during fix.

Prevention: production-derived search eval set refreshed monthly from logs (including failures), model upgrades gated on per-slice non-regression, dual-index capability maintained so embedding changes are A/B-able, and chunking/index changes versioned separately from model changes so regressions are attributable.

## Diagram

```text
[User query] --> [Query classifier: exact SKU/code vs semantic]
                        |
              +---------+----------+
              v                    v
       [BM25 lexical]       [Dense embeddings]
              |                    |
              +---- reciprocal rank fusion ----+
                              |
                    [Exact-match boost] --> [Ranked results]
                              |
        [Per-class CTR / reformulation / nDCG gate] --> [Rollback trigger]
```

## Two alternates, and when each wins
- **Immediate rollback.** Wins if degradation hits revenue-critical navigational queries during peak or hybrid fix estimate slips; loses semantic gains and still faces deprecation deadline.
- **Fine-tune embeddings on click data.** Wins long-term with enough clean click labels; loses on speed and risks learning position bias — a quarter project, not an incident fix.

## Metrics and guardrails
CTR and reformulation rate by query class, nDCG@10 and MRR on labelled set, zero-result rate, search-to-conversion, latency p95, index freshness lag. Guardrail: any query class CTR down >5 points in A/B halts rollout.

## Scaling and deployment — AWS / GCP / Azure
Hybrid search is native in OpenSearch (AWS), Vertex AI Search / Elasticsearch on GCP, Azure AI Search (hybrid + semantic ranker). Cost driver is index size × replicas and re-embedding corpus on model change; budget re-indexing as a recurring migration cost, and keep embeddings versioned so old/new indexes coexist.

## Traps
- Trusting a benchmark that excludes exact-match reality.
- Averaging CTR across query classes; the wound is in one slice.
- Changing chunking, model, and ranking simultaneously, then guessing.
- Click data as ground truth without position-bias correction.
- No dual-index path, making rollback a 9-hour emergency.

## Follow-ups, with answers
**Vendor says new model is state of the art.** On their benchmark, for semantic queries; our production slice data outranks their leaderboard — show per-class results.
**Hybrid adds latency.** Parallel retrieval with fusion is typically +30–60ms; cache popular queries; latency budget has headroom at p95 300ms.
**Support wants rollback today.** Share segmentation: semantic queries improved; hybrid restores exact-match in ~2 weeks with A/B proof; rollback trigger agreed in advance.
**How to stop recurrence?** Production-derived eval, per-slice gates, shadow mode, dual-index — process, not vigilance.

## Rollout and decision timeline
Days 1–3: segment logs by query class, build the 1,500-query labelled set from production including failures, and give support a known-issue note with the quote-the-SKU workaround. Week 1–2: hybrid retrieval in shadow mode against live queries, comparing nDCG and exact-match ranking with no user impact; tune fusion weights and exact-match boosts on the labelled set, not on anecdotes. Week 3: A/B at 10% with per-class guardrails; expand only if exact-match CTR recovers to within two points of the old system and semantic gains hold. Rollback trigger and owner are named before the A/B starts, while everyone is calm. Sensitivity: if exact-match degradation is actually caused by a chunking change shipped with the model, hybrid search masks rather than fixes it — the forensic timeline must separate those changes. Vendor deprecation deadline goes on the roadmap as a migration budget line: re-embedding and dual-indexing are recurring costs of search, planned annually.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: where the 12% CTR fall actually lives

Exact-match queries are 28% of volume and their CTR fell 31%, so their contribution to the overall relative decline is approximately $0.28\times31\%\approx8.7$ percentage points of the 12% fall, before any other class moves. Semantic long-tail queries gaining 6% cannot offset that unless they are a large share: even if they were 40% of volume, their contribution is only $0.40\times6\%=2.4$ points in the other direction. That arithmetic is why averaging CTR hides the wound and why the fix targets lexical precision rather than rolling back semantic gains. Reformulation rose from 18% to 27%, a 9-point absolute rise and a $9/18=50\%$ relative increase, consistent with users retrying after exact items vanish. The support-cost line is $180{,}000$ extra reformulations a month; at a 4% ticket rate and USD 9 per ticket, cost is:

$$
180{,}000\times0.04\times9=\text{USD }64{,}800\text{ per month}
$$

Scenario two halves the ticket rate to 1%: cost falls to USD 16,200 a month, still enough to justify two engineer-weeks of hybrid work quickly, but no longer enough to justify a risky rushed rollback during peak. Scenario three raises the ticket rate to 8%: cost doubles to USD 129,600 a month, and each week of delay costs roughly USD 30,000 in support alone, flipping the decision toward immediate rollback if hybrid cannot ship inside a week. Conversion loss, unquantified in the case, only strengthens fix-forward speed. Latency sensitivity is bounded: hybrid fusion adding 30 to 60 milliseconds against a p95 budget of 300 milliseconds consumes 10% to 20% of budget, acceptable if parallel retrieval holds, but a serial implementation adding 150 milliseconds would breach the budget at peak and flip the design toward caching and precomputation. The A/B gate is equally concrete: exact-match CTR must recover to within 2 points of the old system, otherwise the pre-agreed rollback triggers regardless of semantic gains.

### Failure drill: hybrid overfits SKUs before peak

Pre-mortem: fusion weights tuned on the 1,500-query labelled set restore SKU searches in shadow mode, but three weeks later peak traffic brings new product codes, stale index replicas, and exact-match boosting that buries the correct help article under a similarly named product. Detection is per-class CTR, reformulation rate by query class, zero-result rate, nDCG at 10 and MRR on the refreshed labelled set, index freshness lag, and p95 latency. Thresholds are any query class CTR down more than 5 points in A/B, reformulation back above 22%, p95 latency above 300 milliseconds, or index lag beyond the freshness objective. Containment freezes rollout at the current traffic share, pins exact-match boosting to verified SKU and error-code patterns, and serves the old index for navigational queries while hybrid continues for semantic ones. Rollback is a traffic shift to the retained old index, which is why dual-index capability is a requirement rather than a luxury; the 9-hour re-index must never be the emergency path. Re-entry needs a refreshed production-derived eval including peak-season codes, per-slice non-regression, and shadow results for three days before A/B resumes.

### 30-60-90 day operating plan

Days 0-30, owner Search Product Manager with Information Retrieval Engineering: segment logs by query class, build the 1,500-query production-labelled set, ship hybrid retrieval through shadow mode and a 10% A/B, and gate expansion on exact-match CTR within 2 points of old, reformulation falling toward 18%, and p95 under 300 milliseconds. Days 31-60, owner Support Operations with Search Engineering: retire the quote-the-SKU workaround only after ticket tags for search failure normalise, refresh the eval set from live failures, and separate chunking, index and model versioning so future regressions are attributable. Days 61-90, owner Platform Engineering with Product: complete migration ahead of the vendor deprecation deadline at day 60 from the original decision point, keep dual indexes as standard practice, and budget re-embedding as a recurring annual cost. Any per-class regression above 5 points halts expansion and invokes the named rollback owner without a fresh debate.

### Sources
- Retrieval-Augmented Generation paper: https://arxiv.org/abs/2005.11401
- Google SRE Book, service best practices: https://sre.google/sre-book/service-best-practices/

## Rubric (/100)
Segmented diagnosis 30 · eval-set critique and rebuild 25 · hybrid solution with targets 20 · rollback/fix-forward decision maths 15 · prevention process 10.

## 60–90 second closing
"The upgrade improved meaning and broke exactness: hypothetically, semantic queries gained 6% CTR while SKU and error-code searches fell 31%, and our benchmark never contained those queries. I would not roll back and lose the semantic gains; I would ship hybrid retrieval — lexical BM25 plus dense vectors with exact-match boosting — proven first in shadow mode, then A/B, against a 1,500-query production-labelled set with per-class non-regression gates. If exact-match CTR does not recover within two points, we roll back on a pre-agreed trigger. Afterwards, model changes require production-derived evals and dual indexes, so the next upgrade is an experiment, not an incident."
