---
title: Free-tier AI abuse is eating the company
group: AI PM Cases
order: 45
---
# Free-tier AI abuse is eating the company

## Prompt, objective and constraints

Your free tier offers generous AI generation to drive adoption. Inference bills doubled in a quarter; analysis shows 4% of accounts consume 61% of free compute, many created minutes before heavy use, some reselling API access. Legitimate free users convert at 3%. You own growth and unit economics. Objective: stop subsidising abuse without strangling genuine adoption. Constraints: competitors advertise free tiers, students and hobbyists are a real future segment, and payment friction kills conversion in some markets. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Who are the heavy users — abusers, power users, or businesses on the wrong tier? I assume a mix, and treating them identically is the error to avoid.
- What does a free user cost and what is a converted user worth, by cohort? The quota should fall out of that maths.
- Which signals distinguish abuse at signup versus after behaviour emerges?
- What is free for — acquisition, learning data, network effects? Each purpose tolerates different cost.

## Structure

1. Segment heavy usage into abuse, power use and mis-tiered businesses. 2. Price the free tier from conversion maths. 3. Add friction proportional to risk, not uniform friction. 4. Convert power users with a tier worth buying.

## Model solution

Segment before squeezing. Hypothetical breakdown of the top 4% consuming 61% of free compute: 55% scripted abuse (fresh accounts, datacentre IPs, API-like patterns, resale), 30% genuine power users, 15% small businesses who would pay if the paid tier fit. Each segment gets a different intervention; a blunt quota cut punishes the 45% you want to keep.

Economics set the quota. Hypothetical: free user costs $1.90/month at current limits; 3% convert within 90 days; converted user gross margin $14/month with 14-month average life = $196 lifetime margin. Expected value per free signup = 0.03 × $196 = $5.88 against roughly $4.10 of free-period cost (about 2.2 months average before convert/churn) — viable but thin, and abuse accounts at $38/month each destroy it. If abuse is 1.2% of signups consuming $38 monthly, they add about $0.46 to cost per signup and erase the margin. So the target is abuse cost, not free generosity per se.

Friction proportional to risk: new accounts get a modest starter quota that grows with tenure and normal behaviour; velocity limits and concurrency caps make resale unprofitable; disposable-email and datacentre-IP signals trigger verification, not instant bans; device and payment-instrument fingerprinting catches multi-accounting. Power users see a fair-use nudge and a mid-tier plan priced for them (hypothetical $8 hobby tier) before hitting walls. Businesses get team features as the upsell, not just more quota.

Measure weekly: abuse share of compute, cost per activated free user, conversion by cohort, and false-positive rate on verification (appeals upheld). Success looks like abuse compute share under 10%, free cost per signup back inside the conversion maths, and conversion holding or rising because genuine users stop competing with scripts for capacity and latency.

## Sensitivity — what would change the decision

Sensitivity check: if conversion rises to 6% with better onboarding, free generosity becomes affordable and quotas should loosen deliberately to feed the funnel. If inference costs fall by half, abuse hurts less financially but still distorts capacity and data. Recompute the quota from cohort economics quarterly, and separate the abuse budget from the acquisition budget in finance reporting — mixing them lets abuse hide inside growth spending and makes honest free-tier decisions impossible.

## Diagram

```text
[Free signups] --> [Usage segmentation]
                        |
        +---------------+---------------+------------------+
        | scripted abuse| power users   | mis-tiered SMBs
        v               v               v
 [Velocity checks, [Convert: tier   [Fit paid tier
  quota, friction]  worth buying]    to their job]
        |               |               |
        +---------------+---------------+
                        v
        [Free quota set from conversion maths, not generosity]
```

## Two alternates — when each wins

**Kill the free tier; 14-day trial instead.** Wins on cost control and serious users; loses top-of-funnel, student goodwill and learning data. Choose if conversion maths stays negative after abuse controls. **Ads or sponsored limits on free tier.** Wins on keeping access open; loses brand and may not cover inference cost at current CPMs. Choose only with evidence advertisers value this audience.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× signups, abuse detection must be streaming: real-time velocity checks, quota enforcement at the gateway, and model routing that sends free-tier traffic to cheaper models first. Deployment: API gateway quotas and WAF rules on AWS (API Gateway/WAF), Google Cloud (Apigee/Cloud Armor) or Azure (APIM/Front Door WAF); usage events to S3/GCS/Blob-backed analytics; inference on Bedrock/Vertex/Azure OpenAI with per-tier cost attribution so abuse shows up in finance data within a day, not a quarter.

## Traps

- Cutting everyone's quota because 4% abuse it, taxing the users you want to convert.
- Banning by IP ranges that sweep up universities and shared networks.
- Free limits so tight the product cannot demonstrate value before the wall.
- Chasing abuse signatures manually while scripts rotate faster than the team.

## Follow-ups with model answers

