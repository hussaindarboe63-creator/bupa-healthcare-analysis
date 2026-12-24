<img width="975" height="548" alt="Screenshot 2026-12-24 012922" src="https://github.com/user-attachments/assets/38614bf8-1eba-4812-be75-1449211c5b57" />
<img width="974" height="548" alt="Screenshot 2026-12-24 012851" src="https://github.com/user-attachments/assets/ed949506-e205-4f80-862c-2e9476c0ba89" />
<img width="975" height="547" alt="dashboard-overview png" src="https://github.com/user-attachments/assets/19179a46-f5ec-4033-9f41-75afd5e8a23e" />
# Bupa Healthcare — Patient Satisfaction & Service Quality Analysis

> **A Power BI project that measures what drives patient dissatisfaction at a large private-healthcare provider — and pinpoints where management should act first.**

Bupa is a UK-founded healthcare and health-insurance group operating across insurance, primary care, dental, diagnostics and care services. This project uses a structured, anonymised satisfaction dataset to ask one question:

**Which parts of the service experience are associated with lower satisfaction — and where should management prioritise service-quality investigations?**

The answer, in one line: **waiting time is the single strongest signal.** Satisfaction collapses from **4.33 / 5** in the 16–30 minute wait band to **3.35 / 5** beyond 60 minutes, while complaint rates more than double across the same range. Manage the wait, and you address the largest lever on patient experience.

---

## 🎯 Headline findings

| Question | Finding |
| --- | --- |
| **What drives dissatisfaction?** | Wait time. Satisfaction falls from 4.33 (16–30 min) → 4.01 (31–45) → 3.79 (46–60) → **3.35 (60+ min)**. |
| **Where should we look first?** | The **46–60 minute wait band**, where satisfaction drops below 4.0 *and* complaint rate peaks at **7.9%**. |
| **Which departments flag risk?** | **Care Services** has the highest complaint rate (**11.3%**) and **Primary Care** the second-highest (**7.5%**), while satisfaction sits below the 4.02 average in **Primary Care (3.98)** and **Diagnostics (4.00)**. |
| **What's the baseline?** | Overall satisfaction **4.02 / 5**, 73.9% positive ratings, **65.0%** survey response rate, **81** complaints over 1,500 interactions. |

> ⚠️ **Correlation, not causation.** Higher wait times *coincide* with lower satisfaction — this analysis does not establish that wait time alone causes it. Findings are evidence for directing further investigation, not proof of a single cause.

---

## 🖼️ Dashboard

A three-page interactive Power BI dashboard (cross-filtering slicers, KPI cards, quadrant analysis, and a complaint action tracker).

| Page | Shows | Screenshot |
| --- | --- | --- |
| **Overview** | KPI cards, monthly satisfaction trend, department scores, satisfaction by service category and age group | `assets/dashboard-overview.png` |
| **Service Diagnostics** | Wait-time vs satisfaction/complaints, department operational quadrants, full driver matrix | `assets/dashboard-service.png` |
| **Complaints & Action Tracker** | Complaint totals & status, complaints by category × resolution, unresolved action log | `assets/dashboard-complaints.png` |

> 📌 Rename your three screenshots to `dashboard-overview.png`, `dashboard-service.png` and `dashboard-complaints.png`, drop them in an `assets/` folder, and the images above will render automatically.

---

## 📊 Data

- **Source:** Bupa Healthcare Satisfaction Survey 2025 (synthetic/anonymised dataset built for this project).
- **Scope:** 1,500 service interactions; 975 completed surveys; 81 complaints.
- **Model:** a four-table star schema — `Patients`, `ServiceInteractions`, `SurveyResponses`, `Complaints` — linked 1-to-many on anonymised IDs.

| Table | Grain | Key fields |
| --- | --- | --- |
| `Patients` | one row per individual | PatientID, AgeGroup, ServiceCategory |
| `ServiceInteractions` | one row per encounter | InteractionID, Department, WaitingTimeMinutes, access/communication/discharge ratings |
| `SurveyResponses` | one row per submission | SurveyID, SatisfactionScore (1–5), SurveyStatus |
| `Complaints` | one row per complaint | ComplaintID, ComplaintCategory, ResolutionStatus |

---

## 🛠️ Tools & approach

- **Power Query** — cleaning, transformation, standardisation and data-quality checks.
- **Power BI data model** — star schema, key uniqueness and cardinality validation.
- **DAX** — KPI measures (average satisfaction, response rate, complaint rate, positivity share).
- **Power BI visuals** — KPI cards, combo charts, quadrant bubble plots, stacked bars, and an action-log table.

