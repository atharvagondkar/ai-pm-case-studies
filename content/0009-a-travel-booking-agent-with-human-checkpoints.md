---
title: A travel-booking agent with human checkpoints
group: AI PM Cases
order: 9
---
# A travel-booking agent with human checkpoints

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Design an AI travel agent that plans and books multi-leg trips for business travellers. Objective: real time saved with near-zero expensive mistakes. Constraints: bookings spend real money and are partly irreversible, fares change minute to minute, traveller preferences and policy (cabin, budget, preferred airlines) vary, disruption handling matters as much as booking.

## Clarifying questions
- Traveller segment: frequent business, occasional, executive assistants booking for others?
- What may the agent spend without approval, and whose card?
- Policy constraints: max fare vs lowest logical, cabin rules, approval chains?
- Which actions are reversible (hotel free cancellation) vs not (basic-economy flights)?
- Success metric: time saved, policy compliance, traveller satisfaction, cost vs baseline?

## Structure
1. Map the journey and mark irreversibility points.
2. Place checkpoints where stakes × uncertainty is highest.
3. Design preference memory and policy engine.
4. Disruption and failure recovery as first-class flows.

## Model solution
Journey: intent ("London Tuesday, back Thursday, client dinner Wednesday") → options → selection → booking → changes/disruption → expenses. Checkpoints belong at commitment points, not everywhere — checkpoint fatigue teaches users to click approve blindly.

Checkpoint design:
- **No checkpoint:** searching, comparing, holding refundable options, drafting itineraries, monitoring fares.
- **Soft checkpoint (one-tap confirm with clear summary):** booking refundable hotel within policy; flight within policy and budget where fare is flexible.
- **Hard checkpoint (explicit approval, full price breakdown):** non-refundable fares, spend above threshold (hypothetical $750), policy exceptions, red-eye/overnight layovers, airport changes, anything for a traveller other than the requester.
- **Never autonomous:** charging a card not on file, booking for minors, overriding safety advisories.

The confirm screen is the product: total price including fees, cancellation terms in plain language, arrival time in local time, layover risk, and "why this option" (cheapest within policy / arrives before dinner / your usual airline). Ambiguity is surfaced as a question before booking ("two Alex Patels in contacts — which one?"), never guessed.

Hypothetical economics: manual booking takes 35 minutes; agent flow 6 minutes including confirm. At 4 trips/month and $50/hour loaded, saving ≈ $97/traveller/month. Error cost: wrong-date non-refundable ticket $420 average; if agent error rate without checkpoints were 1.5% of bookings, expected cost $6.30/booking — checkpoints on irreversible items cut that by an order of magnitude for ~40 seconds of user time. Policy compliance improves too: agent always books within policy unless exception approved, vs hypothetical 82% human compliance.

Preference memory with consent: seat, airline, hotel chains, wake-up times, dietary needs — visible and editable, per traveller. Disruption mode: if a flight is cancelled, agent proposes rebooking options ranked by arrival time, auto-holds the best refundable option, and asks before ticketing anything non-refundable; traveller in an airport at midnight needs speed with a human escape hatch (24/7 agent handoff with full context).

Trust ladder: new users get hard checkpoints on everything; after 5 successful trips, offer to relax refundable bookings to soft; never relax non-refundable above threshold. Log every decision: options considered, prices at decision time, policy checks, approvals — disputes and audits need the trail.

## Diagram

```text
[Traveller request] --> [Agent searches: flights/hotels, policy engine]
                                      |
                          [Checkpoint: price/date/irreversible?]
                              | yes              | no
                              v                  v
                       [Human confirms]   [Book refundable option]
                              |                  |
                              +--------+---------+
                                       v
                    [Ticket + itinerary] --> [Disruption mode:
                                               rebook options, human escape]
```

## Two alternates, and when each wins
- **Fully autonomous booking.** Wins for low-value, refundable, repeat trips (same shuttle route weekly); loses on first expensive mistake screenshot.
- **Chat-only planner, human books.** Wins as a fast MVP and for leisure inspiration; loses the time-saving core and data on outcomes.

## Metrics and guardrails
Booking completion rate, time-to-booked, checkpoint override/edit rate, error rate (wrong date/name/airport) target <0.1%, policy compliance, disruption resolution time, traveller CSAT. Guardrails: spend caps, hard stops on policy/safety, price-change re-confirmation if fare moves >5% between quote and ticketing.

## Scaling and deployment — AWS / GCP / Azure
Inventory APIs (GDS/NDC aggregators) and payment tokenisation dominate; LLM is the interface layer. Run on AWS/GCP/Azure per existing enterprise identity; card data stays with payment provider (PCI scope minimised), itinerary PII encrypted and region-pinned. Idempotency keys on booking calls prevent double-ticketing on retries.

## Traps
- Checkpoint on every step, training blind approval.
- Showing fare without fees/cancellation terms at confirm.
- Guessing traveller identity, dates across time zones, or airport codes.
- No price-change handling between quote and charge.
- Designing booking, forgetting disruption — where loyalty is won.

## Follow-ups, with answers
**User approves wrong date, blames agent.** Confirm screen showed local dates prominently; still, offer goodwill change handling and review whether date presentation contributed — fix the UI, not just the policy.
**Fare jumps during approval.** Re-confirm if >5% or terms change; never ticket at a different price than approved.
**Executive assistant books for a VP.** Delegated authority model: assistant proposes, VP or delegate approves above threshold; preferences belong to traveller, permissions to booker.
**Airline API returns partial failure.** Idempotent retries, hold-before-ticket, human ops queue with context; never leave traveller half-booked silently.

## Rollout and decision timeline
MVP scope is deliberately narrow: flights plus hotels for domestic business trips, hard checkpoints on all ticketing, soft checkpoints only after five successful trips per traveller. Pilot with 50 frequent travellers and their assistants for four weeks, measuring time-to-booked, checkpoint edit rate, and error rate; assistants' feedback weighs heavily because they see failure modes travellers forgive. Disruption handling ships in pilot, not later — one stranded traveller with a helpful agent creates more trust than fifty smooth bookings. Expansion gates: error rate under 0.1%, policy compliance above 95%, traveller CSAT above 4.5, and support handoff tested under simulated cancellation. Sensitivity: if checkpoint edits exceed 25%, options ranking or preference memory is weak and autonomy must not expand; if edits are under 5% with zero errors, soft-checkpoint scope can widen. International, multi-traveller, and events travel arrive only after the core loop is boringly reliable.

## Rubric (/100)
Checkpoint placement by irreversibility 30 · confirm-screen information design 20 · economics of time vs error 20 · preferences/policy/disruption 20 · trust ladder and audit 10.

## 60–90 second closing
"The agent should be autonomous where actions are reversible and supervised where money becomes unrecoverable. Searching, comparing and holding refundable options need no checkpoint; non-refundable fares, spend above a threshold, and policy exceptions get explicit approval with total price, cancellation terms and local times on one clear screen. Hypothetically that cuts booking from 35 minutes to 6, saving about $97 per traveller a month, while checkpoints crush the expected cost of wrong-date tickets. Trust is earned per user — relax refundable bookings after five good trips, never relax big non-refundable spend — and disruption handling, with a human escape hatch, is designed from day one, not bolted on."
