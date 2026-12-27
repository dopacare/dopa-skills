---
name: dopa-appointments
description: Find availability and book, confirm, reschedule, cancel or review clinic appointments through the Dopa API.
---

# Dopa Appointments

Use this skill for appointment workflows.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Endpoints

| Endpoint | Method | Scope | Parameters (* required) |
|---|---|---|---|
| `get_doctors` | GET | `catalog:read` | `specialty`, `search`, `limit` |
| `get_doctor_schedule` | GET | `catalog:read` | `doctor_code`* |
| `get_slots` | GET | `appointments:read` | `doctor_code`*, `date` (default today) |
| `get_schedule` | GET | `appointments:read` | `date_from`, `date_to`, `doctor_code`, `specialty`, `status`, `limit` |
| `get_appointment` | GET | `appointments:read` | `appointment_hash`* |
| `get_patient_appointments` | GET | `patients:read` | `mobile`*, `scope` (`all`, `upcoming`, `past`), `limit` |
| `create_appointment` | POST | `appointments:write` | `doctor_code`*, `date`*, `time_slot`*, `phone`*, `patient_name`* |
| `confirm_appointment` | POST | `appointments:write` | `appointment_hash`* |
| `reschedule_appointment` | POST | `appointments:write` | `appointment_hash`*, `date`*, `time_slot`* |
| `cancel_appointment` | POST | `appointments:write` | `appointment_hash`*, `reason` |

## Book

1. Find the doctor with `get_doctors`. To filter by clinic, pass a `unit_code` from `get_specialties` as `specialty`.
2. Read `available_slots` from `get_slots` for the requested date.
3. Offer only those slots. The weekly schedule shows working hours, not free time.
4. Confirm the patient name, mobile number, doctor, date and time with the user.
5. Call `create_appointment`, with `time_slot` exactly as `get_slots` returned it.
6. Save `appointment_hash`. Rescheduling and cancelling both need it.
7. Report `appointment_status`: `Approved` is confirmed, `PendingApproval` is waiting for the clinic.

```bash
curl -X POST "https://dopa.care/endpoints/api/create_appointment" \
  -H "X-API-Key: $DOPA_API_KEY" -H "Content-Type: application/json" \
  -d '{"doctor_code":"1-1","date":"2027-02-10","time_slot":"10:00AM","phone":"01000000000","patient_name":"Test Patient"}'
```

Booking has no field for a service, price or notes.

### Patient matching

An unknown mobile number gets a new patient file automatically. A known number is booked on the existing file with that number, even if `patient_name` is different.

Families often share a number. If you hold `patients:read`, call `get_patient` first and compare the name. If it is a different person, stop and ask the clinic to register them and book in Dopa.

## Change or cancel

1. Get the `appointment_hash` from your own records or `get_patient_appointments`.
2. Read the appointment again with `get_appointment`, and confirm the change with the user.
3. To reschedule, choose a new time from `get_slots`. The doctor stays the same.
4. Call the endpoint and report its result.

Cancelling keeps the record and can be repeated safely. A cancelled appointment cannot be rescheduled; make a new booking. Use `confirm_appointment` only when authorized clinic staff approve a pending booking.

## Common failures

- `409 slot_taken`: someone booked the slot. Read `get_slots` again and offer another time.
- `422 invalid_params` on `time_slot`: the time is not a free slot for this doctor.
- `409 appointment_cancelled`: the appointment was already cancelled.
- `400 booking_failed` or `400 reschedule_failed`: read `message`; for example, the time has already passed.

## Calendar sync

`get_schedule` accepts up to 92 days per call and 1,000 rows. `status` defaults to `active`, which leaves out cancelled appointments; use `all` to detect cancellations.

## Safety

Never invent availability. `get_schedule` and `get_appointment` return patient names and mobile numbers, so do not show one patient's booking to another.
