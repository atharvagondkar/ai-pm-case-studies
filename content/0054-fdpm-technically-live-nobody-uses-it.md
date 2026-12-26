---
title: FDPM: technically live, nobody uses it
group: Forward Deployed PM
order: 54
---
# FDPM: technically live, nobody uses it

## Prompt, objective and constraints

Your deployment at a retailer went live on schedule: integrations pass, uptime is green, the sponsor declared success. Six weeks later, weekly active users are 11% of the target population and falling. You own adoption. Objective: diagnose why people do not use a working system and turn it around before renewal. Constraints: users are store managers with no spare time, training was a single webinar, and the old spreadsheet process still exists. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Is non-use about awareness, access, workflow fit, trust, or incentives? I assume workflow fit and incentives dominate; measure before assuming.
- Who are the 11% who do use it, and what is different about their stores or managers?
- What does the old process cost users, and who benefits from it staying?
- What did 'live' metrics measure — deployment or behaviour?

## Structure

1. Instrument the funnel from eligible to habitual use. 2. Shadow non-users; watch where the tool loses to the spreadsheet. 3. Fix workflow fit and incentives before adding features. 4. Re-launch with champions, defaults and the old path sunset.

## Model solution

Funnel first, hypothetical: 2,400 eligible managers; 78% have accounts, 46% logged in once, 19% completed a first task, 11% weekly active, 4% habitual (3+ sessions/week). The cliff is between login and first completed task — an onboarding/workflow problem, not awareness. Segment the 11%: they cluster in regions where a district manager uses the tool in weekly meetings. Social proof and meeting integration, not features, predict adoption.

Shadow twelve non-users. Typical findings in such deployments: the tool needs data the spreadsheet already has (double entry), it lives outside the morning routine (extra login, extra tab), its output format does not match what district managers ask for, and using it well earns no recognition while the spreadsheet is what gets reviewed. Each finding has a cheap fix: pre-fill from existing data feeds, embed the summary into the morning email/meeting pack managers already read, match the reviewed format exactly, and get district managers to review tool output in meetings — changing what is inspected changes behaviour faster than training.

Intervention plan over four weeks: fix double-entry (integration), ship meeting-pack export, recruit eight champion managers with early features and a direct feedback channel, run 30-minute in-store clinics instead of webinars, and publish adoption by region (social pressure, kindly applied). Sunset the spreadsheet template on a announced date once parity is proven, with an exception path for genuine gaps. Measure weekly active and habitual use, task completion time, and output quality; report to the sponsor as behaviour change, not uptime.

If adoption still stalls after workflow and incentive fixes, question the use case itself: perhaps the pain was the sponsor's, not the managers'. That finding, delivered honestly with evidence, is also forward-deployed value — and cheaper than a renewal fight.

## Sensitivity — what would change the decision

Sensitivity check: if the funnel cliff sits at account creation rather than first task, access and identity are the problem and workflow fixes will not move it. If habitual users show no better outcomes than non-users, adoption is the wrong target and the use case needs re-examination. Diagnose with funnel and outcome data together; pushing usage of a tool that does not improve results manufactures the next credibility problem.

Report adoption to the sponsor weekly in behaviour terms — habitual users, tasks completed, time saved — and retire deployment metrics from the headline. What leadership reviews weekly is what the organisation treats as success.

## Diagram

```text
[Eligible users] --> [Aware] --> [Tried] --> [Weekly active]
                                                    |
                                              [Habitual use]
                              |
              [Shadow non-users: where does spreadsheet win?]
                              |
              [Fix workflow fit + incentives before features]
                              |
              [Re-launch: champions, defaults, old path sunset]
                              |
                    [Adoption funnel vs renewal date]
```

## Two alternates — when each wins

**Mandate usage with compliance reporting.** Wins on numbers quickly; loses on data quality and goodwill — mandated tools get gamed entries. Choose only where use is genuinely non-optional, like safety checks. **Rebuild as a feature inside the tool managers already open.** Wins on workflow fit; loses standalone identity and some capability. Choose if embedding is technically feasible and the host tool is truly daily.

## Scaling and deployment — AWS / Google Cloud / Azure

Adoption telemetry must be privacy-respecting and customer-visible: funnel events into their warehouse (BigQuery/Snowflake/Azure Synapse Analytics) or yours by contract, dashboards in their BI tool. Technically, embed via the customer's existing identity (SSO) and surfaces — email, Teams/Slack, intranet — using Bedrock/Vertex/Azure OpenAI behind the scenes; every extra login is an adoption tax.

## Traps

- Reporting uptime and licences deployed as success while usage flatlines.
- More training webinars for what is actually a workflow-fit problem.
- Leaving the old spreadsheet fully alive and expecting migration by enthusiasm.
- Blaming users ('change resistance') without shadowing their morning.

## Follow-ups with model answers

**Sponsor wants a mandate memo. Advice?** Pair any mandate with the workflow fixes and meeting integration first; mandating a tool that double-enters data manufactures resentment and junk data.

**Champions ask for features only they need. Balance?** Champions get responsiveness on shared frictions; bespoke champion features go through the same classification as any request.

**Adoption rises but output quality drops. Trade-off?** Quality guardrails in the dashboard; if speed is bought with errors, slow the sunset of the old process and fix the quality cause.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Funnel diagnosis | Eligible-to-habitual funnel locating the real cliff |
| Field evidence | Non-users shadowed; spreadsheet's advantages named |
| Fixes | Workflow fit, meeting integration, champions, sunset plan |
| Honesty | Use-case validity questioned if behaviour does not move |

## 60–90 second closing

The system works; the workflow does not. The funnel shows the cliff between first login and first completed task, and shadowing explains it: double entry, an extra login outside the morning routine, output that does not match what gets reviewed. I would pre-fill the data, embed output into the meeting pack, recruit champions, clinic in stores, and sunset the spreadsheet once parity is proven. Adoption is a behaviour problem with technical components — measure habitual use, change what managers inspect, and be honest if the use case itself was the sponsor's pain rather than the users'.
