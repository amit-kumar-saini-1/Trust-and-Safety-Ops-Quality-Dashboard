# Trust & Safety Operations & Quality Analytics Dashboard (Excel)

An end-to-end **Trust & Safety (T&S) Operations and Quality Analytics Dashboard** built in Microsoft Excel to monitor moderation efficiency, SLA compliance, reviewer quality assurance, and policy-level risk trends across **2,500 simulated FY 2026 tickets** and **800 QA audits**.

![Dashboard Preview](T&S%20Dashboard.png)

## Project Overview
Trust & Safety teams must balance **operational speed** (clearing high-volume queues within strict SLA targets) with **decision quality** (minimizing both over-enforcement and missed violations). This workbook models the full moderation lifecycle across **7 policy categories**, **4 queues** (*Post/Reels, Live Stream, Ad Review, Account Appeals*), **3 regions** (*India, US, EMEA*), and **12 reviewers**.

## Headline KPIs (FY 2026)
| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Ticket Volume** | **2,500** | Simulated FY 2026 moderation tickets |
| **QA Audits Completed** | **800** | Linked sample audits checking decision accuracy |
| **SLA Compliance %** | **78.5%** | Tickets resolved within policy SLA targets |
| **QA Accuracy %** | **90.9%** | Agreement rate between reviewer & auditor decisions |
| **Avg Handle Time (AHT)** | **137.7 sec** | Average time spent per moderation ticket |
| **Appeal Overturn Rate** | **14.8%** | % of appealed actions overturned on review |

## Key Findings & Risk Insights
* **Nudity — Top Over-Enforcement Risk:** Recorded a **22.8% appeal overturn rate** with **53.3% False Positives** (share of QA fails), driven by over-enforcement on benign contextual edge cases (e.g., artistic, educational, or swimwear content).
* **Violence — Key P1 SLA & Safety Gap:** Achieved **72.3% SLA compliance** against a strict **2-hour P1 target** and showed **58.3% False Negatives** (share of QA fails), highlighting high platform risk when violent content is missed or delayed.
* **Spam — Highest Operational Stability:** Reached **90.0% SLA compliance** and **95.3% QA accuracy**, reflecting more standardized, repeatable enforcement rules.

## Recommendations
1. **Context-Awareness Calibration (Nudity):** Run bi-weekly SOP calibration huddles focused on edge-case examples to reduce False Positives and unnecessary removals.
2. **P1 Fast-Track Allocation (Violence):** Dedicate specialized P1 reviewers during peak hours to protect the 2-hour SLA and lower False Negative rates.
3. **Ongoing QA Monitoring:** Track *Speed vs. Accuracy* at the reviewer level to spot teams trading quality for lower handle times.

## Workbook Structure (6 Tabs)
| Tab Name | Purpose |
| :--- | :--- |
| `Dashboard` | Executive single-page view with 6 dynamic KPI cards and visual charts |
| `Ops_Data` | 2,500 ticket-level records with conditional formatting on `SLA_Status` |
| `QA_Audits` | 800 linked quality assurance audits (`Pass`/`Fail`, error type, severity) |
| `Dim_Tables` | Lookup tables for Policy Categories (SLA targets) and Reviewer Roster |
| `Summary_Engine` | Formula-driven aggregations powering the dashboard KPIs and charts |
| `README_Insights` | Project scope, formula definitions, key findings, and action plan |

## Policy Categories & SLA Targets
| Policy Category | Severity Tier | Priority | SLA Target |
| :--- | :--- | :--- | :--- |
| **Violence** | Critical | `P1 - Critical` | **2 hrs** |
| **Nudity** | Critical | `P1 - Critical` | **4 hrs** |
| **Hate Speech** | High | `P2 - High` | **6 hrs** |
| **Fraud/Scam** | High | `P2 - High` | **6 hrs** |
| **Harassment** | High | `P2 - High` | **8 hrs** |
| **Misinformation** | Medium | `P2 - High` | **12 hrs** |
| **Spam** | Low | `P3 - Standard` | **24 hrs** |

## Tools & Excel Functions Used
* **Formulas:** `COUNTIFS`, `AVERAGEIFS`, `XLOOKUP`, `IFERROR`, `COUNTA`
* **Visualizations & Styling:** Dynamic KPI Cards, Bar Chart, Doughnut Chart, Multi-Series Line Chart, Conditional Formatting (RAG status & rules)
* **Data Structure:** Normalized fact/dimension tab layout (`Ops_Data`, `QA_Audits`, `Dim_Tables`) ready for PivotTables and interactive Slicers

## How to Use
1. Download **`Trust_and_Safety_Ops_Quality_Dashboard.xlsx`** from this repository.
2. Open it in Microsoft Excel (all KPIs and charts automatically recalculate via `Summary_Engine`).
3. *(Optional)* Convert `Ops_Data` to an Excel Table (`Ctrl + T`) to add PivotTables and Slicers for interactive filtering by `Policy_Category`, `Queue_Type`, or `Market_Region`.

---
*Built by [Amitkumar Saini](https://github.com/amit-kumar-saini-1) | Data Analytics Portfolio Project*
