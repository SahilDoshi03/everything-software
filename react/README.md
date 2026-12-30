# React Notes

A complete, engineer-focused React reference — covering core fundamentals, reconciliation and Fiber internals (including priority lanes and time slicing), every major Hook, re-rendering and architecture patterns, Server Components, SSR/hydration, React 19 APIs, and `react-dom` utilities.

[![Anki Deck](https://img.shields.io/badge/Download-React%20Anki%20Deck%20(.apkg)-blue)](https://github.com/SahilDoshi03/everything-software/releases/latest)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](../CONTRIBUTING.md)

> **Want to learn these with spaced repetition?** Grab the clean, importable `.apkg` deck from **[Latest Releases](https://github.com/SahilDoshi03/everything-software/releases/latest)** (`File → Import...` in Anki Desktop, AnkiDroid, or AnkiMobile). Zero personal review history included.

---

## Learning Path

| # | Guide | What You'll Learn |
| --- | --- | --- |
| 01 | [Fundamentals](./01-fundamentals.md) | Imperative vs. declarative UI, React Elements, Virtual DOM vs. Real DOM, components/props/composition, conditional rendering, lists & keys, events (`SyntheticEvent` & delegation), controlled vs. uncontrolled inputs, `<Fragment>` vs. `<>`, `<StrictMode>`, rules of purity & immutability |
| 02 | [Rendering & Fiber Internals](./02-rendering-and-fiber.md) | O(n³) → O(n) diffing (`key` → `type` → `props`), Fiber vs. Stack Reconciler, iterative depth-first traversal, double buffering (`current` vs. `workInProgress`), Render & Commit phases, priority lanes & ~5ms time slicing (`shouldYieldToHost`), state persistence, Hooks linked list & Hook object fields |
| 03 | [Hooks Reference](./03-hooks-reference.md) | `useState` (batching, snapshots, lazy init), `useReducer`, `useEffect` (deps, cleanup, stale closures, when *not* to use it), `useLayoutEffect`, `useSyncExternalStore`, `useRef`, `useImperativeHandle` (`forwardRef` & callback refs), `useMemo`, `useCallback`, Context (`createContext` / `useContext`), `useId`, `useDebugValue`, `useTransition` / `startTransition`, `useDeferredValue`, `useActionState`, `useOptimistic` |
| 04 | [Performance & Patterns](./04-performance-and-patterns.md) | Why components re-render, `React.memo` (and when *not* to memoize), element-type swap trap (`<div>` ↔ `<aside>` & wrapper function identity), React Compiler overview, custom Hooks & Rules of Hooks, Error Boundaries, Portals (`createPortal`) |
| 05 | [SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md) | Server vs. Client Components (`"use client"`, `"use server"` / Server Actions), hydration & mismatch pitfalls, `<form action>`, `useFormStatus`, `use()`, `cache()`, `React.lazy` & `<Suspense>`, `flushSync`, `preconnect`, `prefetchDNS`, `preload`, `preinit` |
| — | [Flashcards Cheatsheet](./flashcards-cheatsheet.md) | Complete collapsible Q&A deck for active recall & frontend interview prep |

---

## At-a-Glance API Map

| Category | Topics & APIs Covered |
| --- | --- |
| Core Mental Model | Declarative UI, React Elements, Virtual DOM, Real DOM, Composition, Lists & Keys, Events, Controlled vs. Uncontrolled, `Fragment`, `StrictMode`, Purity & Immutability |
| Reconciler & Internals | `key` / `type` / `props` diffing, Fiber nodes, `current` & `workInProgress`, Render & Commit phases, Lanes & ~5ms `shouldYieldToHost`, Hooks linked list (`memoizedState`, `baseState`, `baseQueue`, `queue`, `next`) |
| State & Effects | `useState`, `useReducer`, `useEffect`, `useLayoutEffect`, `useSyncExternalStore` |
| Refs & DOM Access | `useRef`, `useImperativeHandle`, `forwardRef`, callback refs, `createPortal` |
| Performance | Re-render triggers, `React.memo`, element-type stability, `useMemo`, `useCallback`, React Compiler |
| Architecture & Resilience | Custom Hooks, Context (`createContext`, `useContext`), Error Boundaries, `useId`, `useDebugValue` |
| Concurrent Rendering | `useTransition`, `startTransition`, `useDeferredValue` |
| Forms, Server & React 19 | RSC vs. Client Components, `"use client"`, `"use server"`, Hydration, `<form action>`, `useActionState`, `useOptimistic`, `useFormStatus`, `use()`, `cache()` |
| Code Splitting & `react-dom` | `React.lazy`, `Suspense`, `flushSync`, `preconnect`, `prefetchDNS`, `preload`, `preinit` |

---

## Help Keep This Complete

If this guide helped you prep for an interview or understand React more deeply, **please give the repo a Star** ⭐!

Found a missing edge case, a React 19 nuance, a clearer analogy, or an improvement idea? [Open an Issue](https://github.com/SahilDoshi03/everything-software/issues/new/choose) or send a PR following [CONTRIBUTING.md](../CONTRIBUTING.md).
