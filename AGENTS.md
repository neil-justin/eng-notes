# Eng-notes rules

This repo is engineering notes only. Never put learning state, scores, or progress here.

## Writing style

Before writing or editing a note, load the `humanizer` skill (`$humanizer`) and follow it.

- Write like a person: direct, factual, plain.
- Avoid AI tells: not-X-but-Y contrasts, one-line closers, forced triads, em dashes, inflated significance, bold-as-decoration, chatbot residue.
- Bite-sized facts only. Concept header + skim-friendly bullets.
- Code block only if it clarifies something bullets cannot.

## Persistence

- Update the matching topic note only when a new essential fact is taught, or a misconception is corrected.
- Do not create a note file or placeholder ahead of lessons. If no essential fact has been taught or corrected yet, that topic file should not exist.
- Retests, diagnostics, and score updates do not touch this repo.
- After updating a note, same turn:
  `cd /home/neil/projects/eng-notes && git add <file>.md && git commit -m "notes(<topic>): <summary>" && git push`
- If no note changed, skip commit. If commit/push fails, report it in the reply.
