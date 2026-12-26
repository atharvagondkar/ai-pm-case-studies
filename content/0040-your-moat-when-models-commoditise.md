---
title: Your moat when models commoditise
group: AI PM Cases
order: 40
---
# Your moat when models commoditise

## Prompt, objective and constraints

Your AI writing product grew fast on a frontier model. Now three competitors use the same model, open-weight models reach 90% of quality at a tenth of the cost, and your churn is rising. The board asks what your moat is. You own product strategy. Objective: identify defensible advantage that survives model commoditisation and reallocate roadmap accordingly. Constraints: 18 months of runway, no proprietary foundation model, and users multi-home happily. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Where does value actually accrue today — model quality, workflow fit, data, distribution? I assume workflow and distribution, with model quality now table stakes.
- What proprietary data do we hold that improves the product and that users consent to share?
- How embedded are we — integrations, stored assets, team habits — and what does switching cost a user in hours?
- Which customer segment would miss us most if we vanished tomorrow? That segment is the strategy.

## Structure

1. Audit moat candidates honestly against commoditisation. 2. Pick the segment where embedding is deepest. 3. Convert usage into data and workflow assets competitors cannot copy quickly. 4. Treat models as interchangeable inputs bought on price/performance.

## Model solution

Run the audit without sentiment. Model access: no moat, everyone rents the same intelligence. Prompt libraries: copied in a weekend. Brand: weak while users multi-home. What can compound: (1) workflow embedding — templates, approvals, brand-voice assets and integrations inside the tools where work is finished; (2) proprietary feedback data — which drafts users accept, edit or reject, by industry and document type, legally usable and refreshed daily; (3) distribution — partnerships and marketplace placement that put you inside existing procurement; (4) trust/compliance posture for regulated segments.

Quantify switching cost. Hypothetical: a marketing team of 12 has 340 saved templates, brand-voice profiles, and approval flows integrated with their CMS. Recreating that elsewhere costs an estimated 25 hours plus retraining; at $75/hour loaded, roughly $1,900 of friction per team — against a $49/user/month price, that friction is the retention engine, not the model. Roadmap follows: template/versioning depth, CMS and DAM integrations, team permissions and audit trails — unglamorous features competitors' demos skip.

Data flywheel with consent: capture edit distance between generated draft and published version as a quality signal, by segment. Hypothetical: 2m accepted drafts a month; even 5% with usable edit signals is 100,000 labelled examples monthly to fine-tune routing, style adaptation and evaluation sets. The asset is not raw text — it is the mapping from brief to what professionals actually shipped, which a competitor cannot scrape. Be explicit with users: opt-in, anonymised, deletable; a flywheel built on murky consent is a liability.

Model strategy flips to procurement: route by task — open-weight small models for classification and first drafts, frontier models for final polish — and renegotiate quarterly. Hypothetical blended cost falls from $0.11 to $0.04 per document while acceptance rate holds, funding the workflow roadmap. Report moat metrics to the board: share of documents created from saved templates, integrations active per account, edit-distance trend, and net revenue retention by segment — not model benchmark scores.

## Sensitivity — what would change the decision

Sensitivity check: if net revenue retention in the best segment is under 100%, verticalising concentrates a leaking bucket — fix product value before narrowing focus. If edit-signal data cannot legally or ethically be used, the flywheel claim dies and workflow embedding must carry the moat alone, which changes roadmap order toward integrations. Test both assumptions with cohort data and a consent audit before presenting the strategy to the board; a moat narrative built on unusable data or unretained users will not survive diligence.

## Diagram

```text
[Same frontier model for all] --> [Moat audit: what survives?]
                                                |
                    [Deepest-embedded segment chosen]
                                                |
        [Templates + brand voice + approval flows + integrations]
                        |                       |
                        v                       v
              [Switching cost]        [Edit-signal data flywheel,
                                       consented + anonymised]
                        |                       |
                        +-----------+-----------+
                                    v
                    [Models = interchangeable inputs, routed on price]
```

## Two alternates — when each wins

**Verticalise hard into one regulated niche.** Wins on deep workflow and compliance moat with pricing power; loses total addressable market and concentrates risk. Choose if one segment already shows 120%+ net revenue retention. **Become the platform/API layer for others.** Wins if your eval/routing/data assets generalise; loses end-user relationship and faces the same commoditisation one layer down. Choose only with evidence developers already build on you.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× usage, routing and caching decide margin: semantic cache for repeated briefs, batch generation for non-interactive work, and per-segment quality gates before cheaper models touch output. Deployment: multi-model routing across Bedrock, Vertex AI and Azure OpenAI plus self-hosted open-weight models on SageMaker/GKE/AKS, with eval sets versioned in S3/GCS/Blob so a model swap is a measured experiment, not a leap.

## Traps

- Claiming the prompt library or 'our fine-tune' is a moat without evidence it beats the base model.
- Competing on model quality you rent, against rivals renting the identical thing.
- Building a data flywheel on consent users never gave.
- Spreading roadmap across every segment while one segment quietly retains at 125%.

## Follow-ups with model answers

**A competitor copies your workflow features in a quarter. Then what?** Features copy; accumulated assets — templates, voice profiles, approval history, integrations — do not. Keep raising the asset stock per account and measure it.

**Open models reach parity. Good or bad?** Good: your costs collapse and the contest moves to workflow and data, where you chose to compete. Bad only if your pitch was model access.

**How do you prove the flywheel works?** Hold out a cohort from data-driven improvements and show acceptance/edit-distance divergence; if it does not diverge, stop claiming it.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Moat audit | Candidates tested against commoditisation without sentiment |
| Embedding | Switching cost quantified in hours and assets per account |
| Data asset | Consented edit signals with holdout proof of value |
| Model procurement | Routing by task, cost per document tracked like rent |

## 60–90 second closing

When everyone rents the same intelligence, the model stops being the product. Our moat has to be what accumulates: templates, brand-voice assets, approval workflows and integrations that cost a team real hours to recreate, plus consented edit data that teaches the system what professionals actually ship. I would fund that embedding, verticalise toward the segment that retains best, and treat models as interchangeable inputs routed on price and measured quality. The board metric changes too — from benchmark scores to assets per account and net revenue retention. That is advantage a cheaper model cannot erase.
