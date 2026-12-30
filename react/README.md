# React Notes

Complete React reference covering fundamentals, reconciliation and Fiber internals, every major Hook, modern React 19 APIs, and `react-dom` utilities — built from personal Anki study cards and refined into an engineer-friendly guide.

---

## Learning Path

| # | Guide | What You'll Learn |
| --- | --- | --- |
| 01 | [Fundamentals](./01-fundamentals.md) | Imperative vs. declarative UI, React Elements, Virtual DOM vs. Real DOM, `<Fragment>` vs. `<>`, `StrictMode` |
| 02 | [Rendering & Fiber Internals](./02-rendering-and-fiber.md) | O(n³) → O(n) diffing (`key` → `type` → `props`), Fiber vs. Stack Reconciler, double buffering (`current` vs. `workInProgress`), Render vs. Commit phases, iterative traversal, state persistence, Hooks linked list & Hook object fields |
| 03 | [Hooks Reference](./03-hooks-reference.md) | `useReducer`, `useRef`, `useImperativeHandle`, `useMemo`, `useCallback`, `useLayoutEffect`, `useSyncExternalStore`, Context (`createContext` / `useContext`), `useId`, `useDebugValue`, `useTransition`, `useDeferredValue`, `useActionState`, `useOptimistic` |
| 04 | [Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md) | `<form action={...}>`, `useFormStatus`, `use()`, `cache()`, `React.lazy` & `Suspense`, `flushSync`, `preconnect`, `prefetchDNS` |
| — | [Flashcards Cheatsheet](./flashcards-cheatsheet.md) | All 35 Anki-style Q&A cards with collapsible answers for interview prep & active recall |

---

## At-a-Glance API Map

| Category | APIs Covered |
| --- | --- |
| Core Mental Model | Declarative UI, React Elements, Virtual DOM, Real DOM, `Fragment`, `StrictMode` |
| Reconciler & Internals | `key` / `type` / `props` diffing, Fiber nodes, `current` & `workInProgress`, Render & Commit phases, Hooks linked list (`memoizedState`, `baseState`, `baseQueue`, `queue`, `next`) |
| State & Refs | `useReducer`, `useRef`, `useImperativeHandle` |
| Memoization | `useMemo`, `useCallback`, `cache` (RSC) |
| Effects & Stores | `useLayoutEffect`, `useSyncExternalStore` |
| Context, IDs & Debugging | `createContext`, `useContext`, `useId`, `useDebugValue` |
| Concurrent Rendering | `useTransition`, `useDeferredValue` |
| Forms & Actions | `<form action>`, `useActionState`, `useOptimistic`, `useFormStatus` |
| Async & Code Splitting | `use()`, `React.lazy`, `Suspense` |
| `react-dom` Escape Hatches & Hints | `flushSync`, `preconnect`, `prefetchDNS` |
