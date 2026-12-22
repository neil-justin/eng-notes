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
- `SKIP`: theory, definitions, taxonomy, history, motivation, generic benefits, vendor walkthroughs, exact prices/versions, repetition.
- Rewrite affected sections instead of appending; delete any bullet that does not change an action.

## Practice format

- Name headings after tasks or decisions, not concepts or theories.
- Write each bullet as a procedure: trigger or condition, action, then check or signal. The rule and its verification belong in the same bullet.
- Keep theory only as a short clause that changes the step; cut definitions, history, taxonomy, and generic benefits.
- Use TypeScript for application-code examples. Keep SQL, HTTP, YAML, Bash, and Terraform examples in their native syntax.
- Add a fenced block only when showing the structure is clearer than describing it. There is no snippet quota, and no multi-line example that merely restates a bullet.
- Put exact literals in inline code. Keep snippets short enough to read on one screen, and replace hostnames, IDs, and secrets with placeholders.
- Verify syntax where practical. Do not invent thresholds, version behavior, or APIs.

## Style

- Headings plus terse bullets. No prose paragraphs.
- One procedure per bullet; keep conditions and consequences together only when they form one step.
- Lead with the action or tradeoff. Cut staged lead-ins, filler, inflated wording, and decorative formatting.
- Keep files scannable: at most 25 bullets normally, with broad domains capped near 30. Code blocks do not count toward the cap.
- Organize by engineering domain, not by source. No source names, chapter references, or project narration.
- Keep domain files plain Markdown; update `README.md` when adding, renaming, or removing a domain.

## Final pass

- Apply a [Humanizer](https://github.com/blader/humanizer) prose pass to changed notes: plain verbs, active voice, no forced triads, no dash chains, no filler.
- Protect identifiers, inline code, code blocks, numbers, links, and technical distinctions during the edit.
- Verify heading structure, README links, duplicate rules, and that no source wording was copied.
