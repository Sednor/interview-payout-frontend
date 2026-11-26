# Payout integration task

Build a payout feature that works with two payment providers: a React form and a NestJS `POST /payout` endpoint. The endpoint validates the request, sends it to the selected provider and returns one consistent result, whichever provider handled it. No real money moves.

You may use any tools, including AI assistants. Explain your decisions as you go and show how you verify that the result works.

## Setup

The exercise uses three repositories. This file is in the first two:

- `interview-payout-backend`: NestJS backend (`npm start`, http://localhost:3100)
- `interview-payout-frontend`: React frontend (`npm start`, http://localhost:5173)
- `interview-payout-providers`: the two payment providers. Start them with `docker compose up --build` and don't change anything there.

Provider documentation:

- Provider A: http://localhost:5001/docs
- Provider B: http://localhost:5002/docs

Structure the code however you see fit. You'll be asked to explain your choices.

## Rules

Treat the providers as external third-party services, even though they run on your machine. Work with them only through their documentation, HTTP requests, responses and logs. Don't open the source in `interview-payout-providers` or the container contents, and don't let your AI tools do it either.

## Application API

The types are in `src/payout/payout.contract.ts`, an identical copy in both repositories.

### `POST /payout`

The `x-provider` header selects the provider: `A` or `B`.

Provider A:

```http
POST /payout
x-provider: A
Content-Type: application/json

{
  "amount": "12.34",
  "currency": "USD",
  "reference": "INV-1001",
  "beneficiary": {
    "accountNumber": "50001121",
    "accountName": "John Walker",
    "routingNumber": "026009593"
  }
}
```

Provider B:

```http
POST /payout
x-provider: B
Content-Type: application/json

{
  "amount": "12.34",
  "currency": "EUR",
  "reference": "INV-1002",
  "executionDate": "2026-12-01",
  "beneficiary": {
    "iban": "DE44500105175407324931",
    "name": "Alice Example"
  }
}
```

Amounts are in major currency units: `"12.34"` means 12.34, not cents.

### Validation

| Field | Rule |
|---|---|
| `x-provider` | `A` or `B` |
| `amount` | Decimal string, greater than 0, at most 2 decimal places, at most 1,000,000 |
| `currency` | Provider A: `USD`. Provider B: `EUR`. No currency conversion. |
| `reference` | Required, non-empty |
| `beneficiary.*` | All fields for the selected provider are required and non-empty. Real banking-identifier validation is not required. |
| `executionDate` | Provider B only; a valid date in `YYYY-MM-DD` format |

Reject invalid requests before calling a provider.

### Success: HTTP 200

```json
{ "id": "provider-payout-id", "status": "succeeded", "provider": "A" }
```

`id` is the provider's identifier for the payout. Responses contain only the fields shown in this file.

### Errors

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request is invalid",
    "fieldErrors": { "beneficiary.iban": "Required" }
  }
}
```

| HTTP | `error.code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Invalid body; `fieldErrors` maps field paths to messages |
| 400 | `INVALID_PROVIDER` | `x-provider` missing or unknown |
| 502 | `UPSTREAM_REJECTED` | Provider rejected the payout |
| 502 | `UPSTREAM_UNAVAILABLE` | Provider unreachable or failing |
| 502 | `UPSTREAM_INVALID_RESPONSE` | Provider response could not be understood |
| 504 | `UPSTREAM_TIMEOUT` | Provider did not answer within `UPSTREAM_TIMEOUT_MS` |
| 429 | `UPSTREAM_RATE_LIMITED` | Provider rate limit; `retryAfterSeconds` is a non-negative whole number |

## Frontend

The starter has the page layout, the provider selector and reusable components (`TextField`, `Button`, `ResultArea`). Build the form:

- Show the selected provider's fields and its currency.
- Validate the input and submit it to `POST /payout`.
- Show that a request is in progress, then show the result: success, field errors or a service error.

## Done means

- [ ] Both providers work end to end from the form.
- [ ] Invalid input is rejected without calling a provider.
- [ ] Every provider response and failure maps to the success or error shape above.
- [ ] At least one meaningful backend test and one frontend test.
- [ ] You can explain your design, how you verified it and what you'd do next.
