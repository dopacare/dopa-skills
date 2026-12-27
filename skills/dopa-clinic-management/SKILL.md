---
name: dopa-clinic-management
description: Read a Dopa branch's clinics, doctors, services, schedules and operational summaries, and create or update clinic services and prices.
---

# Dopa Clinic Management

Use this skill for clinic setup data and operational questions.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Endpoints

| Endpoint | Method | Scope | Parameters (* required) |
|---|---|---|---|
| `ping` | GET | Any valid key | None |
| `get_branch_info` | GET | `catalog:read` | None |
| `get_specialties` | GET | `catalog:read` | None |
| `get_doctors` | GET | `catalog:read` | `specialty`, `search`, `limit` (maximum 500) |
| `get_doctor_schedule` | GET | `catalog:read` | `doctor_code`* |
| `get_services` | GET | `catalog:read` | `unit_code`, `search`, `limit` (maximum 1,000) |
| `create_service` | POST | `catalog:write` | `unit_code`*, `name_ar`*, `price`*, `name_en`, `vat` |
| `update_service` | POST | `catalog:write` | `item_code`*, plus at least one of `unit_code`, `name_ar`, `name_en`, `price`, `vat` |
| `get_dashboard_summary` | GET | `analytics:read` | `date_from`, `date_to` |
| `get_booking_summary` | GET | `analytics:read` | `date_from`, `date_to` |
| `get_service_analysis` | GET | `analytics:read` | `date_from`, `date_to`, `search`, `limit` (maximum 500) |

A `unit_code` identifies a clinic (specialty) inside the branch.

## Workflow

1. Call `ping` to see which branch the credential belongs to. A credential covers one branch, so comparing branches needs one credential for each.
2. Use `get_dashboard_summary` for a general "how are we doing" question, and the narrower endpoints for detail.
3. State the date range. With no dates, summaries cover today only.
4. Separate the figures the API returned from your own recommendations.

Dashboard and booking summaries accept up to 92 days per call. No-shows are counted only for days before today, so today's figure is not final.

## Change services

1. Get `unit_code` from `get_specialties` and check `get_services` for an existing match.
2. Confirm the clinic, name, price and VAT with the user. `vat` is a percentage and defaults to 0.
3. Create or update one service per call. Dopa assigns `item_code` and the currency.
4. `409 service_already_exists` means that clinic already has a service with this name.

The API cannot delete services, or change doctors, schedules or clinic settings. Direct those requests to the Dopa application.

## Guardrails

- Never assume a doctor, service or schedule.
- Treat revenue figures as confidential.
