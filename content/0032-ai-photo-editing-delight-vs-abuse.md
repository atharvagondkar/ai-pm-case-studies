---
title: AI photo editing: delight vs abuse
group: AI PM Cases
order: 32
---
# AI photo editing: delight vs abuse

## Prompt, objective and constraints

A photo app with 50 million monthly users wants one-tap generative editing: remove objects, extend backgrounds, restyle portraits. Growth forecasts a step-change in sharing; Trust & Safety warns the same tools enable non-consensual intimate imagery, impersonation and synthetic evidence. You own the launch. Objective: ship editing people love while making the harmful uses hard, detectable and reversible. Constraints: edits must feel instant on mid-range phones, minors use the app, and several jurisdictions are tightening synthetic-media law. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Which edits are in scope at launch? I assume object removal, background extension and style transfer on the user's own photos — not face-swap onto other people.
- Who can be depicted? Editing your own selfie and editing a stranger's photo are different products with different consent requirements.
- What is today's abuse baseline — reports per 10,000 shares, takedown time? Without it, 'safe enough' is unmeasurable.
- Must edits work offline? On-device inference changes what screening is possible before an image leaves the phone.

## Structure

1. Tier edits by harm potential, not by technical novelty. 2. Put screening before generation, provenance after it. 3. Price the safety stack into unit economics. 4. Launch to a cohort where report rates, not just delight, gate expansion.

## Model solution

Tier the feature set. Tier 1 (launch): object removal, background extend, colour/style on any photo. Tier 2 (gated): portrait retouching of the account holder, verified by a liveness-matched selfie. Tier 3 (not shipping): face-swap, undress-adjacent body edits, editing identifiable third parties. This is a product decision disguised as a policy one: most delight lives in Tier 1, most catastrophic harm in Tier 3.

Screening happens at three points. Input: hash-matching against known CSAM databases (PhotoDNA-style) plus classifiers for nudity involving apparent minors — any hit blocks and routes to the legally required reporting path, no appeal to a growth metric. Prompt/instruction: block sexualised edits of real people and instructions targeting protected contexts (elections, emergencies) with a maintained policy list. Output: re-screen the generated image, because inpainting can create what the input did not contain; attach C2PA content credentials and an invisible watermark so downstream platforms can detect AI origin. Rate-limit by account age and behaviour: hypothetical new accounts get 5 generative edits a day, established accounts 100, and burst patterns trigger step-up verification — abuse at scale needs volume, so make volume expensive.

Economics, hypothetical: 8 million users try editing monthly, 6 edits each = 48m generations. At $0.012 inference plus $0.004 screening/provenance per edit, monthly cost is 48m × $0.016 = $768k. If editing lifts 30-day retention by 1.2 percentage points among triers and a retained user is worth $3.50/month in ads/subscription, incremental value is 8m × 1.2% × $3.50 = $336k/month — less than cost. So either inference must fall (smaller model, on-device for Tier 1), editing must sit partly behind subscription, or retention lift must be proven larger. That arithmetic, not enthusiasm, sets the free quota: cap free edits where marginal cost meets marginal retention value, and sell headroom.

Measurement pairs delight with harm on one dashboard: edit completion, share rate and 7-day return beside reports per 10,000 edited shares, confirmed-violation rate, median takedown time and watermark-detection rate on re-uploads. Expansion gates pre-commit: confirmed non-consensual imagery above a near-zero threshold pauses Tier 2 automatically.

## Diagram

```text
[Photo + edit request] --> [Tier by harm potential]
                                        |
                    [Input screening BEFORE generation]
                              | pass            | blocked
                              v                 v
                    [Generate edit]       [Refuse / safe alternative]
                              |
                    [Provenance manifest attached]
                              |
                    [Report rate + retention gate expansion]
                              |
                    [Quota priced from inference + screening cost]
```

## Two alternates — when each wins

**On-device-only editing with a small model.** Wins on privacy, latency and marginal cost, and nothing leaves the phone to screen; loses on quality, and you cannot update safety classifiers quickly or see abuse patterns. Best if Tier 1 quality is good enough. **Server-side with heavy screening (my recommendation).** Wins on model quality and central policy updates within hours; loses on cost and creates a data-protection burden for uploaded photos. Switch if inference cost per edit falls below roughly $0.003 or regulators require on-device processing for minors.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10×, generation queues and screening classifiers become the latency budget; cache style models at the edge and run input screening asynchronously only for low-risk tiers — never for minor-safety checks. Deployment: AWS Bedrock/SageMaker or Rekognition moderation, Google Vertex AI with Vision AI SafeSearch, or Azure AI Foundry with AI Content Safety; store provenance manifests alongside media in S3/GCS/Azure Blob, and keep hash-matching in an isolated account/project/subscription with strict access logging.

## Traps

- Launching face-swap because competitors did, then discovering consent cannot be retrofitted.
- Watermarking as the whole strategy: crops and screenshots strip metadata, so detection needs multiple signals.
- Measuring shares while reports lag by days; harm metrics need leading indicators like blocked-attempt rates.
- Free unlimited generation, which subsidises abuse farms and burns the inference budget on non-users.

## Follow-ups with model answers

**A viral trend uses edits to mock a private individual. Response?** Treat as a policy incident: detect the template/prompt pattern, block the specific transformation, expedite reports from the depicted person, and publish what changed. Speed matters more than perfect classification.

**How do you protect minors specifically?** Default private accounts, no portrait editing of apparent minors beyond basic filters, stricter rate limits, and no generative edits on photos flagged as containing minors. When age is uncertain, apply the stricter rule.

**What would make you pull the feature?** Confirmed CSAM generation, a bypass that produces non-consensual imagery at scale, or takedown times breaching our published commitment. Pre-commit these so the decision is execution, not debate.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Harm tiering | Edits segmented by abuse potential with explicit not-shipping list |
| Safety stack | Input, instruction and output screening plus provenance and rate limits |
| Economics | Cost per edit vs retention value setting quotas and paywall |
| Gates | Harm metrics with automatic pause thresholds beside delight metrics |

## 60–90 second closing

My launch is deliberately narrower than the demo: object removal, background extension and styles for everyone; portrait edits only of the verified account holder; no face-swap. Screening runs before and after generation, every output carries provenance, and volume limits make abuse farms uneconomic. The hypothetical maths says unlimited free editing loses money, so quotas and a subscription tier fund the safety stack. We expand only while report rates and takedown times stay inside pre-committed gates. Delight that depends on ignoring the worst use is not a feature; it is a liability with good engagement.
