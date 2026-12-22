# AI / LLM

## Tool boundary

- The app owns facts, permissions, and execution; anything that must be true crosses the boundary as a validated tool result.
- The system prompt is advisory: enforce permissions in code with a tool allowlist and server-side validation, and return error data to the model for bad calls.
- Bound the tool-call loop with a max round count; on exhaustion return a narrower, deterministic fallback using the same query and rules. Degrade wording, never facts.
- Give the client an end-to-end resilience budget: request deadline > outbound total > attempt timeout > inner dependency timeout.
- Missing credentials fail closed with a distinct `503`; upstream failures return retryable `503`; client cancellation never counts as an upstream failure.
- Signal degraded mode in the response contract, and return the original error when input is outside fallback scope.

## Cost & abuse

- Cap spend at request, per-caller window, and per-caller day; enforce caps server-side before spending, since prompt and client limits are not controls.
- Meter actual provider usage and apply the cap to the next request; in-flight requests can overshoot by their own bound.
- Run the rate limiter after routing selects endpoint metadata, or it never fires.

## Guardrails & evals

- Use layered guardrails: reject obvious injections before spending, constrain tools, and verify grounding.
- Treat input regexes as cheap filters only; prefer false negatives to blocking normal users.
- Require a successful tool result before allowing authoritative claims such as clock times.
- Evals are behavior regression tests: known attacks blocked, normal queries pass, ungrounded outputs rejected; run them deterministically offline.

## Retrieval / RAG

- Embed documents and queries with the same embedder; return only matches above a distance threshold, and return empty when nothing clears it.
- Store embeddings with their text rows in the database you already run; do not recompute per request.
- Apply the source's access controls, confidentiality, and retention to chunks and embeddings; updates or deletes of the source must update or remove derived index entries.
- A vector index is a search aid, not a truth source; keep retrieval read-only behind a tool allowlist.
- Lexical or hash embeddings match overlapping words, not synonyms; keep the embedder swappable and make dimension migrations explicit.
- Retrieval results do not satisfy grounding checks meant for domain facts.
