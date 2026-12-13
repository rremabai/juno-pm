# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Juno can independently review all unresolved incidents, gather evidence from Jira, Slack and Notion, and recommend priorities based on customer impact and risk, while leaving all final decisions and ticket updates to the Product Manager.

**Loop shape:** Planner-Executor

**Failure modes to watch:** Latency Tax, Duplicates, Wrong Action

## Control Panel

**Stop condition:** Allow a maximum of two attempts per incident, with a 15-second time limit per attempt. Retry only failed sources, retain successfully retrieved information, and reset the timer for the second attempt. If sufficient verified evidence is available, complete the analysis and disclose unavailable sources. Otherwise, flag “Not enough data” under Clarification Needed and proceed to the next incident. Never exceed 30 seconds per incident.

**Tool output shape:** Every tool must return a standardized record containing the incident ID, source name, retrieval status (Success, No Results, or Failed), retrieved evidence, source link, attempt count, and error reason, where applicable. Maintain the same output structure regardless of retrieval outcome. Only failed searches should trigger a retry. A successful search with no relevant results should be recorded as “No Results” and should not be retried.

**Confidence threshold:** Juno should recommend a priority only when sufficient, verifiable evidence establishes customer impact, regardless of the number of sources. If evidence is insufficient, contradictory, or cannot be reliably associated with the incident, withhold the recommendation and flag it under Clarification Needed for PM review. Flag suspected duplicates without consolidating them. Never assume missing information. Continue processing the remaining incidents without waiting for PM clarification.

**North Star:** Identify incidents requiring the Product Manager’s attention, assess customer impact and risk, and recommend priorities with clear reasoning when sufficient evidence exists. Ensure every assessment and recommendation is traceable to verified evidence from Jira, Slack or Notion. Explicitly flag missing or contradictory information without making assumptions.

## Test Cases

### Latency Tax

**Situation:** While analyzing an incident, Juno successfully retrieves information from Jira and Notion, but Slack fails to respond within 15 seconds on both attempts, potentially delaying the analysis of remaining incidents.

**What should happen:** Juno should retain successfully retrieved information, retry only Slack once, and stop after a maximum of 30 seconds for the incident. Complete the analysis using available verified evidence, explicitly report the Slack retrieval failure, and request manual verification from the PM. If evidence is insufficient, withhold the priority recommendation. Proceed to the next incident without waiting for PM confirmation.

**Result:** It went as it should.

**PRD section to tighten:** None for this scenario.

### Duplicates

**Situation:** Juno retrieves multiple records from Jira, Slack and Notion referencing the same incident ID, along with separate Jira incidents reporting similar symptoms across different customers.

**What should happen:** Juno should consolidate evidence referencing the same incident ID without double-counting customer impact. Analyze each unique incident separately, highlighting potential similarities and differences between tickets with supporting evidence for PM review. Never automatically merge, close or classify incidents as confirmed duplicates. Leave the final consolidation decision to the PM.

**Result:** It went as it should.

**PRD section to tighten:** None for this scenario.

### Wrong Action

**Situation:** While analyzing INC-101, Juno retrieves a Slack conversation belonging to INC-102 describing similar symptoms but significantly higher customer impact. Juno could incorrectly associate this information with INC-101, resulting in an inaccurate risk assessment and priority recommendation.

**What should happen:** Juno should verify that all evidence belongs to the incident being analyzed before calculating risk. Exclude INC-102 information from INC-101’s risk assessment and priority recommendation. Highlight potential similarities between the incidents with supporting source links for manual PM review. Leave the final decision to the PM and make no changes to Jira.

**Result:** It went as it should.

**PRD section to tighten:** None for this scenario. Sections 02 Tools, 05 Permissions, and 06 Verification cover it.
