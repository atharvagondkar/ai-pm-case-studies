---
title: Latency vs quality: routing models by moment
group: AI PM Cases
order: 29
---
# Latency vs quality: routing models by moment

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your AI product is too slow in interactive moments and not smart enough in complex ones; one model for everything fails both. Objective: design model routing by moment/task that meets latency budgets, quality bars, and cost targets. Constraints: p95 latency matters more than average, routing errors send hard tasks to weak models, streaming UX can mask some latency.

## Clarifying questions
- Interaction moments: autocomplete, chat, background analysis, batch?
- Latency budget per moment; where does user wait vs work async?
- Quality bar per task and cost of error?
- Traffic mix and cost per model tier?
- Fallback/escalation options when small model is uncertain?

## Structure
1. Map moments × latency budget × quality need × volume.
2. Router design: rules first, classifier second, confidence escalation.
3. Streaming/caching/async patterns to hide or avoid latency.
4. Measurement: quality/latency/cost per route, router accuracy.

## Model solution
Hypothetical moment map:
- **Autocomplete/inline:** budget <300ms to first token, volume 60%, quality need modest → small/fast model, aggressive caching, short outputs.
- **Interactive chat/Q&A:** first token <1s, full answer streaming, volume 30% → mid model; escalate to large when complexity/confidence signals demand.
- **Complex analysis/agents:** minutes acceptable async, volume 8% → large model with tools, progress UI, notify on completion.
- **Batch/background:** hours, volume 2% → cheapest capable model, off-peak, spot capacity where possible.

Router: deterministic rules first (surface, task type, input length, customer tier), then lightweight classifier for complexity/intent, then confidence-based escalation: small model answers, verifier/confidence check triggers large-model retry for low-confidence or high-stakes cases. Hypothetical mix after routing: 65% small ($0.001/req), 27% mid ($0.008), 8% large ($0.05) → blended $0.0068/req vs all-large $0.05 — 86% cost reduction; p95 first-token in interactive surfaces improves from 2.8s to 0.7s hypothetical.

Quality protection: eval set per route; router accuracy measured (hard tasks misrouted to small model target <2%); escalation rate monitored (too low = under-escalation, too high = router useless); user-visible quality by surface, not blended. A/B test routing policy vs single-model baseline on task success, latency, cost.

UX patterns: streaming everywhere interactive; optimistic UI; async with progress and notification for analysis; prefetching likely next actions; cache common answers with freshness rules. Perceived latency is a design variable, not only infrastructure.

Failure handling: timeouts fall back to smaller/faster model with graceful degradation message; circuit breakers per provider; queueing for batch; never let large-model outage kill autocomplete.

## Diagram

```text
[User moment] --> [Router: surface + task + tier rules]
                              |
                    [Complexity classifier]
          +-------------------+-------------------+------------------+
          | autocomplete      | interactive       | complex / batch
          v                   v                   v
   [Small model, cache] [Mid model, stream]  [Large model, async]
          |                   |                   |
          +---- confidence low? escalate ---------+
                              |
              [Quality / latency / cost measured per route]
```

## Two alternates, and when each wins
- **Single best model everywhere.** Wins for low volume or uniform high-stakes tasks; loses on cost and interactive latency at scale.
- **User chooses model (fast/smart toggle).** Wins for power users who understand trade-off; loses for mainstream users who should not need to think about it — offer as override, not primary design.

## Metrics and guardrails
p50/p95 first-token and total latency by surface, task success/quality by route, router misroute rate, escalation rate, blended cost per successful outcome. Guardrail: quality drop in any surface >2 points pauses routing change.

## Scaling and deployment — AWS / GCP / Azure
Model gateway routing across Bedrock/Vertex/Azure OpenAI models, possibly multi-provider for resilience; regional deployment for latency; provisioned throughput for predictable interactive load, on-demand for batch. Log route decisions for eval and cost attribution.

## Traps
- Optimising average latency while p95 ruins experience.
- Router trained on biased labels; hard tasks misrouted silently.
- Cost saving celebrated while quality slice drops unmeasured.
- No fallback when large model provider degrades.
- Making users choose models to hide routing failure.

## Follow-ups, with answers
**Small model quality improves monthly.** Re-eval routes quarterly; routing table is a living policy, savings compound.
**Escalation doubles latency for hard cases.** Stream small-model draft while large model works, or show progress; hard cases justify wait if communicated.
**Enterprise demands best model always.** Tier-based routing: premium accounts get larger-model floor, priced accordingly.
**Router classifier itself errs.** Rules + confidence escalation + eval per route; misroute rate is a first-class metric with budget.

## Rollout and decision timeline
Weeks 1–2: moment mapping with latency budgets, per-route eval sets, gateway routing by deterministic rules, logging of route decisions. Weeks 3–4: complexity classifier and confidence escalation in shadow mode, comparing routed quality/latency/cost against single-model baseline without user impact. Week 5: A/B routing policy on interactive surfaces with per-surface quality guardrails; async analysis surfaces follow. Gate: p95 latency targets met, quality within two points per surface, misroute rate under 2%, blended cost saving realised. Sensitivity: if escalation rate is very high, classifier thresholds or small-model capability need work before savings are real; if quality holds with more small-model share, expand cautiously. Quarterly route re-evaluation as model prices and capabilities shift; routing table changes go through eval like any launch.

