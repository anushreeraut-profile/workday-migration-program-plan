# UAT Traceability: India Workday Talent Acquisition Migration

Every requirement in the backlog traces to at least one scenario group
below. Scenarios are described at group level, not as individual test
cases, because the exact case-by-case split is not on record. What is on
record: 50+ scenarios in total, and a 100% pass rate at go-live sign-off.

## How to read this

- **Requirement** is the backlog ID the group tests.
- **What was tested** is what the testers actually did.
- **Result** is the outcome at go-live sign-off.
- **Notes** say what happened on the way there, including retests.

## Traceability

| Scenario group | Requirement | What was tested | Result |
| --- | --- | --- | --- |
| Requisitions by business type | REQ-3, AUT-1 | Create a requisition for each business type; check fields, approvals and which steps automate | Pass |
| Hiring process, end to end | REQ-1, DES-1 | Run a hire from requisition to offer acceptance on realistic cases; check each step matches the future-state map | Pass |
| Compensation rules | REQ-2, DES-2 | Check salary and benefits figures for India roles against the agreed rules | Pass |
| Offer letters | DES-3, DEF-2 | Generate offer letters; check terms, figures and formatting | Pass after retest |
| Hiring templates | TMP-1, TMP-2 | Create requisitions and offers from the new templates; check no required field is missing | Pass |
| Automation by business type | AUT-1 | Confirm automated steps run without manual work and manual steps stay manual | Pass |
| Approvals and notifications | DES-1 | Check approval routing and notifications to hiring managers | Pass |
| Recruitment dashboard | Dashboard work | Check the Power BI dashboard shows time-to-fill, source efficiency and pipeline conversion | Pass |
| Handover readiness | HND-1 | Support team runs a hire end to end using the handover pack | Pass |

## Coverage check

| Backlog area | Covered? |
| --- | --- |
| Requirements and process mapping (REQ-1 to REQ-4) | Yes. REQ-1, REQ-2 and REQ-3 trace to scenario groups above. REQ-4, the requirements log itself, was checked by review: every requirement in the log has a scenario against it. |
| Future-state design (DES-1 to DES-3) | Yes, all three trace to scenario groups. |
| Automation and templates (AUT-1, TMP-1, TMP-2) | Yes, all three trace to scenario groups. |
| UAT and defects (UAT-1 to UAT-3, DEF-1, DEF-2) | These are the testing process itself, not requirements to test. UAT-1 is the scenario list; UAT-3 is the 100% pass bar, met at sign-off. |
| Training, communications, adoption (TRN-1, TRN-2, COM-1, ADP-1) | Checked by delivery, not by test scenario: training delivered with attendance tracked, guide published, messages sent on schedule, adoption plan agreed. |
| Handover and go-live (HND-1 to HND-3) | HND-1 was tested by the support team running a hire end to end. HND-2 and HND-3 were checklist and review items at go-live. |

## What the results say

The headline is the 100% pass rate, but the useful detail is where the
work was. The offer-letter group is the only one marked "pass after
retest": compensation and offer-letter defects were found in the first
UAT round, fixed with the global compensation head and Workday analysts,
and retested to a pass. That is the system working as designed. Finding
those defects in UAT is the point of UAT; finding them after go-live,
in a real candidate's offer letter, would have been the failure.

Two things were tested early on purpose. Offer letters were tested in
the first round, not the last, because their defects take the longest to
fix. Requisitions by business type were tested as a group of their own,
because the business-type differences found in Sprint 1 were the likeliest
place for the design to be wrong.

## What is not claimed here

- No individual test case is listed, because the case-by-case record is
  not available. Only the group-level coverage and the totals are stated.
- No per-group scenario count is given, because only the total (50+) is
  on record.
- No defect counts are given, because the exact number of defects found
  is not on record. The issue log tracked them; the outcome that matters
  is that none were open at sign-off.
