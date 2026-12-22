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
- `SKIP`: theory, definitions, taxonomy, history, motivation, generic benefits, tool recipes, exact prices/versions/commands, repetition.
- Rewrite affected sections instead of appending; delete any bullet that does not change an action.

## Style

- Headings plus terse bullets. No prose paragraphs.
- One rule per bullet; keep conditions and consequences together only when they form one decision.
- Lead with the action or tradeoff. Cut staged lead-ins, filler, inflated wording, and decorative formatting.
- Use inline code for exact headers, flags, status codes, commands, and field names; use a fenced block only when code shape is the rule.
- Keep files scannable: typically no more than 25 bullets, with broad domains capped near 30. Split or prune when a file exceeds that.
- Organize by engineering domain, not by source. No source names, chapter references, or project narration.
- Keep domain files plain Markdown; update `README.md` when adding, renaming, or removing a domain.

## Final pass

- Apply a [Humanizer](https://github.com/blader/humanizer) prose pass to changed notes: plain verbs, active voice, no forced triads, no dash chains, no filler.
- Protect identifiers, inline code, numbers, links, and technical distinctions during the edit.
- Verify heading structure, README links, duplicate rules, and that no source wording was copied.
