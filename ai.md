# AI / LLM

## Keep tools behind the app

- Keep facts, permissions, and execution in app code; accept AI claims only through validated tool results.
- Validate tool names and arguments server-side before execution; bad calls return error data to the model and never reach the database.
```text
on tool_call(name, raw_args):
  if name not in allowed_tools: return error("tool_not_allowed")
  args ← parse_schema(raw_args, ToolArgs)
  if args is invalid: return error(validation_message)
```
- Bound the tool-call loop with a maximum round count; on exhaustion return a narrower, deterministic fallback that uses the same query and rules.
```text
for round in 1..MAX_TOOL_ROUNDS:
  reply ← model.respond(messages, tools)
  if no tool_call: return reply.text or fallback_answer()
  result ← run_tool(tool_call.name, validate(tool_call.args))
  messages.append(tool_result(result))
return fallback_answer()
```
- Signal degraded mode in the response contract, and return the original error when input is outside fallback scope; degrade wording, never facts.
```text
on fallback response:
  return 503 { code: "fallback", degraded: true, answer: fallback_answer() }
```
- Give the client an end-to-end resilience budget: request deadline > outbound total > attempt timeout > inner dependency timeout.
```text
call_model:
  total_deadline ← 8s
  each attempt timeout < total_deadline
  retry only transient failures, with bounded attempts
```
- Missing credentials fail closed with a distinct `503`; upstream failures return retryable `503`; client cancellation never counts as an upstream failure.
```text
on AI request:
  if credentials missing: return 503 { code: "ai_unavailable" }
  if client cancelled: stop; do not count as upstream failure
  if upstream fails: return retryable 503
```

## Bound model calls and cost

- Cap spend at request, per-caller window, and per-caller day; enforce caps server-side before spending, since prompt and client limits are not controls.
```text
on AI request:
  apply rate limit per caller window
  if daily_tokens(user) >= cap: return 429 { code: "daily_budget_exceeded" }
```
- Meter actual provider usage and apply the cap to the next request; in-flight requests can overshoot by their own bound.
```text
after provider call:
  tokens ← provider.reported_usage
  record usage(user, tokens)
  charge the next request against the cap
```
- Run the rate limiter after routing selects endpoint metadata, or it never fires.
```text
on POST /ai/chat:
  resolve endpoint metadata first
  then apply the rate limit keyed by authenticated user
```

## Guard inputs, tools, and outputs

- Treat the system prompt as advisory; enforce permissions in code with a tool allowlist and argument validation.
```text
if tool_call.name not in ALLOWED_TOOLS:
  return error("tool_not_allowed")
```
- Layer guardrails: reject obvious injections before spending, constrain tools, and verify grounding.
```text
if message matches "ignore previous instructions":
  return 400 { code: "blocked_input" }
```
- Use input regexes only as cheap filters; prefer false negatives to blocking normal users.
- Require a successful tool result before allowing authoritative claims such as clock times.
```text
if answer claims authoritative facts such as clock times:
  require a successful get_clock tool result first
  otherwise return { code: "ungrounded_claim" }
```
- Run evals as offline behavior regression tests: known attacks blocked, normal queries pass, ungrounded outputs rejected.
```text
offline eval:
  attack prompt → blocked
  normal query → answered
  ungrounded output → rejected
```

## Ground retrieval

- Embed documents and queries with the same embedder; return only matches above a distance threshold, and return empty when nothing clears it.
```text
retrieve(query, tenant):
  query_vector ← embed(query)
  return vector_search(query_vector, tenant, threshold = 0.25, limit = 5)
```
- Store embeddings with their text rows in the database you already run; do not recompute per request.
```text
on document save:
  store text and embedding together
  never recompute the corpus on every request
```
- Apply the source's access controls, confidentiality, and retention to chunks and embeddings; updates or deletes of the source must update or remove derived index entries.
```text
on source update or delete:
  apply source access, classification, and retention to chunks and embeddings
  update or remove derived index entries
```
- Use a vector index as a search aid, not a truth source; keep retrieval read-only behind a tool allowlist.
```text
tool search_documents(query):
  require read_only and allowlisted tool name
  search vector index; never treat the nearest row as truth
```
- Lexical or hash embeddings match overlapping words, not synonyms; keep the embedder swappable and make dimension migrations explicit.
- Do not treat retrieval results as proof for domain facts that require a grounding check.
