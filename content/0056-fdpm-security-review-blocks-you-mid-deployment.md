---
title: FDPM: security review blocks you mid-deployment
group: Forward Deployed PM
order: 56
---
# FDPM: security review blocks you mid-deployment

## Prompt, objective and constraints

Mid-deployment at a healthcare customer, security review halts go-live: your agent's tool access is broader than approved, a subprocesser was added since the original review, and audit logs do not meet their retention standard. The sponsor is furious; the security lead is immovable. You own unblocking without cutting corners. Objective: remediate to a defensible architecture, restore trust, and prevent recurrence. Constraints: go-live was tied to a board commitment, patient data is involved, and your roadmap did not budget this work. Figures are hypothetical.

## Clarifying questions — and the assumption I would state

- Which findings are genuine risk versus documentation gaps? I assume tool scope and subprocesser are genuine; log retention is fixable configuration.
- What data has the system touched so far, under what approvals? Scope the exposure before debating fixes.
- Who can accept residual risk at the customer, and what evidence do they need?
- What did our own process miss — why did review findings surprise us mid-deployment?

## Structure

1. Stop, scope exposure, and align on facts with security. 2. Remediate architecture: least-privilege tools, subprocesser transparency, audit retention. 3. Re-plan go-live in phases security can approve. 4. Fix the vendor-side process that allowed the surprise.

## Model solution

First 48 hours: pause go-live voluntarily before being forced, confirm what data the system accessed in pilot (hypothetical: 4,200 de-identified records, no production PHI), and meet security with a findings register — each item, severity, owner, fix, evidence. Voluntary pause plus precise scoping converts an adversarial review into a joint remediation; arguing about the board date does the opposite.

Remediation is architectural. Tool access: scope agent credentials to the minimum datasets and actions, per-role, with deterministic policy checks outside the model; remove standing broad access. Subprocesser: disclose fully, provide their security artefacts, offer data-flow alternatives (regional pinning, no-retention mode) and contract amendment with notification duties for future changes. Audit logs: immutable storage, customer-defined retention (hypothetical seven years), export to their SIEM, and log completeness tests. Each fix ships with evidence security can verify — configuration exports, penetration-test scope update, access-review records — not assurances.

Re-plan go-live in phases: phase one read-only assistance on approved data, phase two assisted actions with human approval, phase three broader automation after a clean review cycle. The sponsor gets a revised board narrative: delayed by weeks, de-risked for years, with phase-one value intact. Hypothetical cost: 5 engineer-weeks remediation plus $40k external assessment; the alternative — losing a healthcare reference and facing a breach-notification conversation — is not comparable.

Fix your own house: security-review checklist at deal qualification, subprocesser change alerts wired to customer notifications, architecture pre-review before contract signature for regulated accounts, and a standing evidence room kept current. The lesson generalises to every regulated deployment; treat the incident as tuition.

## Sensitivity — what would change the decision

Sensitivity check: if exposure scoping finds production patient data was accessed beyond approvals, the conversation becomes regulatory notification, and legal counsel leads while engineering supports. If findings are purely documentary, remediation accelerates but the process fix still matters — the next review will test the same gaps. Calibrate response to verified exposure, not to sponsor pressure or security theatre in either direction.

Keep a single remediation tracker visible to both sides, updated twice weekly, with evidence links beside each finding. Security teams trust vendors whose progress they can inspect without asking; sponsors calm down when the path to go-live is a checklist shrinking in public rather than a promise repeated in meetings.

After go-live, invite the security lead to the first monthly review. Their presence signals the relationship survived remediation and keeps future changes inside the agreed process.

## Diagram

```text
[Security review blocks] --> [Stop + scope exposure + align on facts]
                                        |
                    [Remediate: least-privilege tools, subprocessors,
                     audit retention, private networking, CMEK]
                                        |
                    [Phased go-live security can approve]
              phase 1 read-only --> phase 2 assisted --> phase 3 broader
                                        |
                    [Fix vendor process that allowed the surprise]
```

## Two alternates — when each wins

**Escalate over security to the sponsor/board.** Wins the date possibly; loses security trust permanently and risks a real incident. Choose never where patient data is involved. **Withdraw and re-bid later.** Wins a clean slate; loses the account and the learning. Choose only if remediation is architecturally impossible on their constraints.

## Scaling and deployment — AWS / Google Cloud / Azure

Remediation patterns are cloud-standard: least-privilege IAM roles/service accounts/managed identities per tool, private networking (PrivateLink/VPC-SC/Private Link), customer-managed encryption keys, immutable log storage (S3 Object Lock, Cloud Storage retention, Azure Blob immutable storage) with SIEM export, and regional data pinning. Build these as deployment templates so the next healthcare review starts from evidence.

## Traps

- Treating security as an obstacle to route around rather than a design partner.
- Promising fixes verbally without verifiable evidence artefacts.
- Minimising exposure before logs confirm what data was touched.
- Fixing this customer and leaving the process that caused it untouched.

## Follow-ups with model answers

**Sponsor demands go-live on the original date. Response?** Show the phased plan preserving most value, the exposure scope, and the regulatory downside of proceeding; offer to brief the board jointly with security.

**Security asks for controls beyond industry standard. Negotiate?** Meet genuine risk controls, propose equivalent controls where theirs are prescriptive, and document residual-risk acceptance by their authorised owner.

