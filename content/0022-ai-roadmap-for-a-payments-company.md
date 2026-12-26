---
title: AI roadmap for a payments company
group: AI PM Cases
order: 22
---
# AI roadmap for a payments company

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
You are the new AI PM at a payments company. Leadership wants an AI roadmap for the next 12 months. Objective: sequence initiatives by value, risk, and readiness in a regulated, trust-critical business. Constraints: fraud losses and false declines both cost money, regulators require explainability for credit/fraud decisions, legacy core systems, limited ML team.

## Clarifying questions
- Business priorities: growth, loss reduction, cost, new revenue?
- Current fraud loss rate, false-decline rate, dispute/chargeback cost?
- Data assets: transaction history, device signals, merchant data, support transcripts?
- Regulatory obligations by market: explainability, model risk management, data residency?
- Team capacity and build/buy posture?

## Structure
1. Value pools sized in money: fraud, false declines, operations, merchant experience, new products.
2. Score initiatives: value × confidence ÷ effort, with risk/regulatory gate.
3. Sequence: foundations first where they unblock multiple bets.
4. Governance: model risk, evals, human oversight per decision type.

## Model solution
Hypothetical sizing: $40B annual volume; fraud losses 8 bps = $32M; false declines: 2.1% of good transactions declined, each costing margin and churn — recoverable value estimated $18M; disputes operations cost $14M/year; support contacts 3M/year at $6 = $18M; merchant onboarding manual review 6 days, costing conversion.

Roadmap by quarter:
- **Q1 foundations + quick wins:** model/eval platform basics (feature store hygiene, offline/online consistency, decision logging), support copilot for agents (human-in-loop, low regulatory risk), dispute document summarisation. Value: agent handle time −15% hypothetical ≈ $2.7M annualised; foundations unblock everything else.
- **Q2 fraud and false-decline optimisation:** gradient-boosted/ML scoring upgrade with explainability (reason codes), threshold optimisation per segment, step-up authentication instead of hard decline for borderline. Target: fraud 8→6.5 bps ($6M) and false declines −20% relative ($3.6M) — note the trade-off curve; optimise total cost, not fraud alone.
- **Q3 merchant experience:** AI onboarding risk assessment with human review for edge cases (6 days → same day for 70%), merchant insights/reporting assistant, chargeback representment drafting with evidence assembly.
- **Q4 new value:** credit/lending decision support only if explainability and fairness testing mature; consumer-facing AI features (spending insights) with strict advice boundaries.

Governance throughout: model risk management (validation, challenger models, drift monitoring), fairness testing across protected groups where applicable, reason codes for adverse decisions, human override paths, audit trails. Every initiative has owner, value hypothesis, eval gate, and kill criterion.

Explicit non-goals year one: autonomous credit decisions, generative customer advice on financial products, replacing core processing. Saying no protects the yeses.

Team allocation hypothetical: 40% fraud/declines, 25% operations/support, 20% merchant, 15% platform/governance. Rebalance quarterly by measured value, not enthusiasm.

## Diagram

```text
[Value pools: fraud | false declines | disputes | support | onboarding]
                              |
                    [Score: value x confidence / effort
                     + regulatory risk gate]
                              |
        Q1 foundations+copilot --> Q2 fraud/declines --> Q3 merchant
                              |
                              v
                    Q4 credit/new value (only if explainability ready)
                              |
              [Model-risk governance, reason codes, kill criteria]
```

## Two alternates, and when each wins
- **GenAI-first roadmap (chatbots everywhere).** Wins for demo-driven fundraising; loses in payments where fraud/decline economics dwarf chat savings and regulators scrutinise decisions.
- **Buy everything from vendors.** Wins for speed in commodity areas (document OCR, support copilot); loses on fraud differentiation where proprietary data is the moat.

## Metrics and guardrails
Fraud bps, false-decline rate, total cost of fraud+declines, dispute win rate and ops cost, support handle time/CSAT, onboarding time/conversion. Guardrails: fairness metrics, reason-code coverage, model drift, complaint rates, regulatory findings.

## Scaling and deployment — AWS / GCP / Azure
Real-time scoring latency budget (hypothetical <100ms added) drives architecture: feature store, low-latency inference (SageMaker/Vertex/Azure ML or self-hosted), decision logging to warehouse. Data residency and PCI scope: card data tokenised, AI systems work on tokens/features, never raw PANs in prompts.

## Traps
- Roadmap as feature list without value sizing.
- Optimising fraud down while false declines quietly cost more.
- GenAI demos crowding out ML economics.
- Explainability/fairness as afterthought in regulated decisions.
- No foundations quarter; every team rebuilds features and evals.

## Follow-ups, with answers
**CEO wants a consumer chatbot first.** Show value pools: support copilot captures much of the saving with human oversight; consumer advice carries regulatory risk — sequence it Q4 with boundaries.
**Fraud team and growth team fight over thresholds.** Total-cost optimisation with shared metric; segment thresholds by risk/value.
**Regulator asks how decisions are explained.** Reason codes, validation docs, challenger results, audit trail — governance built in Q1 pays off.
**Vendor promises fraud reduction.** Pilot on historical + shadow live traffic with our cost matrix; pay on measured bps improvement.

## Rollout and decision timeline
Quarterly roadmap reviews re-score initiatives on measured value, not launch announcements: fraud bps and false-decline cost, operations savings, onboarding conversion, each against the hypothesis made when funded. Q1 foundation work is protected from feature raids; its payoff is measured in later initiatives' speed and eval quality. Hiring and vendor decisions follow the roadmap: fraud ML depth in-house, commodity document and support tooling bought where sensible. Regulatory engagement is scheduled, not reactive — model risk documentation and fairness testing results shared with compliance before launches that need them. Sensitivity: if fraud losses spike from a new attack pattern, roadmap flexes to defence within the quarter and merchant features slip; if false-decline recovery beats forecast, growth investment accelerates. The roadmap is a portfolio with rebalancing rules, presented to leadership as value pools and trade-offs rather than a feature calendar.

Roadmap credibility also needs capacity honesty: name the teams, their current commitments, and what stops to make room. A twelve-month roadmap that assumes the same engineers deliver fraud, merchant, support, and platform work in parallel is a wish list. Present leadership with the trade-off explicitly — for example, accelerating consumer features by a quarter delays false-decline recovery worth a stated amount — and let them choose with numbers attached. Recorded trade-offs protect the roadmap when priorities are relitigated mid-year.

## Rubric (/100)
Value-pool sizing 30 · sequencing and foundations 25 · fraud/decline trade-off 20 · governance/regulatory readiness 15 · non-goals and team allocation 10.

## 60–90 second closing
"In payments, AI value hides in basis points and operations, not demos. Hypothetically fraud costs $32 million, false declines about $18 million, disputes and support another $32 million. My roadmap sequences foundations and a support copilot in Q1, fraud and false-decline optimisation in Q2 — optimising total cost, not fraud alone, with reason codes and fairness testing — merchant onboarding and chargeback automation in Q3, and only then consumer-facing features. Explicit non-goals: autonomous credit decisions and generative financial advice in year one. Every initiative carries a value hypothesis, eval gate and kill criterion, and team allocation follows measured value quarterly."
