# Data Understanding and Inspection (Action 1)

**Expected Deliverable:** Schema & Data Inspection Report

## 1. Table Profile
| Table | Rows | Primary Key | Blanks / Nulls |
| :--- | :--- | :--- | :--- |
| `Patients` | 1,000 | `PatientID` | None |
| `ServiceInteractions` | 1,500 | `InteractionID` | Access: 37, Communication: 30, Discharge: 1,243 |
| `SurveyResponses` | 1,500 | `SurveyID` | Satisfaction score: 525 |
| `Complaints` | 81 | `ComplaintID` | None |

## 2. Integrity Checks (All Passed)
* Keys are unique in every table, with no orphan foreign keys.
* Each interaction has exactly one survey record (a 1:1 link in practice) and at most one complaint.
* Survey and complaint patient IDs match their interaction's patient ID.
* Survey and complaint dates never precede the interaction date.
* All ratings fall within 1–5, with no duplicate rows or stray spaces in categories.

## 3. Structural Notes (Not Errors)
* **525 blank survey scores:** fully explained by `423` `"Invited - No Response"` plus `102` `"Partially Completed"`. Every `Completed` survey has a score.
* **1,243 blank discharge ratings:** collected only in Primary Care, Specialist Care, and Care Services (257 interactions). Blanks mean "not applicable".
* **214 of 1,000 patients have no interactions:** active patients average ~1.9 interactions (max 7), so do not count patients when meaning interactions.
* **`ServiceCategory` vs `Department`:** `ServiceCategory` sits on `Patients` and `Department` sits on `ServiceInteractions`—they are distinct attributes.
