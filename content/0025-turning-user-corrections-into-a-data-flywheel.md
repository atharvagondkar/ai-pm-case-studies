---
title: Turning user corrections into a data flywheel
group: AI PM Cases
order: 25
---
# Turning user corrections into a data flywheel

> All company numbers below are hypothetical teaching data, invented for this case.

## Prompt, objective and constraints
Users correct your AI's outputs daily (edit drafts, fix extractions, re-route tickets) but corrections evaporate. Objective: build a flywheel where corrections improve the product measurably, with consent and quality control. Constraints: corrections are noisy and biased toward engaged users, privacy/consent for training use, risk of learning user errors or gaming.

## Clarifying questions
- Which corrections exist today and are they logged with context?
- Consent basis for using corrections in training/evaluation?
- Correction quality: who corrects, and how often are they right?
- Improvement target: model, prompts, retrieval, personalisation?
- How will we prove the flywheel works (eval before/after)?

## Structure
1. Capture corrections with full context, minimally burdensome UX.
2. Clean, label, and weight corrections; separate personalisation from global learning.
3. Feed eval sets first, training second.
4. Close the loop visibly so users keep correcting.

## Model solution
Capture design: every edit is a diff — original output, corrected output, context (input, sources, model version), user action type (accept/edit/reject/re-route). Make explicit feedback one tap ("wrong fact", "wrong tone", "missing info") but rely mainly on implicit edits users already make; asking for extra labelling labour kills volume.

Hypothetical volume: 200k outputs/day, 18% edited, 4% rejected → 44k correction signals/day. After deduplication and quality filtering (below), ~12k usable/day — plenty; the bottleneck is quality, not quantity.

Quality pipeline:
- **Validation:** automated checks (corrected extraction passes schema/arithmetic; edited draft length sane); sampled human review to estimate correction accuracy by type (hypothetical: factual corrections 92% right, tone edits are preference, not truth).
- **Bias handling:** power users overrepresented; weight by user segment, cap per-user contribution, include random-sample labelling to estimate true error distribution.
- **Poisoning/gaming:** anomaly detection on correction patterns, trusted-user weighting, never train directly on unfiltered stream.
- **Consent/privacy:** clear opt-in for training use, PII scrubbing, deletion honoured in datasets, enterprise data excluded unless contract allows.

Use order matters: corrections first enrich **eval sets** (real failure distribution), then prompt/retrieval fixes (fast wins), then fine-tuning/personalisation. Personalisation loop (per-user voice/preferences) is separate from global model improvement and often delivers value sooner with less risk.

Flywheel proof: holdout eval refreshed monthly from corrections; report quality trend (hypothetical target: factual error rate 3.2% → 2.1% in two quarters; edit distance down 15%). Visible loop-closing: "Your corrections improved invoice extraction" release notes, per-user "assistant learned your style" summaries — users who see impact keep teaching.

Governance: dataset versioning, correction provenance, ability to remove a user's data and retrain/adjust, bias audits by segment/language.

## Diagram

```text
[AI output] --> [User edits / rejects / corrects, with context]
                              |
                    [Dedupe + quality filter + weighting]
                              |
              +---------------+---------------+
              | personal preference           | global truth
              v                               v
        [Per-user profile]          [Eval set first, training second]
              |                               |
              +---------------+---------------+
                              v
              [Visible loop-closing: 'your corrections helped']
```

## Two alternates, and when each wins
- **Explicit labelling programme (paid annotators).** Wins for gold-standard eval and rare categories; loses on real-distribution coverage and cost at scale — complement, not substitute.
- **Train directly on all corrections nightly.** Wins on speed theatre; loses on noise, bias, poisoning, and consent risk.

## Metrics and guardrails
Correction capture rate, usable-signal rate, correction accuracy by type, eval quality trend, edit distance/acceptance trend, segment bias in improvements. Guardrails: consent coverage, PII incidents, poisoning detection, per-user contribution caps.

## Scaling and deployment — AWS / GCP / Azure
Event pipeline into warehouse/lake (S3/BigQuery/Azure Data Lake), PII scrubbing, dataset versioning, training on SageMaker/Vertex/Azure ML. The hard parts are consent, provenance and deletion propagation, identical on any cloud.

## Traps
- Treating every edit as ground truth.
- Training on enterprise/user data without consent basis.
- Flywheel claims without holdout eval proof.
- Feedback UX so burdensome only angry users respond.
- Personalisation and global learning conflated.

## Follow-ups, with answers
**Corrections mostly from one segment.** Weighting, targeted sampling, segment-level quality reporting; do not let loud users steer global model.
**Users game corrections to bias outputs.** Caps, trusted weighting, anomaly detection, human review for training batches.
**Legal restricts training use.** Use corrections for eval and personalisation within consent; aggregate statistics still guide roadmap.
**Quality plateaus.** Corrections reveal remaining errors are capability limits; invest in retrieval/model upgrade, keep flywheel for regression detection.

## Rollout and decision timeline
Month 1: correction capture with context and consent flows, PII scrubbing, quality pipeline with sampled human review to estimate correction accuracy by type. Month 2: corrections feed eval-set refresh and prompt/retrieval fixes; first before/after quality read on holdout. Month 3: personalisation loop for consenting users, visible learning summaries, and training-data pipeline with bias weighting and poisoning checks if volume and quality justify. Gate: measurable quality improvement on holdout without segment regressions; otherwise flywheel claims stop until the pipeline improves. Sensitivity: if correction accuracy is low for a category, that category needs expert labelling rather than user signals; if consent coverage is thin, aggregate and eval uses carry the value. Dataset versioning and deletion propagation are audited before any model trains on corrections.

