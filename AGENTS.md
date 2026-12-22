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

## Code-first format

- Name headings after tasks or decisions, not concepts or theories.
- In each section, state the trigger and check in one terse bullet, then show the practice in real code. The code carries the procedure; prose states only what the code cannot show.
- Aim for at least 60% fenced code in each domain file. If a section has only prose, add the concrete snippet or delete the section.
- Use TypeScript with Express, Prisma, Zod, Vitest, and the OpenAI SDK for application examples. Use PostgreSQL SQL, HTTP, YAML, Bash, Dockerfiles, and Terraform/AWS/GitHub Actions natively where those are the subject.
- Fragments are expected: omit imports, setup, and unrelated boilerplate; show the few calls that make the practice real and the branch that matters.
- Do not invent helpers or APIs. Call real framework or library methods, or define the helper in the snippet.
- No tutorials or full-app walkthroughs. Replace hostnames, IDs, secrets, and account numbers with placeholders.
- Keep prose and headings stack-agnostic: name the pattern or decision, not the library. Protocol and format names such as HTTP, SQL, and OpenAPI are fine when they are the contract. Put concrete framework names in code blocks.
- Keep snippets short: usually 3-10 lines, with a longer block only when a config or Dockerfile needs the structure to make sense.
- Verify TypeScript syntax where practical. JSON and YAML must parse; do not invent thresholds, version behavior, or package APIs.

## Style

- Headings plus terse bullets and code. No prose paragraphs.
- One trigger or rule per bullet; let the following code carry the detail.
- Lead with the action or tradeoff. Cut staged lead-ins, filler, inflated wording, and decorative formatting.
- Keep files scannable: at most 25 bullets normally, with broad domains capped near 30. Code blocks do not count toward the cap.
- Use inline code for exact literals. Organize by engineering domain, not by source; no source names, chapter references, or project narration.
- Keep domain files plain Markdown; update `README.md` when adding, renaming, or removing a domain.

## Final pass

- Apply a [Humanizer](https://github.com/blader/humanizer) prose pass to changed notes: plain verbs, active voice, no forced triads, no dash chains, no filler.
- Protect identifiers, inline code, code blocks, numbers, links, and technical distinctions during the edit.
- Verify heading structure, README links, duplicate rules, code syntax, and that no source wording was copied.