Caching deserves explicit policy within routing: exact-match caches for repeated questions, semantic caches only where stale or approximate answers are safe, and per-tenant cache isolation so one customer's answer never serves another. Cache hit rate is a latency and cost lever, but a wrong cached answer delivered instantly is still wrong. Set freshness TTLs by content type and invalidate on source changes, especially for pricing, policy, and account-specific data.

Routing, done well, is invisible to users and obvious in the cost and latency dashboards.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: escalation creep eats the saving

Verify the blend first: $0.65 \times 0.001 + 0.27 \times 0.008 + 0.08 \times 0.05 = 0.00065 + 0.00216 + 0.004 = \text{USD }0.00681$ per request, an $86.4\%$ saving against USD $0.05$ all-large; at $10$M requests a month that is about USD $68{,}100$ versus USD $500{,}000$. The large-model slice is $8\%$ of traffic but $0.004/0.00681 \approx 59\%$ of cost, so sensitivity concentrates there. If escalation creep shifts $5$ percentage points of traffic from mid to large, cost rises by $0.05 \times (0.05-0.008) = \text{USD }0.0021$ per request, a $31\%$ increase in blended cost from a routing-threshold change nobody may notice. Shifting $10$ points from small to mid adds only $0.10 \times 0.007 = \text{USD }0.0007$ ($10\%$), so guard the large-model gate hardest. Price moves cut both ways: if the large model halves to USD $0.025$, blended cost falls to $0.00065+0.00216+0.002 = \text{USD }0.00481$, but the saving versus all-large narrows and simpler routing may suffice. The quality break-even is sharper. Suppose hard tasks succeed $85\%$ on the large model and $55\%$ misrouted to the small one, a $30$-point penalty, and a successful outcome is worth $V$. Routing stays worthwhile while misroute rate $m$ satisfies

$$
m \times 0.30 \times V < 0.0432
$$

the per-request saving in USD. At $V = \text{USD }2$, $m$ can reach $7.2\%$; at $V = \text{USD }10$ (high-stakes moments), $m$ must stay under $1.44\%$ — stricter than the $2\%$ target, so high-stakes surfaces need a higher model floor regardless of averages. At $10$M requests, each $1\%$ misroute rate is $100{,}000$ hard tasks and about $30{,}000$ extra failures a month; that, not the cost line, is the number to put in front of leadership. Latency sensitivity: p95 first-token improving $2.8$s to $0.7$s only holds while escalation stays rare, because escalated requests pay small-model time plus large-model time.

### Failure drill: the classifier meets a task type it has never seen

Pre-mortem: a product launch introduces a new complex workflow; the complexity classifier, trained on yesterday's traffic, routes it to the small model, escalation confidence stays oddly high, and quality on the new surface collapses while blended dashboards look healthy. Detection thresholds: per-surface quality dropping more than $2$ points (the stated guardrail) on sampled evals; misroute rate in weekly human-labelled samples above $2\%$, or above $1.44\%$ on high-stakes surfaces; escalation rate moving more than $30\%$ relative week over week in either direction; p95 first-token breaching surface budget ($300$ ms autocomplete, $1$s chat); cache hit rate spiking alongside complaint rate, suggesting stale answers served fast. Containment: freeze classifier changes, fall back to deterministic rules with a raised model floor for the affected surface, disable semantic cache for that content type, and open circuit breakers per provider if the trigger is an outage rather than drift. Rollback of a routing policy is a config change, so it should take minutes; the drill fails if the team debates while users absorb bad answers. Re-entry requires the new task type in the eval set and shadow-mode comparison against the single-model baseline.

### 30-60-90 day operating plan

**Days 1-30 (ML Platform leads; Product owns moment map and budgets):** deterministic rule routing by surface, task and tier; per-route eval sets; route-decision logging for cost attribution. Gate: p95 budgets instrumented per surface, blended cost baseline verified against the USD $0.00681$ model. **Days 31-60 (ML Lead owns classifier; SRE owns fallbacks and circuit breakers):** complexity classifier and confidence escalation in shadow mode, cache policy with per-tenant isolation and freshness TTLs. Gate: shadow misroute rate under $2\%$ overall and under the value-derived bound on high-stakes surfaces, escalation rate stable. **Days 61-90 (Product and FinOps jointly; SRE on call for provider degradation):** A/B routing policy on interactive surfaces, then async analysis; enterprise tier floors priced explicitly. Gate: quality within $2$ points per surface, p95 targets met, realised saving within $10\%$ of forecast; quarterly route re-evaluation scheduled as prices and small-model quality move.

### Sources
- Amazon Bedrock documentation: https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html
- Google SRE Book, service best practices: https://sre.google/sre-book/service-best-practices/

## Rubric (/100)
Moment/latency/quality mapping 25 · router and escalation design 30 · quantified cost/latency impact 20 · quality measurement per route 15 · fallback/UX patterns 10.

## 60–90 second closing
"One model cannot be fastest and smartest and cheapest. Map moments: autocomplete needs under 300 milliseconds, chat needs streaming within a second, complex analysis can run async for minutes. Route by rules first, complexity classifier second, confidence escalation third — small model by default, large model when stakes or uncertainty demand. Hypothetically that blends to under a cent per request versus five cents all-large, an 86% saving, while interactive p95 first-token falls from 2.8 to 0.7 seconds. Protect quality with per-route evals and a misroute budget under 2%, stream everything interactive, and fall back gracefully when providers degrade."