**A viral moment brings 200,000 genuine signups in a day. Controls cope?** Risk-based friction scales: tenure-based quotas still allow meaningful first use, capacity routing protects paid users, and abuse signals stay behavioural rather than volume-based.

**Power users organise against the hobby tier price. Response?** Show the maths respectfully, grandfather early users for a period, and ensure the tier genuinely fits their usage rather than being a toll booth.

**How do you know a 'business' is not a hobbyist?** Team signals — seats, shared workspaces, SSO requests — drive the upsell conversation; quota alone does not, and misclassification just creates resentment.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis

Start from the stated cohort maths. A converted user is worth $14 \times 14 = 196$ in lifetime gross margin (USD), so at 3% conversion expected value per free signup is $0.03 \times 196 = 5.88$ (USD). Against USD 4.10 of free-period cost, the cushion before abuse is USD 1.78. Abuse at 1.2% of signups costing USD 38 monthly each adds $0.012 \times 38 = 0.456$ (USD) per signup, leaving about USD 1.32. The break-even conversion rate including that drag is:

$$
c^{*} = \frac{4.10 + 0.46}{196} \approx 2.33\%
$$

At 2% conversion, expected value is USD 3.92 and each signup loses about USD 0.64; at 6%, expected value is USD 11.76 and the tier earns about USD 7.20 per signup, at which point loosening quotas to feed the funnel beats squeezing. Abuse share has its own flip point: drag erases the whole USD 1.78 cushion when abusive accounts reach $1.78 / 38 \approx 4.7\%$ of signups. At 5% abuse, drag is USD 1.90, total cost USD 6.00 exceeds USD 5.88, and the recommendation flips from risk-based friction to a trial or verified-only free tier. Inference deflation moves every threshold: if unit costs halve, free cost falls to about USD 2.05, abuse cost to USD 19, drag to USD 0.23, and break-even conversion to roughly $2.28 / 196 \approx 1.16\%$ — generosity becomes affordable again, though capacity distortion from scripts remains a product problem even when finance stops complaining. The hobby tier should not be oversold as the offset: per 100,000 signups, power users are $0.30 \times 4{,}000 = 1{,}200$ accounts, and if 25% take the USD 8 tier that is USD 2,400 monthly, while 1,200 abusive accounts at USD 38 burn USD 45,600. Conversion retains good users; only abuse control fixes the bill.

### Failure drill

Pre-mortem: resellers rotate residential proxies and aged accounts, abuse compute share climbs back above 25%, and simultaneously a verification rule starts challenging genuine students on shared university networks. Detection thresholds: abuse share of free compute above 10% for three consecutive days, cost per activated free user rising 20% week on week, verification appeals upheld above 2% of challenged accounts, or paid-tier latency degrading because free scripts crowd capacity. Containment targets the risky cohort only: tighten starter quotas and concurrency caps for accounts showing velocity and resale patterns, require step-up verification for that cohort, and route free traffic to cheaper models while protecting paid capacity. Rollback applies to the faulty verification rule — revert it, unblock affected university ranges, restore quotas for accounts with clean tenure, and credit hobby-tier users caught by the sweep. The drill succeeds if abuse share returns under 10% without conversion by cohort falling more than 0.3 points; a cost win bought by excluding students is recorded as a failure, not a saving.

### 30-60-90 day operating plan

Days 0–30, owners Growth PM and Data Lead: segment the top 4% into abuse, power users and mis-tiered businesses, publish cost per signup and abuse drag separately from acquisition spend, and baseline conversion and false-positive rates. Gate: finance agrees the abuse budget line exists. Days 31–60, owners Trust and Safety Lead and Infrastructure Lead: ship tenure-growing quotas, velocity and concurrency limits, and risk-triggered verification at the gateway. Gates: abuse compute share under 15% and falling, appeals-upheld rate under 2%, no conversion drop beyond 0.3 points in student cohorts. Days 61–90, owners PM and Finance Partner: launch the hobby tier for power users, team-feature upsell for businesses, and quarterly quota recomputation from cohort economics. Gates: abuse share under 10%, cost per signup inside the USD 5.88 expected-value envelope at current conversion, and hobby-tier uptake measured among the power-user segment rather than vanity signups.

### Sources

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Google SRE error budget policy](https://sre.google/workbook/error-budget-policy/)

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Segmentation | Abuse, power users and mis-tiered businesses treated differently |
| Quota maths | Free cost set against conversion value and abuse drag |
| Risk friction | Tenure-growing quotas, velocity caps, verification on signals |
| Measurement | Abuse compute share, cost per signup, false positives |

## 60–90 second closing

The free tier is not too generous; it is too indiscriminate. Four percent of accounts burn sixty-one percent of free compute, and over half of that is scripted abuse, while genuine power users and small businesses sit in the same bucket. I would segment them: velocity limits and risk-based verification make resale unprofitable, quotas grow with tenure, and power users get a hobby tier worth buying. The quota itself comes from conversion maths, not panic. Success is abuse compute under ten percent with conversion intact — adoption funded, abuse defunded.
