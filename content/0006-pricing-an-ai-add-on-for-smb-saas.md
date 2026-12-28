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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: attach, usage skew and action cost

Attach sensitivity is linear and unforgiving: on 50,000 users at USD 10, attach of 15%, 25% and 35% gives 7,500, 12,500 and 17,500 seats, hence MRR of USD 75,000, USD 125,000 and USD 175,000. Usage skew is where margin lives. At the buyer mean of 180 actions and USD 0.02 per action, cost is USD 3.60 against USD 10 revenue, a 64% gross margin. If the mean drifts to 300 actions, cost is USD 6.00 and margin falls to 40%; at 500 actions cost reaches USD 10.00 and margin is zero before overage. Overage rescues the tail only if customers accept the meter: a p90 user at 420 actions pays $10 + 120 \times 0.05 = \text{USD }16$ against USD 8.40 cost, a 47.5% margin, while a top-1% user at 2,000 actions pays $10 + 1{,}700 \times 0.05 = \text{USD }95$ against USD 40 cost — profitable on paper, but only if the default cap and alerts let that bill happen without a churn-inducing surprise. Cap that user at USD 20 and the same account loses USD 20 monthly. Action-cost sensitivity:

$$
\text{margin} = 1 - \frac{180c}{10}
$$

At $c = \text{USD }0.02$, margin is 64%; at $c = \text{USD }0.04$ it halves to 28%. The cost ceiling for a 50% margin floor is $5/180 \approx \text{USD }0.028$ per action, only 39% above today's blended cost, so one model upgrade or prompt-length creep can breach it. Price-test break-evens: if USD 10 attaches at 25%, revenue per signup is USD 2.50; USD 12 must attach above $2.50/12 = 20.8\%$ and USD 8 above $2.50/8 = 31.3\%$ to win. Plausible results of 30%, 25% and 20% attach give USD 2.40, USD 2.50 and USD 2.40 per signup — the middle price wins, and small attach errors flip the ranking, which is why the test needs six weeks and a churn guardrail rather than a quick read.

### Failure drill: a runaway automation loop eats the margin

Pre-mortem: an agency connects a workflow tool that retries failed invoice drafts, generating 40,000 actions in a weekend across five seats. Overage alerts fire at 80% of allowance, but the default cap was raised during onboarding, so the first human signal is a USD 1,900 invoice and a furious cancellation. Detection: per-account actions above 5 times the account's trailing weekly average within 24 hours, p90 cost per seat above USD 8.40 sustained for a week, overage complaint rate above 1% of add-on accounts, or any single bill above twice the account's expected amount without a prior alert acknowledgement. Containment: hard per-account rate limits and an absolute default cap that sales cannot raise without Finance approval, automatic pause with in-app explanation when velocity triggers fire, and proactive credit for loop-generated actions before the invoice lands. Rollback: revert to the previous metering and cap configuration, grandfather affected accounts at the lower bill, and keep the velocity limiter permanently — it is a margin control, not a launch feature. The drill passes if a simulated loop is paused within one hour and no customer-facing bill exceeds the alerted amount.

### 30-60-90 day operating plan

Days 0-30, owner Billing Platform lead with AI PM: ship idempotent action metering, allowance display, 80% alerts and default caps before charging anyone; free taste live at the chase-email moment. Gate: meter accuracy reconciled against model-provider usage within 1%, zero surprise-bill tickets in the free cohort. Days 31-60, owner Growth PM: six-week USD 8/10/12 test on new signups, outcome framing versus feature framing, attach segmented by firm size. Gate: revenue per signup read with confidence intervals, 90-day churn and billing-ticket guardrails clean, buyer mean usage tracked against the 300-action margin warning line. Days 61-90, owner Finance partner with AI PM: cohort margin review, annual-plan push, fair-use outreach for top-1% accounts toward a higher tier. Gate: no cohort margin-negative for two consecutive months, blended action cost at or below USD 0.028, attach at or above 20% before any price rise is considered. If attach lands near 8%, fix the paywall moment before touching price.

### Sources
- AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- Google Cloud Architecture Framework: https://cloud.google.com/architecture/framework

## Rubric (/100)
Value metric reasoning 20 · usage-distribution economics 25 · packaging and bill-shock protection 20 · test design 20 · churn/margin guardrails 15.

## 60–90 second closing
"SMBs hate meter anxiety but usage varies twenty-fold, so neither pure seat nor pure usage works. Hypothetically, median AI cost is about $1.20 a month, p90 is $8.40, and the top percent costs over $40 — unlimited seat pricing gets arbitraged by exactly the buyers who self-select in. I would charge $10 per user including 300 actions, gentle overage with alerts and caps, $8 on annual, and a free taste that paywalls at the moment of value. At 25% attach on 50,000 users that is $125k MRR at roughly 64% gross margin. We test $8, $10, $12 on new signups, grandfather existing customers, and judge on revenue per signup with churn as guardrail."
