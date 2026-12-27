---
name: dopa-api-integration
description: Connect software and AI agents to the Dopa clinic platform API. Use when authenticating with Dopa, checking scopes, calling endpoints, handling errors or rate limits, or designing a Dopa integration.
---

# Dopa API Integration

Use this skill when an application or AI agent needs to connect to Dopa. It was written against API version 1.6.

## Source of truth

- Documentation: https://dopa.care/endpoints/api
- Machine-readable schema (methods, scopes, parameters): https://dopa.care/endpoints/api/schema
- Postman collection: https://dopa.care/endpoints/api/postman

`references/endpoints.md` lists the endpoints covered by these skills. If it disagrees with the live schema, the schema wins. Never guess an endpoint, field or scope.

## Connect

The base URL is `https://dopa.care/endpoints/api`. Append the endpoint name:

```bash
curl "https://dopa.care/endpoints/api/ping" -H "X-API-Key: $DOPA_API_KEY"
```

- The clinic issues the credential. It has the form `<key_id>.<secret>`, is shown once, and must be sent whole.
- Send it in the `X-API-Key` header. `Authorization: Bearer <key_id>.<secret>` also works.
- Do not put it in the URL. Keys are header-only by default and reject this with `header_auth_required`.
- Call Dopa from a server. Never ship the credential in browser or mobile code, source control, logs or prompts.
- Each credential belongs to one branch. No request parameter can switch it to another branch.

`ping` needs no scope. It returns the branch, currency, timezone, granted scopes, rate limit and expiry date. Call it first, and compare its `scopes` with what the task needs.

## Requests

- `GET` for reads, `POST` for writes. The wrong method returns `405`.
- Send `POST` parameters as one JSON object with `Content-Type: application/json`, up to 1 MiB.
- Dates are `YYYY-MM-DD`. Appointment times look like `10:00AM`, with no space.
- Mobile numbers may be local (`01000000000`) or international (`+201000000000`). URL-encode the `+` as `%2B` in query strings.
- `doctor_code`, `unit_code` and `item_code` are strings returned by the API. Never build them yourself.

## Responses

Success. `count` appears only when `data` is a list:

```json
{"status": "success", "count": 1, "data": [{"doctor_code": "1-1"}]}
```

Error. `details` is optional:

```json
{"status": "error", "error": {"code": "invalid_params", "message": "...", "details": {"date": "required"}}}
```

Summary endpoints put their figures inside `data`, for example `data.revenue.collected`.

There is no page or offset parameter. When `count` equals the `limit` you sent, rows may be missing: raise `limit` up to its maximum, or split the date range where the endpoint has one. A `limit` above the maximum is lowered silently.

## Errors

| HTTP | Code | What to do |
|---|---|---|
| 400 | `invalid_json` | Send a valid JSON object, not a list |
| 401 | `missing_credentials`, `malformed_credentials`, `invalid_credentials`, `header_auth_required` | Fix the credential or how it is sent |
| 403 | `insufficient_scope` | Ask the clinic to grant the scope in `details.required` |
| 403 | `key_disabled`, `key_revoked`, `key_expired`, `ip_not_allowed`, `subscription_expired` | Stop and tell the clinic; retrying does not help |
| 404 | `unknown_action` | The endpoint name is wrong |
| 404 | `not_found` | The record is not in this branch |
| 405 | `method_not_allowed` | Use the method in `details.expected` |
| 409 | `slot_taken`, `appointment_cancelled`, `service_already_exists` | Read the current state, then ask the user |
| 413 | `payload_too_large` | Send less than 1 MiB |
| 422 | `invalid_params` | Fix the fields named in `details` |
| 429 | `rate_limit_exceeded` | Wait for the `Retry-After` time |
| 500, 503 | `server_error`, `service_unavailable` | Retry reads with backoff; see below for writes |

`X-RateLimit-Limit` and `X-RateLimit-Remaining` report the per-minute limit.

## Writes

1. Confirm the exact change with the user before sending it.
2. Check that the scope is granted.
3. Send the request once.
4. Report success only after `"status": "success"`.

If a write times out, read the current state before sending it again:

- `cancel_appointment` is safe to repeat. `create_patient` does not create a second file for the same mobile number.
- `create_lead` is not: every call adds a lead.
- After `create_appointment`, check `get_patient_appointments` first.

These scopes can be granted but have no endpoints yet: `records:write`, `prescriptions:write`, `diagnoses:write`, `vitals:write`, `lab:write`, `radiology:write`, `billing:write`, `products:write`. Do not offer those actions.

## Privacy

Request only the data the task needs. Keep patient data out of URLs where a `POST` body is available, and out of logs, analytics and public examples.
