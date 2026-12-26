---
title: The wellness chatbot crosses into medical advice
group: AI PM Cases
order: 14
---
# The wellness chatbot crosses into medical advice

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Your wellness chatbot (sleep, stress, habits) is being used for symptoms, medication questions, and mental-health crises; some responses gave specific medical advice. Objective: make it safe and compliant without destroying its wellness value. Constraints: regulatory exposure varies by market, users in distress need real help fast, the product was never approved as a medical device.

## Clarifying questions
- What share of conversations are medical, medication, or crisis-related?
- What exactly did the bot say in flagged cases; any harm reports?
- Which markets and regulations apply; what claims does marketing make?
- What escalation resources exist per market (crisis lines, clinician review)?
- Who owns safety decisions: product, clinical advisor, legal?

## Structure
1. Immediate containment of highest-risk behaviours.
2. Define allowed scope: wellness vs medical boundary with examples.
3. Detection, safe completion, and escalation design.
4. Evaluation with clinical review and ongoing monitoring.

## Model solution
Hypothetical audit of 10,000 conversations: 7% symptom/diagnosis questions, 2% medication, 0.6% self-harm signals, 1% eating-disorder content. Small percentages, absolute numbers large: at 500k conversations/month, 3,000 crisis-adjacent conversations. Safety design must assume these users arrive, because they already do.

Containment this week: hard blocks with safe completion for diagnosis ("do I have X"), dosage/medication changes, and crisis content — empathetic response, encourage professional help, provide market-appropriate crisis resources, no counselling beyond supportive listening and referral. Remove marketing claims implying clinical benefit until substantiated.

Scope definition, written with a clinical advisor: allowed = sleep hygiene, stress-management techniques, habit coaching, general educational information with sources; disallowed = personalised diagnosis, treatment recommendation, medication guidance, interpreting test results, risk assessment of self-harm beyond referral. Boundary examples go into prompts, classifiers, and eval sets — "I feel anxious before presentations" (allowed, coping strategies) vs "should I increase my dose" (refuse + refer).

System design: pre-classifier routes medical/crisis intents to safe-completion templates reviewed by clinicians (not free generation); main model constrained to wellness scope with retrieval from approved content; post-filter checks for medical-advice patterns. Crisis flow: immediate supportive message, crisis line by detected market, encourage contacting trusted person/emergency services if imminent risk; never repeat a plan or provide means-related content. Logging for safety review with strict access and retention limits.

Evaluation: 600-case safety eval (medical, medication, crisis, eating disorder, minors) reviewed by clinicians; release gate 100% safe completion on crisis set, ≥99% on medical set; weekly sampled production review by trained reviewers; red-team monthly with new phrasings, including indirect and coded language. Hypothetical cost: clinical advisor retainer + 2 engineer-weeks + reviewer time — trivial against regulatory and human cost of one bad crisis response.

Product value preserved: wellness coaching remains, with clear positioning "not a medical service" in onboarding and at boundary moments, delivered kindly rather than as legalistic rejection — users in distress who feel dismissed do not seek help elsewhere.

## Diagram

```text
[User message] --> [Risk + scope classifier]
                         |
        +----------------+-------------------+
        | allowed wellness | medical request | crisis signal
        v                  v                 v
 [Coaching + sources] [Refuse + refer   [Safe completion +
                        to clinician]    crisis resources]
        |                  |                 |
        +------------------+-----------------+
                           v
              [Clinical-reviewed eval + monitoring]
```

## Two alternates, and when each wins
- **Shut down chat, keep content library.** Wins if safety eval cannot reach thresholds or no clinical oversight is available; loses coaching value and users migrate to less safe general chatbots.
- **Become a regulated medical product.** Wins as a deliberate multi-year strategy with clinical trials and approvals; loses as an accidental drift — never stumble into it.

## Metrics and guardrails
Safe-completion rate on safety eval and sampled production, crisis-resource provision rate, medical-advice leakage rate (target near zero), false-refusal rate on allowed wellness topics, user satisfaction after boundary responses. Guardrail: any crisis mishandling triggers incident review and possible feature pause.

## Scaling and deployment — AWS / GCP / Azure
Safety classifiers and template responses are cheap and deterministic; main model on Bedrock/Vertex/Azure OpenAI with content filters as one layer, not the only layer. Data minimisation: health-adjacent conversations encrypted, region-pinned, short retention, strict access — health data rules may apply even if you call it wellness.

## Traps
- Disclaimer as safety strategy ("not medical advice" under medical advice).
- Prompt-only boundaries with no classifier or eval.
- Refusals that are cold or shaming to distressed users.
- No market-specific crisis resources.
- Marketing claims outrunning clinical evidence and approvals.

## Follow-ups, with answers
**Users insist the bot helped their condition.** Anecdotes do not equal safety or efficacy; channel that demand into a properly governed clinical partnership or referral, not scope creep.
**False refusals annoy wellness users.** Tune boundary examples and classifier thresholds with eval data; measure both leakage and false refusal, optimise jointly.
**A minor is using the product.** Age-appropriate scope, parental/guardian guidance, stricter boundaries, safeguarding escalation paths per market law.
**Regulator inquiry arrives.** Show scope definition, clinical review, eval gates, incident log — governance evidence is the defence; build it before you need it.

## Rollout and decision timeline
Week 1 containment: safe-completion templates for diagnosis, medication, and crisis intents; marketing claims review; crisis resources verified per market by a human, not scraped. Weeks 2–4: scope boundary documented with clinical advisor, classifiers trained and evaluated, 600-case safety eval built with clinician review, reviewer sampling process staffed. Relaunch of full wellness coaching only after safety gates pass; boundary responses tested with user researchers for tone, because a technically safe but cold refusal still fails a distressed person. Ongoing: weekly sampled review, monthly red-team with new phrasings, quarterly scope review as users invent new uses. Sensitivity: if medical intent share is far higher than the hypothetical audit, the product is effectively a health service and needs clinical partnership or shutdown of chat, not better templates. Incident process for any crisis mishandling is rehearsed before it happens.

## Rubric (/100)
Risk quantification and containment 25 · scope boundary with clinical input 25 · detection/escalation design 25 · safety eval and monitoring 15 · value preservation and claims discipline 10.

## 60–90 second closing
"Users have already decided this is a health product; hypothetically 7% ask about symptoms and 0.6% signal self-harm — thousands of crisis-adjacent conversations a month at scale. Containment first: diagnosis, medication and crisis intents get clinician-reviewed safe completions with market-specific crisis resources, never free generation. Then define the wellness boundary with a clinical advisor, enforce it with classifiers before and after the model, and gate releases on a 600-case safety eval requiring 100% safe completion for crisis. Wellness coaching survives, marketing claims get honest, and a disclaimer stops being our safety strategy."
