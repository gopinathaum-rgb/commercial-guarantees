# Synthetic ERP milestone evidence review

> **Illustrative example only.** This scenario, organisation, milestone, dates, record identifiers and events are fictional. They do not describe a real customer, supplier, implementation or engagement. The example demonstrates a review structure, not a conclusion about any actual project.

## 1. Decision context

A fictional customer, Northstar Components, is implementing a fictional ERP platform with a fictional implementation partner.

The project plan identifies a milestone called **Inventory and Purchasing Readiness**. The milestone is linked to a scheduled customer decision about whether the project may proceed to the next stage.

The review question is deliberately narrow:

**Does the available record establish that the agreed Inventory and Purchasing Readiness milestone conditions have been met?**

This review does not determine legal acceptance, certify the software, or decide whether an invoice is payable.

## 2. Reconstructed commitment

The fictional statement of work and milestone schedule describe these conditions:

| ID | Condition to be demonstrated | Evidence expected in this example |
| --- | --- | --- |
| C-01 | Agreed inventory opening balances are loaded | Approved opening-balance file and import/reconciliation record |
| C-02 | Purchasing approval workflow is configured for the agreed roles | Approved role matrix and configuration/test evidence |
| C-03 | Named customer users complete the agreed scenario tests | Dated test results and user sign-off |
| C-04 | Critical defects affecting the milestone are resolved or formally dispositioned | Defect register and authorised disposition |

The wording above is a synthetic reconstruction for teaching purposes. In a real review, the reviewer would quote and link the actual controlling documents and preserve any ambiguity in their wording.

## 3. Evidence register

| Record | Fictional source | What it supports | What it does not establish |
| --- | --- | --- | --- |
| E-01 | Milestone schedule, version 2 | Lists the four conditions above | Whether any condition was performed |
| E-02 | Opening-balance import log | Shows an import job completed | Whether balances reconcile to an approved source |
| E-03 | Reconciliation workbook | Shows a difference between source and loaded totals | Whether the difference is accepted, explained or material |
| E-04 | Workflow configuration export | Shows approval roles configured in the test environment | Whether the agreed users successfully tested the workflow |
| E-05 | Scenario test sheet | Contains two completed purchasing scenarios | Whether all agreed scenarios were tested or signed off |
| E-06 | Defect register extract | Lists one open critical defect and its owner | Whether an authorised person accepted a workaround |
| E-07 | Project status email | States that the milestone is “complete” | Whether the email author had authority to certify each condition |

## 4. Chronology

1. **Day 1:** The milestone schedule is issued with four conditions.
2. **Day 8:** The implementation partner records a successful opening-balance import.
3. **Day 9:** A reconciliation workbook records a difference between the approved source total and the loaded total.
4. **Day 11:** A workflow configuration export is generated from the test environment.
5. **Day 13:** Two purchasing scenarios are marked as completed in a test sheet.
6. **Day 14:** The defect register still lists one critical defect as open.
7. **Day 15:** A project status email describes the milestone as “complete”.

Dates are relative and fictional. The chronology records sequence; it does not by itself prove causation or acceptance.

## 5. Condition-by-condition assessment

| Condition | Evidence position | Review status | Unresolved question |
| --- | --- | --- | --- |
| C-01 Opening balances loaded | E-02 supports that an import ran; E-03 records a reconciliation difference | **Partially supported** | What explains the difference, and who can approve its treatment? |
| C-02 Approval workflow configured | E-04 supports configuration in the test environment | **Supported as to configuration only** | Does the configuration match the approved role matrix in the agreed operating environment? |
| C-03 User scenario tests completed | E-05 shows two completed scenarios, but no complete scenario list or sign-off is present | **Incomplete evidence** | What was the full agreed test set, and where is authorised sign-off? |
| C-04 Critical defects resolved or dispositioned | E-06 lists an open critical defect; no authorised disposition is included | **Not established** | Is there an approved workaround or formal deferral, and who authorised it? |

The status email (E-07) is evidence that someone reported the milestone complete. Without the underlying authority and condition-level evidence, it does not independently establish that all four conditions were met.

## 6. Decision brief

### What the available record supports

- An opening-balance import job ran.
- A workflow configuration export exists for the test environment.
- Two purchasing scenarios are recorded as completed.
- The project status email reports the milestone as complete.

### What remains unresolved

- The opening-balance reconciliation difference.
- Whether workflow configuration matches the approved roles and target environment.
- Whether the complete agreed scenario set was tested and signed off.
- Whether the open critical defect has an authorised disposition.
- Whether the person reporting completion had authority to certify the milestone.

### Evidence requests that would close the gaps

1. The approved opening-balance source and a reconciled, explained import result.
2. The approved role matrix and evidence from the agreed target environment.
3. The complete scenario test plan, results and authorised customer sign-off.
4. The critical-defect record, impact assessment and authorised disposition, if any.
5. The milestone acceptance authority and the applicable approval record.

### Bounded conclusion

**The supplied fictional record does not establish that all four milestone conditions have been met.** It supports some configuration and execution activity, while leaving material evidence gaps and an unresolved critical defect.

This is not a recommendation to accept or reject the milestone. The authorised customer-side decision owner must apply the actual contract, project governance and risk context after reviewing the missing records.

## 7. What this example demonstrates

A milestone review should keep separate:

- A statement that work is complete.
- Evidence that a particular activity occurred.
- Evidence that an agreed condition was satisfied.
- Authority to recognise or accept the result.
- The separate commercial consequence, such as progression or payment.

A disciplined review makes the boundary between supported, contradicted, missing and unresolved information visible. It does not turn incomplete records into certainty.

## 8. Scope boundary

This synthetic example is not legal advice, statutory audit, ERP technical certification, software testing, implementation support or a guarantee of acceptance, payment or dispute resolution. A real engagement would be limited in writing to one defined milestone and one decision, based on records the client is authorised to share.
