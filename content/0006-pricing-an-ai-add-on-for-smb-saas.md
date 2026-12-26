---
title: Pricing an AI add-on for SMB SaaS
group: AI PM Cases
order: 6
---
# Pricing an AI add-on for SMB SaaS

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your SMB SaaS (invoicing for small firms) charges $29/user/month. You are adding AI: invoice drafting, payment-chase emails, expense categorisation. Objective: price the add-on to maximise 12-month revenue without churn or runaway inference cost. Constraints: SMBs are price-sensitive and hate meter anxiety, usage varies 20× between a solo plumber and a 30-person agency, model cost per active user is real money.

## Clarifying questions
- What is current ARPU, churn, and gross margin; how much margin can AI consume?
- Which AI jobs drive willingness to pay vs which are expected table stakes?
- Usage distribution: median and p90 AI actions per user per month?
- Competitors: bundled free, add-on, or usage-based?
- Goal this year: attach rate, revenue, or retention defence?

## Structure
1. Value metric candidates: per seat, per action, per outcome, bundled.
2. Unit economics at median and p90 usage.
3. Packaging: good/better/best with a fair-use cap that protects margin quietly.
4. Price test design that SMB sample sizes can actually power.

## Model solution
Hypothetical usage: median active user runs 60 AI actions/month, p90 runs 420, top 1% run 2,000+. Blended model cost $0.02/action (small model, cached prompts). Median cost $1.20/user/month; p90 $8.40; top 1% $40+. Pure per-seat at $9 add-on: median margin healthy, p90 roughly break-even, top 1% deeply negative — and heavy users self-select into buying, so buyer mix is worse than population mix. Pure usage at $0.15/action: median pays $9, p90 pays $63 — bill shock, churn, and users rationing the feature that was supposed to delight.

Recommendation: **hybrid seat + generous included allowance + soft overage.**
- AI add-on $10/user/month including 300 actions (covers ~85% of users fully).
- Overage $0.05/action in blocks, with in-app usage meter, alerts at 80%, and a default monthly cap users can raise — no surprise bills.
- Annual plan: $8/user/month, because SMB cash-flow and churn both improve with annual commitment; discount is cheaper than reacquisition.
- Free taste: 20 actions/month on base plan for 3 months to seed habit, then paywall at the moment of value (chase email drafted, paywall to send series).

Expected economics (hypothetical): 50,000 users, 25% attach = 12,500 add-on seats × $10 = $125k MRR. Buyer usage skewed: mean 180 actions → cost $3.60/seat, gross margin ~64% before support. If attach is 15% instead, MRR $75k — still covers a 4-person AI team; if attach hits 35%, capacity and cost planning matter more than price.

Price test: randomise new signups to $8 / $10 / $12 add-on offers for 6 weeks; primary metric revenue per signup (attach × price), guardrail 90-day churn and support tickets about billing. Existing customers get grandfathered launch price for 12 months — SMB trust is worth more than squeezing the base. Also test framing: "AI assistant" vs named outcomes ("get paid faster") — outcome framing usually lifts SMB attach more than feature lists.

## Diagram

```text
[SMB user] --> [AI add-on seat: included action allowance]
                         |
              +----------+-----------+
              | within allowance     | over allowance
              v                      v
        [No marginal charge]  [Meter + 80% alert + cap]
                                     |
                              [Soft overage blocks]
                         |
        [Attach x price test] --> [Margin by usage decile]
```

## Two alternates, and when each wins
- **Bundle AI into a higher tier ($49 Pro).** Wins if AI mainly defends against competitors and drives upgrades; loses visibility of AI value and forces non-users to subsidise heavy users.
- **Pure usage/outcome pricing (per invoice paid faster).** Wins if value is easily attributed, e.g. collections; loses on predictability and implementation complexity for small firms.

## Metrics and guardrails
Attach rate, revenue per account, AI gross margin per cohort, p90 cost per seat, overage complaint rate, churn of add-on vs non-add-on (selection bias noted). Guardrail: no customer bill exceeds 2× expected without an alert having fired.

## Scaling and deployment — AWS / GCP / Azure
Cost control is architecture: small models for categorisation, larger only for drafting; cache merchant/category patterns per account. Bedrock, Vertex AI, or Azure OpenAI with per-tenant usage metering into your billing system; the metering pipeline (idempotent action counting) matters more than cloud choice. Set per-account rate limits to stop runaway automation loops.

## Traps
- Pricing from cost-plus without willingness-to-pay evidence.
- Unlimited AI at a seat price heavy users will arbitrage.
- Metering every click so users fear experimenting.
- Testing price on existing customers and poisoning trust.
- Ignoring buyer self-selection when forecasting usage cost.

## Follow-ups, with answers
**Competitor bundles AI free.** Compete on outcome quality in your niche (chase emails that get paid) and raise base-tier value; matching free with worse economics is slow suicide unless churn data says otherwise.
**Attach is 8%, not 25%.** Diagnose funnel: awareness, trial completion, paywall moment. Price cut is last lever; usually the free taste never reached the valuable job.
**Top 1% costs explode.** Fair-use cap with human outreach: they are likely agencies who belong on a higher tier — convert, don't punish.
**Sales wants discounting freedom.** Floor price with margin guardrail; discount annual prepay, not the monthly rate card.

## Rollout and decision timeline
Month 1: ship usage metering, in-app allowance display, and alerts before charging anyone — customers must see the meter before they see a bill. Free taste launches to base-plan users with the paywall at the chase-email moment; measure trial-to-paid by firm size, because a solo operator and a 30-person agency are different pricing problems wearing one label. Price test on new signups runs six weeks across $8/$10/$12, powered on revenue per signup, with billing-ticket rate as guardrail; existing customers keep launch pricing for twelve months regardless of result. Sensitivity: if p90 usage is double the hypothetical, included allowance drops to 200 actions or overage rises, but only for new cohorts; if attach exceeds 35%, capacity and support staffing become the constraint and price can rise. Finance reviews AI gross margin by cohort monthly, and any cohort margin-negative for two months triggers packaging review rather than silent subsidy.

## Rubric (/100)
Value metric reasoning 20 · usage-distribution economics 25 · packaging and bill-shock protection 20 · test design 20 · churn/margin guardrails 15.

## 60–90 second closing
"SMBs hate meter anxiety but usage varies twenty-fold, so neither pure seat nor pure usage works. Hypothetically, median AI cost is about $1.20 a month, p90 is $8.40, and the top percent costs over $40 — unlimited seat pricing gets arbitraged by exactly the buyers who self-select in. I would charge $10 per user including 300 actions, gentle overage with alerts and caps, $8 on annual, and a free taste that paywalls at the moment of value. At 25% attach on 50,000 users that is $125k MRR at roughly 64% gross margin. We test $8, $10, $12 on new signups, grandfather existing customers, and judge on revenue per signup with churn as guardrail."
