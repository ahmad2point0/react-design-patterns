# react-design-patterns

![React Design Patterns — Agent Skill](assets/banner.svg)

An [Agent Skill](https://agentskills.io) that teaches coding agents (Claude Code, Codex, Copilot CLI, Gemini CLI, …) when and how to apply React design patterns — with a symptom-driven pattern selector and detailed reference docs with runnable, modern (React 18/19, TypeScript) code examples.

## Patterns covered

- **Data fetching** — Container/Presentation, custom hooks, React Server Components
- **State management** — `useReducer`, Provider/Context, controlled inputs, key-based state reset, state colocation
- **Composition** — compound components, slot composition, render props, headless components, HOCs, prop combination, ref forwarding
- **Performance** — lazy loading (`React.lazy` + `Suspense`), `React.memo` / `useMemo` / `useCallback`, optimistic updates (`useOptimistic`)
- **Robustness** — error boundaries, portals

## Install

```bash
npx skills add <your-github-username>/react-design-patterns
```

Or copy manually into your agent's skills directory, e.g. for Claude Code:

```bash
cp -r . ~/.claude/skills/react-design-patterns
```

## Structure

```
SKILL.md                       # Entry point: pattern selector table + decision rules
references/
  data-fetching.md
  state-management.md
  composition.md
  performance.md
  robustness.md
assets/
  banner.svg
```

The agent reads `SKILL.md` first (lightweight — a symptom → pattern lookup table), then loads only the reference file it needs.

## License

MIT
