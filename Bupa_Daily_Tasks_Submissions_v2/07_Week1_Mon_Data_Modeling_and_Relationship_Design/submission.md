# Data Modeling and Relationship Design (Action 1)

**Expected Deliverable:** Star-Schema Model Specification

<img width="1126" height="456" alt="Screenshot 2026-12-24 181700" src="https://github.com/user-attachments/assets/55e72f38-493a-42f4-82eb-a6ed18c2d726" />

## 1. Hub Architecture
`ServiceInteractions` serves as the central hub connecting `Patients`, `SurveyResponses`, `Complaints`, and the `Date` table.

## 2. Relationships
* Eight relationships total across the model with active and inactive relationships explicitly marked to prevent ambiguous filter paths and double-counting.
* Month trends follow `InteractionDate`.

## 3. Calendar Table
* Extends from **January 2025 through March 2026** (not 2025-only) to capture late survey dates (January 2026) and complaint dates (February 2026).

## 4. Validation Benchmarks
The Power BI model must reconcile to these baseline totals:
* **Completed surveys:** 975
* **Survey response rate:** 65.0%
* **Average satisfaction:** 4.02
* **Complaints:** 81
