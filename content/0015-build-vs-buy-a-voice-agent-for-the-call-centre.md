---
title: Build vs buy a voice agent for the call centre
group: AI PM Cases
order: 15
---
# Build vs buy a voice agent for the call centre

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your call centre handles 1.2M calls/month; leadership wants a voice agent for routine calls (balance, order status, appointment changes). Vendors promise 50% containment in 8 weeks; internal build estimate is 2 quarters. Objective: choose path and scope that deliver savings without a customer-experience or compliance failure. Constraints: call recording/consent rules, accents and languages of your base, integration with telephony and CRM, peak-season deadline in 5 months.

## Clarifying questions
- Call mix: which intents are routine, high-volume, low-emotion?
- Current cost per call and per resolved call, by intent?
- Languages, accents, noise conditions, elderly/vulnerable callers?
- Vendor terms: per-minute pricing, data use, latency, exit, reference customers at our scale?
- Build team availability: speech, telephony, dialogue, eval skills in-house?

## Structure
1. Intent-level economics: where automation pays.
2. Total cost of ownership: vendor fees vs build + run + telephony.
3. Quality/compliance gates: latency, accuracy, escalation.
4. Phased decision with pilot evidence before scale commitment.

## Model solution
Hypothetical call mix: top 5 routine intents = 45% of 1.2M = 540k calls/month, average handle time 4.5 minutes, human cost $1.10/minute fully loaded → $4.95/call. If voice agent resolves 60% of those without human, count vendor cost on *all* attempted calls, not only resolved ones: vendor hypothetical $0.35/minute × 3.5 min = $1.23 plus telephony $0.15 ≈ $1.38 per attempted call, so 540k attempts cost ≈ $745k/month, while 324k resolutions avoid 324k × $4.95 ≈ $1.60M of human cost → net saving ≈ $860k/month. Even at 40% resolution (216k × $4.95 − $745k), ~$325k/month. The prize is large; the risk is experience and compliance, not arithmetic.

Build TCO (hypothetical): 6 engineers × 2 quarters ≈ $900k, plus speech/LLM/TTS usage ~$0.18/minute, telephony, and 2 engineers ongoing. At 540k calls × 3.5 min = 1.89M minutes/month, usage ≈ $340k/month vs vendor ≈ $745k/month (fees+telephony). Build saves ~$400k/month at scale but arrives after peak season and carries speech-quality risk (barge-in, latency under 800ms turn-taking, accent robustness) that vendors have already solved.

Recommendation: **buy for speed, own the assets that matter.** Pilot vendor on 2 intents (order status, appointment change) with 5% of traffic for 4 weeks; contract protections: no training on our calls, data residency, latency and containment SLAs with credits, price caps, exit with our prompts/evals/transcripts exportable. Own intent taxonomy, eval set (1,000 labelled calls), dialogue policy, and escalation design — these transfer if we later build. Decision gate after pilot: containment ≥50% on pilot intents, CSAT within 0.2 of human baseline, escalation with context working, complaint rate not elevated. Then scale to 5 intents before peak; revisit build in year 2 with real volume data and a trained internal team shadowing the vendor.

Experience design non-negotiables: disclose AI upfront, offer human escape at any point ("agent" keyword + frustration detection), confirm numbers/dates by read-back, never trap callers in loops, vulnerable-caller detection routes to humans.

## Diagram

```text
[Caller] --> [Disclose AI + human escape always available]
                    |
                    v
        [Routine intent? balance / status / appointment]
              | yes                         | no / vulnerable
              v                             v
 [Vendor voice agent: read-back      [Human agent with
  confirmation of numbers/dates]      full context]
              |
     [Verified containment: no callback in 7 days]
              |
     [Pilot gate: CSAT, complaints] --> [Scale or revisit build]
```