**Method:** descriptive analysis (baseline satisfaction, complaint volumes, response rates, category differences) followed by diagnostic analysis (does satisfaction co-vary with wait time, communication, discharge and access ratings?).

---

## 📁 Project structure

The full two-week task trail lives in `Bupa_Daily_Tasks_Submissions_v2/`, one folder per deliverable:

| # | Task | Link |
| --- | --- | --- |
| 01 | Project Orientation & Team Setup | [`01_Week1_Wed_Project_Orientation_and_Team_Setup`](Bupa_Daily_Tasks_Submissions_v2/01_Week1_Wed_Project_Orientation_and_Team_Setup) |
| 02 | Exploratory Data Analysis | [`02..._EDA`](Bupa_Daily_Tasks_Submissions_v2/02_Week1_Wed_Exploratory_Data_Analysis) |
| 03 | Business Problem Definition | [`03..._Business_Problem_Definition`](Bupa_Daily_Tasks_Submissions_v2/03_Week1_Thu_Business_Problem_Definition) |
| 04 | Data Understanding & Inspection | [`04..._Data_Understanding_and_Inspection`](Bupa_Daily_Tasks_Submissions_v2/04_Week1_Fri_Data_Understanding_and_Inspection) |
| 05 | Data Quality Assessment | [`05..._Data_Quality_Assessment`](Bupa_Daily_Tasks_Submissions_v2/05_Week1_Mon_Data_Quality_Assessment) |
| 06 | Data Cleaning & Transformation | [`06..._Data_Cleaning_and_Transformation`](Bupa_Daily_Tasks_Submissions_v2/06_Week1_Mon_Data_Cleaning_and_Transformation) |
| 07 | Data Modeling & Relationship Design | [`07..._Data_Modeling_and_Relationship_Design`](Bupa_Daily_Tasks_Submissions_v2/07_Week1_Mon_Data_Modeling_and_Relationship_Design) |
| 08 | KPI Definition & Calculation Planning | [`08..._KPI_Definition_and_Calculation_Planning`](Bupa_Daily_Tasks_Submissions_v2/08_Week2_Tue_KPI_Definition_and_Calculation_Planning) |
| 09 | Satisfaction & Service Category Analysis | [`09..._Satisfaction_and_Service_Category_Analysis`](Bupa_Daily_Tasks_Submissions_v2/09_Week2_Thu_Satisfaction_and_Service_Category_Analysis) |
| 10 | Waiting Time & Service Experience | [`10..._Waiting_Time_and_Service_Experience_Analysis`](Bupa_Daily_Tasks_Submissions_v2/10_Week2_Fri_Waiting_Time_and_Service_Experience_Analysis) |
| 11 | Complaint & Survey Response Analysis | [`11..._Complaint_and_Survey_Response_Analysis`](Bupa_Daily_Tasks_Submissions_v2/11_Week2_Fri_Complaint_and_Survey_Response_Analysis) |
| 12 | Power BI Dashboard Planning & Design | [`12..._Power_BI_Dashboard_Planning_and_Design`](Bupa_Daily_Tasks_Submissions_v2/12_Week2_Fri_Power_BI_Dashboard_Planning_and_Design) |
| 13 | Power BI Development | [`13..._Power_BI_Development`](Bupa_Daily_Tasks_Submissions_v2/13_Week2_Fri_Power_BI_Development) |
| 14 | Insights, Recommendations & Final Reporting | [`14..._Insights_Recommendations_and_Final_Reporting`](Bupa_Daily_Tasks_Submissions_v2/14_Week2_Fri_Insights_Recommendations_and_Final_Reporting) |
| 15 | Final Presentation & Project Submission | [`15..._Final_Presentation_and_Project_Submission`](Bupa_Daily_Tasks_Submissions_v2/15_Week2_Fri_Final_Presentation_and_Project_Submission) |

---

## 💡 Recommendations

1. **Prioritise the 46–60 minute wait band** — the crossover point where satisfaction falls below the 4.0 threshold and complaint rate peaks at 7.9%.
2. **Investigate Care Services and Primary Care** — the highest complaint rates (11.3% and 7.5%) despite both being high-volume touchpoints.
3. **Track the access rating** — appointment access (avg 3.97) is the weakest sub-rating and a likely upstream driver of long waits.
4. **Monitor the unresolved backlog** — 19 of 81 complaints remain open or in progress, concentrated in Appointments.

---

## ⚠️ Limitations

- Analysis is **descriptive and diagnostic**, not causal.
- The dataset is **synthetic/anonymised**; it is not Bupa's internal data.
- Survey non-response (423 invited, no response) may bias findings.
- No clinical-outcome data — satisfaction is treated as complementary to, not a substitute for, clinical quality.

---

## 📄 License

MIT — see the `LICENSE` file.
