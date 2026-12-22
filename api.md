# API design

## Version, validate, and publish contracts

- Put breaking changes under a new path version with its own OpenAPI document, and validate request bodies with a schema before the handler.
```text
on POST /v2/payments:
  body ← validate(request.body, CreatePayment)
  if body is invalid: return 400 { code: "invalid_request" }
  pass body to payment service
```
- Generate the API description from route and DTO declarations; annotate request and response schemas and statuses, or the generated contract is weaker than the API.
- Serve one OpenAPI JSON file per version as the contract; keep interactive explorers out of production.
```text
on GET /openapi/v2.json:
  return the generated v2 contract
```
- Test the generated contract in CI for paths, statuses, and schemas; hand-written contract docs drift.
```text
test generated v2 contract:
  assert paths["/payments"].post.responses includes 201
```

## Idempotent mutations

- Require `Idempotency-Key` on retryable writes; replay the stored response for the same body hash and return `409` for a different body.
```text
on POST /payments:
  key ← header "Idempotency-Key", or fail 400
  prior ← idempotency.get(key)
  if prior and prior.fingerprint = hash(body): return prior.response
  if prior: return 409 conflict
  atomically: create payment, then store key, fingerprint, and response
  return 201 { id: payment.id }
```
- Test the replay and conflict paths as well as the first response.
```text
send same key and body twice, then same key with changed body:
  expect statuses [201, 201, 409]
  expect second body = first body
```

## Paginate and map errors

- Sort by a unique tiebreaker, cap `limit`, and use cursor pagination with `take: limit + 1`.
```text
on GET /payments?cursor&limit:
  limit ← min(limit or 50, 100)
  rows ← fetch limit + 1 rows after cursor, ordered by id
  next_cursor ← id of row limit if another row exists
```
- Let database constraints and conditional updates arbitrate concurrent claims; map constraint violations to `409`.
```text
on concurrent claim:
  rely on the unique constraint
  if constraint violation: return 409 conflict
```
- Return one error body shape with a stable machine-readable code; never leak stack traces or raw database errors.
```text
on any failure:
  return { code: stable_error_code, requestId }
  never include stack traces or raw database errors
```