## Two alternates, and when each wins
- **Build from day one.** Wins if voice is core differentiation, volume is far larger, or data rules forbid vendors; loses peak season and risks speech-quality basics.
- **IVR upgrade + callback, no AI voice.** Wins if routine intents are simple keypad-friendly and trust is fragile; loses natural-language flexibility and most containment.

## Metrics and guardrails
Containment with verified resolution (no callback in 7 days), CSAT by intent, average handle time, escalation rate and wait, complaint rate, latency/turn-taking quality, cost per resolved call. Guardrails: human escape always available, consent/recording compliance, vulnerable-caller routing.

## Scaling and deployment — AWS / GCP / Azure
Telephony integration (SIP, existing contact centre) decides much: AWS Connect + Lex/Bedrock, GCP Google Cloud Contact Center AI (CCAI) / Dialogflow CX, Azure Communication Services + Azure OpenAI — or vendor overlay on current stack. Peak concurrency, regional numbers, and call-recording retention are the scaling constraints, not the LLM.

## Traps
- Vendor containment defined as "didn't reach human", including hang-ups.
- Piloting on easy intents then extrapolating to emotional ones.
- No read-back confirmation for numbers, dates, money.
- Contract without data-use, SLA, and exit terms.
- Forgetting peak concurrency and failover to humans.

## Follow-ups, with answers
**Pilot containment 35%, below gate.** Diagnose by intent and failure type (recognition, dialogue, backend); fix top failure or narrow scope — do not scale hope.
**Vendor raises prices at renewal.** Owned evals/prompts and a credible build shadow team are negotiating leverage; price caps negotiated now matter.
**Accents underperform.** Slice eval by accent/language; require vendor improvement plan with dates or route those callers to humans proactively.
**Union/staff concerns.** Position on routine-call deflection and redeployment to complex calls; share pilot data early.

## Rollout and decision timeline
Weeks 1–3: intent analysis, eval set of 1,000 labelled calls, vendor selection with reference calls at similar scale, contract terms on data, SLAs, and exit negotiated while leverage exists. Weeks 4–7: pilot two intents at 5% of traffic with human-escape and read-back confirmation, daily review of failed calls by intent and accent slice. Week 8 gate: verified containment, CSAT, complaints, and cost per resolved call decide scale, narrow, or stop. Scale to five intents before peak with concurrency load testing and failover-to-human drills; internal shadow team documents dialogue policy and failure taxonomy for the year-two build decision. Sensitivity: if pilot containment is strong only because pilot intents are easiest, expansion forecasts must use per-intent resolution rates, not the pilot average. Staff communication runs parallel from week 1; surprise automation announcements poison adoption internally.

## Deep dive — sensitivity, failure drills and operating plan

### Where the buy case actually breaks

With 540,000 attempted routine calls monthly, human cost of USD 4.95 per call, and vendor-plus-telephony cost of USD 1.38 per attempt, monthly net saving at verified resolution rate $r$ is:

$$
\text{net} = 540{,}000\,(4.95r - 1.38), \qquad r^{*} = \frac{1.38}{4.95} \approx 27.9\%
$$

At $r = 0.35$ the saving is about USD 190,000 a month; at $r = 0.40$, about USD 324,000; at $r = 0.50$, about USD 591,000; at $r = 0.60$, about USD 859,000. The vendor promise of 50% containment therefore has real headroom, but the pilot gate of 50% is a quality gate, not an economic necessity — economics alone would tolerate far worse, so CSAT and complaint gates must not be traded away.

Three sensitivities move the break-even materially. First, a 30% vendor price rise lifts per-attempt cost to $0.15 + 1.30 \times 1.23 \approx$ USD 1.75, pushing $r^{*}$ to about 35.3% and cutting the $r = 0.50$ saving to roughly USD 392,000. Second, if fully loaded human cost is USD 0.80 per minute rather than USD 1.10, human cost per call falls to USD 3.60 and $r^{*}$ rises to $1.38/3.60 \approx 38.3\%$. Third, false containment: if claimed containment is 60% but 20% of those callers ring back within seven days, effective resolution is $0.60 \times 0.80 = 48\%$, and saving drops to about USD 538,000. Callbacks would need to exceed roughly 53.5% of claimed containments before the vendor loses money outright — but customer trust would be gone long before that arithmetic flipped.

