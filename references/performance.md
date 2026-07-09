# Performance Patterns

Patterns for faster loads and fewer wasted renders: lazy loading, memoization, and optimistic updates.

**First rule: measure before optimizing.** Use the React DevTools Profiler to find actual slow renders; speculative memoization clutters code for zero measured gain. On React 19 with the React Compiler enabled, most manual memoization becomes unnecessary.

## Lazy Loading (`React.lazy` + `Suspense`)

Split rarely-visible or heavy components out of the initial bundle; they download only when first rendered. Biggest wins: routes, modals, editors, chart libraries, admin panels.

```tsx
import React, { Suspense } from "react";

const HeavyChart = React.lazy(() => import("./HeavyChart"));

function Dashboard({ showChart }: { showChart: boolean }) {
  return (
    <div>
      {showChart && (
        <Suspense fallback={<div>Loading chart…</div>}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  );
}
```

**Notes:**
- `React.lazy` requires a **default export**; for named exports re-export: `React.lazy(() => import("./m").then(m => ({ default: m.Chart })))`.
- Place `Suspense` boundaries thoughtfully — one per route usually beats one around every widget (fallback flashing).
- Preload on intent for snappier UX: call `import("./HeavyChart")` in `onMouseEnter` of the button that reveals it.
- In frameworks, prefer the built-in mechanism (Next.js `next/dynamic`, route-based splitting).

## Memoization: `React.memo`, `useMemo`, `useCallback`

Three tools, one contract: skip work when inputs haven't changed (by reference).

### `React.memo` — skip re-rendering a component

```tsx
const CharacterRow = React.memo(function CharacterRow({ character }: { character: Character }) {
  return <li>{character.name}</li>;
});
// Re-renders only when `character` changes (shallow compare of props)
```

### `useMemo` — cache an expensive computed value

```tsx
function CharacterStats({ characters }: { characters: Character[] }) {
  const byAffiliation = useMemo(
    () => groupAndRankByAffiliation(characters), // expensive
    [characters],
  );
  return <StatsTable data={byAffiliation} />;
}
```

Also use it to keep object/array identity stable when the value is a dependency of another hook or a prop to a memoized child.

### `useCallback` — cache a function's identity

```tsx
function Parent() {
  const [items, setItems] = useState<string[]>([]);

  // Without useCallback, MemoizedList re-renders every time Parent does,
  // because a fresh function is a new prop by reference.
  const handleDelete = useCallback((id: string) => {
    setItems((prev) => prev.filter((item) => item !== id));
  }, []);

  return <MemoizedList items={items} onDelete={handleDelete} />;
}
```

### The contract that makes it work

Memoization is a chain — one unstable link breaks it:

| Mistake | Effect |
|---|---|
| `React.memo` child + inline `onClick={() => …}` prop | memo defeated every render |
| `useCallback` with a missing dependency | stale closures, subtle bugs |
| `useMemo` for a cheap calculation | overhead + noise, no gain |
| Memoizing but passing fresh `style={{…}}` / `items={[…]}` objects | memo defeated every render |

For long lists, memoizing rows is often less effective than **windowing/virtualization** (`@tanstack/react-virtual`, `react-window`) — render only the visible slice.

## Optimistic Updates (`useOptimistic`, React 19)

Show the expected result immediately while the mutation runs; React reconciles to the real state when it settles (and automatically reverts on failure). Kills the "click… wait… update" lag on likes, todos, comments.

```tsx
import { useOptimistic, useTransition } from "react";

function LikeButton({ post, onLike }: { post: Post; onLike: () => Promise<void> }) {
  const [isPending, startTransition] = useTransition();
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    post.likes,
    (current, increment: number) => current + increment,
  );

  const handleLike = () => {
    startTransition(async () => {
      addOptimisticLike(1);   // UI updates instantly
      await onLike();         // server catches up; on throw, UI reverts
    });
  };

  return (
    <button onClick={handleLike} disabled={isPending}>
      ❤️ {optimisticLikes}
    </button>
  );
}
```

On React 18 or with TanStack Query, the same pattern is `onMutate` (apply optimistic cache update) + `onError` (roll back) + `onSettled` (refetch). Use optimistic updates only for mutations that almost always succeed — a frequently-reverting UI is worse than a spinner.
