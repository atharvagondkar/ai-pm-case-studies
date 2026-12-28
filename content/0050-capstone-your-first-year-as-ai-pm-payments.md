---
title: Capstone: your first year as AI PM, payments
group: AI PM Cases
order: 50
---
# Capstone: your first year as AI PM, payments

## Prompt, objective and constraints

You join a payments company as its first AI product manager. Leadership expects an AI roadmap in 30 days and results in a year. Assets: rich transaction data, fraud and support pain, strict regulation, and engineering scepticism after a failed chatbot. You own the first-year plan. Objective: sequence wins that fund credibility, build the eval and data foundations, and avoid the flagship-demo trap. Constraints: one ML engineer, one data engineer, shared platform team, and model-risk review for anything touching money movement. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Where is measurable pain today — fraud losses, support cost, merchant churn, manual review? I assume fraud operations and support dominate.
- What may AI touch in year one: read-only assistance, recommendations, or autonomous actions? Regulation and trust say start read-only.
- What data is usable — labelled outcomes, consent, retention — and what is a swamp?
- Who must believe by month three for the programme to survive: CFO, risk, engineering?

## Structure

1. Listen and baseline for 30 days; publish pain in money. 2. Ship two narrow, measurable wins in two quarters. 3. Build eval, logging and model-risk foundations as you go. 4. Earn the right to autonomy with evidence, segment by segment.

## Model solution

Days 1–30: shadow fraud analysts, support agents and merchant operations; baseline the pain in currency. Hypothetical findings: fraud losses $18m/year with 2.1% false-positive rate on blocked transactions annoying good customers; support handles 140,000 contacts/month at $6.80 each, 38% status questions ('where is my payout?'); analysts spend 11 hours/week assembling case evidence manually. Publish this baseline and the selection criteria — value, data readiness, risk, time-to-proof — before proposing solutions. Credibility starts with arithmetic leadership recognises.

Quarters 1–2, two wedges. Wedge A: analyst copilot that assembles case evidence and drafts summaries — read-only, human decides. Target: evidence assembly from 35 to 8 minutes per case across 9,000 cases/month, saving roughly 4,050 analyst-hours monthly, with accuracy audited against analyst judgement. Wedge B: support answer assistant over approved help content with citations and human handoff, targeting status-question deflection of 45% with CSAT guardrails; hypothetical saving 140,000 × 38% × 45% × $6.80 ≈ $163k/month. Both wedges share foundations: eval sets with golden cases, full interaction logging, PII handling, and a model-risk pack template reused for every later launch.

Quarters 3–4, earn autonomy in slices: low-value dispute evidence auto-submission where win-rate parity is proven, fraud-score explanations for analysts, merchant-facing payout predictions. Each autonomy step requires measured error cost below human-review cost in that segment, signed off with Risk. Year-end scorecard: money saved/lost avoided, false-positive change, deflection with CSAT held, eval coverage, and incidents — reported against the day-30 baseline.

Team and governance: hire or borrow an eval-minded engineer before a second ML engineer; weekly demo of working software on real (sanitised) cases, never slideware; a kill list reviewed quarterly so zombie pilots die. The failed chatbot's lesson is honoured explicitly: no customer-facing autonomy until internal users trust the system with their own work.

## Sensitivity — what would change the decision

Sensitivity check: if fraud losses dwarf support costs, wedge order flips and analyst tooling leads; if data labels are too poor for either wedge, quarter one becomes data remediation with a smaller visible win to maintain momentum. The sequencing principle survives either way: read-only before autonomous, internal trust before customer exposure, baselines before claims. I would re-run the pain baseline at month six — organisations change, and a roadmap still aimed at last year's pain is a credibility risk.

## Diagram

```text
[Days 1-30: shadow analysts/support, baseline pain in money]
                              |
              +---------------+---------------+
              v                               v
 [Wedge A: analyst copilot,     [Wedge B: support answers,
  read-only, human decides]      cited, human handoff]
              |                               |
              +---------------+---------------+
                              v
        [Shared foundations: evals, logging, PII, model-risk pack]
                              |
              [Earn autonomy segment by segment, with evidence]
```

## Two alternates — when each wins

**Flagship customer-facing agent first.** Wins on visibility if it works; loses catastrophically on trust if it errs with money, and usually lacks eval foundations. Choose only with proven internal systems beneath it. **Buy vendor solutions for both wedges.** Wins on speed and proven compliance artefacts; loses data learning and margin at scale. Choose for commodity support deflection, build where transaction data is the edge.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× transaction volume, feature freshness for fraud signals and inference latency in the payment path dominate; keep year-one AI out of the synchronous payment flow entirely. Deployment: models and copilots on Bedrock/SageMaker, Vertex AI, or Azure OpenAI/Foundry inside the payments VPC/VNet; transaction features via Kinesis/Pub/Sub/Event Hubs; immutable audit logs to S3/GCS/Blob; model registry with approval workflow satisfying model-risk review on whichever cloud the company already runs.

## Traps

- Announcing an AI strategy before baselining pain in money.
- Customer-facing autonomy before internal trust and evals exist.
- Two wedges, two stacks — foundations rebuilt per project.
- Reporting deflection or accuracy without CSAT, false positives or error cost.

## Follow-ups with model answers

**CFO asks for ROI by month six. Answer?** Wedge B deflection savings and Wedge A analyst hours against programme cost, with the baseline published on day 30 so the comparison is honest.