**Subprocesser cannot meet requirements. Options?** Swap the component, self-host that function in their tenancy, or descope the feature — priced and scheduled transparently rather than hidden.

## Deep dive — sensitivity, failure drills and operating plan

### What remediation really costs when the findings widen

Start from the stated hypothetical: 5 engineer-weeks plus a USD 40,000 external assessment, 4,200 de-identified records touched, no production patient data, seven-year log retention. Price an engineer-week at an assumed fully loaded USD 9,000 and the base case is $5 \times 9{,}000 + 40{,}000 = \text{USD }85{,}000$. Now widen the tool-scope finding: if per-role credentials require redesigning three integrations rather than reconfiguring one, effort rises to 9 engineer-weeks and the assessor expands scope to USD 65,000, giving $9 \times 9{,}000 + 65{,}000 = \text{USD }146{,}000$. That is a 72 percent increase, yet still small beside losing a healthcare reference account — which is precisely why arguing over the increment in front of the security lead would be a strategic error.

The sharper decision is the subprocesser: wait for their evidence, or self-host that function inside the customer tenancy. Suppose self-hosting carries a USD 95,000 premium over waiting, and each week of delayed go-live forfeits USD 20,000 of sponsor-valued benefit. Waiting is cheaper only while the delay $T$ satisfies $20{,}000T < 95{,}000$, i.e.

$$
T^{*} = \frac{95{,}000}{20{,}000} = 4.75 \text{ weeks}
$$

If the subprocesser credibly commits evidence inside four weeks, wait and phase the launch. If their timeline slips past five weeks, or is vague twice, self-hosting flips from expensive to rational. Halve the weekly delay value to USD 10,000 and the threshold stretches to 9.5 weeks; double it to USD 40,000 and self-hosting wins after barely 2.4 weeks. Retention, by contrast, is a rounding error worth proving: at an assumed 5 gigabytes of audit log daily, seven years is $5 \times 365 \times 7 = 12{,}775$ gigabytes, roughly 12.8 terabytes before compression. Even at premium immutable-storage prices this is thousands, not a negotiation. The exposure number is the one sensitivity that changes the genre of the conversation: 4,200 de-identified records is a remediation; if log review showed even 1 percent, 42 records, were identifiable production data accessed outside approval, legal and privacy lead, notification analysis starts, and the board date becomes irrelevant.

### Drill: a clinical note tries to drive the agent

Pre-mortem the phase-two assisted-actions launch. A pasted discharge summary contains instructional text urging the agent to export a patient list through a tool it legitimately holds for single-record lookup. Detection thresholds: any tool call requesting bulk export, more than 20 record reads by one session in five minutes against a baseline of three, egress to a non-allowlisted destination, or audit-log completeness below 100 percent on the daily reconciliation job. The first three should be blocked by deterministic policy outside the model, not merely alerted. Containment: revoke the session credential, pin the agent to read-only phase-one mode, preserve the full prompt, tool-call and log trail under legal hold, and notify the customer security lead within the contractual window with the scoped record count. Rollback: disable the assisted-action toolset by feature flag, revert to the last reviewed policy bundle, and require a joint review of the blocked-attempt logs plus a targeted red-team pass on indirect instruction in clinical text before phase two resumes. The drill is rehearsed with synthetic notes before real users arrive, because discovering the export path during an incident means the least-privilege work was theatre.

### Ninety days from halt to defensible go-live

Days 1–30, owners FDPM and customer security lead jointly, privacy counsel advising: voluntary pause confirmed in writing, exposure scoped from logs, findings register with severity, owner and evidence link per item, least-privilege redesign and subprocesser disclosure delivered. Gate: security accepts the remediation design, not just the intentions. Days 31–60, owner platform engineering lead: ship scoped credentials, immutable logging with SIEM export, regional pinning, and phase-one read-only assistance on approved data; external assessment fieldwork runs in parallel. Gate: log-completeness tests pass for 14 consecutive days and assessment findings are severity-triaged with no open criticals. Days 61–90, owner sponsor with FDPM: phase-two assisted actions under human approval for a named user cohort, weekly evidence review with security, board narrative updated jointly. Gate: zero policy-block bypasses, audit export verified by the customer's own SIEM queries, and a signed residual-risk acceptance before any phase-three automation is scheduled. In parallel, the vendor-side pre-review checklist and subprocesser change alerts go live for every regulated deal, owned by delivery leadership, so this tuition is paid once.

### Sources

- HHS HIPAA guidance: https://www.hhs.gov/hipaa/index.html
- MITRE ATLAS: https://atlas.mitre.org/

## Scoring rubric

| Criterion | Strong evidence |
| --- | --- |
| Containment | Voluntary pause, exposure scoped from logs, findings register |
| Remediation | Least-privilege tools, subprocesser transparency, immutable audit |
| Phased go-live | Read-only, assisted, then automation with review gates |
| Process fix | Pre-review, change alerts and evidence room for future deals |

## 60–90 second closing

Security is not blocking the deployment; it is describing the deployment we should have built. I would pause voluntarily, scope exposure from logs, and remediate architecturally — least-privilege tool access, full subprocesser disclosure, immutable audit logs with their retention — each fix delivered with evidence they can verify. Go-live re-plans in phases, preserving value while trust rebuilds. Then we fix our own process so regulated reviews stop surprising us. Weeks of delay beat a breach conversation, and the hardened template becomes an asset in every healthcare deal that follows.
