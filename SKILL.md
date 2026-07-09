---
name: react-design-patterns
description: Use when building or refactoring React components and deciding how to structure them — symptoms include prop drilling, bloated components mixing fetch logic with markup, tangled useState calls, duplicated stateful logic, unnecessary re-renders, slow initial page load, forms behaving unpredictably, a single component crash blanking the whole app, or designing reusable component APIs (tabs, modals, dropdowns, component libraries).
---

# React Design Patterns

## Overview

Battle-tested structural patterns for React applications. Each pattern solves a specific class of problem — pick by symptom, not by fashion. Full explanations with runnable code live in `references/`; load only the file you need.

## Pattern Selector

| Symptom / need | Pattern | Reference |
|---|---|---|
| Fetch logic tangled with markup | Container / Presentation | [data-fetching.md](references/data-fetching.md) |
| Same stateful logic duplicated across components | Custom hooks | [data-fetching.md](references/data-fetching.md) |
| Content-heavy page shipping too much client JS | React Server Components | [data-fetching.md](references/data-fetching.md) |
| Stuck loading spinner, "setState on unmounted component" warning | AbortController cleanup in fetch effects | [data-fetching.md](references/data-fetching.md) |
| Many interdependent `useState` calls | Reducer (`useReducer`) | [state-management.md](references/state-management.md) |
| Prop drilling through many layers | Slot composition first | [composition.md](references/composition.md) |
| Data needed by many scattered leaves (theme, auth, locale) | Provider (Context) | [state-management.md](references/state-management.md) |
| Form fields with validation / dependent UI | Controlled inputs | [state-management.md](references/state-management.md) |
| Need to reset a subtree's state | Key-based reset | [state-management.md](references/state-management.md) |
| Multi-part flexible component (Tabs, Accordion, Toggle) | Compound components | [composition.md](references/composition.md) |
| Share behavior but let caller own the markup | Render props / headless component | [composition.md](references/composition.md) |
| Cross-cutting concern wrapped around many components | Higher-order component (HOC) | [composition.md](references/composition.md) |
| Passing many related props | Prop combination / spreading | [composition.md](references/composition.md) |
| Parent needs a child's DOM node (focus, measure, scroll) | Ref forwarding | [composition.md](references/composition.md) |
| Large bundle, slow first paint | Lazy loading (`React.lazy` + `Suspense`) | [performance.md](references/performance.md) |
| Unnecessary re-renders, expensive computation | `React.memo` / `useMemo` / `useCallback` | [performance.md](references/performance.md) |
| Instant UI feedback while a mutation is in flight | Optimistic updates (`useOptimistic`) | [performance.md](references/performance.md) |
| One component crash blanks the whole app | Error boundary | [robustness.md](references/robustness.md) |
| Modal/tooltip clipped by `overflow` or z-index stacking | Portal | [robustness.md](references/robustness.md) |

## Choosing Between Overlapping Patterns

- **Composition before Context, Context before global stores.** Most "prop drilling" is solved by passing components as children/slots, not by adding a Provider.
- **Custom hooks before HOCs or render props** in new code. HOCs still earn their keep for cross-cutting wrappers (auth guards, error boundaries, analytics); render props survive inside headless component APIs.
- **`useReducer` when the *next* state depends on the *previous* one** or several values change together. Independent values → separate `useState`.
- **Measure before memoizing.** Use React DevTools Profiler; blanket `useMemo`/`useCallback` adds noise for no win.
- **React 19 notes:** `ref` is a normal prop (`forwardRef` no longer required), `useOptimistic`/`useActionState` are built in, and the React Compiler auto-memoizes — write plain code first.

## Common Mistakes

- Fetching in `useEffect` without an `AbortController` cleanup → state updates on unmounted components and race conditions ([data-fetching.md](references/data-fetching.md)).
- `setIsLoading(true)` instead of `setIsLoading(false)` in the fetch's `finally` block → spinner never disappears ([data-fetching.md](references/data-fetching.md)).
- Creating the Context `value` object inline (`value={{ a, b }}`) without memoization → every consumer re-renders on every Provider render ([state-management.md](references/state-management.md)).
- Using an error boundary and expecting it to catch event-handler or async errors — it only catches errors thrown during render, lifecycle, and constructors ([robustness.md](references/robustness.md)).
- Reaching for Redux/Zustand when `useReducer` + Context (or plain composition) covers the need.
- Memoizing a child with `React.memo` but passing it a fresh inline callback each render, defeating the memo ([performance.md](references/performance.md)).
