# AI / LLM

## Keep tools behind the app

- Keep facts, permissions, and execution in app code; accept AI claims only through validated tool results.
- Validate tool names and arguments server-side before execution; bad calls return error data to the model and never reach the database.
- Bound the tool-call loop with a maximum round count; on exhaustion return a narrower, deterministic fallback that uses the same query and rules.
```ts
for (let round = 0; round < MAX_TOOL_ROUNDS; round++) {
  const reply = await model.next(messages, tools);
  if (!reply.toolCall) return reply.text;
  const result = await runValidatedTool(reply.toolCall); // rejects unknown tools or bad args
  messages.push(reply.message, result.message);
}
return fallbackAnswer();
```
- Signal degraded mode in the response contract, and return the original error when input is outside fallback scope; degrade wording, never facts.
- Give the client an end-to-end resilience budget: request deadline > outbound total > attempt timeout > inner dependency timeout.
- Missing credentials fail closed with a distinct `503`; upstream failures return retryable `503`; client cancellation never counts as an upstream failure.

## Bound model calls and cost

- Cap spend at request, per-caller window, and per-caller day; enforce caps server-side before spending, since prompt and client limits are not controls.
- Meter actual provider usage and apply the cap to the next request; in-flight requests can overshoot by their own bound.
- Run the rate limiter after routing selects endpoint metadata, or it never fires.

## Guard inputs, tools, and outputs

- Treat the system prompt as advisory; enforce permissions in code with a tool allowlist and argument validation.
- Layer guardrails: reject obvious injections before spending, constrain tools, and verify grounding.
- Use input regexes only as cheap filters; prefer false negatives to blocking normal users.
- Require a successful tool result before allowing authoritative claims such as clock times.
- Run evals as offline behavior regression tests: known attacks blocked, normal queries pass, ungrounded outputs rejected.

## Ground retrieval

- Embed documents and queries with the same embedder; return only matches above a distance threshold, and return empty when nothing clears it.
- Store embeddings with their text rows in the database you already run; do not recompute per request.
- Apply the source's access controls, confidentiality, and retention to chunks and embeddings; updates or deletes of the source must update or remove derived index entries.
- Use a vector index as a search aid, not a truth source; keep retrieval read-only behind a tool allowlist.
- Lexical or hash embeddings match overlapping words, not synonyms; keep the embedder swappable and make dimension migrations explicit.
- Do not treat retrieval results as proof for domain facts that require a grounding check.
