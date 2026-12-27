---
name: dopa-digital-employees
description: Plan, configure and evaluate Dopa AI Employees (digital employees) inside the Dopa application, including their roles, tasks, schedules, reports and approvals.
---

# Dopa Digital Employees

Use this skill to help a clinic plan its Dopa AI Employees. They review the clinic's own data on a schedule and write reports.

They are set up and run inside the Dopa application. **The Dopa API has no endpoints for them**, so do not claim to have created, scheduled or run one. Give the user settings to enter in Dopa. Product page: https://dopa.care/clinic_workforce

## Roles

| Role | Reviews |
|---|---|
| Accountant | Revenue, collections, expenses, doctor dues and receivables |
| Tax accountant | Recorded sales and purchase VAT, and returns |
| Collections officer | Outstanding invoices, insurance balances and collections |
| Insurance officer | Unclaimed services, pending claims and rejections |
| Contracts officer | Agreement expiry, policy dates and price references |
| Reception coordinator | Appointment statuses, pending bookings and cancellations |
| Operations manager | Appointments, no-shows, cancellations and staffing records |
| Service quality officer | Appointment records, attendance exceptions and follow-up |
| Medical director | Doctor activity, patient ratings and department performance |
| Marketing officer | Lead stages, sources and overdue follow-ups |
| Human resources | Attendance, lateness, overtime, leave and saved payroll |
| Inventory officer | Low stock, shortages and batch expiry |
| Procurement officer | Purchasing needs and recorded purchase totals |

## Plan an employee

1. Start from one problem the clinic wants to catch, such as invoices unpaid for 90 days.
2. Choose the role that reviews that data.
3. Choose a few tasks. For each one, write down the time window, what counts as a problem, and who reads the report.
4. Choose a schedule that matches how often someone will act on the result.
5. Name the person who approves any document the employee prepares.

AI Employees use Dopa AI credits, which are a separate add-on. More tasks and more frequent runs use more credits.

## Write good instructions

- Name the exact records and period to review.
- Ask for amounts by currency, and never combine currencies.
- Ask the employee to say when data is missing instead of estimating it.
- Limit the output: "list the five oldest invoices" is better than "analyze collections".
- Leave out patient names unless the reader needs them to act.

## Approvals

Reports and suggestions are advice. A responsible person reviews prepared documents, such as purchase requests, before they take effect. Do not describe an approval step as optional.

## Evaluate

Judge an employee by problems found, suggestions acted on, false alarms and missed issues, not by the number of runs. Remove tasks whose reports nobody uses. Do not claim time or money saved without a measurement.

## Build a custom report with the API

If the user wants an outside tool to produce a similar report, use the read endpoints in `dopa-clinic-finance`, `dopa-clinic-management`, `dopa-leads` or `dopa-inventory`. That is a separate integration, not a Dopa AI Employee.
