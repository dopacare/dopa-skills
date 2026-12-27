---
name: dopa-insurance
description: Read the insurance companies a clinic accepts and a patient's recorded insurer through the Dopa API, and explain which insurance workflows the API does not support.
---

# Dopa Insurance

Use this skill for insurance questions about a clinic on Dopa. The API covers a small, read-only part of insurance.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## What the API provides

| Need | Endpoint | Scope | Where to look |
|---|---|---|---|
| Insurance companies the branch accepts | `get_insurance_list` | `catalog:read` | `name`, `name_en` (up to 200 companies) |
| A patient's recorded insurer | `get_patient` | `patients:read` | `insurance`; `Cash Patient` means no insurer |

Both use `GET`.

## What the API does not provide

- Eligibility or coverage checks.
- Pre-authorization requests or their status.
- Claim submission, claim status, rejections or insurer payments.
- Contracts, price lists, or patient share amounts.
- Setting or changing a patient's insurer.

Dopa handles insurance contracts, approvals and claims inside the application. Direct those requests there: https://dopa.care/clinic-insurance

## Workflow

1. Identify the exact request, and check it against the two lists above.
2. If it is supported, read the data and report it.
3. If it is not, say so plainly. Never simulate a submission or invent a status.

## Limits

- A company on the list does not mean that a specific patient, plan or service is covered. Tell the user to confirm with the clinic or the insurer.
- An insurer named on a patient's file does not prove that the policy is active.
