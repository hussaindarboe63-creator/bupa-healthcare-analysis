# Complaint Number Reconciliation

Your dashboards are built from the dataset `Bupa_Patient_Satisfaction_Dataset.xlsx`. The figures below are pulled **directly from that workbook**, so this is the ground truth every dashboard should match. The good news: your categories are already correct. The issues are (1) one KPI-card split that contradicts itself, and (2) an incomplete segmented bar chart.

---

## 1. The core numbers (all correct in your data)

| Measure | Value | Notes |
| --- | --- | --- |
| Total complaints | **81** | 81 rows in `Complaints` ✓ |
| Resolved | **62** | 62 of 81 |
| In Progress | **14** | — |
| Open | **5** | — |
| Check | 62 + 14 + 5 = **81** ✓ | reconciles |

## 2. The one thing to fix — the resolution KPI cards

Your Overview/Complaints KPI cards show **"62 resolved, 19 pending"**, but the detail is **14 in-progress + 5 open = 19**. The *total* pending (19) is right; the *labels* are wrong. Fix by showing all three:

| Card | Correct label | Correct value |
| --- | --- | --- |
| Resolved | Resolved | 62 |
| In Progress | In Progress | 14 |
| Open | Open | 5 |

**Why the percentages looked off:** 76.5% / 17.3% / 6.2% are computed from 62 / 14 / 5, which *are* correct (62/81 = 76.5%, 14/81 = 17.3%, 5/81 = 6.2%). The only error was a card that collapsed the 14 + 5 into a single "19 pending" and mislabelled it. Showing three separate cards removes the ambiguity.

## 3. Complete the segmented bar chart

Your "Complaints by Category & Resolution Status" chart shows category totals but leaves the Resolved / In Progress / Open segments unlabelled. The full breakdown from the data is:

| Category | Total | Resolved | In Progress | Open |
| --- | --- | --- | --- | --- |
| Billing or Claims | 20 | 15 | 3 | 2 |
| Care Coordination | 15 | 9 | 5 | 1 |
| Waiting Time | 13 | 12 | 1 | 0 |
| Appointment Access | 12 | 11 | 1 | 0 |
| Discharge or Follow-up | 10 | 7 | 2 | 1 |
| Communication | 5 | 3 | 1 | 1 |
| Digital Service | 3 | 2 | 1 | 0 |
| Other | 3 | 3 | 0 | 0 |
| **Total** | **81** | **62** | **14** | **5** |

## 4. The "action log" caption

The Unresolved Action Log caption says "10 cases" but lists 8 rows. The correct count of open + in-progress is **19** (14 + 5). If the table is filtered to a subset, label it "showing 8 of 19"; otherwise list all 19 so the caption matches the rows.

---

## One-line summary

**Everything reconciles to 81 complaints = 62 resolved + 14 in-progress + 5 open.** Fix the KPI cards to show the three-way split, label the stacked-bar segments from the table above, and correct the action-log caption. Your headline figures (4.02 satisfaction, 73.9% positive, 65.0% response rate, 81 complaints) are all correct as published.
