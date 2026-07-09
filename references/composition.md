# Composition Patterns

Patterns for building reusable component APIs: compound components, slots, render props, headless components, HOCs, prop combination, and ref forwarding.

## Compound Components

A parent component and a family of sub-components that share implicit state through context. Callers arrange the pieces freely in JSX — the API reads like HTML (`<select>`/`<option>`) instead of a wall of configuration props.

```tsx
import { createContext, useContext, useState } from "react";

interface ToggleContextValue {
  on: boolean;
  toggle: () => void;
}

const ToggleContext = createContext<ToggleContextValue | null>(null);

function useToggleContext() {
  const ctx = useContext(ToggleContext);
  if (!ctx) throw new Error("Toggle.* must be rendered inside <Toggle>");
  return ctx;
}

function Toggle({ children }: { children: React.ReactNode }) {
  const [on, setOn] = useState(false);
  const toggle = () => setOn((prev) => !prev);

  return (
    <ToggleContext.Provider value={{ on, toggle }}>
      {children}
    </ToggleContext.Provider>
  );
}

Toggle.On = function ToggleOn({ children }: { children: React.ReactNode }) {
  const { on } = useToggleContext();
  return on ? children : null;
};

Toggle.Off = function ToggleOff({ children }: { children: React.ReactNode }) {
  const { on } = useToggleContext();
  return on ? null : children;
};

Toggle.Button = function ToggleButton(
  props: React.ButtonHTMLAttributes<HTMLButtonElement>,
) {
  const { toggle } = useToggleContext();
  return <button onClick={toggle} {...props} />;
};

// Usage — caller controls structure and order:
function App() {
  return (
    <Toggle>
      <Toggle.On>The button is on</Toggle.On>
      <Toggle.Off>The button is off</Toggle.Off>
      <Toggle.Button>Toggle</Toggle.Button>
    </Toggle>
  );
}
```

**Use for:** Tabs, Accordion, Dropdown, Modal (`Modal.Header` / `Modal.Body` / `Modal.Footer`). Radix UI and Headless UI are built on this pattern. Use context (as above), not `React.Children.map` cloning — cloning breaks when callers wrap sub-components.

## Slot Composition (components as props / children)

The simplest cure for prop drilling: instead of passing *data* down for an intermediate component to forward, pass the *rendered component* through. Intermediate layers no longer know or care about the data.

```tsx
// ❌ Drilling: Layout must know about user just to forward it
<Layout user={user} />

// ✅ Slots: Layout renders opaque nodes; only Sidebar knows about user
function Layout({ sidebar, content }: { sidebar: React.ReactNode; content: React.ReactNode }) {
  return (
    <div className="layout">
      <aside>{sidebar}</aside>
      <main>{content}</main>
    </div>
  );
}

<Layout sidebar={<Sidebar user={user} />} content={<Feed />} />
```

Reach for this **before** Context — it removes the drilling without coupling anything to a Provider.

## Render Props

A prop whose value is a function that returns JSX. The component owns the *behavior* (state, events) and delegates the *markup* to the caller. Largely superseded by hooks for logic reuse, but still the right tool when the shared logic must live inside the render tree (e.g. it renders wrappers, measures DOM, or provides per-item data in a list).

```tsx
import { useState } from "react";

interface MouseTrackerProps {
  render: (pos: { x: number; y: number }) => React.ReactNode;
}

function MouseTracker({ render }: MouseTrackerProps) {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  return (
    <div
      style={{ height: "100vh" }}
      onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}
    >
      {render(pos)}
    </div>
  );
}

// Caller decides what to draw with the tracked position:
<MouseTracker render={({ x, y }) => <Crosshair x={x} y={y} />} />
```

Real-world survivors of this pattern: TanStack Table, Downshift, React Router's `<Route>` children, virtualized list `rowRenderer`s.

## Headless Components

Take behavior/markup separation to its logical end: ship a hook that returns state and prop-getters, and **no UI at all**. Callers own 100% of markup and styling; the hook guarantees behavior and accessibility.

```tsx
import { useCallback, useState } from "react";

export function useDisclosure(initial = false) {
  const [isOpen, setIsOpen] = useState(initial);

  const open = useCallback(() => setIsOpen(true), []);
  const close = useCallback(() => setIsOpen(false), []);
  const toggle = useCallback(() => setIsOpen((v) => !v), []);

  // prop-getters wire accessibility correctly no matter what elements the caller uses
  const getButtonProps = () => ({
    "aria-expanded": isOpen,
    onClick: toggle,
  });
  const getPanelProps = () => ({ hidden: !isOpen });

  return { isOpen, open, close, toggle, getButtonProps, getPanelProps };
}

// Any markup, same guaranteed behavior:
function FAQItem({ q, a }: { q: string; a: string }) {
  const { getButtonProps, getPanelProps } = useDisclosure();
  return (
    <div>
      <button {...getButtonProps()}>{q}</button>
      <p {...getPanelProps()}>{a}</p>
    </div>
  );
}
```

This is the architecture of Downshift, TanStack Table, and React Aria. Pair with compound components for the full library-grade API.

## Higher-Order Components (HOC)

A function that takes a component and returns an enhanced component. Prefer hooks for sharing *logic*; HOCs remain idiomatic for *wrapping* — auth guards, error boundaries, analytics, legacy class components.

```tsx
// withAuthGuard.tsx — cross-cutting concern applied to any component
function withAuthGuard<P extends object>(Component: React.ComponentType<P>) {
  return function GuardedComponent(props: P) {
    const { user } = useAuth();

    if (!user) return <LoginRedirect />;
    return <Component {...props} />;
  };
}

const ProtectedDashboard = withAuthGuard(Dashboard);
```

**HOC hygiene:** spread `{...props}` through, set a `displayName` for DevTools, hoist static members if needed, and never apply an HOC *inside* render (it creates a new component type every render, remounting the subtree).

## Prop Combination

Group related props into one object and spread it. Cleans up call sites when many related properties travel together.

```tsx
function P({ color, size, children, ...rest }: {
  color?: string;
  size?: string;
  children: React.ReactNode;
} & React.HTMLAttributes<HTMLParagraphElement>) {
  return (
    <p style={{ color, fontSize: size }} {...rest}>
      {children}
    </p>
  );
}

const paragraphProps = { color: "red", size: "20px" };
<P {...paragraphProps}>This is a P</P>;
```

**Caution:** spreading arbitrary objects onto DOM elements leaks unknown attributes (React warns). Destructure the props you consume and spread only the `rest`.

## Ref Forwarding

Expose a child's DOM node to the parent — needed for focus management, measuring, scrolling, and integrating with third-party libraries.

```tsx
import { forwardRef, useEffect, useRef } from "react";

// React 18 and earlier: forwardRef
const CustomInput = forwardRef<HTMLInputElement, React.InputHTMLAttributes<HTMLInputElement>>(
  (props, ref) => <input type="text" {...props} ref={ref} />,
);
CustomInput.displayName = "CustomInput";

// React 19+: ref is just a prop — no forwardRef needed
function CustomInput19({ ref, ...props }: React.InputHTMLAttributes<HTMLInputElement> & {
  ref?: React.Ref<HTMLInputElement>;
}) {
  return <input type="text" {...props} ref={ref} />;
}

function ParentComponent() {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  return <CustomInput ref={inputRef} />;
}
```

To expose a *limited* imperative API instead of the raw node (e.g. only `focus()` and `clear()`), combine with `useImperativeHandle`.
