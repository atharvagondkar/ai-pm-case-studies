---
title: DAU up 20%, revenue down 8% after AI launch
group: AI PM Cases
order: 27
---
# DAU up 20%, revenue down 8% after AI launch

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
After launching an AI feature, daily active users rose 20% but revenue fell 8%. Leadership is split: growth team celebrates, finance wants rollback. Objective: diagnose causal mechanism and decide keep, fix, or rollback. Constraints: launch coincided with marketing campaign, AI feature is free, monetisation is ads/subscription mix.

## Clarifying questions
- Revenue decomposition: which stream fell — ads, subscriptions, transactions?
- DAU quality: new vs returning, geography, platform, session depth?
- What did AI feature replace in user journey (paid actions, ad views)?
- Holdout/control availability; campaign timing confounds?
- Unit economics: AI cost per DAU added?

## Structure
1. Decompose DAU and revenue by segment/cohort/stream.
2. Hypotheses: cannibalisation, low-value user influx, engagement without intent, pricing leakage.
3. Causal tests: holdout, geo split, feature-flag cohort analysis.
4. Decision with monetisation fix options.

## Model solution
Hypothetical decomposition: DAU 1.0M → 1.2M. New DAU are disproportionately free-tier, low-intent users attracted by AI novelty (campaign-driven); revenue per DAU fell from $0.50 to $0.383 (−23%), total revenue $500k → $460k/day. Existing-user revenue also dipped 3%: AI answers satisfy queries that previously generated ad clicks/transactions — cannibalisation. Subscription conversion fell because AI feature, formerly a paid-tier differentiator in beta, launched free to all — pricing leakage.

So three mechanisms stack: mix shift (low-value DAU), cannibalisation (AI replaces monetised actions), and paywall removal. None implies AI feature is bad; all imply launch design ignored monetisation.

Diagnosis validation: compare cohorts exposed vs holdout region (hypothetical geo holdout shows revenue −1% vs −8% in launched regions, DAU +4% vs +20% — AI caused both). Session analysis: AI users complete tasks faster with fewer page views — good for users, bad for ad model. Retention of new DAU at day 7 is 9% vs 22% baseline — novelty influx, not durable growth.

Fix options, quantified:
- **Monetise AI directly:** premium tier includes advanced AI; free tier gets limited AI (e.g. 10 uses/day). Hypothetical: 3% of DAU convert at $8/month = $288k/month; protects subscription differentiator.
- **Redesign cannibalised surfaces:** AI answers include sponsored/transactional modules where appropriate and disclosed; recover part of ad/transaction revenue without degrading answers.
- **Target quality DAU:** cut campaign spend acquiring low-retention users; judge growth on retained, revenue-weighted DAU.
- **Cost control:** AI cost hypothetically $0.06/DAU/day × 1.2M = $72k/day — material against revenue decline; route/cache to cut unit cost.

Decision: keep feature, fix monetisation and acquisition quality; rollback only if holdout shows existing-user revenue decline persists after monetisation fixes and retention of AI cohort stays poor. Set 6-week targets: revenue per DAU back to ≥$0.47, day-7 retention of AI cohort ≥15%, subscription conversion recovered.

## Diagram

```text
[DAU +20%] ----+--> [Decompose by cohort: new vs existing,
[Revenue -8%] --+     free vs paid, revenue stream]
                              |
              [Hypotheses: mix shift | cannibalisation |
               paywall removal | low-intent influx]
                              |
                    [Geo holdout / cohort causal test]
                              |
              [Fix monetisation: premium AI, sponsored modules,
               quality-DAU targeting, unit-cost cuts]
```

## Two alternates, and when each wins
- **Rollback AI feature.** Wins if cannibalisation is structural and unmonetisable (AI replaces core paid product); loses growth and competitive position.
- **Keep free, chase scale.** Wins if network effects/retention eventually monetise and runway allows; loses if novelty DAU churns and costs remain.

## Metrics and guardrails
Revenue per DAU by cohort, retained DAU (day-7/30), conversion by tier, cannibalised-action rate, AI cost per retained user, LTV/CAC of AI-acquired cohort. Guardrail: existing-user revenue decline monitored weekly vs holdout.

## Scaling and deployment — AWS / GCP / Azure
Experiment infrastructure: feature flags with geo/cohort holdouts, revenue attribution joined to exposure logs in warehouse. Model serving cost optimisation (routing/caching) on Bedrock/Vertex/Azure OpenAI; cost per DAU dashboard alongside revenue per DAU.

## Traps
- Celebrating DAU without revenue/retention quality.
- Launching formerly-paid differentiator free without pricing analysis.
- Attributing all change to AI when campaign confounds.
- Averaging new novelty users with core users.
- Ignoring AI serving cost in unit economics.

## Follow-ups, with answers
**Growth team says revenue lags DAU.** Test with cohort LTV curves; if day-30 retained revenue per acquired user is below CAC + AI cost, lag story fails.
**Finance wants immediate paywall.** Metered free tier preserves funnel; hard paywall kills learning and word-of-mouth — stage it.
**Cannibalisation is user value.** True — then monetise the value directly (subscription) rather than forcing ad clicks; align business model with user benefit.
**Holdout regions differ.** Matched-pair analysis and pre-period adjustment; imperfect evidence beats confident guessing.

## Rollout and decision timeline
Week 1: decomposition by cohort, stream, and tier; geo-holdout comparison; AI cost per DAU added to the same dashboard as revenue per DAU. Weeks 2–3: monetisation fixes designed — metered free AI, premium differentiators restored, answer-surface modules tested for revenue recovery without quality loss. Acquisition spend reallocated toward retained-user channels; campaign judged on day-30 revenue per acquired user. Week 6 gate: revenue per DAU, AI-cohort retention, subscription conversion, and existing-user revenue versus holdout decide keep-and-scale versus deeper restructuring. Sensitivity: if new DAU retention improves as novelty cohort matures, scale story strengthens; if cannibalisation deepens with usage, direct monetisation must accelerate. Leadership reporting switches to retained, revenue-weighted users so the next launch cannot win on vanity DAU.

