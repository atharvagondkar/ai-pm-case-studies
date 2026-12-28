---
title: FDPM: the bespoke request that could break the platform
group: Forward Deployed PM
order: 53
---
# FDPM: the bespoke request that could break the platform

## Prompt, objective and constraints

Your largest customer demands a bespoke workflow: their proprietary risk model embedded in your agent, custom data residency in their private cloud, and a UI fork. It is 30% of revenue and renewal is in five months. Your platform team warns each concession forks the codebase. You own the decision. Objective: keep the customer without mortgaging the platform or the other customers. Constraints: pod capacity is finite, two other enterprise deals cite your roadmap, and the customer's request mixes genuine needs with preferences. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Which parts are genuine requirements (regulation, their risk model IP) versus preferences (UI layout)? I assume residency and model integration are real; the UI fork is preference.
- What does each concession cost to build and to maintain per year, including upgrade drag?
- Would other customers pay for any of this? Bespoke that generalises is roadmap; bespoke that does not is services.
- What is the walk-away cost — revenue, reference, team morale — stated plainly?

## Structure

1. Decompose the request into requirement, preference and negotiating posture. 2. Price build plus lifetime maintenance for each piece. 3. Offer platform-shaped solutions: extension points, configuration, deployment options. 4. Contract exceptions with expiry and upgrade obligations.

## Model solution

Decompose first. (a) Their risk model inside the agent: genuine — it is their IP and regulatory accountability. Solution: a supported extension point — the agent calls their model via API with defined contract, versioning and fallback — which two other customers also want for their own models. That is platform roadmap accelerated, not a fork. (b) Private-cloud residency: genuine for their regulator. Solution: a deployment option (single-tenant in their VPC/VNet) productised with standard runbooks; price it as an enterprise tier. (c) UI fork: preference. Offer configuration — branding, field order, terminology — and decline the fork with reasoning: forks freeze them out of upgrades, which hurts them within a year.

Price honestly, hypothetical: extension point 6 engineer-weeks build, 0.2 engineer maintenance, reusable across customers; single-tenant deployment 4 weeks plus $60k/year operational cost, charged as tier pricing; UI fork 8 weeks build and an estimated 30% tax on every future frontend change forever — the true cost is the roadmap velocity of every other customer. Put these numbers in front of the customer in business terms: fork means slower features and higher fees; configuration means they ride the roadmap.

Contract the exceptions: extension-point API with deprecation policy, deployment tier with defined upgrade cadence they must accept, and a review clause at renewal. If they still demand the fork, price it as paid professional services with a maintenance retainer that reflects the tax — some customers pay, most reconsider when the lifetime cost is explicit. Escalate internally with the full picture: revenue at risk, platform cost, precedent for other deals. A decision this size is a company decision, not a pod decision.

## Sensitivity — what would change the decision

Sensitivity check: if two more customers demand the same 'bespoke' item within a quarter, it was roadmap all along and should be funded as such. If the large customer's revenue share grows past 40%, the company's centre of gravity has shifted and leadership must decide explicitly whether it is a platform or a services business. Either answer can be right; drifting into services while pricing and hiring for platform is the failure mode.

## Diagram

```text
[Bespoke demand] --> [Decompose: requirement | preference | posture]
                              |
                    [Price each piece: build + lifetime maintenance]
                              |
        +---------------------+----------------------+
        v                     v                      v
 [Extension point]   [Configuration /      [Single-tenant
  (platform-shaped)]  deployment tier]      deployment option]
        |                     |                      |
        +---------- [UI fork: refuse or price the tax] -+
                              |
                    [Exceptions contracted with expiry]
```

## Two alternates — when each wins

**Accept everything to save the renewal.** Wins this quarter; loses platform velocity and sets a precedent every large customer will cite. Choose only if the company consciously becomes a services firm for this account. **Refuse all bespoke on principle.** Wins platform purity; loses 30% of revenue and the reference. Choose if the requests truly cannot be platform-shaped and the business can absorb the loss.

## Scaling and deployment — AWS / Google Cloud / Azure

Extension points and deployment tiers must be cloud-portable: customer-model API integration with mTLS and scoped credentials, single-tenant deployment templates for AWS (VPC, PrivateLink), GCP (VPC-SC, private service connect) and Azure (VNet, Private Link), and configuration-driven UI served from the same codebase. Every exception gets automated upgrade testing so bespoke surface area shows up in CI, not in incidents.

## Traps

- Saying yes in the room and letting engineering discover the cost later.
- Pricing the build and forgetting the perpetual maintenance tax.
- Treating preferences and regulatory requirements as equally non-negotiable.
- No expiry or upgrade obligation on exceptions, so they fossilise.

## Follow-ups with model answers

**Customer says the competitor offered the fork. Response?** Ask what the fork costs them in upgrade lag and fees over three years, and sell the extension-point path; if they truly need a fork, price ours honestly rather than matching a loss-leader.

