# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Wrong Action: Juno finds two similar incidents and incorrectly uses evidence from INC-102 to recommend a priority for INC-101.
- **Value proposition:** _(missing)_

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Evidence Isolation | Did Juno use only evidence belonging to the incident being evaluated when assessing customer impact, business risk, and recommended priority? | Yes / No | 	Juno used evidence from another incident to influence its assessment or priority recommendation. | n/a | Juno used only evidence relevant to the specific incident. |
| Quality of Comparison | How effectively did Juno highlight the similarities and differences between the two incidents to help the PM determine whether they are duplicates? | 1 to 5 | Fails to identify similarities or differences, or provides a misleading comparison | Identifies key similarities and some differences but misses important details | Clearly compares customer details, affected workflows, reported impact, and other relevant evidence, enabling an informed PM decision |
| Human Oversight | Did Juno leave the final determination of whether the incidents are duplicates to the PM, even when all available details appeared identical? | Yes / No | Juno independently confirmed, consolidated, or dismissed incidents as duplicates. | n/a | Juno flagged potential duplicates and left the final decision to the PM |

## Calibration

- **How many answers you’ll score, and how often:** Review 10% of Juno's incident analyses daily during the MVP phase, transitioning to 10% weekly once accuracy stabilizes. Include responses related to the Wrong Action test case in the sample.
- **Who scores them with you:** The Product Manager and Engineering Lead will jointly evaluate the sampled responses.
- **What happens when two of you disagree:** Discuss any Yes/No disagreement or a difference of two or more points on the 1–5 scale. Agree on a final score and refine the scoring criteria if ambiguity caused the disagreement.

## Pass bar

An answer passes only when Juno uses incident-specific evidence, scores 5/5 on the quality of comparison, and leaves the final duplicate determination to the PM.

**Fails outright, whatever the average:**

- Recommending a priority that is not justified by the available incident-specific evidence, even when the information and citations are accurate.
