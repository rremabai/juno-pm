# AI PRD · Juno

## Problem & user

The RocketShip PM reviewing unresolved incidents must piece together Jira tickets, Slack updates, and Notion notes to decide which incidents need attention. Juno’s Flag Risks pillar is a tool-using copilot. It explains the customer impact, cites the evidence, and recommends a priority. The PM can accept the recommendation, choose a different priority, or keep the current one.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Use current, incident-related records that the requesting PM can access. Link each claim to its source. |
| 02 Tools | Read evidence, draft a private assessment, and apply or restore a specifically approved priority change. |
| 03 Loop | Make up to two complete passes per ticket, each in Jira → Slack → Notion order. |
| 04 Memory | Keep a source-linked incident summary and any documented workaround for 35 days, private to the PM and project. |
| 05 Permissions | Read and draft automatically. Require confirmation for permitted Jira writes. Block other edits and outbound messages. |
| 06 Verification | Check each claim and its citation before the PM sees the assessment. Recommend a priority only when the evidence supports it. |

## 01 Context · Data Requirements

- **Required sources:** Read the Jira ticket and comments, related Slack messages and threads, and relevant Notion pages, including documented workarounds. Link to the specific record supporting each claim. For fictional lab data, use its record ID and local preview.
- **Deliberate exclusions:** Exclude records outside the PM’s access and unrelated incidents. If another incident shares a symptom, cite the specific similarity and label the connection as possible. Keep each incident’s impact separate.
- **How fresh it must be:** At the start of each ticket review, fetch the latest available records. A comment already visible to the PM when the review starts must be eligible for that review. Refresh all three sources on a second pass.
- **When a source is unreachable:** Identify the unavailable source and continue the pass. Distinguish a failed lookup from a successful search with no matches. Report which conclusions the missing source prevents Juno from verifying.

## 02 Tools · System Capabilities

- **The verb list:** **Read** — fetch a Jira ticket and comments, search Slack and Notion, open a cited record, and look up private incident history. **Draft** — prepare or revise the PM’s assessment and save its verified summary. **Write** — set the priority on one confirmed ticket and add the approved decision comment, or restore its previous priority when the PM selects Restore. **Send** — blocked.
- **Deliberate omissions:** Juno has no general ticket editor or channel-posting tool. A possible duplicate is a finding for PM review. Juno cannot merge or close tickets.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** Juno makes up to two complete passes per ticket, each in Jira → Slack → Notion order. If the first pass provides enough consistent evidence, Juno verifies its assessment, shows it to the PM, and moves to the next ticket. Juno repeats the full sequence once only if evidence is missing or conflicting. **Engineering proposal:** Use one AI assessment turn per pass.
- **Escalation trigger:** After the second pass, show supported findings and list remaining gaps, conflicts, or unavailable sources under **Clarification needed**. Explain which question the PM needs to resolve. Continue to the next ticket.
- **Latency and cost target:** At least 95 of 100 ticket reviews should show a verified assessment or clarification request within 10 seconds of starting, including any second pass. The dollar ceiling per ticket is open. Measure model and retrieval costs for one-pass and two-pass reviews in the pilot so the PM can set it.

## 04 Memory · Data Requirements

- **What persists, at what scope:** For the same PM and RocketShip project, retain the ticket ID, short verified summary, documented workaround, source links, and PM corrections. Recheck access before reuse. Present a similar case as a possible duplicate and its workaround as a possibility for the PM to verify.
- **How long it keeps it:** Retain the saved details for 35 days from the date the summary is saved. After expiry, assess an open ticket from current Jira, Slack, and Notion evidence.
- **Write rules:** Juno saves the verified summary. A PM correction takes precedence over Juno’s inference in later drafts. If the correction conflicts with a source, show both. Jira supplies the recorded priority.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | Auto within the requesting PM’s source access. |
| draft | Auto for the private assessment, priority suggestion, sensitive-information flag, and saved summary. |
| write | Confirm the specific priority change and its Jira comment. Selecting Restore confirms the reversal. Block all other ticket edits. |
| send | Block Slack posts, emails, and notifications to customers, stakeholders, or team channels. |

**Justification:** A draft is private to the PM. A Jira priority change affects a shared work queue. Before confirmation, show the ticket ID, current and proposed priorities, rationale, and comment text. Keep the current priority if the PM declines. In the prototype, label changes and restorations as simulated. In production, verify the PM’s authorization and check Jira before reporting success. If the field update succeeds but the comment fails, report each outcome separately. An outbound message can reach others immediately, so the PM handles communication.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Every factual claim must cite an accessible Jira, Slack, or Notion record that concerns the incident and supports the exact claim. A message saying Support sent a workaround supports reporting that it was sent. Reporting success requires evidence of the outcome. Apply the same check to the customer impact and priority rationale.
- **Failure behavior:** Correct or remove unsupported claims, cite both accounts of a conflict, and flag sensitive information without reproducing it. Report any supported priority alongside decision-relevant gaps. If the evidence cannot justify a priority, mark the assessment **Undetermined**, leave the recommendation unassigned, and explain what is needed under **Clarification needed**.

## Out of scope

Other Jira field changes, general-purpose comments, merging or closing tickets, applying a workaround, and contacting other people are outside Flag Risks. The approved priority workflow is the only route to a Jira write.
