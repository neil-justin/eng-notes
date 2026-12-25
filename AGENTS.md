# Working rules

Public repo: paraphrase only. No copied book passages, private lesson text, credentials, or personal data.

## Sources and retrieval

- For long sources, extract and index outside the repo, retrieve relevant sections, and check each rule against them.
- Never commit source text, indexes, or source-to-rule maps.
- Verify the edition and applicability first; drop vendor-, version-, and jurisdiction-specific detail unless it changes a decision.

## Adding or changing notes

- `ADD`: a standalone judgment that changes a design, review, or debug decision.
- `MERGE`: fold new material into an existing rule and replace the old wording; do not append near-duplicates.
- `SPLIT`: move a distinct cluster into its own domain when it does not fit an existing file or does not belong with the surrounding rules.
- `SKIP`: theory, definitions, taxonomy, history, motivation, generic benefits, tutorials, exact prices/versions, repetition.
- Rewrite affected sections instead of appending; delete any bullet that does not change an action.
- Keep only judgment-level bullets a developer should recall at a glance: decision triggers, defaults, tradeoffs, failure modes, and contracts.
- Omit derivable rules; keep a short illustrative fragment or command where it helps a developer visualize the bullet.
- Keep a bullet only if an experienced developer could still get the decision wrong without it.
- Preserve existing entries during a format rewrite: carry a rule forward unless it is an exact duplicate, contradicted by another entry, or below the judgment bar.

## Concrete-first format

- Name headings after tasks or decisions, not concepts or theories.
- In each section, state one trigger and one check in a bite-sized bullet, short enough to scan at a glance, then show the practice in a short real fragment. The fragment carries the detail; prose states only what it cannot show.
- Keep prose and headings stack-agnostic: name the pattern or decision, not the library. Protocol and format names such as HTTP, SQL, and OpenAPI are fine when they are the contract.
- Write fragments in the stack the notes are for: TypeScript with Express, Prisma, Zod, Vitest, and the OpenAI SDK, plus React/TSX for frontend notes, Playwright for end-to-end tests, BullMQ for background jobs, and native SQL, HTTP, YAML, HCL, Dockerfile, or shell when the literal shape is the rule.
- Never copy identifiers, table or column names, model names, config keys, environment variables, domain nouns, hostnames, or literal time zones from a consuming project. Use neutral placeholders or generic names.
- When a source project uses a stack outside the declared stack, translate the behavior to the declared stack or leave the bullet prose-only; never paste the source syntax.
- Every code fence must contain real syntax: a runnable fragment, exact config, or literal file content. Never use pseudocode, arrows, or invented flow syntax.
- A fragment must directly demonstrate the immediate bullet's rule. If it covers only a side clause or needs another bullet to make sense, remove it.
- If no real fragment fits the line limit, leave the bullet prose-only. Do not invent helper names, options, or APIs to manufacture a fragment.
- Keep each fragment short: usually 1-4 content lines, at most 5 when a loop, transaction, or config shape needs it. One call, query, header, or guard per block. Omit imports, setup, blank lines, and unrelated branches.
- Prefer an inline literal for a single clause, header, status code, or config key instead of a fenced block.
- Never dump full workflow YAML, Terraform, Dockerfile, OpenTelemetry config, or JSON files; keep only the lines that prove the rule.
- No tutorials or full-app walkthroughs. Replace hostnames, IDs, secrets, and account numbers with placeholders.
- Verify JSON/YAML only when an exact literal block remains. Do not invent thresholds, version behavior, or APIs.

## Style

- Headings plus terse bullets and short fragments. No prose paragraphs.
- One trigger or rule per bite-sized bullet.
- Split multi-rule run-ons joined by `;` or `and` into separate bullets.
- Let the following fragment carry the detail.
- Lead with the action or tradeoff. Cut staged lead-ins, filler, inflated wording, and decorative formatting.
- Keep files scannable.
- Organize by engineering domain, not by source; no source names, chapter references, or project narration.
- Keep domain files plain Markdown; update `README.md` when adding, renaming, or removing a domain.

## Final pass

- Apply a [Humanizer](https://github.com/blader/humanizer) prose pass to changed notes: plain verbs, active voice, no forced triads, no dash chains, no filler.
- Protect identifiers, inline code, code blocks, numbers, links, and technical distinctions during the edit.
- Verify heading structure, README links, duplicate rules, bite-sized bullets, fragment length, bullet-to-fragment alignment, JSON/YAML parsing where present, and that no source wording was copied.
- Run an agnostic pass over the diff: no project name, symbol, config key, domain noun, or foreign-stack syntax from a consuming project survives.
