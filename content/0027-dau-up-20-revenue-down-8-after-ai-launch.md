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

## Rubric (/100)
Decomposition by cohort/stream 30 · mechanism hypotheses 20 · causal validation 20 · monetisation fixes quantified 20 · decision criteria 10.

## 60–90 second closing
"DAU up and revenue down is usually mix, cannibalisation and pricing leakage stacked. Hypothetically, campaign-driven novelty users diluted revenue per DAU, AI answers replaced ad-clicking behaviour, and launching a former paid differentiator free cut subscription conversion — a geo holdout confirms AI caused both the growth and the decline. I would keep the feature and fix the model: metered free AI with premium tier, monetised modules inside answers where appropriate, acquisition judged on retained revenue-weighted users, and AI unit cost cut by routing and caching. Six-week targets on revenue per DAU and cohort retention decide whether rollback enters the conversation."
