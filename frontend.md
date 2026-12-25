# Frontend

## Keep component identity stable

- Use stable item IDs as keys for lists that reorder or filter.
```tsx
{rows.map((row) => <Row key={row.id} row={row} />)}
```
- Index keys attach state and memoized output to the wrong item after a shift.
- Pass the entity ID as the key to reset component state when the entity changes.

## Memoize measured work

- Add `memo`, `useMemo`, or `useCallback` only for measured expensive renders or to stabilize props passed to a memoized child.
- Stabilize the props a memoized component receives; complete dependency arrays prevent stale closures.
```tsx
const visibleRows = useMemo(() => rows.filter((row) => row.active), [rows]);
const onSelect = useCallback((id: string) => openDetail(id), [openDetail]);
```

## Keep one owner for state

- Give shared state one owner at the nearest common ancestor; do not duplicate it in siblings.
- Do not copy a prop into `useState`; it only reads initial state at mount. Derive it during render.
- Bind inputs as controlled with `value` and `onChange`; `value` alone freezes the field.
```tsx
<input value={query} onChange={(event) => setQuery(event.target.value)} />
```
- Use Context for rarely changing values; split state and dispatch channels and memoize the provider value.
```tsx
const value = useMemo(() => ({ theme, setTheme }), [theme]);
return <ThemeContext.Provider value={value}><App /></ThemeContext.Provider>;
```
- Put frequently updated shared client state in an external store.
- Put backend data in a server-state query cache keyed by query parameters, and invalidate after mutations.
```tsx
const { data } = useQuery({ queryKey: ["products", query], queryFn: () => fetch(`/api/products?q=${query}`).then((r) => r.json()) });
```

## Keep rendering and interaction fast

- Animate `transform` and `opacity`, not layout properties, so the compositor produces frames without layout.
- Batch DOM reads before writes; interleaving reads with style writes forces synchronous layout.
```ts
const heights = rows.map((row) => row.offsetHeight);
rows.forEach((row, index) => { row.style.height = `${heights[index]}px`; });
```
- Use `requestAnimationFrame` instead of `setInterval` for frame-synced updates.
```ts
requestAnimationFrame(function frame() { renderFrame(); requestAnimationFrame(frame); });
```

## Load the page in the right order

- Put non-critical scripts behind `defer` or `type="module"`; use `async` only for standalone third-party scripts.
- Preconnect to third-party origins; preload only late-discovered critical assets such as hero images or fonts.
```html
<link rel="preconnect" href="https://api.example.com">
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high">
```
- Lazy-load route pages and heavy below-the-fold components; prefetch likely next chunks.
- Never lazy-load above-the-fold content or the largest above-the-fold image.
```tsx
const ReportsPage = lazy(() => import("./pages/ReportsPage"));
```
- Reserve intrinsic space for images, embeds, and ads.
```tsx
<img src="/hero.webp" width={1200} height={630} />
```

## Make the UI accessible

- Prefer native semantic elements over clickable divs; add ARIA roles only when no native element fits.
```tsx
<button type="button" onClick={closeDialog}>Close</button>
```
- Give every control an accessible name and informative images alt text; decorative images get `alt=""`.
```tsx
<button aria-label="Delete item" onClick={() => remove(item.id)}><TrashIcon /></button>
```
- Keep focus visible and trap it in dialogs, returning it to the trigger on close.
- Move focus to the page heading after navigation.
- Announce async status updates with a live region; never use color alone to convey state.
```tsx
<p role="status">{message}</p>
```
