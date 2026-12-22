# Working rules

Public repo: paraphrase only. No copied book passages, private lesson text, credentials, or personal data.

## Sources and retrieval

- For long sources, extract and index outside the repo, retrieve relevant sections, and check each rule against them.
- Never commit source text, indexes, or source-to-rule maps.
- Verify the edition and applicability first; drop vendor-, version-, and jurisdiction-specific detail unless it changes a decision.

## Adding or changing notes

- `ADD`: a standalone judgment that changes a design, review, or debug decision.
- `MERGE`: fold new material into an existing rule and replace the old wording; do not append near-duplicates.
- `SPLIT`: move a distinct cluster into its own domain when it does not fit an existing file or would push that file past its length limit.
- `SKIP`: theory, definitions, taxonomy, history, motivation, generic benefits, tutorials, exact prices/versions, repetition.
- Rewrite affected sections instead of appending; delete any bullet that does not change an action.
- Preserve existing entries during a format rewrite: carry a rule forward unless it is an exact duplicate or contradicted by another entry.

## Hybrid concrete-first format

- Name headings after tasks or decisions, not concepts or theories.
- In each section, state the trigger and check in one terse bullet, then show the practice in a short real fragment. The fragment carries the detail; prose states only what it cannot show.
- Keep prose and headings stack-agnostic: name the pattern or decision, not the library. Protocol and format names such as HTTP, SQL, and OpenAPI are fine when they are the contract.
- Default to concrete fragments in the stack the notes are written for: TypeScript with Express, Prisma, Zod, Vitest, and the OpenAI SDK, plus native SQL, HTTP, YAML, HCL, Dockerfile, or shell when the literal shape is the rule.
- Use pseudocode only for multi-step flows where a concrete API would obscure order or state, such as retries, idempotency, leases, cache invalidation, or rollouts.
- House pseudocode uses plain `text` fences: `on <event>:` or a task name to start, `←` for assignment, lowercase `snake_case` names, and keywords such as `if`, `else`, `for each`, `return`, `fail`, `await`, `retry`, and `atomically`. Indentation defines blocks; omit imports, types, braces, and semicolons.
- Use real framework and library calls; never invent helper names, options, or APIs to shorten a fragment.
- Keep each fragment short: usually 1-4 content lines, at most 5 for a config shape. One call, query, header, or guard per block. Omit imports, setup, blank lines, and unrelated branches.
- Prefer an inline literal for a single clause, header, status code, or config key instead of a fenced block.
- Never dump full workflow YAML, Terraform, Dockerfile, OpenTelemetry config, or JSON files; keep only the lines that prove the rule.
- No tutorials or full-app walkthroughs. Replace hostnames, IDs, secrets, and account numbers with placeholders.
- Verify JSON/YAML only when an exact literal block remains. Do not invent thresholds, version behavior, or APIs.

## Style

- Headings plus terse bullets and short fragments. No prose paragraphs.
- One trigger or rule per bullet; let the following fragment carry the detail.
- Lead with the action or tradeoff. Cut staged lead-ins, filler, inflated wording, and decorative formatting.
- Keep files scannable: at most 25 bullets normally, with broad domains capped near 30. Code blocks do not count toward the cap.
- Organize by engineering domain, not by source; no source names, chapter references, or project narration.
- Keep domain files plain Markdown; update `README.md` when adding, renaming, or removing a domain.

## Final pass

- Apply a [Humanizer](https://github.com/blader/humanizer) prose pass to changed notes: plain verbs, active voice, no forced triads, no dash chains, no filler.
- Protect identifiers, inline code, code blocks, numbers, links, and technical distinctions during the edit.
- Verify heading structure, README links, duplicate rules, fragment length, JSON/YAML parsing where present, and that no source wording was copied.
