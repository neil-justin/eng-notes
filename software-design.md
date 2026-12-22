# Software design

## What matters

- Make important concerns prominent in names, interfaces, and architecture; keep minor details out of common paths and decisions.
- Look for leverage: an invariant or general mechanism that settles many cases beats many special-purpose features.
- Minimize what matters: fewer required parameters, sensible defaults, and concerns contained inside one module.
- Two mistakes: making too many things important, and hiding something that really matters.

## Complexity

- Complexity is reader-judged: anything that makes code hard to understand or change; size and feature count are not the measure.
- Watch three symptoms: change amplification, high cognitive load, and unknown unknowns.
- Unknown unknowns are worst: a change looks local, but hidden coupling makes a required edit impossible to find.
- Complexity grows from dependencies and obscurity; reduce both at every boundary.
- Complexity accumulates in small increments; every extra special case or hidden dependency counts.
- A new abstraction must remove more complexity than it adds; otherwise leave it out.

## Strategic design

- Correct behavior is the minimum; optimize for the next change, not only the current task.
- Tactical shortcuts compound; fix design problems now instead of waiting for a quiet period that never arrives.
- Invest a small amount of effort continuously instead of waiting for a large redesign.
- Grow the system by adding or reshaping abstractions, not only features.
- When changing existing code, fit the change into the design instead of bolting on a minimal special case.
- Design each major interface twice; sketch two materially different alternatives and compare caller ease, generality, hiding, and implementation cost.
- Design interfaces for ease of use and implementations for simplicity and performance.
- Write caller code against each candidate; boilerplate or required call ordering exposes a weak interface.

## Deep modules

- An interface is everything callers must know: signature, behavior, side effects, errors, preconditions, and usage rules.
- A deep module hides substantial functionality behind a small interface; a shallow one exposes nearly as much interface as it hides.
- Make the common case simple; move rare options behind separate paths so most callers never see them.
- Accept a more complex implementation to keep the caller's interface simple.
- Do not split into many tiny classes or one-line methods by reflex; each new interface adds system-wide cost.

## Information hiding

- Hide decisions likely to change: formats, storage layouts, protocols, algorithms, and policies.
- Leakage is the same knowledge duplicated across modules, even behind their interfaces; changing that decision then requires editing each.
- Do not expose internal fields, collections, or representations through getters or return values; return the behavior callers need.
- Decompose by knowledge to hide, not by execution order; splitting read, parse, and write stages often duplicates format knowledge.
- Hide only what callers do not need; hiding required policy or configuration creates a false abstraction.

## General-purpose modules

- Over-specialization is a major source of complexity; make interfaces general enough for more than the current caller without making today's use awkward.
- A special-purpose API mirrors one caller's steps, creates many narrow methods, and leaks caller concepts into the callee.
- Keep the current use easy; generality that forces callers into loops or glue code has gone too far.
- Keep special-purpose code out of general modules: push it up into feature layers or down into per-implementation adapters.

## Layers and abstractions

- Each layer should add its own abstraction; a wrapper or pass-through method that forwards the same signatures must add real behavior.
- Pass-through arguments make every intermediate layer know a value it does not use; move the value to its owner or restructure.
- Keep the interface different from the implementation; an API shaped like internal lines, blocks, or tables leaks the representation.
- Keep hard cases inside the module that owns the capability: absorb edge cases, conversions, and defaults so callers do not repeat them.
- Before adding a configuration knob, ask whether the module can choose or adapt a good value itself.

## Splitting and joining

- Split only when the pieces expose simpler interfaces, hide different knowledge, or reduce dependencies.
- Extract a helper only when it can be understood without its caller; if callers must coordinate several calls or bounce between methods, undo the split.
- Merge when pieces share knowledge, callers always need both, or one interface would be simpler; splitting adds interfaces, distance, and duplication.
- Method length is not a design metric; a long method with a simple signature and clear blocks can be deep.
- Repeated code signals a missing abstraction; extract a helper only when its interface is simple, since a helper with many inputs or outputs can cost more than the duplication.

## Errors and special cases

- Change the contract so the common edge case is normal behavior rather than an error.
- Every exception a module exposes widens its contract and forces callers to know and handle that failure mode.
- Do not throw because a hard case is inconvenient; if the module cannot decide what to do, the caller often cannot either.
- Mask recoverable failures at the lowest layer that can handle them when callers neither need nor can use the detail.
- Aggregate related failures at one high-level boundary with a shared handler; do not duplicate the handler at every call site.
- Fail fast on unrecoverable invariant violations; fake recovery hides the real fault.
- Remove "nothing here" flags by making empty or zero a valid state.
- Never hide failures callers rely on, such as lost messages or unreachable peers; masking is for noise, not missing truth.

## Comments

- Comments complete the abstraction; declarations alone cannot express contract, intent, or constraints.
- Every class, public method, and field gets a comment; interface comments state behavior, arguments, results, side effects, errors, preconditions, and ownership, never implementation details.
- Implementation comments explain what a non-obvious block does and why, not each line of how it works.
- Match comment level to the need: high-level intent for intuition, low-level units and boundary rules for precision.
- Delete comments that restate the code or repeat the declaration's name; add only what a first-time reader cannot infer.
- Write interface comments before the body; if the comment cannot be short and complete, the interface is too complex.
- Document cross-module decisions once in the most discoverable place and link to them; duplicated docs drift.
- Keep comments near the code and update them in the same diff; commit logs are not a substitute.

## Names

- A name should let a reader guess the concept without seeing its declaration; precise and unambiguous beats short.
- Use one name for one concept and never reuse it for a different concept.
- Use precise nouns and boolean predicates; vague names such as data, result, status, or count hide meaning.
- Match specificity to the abstraction: not tied to one caller's use, not so generic it names many things.
- Let scope set length: short names for tight local scopes, descriptive names when declaration and use are far apart.
- A hard-to-name entity usually has an unclear purpose or needs a different decomposition; fix the design, not just the label.

## Consistency and obviousness

- Consistency lets readers reuse what they learned elsewhere: similar things look similar and different things look different.
- Follow existing conventions even when another style is locally nicer; change a convention only by migrating every use.
- Do not force a design pattern onto a problem it does not fit.
- Obvious code makes a first-time reader's quick guess correct; reviewers decide, not the author.
- Use named domain types instead of generic pairs, tuples, or maps when field meanings would otherwise be hidden.
- Prefer straightforward code over clever compression; write for the reader, not the typist.

## Performance

- Simplicity and speed usually agree: deep modules cut layer crossings, and fewer special cases mean less work.
- Optimize the critical path by keeping the common case minimal and moving rare cases behind a single guard.
- Measure before optimizing and remove any optimization that does not produce a measured gain; complexity without speedup is pure cost.
