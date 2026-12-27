---
name: dopa-clinic-finance
description: Read invoices, patient balances, collections, revenue, expenses and net income for a clinic through the Dopa API. Read-only.
---

# Dopa Clinic Finance

Use this skill for financial reporting. Every endpoint is read-only.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Choose the endpoint

| Question | Endpoint | Scope | Parameters |
|---|---|---|---|
| Totals that match the Billing page, with expenses and net income | `get_billing_summary` | `analytics:read` | `date_from`, `date_to` |
| Collections, payment methods and change from the previous period | `get_revenue_summary` | `analytics:read` | `date_from`, `date_to` |
| Revenue and bookings together | `get_dashboard_summary` | `analytics:read` | `date_from`, `date_to` |
| Revenue by service | `get_service_analysis` | `analytics:read` | `date_from`, `date_to`, `search`, `limit` |
| Daily branch statistics | `get_branch_statistics` | `analytics:read` | `date_from`, `date_to`, `limit` |
| Branch invoice list | `get_branch_invoices` | `billing:read` | `date_from`, `date_to`, `limit` |
| One patient's invoices | `get_invoices` | `billing:read` | `mobile` or `id_mr`, `date_from`, `date_to`, `limit` |
| What one patient owes | `get_patient_balance` | `billing:read` | `mobile` or `id_mr` |

All use `GET`.

## Workflow

1. Confirm the reporting period. With no dates, the billing, revenue and dashboard summaries cover today only.
2. Pick one endpoint for each figure and name it in the report.
3. State the period and currency.
4. Explain missing data instead of estimating it.

## Reading the figures

- `get_billing_summary` and `get_revenue_summary` calculate revenue differently. Their totals can differ, so never mix or add them.
- Keep gross, collected and outstanding amounts separate.
- The billing, revenue and dashboard summaries accept up to 92 days per call. For longer periods, add up ranges that do not overlap.
- `change_percent` is `null` when the previous period collected nothing. Do not report it as 0%.
- `get_branch_invoices` returns up to 500 rows and `get_invoices` up to 200. Do not total a list that may be cut off; use a summary.
- In `get_invoices`, `direction` separates money due to the clinic (`receivable`) from money it pays out (`payable`).
- Amounts are strings with two decimals. Use decimal arithmetic.

## Limits

The API cannot create, edit, void or refund invoices, or register payments. Direct those requests to the Dopa application, and never say that a payment was recorded.

Financial data is confidential. Before sharing a patient's balance, check that the person is authorized. Relatives can share a mobile number, so prefer `id_mr`.
