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

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Baseline | Pain quantified in money within 30 days, criteria published |
| Wedges | Two narrow read-only wins with shared foundations |
| Autonomy path | Segment-by-segment, error-cost gated, Risk co-signed |
| Scorecard | Year-end results vs baseline, kill list maintained |

## 60–90 second closing

Year one is about earning the right to bigger bets. I would baseline pain in money within thirty days, ship two read-only wedges — an analyst copilot and a cited support assistant — on shared eval and logging foundations, and expand autonomy only where measured error cost beats human review. Hypothetical savings run to six figures monthly from support deflection alone, but the larger asset is trust: internal users who rely on the system, Risk as co-author, and a scorecard against the original baseline. Flagships come after foundations, not instead of them.
