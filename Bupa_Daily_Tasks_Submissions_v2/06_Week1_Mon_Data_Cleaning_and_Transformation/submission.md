# Data Cleaning and Transformation (Action 1)

**Expected Deliverable:** Power Query (M) Transformation Log

## 1. Parameterisation & Types
* Used a `FilePath` parameter in Power Query (M) across all four tables for reproducible refreshes.
* Enforced explicit data types: IDs as `Text`, dates as `Date`, and ratings/wait times as `Whole Number`.
* Trimmed text fields and retained exact status strings (including `"Invited - No Response"` with a plain hyphen).

## 2. Null Preservation
* No rows or columns were removed.
* All blank ratings (`Access`, `Communication`, `Discharge`, `SatisfactionScore`) were retained as `null` so averages are not distorted toward zero.

## 3. Engineered Helper Columns
* **`Wait Band`:** `0–15 min`, `16–30 min`, `31–45 min`, `46–60 min`, `60+ min` plus sort-order column.
* **`Satisfaction Group`:** `Satisfied (4–5)`, `Neutral (3)`, `Dissatisfied (1–2)` plus sort-order column.
* **`Unresolved Flag`:** flags `Complaints` as unresolved (`Open` / `In Progress`) vs `Resolved`.
