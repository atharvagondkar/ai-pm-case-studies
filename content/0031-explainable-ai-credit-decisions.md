---
title: Explainable AI credit decisions
group: AI PM Cases
order: 31
---
# Explainable AI credit decisions

## Prompt, objective and constraints

A consumer lender wants to replace a logistic-regression scorecard (AUC 0.74) with gradient boosting (AUC 0.78) for unsecured loans. Risk loves the lift; Compliance asks how every decline gets specific, accurate adverse-action reasons, and Fair Lending asks whether a proxy variable is doing quiet damage. You own the launch decision. Objective: capture approval and loss gains without weakening explainability, fairness testing, or appeal handling. Constraints: reasons must reflect the actual model, decisions return in under two seconds, and no protected attribute may be used as an input. All figures below are hypothetical teaching numbers.

## Clarifying questions — and the assumption I would state

- Which products and jurisdictions? I assume US unsecured consumer credit, so ECOA/Regulation B adverse-action duties and fair-lending testing frame the design.
- Is the gain in rank-ordering, calibration, or both? AUC alone does not price loans; I need bad rate by score band and approval rate at a fixed loss target.
- How are reasons generated today, and what is the complaint/appeal rate? That tells me whether explanation quality is already a pain point.
- What data may the model use — bureau, cash-flow, device signals? I would exclude thinly justified alternative data until its incremental lift and proxy risk are proven.

## Structure

1. Translate AUC into money at a fixed risk appetite. 2. Design reason codes that are faithful, specific and stable. 3. Test fairness by outcome and by proxy, not by input list alone. 4. Pilot in shadow, then a capped live slice with appeal and override monitoring.

## Model solution

Start with economics at constant risk. Hypothetical: 2,000,000 applications a year, 42% approved today, average loan $6,000, contribution after funding and servicing $420 per booked loan, and a 6.0% charge-off rate on booked balances. If the new model, cut at the same expected loss, approves 45% instead, that is 60,000 extra loans × $420 = $25.2m annual contribution before credit losses already netted in the $420 assumption — I would make Finance confirm that netting explicitly, because double-counting loss is the classic sizing error here. Sensitivity: if only half the AUC lift survives out-of-time validation, approval gain halves to roughly $12.6m, still material against a hypothetical $1.5m build-and-validate programme.

Explanation design is the product, not a compliance afterthought. For each decline, generate the top four reasons from the model's actual drivers: use SHAP values computed against a defined reference population, map features to plain-language reason codes ('revolving balances high relative to limits', not 'feature_17 = 0.83'), and suppress near-duplicate reasons so the letter is specific rather than padded. Then validate fidelity three ways. First, monotonicity checks: worsening a cited factor should not improve the score. Second, counterfactual sanity: for a sample of declines, changing the cited factor by a realistic amount should move the decision more than changing an uncited factor. Third, stability: the same applicant rescored after trivial data refreshes should keep materially the same reasons; reason churn above, say, 10% on identical inputs signals brittle attribution.

Fairness work runs in parallel. Removing protected attributes from inputs is necessary and insufficient: postcode, surname-derived features, or thin-file cash-flow patterns can proxy for them. Run approval-rate and pricing comparisons across protected groups using an approved testing methodology (for example BISG-inferred demographics where direct data is unavailable, handled by Compliance, not by the product team browsing it), search for a less discriminatory alternative with similar performance, and document the search. A model that wins AUC by 0.04 but fails that search is not launchable, and saying so early is the PM's job.

Rollout: eight weeks shadow scoring with reason-code review by credit analysts on 500 sampled declines; then 5% live traffic with a hard cap on approval-rate drift (±2 percentage points by segment), weekly fairness and calibration dashboards, and a kill switch back to the scorecard. Appeals get a human path with the reason codes and underlying data visible, because 'the model said no' is neither a customer experience nor a defensible record.

## Diagram

```text
[Credit application] --> [Model score at fixed risk appetite]
                                        |
                    +-------------------+-------------------+
                    | approve           | decline
                    v                   v
             [Book loan]     [SHAP drivers -> plain-language
                               top-4 reason codes]
                                        |
                    [Fidelity checks: monotonicity, counterfactual,
                     stability] + [Fairness / proxy testing]
                                        |
                    [Shadow pilot --> capped live slice + appeals]
```

## Two alternates — when each wins

**Keep an interpretable scorecard, enrich its features.** Wins if the boosting lift shrinks out-of-time or reason fidelity fails audit; a well-built scorecard with cash-flow features may capture half the gain with trivial explanations. Loses if competitors approve the marginal segment profitably and you cede share. **Approve with a two-model design: boosting for pricing/limit, scorecard for the approve/decline line.** Wins when most value sits in risk-based pricing rather than the binary decision, and it keeps adverse-action reasons simple. Loses on operational complexity and inconsistent customer stories ('approved, but at a punitive rate, for reasons we cannot state').

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× volume the constraint is validation throughput and reason-code QA, not inference; automate drift, calibration-by-band and reason-stability reports into model-risk tooling. Deployment: train and register models in SageMaker, Vertex AI or Azure Machine Learning with versioned feature definitions; serve from SageMaker endpoints, Vertex AI endpoints or Azure ML endpoints inside the lender's VPC/VNet; keep SHAP computation in the scoring path with logged inputs, model version and reason codes to immutable storage (S3 Object Lock, Cloud Storage retention, Azure Blob immutable storage) so any historical decision can be reproduced exactly.

## Traps

- Quoting AUC as money. AUC ranks; pricing and cut-offs need calibration by band and vintage.
- Post-hoc explanations that sound plausible but do not track the model — regulators and plaintiffs test fidelity, not fluency.
- Declaring fairness because protected fields were dropped, while proxies rebuild them.
- Reason codes so generic ('insufficient credit history' for everyone) that they fail specificity and teach applicants nothing.

## Follow-ups with model answers

**What if SHAP reasons disagree with analyst intuition?** Trust the fidelity tests, not intuition: check reference-population choice and correlated features, which can split attribution. If reasons remain unstable, constrain the model — monotonic constraints, fewer correlated features — and accept a small AUC cost.

**How do you handle applicants with no bureau file?** Separate policy path: cash-flow underwriting with its own validation and reasons, or a secured starter product. Do not let the main model extrapolate silently into a population absent from training.

**When would you kill the launch?** Pre-commit: calibration error beyond agreed bands, unexplained approval gaps after legitimate-factor controls, or reason-fidelity failures in audit. Any one triggers rollback to the scorecard while investigated.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Economics | Approval/loss maths at fixed risk, with sensitivity and no double-counted losses |
| Explainability | Faithful, specific, stable reason codes with fidelity tests, not narrative garnish |
| Fairness | Proxy analysis and less-discriminatory-alternative search owned with Compliance |
| Rollout | Shadow, capped live slice, drift caps, appeals path and rollback |

## 60–90 second closing

I would approve the gradient-boosting model only as a package: quantified gain at constant expected loss, reason codes proven faithful and stable, and a documented fairness search. On hypothetical numbers the prize is roughly $25m a year, and half that still justifies the work — but a single indefensible decline letter can cost more in remediation and trust than a year of lift. So we shadow first, cap the live slice, watch calibration, approval gaps and reason churn weekly, and keep the scorecard warm as a rollback. The decision I am defending is not 'AI over scorecard'; it is better approvals that we can explain applicant by applicant.
