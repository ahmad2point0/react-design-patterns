# Data-Fetching Patterns

Patterns for separating data concerns from rendering: Container/Presentation, custom hooks, and React Server Components.

## Container / Presentation

Split a feature into two components: a **container** that fetches/computes data and a **presentation** component that only renders props. The presentation component becomes trivially testable (pass props, assert output) and reusable with any data source.

```tsx
// StarWarsCharactersContainer.tsx — owns fetching, loading, and error state
import { useEffect, useState } from "react";
import CharacterList from "./CharacterList";
import type { Character } from "./types";

export default function StarWarsCharactersContainer() {
  const [characters, setCharacters] = useState<Character[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(false);

  useEffect(() => {
    const controller = new AbortController();

    async function getCharacters() {
      setIsLoading(true);
      setError(false);
      try {
        const response = await fetch(
          "https://akabab.github.io/starwars-api/api/all.json",
          { signal: controller.signal },
        );
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        setCharacters(await response.json());
      } catch (err) {
        if (!controller.signal.aborted) setError(true);
      } finally {
        if (!controller.signal.aborted) setIsLoading(false);
      }
    }

    getCharacters();
    return () => controller.abort(); // prevent setState after unmount
  }, []);

  return <CharacterList loading={isLoading} error={error} characters={characters} />;
}
```

```tsx
// CharacterList.tsx — pure presentation, no side effects
import type { Character } from "./types";

interface CharacterListProps {
  loading: boolean;
  error: boolean;
  characters: Character[];
}

export default function CharacterList({ loading, error, characters }: CharacterListProps) {
  if (loading) return <div>Loading…</div>;
  if (error) return <div>Error occurred — unable to load characters.</div>;
  if (characters.length === 0) return null;

  return (
    <ul>
      {characters.map((character) => (
        <li key={character.id}>{character.name}</li>
      ))}
    </ul>
  );
}
```

**Watch out:** always abort in-flight requests in the effect cleanup, and only flip `isLoading` off in `finally` — setting it *on* in `finally` is a classic copy-paste bug that leaves the UI stuck on the spinner.

## Custom Hooks (composition of stateful logic)

Extract the container's stateful logic into a hook so any component can compose it. Hooks are loosely coupled to components and testable in isolation (e.g. with `renderHook`).

```tsx
// useFetchStarWarsCharacters.ts
import { useEffect, useState } from "react";
import type { Character } from "./types";

export function useFetchStarWarsCharacters() {
  const [characters, setCharacters] = useState<Character[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(false);

  useEffect(() => {
    const controller = new AbortController();

    (async () => {
      setIsLoading(true);
      try {
        const response = await fetch(
          "https://akabab.github.io/starwars-api/api/all.json",
          { signal: controller.signal },
        );
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        setCharacters(await response.json());
      } catch {
        if (!controller.signal.aborted) setError(true);
      } finally {
        if (!controller.signal.aborted) setIsLoading(false);
      }
    })();

    return () => controller.abort();
  }, []);

  return { characters, isLoading, error } as const;
}
```

```tsx
// The container collapses to a one-liner of logic
import CharacterList from "./CharacterList";
import { useFetchStarWarsCharacters } from "./useFetchStarWarsCharacters";

export default function StarWarsCharactersContainer() {
  const { characters, isLoading, error } = useFetchStarWarsCharacters();
  return <CharacterList loading={isLoading} error={error} characters={characters} />;
}
```

**Prefer an object return** (`{ characters, isLoading }`) over an array for hooks with 3+ values — call sites stay readable and destructuring is order-independent.

**In production apps**, reach for TanStack Query / SWR instead of hand-rolling fetch hooks: they add caching, deduplication, retries, and revalidation for free. The custom-hook pattern still applies — wrap the library call in a domain hook (`useCharacters()`).

## React Server Components (RSC)

Server Components run only on the server (Next.js App Router, React 19+). They can `await` data directly — no `useEffect`, no exposed API endpoint, no fetch waterfall on the client — and ship zero JS for the component itself.

```tsx
// app/characters/page.tsx — Server Component: async/await directly in the component
async function getCharacters() {
  const res = await fetch("https://your-internal-api/characters", {
    cache: "no-store", // opt out of caching for always-fresh data
  });
  if (!res.ok) throw new Error("Failed to fetch characters");
  return res.json();
}

export default async function CharactersPage() {
  const characters = await getCharacters();

  return (
    <ul>
      {characters.map((char) => (
        <li key={char.id}>{char.name}</li>
      ))}
    </ul>
  );
}
```

**Division of labor:** Server Components fetch and render static content; Client Components (`"use client"`) handle interactivity with `useState`/`useEffect`. Pass server-fetched data down to client components as props.

**When to use which:**

| Situation | Choice |
|---|---|
| Content-heavy page, data known at request time | Server Component |
| Data depends on client interaction (search-as-you-type) | Client fetch (custom hook / TanStack Query) |
| Needs browser APIs, event handlers, state | Client Component |
| Secret credentials required for the fetch | Server Component (secrets never reach the browser) |
