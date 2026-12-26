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

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Segmentation | Abuse, power users and mis-tiered businesses treated differently |
| Quota maths | Free cost set against conversion value and abuse drag |
| Risk friction | Tenure-growing quotas, velocity caps, verification on signals |
| Measurement | Abuse compute share, cost per signup, false positives |

## 60–90 second closing

The free tier is not too generous; it is too indiscriminate. Four percent of accounts burn sixty-one percent of free compute, and over half of that is scripted abuse, while genuine power users and small businesses sit in the same bucket. I would segment them: velocity limits and risk-based verification make resale unprofitable, quotas grow with tenure, and power users get a hobby tier worth buying. The quota itself comes from conversion maths, not panic. Success is abuse compute under ten percent with conversion intact — adoption funded, abuse defunded.
