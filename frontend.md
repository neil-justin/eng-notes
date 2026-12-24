# Frontend

## Keep component identity stable

- Use stable item IDs as keys for lists that reorder or filter; index keys attach component state and memoized output to the wrong item after a shift.
```tsx
{rows.map((row) => <Row key={row.id} row={row} />)}
```
- To reset a component's internal state when the entity changes, pass its ID as the key.

## Memoize measured work

- Add `memo`, `useMemo`, or `useCallback` only for measured expensive renders or to stabilize props passed to a memoized child; every memo adds comparison and memory cost.
- Stabilize the props a memoized component receives: derive arrays with `useMemo` and callbacks with `useCallback`, keeping dependency arrays complete so closures do not go stale.
```tsx
const visibleRows = useMemo(() => rows.filter((row) => row.active), [rows]);
const onSelect = useCallback((id: string) => openDetail(id), [openDetail]);
```

## Keep one owner for state

- Lift shared state to the nearest ancestor shared by its consumers and give each datum one owner; do not keep duplicate copies in sibling components.
- Do not copy a prop into `useState`; derive the value during render or use the prop directly, because initial state only reads the prop at mount.
- Bind inputs as controlled with both `value` and `onChange`, or leave them uncontrolled with `defaultValue` and a ref; a `value` prop without `onChange` freezes the field.
```tsx
<input value={query} onChange={(event) => setQuery(event.target.value)} />
```
- Use Context for values that rarely change, such as theme or locale, and split state and dispatch channels; stabilize object values with `useMemo`. Put frequently updated shared client state in an external store and backend data in a server-state query cache.
```tsx
const value = useMemo(() => ({ theme, setTheme }), [theme]);
return <ThemeContext.Provider value={value}><App /></ThemeContext.Provider>;
```
- Fetch server data through a query cache keyed by query parameters and invalidate affected keys after mutations; do not copy server responses into a global client store or hand-roll effect fetches.
```tsx
const { data } = useQuery({ queryKey: ["products", query], queryFn: () => fetch(`/api/products?q=${query}`).then((r) => r.json()) });
```

## Keep rendering and interaction fast

- Animate `transform` and `opacity` instead of width, height, top, or left so the compositor can produce frames without layout.
- Batch DOM reads before writes; interleaving `offsetHeight` or `getBoundingClientRect` with style writes forces synchronous layout on every iteration.
```ts
const heights = rows.map((row) => row.offsetHeight);
rows.forEach((row, index) => { row.style.height = `${heights[index]}px`; });
```
- Use `requestAnimationFrame` for frame-synced updates and animations instead of `setInterval`, which fires without regard to paint.
```ts
requestAnimationFrame(function frame() { renderFrame(); requestAnimationFrame(frame); });
```

## Load the page in the right order

- Put non-critical scripts behind `defer` or `type="module"`; use `async` only for standalone third-party scripts.
- Preconnect to third-party origins you will call and preload specific late-discovered critical assets such as hero images or fonts; preload nothing unused.
```html
<link rel="preconnect" href="https://api.example.com">
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high">
```
- Lazy-load route pages and heavy below-the-fold leaves with dynamic import and Suspense; never lazy-load above-the-fold content, and prefetch chunks likely needed next to avoid chunk waterfalls.
```tsx
const ReportsPage = lazy(() => import("./pages/ReportsPage"));
```
- Reserve intrinsic space for images, embeds, and ads with width/height or aspect-ratio, and do not lazy-load the largest above-the-fold image.
```tsx
<img src="/hero.webp" width={1200} height={630} />
```

## Make the UI accessible

- Prefer native semantic elements over divs with click handlers; add ARIA roles only when no native element provides the needed behavior.
```tsx
<button type="button" onClick={closeDialog}>Close</button>
```
- Give every control an accessible name: label form fields, add `aria-label` to icon-only buttons, and give informative images alt text while marking decorative images `alt=""`.
```tsx
<button aria-label="Delete invoice" onClick={() => remove(invoice.id)}><TrashIcon /></button>
```
- Keep keyboard focus visible, trap focus inside open dialogs and return it to the trigger on close, place focus on the page heading after navigation, and announce async status updates with a live region.
```tsx
<p role="status">{message}</p>
```
- Do not use color alone to convey state, and keep text contrast, focus indicators, and alt text meaningful.
