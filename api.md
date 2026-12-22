# API design

## Version and evolve

- Put breaking changes under a new URL path version with its own OpenAPI document; keep compatible fields and endpoints in the current version.
- Treat the OpenAPI JSON as the contract and the interactive UI as a viewer only; keep API explorers out of production.

## Paginate, retry, and conflict

- Before slicing pages, fix a deterministic sort order with a unique tiebreaker and cap page size; unstable ordering duplicates or skips rows.
- For retryable mutations, require an `Idempotency-Key`; store the key, body hash, and response, replay the same body, and return `409` for a different body.
```bash
curl -i -X POST https://api.example.com/payments \
  -H 'Idempotency-Key: 4c1f0a9e-2c6e-4b7e-9f6d-2f0f4a1c9b21' \
  -H 'Content-Type: application/json' \
  -d '{"amountCents":4200,"currency":"USD"}'
```
- Let database constraints, conditional updates, and transactions arbitrate concurrent claims; map constraint violations to `409`.
- Return one error body shape with a stable machine-readable code; never leak stack traces or raw database errors.
```json
{
  "code": "payment_conflict",
  "message": "Payment already processed",
  "requestId": "req_01J..."
}
```

## Generate and test the contract

- Generate the OpenAPI description from route and DTO declarations; annotate request and response schemas and statuses, or the generated contract is weaker than the API.
- Test the generated OpenAPI artifact in CI for paths, statuses, and schemas; hand-written docs drift.