**Risk blocks the analyst copilot over data access. Path?** Read-only scoped access, full logging, sanitised evaluation data, and Risk co-owning the accuracy audit; make their sign-off a design input, not a final hurdle.

**A wedge misses its target. Kill or persevere?** Pre-committed criteria decide: if deflection or time saving is under half target after two improvement cycles, kill it publicly and reallocate — credibility compounds.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the two wedges

Wedge B's headline saving rests on three multipliers: $140{,}000$ monthly contacts, $38\%$ status questions, $45\%$ deflection at USD 6.80 per contact. The addressable pool is $140{,}000 \times 0.38 = 53{,}200$ contacts, so monthly saving as a function of deflection $d$ is:

$$
S(d) = 53{,}200 \times d \times 6.80 \approx 361{,}760\,d \text{ USD per month}
$$

At $d = 20\%$ that is about USD 72,400 a month; at the case's $d = 45\%$, about USD 162,800; at $d = 60\%$, about USD 217,100. If the loaded programme cost (pod, platform share, model-risk overhead) is assumed at USD 90,000 a month for sensitivity purposes, break-even deflection is $d^* = 90{,}000 / 361{,}760 \approx 24.9\%$. Below roughly $25\%$ sustained deflection with CSAT held, Wedge B alone does not fund the programme and the CFO conversation must lean on Wedge A; above $45\%$, support alone carries year one. Note deflection bought by frustrating users into abandoning contact would inflate $d$ while destroying trust, which is why the CSAT guardrail is a veto, not a footnote.

Wedge A is linear in minutes saved: $9{,}000$ cases monthly, from $35$ to $8$ minutes, returns $9{,}000 \times 27 / 60 = 4{,}050$ analyst-hours. If the copilot only reaches $20$ minutes, the return falls to $9{,}000 \times 15/60 = 2{,}250$ hours; at an assumed loaded USD 35 per analyst-hour that is the difference between about USD 141,800 and USD 78,800 a month. The wedge-order flip is also computable: fraud losses of USD 18 million a year mean each $1\%$ reduction is worth USD 180,000 a year, so a fraud intervention must cut losses by $1{,}953{,}000 / 18{,}000{,}000 \approx 10.9\%$ to match Wedge B's annualised saving at target deflection — a high bar that justifies starting with analyst tooling rather than autonomous fraud decisions, unless the $2.1\%$ false-positive rate is costing more in churn than the fraud itself, which the day-30 baseline must price explicitly.

### Failure drill: the confident wrong payout date

Pre-mortem: the support assistant, asked where a payout is, synthesises a plausible arrival date from stale help content instead of citing a live status; screenshots circulate and merchants plan cash flow around fiction. Detection: sampled answer audits showing uncited or mis-cited status claims above $0.5\%$ of status answers, CSAT on deflected contacts dropping more than $3$ points against the human-handled baseline, and repeat-contact rate within $72$ hours rising above its pre-launch level. Containment: a kill switch reverts status questions to human handoff and approved static content within the hour, the offending content source is frozen, and affected merchants identified from interaction logs receive a correction. Rollback covers prompt, retrieval index and model version as one pinned bundle, because rolling back only the model while leaving the stale index recreates the failure. The analyst copilot has its parallel drill — a summary that omits an exculpatory transaction — caught by the accuracy audit against analyst judgement, with the same freeze-and-revert path owned by Fraud Operations.

### 30-60-90 day operating plan

Days 1–30 (AI PM with Fraud Operations and Support Operations leads): shadow analysts and agents, publish the pain baseline in money and the selection criteria, and agree read-only scope with Model Risk. Gate: baseline signed by Finance and Risk; no solution announced before it exists. Days 31–60 (ML engineer and data engineer, AI PM owning evals): build golden eval sets for both wedges, interaction logging and PII handling, and pilot the analyst copilot with a named analyst cohort. Gate: evidence-assembly time trending from $35$ toward $8$ minutes with audited summary accuracy at or above analyst agreement thresholds; support assistant in shadow mode only. Days 61–90 (AI PM with Support Operations and the CFO sponsor): launch cited support answers to a limited segment, report deflection, CSAT and repeat-contact rate weekly against baseline, and run the first kill-list review. Gate: deflection path consistent with at least the $25\%$ break-even trajectory, CSAT within $3$ points of baseline, zero uncited status answers in audit samples; miss any leg and expansion pauses, however good the demo looks.

### Sources

- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- European Union, Regulation (EU) 2024/1689 (AI Act): https://eur-lex.europa.eu/eli/reg/2024/1689/oj

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Baseline | Pain quantified in money within 30 days, criteria published |
| Wedges | Two narrow read-only wins with shared foundations |
| Autonomy path | Segment-by-segment, error-cost gated, Risk co-signed |
| Scorecard | Year-end results vs baseline, kill list maintained |

## 60–90 second closing

Year one is about earning the right to bigger bets. I would baseline pain in money within thirty days, ship two read-only wedges — an analyst copilot and a cited support assistant — on shared eval and logging foundations, and expand autonomy only where measured error cost beats human review. Hypothetical savings run to six figures monthly from support deflection alone, but the larger asset is trust: internal users who rely on the system, Risk as co-author, and a scorecard against the original baseline. Flagships come after foundations, not instead of them.
