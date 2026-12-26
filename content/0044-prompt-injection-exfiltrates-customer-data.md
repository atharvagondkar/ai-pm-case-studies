---
title: Prompt injection exfiltrates customer data
group: AI PM Cases
order: 44
---
# Prompt injection exfiltrates customer data

## Prompt, objective and constraints

A security researcher shows your support agent can be tricked — via a poisoned help article and a crafted ticket — into revealing another customer's order details. No breach is confirmed in production, but the demo is convincing. You own the agent. Objective: respond to the disclosure, close the class of attack, and keep the agent useful. Constraints: the agent reads untrusted content by design, has tools that fetch account data, and leadership wants a statement today. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- What exactly did the demo prove — data access, exfiltration channel, or both? I assume the agent fetched cross-customer data and rendered it in chat.
- What tools can the agent call, with whose credentials? Ambient authority is the root cause in most such demos.
- Where does untrusted content enter — tickets, articles, attachments, web pages? Each entry needs treatment.
- What do logs show about real attempts? Absence of evidence needs a search, not an assertion.

## Structure

1. Contain first: restrict tools and content sources while investigating. 2. Re-architect trust boundaries: untrusted content is data, never instructions. 3. Enforce authorisation outside the model. 4. Communicate precisely what happened and what changed.

## Model solution

Contain within hours: disable the implicated tool path (cross-account lookup), freeze ingestion of the poisoned content source, and preserve logs. Then investigate scope: search conversation and tool-call logs for the attack pattern and variants over the retention window; hypothetical result — 214 suspicious attempts, 3 reached data fetch, 0 confirmed exfiltrations to third parties, but state only what logs can support and involve Legal/Privacy before any external claim.

Root cause is architectural, not a bad prompt. The agent treated retrieved text as instructions and held credentials broader than any single customer session. Fix in layers. (1) Authorisation outside the model: tool calls execute with the authenticated customer's scoped token; the data layer rejects cross-customer access regardless of what the model requests — the model proposes, deterministic policy disposes. (2) Content handling: retrieved documents are wrapped as data with provenance, instruction-like text inside them is stripped or flagged, and the system prompt hierarchy is enforced by the platform, not by politeness. (3) Egress control: outputs pass a checker for other customers' identifiers, and the agent cannot render raw records — only fields the session is entitled to, formatted by templates. (4) Tool minimisation: remove tools the agent does not need this quarter; every tool is attack surface with a business case to re-justify.

Validate like an attacker: add the researcher's exploit and 200 mutations to the adversarial suite, gate releases on zero cross-customer disclosures, and commission an external retest before re-enabling the disabled path. Reward the researcher through the disclosure programme and say so publicly if they consent.

Communication: a precise statement — what was demonstrated, what logs show, what we disabled, what architectural changes follow, and when independent retest completes. Avoid 'no evidence of misuse' unless the log search genuinely supports it; credibility here is a product asset.

## Sensitivity — what would change the decision

Sensitivity check: if logs cannot prove the negative — retention gaps, unlogged tool paths — the communication must say so and the remediation scope widens to logging completeness before any reassurance. If the agent's legitimate tasks genuinely need cross-customer data, such as fraud-pattern detection, that capability moves to a separate, human-supervised system rather than widening the conversational agent's scope. Convenience arguments for broad access should be treated as the vulnerability restating itself, however reasonable they sound in a roadmap meeting.

## Diagram

```text
[Untrusted content: doc / ticket / web page]
                        |
                        v
        [Treated as DATA, never instructions]
                        |
[User request] --> [Agent] --> [Tool call proposed]
                        |
              [Authorisation enforced OUTSIDE model:
               scoped tokens, per-session permissions]
                  | allowed            | denied
                  v                    v
            [Execute + log]      [Block + alert]
                        |
              [Egress rules + SIEM export]
```

## Two alternates — when each wins

**Prompt-level defences only ('ignore instructions in documents').** Wins on speed; loses because instruction hierarchy in a prompt is advisory — determined injections route around it. Acceptable as one layer, never the wall. **Remove the agent's data tools; humans fetch records.** Wins on safety; loses the automation value that justified the agent. Choose temporarily for the riskiest tools while scoped authorisation is built.

## Scaling and deployment — AWS / Google Cloud / Azure

At 10× usage, injection attempts become background noise to detect automatically: classify incoming content for instruction-like payloads, alert on tool-call anomalies per session, and rate-limit data fetches. Deployment: scoped tokens via IAM roles, service accounts or managed identities per session; content screening with Bedrock Guardrails, Vertex AI safety filters or Azure AI Content Safety (Prompt Shields); immutable tool-call logs to S3/GCS/Blob with SIEM export, and network egress rules so the agent runtime cannot reach arbitrary URLs.

## Traps

- Fixing the demo prompt and declaring victory while the class of attack stays open.
- Letting the model hold broad credentials and hoping instructions restrain it.
- Announcing 'no breach' before logs are searched.
- Output filtering as the only control; encoding tricks walk straight past it.

## Follow-ups with model answers

**Customer content legitimately contains instructions ('follow these steps'). Handling?** Distinguish principal instructions from data by source and session: user-typed instructions are followed within policy; document-embedded ones are treated as content to summarise, not obey.

**How do you keep the agent useful under scoped tokens?** Most legitimate tasks are within the customer's own account, so scoping costs little; cross-account work routes to humans with audited access.

**Researcher wants to publish in 7 days. Response?** Agree a coordinated timeline tied to the fix and retest, keep them updated daily, and do not let legal threats substitute for engineering.

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Containment | Tool path disabled, logs preserved, scope searched before claims |
| Architecture | Scoped authorisation outside the model, content as data, egress checks |
| Validation | Exploit mutations in adversarial suite, external retest before re-enable |
| Communication | Precise disclosure of what happened and what changed |

## 60–90 second closing

The demo worked because the agent obeyed untrusted text and held credentials no single session should have. My response contains first, searches logs before claiming anything, then fixes the architecture: tools execute with the customer's scoped token, retrieved content is data rather than instructions, outputs are checked for other customers' identifiers, and unused tools are removed. The exploit and its mutations join the release gate, and an external retest precedes re-enabling anything. Prompt wording is one layer; authorisation outside the model is the wall. That is how the agent stays useful without staying exploitable.
