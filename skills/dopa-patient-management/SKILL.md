---
name: dopa-patient-management
description: Look up, register and update patient contact details, and review a patient's appointments, through the Dopa API.
---

# Dopa Patient Management

Use this skill for administrative patient workflows. For medical data, use `dopa-clinical-records`.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Endpoints

| Endpoint | Method | Scope | Parameters (* required) |
|---|---|---|---|
| `get_patient` | GET | `patients:read` | `mobile` or `id_mr` |
| `get_patient_appointments` | GET | `patients:read` | `mobile`*, `scope` (`all`, `upcoming`, `past`), `limit` |
| `create_patient` | POST | `patients:write` | `name`*, `phone`*, `gender`, `birthday`, `email`, `city`, `address`, `nationality`, `id_no` |
| `update_patient` | POST | `patients:write` | `mobile` or `id_mr`, plus at least one of `email`, `city`, `address`, `nationality`, `birthday`, `gender` |

`gender` is `Male` or `Female`. `id_mr` is the medical record number that patients and staff see. `patient_id` is internal; do not display it.

## Look up

1. Prefer `id_mr` when you have it. If both are sent, `mobile` is used.
2. `get_patient` returns one file, even when several patients share the mobile number. Compare the name before continuing.
3. `404 not_found` means the branch has no such patient. It is not a system failure.

There is no search by name.

## Register

1. Look the patient up first.
2. Confirm the details with the user, then call `create_patient`.
3. Check `created` in the response. `true` is a new file. `false` means the mobile number already had a file: that file was returned and none of your details were saved.

If `created` is `false` and the name differs, it may be a relative. Ask the clinic to register the patient in Dopa.

You do not need to register a patient before booking; `create_appointment` does it for an unknown number.

## Update

Confirm the exact changes first, and identify the patient by `id_mr` so that the right file is changed. Only the fields you send are changed, and empty values are ignored, so a field cannot be cleared. Names, mobile numbers and insurance can only be changed inside Dopa.

## Privacy

- Retrieve only the fields needed for the task.
- Never put real names, phone numbers or record numbers in public examples.
- Do not send patient data to unrelated third-party services.
