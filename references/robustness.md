# Robustness Patterns

Patterns that keep the UI standing when things go wrong or escape normal layout: error boundaries and portals.

## Error Boundaries

An unhandled error thrown during render unmounts the **entire** React tree — one bad component blanks the whole app. An error boundary catches errors from its subtree and renders a fallback UI instead.

Error boundaries must be class components (the only remaining required use of classes):

```tsx
import React from "react";

interface ErrorBoundaryProps {
  fallback?: React.ReactNode;
  children: React.ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
}

class ErrorBoundary extends React.Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false };

  static getDerivedStateFromError(): ErrorBoundaryState {
    return { hasError: true }; // switch to fallback UI on next render
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    // report to Sentry/Datadog/etc. — this is the side-effect hook
    console.error("Uncaught error:", error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}

// Wrap risky subtrees — the rest of the app survives a crash inside:
<ErrorBoundary fallback={<WidgetErrorCard />}>
  <ThirdPartyWidget />
</ErrorBoundary>
```

**What error boundaries do NOT catch:**

| Not caught | Handle with |
|---|---|
| Event handler errors | `try/catch` in the handler |
| Async code (`setTimeout`, promises, fetch) | `.catch()` / `try-await-catch`, store error in state |
| Server-side rendering errors | framework error pages |
| Errors thrown in the boundary itself | a boundary higher up |

**Placement strategy:** one boundary near the root (app-level "something broke" page) plus granular boundaries around independent regions — each route, each dashboard widget — so a crash costs one card, not the page.

**In practice**, use the `react-error-boundary` package: it adds `FallbackComponent` with a `resetErrorBoundary` retry callback, `onError` reporting, and reset-on-key-change, without writing the class yourself. To *trigger* a boundary from async code, set the error in state and `throw` it during render.

## Portal Pattern (`createPortal`)

Renders children into a DOM node **outside** the parent hierarchy while keeping them inside the React tree (context, state, and event bubbling still work). Solves modals/tooltips/toasts being clipped by ancestors' `overflow: hidden`, `transform`, or z-index stacking contexts.

```tsx
import { useEffect } from "react";
import { createPortal } from "react-dom";

function Modal({ onClose, children }: { onClose: () => void; children: React.ReactNode }) {
  useEffect(() => {
    const onKey = (e: KeyboardEvent) => e.key === "Escape" && onClose();
    document.addEventListener("keydown", onKey);
    return () => document.removeEventListener("keydown", onKey);
  }, [onClose]);

  return createPortal(
    <div className="modal-backdrop" onClick={onClose}>
      <div
        className="modal"
        role="dialog"
        aria-modal="true"
        onClick={(e) => e.stopPropagation()} // clicks inside shouldn't close
      >
        {children}
      </div>
    </div>,
    document.body, // rendered here in the DOM…
  );
  // …but in the React tree it stays a child: context flows in, events bubble up.
}
```

**Use for:** modals, dialogs, tooltips, dropdown menus, toasts — anything that must visually escape its container.

**Notes:**
- Events bubble through the **React** tree, not the DOM tree — a `onClick` on the portal's logical parent still fires. Usually helpful; occasionally surprising.
- Add focus trapping and focus restoration for accessible modals (or use `<dialog>`, Radix Dialog, or React Aria instead of hand-rolling).
- SSR: `document` doesn't exist on the server — render the portal only after mount, or use your framework's pattern.
