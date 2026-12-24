# Exploratory Data Analysis (EDA) (Action 1)

**Expected Deliverable:** Initial EDA Summary

## 1. Dataset Scale
* `Patients`: 1,000 rows (`PatientID`)
* `ServiceInteractions`: 1,500 rows (`InteractionID`)
* `SurveyResponses`: 1,500 rows (`SurveyID`)
* `Complaints`: 81 rows (`ComplaintID`)

## 2. Headline Metrics
| Measure | Value |
| :--- | :--- |
| Average satisfaction | 4.02 (median 4) |
| % satisfied (4–5) | 73.9% |
| Survey response rate (975 / 1,500) | 65.0% |
| Complaints / complaint rate | 81 / 5.4% of interactions |
| Average wait | 40.4 min (median 34, max 166) |
| Resolved complaints | 62 of 81 (19 still open or in progress) |

## 3. Score Distribution (n = 975 scored surveys)
* `1` = 0.6%
* `2` = 4.2%
* `3` = 21.2%
* `4` = 40.1%
* `5` = 33.8%

The distribution is skewed positive, with only about 5% scoring 1–2.

## 4. Waiting Time Distribution
Waiting time is right-skewed with **46** statistical outliers (above ~95 min), and the top 5% wait 94+ minutes. Keep them, because long waits are central to the study, and use the median alongside the mean.

## 5. Early Signals (Associations Only)
* Waiting time shows a moderate negative correlation with satisfaction (Spearman **−0.29**).
* Access rating (**+0.30**) and communication rating (**+0.29**) show moderate positive correlations.
* Discharge rating shows essentially no relationship with satisfaction (**0.00**) across the 3 departments where it is collected.
* Survey response drops sharply at long waits (**43%** for 60+ min vs **72–75%** for 0–30 min), meaning non-response may understate dissatisfaction.