Measure flywheel health itself, not only product quality: correction rate per thousand outputs, share of corrections that become eval cases, time from correction pattern detection to shipped fix, and repeat-error rate for previously corrected failure types. If users keep correcting the same mistake, the loop is broken regardless of dataset size. Publishing a short monthly internal note on top correction themes and fixes shipped keeps product, ML, and support aligned on what users are actually teaching us.

That discipline turns corrections from exhaust into an asset with an owner, a budget, and a measurable return each quarter.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: when does the flywheel stop being a flywheel?

The base arithmetic is $200{,}000 \times (0.18+0.04)=44{,}000$ signals a day, of which $12{,}000$ survive filtering, a usable yield of $y=12/44 \approx 27.3\%$. Write training-eligible volume as

$$
U = 200{,}000\,(e+r)\,y\,c
$$

where $e$ is edit rate, $r$ rejection rate and $c$ the share with training consent. Three stresses matter. First, engagement: if edits fall to $10\%$ and rejections to $2\%$, signals drop to $24{,}000$ and usable volume to $24{,}000 \times 0.273 \approx 6{,}545$ a day — still workable, so capture volume is not the fragile variable. Second, consent: at $c=0.4$, only $12{,}000 \times 0.4=4{,}800$ corrections a day may train global models; at $c=0.8$ that doubles to $9{,}600$. If a training refresh needs $5{,}000$ fresh examples a day to avoid recycling stale failures, the consent break-even is $c^{*}=5{,}000/12{,}000 \approx 41.7\%$; below it, corrections should feed eval sets and personalisation only, and the training claim must be dropped. Third, correctness: wrong usable labels per day equal $12{,}000(1-a)$ for correction accuracy $a$, giving $960$ at the hypothetical $92\%$, $1{,}800$ at $85\%$ and $3{,}000$ at $75\%$. If governance caps wrong labels at $10\%$ of a training batch, the recommendation flips at $a<90\%$ — uncomfortably close to the $92\%$ base, so factual corrections need sampled verification continuously, not once at launch. Bias caps are cheaper than they look: capping power users can discard up to $1-5/12 \approx 58.3\%$ of usable volume before hitting the $5{,}000$ floor, so fairness weighting should be aggressive. Finally, the prize: cutting factual errors from $3.2\%$ to $2.1\%$ on $200{,}000$ outputs avoids $0.011 \times 200{,}000=2{,}200$ errors a day; delivering only a third of that gain still avoids about $600$ a day, which sets the bar the review operation must beat.

### Failure drill: poisoned payee names

Pre-mortem: a coordinated group (or one enterprise tenant with a broken template) systematically "corrects" invoice extractions so a fraudulent payee name replaces the real one; the pipeline learns it, and extraction starts proposing the wrong payee to everyone. Detection thresholds: correction rate for a single entity or tenant exceeding twice its 7-day median; sampled correction accuracy in any category falling below $88\%$ (inside the $90\%$ training gate, allowing sampling noise); one segment supplying over $40\%$ of a training batch; any PII-scanner hit in a batch cleared for training; repeat-error rate for previously corrected failure types rising for two consecutive weeks. Containment within hours: freeze the current dataset version and stop scheduled training, quarantine the suspect cohort and entity from all datasets, revert prompts or model to the last version trained on the prior dataset, and purge affected per-user profiles. Privacy lead confirms whether consent and deletion records cover the quarantined data and whether notification duties arise. Rollback is complete only when a holdout eval containing the poisoned pattern passes and a deletion-propagation test proves a removed user's corrections no longer appear in any dataset version.

### 30-60-90 day operating plan

**Days 1-30 (Product Manager and Data Engineering lead; Privacy/Legal approves):** ship diff capture with model version and context, consent flows, PII scrubbing and per-user caps. Gate: at least $90\%$ of edits captured with full context, consent coverage measured (not assumed), zero PII hits in sampled batches. **Days 31-60 (ML Lead owns; Support Operations supplies reviewers):** corrections refresh the eval set and drive prompt/retrieval fixes; sampled human review estimates accuracy by correction type weekly. Gate: factual accuracy estimate at or above $90\%$ with a confidence interval excluding $85\%$, first holdout read showing error-rate movement, segment-level quality reported. **Days 61-90 (ML Lead and PM jointly; Privacy audits):** launch personalisation for consenting users, visible "your corrections helped" summaries, and the first training run only if consent clears $41.7\%$ and accuracy clears $90\%$. Gate: holdout factual error trending toward $2.1\%$ with no segment regressing more than $0.3$ percentage points; otherwise training stays off and eval-only use continues.

### Sources
- NIST Privacy Framework: https://www.nist.gov/privacy-framework
- Regulation (EU) 2016/679 (GDPR): https://eur-lex.europa.eu/eli/reg/2016/679/oj

## Rubric (/100)
Capture design 20 · quality/bias/poisoning pipeline 30 · eval-first usage 20 · consent/privacy governance 15 · proof and loop-closing 15.

## 60–90 second closing
"Corrections are labelled failure data users give free — if we capture them with context and respect consent. Every edit becomes a diff with input, sources and model version; one-tap reason tags supplement implicit edits. Hypothetically 44,000 signals a day filter to about 12,000 usable after validation, bias weighting and poisoning checks. Use them eval-first, then prompt and retrieval fixes, then training and personalisation, proving improvement on a monthly holdout — factual errors down from 3.2 to 2.1% is the kind of claim we must earn. Show users their corrections mattered, and the flywheel keeps spinning."
