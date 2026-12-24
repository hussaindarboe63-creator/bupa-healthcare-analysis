# Project Orientation and Team Setup (Action 1)

**Expected Deliverable:** Project Plan

## 1. Objective
Identify which parts of the patient experience are associated with lower satisfaction, and recommend where management should prioritise service-quality reviews.

## 2. Scope
Analyse four anonymised tables (`Patients`, `ServiceInteractions`, `SurveyResponses`, `Complaints`) covering January to December 2025 (with survey dates extending into January 2026 and complaint dates into February 2026). Findings are associations, not causes, and the data is a practice dataset.

## 3. Tools
Microsoft Power BI (Power Query for cleaning, relational model, DAX for KPIs, interactive 3-page dashboard).

## 4. Key Analytical Questions
* What is overall satisfaction, and how is it distributed?
* How does it differ by department and service category?
* Is it associated with waiting time and with access, communication, and discharge ratings?
* What are the main complaint categories and resolution status?
* What is the survey response rate?

## 5. Timeline
| When | Activity |
| :--- | :--- |
| Wk 1 Wed–Fri | Problem definition, data inspection, initial EDA |
| Wk 1 Mon | Data quality checks, cleaning, data model |
| Wk 2 Tue | KPI definitions and DAX planning |
| Wk 2 Thu | Satisfaction and service category analysis |
| Wk 2 Fri | Wait time, complaint and survey analysis; dashboard design and build; recommendations; final presentation |

## 6. Deliverables
* A cleaned and modelled Power BI file
* An interactive 3-page dashboard
* A findings and recommendations report
* A final presentation

## 7. Risks and Mitigations
* **Blank ratings:** leave as `null`, never replace with `0`.
* **Low response rate (~65%):** state the denominator clearly.
* **Double-counting across tables:** use `ServiceInteractions` as the central hub.
* **Over-interpreting associations:** use cautious wording ("associated with") and list limitations.

## 8. Team Setup
Working individually across data cleaning, modelling, dashboard design, and reporting.
