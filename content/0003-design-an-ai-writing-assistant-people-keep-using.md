---
title: Design an AI writing assistant people keep using
group: AI PM Cases
order: 3
---
# Design an AI writing assistant people keep using

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Design an AI writing assistant for professionals that people still use in week 8, not just week 1. The market is crowded with generate-from-scratch tools whose novelty fades. Objective: a product with a repeatable weekly habit and defensible retention. Constraints: works inside existing tools (email, docs), latency under ~2 seconds for inline help, no training on user text without consent, small team.

## Clarifying questions
- Which writer first: support agents, sales reps, managers, founders? Their repeat tasks differ.
- What writing moment recurs weekly and is painful enough to change behaviour?
- Where does text live, and what context (thread, CRM, prior tone) may we use?
- Success metric: weekly retained writers, accepted suggestions, or time saved?
- What must it never do — invent facts, change meaning, sound like everyone else?

## Structure
1. Pick a beachhead persona and a recurring job, not "writing" in general.
2. Design the loop: trigger → draft help → user edit → learn preferences → faster next time.
3. Define quality: voice match, factual safety, edit distance.
4. Retention mechanics and pricing aligned to habit.

## Model solution
Beachhead: customer-facing professionals (sales, success, support leads) writing 15–30 consequential emails a week. Their pain is not blank-page creativity; it is the awkward follow-up, the price-pushback reply, the escalation apology — high-stakes, repetitive, tone-sensitive. A general "write anything" box competes with every chatbot; an in-inbox assistant that knows the thread, the account, and your voice competes with doing nothing.

Core experience:
- **Reply intents, not prompts:** buttons like "nudge politely", "hold price, add value", "apologise + fix" generate a draft in the user's voice from the thread. One click, editable inline, never auto-sent.
- **Voice profile from sent mail** (opt-in): greeting style, sign-off, sentence length, formality per audience. Show the profile; let users correct it. This is the retention asset — it improves with use and is painful to rebuild elsewhere.
- **Guardrails:** factual claims pulled only from thread/CRM fields and highlighted; numbers and dates flagged for confirmation; tone check warns "this reads colder than your usual style".
- **Learning loop:** every edit is a preference signal (with consent): shortened drafts teach brevity; deleted hedging teaches directness. Weekly "your assistant learned 3 things" summary makes progress visible.

Hypothetical sizing: 100,000 target professionals in reachable channels; if 8% activate and week-8 retention of activated is 45%, that is 3,600 habitual users; at $16/month, $57.6k MRR — small, so expansion is team plans: if each retained user pulls in 2 teammates within a quarter, seats triple. Retention maths drives roadmap: lifting week-8 retention 45% → 55% is worth more than doubling top-of-funnel activation, because retained users expand and churn less. Hence roadmap order: voice quality and reply-intent coverage before new surfaces.

Quality targets: acceptance with minor edits ≥60% of drafts, median edit distance under 25% of characters, factual-flag precision high enough that flags are trusted (false alarms under 10%). Latency: first tokens under 800ms, full draft under 2.5s; longer drafts stream.

## Diagram

```text
[Inbox thread] --> [Reply-intent button: nudge / hold price / apologise]
                         |
        [Voice profile]--+--> [Draft in user voice + fact flags]
                         |              |
                         |        [User edits, never auto-send]
                         |              |
                         +<-- [Edit = preference signal, with consent]
                                        |
                              [Faster, better next draft]
```

## Two alternates, and when each wins
- **Standalone AI document editor.** Wins for long-form creators and marketing teams; loses for email-heavy professionals because it adds a destination instead of removing friction.
- **Grammar/style checker with AI rewrite.** Wins as a broad, low-trust-barrier wedge; loses on differentiation and willingness to pay — correction is a feature, judgement is a product.

## Metrics and guardrails
North star: weekly retained writers completing ≥3 assisted sends. Supporting: draft acceptance, edit distance, time-to-send vs baseline, voice-profile corrections. Guardrails: factual errors reaching send, complaints about tone, privacy incidents, percentage of drafts sent unedited (too high signals over-trust).

## Scaling and deployment — AWS / GCP / Azure
Per-user voice profiles and thread context are the sensitive data: encrypt at rest, region-pin, delete on request. Small model for tone scoring, larger for drafting; cache voice profile embeddings. AWS (Bedrock + KMS), GCP (Vertex AI + Cloud KMS), Azure (Azure OpenAI + Key Vault) are equivalent here; pick by enterprise customers' identity stack — SSO/SCIM matters more than model choice.

## Traps
- Building for "everyone who writes" and retaining no one.
- Optimising generation wow instead of edit-distance and repeat use.
- Sounding polished but generic — voice flattening kills trust.
- Training on user mail by default; one headline ends the company.
- Auto-send or send-without-review for consequential mail.

## Follow-ups, with answers
**Chatbots already do this free.** They lack thread context, voice profile, and in-flow placement; our moat is accumulated preference and workflow position, not raw generation.
**Users accept drafts but retention still falls.** Acceptance measures politeness, not value; check assisted sends per week and whether specific intents repeat — maybe we solved a monthly pain, not a weekly one.
**Voice profile feels creepy.** Make it visible, editable, opt-in, and deletable; transparency converts creepiness into control.
**Enterprise wants admin controls.** Add retention policies, DLP redaction, audit logs — but only after the individual habit is proven.

## Rollout and decision timeline
Start with 200 design partners recruited from customer-facing roles, not a public launch: their sent-mail voice profiles and reply-intent usage tell us which five intents cover most weekly pain. Weeks 1–4 focus only on follow-up nudges and price-pushback replies, because narrow excellence creates the first habit; measure assisted sends per week, not signups. Weeks 5–8 add escalation apologies and internal updates, plus the weekly "what your assistant learned" summary, and test whether visible learning lifts week-8 retention. Pricing experiment runs after habit is proven: $12 vs $16 individual, team plan seeded by inviting the user's manager only after the user has three assisted sends. Sensitivity: if voice match does not beat a generic draft in blind user preference tests by week 4, the moat story is false and we pivot to intent coverage and workflow placement as differentiators. Kill criterion: week-8 retention of activated users under 30% despite intent and placement fixes means the job is monthly, not weekly, and the product needs a different beachhead.

## Rubric (/100)
Persona/job specificity 20 · retention loop and moat 25 · quality/voice/factual design 20 · quantified retention economics 15 · metrics, guardrails, privacy 20.

## 60–90 second closing
"I would not build a general writing tool; novelty churns. I would build for customer-facing professionals facing the same awkward emails weekly, inside the inbox, with one-click reply intents that draft in their own voice from thread context — never auto-sent, facts highlighted for checking. The retention engine is the voice profile: it improves with every edit, is visible and correctable, and is painful to rebuild elsewhere. Hypothetically, lifting week-8 retention from 45 to 55% beats doubling acquisition, so roadmap money goes to voice quality and intent coverage first. Success is weekly writers completing three or more assisted sends, with acceptance above 60% and factual errors near zero."
