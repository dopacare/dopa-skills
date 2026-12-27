---
name: dopa-leads
description: Register, read and update clinic CRM leads through the Dopa API. Use for contact forms, ad campaigns, lead follow-up and lead reporting.
---

# Dopa Leads

Use this skill for people who asked about a clinic and have not booked yet.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Endpoints

| Endpoint | Method | Scope | Parameters (* required) |
|---|---|---|---|
| `create_lead` | POST | `leads:write` | `name`*, `phone`*, `service`, `doctor`, `booking_date`, `booking_time` (`HH:MM`), `email`, `city`, `notes`, `lead_source` |
| `get_leads` | GET | `leads:read` | `stage`, `source`, `date_from`, `date_to`, `phone`, `limit` (default 50, maximum 500) |
| `update_lead` | POST | `leads:write` | `lead_id`*, plus at least one of `stage`, `status`, `notes`, `assigned_to`, `followup_date` |

## Register

1. Check `get_leads` with `phone`. `create_lead` does not detect duplicates, so repeating it adds a second lead.
2. Set `lead_source` to the real channel, such as `Website` or `Instagram`. It defaults to `API`.
3. Save the returned `lead_id`.

`service` and `doctor` are free text here, not codes. `booking_date` is a preference only: a lead does not reserve a slot. To book, use `dopa-appointments`.

## Follow up

- Read the stages the clinic already uses with `get_leads`, and reuse the exact text. `New`, `Contacted` and `Converted` are common examples.
- `notes` replaces the existing notes. To add to them, read the lead first and send the old text with the new, within 255 characters.
- Confirm with the user before changing the stage, the owner or the follow-up date.

## Privacy

Leads contain names and phone numbers. Receive form submissions on your server and send them to Dopa from there, so that the credential never reaches the visitor's browser. The API does not send messages to leads.
