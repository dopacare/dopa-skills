---
name: dopa-clinical-records
description: Read a patient's medical profile, records, prescriptions, diagnoses, vital signs, lab results and radiology reports through the Dopa API. Read-only.
---

# Dopa Clinical Records

Use this skill to show or summarize recorded clinical data for authorized users. Every endpoint is read-only.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Endpoints

All use `GET`. "Patient" means `mobile` or `id_mr`.

| Endpoint | Scope | Parameters (* required) |
|---|---|---|
| `get_medical_profile` | `records:read` | Patient* |
| `get_patient_records` | `records:read` | Patient*, `limit` |
| `get_prescriptions` | `prescriptions:read` | Patient*, `status` (`active`, `stopped`, `all`), `limit` |
| `get_diagnoses` | `diagnoses:read` | Patient*, `limit` |
| `search_diagnoses` | `diagnoses:read` | `query`* (2+ characters), `specialty`, `limit` |
| `get_vitals` | `vitals:read` | Patient*, `date_from`, `date_to`, `limit` |
| `get_lab_orders` | `lab:read` | Patient*, `date_from`, `date_to`, `limit` |
| `get_lab_results` | `lab:read` | `order_no`* |
| `get_radiology_orders` | `radiology:read` | Patient*, `date_from`, `date_to`, `limit` |

`limit` defaults to 50 (maximum 200), except `search_diagnoses`, which defaults to 30 (maximum 100).

## Workflow

1. Confirm that the user is allowed to see this patient's clinical data.
2. Prefer `id_mr`. Relatives can share a mobile number, and a lookup by mobile returns only one of them.
3. Call only the endpoint the question needs.
4. Give the date of every reading, result or diagnosis you report.

## Reading the data

- **Medical profile:** `has_profile: false` means nothing has been recorded. It does not mean "no allergies" or "no conditions".
- **Records:** entries the clinic has hidden are not returned, so do not describe the list as complete.
- **Prescriptions:** only active ones are returned by default. Use `status=all` for history.
- **Lab results:** take `order_no` from `get_lab_orders`. `404` means no detailed results are recorded for that order.
- **Lab flags:** `low`, `normal` and `high` compare the number with the recorded range. `unknown` means no comparison was possible; do not read it as normal. `critical` marks a result the lab recorded with an alert.
- **Radiology:** the report text is in `report`. An empty report is not a normal finding.
- **ICD search:** `search_diagnoses` searches a reference list, not patient data.

## Limits

- Do not diagnose, prescribe, or change a treatment. Present recorded facts and leave the judgment to the clinician.
- The API cannot write clinical data. Never say that a note, prescription or result was saved.
- Do not send clinical data to third-party services, or keep it in logs.
