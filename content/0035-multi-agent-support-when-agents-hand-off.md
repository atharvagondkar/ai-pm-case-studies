---
title: Multi-agent support: when agents hand off
group: AI PM Cases
order: 35
---
# Multi-agent support: when agents hand off

## Prompt, objective and constraints

A support organisation runs specialist agents — billing, technical, orders — behind one chat window. Resolution looks fine in aggregate, but customers repeat themselves at every handoff, agents loop tickets between queues, and 12% of conversations need three or more transfers. You own the orchestration layer. Objective: cut transfers and repetition without losing specialisation. Constraints: regulated billing actions need verified identity, agents have different tool permissions, and human escalation must stay one tap away. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What share of contacts genuinely need two specialisms versus being misrouted once? I assume misrouting dominates, which points at the router, not the specialists.
- What context may pass between agents — full transcript, summary, verified identity state? Privacy and token cost both bite.
- Who owns the conversation when agents disagree? Without a named owner, loops are inevitable.
- What is a resolved contact worth, and what does a transfer cost in handle time and CSAT?

## Structure

1. Diagnose transfer reasons before redesigning. 2. Give every conversation one owner and a structured context packet. 3. Let specialists consult without transferring ownership. 4. Measure transfers, repetition and resolution jointly.

## Model solution

Instrument first. Hypothetical audit of 10,000 transferred conversations: 46% initial misroute, 27% genuine multi-issue, 15% permission boundary (agent could diagnose but not act), 12% loop or abandonment by an agent that hit its limits. Each cause has a different cure, so a single 'better router' programme would fix under half.

Design: a thin orchestrator owns the conversation end-to-end. It classifies intent with a confidence score; below threshold it asks one disambiguating question instead of guessing. Specialists are invoked as tools — the billing specialist returns a proposed action and explanation, the orchestrator presents it — so the customer experiences one voice and never re-authenticates. When a true transfer is unavoidable (regulated action, human request), it carries a context packet: verified identity state, issue summary, actions already taken, promises made, and sentiment flag. The receiving agent's first message must reference that packet, which is testable in QA.

Loops die by rule: maximum two specialist invocations per issue, then human escalation with the packet; an agent may not return a conversation to a previous owner without new information; every handoff logs a reason code from a fixed taxonomy so the audit above becomes a weekly dashboard.

Economics, hypothetical: 900,000 conversations a month, 12% with 3+ transfers today, each extra transfer adding 4 minutes of customer effort and dropping CSAT by 9 points in survey data. Cutting multi-transfer conversations to 5% saves 63,000 × 8 minutes ≈ 8,400 customer-hours monthly and, if 20% of those would otherwise have escalated to a $7 human contact, roughly $88k a month in avoided escalation — against orchestrator inference of about $0.03 per conversation, $27k monthly. Resolution rate must hold or improve; a transfer cut achieved by trapping customers with the wrong agent is failure wearing a metric's clothes.

## Sensitivity — what would change the decision

Sensitivity check: if genuine multi-issue contacts were 60% of transfers rather than 27%, specialist-as-tool orchestration matters even more, because ownership continuity is the only way multi-issue work feels coherent. If misrouting were under 10%, router investment should shrink and permission-boundary fixes take priority. The deciding evidence is the reason-coded transfer audit, refreshed monthly, because product launches shift intent mix quickly. I would set a tripwire: any week where loop-coded transfers exceed 3% of conversations triggers orchestrator review before new specialist features ship.

## Diagram

```text
[Customer] --> [Orchestrator: one conversation owner]
                        |
              [Structured context packet travels with case]
                        |
        +---------------+---------------+---------------+
        v               v               v               v
   [Billing        [Technical      [Retention      [Human]
    specialist]     specialist]     specialist]     |
        |  consult without transferring ownership   |
        +---------------+---------------+-----------+
                        v
        [Transfers + repetition + resolution measured jointly]
```

## Two alternates — when each wins

**One generalist agent with all tools.** Wins on simplicity and zero handoffs; loses on permission scoping, prompt bloat and specialist accuracy for regulated actions. Viable for small catalogues of intents. **Human-first triage, agents assist.** Wins on trust for high-value segments; loses on cost and scale. Choose it where contact value is high and volume low — enterprise accounts, not consumer chat.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× volume, orchestrator latency and context-packet size dominate; summarise incrementally, cache identity verification, and shard specialist capacity by queue. Deployment: Step Functions/Lambda or Bedrock Agents on AWS, Vertex AI Agent Builder with Cloud Run services on Google Cloud, Azure AI Foundry agents with Container Apps on Azure; enforce tool permissions per specialist via IAM roles, service accounts or managed identities, and log every handoff reason to CloudWatch/Cloud Logging/Azure Monitor for the weekly transfer audit.

## Traps

- Optimising transfer rate alone, incentivising agents to hoard conversations they cannot resolve.
- Passing raw transcripts between agents — costly, leaky, and the customer still repeats themselves.
- No loop breaker, so two polite agents can bounce a customer until abandonment.
- Specialists with overlapping tool permissions, making accountability for actions untraceable.

## Follow-ups with model answers

**Router confidence is low on a new product launch's issues. Then what?** Fall back to a clarifying question and a generalist path, feed those transcripts into intent taxonomy updates daily during launch, and accept higher human escalation until classification recovers.

