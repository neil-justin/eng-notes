# Frontend

## Keep component identity stable

- Use stable item identities as keys for lists that reorder or filter; position keys attach component state and memoized output to the wrong item after a shift.
- To reset a component's internal state for a new entity, key the component by that entity's ID.

## Memoize measured work

- Add memoization only for measured expensive renders or to stabilize props passed to a memoized child; every memo adds comparison and memory cost.
- Stabilize the props a memoized component receives by memoizing derived collections and callbacks, and keep dependency lists complete so closures do not go stale.

## Keep one owner for state

- Lift shared state to the nearest ancestor shared by its consumers and give each datum one owner; do not keep duplicate copies in sibling components.
- Do not copy a prop into initial state; derive the value during render or use the prop directly, because initial state only reads the prop at mount.
- Bind form inputs as controlled with both a value and a change handler, or leave them uncontrolled with a default value and a ref; a value prop without a change handler freezes the field.
- Use a context channel for values that rarely change, such as theme or locale, and split state and dispatch channels; stabilize object values with memoization. Put frequently updated shared client state in an external store and backend data in a server-state query cache.
- Fetch server data through a query cache keyed by query parameters and invalidate affected keys after mutations; do not copy server responses into a global client store or hand-roll effect fetches.

## Keep rendering and interaction fast

- Animate transforms and opacity instead of width, height, top, or left so the compositor can produce frames without layout.
- Batch DOM reads before writes; interleaving size reads with style writes forces synchronous layout on every iteration.
- Schedule frame-synced updates on the browser animation frame instead of interval timers, which fire without regard to paint.

## Load the page in the right order

- Put non-critical scripts behind defer or module loading; use async only for standalone third-party scripts.
- Preconnect to third-party origins you will call and preload specific late-discovered critical assets such as hero images or fonts; preload nothing unused.
- Lazy-load route pages and heavy below-the-fold leaves with dynamic import and suspendable placeholders; never lazy-load above-the-fold content, and prefetch chunks likely needed next to avoid chunk waterfalls.
- Reserve intrinsic space for images, embeds, and ads with width, height, or aspect ratio, and do not lazy-load the largest above-the-fold image.

## Make the UI accessible

- Prefer native semantic elements over generic containers with click handlers; add ARIA roles only when no native element provides the needed behavior.
- Give every control an accessible name: label form fields, add labels to icon-only buttons, and give informative images alt text while marking decorative images with empty alt text.
- Keep keyboard focus visible, trap focus inside open dialogs and return it to the trigger on close, place focus on the page heading after navigation, and announce async status updates with a live region.
- Do not use color alone to convey state, and keep text contrast, focus indicators, and alt text meaningful.
