# Business Problem Definition (Action 1)

**Expected Deliverable:** Business Problem Definition

## 1. Business Context
Bupa combines health insurance with healthcare provision (primary care, specialist, dental, diagnostics, and care services). Patients and members meet the organisation across claims and authorisations, member support, booking appointments, waiting, consultations, and discharge. Management currently lacks a structured, measurable view of where experience is weakest.

## 2. Problem Statement
Satisfaction, complaint, and survey data exist in separate records (`Patients`, `ServiceInteractions`, `SurveyResponses`, `Complaints`) and have not been integrated to show where and why satisfaction is lower. Without that view, service-quality reviews rely on anecdote and may be aimed at the wrong departments or touchpoints.

## 3. Central Business Question
> Which aspects of the healthcare service experience are associated with lower satisfaction, and where should management prioritise service-quality investigations?

## 4. Stakeholders and Decisions Supported
| Stakeholder | Decision the Analysis Supports |
| :--- | :--- |
| Senior management | Which service areas to prioritise for review |
| Quality assurance team | Which touchpoints and complaint themes to investigate |
| Operations and department leads | Where to target waiting time, access or communication improvements |
| Customer experience team | How to monitor satisfaction and response rates over time |

## 5. Success Measures (KPIs)
* Average satisfaction score and % satisfied (scores of 4–5)
* Survey response rate (completed ÷ all survey records, with the denominator stated)
* Complaint count and complaint rate per interaction
* Average waiting time
* Average appointment access, communication, and discharge ratings
* Unresolved complaints (`Open` or `In Progress`)

## 6. Scope and Assumptions
* **In scope:** four anonymised tables for January to December 2025, analysed in Power BI.
* **Out of scope:** clinical outcomes, financial impact and cost, and any real Bupa internal data.
* **Assumptions:** practice dataset with simulated patterns; blank ratings mean "not recorded or not applicable" and are not treated as zero.

## 7. Constraints and Risks
* Non-response bias
* Sparse discharge ratings (3 departments only)
* Association is not causation
* Complaints are not a count of dissatisfied patients
* Double-counting risk across joins
