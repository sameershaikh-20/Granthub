# GrantHub

Research Grant and Compliance Management System: a proposed system, documented as a case study. This folder holds no application code.

## Problem
A university manages 380 active research grants worth ₹210 crore across 12 funding agencies. PIs track spending in personal spreadsheets, and two grants were partially returned last year after unmonitored Utilization Certificate (UC) deadlines were missed.

## Proposed features
- Grant and budget-head tracking
- Agency-specific expense validation (12 agencies × 6 budget heads = 72 combinations)
- UC draft generation, review and approval
- Warnings at 60, 30, 14 and 3 days, with Dean escalation at 3 days
- Audit trail and Dean dashboard

## Deliverables
| Step | Content | Key point |
|---|---|---|
| 1 | Function Point Analysis | UFP 447, VAF 1.11, AFP 496.17 |
| 2 | Software Requirements Specification | FR-01 to FR-12 and non-functional requirements |
| 3 | System design | Data model and workflows |
| 4 | Test design | Boundary, expense, UC and notification tests |
| 5 | Project plan and risks | 16-week assumption, 12 risks |
| 6 | Metrics | KPIs and monthly Dean review |

## User roles
PI, Grants Office, Finance, Dean, IT/System Administrator. Funding agencies are an external source of rules.

## Files
- `GrantHub_Final_Report_v2.pdf`: full report
- `GrantHub_Viva.pptx`: 5-slide presentation
- `README.md`: this file

## Note
KLOC factors, the schedule, risk ratings and KPI examples are assumptions or illustrations, not university data.
