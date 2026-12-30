# React Flashcards Cheatsheet

Complete active-recall Q&A covering all 5 React guides — ideal for interview prep and quick review.

> **Prefer Anki spaced repetition?** Download the clean `.apkg` deck from **[Latest Releases](https://github.com/SahilDoshi03/everything-software/releases/latest)** and import it into Anki (`File → Import...`).

Click any question to reveal the answer.

---

## Fundamentals

<details>
<summary><strong>1. What is the difference between imperative and declarative design? Why is React declarative?</strong></summary>

- **Imperative ("How"):** Giving step-by-step instructions to mutate state/DOM (telling a chef every step to cook eggs; calling `textContent` and `classList.add/remove` manually in vanilla JS).
- **Declarative ("What"):** Describing what the UI should look like for a given state and letting the framework handle the steps (ordering sunny-side-up eggs; returning JSX based on `isFollowing` state in React).

React is declarative because UI is modeled as `UI = f(state)` rather than manual DOM transition commands.

→ [01 · Fundamentals](./01-fundamentals.md#imperative-vs-declarative-design)

</details>

<details>
<summary><strong>2. Explain React Elements.</strong></summary>

JSX compiles to `React.createElement(...)` (or the `jsx()` runtime), returning a plain, immutable JS object describing what should appear on screen:

```js
{
  $$typeof: Symbol(react.element), // Symbol.for("react.transitional.element") in React 19
  type: "div", // HTML tag string or component function ref
  key: null,   // extracted to top level
  ref: null,   // extracted to top level in React 18; regular prop in React 19
  props: { className: "card", children: [/* ... */] }
}
```

They are cheap to create, live purely in JS memory, and are recreated on every render.

→ [01 · Fundamentals](./01-fundamentals.md#react-elements)

</details>

<details>
<summary><strong>3. Explain the Virtual DOM (VDOM) and Real DOM nodes.</strong></summary>

- **Virtual DOM:** The tree of lightweight React Element objects living in JavaScript memory.
- **Real DOM nodes:** The heavy browser objects (`HTMLDivElement`, `HTMLButtonElement`, etc.) that control what users see and interact with.

→ [01 · Fundamentals](./01-fundamentals.md#virtual-dom-vdom-vs-real-dom-nodes)

</details>

<details>
<summary><strong>4. Why does React prefer composition over inheritance, and what is the <code>children</code> bonus?</strong></summary>

Components accept read-only `props` and compose UI via `children` or named slots, keeping data flow one-way (top-down via props, upward via callbacks). Passing JSX as `children` lets a wrapper re-render without forcing the passed child elements to re-execute.

→ [01 · Fundamentals](./01-fundamentals.md#components-props--composition)

</details>

<details>
<summary><strong>5. What is the <code>0 &amp;&amp; &lt;Component /&gt;</code> trap in JSX conditional rendering?</strong></summary>

React renders nothing for `false`, `null`, and `undefined`, but renders the literal number `0` as `"0"` on screen. Always use a boolean check (`items.length > 0 && <List />`) or a ternary.

→ [01 · Fundamentals](./01-fundamentals.md#conditional-rendering)

</details>

<details>
<summary><strong>6. Why shouldn't you use array index as a React <code>key</code> on dynamic lists?</strong></summary>

When items are prepended, deleted, or reordered, array indices shift across items — causing React to match the wrong old Fiber nodes, mutate every row unnecessarily, and scramble local input/component state. Use a stable, unique data ID instead (never `Math.random()`).

→ [01 · Fundamentals](./01-fundamentals.md#lists--keys)

</details>

<details>
<summary><strong>7. What are <code>SyntheticEvent</code> and event delegation in React?</strong></summary>

React wraps native browser events in cross-browser `SyntheticEvent` objects and attaches delegated listeners at the **root container** (`createRoot`) instead of on every individual DOM element, dispatching events through the Fiber tree.

→ [01 · Fundamentals](./01-fundamentals.md#events-syntheticevent--event-delegation)

</details>

<details>
<summary><strong>8. What is the difference between controlled and uncontrolled inputs?</strong></summary>

- **Controlled:** React state is the source of truth (`value` + `onChange`). Best for live validation, formatting, and synced inputs.
- **Uncontrolled:** The DOM is the source of truth (`defaultValue`, read via `ref` or `FormData`). Best for simple forms and `<input type="file" />`.

Never switch an input between `undefined` and a defined string value.

→ [01 · Fundamentals](./01-fundamentals.md#controlled-vs-uncontrolled-inputs)

</details>

<details>
<summary><strong>9. When do you actually need <code>&lt;Fragment&gt;</code> instead of <code>&lt;&gt;</code>?</strong></summary>

Whenever you need to pass a **`key` prop** — typically when mapping over an array: `<Fragment key={post.id}>...</Fragment>`.

→ [01 · Fundamentals](./01-fundamentals.md#fragment-vs-)

</details>

<details>
<summary><strong>10. What does React <code>&lt;StrictMode&gt;</code> do?</strong></summary>

In **development mode only**, it intentionally double-runs certain functions and effects to:
1. Catch impure functions.
2. Catch missing cleanups in Effects.

→ [01 · Fundamentals](./01-fundamentals.md#react-strictmode)

</details>

<details>
<summary><strong>11. Why does React require pure renders and immutable state updates?</strong></summary>

React assumes identical inputs yield identical JSX with no render-time side effects, and checks state changes via `Object.is`. Mutating an array/object in place keeps the same reference, so React bails out and skips re-rendering.

→ [01 · Fundamentals](./01-fundamentals.md#rules-of-purity--immutability)

</details>

---

## Rendering & Fiber Internals

<details>
<summary><strong>12. How does React diff and apply updates step by step (O(n³) → O(n))?</strong></summary>

1. Call the updated component function to build a new React Element tree.
2. Walk new elements alongside old Fiber nodes in O(n) checking in strict order:
   - **`key`** — match siblings; if changed, unmount old Fiber/DOM and mount new.
   - **`type`** — if different (`div` → `section`, `<UserPanel />` → `<AdminPanel />`), tear down the entire subtree (wiping state/refs/cleanups) and mount fresh.
   - **`props`** — if `key` & `type` match, reuse Fiber & DOM node, flag changed attributes, and keep walking children.
3. Commit only the minimal flagged mutations to the real DOM in one batch.

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-react-diffs--applies-updates-step-by-step)

</details>

<details>
<summary><strong>13. What is React Fiber, what is its core goal, and how does it beat the Stack Reconciler?</strong></summary>

Fiber turns rendering from one unbreakable block into **small, pauseable, prioritizable units of work**.

The old Stack Reconciler used **recursion on the JS call stack**, locking the single browser main thread until completion. Fiber uses a **linked-list tree of long-lived Fiber node objects** walked via a `while` loop so React can pause, yield to urgent input, save one pointer, and resume later.

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#what-is-react-fiber-and-why-it-replaced-the-stack-reconciler)

</details>

<details>
<summary><strong>14. How did React traverse before Fiber vs. now?</strong></summary>

- **Before Fiber:** Recursed directly over VDOM React Elements via the JS call stack.
- **With Fiber:** Compares top Fiber vs. top React Element, reuses on matching `type` + `key`, diffs props, rewires children, then walks depth-first via pointers: **`child` → `sibling` → `return` (parent)**.

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#traversal-before-fiber-vs-after-fiber)

</details>

<details>
<summary><strong>15. Why does React keep two Fiber trees, and how do Render vs. Commit phases work?</strong></summary>

- **`current` tree** — mirrors what's on screen.
- **`workInProgress` tree** — draft tree built off-screen.

1. **Render Phase:** Builds `workInProgress`, diffs old vs. new, flags changes. **Interruptible** (pause/resume/abort), touches **zero** DOM nodes.
2. **Commit Phase:** Flushes flagged DOM mutations, swaps `root.current = workInProgress`, runs `useLayoutEffect`. **Synchronous & atomic** (zero torn UI).

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#double-buffering-two-fiber-trees--interruptible-rendering)

</details>

<details>
<summary><strong>16. What are React Lanes and how does ~5ms time slicing work?</strong></summary>

Lanes are 31-bit priority bitmasks (`SyncLane`, `InputContinuousLane`, `DefaultLane`, `TransitionLane`, `IdleLane`). In concurrent renders, React's `while (workInProgress !== null && !shouldYieldToHost())` loop yields back to the browser roughly every **~5 ms** so urgent clicks/keystrokes can preempt transitions inside a 16.6 ms (60fps) frame.

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#priority-lanes--5ms-time-slicing)

</details>

<details>
<summary><strong>17. Since a React component is a plain JS function, how does state persist between renders?</strong></summary>

State lives on the **long-lived Fiber nodes**, not inside the component function's ephemeral call frame.

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-state-persists-on-plain-js-function-components)

</details>

<details>
<summary><strong>18. How are Hooks stored on Fiber nodes?</strong></summary>

As a **singly linked list of Hook objects** on the **function component Fiber** in exact call order. `fiber.memoizedState` points to Hook 1, and each Hook's `.next` points to the next Hook (host DOM Fibers don't hold Hooks).

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-hooks-are-stored-on-fiber-nodes)

</details>

<details>
<summary><strong>19. Explain the Hook object fields (<code>memoizedState</code>, <code>baseState</code>, <code>baseQueue</code>, <code>queue</code>, <code>next</code>).</strong></summary>

- `memoizedState` — current value (e.g., `useState`) or auxiliary pointer (e.g., Effect object for `useEffect`).
- `baseState` — state right before the first skipped low-priority update in `baseQueue`.
- `baseQueue` — skipped/pending updates kept intact so React runs urgent updates immediately and rebases later passes in order.
- `queue` — circular linked list where dispatched updates arrive first.
- `next` — pointer to the next Hook object in the component.

→ [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#the-hook-object--how-its-fields-work)

</details>

---

## Hooks

<details>
<summary><strong>20. Explain <code>useState</code> snapshots, batching, and lazy initialization.</strong></summary>

- State is a **snapshot per render** — use functional updaters `setCount((prev) => prev + 1)` when chaining updates from previous state.
- React 18+ **automatically batches** multiple `setState` calls even inside Promises, timeouts, and native handlers.
- Pass a **function reference** (`useState(() => parseBigJson())`) so expensive initialization runs only on mount.

→ [03 · Hooks Reference](./03-hooks-reference.md#usestate)

</details>

<details>
<summary><strong>21. Explain <code>useReducer</code>.</strong></summary>

`const [state, dispatch] = useReducer(reducer, initialArg, init?)` — manages complex/related state transitions via a pure Redux-style reducer `(state, action) => newState`.

→ [03 · Hooks Reference](./03-hooks-reference.md#usereducer)

</details>

<details>
<summary><strong>22. How does <code>useEffect</code> work, and when should you NOT use it?</strong></summary>

Synchronizes a component with an external system after paint. Return a cleanup function to abort fetches, clear timers, or remove listeners; declare every reactive dependency to avoid stale closures.

**Don't** use `useEffect` to derive state from props/state (compute inline), handle user events (use handlers), or reset state on prop change (pass a `key`).

→ [03 · Hooks Reference](./03-hooks-reference.md#useeffect)

</details>

<details>
<summary><strong>23. Explain <code>useLayoutEffect</code>.</strong></summary>

Identical to `useEffect`, except it runs **synchronously after DOM mutations and before the browser paints** — used for measuring layout or avoiding visual flicker.

→ [03 · Hooks Reference](./03-hooks-reference.md#uselayouteffect)

</details>

<details>
<summary><strong>24. Explain <code>useSyncExternalStore</code>.</strong></summary>

`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` — subscribes to an external mutable store without tearing (used under the hood by Redux/Zustand). `subscribe` returns an unsubscribe cleanup; `getSnapshot` must return a cached/immutable reference; `getServerSnapshot` is required for SSR.

→ [03 · Hooks Reference](./03-hooks-reference.md#usesyncexternalstore)

</details>

<details>
<summary><strong>25. Explain <code>useRef</code> and callback refs.</strong></summary>

- `useRef` returns `{ current }` for a mutable value persisting across renders without triggering re-renders (auto-populated with the DOM node when passed as `ref`).
- **Callback refs** pass a function `(node) => { ... }`; in React 19, you can return a cleanup function directly from a callback ref.

→ [03 · Hooks Reference](./03-hooks-reference.md#refs)

</details>

<details>
<summary><strong>26. Explain <code>useImperativeHandle</code> (and <code>forwardRef</code> in React 18 vs. 19).</strong></summary>

Restricts/customizes what a child exposes through a `ref` to its parent (e.g., exposing only `{ focus() }` instead of the raw `<input>`). React 19 accepts `ref` as a regular prop; React 18 and earlier require `forwardRef`.

→ [03 · Hooks Reference](./03-hooks-reference.md#useimperativehandle)

</details>

<details>
<summary><strong>27. What is the difference between <code>useMemo</code> and <code>useCallback</code>?</strong></summary>

- `useMemo(fn, deps)` caches the **return value** of calling `fn()`.
- `useCallback(fn, deps)` caches the **function reference** `fn` itself (equivalent to `useMemo(() => fn, deps)`).

→ [03 · Hooks Reference](./03-hooks-reference.md#performance--memoization)

</details>

<details>
<summary><strong>28. How do you use Context in React, and what is its re-render caveat?</strong></summary>

1. `const UserContext = createContext<User | null>(null)`
2. Provide via `<UserContext value={user}>` (React 19+) or `<UserContext.Provider value={user}>` (React 18).
3. Consume with `useContext` (ideally wrapped in a custom hook guarding `null`) or `use()` in React 19.

Caveat: every consumer re-renders whenever the provider `value` reference changes (`Object.is`).

→ [03 · Hooks Reference](./03-hooks-reference.md#context-createcontext--usecontext)

</details>

<details>
<summary><strong>29. Explain <code>useId()</code>.</strong></summary>

Generates unique, hydration-safe IDs for accessibility attributes (`aria-describedby`, `htmlFor`/`id`). Do **not** use it for list `key` props.

→ [03 · Hooks Reference](./03-hooks-reference.md#useid)

</details>

<details>
<summary><strong>30. Explain <code>useDebugValue</code>.</strong></summary>

`useDebugValue(value, format?)` — labels custom hooks inside React DevTools (*Components → Hooks*). The optional `format` callback runs only when DevTools is open.

→ [03 · Hooks Reference](./03-hooks-reference.md#usedebugvalue)

</details>

<details>
<summary><strong>31. Explain <code>useTransition</code> &amp; standalone <code>startTransition</code>.</strong></summary>

`const [isPending, startTransition] = useTransition()` marks updates inside `startTransition` as non-blocking, interruptible background transitions so urgent input stays responsive. Standalone `startTransition` can be imported outside components when you don't need `isPending`.

→ [03 · Hooks Reference](./03-hooks-reference.md#usetransition--starttransition)

</details>

<details>
<summary><strong>32. How does <code>useDeferredValue</code> work?</strong></summary>

`const deferredValue = useDeferredValue(value)` performs two renders: an immediate urgent render with the new `value` (stale `deferredValue`), followed by an interruptible background render with the new `deferredValue`. Wrap the heavy child in `React.memo` to skip re-rendering it during pass 1.

→ [03 · Hooks Reference](./03-hooks-reference.md#usedeferredvalue)

</details>

<details>
<summary><strong>33. Explain <code>useActionState</code>.</strong></summary>

`const [state, dispatchAction, isPending] = useActionState(reducerAction, initialState, permalink?)` — updates state from an Action (`reducerAction(prevState, actionPayload)`), queues repeated triggers, and automatically runs in a transition when wired to `<form action={dispatchAction}>`.

→ [03 · Hooks Reference](./03-hooks-reference.md#useactionstate)

</details>

<details>
<summary><strong>34. Explain <code>useOptimistic</code>.</strong></summary>

`const [optimisticState, addOptimistic] = useOptimistic(state, updateFn)` — immediately shows an optimistic state while an async action runs, then automatically reconciles back to `state` once the action settles.

→ [03 · Hooks Reference](./03-hooks-reference.md#useoptimistic)

</details>

---

## Performance & Patterns

<details>
<summary><strong>35. What are the 3 reasons a React component re-renders?</strong></summary>

1. Its own state changes.
2. Its parent component re-renders (even if props didn't change).
3. A Context it consumes changes value.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#why-components-re-render)

</details>

<details>
<summary><strong>36. When does <code>React.memo</code> help, and what breaks it?</strong></summary>

`React.memo` skips re-rendering a component when its parent re-renders and all props are shallowly equal (`Object.is`). Inline object/array/function literals create new references every render and defeat it — stabilize props with `useMemo`/`useCallback`, push state down, or pass JSX as `children`.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#reactmemo-and-when-not-to-memoize)

</details>

<details>
<summary><strong>37. Why does swapping <code>&lt;div&gt;</code> for <code>&lt;aside&gt;</code> (or <code>MobileLayout</code> for <code>DesktopLayout</code>) wipe child state?</strong></summary>

React compares `element.type` before calling either component. A changed tag or component function reference triggers a full subtree teardown (wiping state, refs, and DOM nodes) and remounts from zero. Keep one stable type and pass `className` / `mode` as a prop — and never declare components inside other components.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#the-element-type-swap-trap-accidental-subtree-remounts)

</details>

<details>
<summary><strong>38. What does the React Compiler do?</strong></summary>

It's a build-time compiler that automatically memoizes values, callbacks, and JSX subtrees for code following the Rules of React — removing most manual `useMemo`, `useCallback`, and `React.memo` boilerplate.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#react-compiler-auto-memoization)

</details>

<details>
<summary><strong>39. What are the two Rules of Hooks?</strong></summary>

1. Only call Hooks at the **top level** (no conditions, loops, nested functions, or early returns).
2. Only call Hooks from **React function components or custom Hooks**.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#custom-hooks--rules-of-hooks)

</details>

<details>
<summary><strong>40. What do Error Boundaries catch — and what do they NOT catch?</strong></summary>

They catch errors thrown during **render, lifecycle methods, and constructors** in child trees (`getDerivedStateFromError` / `componentDidCatch` or `react-error-boundary`). They do **not** catch errors inside event handlers, arbitrary async callbacks, SSR itself, or inside the boundary itself.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#error-boundaries)

</details>

<details>
<summary><strong>41. What does <code>createPortal</code> do, and how does event bubbling behave?</strong></summary>

`createPortal(children, domNode)` renders children into a different real DOM container (e.g., `document.body` for modals/tooltips) while keeping them inside their logical React tree — so Context and React event bubbling still propagate through the React parent.

→ [04 · Performance & Patterns](./04-performance-and-patterns.md#portals-createportal)

</details>

---

## SSR, Modern APIs & `react-dom`

<details>
<summary><strong>42. Server Components vs. Client Components (and <code>"use client"</code> / <code>"use server"</code>)?</strong></summary>

- **Server Components** run only on the server (can be `async`, read DB/secrets, ship zero JS) and cannot use state, effects, or event handlers.
- **`"use client"`** marks the boundary where Client Components begin (state, effects, interactivity, bundled to browser).
- **`"use server"`** exposes an async **Server Action** callable from forms/clients — always validate inputs and authorize just like a public HTTP endpoint.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#server-components-vs-client-components-rsc)

</details>

<details>
<summary><strong>43. What is hydration, and what causes hydration mismatch errors?</strong></summary>

`hydrateRoot` attaches React Fibers and event listeners onto server-rendered HTML without recreating DOM nodes. Mismatches occur when initial client output differs from SSR HTML (e.g., `Date.now()`, `Math.random()`, reading `window`/`localStorage` during render, or invalid nested HTML).

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#hydration--mismatch-pitfalls)

</details>

<details>
<summary><strong>44. How do you run a function on form submit without <code>onClick</code> on a button?</strong></summary>

Pass the function directly to the form's `action` attribute: `<form action={formAction}>`.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#form-action-attribute)

</details>

<details>
<summary><strong>45. Explain <code>useFormStatus</code>.</strong></summary>

`const { pending, data, method, action } = useFormStatus()` (`react-dom`) reports status of the parent `<form>`. Must be called inside a **child** component rendered inside `<form>`.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#useformstatus-react-dom)

</details>

<details>
<summary><strong>46. Explain the <code>use()</code> API.</strong></summary>

Reads a Promise or Context during render, integrates with `<Suspense>` and Error Boundaries, and (unlike Hooks) can be called conditionally. Always pass a stable/cached Promise.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#the-use-api)

</details>

<details>
<summary><strong>47. Explain the <code>cache()</code> API.</strong></summary>

Memoizes function results per request/render tree in React Server Components so repeated calls with matching args return instantly. Define `cache(...)` **outside** the component function.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#cache-api-react-server-components)

</details>

<details>
<summary><strong>48. Explain <code>React.lazy</code> &amp; <code>&lt;Suspense&gt;</code>.</strong></summary>

Code-splits a component out of the main bundle until rendered. Takes a loader returning a dynamic `import()` Promise (default export) and should be wrapped in `<Suspense fallback={...}>`.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#reactlazy--suspense-code-splitting)

</details>

<details>
<summary><strong>49. Explain <code>flushSync</code>.</strong></summary>

`flushSync(callback)` (`react-dom`) forces updates inside the callback to commit synchronously to the real DOM instead of batching asynchronously. Escape hatch — use sparingly.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#flushsync-react-dom)

</details>

<details>
<summary><strong>50. Compare <code>prefetchDNS</code>, <code>preconnect</code>, <code>preload</code>, and <code>preinit</code> in <code>react-dom</code>.</strong></summary>

- `prefetchDNS` — DNS lookup only (lightest weight).
- `preconnect` — DNS + TCP + TLS handshake for imminent origins.
- `preload` — downloads a resource early (`font`, `image`, `style`, `script`) without executing it.
- `preinit` — downloads **and** executes/applies a critical script or stylesheet early.

→ [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md#browser-resource-hints-react-dom)

</details>
