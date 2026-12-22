# Software design

## Priorities

- Optimize for the next change: fix design problems now and invest small amounts continuously; tactical shortcuts compound.
- Fit changes to existing code into the design instead of patching around it.
- Make important concerns prominent in interfaces, names, and structure; keep minor details out of common paths.
- Minimize what matters: fewer required parameters, sensible defaults, and concerns contained inside one module.
- Watch change amplification, high cognitive load, and unknown unknowns; if a reader finds code complex, it is.
- Complexity grows from dependencies and obscurity in small increments; each new abstraction must remove more than it adds.
- Design each major interface twice; compare materially different alternatives by writing caller code against them.

## Module boundaries

- An interface is everything callers must know; a deep module keeps that small while hiding substantial functionality, even at the cost of a more complex implementation.
- Make the common case simple; move rare options behind separate paths.
- Do not split by reflex: many tiny classes and one-line methods only add interfaces. Split only when the pieces expose simpler interfaces or hide different knowledge; a long method with a simple signature and clear blocks can stay.
- Hide decisions likely to change (formats, layouts, protocols, algorithms, policies), and hide only what callers do not need; hiding required policy creates a false abstraction.
- Leakage is the same knowledge duplicated across modules, even behind their interfaces; changing that decision means editing every copy. Do not expose internal fields, collections, or representations through getters or return values.
- Decompose by knowledge to hide, not by execution order; splitting read, parse, and write stages often duplicates format knowledge.
- Make modules general enough for more than the current caller without making today's use awkward; keep special-purpose code out of general modules by pushing it up into feature layers or down into adapters.
- Each layer needs its own abstraction; remove wrappers, pass-through methods, and pass-through arguments that only forward the same signatures or values without adding behavior.
- Keep hard cases and policy inside the module that owns them; add a configuration knob only when callers can choose better than the module can.
- Merge pieces that share knowledge, are always used together, or become simpler as one interface; extract a helper only when it stands alone and removes more complexity than it adds.

## Errors and special cases

- Change the contract so common edge cases are normal behavior; make empty or zero a valid state instead of a special flag.
- Every exception widens the interface; if the module cannot decide how to handle a hard case, callers usually cannot either.
- Handle failures where they can be resolved: mask recoverable failures at the lowest capable layer, and aggregate related failures at one high-level handler.
- Fail fast on unrecoverable invariant violations; fake recovery hides the real fault.
- Never hide failures callers must act on, such as lost messages or unreachable peers.

## Comments, names, and consistency

- Comments complete the abstraction; interface comments state behavior, arguments, results, side effects, errors, preconditions, and ownership, never implementation details.
- Implementation comments explain what a non-obvious block does and why, not each line of how it works.
- Delete comments that restate code or a declaration's name; write interface comments first, because a comment that cannot be short and complete signals a complex interface.
- Document cross-module decisions once in the most discoverable place and link to them; keep comments near the code and update them in the same diff.
- Use one name for one concept; choose precise nouns and boolean predicates, let scope and distance set length, and match specificity to the abstraction. A hard-to-name entity usually signals an unclear design.
- Follow existing conventions and change one only by migrating every use; make similar things look similar, different things look different, and do not force a pattern where it does not fit.
- Write for a first-time reader: if their quick guess would be wrong, the code is not obvious.

## Performance

- Simplicity and speed usually agree: deep modules cut layer crossings, and fewer special cases mean less work.
- Optimize the critical path by keeping the common case minimal and moving rare cases behind one guard.
- Measure before optimizing and revert optimizations that do not produce a measured gain.
