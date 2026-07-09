# State-Management Patterns

Patterns for organizing component and app state: reducers, providers, controlled inputs, key-based reset, and state colocation.

## Reducer Pattern (`useReducer`)

When several state values change together, or the next state depends on the previous one, grouped `useState` calls become error-prone. A reducer centralizes transitions into named actions.

```tsx
import { useReducer } from "react";

interface AuthState {
  loggedIn: boolean;
  user: { name: string } | null;
  token: string | null;
}

type AuthAction =
  | { type: "login"; payload: { user: { name: string }; token: string } }
  | { type: "logout" };

const initState: AuthState = { loggedIn: false, user: null, token: null };

function authReducer(state: AuthState, action: AuthAction): AuthState {
  switch (action.type) {
    case "login":
      return {
        loggedIn: true,
        user: action.payload.user,
        token: action.payload.token,
      };
    case "logout":
      return initState;
    default:
      return state; // always return state for unknown actions — never undefined
  }
}

export default function AuthComponent() {
  const [state, dispatch] = useReducer(authReducer, initState);

  const logIn = (e: React.FormEvent) => {
    e.preventDefault();
    dispatch({
      type: "login",
      payload: { user: { name: "John Doe" }, token: "token" },
    });
  };

  return state.loggedIn ? (
    <div>
      <p>Welcome {state.user!.name}</p>
      <button onClick={() => dispatch({ type: "logout" })}>Log out</button>
    </div>
  ) : (
    <form onSubmit={logIn}>
      <input type="text" name="username" />
      <input type="password" name="password" />
      <button type="submit">Log in</button>
    </form>
  );
}
```

**Rule of thumb:** 2–3 independent values → separate `useState`. Values that change together or transition through named events (`login`, `logout`, `retry`) → `useReducer`. Reducers are pure functions — test them without rendering anything.

## Provider Pattern (Context)

Delivers data to deep descendants without threading props through every level. Use for genuinely global-ish concerns: theme, locale, auth session, feature flags.

```tsx
import { createContext, useContext, useMemo, useState } from "react";

type Theme = "light" | "dark";
interface ThemeContextValue {
  theme: Theme;
  setTheme: (t: Theme) => void;
}

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");

  // memoize — an inline {{ theme, setTheme }} re-renders every consumer each render
  const value = useMemo(() => ({ theme, setTheme }), [theme]);

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

// custom hook wrapper: consumers never touch the raw context, and misuse fails loudly
export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within <ThemeProvider>");
  return ctx;
}
```

```tsx
function TopNav() {
  const { theme, setTheme } = useTheme();
  return (
    <nav style={{ backgroundColor: theme === "light" ? "#fff" : "#000" }}>
      <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
        Toggle theme
      </button>
    </nav>
  );
}

export default function App() {
  return (
    <ThemeProvider>
      <TopNav />
    </ThemeProvider>
  );
}
```

**Before adding a Provider**, check whether slot composition solves it (see [composition.md](composition.md)) — passing a component as `children` through intermediate layers avoids both prop drilling *and* context. Context that changes often (e.g. per-keystroke) causes wide re-renders; split fast-changing and slow-changing values into separate contexts.

## Controlled Inputs

The component state is the single source of truth for form values; the DOM merely reflects it. This makes validation, formatting, dependent fields, and testing predictable.

```tsx
import { useState } from "react";

export default function ControlledInput() {
  const [inputValue, setInputValue] = useState("");

  return (
    <input
      type="text"
      value={inputValue}
      onChange={(e) => setInputValue(e.target.value)}
    />
  );
}
```

**Controlled vs uncontrolled:**

| | Controlled | Uncontrolled (`defaultValue` + ref/FormData) |
|---|---|---|
| Source of truth | React state | DOM |
| Per-keystroke logic (validation, masking) | ✅ natural | ❌ awkward |
| Re-renders | every keystroke | none |
| Big forms / simple submit-only forms | heavier | ✅ simpler, faster |

Never mix them: passing `value` without `onChange` freezes the input; switching between `undefined` and a string triggers the controlled/uncontrolled React warning. For large forms, libraries like React Hook Form use uncontrolled inputs under the hood for performance.

## Key-Based State Reset

React preserves state as long as a component stays at the same position in the tree. Changing the `key` tells React it's a *different* instance — unmount, remount, fresh state. This replaces error-prone "sync props to state with useEffect" resets.

```tsx
// Switching users must reset every field in <ProfileForm> —
// a new key remounts it with fresh state, no effect needed.
<ProfileForm key={selectedUserId} userId={selectedUserId} />
```

## State Colocation (principle, not API)

Keep state as close as possible to where it's used; lift it only when two components truly need to share it — and lift it only to their *nearest* common ancestor. Symptoms you've over-lifted: a top-level component re-renders on every keystroke of a deeply nested input, or unrelated features import the same "store" for convenience. Moving state down is one of the cheapest performance and maintainability wins in React.
