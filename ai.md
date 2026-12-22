# AI / LLM

## Tool boundary

- Model owns language; app owns facts, permissions, and execution.
- Anything that must be true crosses the boundary as a validated tool result.
- Validate tool name and args server-side both ways; bad tool/args return error data to model and never reach the DB.
- Bound the tool-call loop with a max round count and return a fallback sentence when exhausted.
- Give the LLM client its own resilience budget: request deadline > outbound total > attempt timeout > inner dependency timeout.
- Missing credentials fail closed with a distinct `503`; upstream failures map to retryable `503`; never treat client cancellation as upstream failure.
- A fallback answers what the caller gets after giving up: narrower than primary, deterministic input shape, same query and rules. Degrade wording, never facts.
- Return the original error when input is outside fallback scope; signal degraded mode in the response contract.

## Cost & abuse

- Control AI cost at three scopes: per request (input/output tokens, tool rounds), per caller per window (rate limit), per caller per day (token budget).
- Enforce caps server-side before spending; limits in prompts or clients are not controls.
- Count actual provider usage and apply the cap to the next request; in-flight requests can overshoot by their own bound.
- Rate limiter must run after routing selects endpoint metadata, or it silently never fires.
- Client IP and forwarded headers are spoofable identity; in-memory counters reset on deploy and multiply across replicas.

## Guardrails & evals

- System prompt is advisory, not a security boundary; enforce permissions in code via tool allowlist and argument validation.
- Layer deterministic guardrails: reject obvious injections before spending, constrain tools, verify output grounding.
- Input regexes are a cheap filter, not proof; prefer false negatives over blocking normal users.
- Grounding checks require a successful tool result before allowing authoritative claims such as clock times.
- Evals are behavior regression tests: known attacks blocked, normal queries pass, ungrounded outputs rejected; run deterministically offline.

## Retrieval / RAG

- Embed documents, embed the question with the same embedder, retrieve nearest vectors above threshold, pass retrieved text as a tool result.
- Store embeddings with their text rows in the database you already run; do not recompute per request.
- A vector index is a search aid, not a truth source; retrieval stays read-only behind a tool allowlist.
- Use a distance threshold and let no match return empty so the model can decline instead of using an irrelevant nearest row.
- Lexical or hash embeddings match overlapping words, not synonyms; keep the embedder swappable and dimension migration explicit.
- Retrieval results do not satisfy grounding checks meant for domain facts.
