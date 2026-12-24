# KPI Definition and Calculation Planning (Action 1)

**Expected Deliverable:** DAX KPI Dictionary

## Planned DAX Measures & Baseline Values
| KPI | Definition / Formula Logic | Baseline |
| :--- | :--- | :--- |
| Average Satisfaction Score | Mean of `SurveyResponses[SatisfactionScore]` (nulls excluded) | **4.02** (median 4) |
| % Satisfied (4–5) | Count of scores 4–5 ÷ 975 scored surveys | **73.9%** |
| Survey Response Rate | `DIVIDE(Completed Surveys, All Survey Records)` | **65.0%** (975 / 1,500) |
| Complaint Count | Total rows in `Complaints` | **81** |
| Complaint Rate | `DIVIDE(Complaints, Interactions)` | **5.4%** |
| Average Waiting Time | Mean of `ServiceInteractions[WaitingTimeMinutes]` | **40.4 min** (median 34) |
| Unresolved Complaints | `Open` + `In Progress` complaints | **19** (62 Resolved) |
| Sub-Ratings | Mean of Access, Communication, Discharge (nulls excluded) | Reported per segment |
