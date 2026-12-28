---
title: AI costs doubled overnight
group: AI PM Cases
order: 12
---
# AI costs doubled overnight

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your AI feature's monthly bill jumped from $80k to $165k in one month. Leadership wants answers and cuts without killing growth. Objective: attribute the increase, cut waste, and install cost governance. Constraints: usage is growing legitimately, some enterprise contracts promise the feature, quality regressions would churn key accounts.

## Clarifying questions
- Cost decomposition: volume, tokens per request, model mix, price changes, retries?
- Which features/tenants/users drive the increase; any abuse or runaway automation?
- Revenue attached to AI usage — is cost per successful outcome actually worse?
- What changed in product: prompts, context length, defaults, new surface?
- Contractual commitments on model quality or feature availability?

## Structure
1. Decompose: price × volume × tokens × mix, by feature and tenant.
2. Separate good growth from waste (retries, oversized context, wrong model tier).
3. Cut in order of least quality impact; validate with evals.
4. Governance: budgets, alerts, unit-cost dashboard.

## Model solution
Hypothetical decomposition of the $85k increase:
- Volume growth +30% users: +$24k — good, if revenue followed.
- Prompt/context growth: a release added full conversation history, input tokens/request up 85%: +$31k — mostly waste.
- Model mix: a routing bug sent 40% of simple classification to the large model: +$18k — pure waste.
- Retries/timeouts: p95 latency rose, client retries tripled billed calls on one surface: +$7k — waste.
- One tenant's automation loop: 2.1M calls in 9 days: +$5k — abuse/runaway.

So ~$61k of $85k is waste; only $24k is growth. Cost per successful outcome is the governing metric: hypothetically it rose from $0.41 to $0.72 while success rate was flat — that is the number leadership should watch, not the raw bill.

Cut plan, sequenced by quality risk:
1. **Fix routing** (classification → small model): saves ~$18k/month; eval confirms parity on that task.
2. **Context discipline:** summarise history, cap context, retrieve relevant turns only; input tokens back down ~60%: saves ~$25k; quality eval on long-conversation slice before/after.
3. **Retry/idempotency fix + per-tenant rate limits and anomaly alerts:** saves ~$12k and prevents recurrence.
4. **Caching:** exact/near-duplicate prompts (common support questions) cached; semantic cache with conservative threshold: saves ~$6k.
5. **Output caps:** summaries capped at needed length; stop sequences; saves ~$4k.
Total ≈ $65k/month savings, bringing bill to ~$100k with 30% more users than the $80k baseline — unit cost below original.

Governance: per-feature and per-tenant cost dashboards, budget alerts at 50/80/100% of forecast, cost-per-outcome in launch reviews, prompt/context changes treated as cost changes requiring estimate, monthly model-mix review as prices fall. Enterprise contracts: protect quality tiers contractually promised; cut waste behind them, not the promised capability.

Communication: one-page attribution for leadership — growth vs waste, cuts with eval evidence, new forecast, guardrails. No panic quality cuts.

## Diagram

```text
[AI bill] --> [Decompose: price x volume x tokens x mix]
                        by feature + tenant
                              |
              +---------------+---------------+
              | growth                        | waste
              v                               v
        [Keep, if revenue]   [Routing fix | context cap | retry fix
                              | cache | output caps | tenant limits]
                              v
              [Eval check per cut] --> [Cost / successful outcome]
                              |
                    [Budget alerts 50/80/100%]
```

## Two alternates, and when each wins
- **Switch everything to the cheapest model.** Wins if evals show parity across tasks; loses if quality drop churns enterprise accounts worth more than savings.
- **Raise prices / meter usage immediately.** Wins if unit economics are structurally negative; loses if the problem is waste — customers should not pay for your routing bug.

## Metrics and guardrails
Cost per successful outcome by feature, tokens/request distribution, model-mix %, retry rate, cache hit rate, top-tenant cost concentration. Guardrails: quality eval scores per cut, latency p95, enterprise-account success rate unchanged.

## Scaling and deployment — AWS / GCP / Azure
Use native cost tooling plus your own metering: AWS Cost Explorer + Bedrock logs, GCP Billing + Vertex AI usage, Azure Cost Management + Azure OpenAI metrics — but per-tenant attribution requires tagging every request with tenant/feature in your gateway, whichever cloud. A model gateway (own or vendor) centralises routing, caching, budgets.

## Traps
- Cutting quality before attributing cost.
- Watching total bill while ignoring cost per outcome.
- Context windows treated as free because they are available.
- No per-tenant limits until one automation loop bills you.
- Prompt changes shipped without cost estimate or eval.

## Follow-ups, with answers
**Leadership wants bill back to $80k flat.** Show that with 30% user growth that means unit cost 38% below baseline — possible only with quality cuts; offer $100k with better unit cost and growth intact.
**Small model eval is 2 points worse on classification.** Price the 2 points: error cost vs $18k/month; route low-confidence cases to large model, capturing most savings.
**Tenant loop was a paying customer.** Rate-limit with notice and a legitimate bulk tier; convert runaway usage into a contract conversation.
**Prices fall next quarter anyway.** Governance still pays; cheaper tokens invite context bloat that re-inflates the bill.

