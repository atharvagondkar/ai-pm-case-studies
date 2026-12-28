---
title: Build an AI platform or ship point solutions?
group: AI PM Cases
order: 36
---
# Build an AI platform or ship point solutions?

## Prompt, objective and constraints

Six product teams each want AI features this year: summarisation, search, drafting, classification, a support agent and document extraction. Each team proposes its own stack. Leadership asks whether to fund a shared AI platform first. You own the recommendation. Objective: maximise shipped user value over 18 months while controlling duplicated cost and inconsistent safety. Constraints: two platform engineers available, teams will not wait more than a quarter, and model providers change pricing quarterly. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- How similar are the six use cases really — shared retrieval, evals and guardrails, or only a shared logo? I assume three share retrieval/eval needs, three are idiosyncratic.
- What is the cost of delay per team per quarter? Platform purity paid for with missed launches is usually a bad trade.
- Who funds and staffs the platform after launch? Unowned platforms become the seventh point solution.
- What must be consistent for legal reasons — data handling, logging, model approvals?

## Structure

1. Inventory shared versus unique needs across teams. 2. Price duplication honestly, including maintenance. 3. Ship a thin paved road, not a cathedral. 4. Adopt by pull: platform wins teams by being faster, not by mandate.

## Model solution

Map the overlap. Hypothetical inventory: all six teams need model access with logging, cost attribution and PII handling; four need eval harnesses; three need retrieval over company documents; only one needs agent tool-use. So the platform's first slice is boring and universal: a model gateway (routing, fallbacks, per-team budgets, prompt/version logging), an eval toolkit (gold sets, judge plumbing, regression gates), and a retrieval service for the three document teams. Everything else stays with product teams.

Economics: if each team builds its own gateway/eval/retrieval subset at a hypothetical 1.5 engineer-quarters and maintains it at 0.2 engineers, six teams spend 9 engineer-quarters building plus 1.2 engineers ongoing. A platform team of 3 builds the shared slice in 2 quarters (6 engineer-quarters) and maintains at 1 engineer, while each product team spends 0.3 quarters integrating (1.8 total). Saving ≈ 1.2 engineer-quarters in year one and growing thereafter — modest. The bigger prize is risk: one place to enforce data-retention, model allowlists and incident response instead of six interpretations. The bigger danger is delay: if the platform blocks launches by a quarter and each launch is worth a hypothetical $400k/quarter in margin, delay costs $2.4m, dwarfing engineering savings. Hence sequencing: teams ship point solutions on the gateway from week two (gateway is days of work), eval toolkit lands month two, retrieval month four; nobody waits for the full platform.

Governance by pull: publish SLAs (gateway latency overhead under 30ms, eval run under 20 minutes), charge back model spend transparently, and let teams opt out with a written exception that expires. Adoption metric: share of production AI calls through the gateway and share of launches passing eval gates — not platform headcount or roadmap completeness. Kill criteria: if fewer than three teams use retrieval after two quarters, fold it back into the largest consumer team.

## Sensitivity — what would change the decision

Sensitivity check: the platform case flips if only two teams actually ship AI this year — duplication savings vanish and the gateway alone suffices. It also flips if a regulator mandates uniform controls, making the full platform a compliance prerequisite rather than an efficiency choice. Validate team demand with committed launch dates, not enthusiasm in planning meetings. I would review adoption quarterly against the kill criteria and publish the platform's own scorecard — latency overhead, eval turnaround, teams unblocked — so its value is audited like any product it serves.

## Diagram

```text
[Six product teams] --> [Inventory: shared vs unique needs]
                                        |
                    [Thin paved road, shipped in slices]
              gateway (wk 2) --> eval toolkit --> retrieval
                                        |
                    [Teams ship point solutions on top,
                     nobody waits for the full platform]
                                        |
                    [Adoption by pull: faster than building alone]
                                        |
                    [One place for retention, allowlists, incidents]
```

## Two alternates — when each wins

**All point solutions, shared standards only.** Wins when use cases are truly heterogeneous or speed is existential; loses on duplicated safety work and six vendor negotiations. Right for the first two teams, wrong by the sixth. **Full platform first, launches after.** Wins when regulation demands uniform controls before any launch (banking, health); loses a year of learning and usually builds abstractions for imagined needs. Choose only under a hard compliance gate.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× teams, the gateway becomes critical infrastructure: multi-region routing, per-team rate limits and cost circuit-breakers, and eval infrastructure as a service with queueing. Deployment: Bedrock with API Gateway and SageMaker on AWS, Vertex AI with Apigee/Cloud Run on Google Cloud, Azure OpenAI/Foundry with APIM on Azure; centralise logs in CloudWatch/Cloud Logging/Azure Monitor with team-level cost tags, and keep prompts and eval sets in version control so teams can leave the platform without losing their assets.

## Traps

- Building abstractions for the seventh hypothetical team while the first six wait.
- Mandating adoption, which converts a service into a tax and breeds shadow stacks.
- Platform roadmap driven by architecture elegance instead of teams' launch dates.
- No kill criteria, so unused platform components live forever on life support.

## Follow-ups with model answers

