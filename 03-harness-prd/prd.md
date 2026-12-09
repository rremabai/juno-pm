# AI PRD · Juno

## Problem & user

The RocketShip PM on rotation needs to decide which incidents require a product decision. Today the PM pieces together customer impact from a Jira ticket, Slack updates, and Notion notes. In the Module 2 prototype, two customers could finish their reports manually after an export timeout. In ticket T-32, a customer reported that account verification blocked its data team during setup. The prototype uses illustrative priorities and flags T-32 for a decision about raising it from Medium to High.

The HTML demo uses built-in incident records and local source previews. The requirements below describe the **Tool-Using Copilot** for the **Flag Risks** pillar. Juno places its suggested priority and rationale beside clickable links to the original evidence. The PM can open those sources from the incident review, weigh the evidence, and accept the suggestion, choose another priority, or keep the current one. Marking a ticket **Reviewed** records that the PM looked at it. Changing its priority requires a separate decision.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Start with one Jira ticket and follow its links to evidence the PM can access in Slack and Notion. |
| 02 Tools | Read incident evidence, draft a private risk summary with direct source links, and apply one explicitly approved Jira priority change. |
| 03 Loop | Make at most two attempts per incident. Record verified findings or a clarification request for that ticket, then continue to the next incident in the current review. |
| 04 Memory | Keep a private, source-linked incident history per PM and project for later duplicate and workaround checks. |
| 05 Permissions | Read and draft automatically. Require confirmation for a Jira write. Block sends. |
| 06 Verification | Verify that each link opens the specific record supporting its claim and that verified customer impact supports the proposed priority. Withhold unsupported recommendations. |

## 01 Context · Data Requirements

- **Required sources:** Use the Jira ticket for its ID, description, status, and recorded priority. Find approved Slack messages that reference the ticket and Notion pages that list or link to it. To test retrieval with the separate synthetic lab datasets, join `jira_tickets.json` to `slack_messages.json` by `ticket_id` and to `notion_documents.json` by membership in `ticket_ids`. For each piece of evidence, retain the source record ID and its original link when available. For a possible workaround from an earlier incident, cite that ticket separately and check whether anyone verified it for the current customer.
- **Deliberate exclusions:** Exclude unrelated tickets, Slack DMs, and records outside the PM’s access. If an authorized incident record contains personal or sensitive information, flag its presence privately. Keep the sensitive value out of the summary and saved history.
- **How fresh it must be:** Each time Juno starts reviewing a ticket, fetch its current Jira record and check the related Slack and Notion sources for new or edited evidence. Use the latest available evidence for that review and show when the sources were checked. For JSON-based tests, reread the current files for each ticket review. Recheck access before display and verify the current Jira priority again before writing.
- **When a source is unreachable:** If Jira cannot be read, identify the unavailable ticket and pause the priority decision. If Slack or Notion is unavailable, name the missing source and show what the other records establish. If the missing evidence could change the recommendation, put the question under **Clarification needed** and withhold the recommendation.

## 02 Tools · System Capabilities

- **The verb list:** **Read** — fetch a Jira ticket, search approved Slack messages and Notion pages, open a cited record, and look up a prior incident in private history. **Draft** — create or revise a private assessment with the ticket ID, observed impact, risk if unresolved, cited evidence, and suggested priority with its rationale. Place a labeled link beside each claim and show the supporting links with the priority recommendation, before the decision controls. Use the specific Slack message permalink, Jira issue or cited comment link, or Notion page or block link. If the lab data has only a record ID, link to a labeled local preview of that exact record. Include open questions, sensitive-information flags, and possible workarounds when relevant. Save the verified summary and the PM’s corrections in private draft history. Record a **Reviewed** mark there only when the PM selects it. These private draft actions need no separate confirmation. **Write** — set one ticket’s priority to the exact value the PM confirms. For T-32, the HTML demo offers **Approve High** and **Keep Medium**. After approval, **Restore Medium** reverses the local demo choice. Writing a PM-selected value to live Jira is a product requirement. **Send** — no sending function is available.
- **Deliberate omissions:** Omit ticket merging and closure. Two customers can report the same symptom, and each ticket must retain its own impact and review decision.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** Two attempts total per incident review. The first gathers evidence, drafts, and verifies. Use the second only for a specific missing or conflicting fact that could affect the assessment, such as whether a reported workaround actually unblocked this customer.
- **Escalation trigger:** When the evidence supports a decision, show the assessment and continue to the next incident. If the second attempt leaves an important gap, place the ticket ID, verified findings, and a specific question under **Clarification needed**. If no customer impact could be verified, say so. Leave that ticket pending for the PM and continue through the remaining incidents without waiting for an answer or priority approval. The review run ends once every incident in the current review has an assessment or a clarification request.
- **Latency and cost target:** At least 95 out of 100 ticket reviews should return a verified assessment or a **Clarification needed** question within 10 seconds. Measure from the start of that ticket’s review until the result is visible to the PM, including any second attempt. The per-ticket cost ceiling is an open decision. During a pilot, record total model and retrieval charges per ticket, including retries. Compare tickets resolved in one attempt with tickets needing two, then use those results to set the budget with the PM.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Keep the ticket ID, short verified summary, documented workaround, source references, and PM corrections in private draft history scoped to one PM and RocketShip project. Recheck source access before reuse. Label a similar ticket **Possible duplicate** and its workaround **Possible workaround**.
- **How long it keeps it:** Keep the saved fields for six weeks (42 days) from the PM’s last review of that ticket. At expiry, delete that ticket’s saved fields from Juno’s private history. Discard raw source excerpts when each review ends.
- **Write rules:** A PM correction overrides Juno’s inference in later drafts. If the correction conflicts with a source, identify the discrepancy. Jira remains authoritative for the recorded priority until an approved update succeeds.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification:** Reads use the PM’s current access. Drafts, including sensitive-information flags, stay in the PM’s private review. A priority change affects the team’s queue. Show the ticket ID, current priority, and selected new priority together. Apply the change only if the PM has Jira edit permission, confirms that exact change, and the recorded priority still matches the reviewed value. If the value changed in the meantime, show the new value and request fresh confirmation. Selecting **Reviewed** or **Keep current priority** makes no Jira write. Sends are blocked because an incident review can contain customer information and a delivered message cannot reliably be recalled.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Every factual claim must have a working link to an approved source the PM can open. Verify that each link resolves to the cited message, ticket, comment, page, or block and that its content supports the claim for this incident. For the JSON-based acceptance test, selecting a citation for `MSG-002` must open that exact record. Distinguish observed impact from potential risk, and severity from how soon the PM must decide. Recommend a priority only when verified impact explains the choice. Pass requires every factual claim to be supported and zero exposed sensitive values. For example, the lab’s Slack message `MSG-002` supports “one finance team is blocked” for `RS-101`. It cannot support “all customers are blocked.”
- **Failure behavior:** Redact sensitive values and flag their presence. If a citation fails or sources disagree, use the remaining attempt to resolve the specific issue. If it persists, show the supported findings, identify what needs confirmation under **Clarification needed**, and withhold any priority that depends on the disputed claim. If nothing passes, record the question against that ticket and continue to the next incident.

## Out of scope

All capabilities outside the verb list are out of scope. Juno cannot send Slack messages, email, or customer notifications, change other Jira fields, merge or close tickets, or execute a workaround.
