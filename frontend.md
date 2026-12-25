# Frontend

## Keep component identity stable

- Use stable item IDs as keys for lists that reorder or filter.
```tsx
{rows.map((row) => <Row key={row.id} row={row} />)}
```
- Index keys attach component state and memoized output to the wrong item after a shift.
- To reset a component's internal state when the entity changes, pass its ID as the key.

## Memoize measured work

- Add `memo`, `useMemo`, or `useCallback` only for measured expensive renders or to stabilize props passed to a memoized child.
- Every memo adds comparison and memory cost.
- Stabilize the props a memoized component receives.
- Derive arrays with `useMemo`.
```tsx
const visibleRows = useMemo(() => rows.filter((row) => row.active), [rows]);
```
- Wrap callbacks with `useCallback`.
```tsx
const onSelect = useCallback((id: string) => openDetail(id), [openDetail]);
```
- Keep dependency arrays complete so closures do not go stale.

## Keep one owner for state

- Lift shared state to the nearest ancestor shared by its consumers and give each datum one owner.
- Do not keep duplicate copies of the same datum in sibling components.
- Do not copy a prop into `useState`; initial state reads the prop only at mount.
- Derive the value during render or use the prop directly.
- Bind inputs as controlled with both `value` and `onChange`.
```tsx
<input value={query} onChange={(event) => setQuery(event.target.value)} />
```
- Leave inputs uncontrolled with `defaultValue` and a ref.
- A `value` prop without `onChange` freezes the field.
- Use Context for values that rarely change, such as theme or locale.
- Split state and dispatch into separate Context channels.
- Stabilize Context object values with `useMemo`.
```tsx
const value = useMemo(() => ({ theme, setTheme }), [theme]);
return <ThemeContext.Provider value={value}><App /></ThemeContext.Provider>;
```
- Put frequently updated shared client state in an external store.
- Put backend data in a server-state query cache.
- Fetch server data through a query cache keyed by query parameters.
```tsx
const { data } = useQuery({ queryKey: ["products", query], queryFn: () => fetch(`/api/products?q=${query}`).then((r) => r.json()) });
```
- Invalidate affected keys after mutations.
- Do not copy server responses into a global client store.
- Do not hand-roll fetches in effects.

## Keep rendering and interaction fast

- Animate `transform` and `opacity` instead of width, height, top, or left so the compositor can produce frames without layout.
- Batch DOM reads before writes.
```ts
const heights = rows.map((row) => row.offsetHeight);
rows.forEach((row, index) => { row.style.height = `${heights[index]}px`; });
```
- Interleaving `offsetHeight` or `getBoundingClientRect` with style writes forces synchronous layout on every iteration.
- Use `requestAnimationFrame` for frame-synced updates and animations instead of `setInterval`, which fires without regard to paint.
```ts
requestAnimationFrame(function frame() { renderFrame(); requestAnimationFrame(frame); });
```

## Load the page in the right order

- Put non-critical scripts behind `defer` or `type="module"`.
- Use `async` only for standalone third-party scripts.
- Preconnect to third-party origins you will call.
```html
<link rel="preconnect" href="https://api.example.com">
```
- Preload specific late-discovered critical assets such as hero images or fonts.
```html
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high">
```
- Preload nothing unused.
- Lazy-load route pages and heavy below-the-fold leaves with dynamic import and Suspense.
```tsx
const ReportsPage = lazy(() => import("./pages/ReportsPage"));
```
- Never lazy-load above-the-fold content.
- Prefetch chunks likely needed next to avoid chunk waterfalls.
- Reserve intrinsic space for images, embeds, and ads with width/height or aspect-ratio.
```tsx
<img src="/hero.webp" width={1200} height={630} />
```
- Do not lazy-load the largest above-the-fold image.

## Make the UI accessible

- Prefer native semantic elements over divs with click handlers.
```tsx
<button type="button" onClick={closeDialog}>Close</button>
```
- Add ARIA roles only when no native element provides the needed behavior.
- Give every control an accessible name: label form fields and add `aria-label` to icon-only buttons.
```tsx
<button aria-label="Delete item" onClick={() => remove(item.id)}><TrashIcon /></button>
```
- Give informative images alt text.
- Mark decorative images `alt=""`.
- Keep keyboard focus visible.
- Trap focus inside open dialogs and return it to the trigger on close.
- Place focus on the page heading after navigation.
- Announce async status updates with a live region.
```tsx
<p role="status">{message}</p>
```
- Do not use color alone to convey state.
- Keep text contrast, focus indicators, and alt text meaningful.
