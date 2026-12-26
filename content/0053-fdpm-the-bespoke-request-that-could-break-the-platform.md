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

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Decomposition | Requirement vs preference vs posture separated |
| Lifetime pricing | Build plus maintenance tax quantified per concession |
| Platform shaping | Extension points, deployment tiers, configuration over forks |
| Contracting | Exceptions with expiry, upgrade duties and review clauses |

## 60–90 second closing

The answer is neither yes nor no to the bundle; it is a different answer per piece. Their risk model becomes a supported extension point other customers want. Residency becomes a priced deployment tier. The UI fork becomes configuration, because a fork taxes every future release for everyone, including them. Each exception is contracted with upgrade obligations and a review date, and anything truly one-off is priced as services with its lifetime cost explicit. That keeps thirty percent of revenue without selling the platform to keep it.
