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

## Pseudocode-first format

- Name headings after tasks or decisions, not concepts or theories.
- In each section, state the trigger and check in one terse bullet, then show the practice in pseudocode. The pseudocode carries the flow; prose states only what it cannot show.
- Keep prose and headings stack-agnostic: name the pattern or decision, not the library. Protocol and format names such as HTTP, SQL, and OpenAPI are fine when they are the contract.
- House pseudocode uses plain `text` fences: `on <event>:` or a task name to start, `←` for assignment, lowercase `snake_case` names, and keywords such as `if`, `else`, `for each`, `return`, `fail`, `await`, `retry`, and `atomically`.
- Indentation defines blocks. Omit imports, types, braces, semicolons, class names, and framework boilerplate.
- Use a package, API, or framework name only when its behavior is the rule being shown.
- Keep each block short: usually 3–8 lines, never a tutorial. Omit setup and unrelated branches; show only the step that matters.
- Procedural command sequences become pseudocode: CI, deploy, rollback, migrations, rollout, tests, and operational checks.
- Keep exact literals only when the literal is the rule: a header, SQL clause, status code, config key, or single command. Those stay 1–3 lines or inline.
- No full workflow YAML, Terraform, Dockerfile, OTel, or JSON dumps. Replace them with pseudocode that shows the decision and order.
- No tutorials or full-app walkthroughs. Replace hostnames, IDs, secrets, and account numbers with placeholders.
- Verify JSON/YAML only when an exact literal block remains. Do not invent thresholds, version behavior, or APIs.

## Style

- Headings plus terse bullets and pseudocode. No prose paragraphs.
- One trigger or rule per bullet; let the following pseudocode carry the detail.
- Lead with the action or tradeoff. Cut staged lead-ins, filler, inflated wording, and decorative formatting.
- Keep files scannable: at most 25 bullets normally, with broad domains capped near 30. Pseudocode blocks do not count toward the cap.
- Use inline code for exact literals. Organize by engineering domain, not by source; no source names, chapter references, or project narration.
- Keep domain files plain Markdown; update `README.md` when adding, renaming, or removing a domain.

## Final pass

- Apply a [Humanizer](https://github.com/blader/humanizer) prose pass to changed notes: plain verbs, active voice, no forced triads, no dash chains, no filler.
- Protect identifiers, inline code, pseudocode blocks, numbers, links, and technical distinctions during the edit.
- Verify heading structure, README links, duplicate rules, block length, and that no source wording was copied.
