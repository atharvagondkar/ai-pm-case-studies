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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the case numbers

Basis-point arithmetic decides this roadmap's order. On USD 40B annual volume, one basis point equals $40{,}000{,}000{,}000 \times 0.0001 = \text{USD } 4{,}000{,}000$, so fraud at eight basis points is USD 32M, and the Q2 target of 6.5 basis points saves $1.5 \times 4\text{M} = \text{USD } 6\text{M}$. False-decline recovery of $20\%$ against an USD 18M pool adds USD 3.6M, making combined Q2 value USD 9.6M if both land. Support maths is smaller but surer: 3M contacts at USD 6 cost USD 18M, and a $15\%$ handle-time saving annualises to USD 2.7M.

The trade-off threshold is where sequencing flips. Suppose tighter thresholds cut fraud by one basis point, saving USD 4M, but raise false declines by a relative $25\%$, costing $0.25 \times 18\text{M} = \text{USD } 4.5\text{M}$; net value is negative USD 0.5M despite a prettier fraud chart. Break-even is:

$$
\Delta \text{false-decline cost} = \Delta \text{fraud bps} \times \text{USD } 4\text{M}
$$

So each basis point of fraud reduction can afford at most USD 4M of extra decline cost, about a $22\%$ relative rise in the USD 18M pool. Scenarios: if volume grows $25\%$ to USD 50B, one basis point becomes USD 5M and fraud work outranks everything by more; if fraud improvement reaches only 0.5 basis points, saving USD 2M, while copilot handle-time gains hit $25\%$ worth USD 4.5M, operations deserve the larger team share next quarter. If dispute operations at USD 14M yield even a $10\%$ automation saving, that USD 1.4M rivals a third of a basis point of fraud, justifying Q1 document summarisation. Credit features flip from Q4 candidate to non-goal whenever reason-code coverage or fairness testing cannot pass validation, regardless of projected revenue.

### Failure drill: attack pattern plus decline spiral

Pre-mortem: a credential-stuffing wave pushes fraud from eight toward twelve basis points in a fortnight; the fraud team tightens thresholds globally, false declines jump, merchants complain, and growth leadership demands loosening mid-incident. Detection thresholds: fraud above ten basis points on a seven-day view, false-decline rate up $15\%$ relative, step-up authentication success falling, or complaint volume doubling for a merchant segment. The Fraud Risk Lead owns threshold changes, with the Payments PM arbitrating total cost rather than either metric alone. Containment means segment-specific tightening for attacked BIN ranges and device cohorts instead of global rules, step-up challenges for borderline transactions, and hourly total-cost reporting using the break-even equation above. Rollback restores prior thresholds per segment once attack signals normalise for 48 hours, while challenger models keep scoring in shadow so the incident becomes training and validation data. Regulator-facing reason codes must remain accurate throughout; no emergency rule ships without an explanation path. Merchant-facing teams receive segment-level talking points the same day, so relationship managers explain step-up challenges as protection for legitimate buyers rather than improvising contradictory promises about approval rates.

### 30-60-90 day operating plan

Days 0-30, AI PM with Model Risk: lock value-pool baselines, decision logging, and feature-store hygiene, and pilot the agent copilot; gates are reason-code coverage at $100\%$ for adverse decisions and copilot handle-time trending toward $15\%$. Days 31-60, Fraud ML Lead with Growth PM: ship scoring upgrade and segment thresholds behind shadow evaluation; gates are fraud moving toward 6.5 basis points without false-decline cost breaching the USD 4M-per-basis-point budget. Days 61-90, Merchant PM with Operations: launch onboarding risk assessment and dispute evidence drafting for a merchant cohort; gates are same-day decisions for $70\%$ of applicants, dispute win rate held or improved, and fairness metrics within agreed bounds before any Q4 credit discussion.

### Sources
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [EU AI Act, Regulation 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)

## Rubric (/100)
Value-pool sizing 30 · sequencing and foundations 25 · fraud/decline trade-off 20 · governance/regulatory readiness 15 · non-goals and team allocation 10.

## 60–90 second closing
"In payments, AI value hides in basis points and operations, not demos. Hypothetically fraud costs $32 million, false declines about $18 million, disputes and support another $32 million. My roadmap sequences foundations and a support copilot in Q1, fraud and false-decline optimisation in Q2 — optimising total cost, not fraud alone, with reason codes and fairness testing — merchant onboarding and chargeback automation in Q3, and only then consumer-facing features. Explicit non-goals: autonomous credit decisions and generative financial advice in year one. Every initiative carries a value hypothesis, eval gate and kill criterion, and team allocation follows measured value quarterly."