## Rollout and decision timeline
Week 1: attribution report from request-level logs tagged by feature, tenant, model, and tokens; if tagging gaps exist, that instrumentation is the first fix, because unattributed cost cannot be governed. Week 2: routing fix and retry/idempotency fix ship behind eval checks — these are pure waste with no quality debate. Weeks 3–4: context discipline with quality eval on long-conversation slices, caching with conservative thresholds, per-tenant limits with customer notice where needed. Leadership update at week 4: new run-rate, cost per successful outcome versus baseline, remaining waste, and forecast under growth scenarios. Sensitivity: if volume growth is actually 60% rather than 30%, the bill target rises but unit-cost conclusion stands; if context cuts hurt quality on the long tail, tier context by task value instead of uniform caps. Monthly cost review becomes a standing ritual with feature owners, not a finance ambush.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: growth, waste and the price of two quality points

The bill rose from USD 80,000 to USD 165,000, an increase of USD 85,000, of which USD 24,000 is volume growth and about USD 61,000 is waste. Cost per successful outcome rose from USD 0.41 to USD 0.72, a $\frac{0.72-0.41}{0.41}\approx75.6\%$ deterioration while success rate was flat, which is the number that proves waste rather than growth. The cut plan saves roughly USD 65,000, landing near USD 100,000 with 30% more users; unit cost relative to baseline is then $\frac{100{,}000/1.30}{80{,}000}\approx0.962$, about 4% below the original, so leadership's demand for a flat USD 80,000 would require unit cost $\frac{80{,}000/1.30}{80{,}000}\approx0.769$ of baseline, a 23% unit cut beyond removing waste, which is where quality or growth must give. Scenario two changes growth: if volume actually rose 60% rather than 30%, the growth-justified bill is $80{,}000\times1.60=\text{USD }128{,}000$ before waste, and a USD 100,000 landing would imply deep unit savings that should prompt suspicion about quality. Scenario three weakens context discipline: if capping history recovers only half the assumed USD 25,000, savings fall to about USD 52,500 and the bill lands near USD 112,500, still defensible if long-conversation quality holds, but the forecast must say so. The small-model trade-off can be priced directly. Routing classification back saves USD 18,000 a month; if the small model is 2 points worse, extra errors are $0.02\times N$ for $N$ classifications, and break-even error cost is:

$$
c^{*}=\frac{18{,}000}{0.02N}
$$

At $N=1{,}000{,}000$ classifications, $c^{*}=\text{USD }0.90$ per extra error; if a misclassification costs more than that in rework, route low-confidence cases to the large model and keep only part of the saving. Caching and output caps, USD 6,000 plus USD 4,000, are the most fragile savings because hit rates and answer lengths drift with traffic mix.

### Failure drill: the loop returns through a new surface

Pre-mortem: per-tenant limits stop the original automation loop, but a customer's new integration retries through a second API key, context caps quietly truncate enterprise conversations, and a semantic cache serves a stale support answer after a policy change. Detection is per-tenant and per-feature cost dashboards, tokens per request distribution, model-mix percentage, retry rate, cache hit rate with stale-answer reports, and budget alerts at 50%, 80% and 100% of forecast. Thresholds are any tenant exceeding twice its seven-day median daily cost, retry rate above 2% of billed calls, input tokens per request up 20% week on week, or enterprise success rate falling while cost per outcome improves, which signals quality being bought down. Containment rate-limits the tenant with customer notice and a bulk-tier offer, disables semantic cache for policy-sensitive topics, restores larger context for contracted enterprise tiers, and freezes prompt changes until attribution is clean. Rollback is selective: routing and retry fixes stay, because they are pure waste, while context and cache changes revert per feature if evals or enterprise success rates breach guardrails. The incident review must add the new surface to metering before limits are relaxed.

### 30-60-90 day operating plan

Days 0-30, owner Product Manager with Platform and FinOps: tag every request by tenant, feature, model and tokens, publish the growth-versus-waste attribution, and ship routing plus retry and idempotency fixes behind eval checks, targeting the USD 18,000 and USD 12,000 waste lines first. Days 31-60, owner ML Engineering with Enterprise Customer Success: roll out context discipline, caching and output caps feature by feature, gating each on quality evals, latency p95 and enterprise success rate, with per-tenant limits communicated before enforcement. Days 61-90, owner FinOps with feature owners: run the first monthly model-mix and cost-per-outcome review, set budget alerts at 50%, 80% and 100%, and require a cost estimate for every prompt or context change in launch reviews. Success at day 90 is a run-rate near USD 100,000 at 30% higher volume, cost per successful outcome at or below USD 0.41, and no enterprise quality regression.

### Sources
- AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- Google Cloud Architecture Framework: https://cloud.google.com/architecture/framework

## Rubric (/100)
Cost decomposition 30 · waste vs growth separation 20 · sequenced cuts with evals 25 · governance/unit metrics 15 · stakeholder communication 10.

## 60–90 second closing
"Do not cut first; attribute first. Hypothetically, of the $85k increase, $24k is real user growth and about $61k is waste: context bloat from a release, a routing bug sending simple classification to the large model, retries, and one tenant's automation loop. Fixing routing, disciplining context, adding idempotency and per-tenant limits, and caching saves roughly $65k a month with evals proving quality holds — landing near $100k with 30% more users, so cost per successful outcome ends below where we started. Then governance: per-tenant metering, budget alerts, and cost-per-outcome in every launch review, so the next doubling is caught in a day, not a month."