**A team says the gateway adds latency they cannot afford. Response?** Measure it together; if overhead breaches the SLA, fix or grant a time-boxed exception with logging parity. Credibility comes from honouring the SLA, not winning the argument.

**How do you stop the platform team becoming a bottleneck?** Self-service by default: API keys, eval templates and retrieval indexes provisioned without tickets; platform engineers consult on exceptions, not approvals.

**When does a point solution graduate into the platform?** When a second team needs it and the first team's implementation generalises without heroics — the rule of two, not anticipation.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: five committed teams is the break-even, delay is the killer

Let $N$ be the number of teams that actually ship AI features this year. Point solutions cost $1.5N$ engineer-quarters to build; the shared slice costs 6 engineer-quarters plus $0.3N$ of integration. Break-even is

$$
1.5N = 6 + 0.3N \quad\Rightarrow\quad N^{*} = \frac{6}{1.2} = 5
$$

At the planned six teams the platform saves $9.0 - 7.8 = 1.2$ engineer-quarters in year one, as stated. At four committed teams it costs $7.2$ versus $6.0$ engineer-quarters — 1.2 quarters worse — and at three teams, $6.9$ versus $4.5$, a 2.4-quarter penalty before maintenance. Maintenance does not rescue a small $N$ quickly: six point solutions need 1.2 engineers ongoing against the platform's 1.0, saving only 0.2 engineers a year, while at three teams point maintenance is 0.6 engineers and the platform is the more expensive option every year it runs. Delay dwarfs all of this. Valuing an engineer-quarter at a hypothetical USD 75,000 loaded, the six-team saving is worth $1.2 \times \text{USD }75{,}000 = \text{USD }90{,}000$. One team delayed by one quarter forfeits USD 400,000 of launch margin, so break-even delay is $90{,}000/400{,}000 \approx 0.23$ team-quarters — roughly three weeks of one team's launch. Even doubling engineer cost to USD 150,000 per quarter only raises tolerable delay to about six team-weeks. The one scenario that flips the platform to clearly right is model-spend governance: if combined model spend reached a hypothetical USD 1m per quarter and gateway routing, caching and budget caps saved 10%, that is USD 100,000 per quarter, USD 400,000 a year, exceeding the engineering saving several times over. Until spend is that large, the platform must earn adoption through speed, never through mandate.

### Failure drill: the gateway becomes the outage everyone shares

Pre-mortem: a gateway routing change sends three teams' traffic to a cheaper model with silently worse quality, latency overhead breaches the 30ms SLA during a launch week, and two teams quietly wire direct provider keys to escape — recreating the shadow stacks the platform existed to prevent. Detection: gateway p95 overhead above 30ms, error-budget burn alerting on gateway availability, share of production AI calls through the gateway falling below 70%, exception requests doubling quarter on quarter, eval turnaround above 20 minutes, and per-team model spend or quality scores shifting more than 10% week on week without a team-side release. Containment privileges unblocking over purity: roll back the routing change, grant time-boxed direct-access exceptions with logging parity, and downgrade eval gates from blocking to advisory until turnaround recovers. Platform Engineering publishes an incident note naming which teams were affected and what quality regression, if any, reached users; FinOps reconciles spend during the bypass window so chargeback stays trusted. The drill closes only when overhead and turnaround are back inside SLA for two consecutive weeks and the bypassing teams have returned voluntarily — forced return would prove the platform is a tax, not a paved road.

### 30-60-90 day operating plan

- **Days 0–30 — gateway first.** Owner: Platform Product Manager, with Platform Engineering Lead. Ship model routing, fallbacks, per-team budgets and prompt logging; confirm committed launch dates from all six teams. Gate: at least five teams committed in writing, gateway overhead under 30ms p95, first team live by week two.
- **Days 31–60 — eval toolkit.** Owner: Platform Engineering Lead, with Security and Legal. Release gold-set templates, judge plumbing and regression gates; publish data-retention and model-allowlist defaults. Gate: eval run under 20 minutes, four teams passing gates before launch, exception process live with expiry dates.
- **Days 61–90 — retrieval, then judgement.** Owner: Platform Product Manager, with FinOps and the three document teams. Ship retrieval for the teams that need it and publish the platform scorecard: adoption share, latency, eval turnaround, spend saved. Gate: retrieval adopted by at least two teams by end of quarter two or it folds into its largest consumer, per the kill criteria.

### Sources

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Overlap analysis | Shared vs unique needs inventoried across teams |
| Economics | Duplication and delay both priced; delay usually dominates |
| Sequencing | Gateway first, evals second, retrieval third; nobody blocked |
| Governance | Adoption by pull, SLAs, expiring exceptions, kill criteria |

## 60–90 second closing

I would fund a thin platform and forbid it from blocking launches. The gateway ships in weeks, evals and retrieval follow, and product teams keep everything idiosyncratic. On hypothetical numbers the engineering saving is real but modest; the decisive factors are uniform safety controls and not delaying six launches, which would cost far more than duplication. Adoption is earned through SLAs and self-service, measured by production traffic and eval-gated launches. A platform teams route around is worse than none — so we build the paved road where teams already walk.
