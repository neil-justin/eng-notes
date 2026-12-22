# API design

## Compatibility & versioning

- Version APIs in the URL path; additive changes stay in the current version, breaking changes get a new version.
- One OpenAPI document per API version; never mix versions in one spec.

## Pagination & idempotency

- Fix a deterministic sort order before slicing pages; cap page size.
- Make retries safe with an idempotency key: store key, body hash, and response; replay the same body and return conflict for a different body.
- Let database constraints, conditional updates, and transactions arbitrate concurrent claims; map constraint violations to `409`.
- Return one error body shape with a stable machine-readable code; never leak stack traces or raw database errors.

## Contracts

- Generate the API description from route and DTO declarations; hand-written docs drift.
- The generator documents declared metadata only; annotate request/response schemas and statuses or clients get a weaker contract.
- The OpenAPI JSON is the contract; interactive UI is only a viewer. Keep API explorers out of production.
- Test the generated contract artifact for paths, statuses, and schemas.
