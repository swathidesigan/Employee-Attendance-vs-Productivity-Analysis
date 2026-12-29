# Employee-Attendance-vs-Productivity-Analysis
Combines employee attendance and performance data to check if leave lowers productivity—or if overtime, workload, or skill gaps are the real cause. Built with MS Excel 2024 using Pivot Tables, charts, and slicers for an interactive dashboard. Helps HR and managers spot struggling teams and make better decisions.


# Employee Attendance vs. Productivity Analysis Using MS Excel

## Project Overview
This project links employee attendance records with task-completion and workload data to evaluate whether absenteeism drives lower productivity—or whether overtime, distractions, irregular hours, and skill gaps are the real causes[cite: 3, 4]. Built around an 11-step analytical workflow on 3,977 records (Jan 2024–Dec 2026), it combines Excel Tables, Pivot Tables, charts, slicers, and KPI cards to support HR decisions[cite: 3, 4].

## Business Questions
1. Do employees with frequent absences produce lower output?[cite: 4]
2. Are certain teams more affected by absenteeism than others?[cite: 4]
3. Is there a pattern between attendance behavior and performance levels?[cite: 4]
4. Are there specific periods where absenteeism increases and productivity declines?[cite: 4]
5. Do tight deadlines and heavy overtime lead to more unplanned absences and lower output?[cite: 4]
6. Apart from attendance, what other problems or distractions stop employees from finishing their work and lead to low performance?[cite: 4]
7. Do employees with regular attendance sometimes finish fewer tasks because of skill gaps or unanswered doubts?[cite: 4]

## Tools Used
| Tool | Purpose |
| :--- | :--- |
| **MS Excel 2024** | Data cleaning, transformation, slicers, KPI cards, and dashboard creation |
| **Pivot Tables** | Summarization and multi-dimensional analysis |
| **Excel Charts** | Visual comparisons across teams, trends, and factors |
| **Gemini** | Concept clarification and doubt resolution |
| **Copilot** | Research and documentation support[cite: 4] |

## Workflow
* **Phase 1 — Setup & Cleaning (Steps 1–6):** Problem framing, dataset preparation, Excel Table conversion, duplicate/null cleanup, manager mapping, spelling fixes, and calculated fields (such as pending tasks)[cite: 4].
* **Phase 2 — Analysis & Visualization (Steps 7–8):** Pivot Table analysis across absence groups, teams, performance levels, monthly trends, overtime, and skill gaps; KPI cards and charts[cite: 4].
* **Phase 3 — Dashboard, QA & Reporting (Steps 9–11):** Interactive slicers (employee, team, manager, productivity factor, year), formula/Pivot validation (including using **Sum** rather than **Count** for `unplanned_leave_count`), and final reporting[cite: 4].

## Key Findings
* **Weak leave-to-output link:** Unplanned absences alone show a very low correlation with task completion (`r = -0.003`), indicating attendance is not the sole driver of low output.
* **Operational blockers matter:** Burnout risk, irregular hours, overtime, distractions, and skill gaps/doubts help explain performance drops even among regular attendees[cite: 4].
* **Pivot accuracy matters:** Summarizing `unplanned_leave_count` with **Sum** (and checking filters) prevents counting `Present` (`0`) rows as absences.

## Project Files
* `Employee Attendance vs Productivity Analysis Report.docx` — Full project documentation, methodology, system specs, and future enhancements[cite: 4].
* `Employee Attendance vs Productivity Analysis.docx` — Problem framing and objective summary[cite: 3].
* `Employee Attendance vs Productivity Analysis Using MS Excel.pptx` — 8-slide presentation deck[cite: 1].
* `Employee_Attendance_vs_Productivity_5000_Rows (Repaired).xlsx` — Source data, cleaning notes, Pivot sheets, slicers, and dashboard workbook.

## How to Use
1. Open `Employee_Attendance_vs_Productivity_5000_Rows (Repaired).xlsx` in **MS Excel 2024** (Windows 11, 64-bit recommended)[cite: 4].
2. Verify that `Attendance_Productivity_Data` is refreshed and Pivot Tables use **Sum** for `unplanned_leave_count` with intended `attendance_status` filters active.
3. Navigate to the dashboard/Pivot sheets and use the slicers (employee, team, manager, productivity factor, year) to inspect specific teams or periods[cite: 4].
4. Review the `.pptx` and `.docx` files for slide-by-slide context and future roadmap ideas (Power BI, forecasting, Power Query automation)[cite: 1, 4].

## Author
* Project contributor / analyst — Employee Attendance vs. Productivity Analysis (MS Excel)[cite: 4].
