# Data Quality Assessment (Action 1)

**Expected Deliverable:** 14-Check Data Quality Log

## 1. Overall Assessment Result
A 14-check data quality log confirms the dataset is structurally clean: keys are unique, there are no orphan keys or duplicates, ratings stay within 1–5, and dates are logically ordered. Every blank is explained by the schema/ReadMe, so no values are imputed.

## 2. Blank Value Handling
* **Access (37) & Communication (30):** under 3% missing; retained as `null` and automatically excluded from averages.
* **Discharge (1,243):** structural N/A (collected only in Primary Care, Specialist Care, and Care Services — 257 interactions); retained as `null`.
* **Satisfaction Score (525):** explained by survey status (`423` `"Invited - No Response"` + `102` `"Partially Completed"`); retained as `null`, never replaced with `0`.

## 3. Date Range & Text Formatting Checks
* **Date range:** interaction dates cover 2025, while survey dates extend into **January 2026** and complaint dates into **February 2026**—requiring the Calendar table to extend through **March 2026**.
* **Survey status text:** uses a plain hyphen (`"Invited - No Response"`), so match that exact string in filters and DAX.