**Extension point becomes a de facto public API. Governance?** Version it, document it, and staff it as product — accidental APIs without owners become the next platform problem.

**Renewal still fails. What did we protect?** A platform two other enterprise deals can buy, and a team not maintaining a fork. Document the decision and revisit if the market proves bespoke is the business.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity analysis on the three concessions

Price each piece over three years, stating assumptions where the case gives only build costs. The extension point costs $6$ engineer-weeks to build plus $0.2$ of an engineer in maintenance; spread over the customers who want their own model integrated, its effective build cost per customer falls from $6$ weeks (one customer) to $2$ weeks (three customers), which is the quantitative signature of roadmap rather than bespoke. Single-tenant deployment costs $4$ weeks plus USD 60,000 a year to operate: priced as a tier at an assumed USD 75,000 a year it contributes USD 15,000 annually, but if operational cost rises $40\%$ to USD 84,000 the tier loses money unless the fee rises to at least that figure — so the contract needs an indexation or repricing clause, not a fixed fee set at today's cost. The UI fork is where sensitivity bites. It costs $8$ engineer-weeks to build and imposes a $30\%$ tax on future frontend change. If frontend throughput is assumed at $5$ engineers, roughly $260$ engineer-weeks a year, the tax is $0.3 \times 260 = 78$ engineer-weeks annually; at an assumed loaded USD 6,000 per engineer-week that is about USD 468,000 a year, every year, before counting delayed features for other customers. Set against the customer at $30\%$ of revenue — on an illustrative USD 10 million revenue base, USD 3 million, contributing perhaps USD 1.8 million at a $60\%$ gross margin — the fork only pays if it raises renewal probability by at least:

$$
\Delta p^* = \frac{468{,}000}{1{,}800{,}000} \approx 26\%
$$

If the fork is a preference, as decomposed, it will not move renewal odds by $26$ points; if discovery shows it genuinely would, the answer flips to pricing it as paid services with a retainer covering the tax, rather than refusing on principle. The same arithmetic disciplines the walk-away: losing $30\%$ of revenue hurts, but a fork that taxes every release can quietly cost more than the account contributes once the revenue share passes the case's $40\%$ centre-of-gravity threshold.

### Failure drill: the extension point becomes an unowned API

Pre-mortem: the customer's risk model updates its scoring contract without notice; the agent calls it with the old schema, receives plausible but wrong scores, and decisions degrade silently inside the customer's private cloud where your telemetry is thinnest. Detection: extension-point error and latency budgets alerting on schema-validation failures, score-distribution drift beyond agreed bands, and version-lag monitoring showing the single-tenant deployment more than one release behind the platform. Containment: the agent falls back to human risk review for affected decisions (the defined fallback in the API contract, exercised in drills, not improvised), the deployment is pinned to the last known-good pairing of platform and customer-model versions, and the customer's risk owner is notified jointly with your account lead. Rollback covers both sides of the contract — platform version and integration configuration — with automated upgrade tests proving the exception surface still passes CI before re-enabling automated calls. The contractual lesson is priced in advance: deprecation policy, version-notice periods and upgrade obligations are what stop an exception fossilising into an unowned public API.

### 30-60-90 day operating plan

Days 1–30 (forward-deployed PM with platform lead and account executive): decompose the bundle with the customer into requirement, preference and posture; put build-plus-lifetime costs for each piece in writing; agree configuration instead of a UI fork or price the fork explicitly. Gate: a signed term sheet per piece, with the $\Delta p^*$ logic shared internally so leadership owns the revenue-versus-platform trade. Days 31–60 (platform engineers with customer risk-model owner and security lead): build the extension point with versioning, fallback and drift monitoring; productise single-tenant deployment templates with standard runbooks and tier pricing including repricing clauses. Gate: extension point used by design in a form a second customer could adopt; upgrade tests green on the single-tenant template. Days 61–90 (forward-deployed PM with finance and the customer's sponsor): contract exceptions with expiry, upgrade cadence and renewal review; rehearse the fallback drill; report exception count and maintenance tax to platform leadership. Gate: renewal path for the five-month horizon agreed without any unpriced fork, and every exception carrying an owner, an expiry and a number.

### Sources

- OWASP, Top 10 for Large Language Model Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- AWS, Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Decomposition | Requirement vs preference vs posture separated |
| Lifetime pricing | Build plus maintenance tax quantified per concession |
| Platform shaping | Extension points, deployment tiers, configuration over forks |
| Contracting | Exceptions with expiry, upgrade duties and review clauses |

## 60–90 second closing

The answer is neither yes nor no to the bundle; it is a different answer per piece. Their risk model becomes a supported extension point other customers want. Residency becomes a priced deployment tier. The UI fork becomes configuration, because a fork taxes every future release for everyone, including them. Each exception is contracted with upgrade obligations and a review date, and anything truly one-off is priced as services with its lifetime cost explicit. That keeps thirty percent of revenue without selling the platform to keep it.