**A specialist proposes a refund the orchestrator should not offer. Who decides?** Policy layer, not either agent: deterministic rules on amount, tenure and fraud signals approve, cap or block the action before it reaches the customer.

**How do you test handoffs before launch?** Simulated multi-issue conversations with scripted customers, scored on repetition, loop count and packet completeness, plus shadow mode on live traffic comparing proposed vs actual routing.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: resolution, not transfers, carries the economics

Cutting multi-transfer conversations from 12% to 5% of 900,000 monthly conversations avoids $900{,}000 \times 7\% = 63{,}000$ bad journeys. At 8 saved minutes each that is $63{,}000 \times 8/60 = 8{,}400$ customer-hours, and avoided human escalation is $63{,}000 \times 20\% \times \text{USD }7 = \text{USD }88{,}200$ against USD 27,000 of orchestrator inference. Net cash benefit is

$$
63{,}000 \times p \times \text{USD }7 - 900{,}000 \times \text{USD }0.03
$$

where $p$ is the share that would otherwise escalate. Break-even is $p^{*} = 27{,}000/(63{,}000 \times 7) \approx 6.1\%$: if fewer than about one in sixteen multi-transfer customers would have reached a human, the orchestrator loses cash and must be justified on customer effort and CSAT alone. Partial success still works — reaching 9% instead of 5% avoids 27,000 journeys, saves 3,600 customer-hours and $27{,}000 \times 20\% \times \text{USD }7 = \text{USD }37{,}800$, a USD 10,800 net gain. Cost inflation is survivable until it is not: tripling orchestrator cost to USD 0.09 per conversation makes inference USD 81,000 and leaves only USD 7,200 of headroom; break-even unit cost is $88{,}200/900{,}000 \approx \text{USD }0.098$ per conversation. The sharpest sensitivity is resolution. Net benefit at target is USD 61,200, which equals $61{,}200/7 \approx 8{,}743$ human contacts — so if trapping customers with the orchestrator drops resolution enough to create 8,743 extra human contacts, about 0.97 percentage points of all conversations, the entire cash case evaporates. Transfer rate is the visible metric; resolution is the one that can flip the decision.

### Failure drill: the orchestrator loops a billing dispute and leaks context

Pre-mortem: a product launch changes billing vocabulary, router confidence collapses on dispute intents, and the orchestrator alternates between billing and technical specialists while the context packet carries a verified-identity flag into a conversation that was re-authenticated as a different account. Detection thresholds are set before launch: loop-coded transfers above 3% of conversations in any week, three-or-more-transfer rate climbing back above 7%, context-packet completeness below 98% in QA sampling, repetition complaints in post-chat surveys up 2 points, and any policy-layer violation on refund amounts treated as a severity-one signal regardless of volume. Containment: cap specialist invocations at one per issue and force human escalation with the packet, disable the billing specialist's action tools while keeping its diagnostic replies, and freeze router taxonomy changes. Risk and Compliance audit every action taken under a mismatched identity flag and reverse unauthorised refunds proactively; CX Operations contacts affected customers with a named human owner rather than another bot apology. Rollback restores the previous router and packet schema, then replays the launch-week dispute transcripts in simulation to prove loop rate and packet integrity recover before the new taxonomy is re-attempted.

### 30-60-90 day operating plan

- **Days 0–30 — reason-code everything.** Owner: Support Product Manager, with Data Analytics. Instrument handoff reason codes, rerun the transfer audit on live data, baseline resolution and CSAT by transfer count. Gate: at least 95% of transfers carry a valid reason code; misroute share confirmed or the plan reprioritises.
- **Days 31–60 — orchestrator pilot.** Owner: Orchestration Engineering Lead, with Billing and Technical domain leads. Pilot single-owner conversations with specialists as tools and structured context packets on one queue. Gate: packet completeness at or above 98%, loop-coded transfers under 3%, resolution no worse than baseline.
- **Days 61–90 — scale and prove value.** Owner: CX Operations Lead, with Risk and Compliance. Extend to all queues, enforce the two-invocation cap and one-tap human escalation, publish the weekly transfer audit. Gate to declare success: multi-transfer rate at or below 5% with resolution held, and avoided-escalation value tracking above the 6.1% break-even propensity.

### Sources

- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Google SRE error-budget policy](https://sre.google/workbook/error-budget-policy/)

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Diagnosis | Transfer causes split into misroute, multi-issue, permission and loop |
| Orchestration | Single owner, specialists as tools, structured context packet |
| Guardrails | Loop caps, reason-coded handoffs, one-tap human escalation |
| Economics | Customer effort and avoided escalation vs orchestration cost |

## 60–90 second closing

The problem is not that specialists exist; it is that nobody owns the conversation. My design puts a thin orchestrator in charge, invokes specialists behind it, and makes any real transfer carry a context packet the next agent must visibly use. Loop caps and reason-coded handoffs turn today's anecdotes into a weekly dashboard. On hypothetical numbers, cutting multi-transfer conversations from 12% to 5% returns thousands of customer-hours a month and pays for the orchestration several times over — provided resolution holds, which is the guardrail I would watch first.
