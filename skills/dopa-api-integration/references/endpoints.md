# Dopa API endpoints

Endpoints covered by these skills, from API version 1.6. The live schema is authoritative: https://dopa.care/endpoints/api/schema

`*` marks a required parameter. `†` means the request needs `mobile` or `id_mr`. Limits are shown as default/maximum.

## System

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `ping` | GET | Any valid key | None |

## Reference data

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_branch_info` | GET | `catalog:read` | None |
| `get_specialties` | GET | `catalog:read` | None |
| `get_doctors` | GET | `catalog:read` | `specialty`, `search`, `limit` (100/500) |
| `get_services` | GET | `catalog:read` | `unit_code`, `search`, `limit` (200/1000) |
| `create_service` | POST | `catalog:write` | `unit_code`*, `name_ar`*, `name_en`, `price`*, `vat` |
| `update_service` | POST | `catalog:write` | `item_code`*, `unit_code`, `name_ar`, `name_en`, `price`, `vat` |
| `get_insurance_list` | GET | `catalog:read` | None |
| `get_doctor_schedule` | GET | `catalog:read` | `doctor_code`* |

## Analytics

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_service_analysis` | GET | `analytics:read` | `date_from`, `date_to`, `search`, `limit` (100/500) |
| `get_revenue_summary` | GET | `analytics:read` | `date_from`, `date_to` |
| `get_billing_summary` | GET | `analytics:read` | `date_from`, `date_to` |
| `get_branch_statistics` | GET | `analytics:read` | `date_from`, `date_to`, `limit` (100/500) |
| `get_booking_summary` | GET | `analytics:read` | `date_from`, `date_to` |
| `get_dashboard_summary` | GET | `analytics:read` | `date_from`, `date_to` |

## Patients

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_patient` | GET | `patients:read` | `mobile`†, `id_mr`† |
| `create_patient` | POST | `patients:write` | `name`*, `phone`*, `gender` (`Male`, `Female`), `birthday`, `email`, `city`, `address`, `nationality`, `id_no` |
| `update_patient` | POST | `patients:write` | `mobile`†, `id_mr`†, `email`, `city`, `address`, `nationality`, `birthday`, `gender` (`Male`, `Female`) |
| `get_patient_appointments` | GET | `patients:read` | `mobile`*, `scope` (`all`, `upcoming`, `past`), `limit` (20/100) |

## Appointments

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_slots` | GET | `appointments:read` | `doctor_code`*, `date` |
| `create_appointment` | POST | `appointments:write` | `doctor_code`*, `date`*, `time_slot`*, `phone`*, `patient_name`* |
| `get_appointment` | GET | `appointments:read` | `appointment_hash`* |
| `reschedule_appointment` | POST | `appointments:write` | `appointment_hash`*, `date`*, `time_slot`* |
| `cancel_appointment` | POST | `appointments:write` | `appointment_hash`*, `reason` |
| `get_schedule` | GET | `appointments:read` | `date_from`, `date_to`, `doctor_code`, `specialty`, `status` (`active`, `all`, `cancelled`), `limit` (200/1000) |
| `confirm_appointment` | POST | `appointments:write` | `appointment_hash`* |

## Clinical records

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_medical_profile` | GET | `records:read` | `mobile`†, `id_mr`† |
| `get_patient_records` | GET | `records:read` | `mobile`†, `id_mr`†, `limit` (50/200) |
| `get_prescriptions` | GET | `prescriptions:read` | `mobile`†, `id_mr`†, `status` (`active`, `stopped`, `all`), `limit` (50/200) |
| `get_diagnoses` | GET | `diagnoses:read` | `mobile`†, `id_mr`†, `limit` (50/200) |
| `search_diagnoses` | GET | `diagnoses:read` | `query`*, `specialty`, `limit` (30/100) |
| `get_vitals` | GET | `vitals:read` | `mobile`†, `id_mr`†, `date_from`, `date_to`, `limit` (50/200) |

## Lab and radiology

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_lab_orders` | GET | `lab:read` | `mobile`†, `id_mr`†, `date_from`, `date_to`, `limit` (50/200) |
| `get_lab_results` | GET | `lab:read` | `order_no`* |
| `get_radiology_orders` | GET | `radiology:read` | `mobile`†, `id_mr`†, `date_from`, `date_to`, `limit` (50/200) |

## Billing and products

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_branch_invoices` | GET | `billing:read` | `date_from`, `date_to`, `limit` (100/500) |
| `get_inventory_summary` | GET | `products:read` | `low_stock_threshold` (5/100), `limit` (20/100) |
| `get_invoices` | GET | `billing:read` | `mobile`†, `id_mr`†, `date_from`, `date_to`, `limit` (50/200) |
| `get_patient_balance` | GET | `billing:read` | `mobile`†, `id_mr`† |
| `get_products` | GET | `products:read` | `search`, `in_stock` (`all`, `yes`), `limit` (100/500) |

## Leads

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `create_lead` | POST | `leads:write` | `name`*, `phone`*, `service`, `doctor`, `booking_date`, `booking_time`, `email`, `city`, `notes`, `lead_source` |
| `get_leads` | GET | `leads:read` | `stage`, `source`, `date_from`, `date_to`, `phone`, `limit` (50/500) |
| `update_lead` | POST | `leads:write` | `lead_id`*, `stage`, `status`, `notes`, `assigned_to`, `followup_date` |