Also separate price and mix effects inside revenue: if average revenue per paying user fell because AI attracted discount-seeking segments, that is different from existing payers spending less. Cohort revenue curves by acquisition month and channel reveal whether the AI cohort monetises later or never. Without that split, teams argue from aggregates and every side finds a chart supporting its position; with it, the keep/fix/rollback decision becomes arithmetic.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the premium tier does not close the gap alone

Start from contribution, not revenue. Revenue fell USD $500{,}000$ to USD $460{,}000$ a day, a USD $40{,}000$ gap, and AI serving adds $1.2\text{M} \times \text{USD }0.06 = \text{USD }72{,}000$ a day, so daily contribution versus pre-launch is down roughly USD $112{,}000$ before any fix. The proposed premium tier converts $3\%$ of $1.2$M DAU at USD $8$ a month: $36{,}000 \times 8 = \text{USD }288{,}000$ a month, only about USD $9{,}600$ a day — a quarter of the revenue gap and under a tenth of the contribution gap. Break-even conversion to close the revenue gap alone is

$$
c^{*} = \frac{40{,}000 \times 30}{1{,}200{,}000 \times 8} = 12.5\%
$$

of DAU, and closing the full USD $112{,}000$ contribution gap needs $35\%$ conversion, which no consumer tier achieves. So the recommendation is genuinely a portfolio: cut AI unit cost from USD $0.06$ to USD $0.02$ per DAU and serving falls to USD $24{,}000$ a day, recovering USD $48{,}000$; premium at $3\%$ adds USD $9{,}600$; sponsored modules and subscription recovery must find the remaining roughly USD $54{,}000$, equivalent to lifting revenue per DAU from USD $0.383$ toward the USD $0.47$ target ($0.47 \times 1.2\text{M} = \text{USD }564{,}000$ a day). Retention sensitivity is just as decisive: the $200{,}000$ new DAU at $9\%$ day-7 retention leave $18{,}000$ retained users; at the $15\%$ target, $30{,}000$; at the $22\%$ baseline, $44{,}000$. If acquiring those users cost, say, USD $2$ each (USD $400{,}000$), cost per day-7 retained user is USD $22.2$, USD $13.3$ or USD $9.1$ respectively — against revenue per DAU of USD $0.383$ a day, payback stretches from about $24$ days of retained activity to $58$, flipping the campaign from investment to bonfire. If conversion stalls near $1\%$ (USD $3{,}200$ a day) and unit cost cannot fall below USD $0.04$, keep-and-fix fails its own arithmetic and rollback or a hard paywall re-enters.

### Failure drill: the metered tier triggers a churn spiral

Pre-mortem: the 10-uses-a-day free limit lands during a competitor's free launch; power free users churn, subscription conversion does not rise, and existing-user revenue versus the geo holdout widens instead of narrowing. Detection thresholds, reviewed weekly against holdout: existing-user revenue gap worse than $-5\%$ for two consecutive weeks; AI-cohort day-7 retention still under $12\%$ after metering; premium conversion under $1.5\%$ of DAU by week four; complaint rate on sponsored modules doubling baseline; AI cost per retained user rising while revenue per DAU stays under USD $0.42$. Containment is staged, not panicked: raise the free limit for the highest-retention segment via feature flag, pause sponsored modules if trust metrics move, and shift campaign spend to retained-user channels. Full rollback of the AI feature is reserved for the pre-agreed trigger — existing-user decline persisting after monetisation fixes with cohort retention still poor — because rolling back on a bad week would destroy the holdout evidence needed to know anything.

### 30-60-90 day operating plan

**Days 1-30 (Growth PM owns diagnosis; Finance owns the contribution model; ML Platform owns unit cost):** cohort/stream decomposition, geo-holdout readout, cost-per-DAU dashboard beside revenue-per-DAU, routing/caching work to move unit cost from USD $0.06$ toward USD $0.02$. Gate: mechanisms quantified with holdout evidence, not narrative. **Days 31-60 (Monetisation PM leads; Lifecycle Marketing owns acquisition quality):** metered free tier, premium AI differentiators restored, sponsored-module test with disclosure, campaign judged on day-30 revenue per acquired user. Gate: conversion tracking toward $3\%$, revenue per DAU recovering through USD $0.42$, no trust-metric regression. **Days 61-90 (PM and Finance jointly; leadership gate):** scale what worked, kill what did not. Gate: revenue per DAU at or above USD $0.47$, AI-cohort day-7 retention at or above $15\%$, existing-user revenue within $1\%$ of holdout; missing two of three triggers the rollback/restructure decision with the arithmetic above on the table.

### Sources
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html

## Rubric (/100)
Decomposition by cohort/stream 30 · mechanism hypotheses 20 · causal validation 20 · monetisation fixes quantified 20 · decision criteria 10.

## 60–90 second closing
"DAU up and revenue down is usually mix, cannibalisation and pricing leakage stacked. Hypothetically, campaign-driven novelty users diluted revenue per DAU, AI answers replaced ad-clicking behaviour, and launching a former paid differentiator free cut subscription conversion — a geo holdout confirms AI caused both the growth and the decline. I would keep the feature and fix the model: metered free AI with premium tier, monetised modules inside answers where appropriate, acquisition judged on retained revenue-weighted users, and AI unit cost cut by routing and caching. Six-week targets on revenue per DAU and cohort retention decide whether rollback enters the conversation."