The build comparison also sharpens with honest telephony accounting. Build usage at USD 0.18 per minute over 3.5 minutes is USD 0.63 per call, plus USD 0.15 telephony, totalling USD 0.78 against the vendor's USD 1.38 — a USD 0.60 per-call advantage, or about USD 324,000 monthly at current volume. Subtract an assumed USD 50,000 monthly for two ongoing engineers and the advantage is about USD 274,000, repaying the USD 900,000 build in roughly 3.3 months after launch. But launching two quarters later than a vendor forgoes perhaps four months of vendor savings near USD 859,000, about USD 3.44 million, which the build advantage needs roughly $3{,}440{,}000 / 274{,}000 \approx 12.6$ months to claw back. Volume flips the answer too: run-cost parity before recovering build cost arrives at $50{,}000 / 0.60 \approx 83{,}000$ attempts a month, far below today's 540,000, so at this scale build wins on steady-state cost and loses only on timing and speech-quality risk. Buy-now, build-later is rational here.

### Failure drill: peak Monday, wrong appointment dates

On the first peak-season Monday, concurrency triples, turn-taking latency climbs past 800 milliseconds, and the agent begins mishearing appointment dates for one accent group, confirming changes that were never requested. Detection: p95 turn latency by intent, verified containment sliced by accent and language with an alert on any slice trailing the average by more than ten percentage points, callback rate within seven days, and complaints per 1,000 attempted calls. Containment is to cap vendor traffic at the last known-good concurrency, route the affected intent straight to humans with context attached, and generate a proactive callback list from calls where read-back confirmation was skipped or low-confidence. Rollback means reverting the vendor dialogue version and re-enabling the previous prompt bundle, not merely restarting the service. The Contact Centre Operations Lead owns the traffic cap decision; waiting for vendor support while callers absorb the failure is the one unacceptable option.

### 30-60-90 operating plan

Days 0–30, owned by the Product Manager with Procurement and Compliance: finish intent analysis, label the 1,000-call eval set, and sign contract terms covering no training on calls, data residency, latency and containment SLAs with credits, price caps, and export of prompts, evals, and transcripts. Gate: signed exit rights before any caller hears the agent. Days 31–60, owned by Telephony Engineering and the QA/Eval Lead: pilot order status and appointment change at 5% of traffic, review failed calls daily by intent and accent slice, and load-test peak concurrency. Gate: verified containment at or above 50%, CSAT within 0.2 of human baseline, complaints not elevated. Days 61–90, owned by Contact Centre Operations with Workforce Management: scale toward five intents ahead of peak, rehearse failover-to-human, and staff the internal shadow team documenting dialogue policy for the year-two build decision. Gate: failover drill passed under simulated peak before the seasonal ramp begins.

### Sources
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Error budget policy, Google SRE Workbook](https://sre.google/workbook/error-budget-policy/)

## Rubric (/100)
Intent economics 25 · build/buy TCO with timing 25 · pilot and contract protections 20 · experience/compliance design 20 · scale/revisit plan 10.

## 60–90 second closing
"Routine intents are the prize: hypothetically 540,000 calls a month at about $4.95 human cost; resolving 60% via a vendor at roughly $1.38 per attempted call saves about $860k a month net of vendor fees on every attempt. Building is cheaper at scale but misses peak season and risks basic speech quality. So buy for speed, own the transferable assets — intent taxonomy, eval set, dialogue policy, escalation design — and pilot two intents at 5% of traffic with hard gates on verified containment, CSAT, and complaints. Contract for no training on our calls, SLAs, price caps, and exit rights. Scale before peak if gates pass; revisit build in year two with real data."
