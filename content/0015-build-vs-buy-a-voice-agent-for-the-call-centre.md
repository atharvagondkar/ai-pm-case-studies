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

## Rubric (/100)
Intent economics 25 · build/buy TCO with timing 25 · pilot and contract protections 20 · experience/compliance design 20 · scale/revisit plan 10.

## 60–90 second closing
"Routine intents are the prize: hypothetically 540,000 calls a month at about $4.95 human cost; resolving 60% via a vendor at roughly $1.38 per attempted call saves about $860k a month net of vendor fees on every attempt. Building is cheaper at scale but misses peak season and risks basic speech quality. So buy for speed, own the transferable assets — intent taxonomy, eval set, dialogue policy, escalation design — and pilot two intents at 5% of traffic with hard gates on verified containment, CSAT, and complaints. Contract for no training on our calls, SLAs, price caps, and exit rights. Scale before peak if gates pass; revisit build in year two with real data."
