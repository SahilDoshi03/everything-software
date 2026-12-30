# React Flashcards Cheatsheet

Quick active-recall Q&A covering **all 35 cards** from the `02-React` Anki deck (two duplicate cards on *Imperative vs. Declarative* are merged into Q1, preserving both analogies).

Click any question to reveal the answer.

---

## Fundamentals

<details>
<summary><strong>1. What is the difference between imperative and declarative design? Why is React declarative?</strong></summary>

- **Imperative ("How"):** Giving step-by-step instructions from start to finish (telling a chef step by step how to cook eggs or make a roti; manually calling `textContent` and `classList.add/remove` in vanilla JS).
- **Declarative ("What"):** Stating what the end result should look like for a given state and letting the system handle the steps (ordering sunny-side-up eggs or a roti; returning JSX from `isFollowing` state in React).

React is declarative because you declare UI as a function of state instead of writing imperative DOM mutation commands for every state transition.

→ Deep dive: [01 · Fundamentals](./01-fundamentals.md#imperative-vs-declarative-design)

</details>

<details>
<summary><strong>2. Explain React Elements.</strong></summary>

JSX compiles to `React.createElement(...)`, which returns a plain, immutable JS object describing what should be on screen:

```js
{
  $$typeof: Symbol(react.element), // Symbol.for("react.transitional.element") in React 19
  type: "div", // HTML tag string or component function ref
  key: null,   // extracted to top level
  ref: null,   // extracted to top level in React 18 (regular prop in React 19)
  props: { className: "card", children: [/* ... */] }
}
```

They are cheap to create, live purely in JS memory, and are discarded and recreated on every render.

→ Deep dive: [01 · Fundamentals](./01-fundamentals.md#react-elements)

</details>

<details>
<summary><strong>3. Explain the Virtual DOM (VDOM) and Real DOM nodes.</strong></summary>

- **Virtual DOM:** The tree of lightweight React Element objects living in JS memory.
- **Real DOM nodes:** The heavy browser objects (`HTMLDivElement`, `HTMLButtonElement`, etc.) that control what the user actually sees and interacts with.

→ Deep dive: [01 · Fundamentals](./01-fundamentals.md#virtual-dom-vdom-vs-real-dom-nodes)

</details>

<details>
<summary><strong>4. When do we actually need <code>&lt;Fragment&gt;</code> instead of <code>&lt;&gt;</code>?</strong></summary>

When you need to pass a `key` prop — e.g., when mapping over an array:

```tsx
return posts.map((post) => <Fragment key={post.id}>...</Fragment>);
```

→ Deep dive: [01 · Fundamentals](./01-fundamentals.md#fragment-vs-)

</details>

<details>
<summary><strong>5. What does React Strict Mode do?</strong></summary>

In **development mode**, it intentionally re-runs certain functions and effects twice to:
1. Catch impure functions.
2. Catch missing cleanups in Effects.

→ Deep dive: [01 · Fundamentals](./01-fundamentals.md#react-strictmode)

</details>

---

## Rendering & Fiber Internals

<details>
<summary><strong>6. How does React diff and apply updates step by step?</strong></summary>

1. **Create the new React Element tree** by calling the updated component function.
2. **Diff new elements vs. old Fiber nodes in O(n)** (down from O(n³)) in strict order:
   - **`key`** — match siblings in lists/arrays; if `key` changed, tear down old Fiber & DOM node and mount fresh.
   - **`type`** — if element type changed (`div` → `section`, `<UserPanel />` → `<AdminPanel />`), tear down the entire old subtree (wiping state and running cleanups) and mount fresh.
   - **`props`** — if `key` and `type` match, reuse the Fiber and DOM node, mark only changed attributes, and keep diffing children.
3. **Commit minimal changes** — apply only the exact needed mutations to the real DOM in one batch.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-react-diffs--applies-updates-step-by-step)

</details>

<details>
<summary><strong>7. What is React Fiber, what is its core goal, and how is it better than the Stack Reconciler?</strong></summary>

Fiber is React's reconciliation engine designed to turn rendering from one unbreakable block into **small, pauseable, prioritizable units of work**.

The old Stack Reconciler used **recursion on the JS call stack**, locking the single browser main thread until the whole tree finished (freezing clicks and animations). Fiber replaced recursion with a **linked-list tree of long-lived Fiber node objects** traversed via a `while` loop, so React can check for urgent input, save one pointer, yield to the browser, and resume later.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#what-is-react-fiber-and-why-it-replaced-the-stack-reconciler)

</details>

<details>
<summary><strong>8. Why do we have two trees of Fiber nodes? How does interruptible rendering work?</strong></summary>

React maintains:
- **`current`** — matches what is currently on screen.
- **`workInProgress`** — draft tree actively built/diffed in the background.

Two phases:
1. **Render Phase (Reconciliation):** Builds `workInProgress`, diffs old vs. new, flags changes. **Interruptible** (can pause, resume, prioritize, or abort).
2. **Commit Phase:** Applies flagged mutations to the real DOM, swaps `current = workInProgress`, runs `useLayoutEffect`. **Synchronous**.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#double-buffering-two-fiber-trees--interruptible-rendering)

</details>

<details>
<summary><strong>9. How did React traverse before Fiber vs. how does it traverse now?</strong></summary>

- **Before Fiber:** Recursed directly over VDOM React Elements using the JS call stack.
- **With Fiber:** Starts at the top Fiber node vs. top React Element, reuses on matching `type` + `key` (else creates a new Fiber), diffs props and marks updates, rewires children, then walks depth-first via pointers: **`child` → `sibling` → `return` (parent)**.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#traversal-before-fiber-vs-after-fiber)

</details>

<details>
<summary><strong>10. Since a React component is a plain JS function, how does state persist between renders?</strong></summary>

State lives on the **long-lived Fiber nodes**, not inside the component function's ephemeral call frame.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-state-persists-on-plain-js-function-components)

</details>

<details>
<summary><strong>11. How are Hooks stored on Fiber nodes?</strong></summary>

As a **linked list of Hook objects** in the exact order they are called. The function component Fiber's `memoizedState` points to the first Hook object, and each Hook object's `next` points to the next Hook.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-hooks-are-stored-on-fiber-nodes)

</details>

<details>
<summary><strong>12. Explain the Hook object and how its fields work.</strong></summary>

- `memoizedState` — current value (for `useState`) or pointer to an auxiliary object (e.g., Effect object for `useEffect`).
- `baseState` — state value right before the first skipped (low-priority) update in `baseQueue`.
- `baseQueue` — skipped/pending updates kept intact so React can run important updates immediately and replay all updates in order to produce the final consistent state.
- `queue` — circular linked list where dispatched updates arrive first.
- `next` — pointer to the next Hook object in the component.

→ Deep dive: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#the-hook-object--how-its-fields-work)

</details>

---

## Hooks

<details>
<summary><strong>13. Explain <code>useActionState</code>.</strong></summary>

`const [state, dispatchAction, isPending] = useActionState(reducerAction, initialState, permalink?)`

Updates state from an Action (with side effects). `reducerAction` receives `(prevState, actionPayload)`, multiple calls are queued, and passing `dispatchAction` straight to `<form action={dispatchAction}>` runs inside a transition automatically without calling `startTransition` manually.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#useactionstate)

</details>

<details>
<summary><strong>14. How does <code>useMemo</code> work?</strong></summary>

`const cachedValue = useMemo(fn, [dependencies])` — caches the **return value** of a zero-arg computation function until a dependency changes.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usememo)

</details>

<details>
<summary><strong>15. How does <code>useCallback</code> work?</strong></summary>

`const cachedFn = useCallback(fn, [dependencies])` — caches the **function reference** itself so React doesn't produce a brand-new reference on every render.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usecallback)

</details>

<details>
<summary><strong>16. How do you use Context in React?</strong></summary>

1. `const UserContext = createContext<User | null>(null)`
2. Wrap descendants in `<UserContext value={user}>` (or `<UserContext.Provider value={user}>` in React 18).
3. Read with `useContext(UserContext)` — ideally wrapped in a custom hook that guards against `null`.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#context-createcontext--usecontext)

</details>

<details>
<summary><strong>17. Explain <code>useDebugValue</code>.</strong></summary>

`useDebugValue(value, format?)` — displays a label for custom hooks in React DevTools (*Components → Hooks*). The optional `format(value)` function runs only when DevTools is open to avoid performance overhead.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usedebugvalue)

</details>

<details>
<summary><strong>18. How does <code>useDeferredValue</code> work?</strong></summary>

`const deferredValue = useDeferredValue(value)` — keeps UI responsive with two renders:
1. Immediate urgent render with the new `value` while `deferredValue` stays at the old stale value.
2. Interruptible background render with the new `deferredValue` after urgent updates finish. (Pair heavy children with `React.memo` to skip re-rendering them during pass 1.)

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usedeferredvalue)

</details>

<details>
<summary><strong>19. Explain <code>useId()</code>.</strong></summary>

Generates unique, hydration-safe IDs for accessibility attributes like `aria-describedby` and matching `id`.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#useid)

</details>

<details>
<summary><strong>20. Explain <code>useRef</code>.</strong></summary>

Returns `{ current }` holding a mutable value that persists across renders without triggering re-renders. Passed as `ref` to a JSX element, React populates `current` with that DOM node.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#useref)

</details>

<details>
<summary><strong>21. Explain <code>useImperativeHandle</code>.</strong></summary>

Restricts/customizes what a child exposes through a `ref` to its parent (e.g., exposing only `{ focus() }` instead of the raw `HTMLInputElement`).

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#useimperativehandle)

</details>

<details>
<summary><strong>22. Explain <code>useLayoutEffect</code>.</strong></summary>

Same as `useEffect`, except it executes **synchronously before the browser paints** — typically used for measuring DOM layout or preventing visual flicker.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#uselayouteffect)

</details>

<details>
<summary><strong>23. Explain <code>useReducer</code>.</strong></summary>

`const [state, dispatch] = useReducer(reducer, initialArg, init?)` — manages multiple/related state transitions via a Redux-style reducer function `(state, action) => newState`.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usereducer)

</details>

<details>
<summary><strong>24. Explain <code>useOptimistic</code>.</strong></summary>

`const [optimisticState, addOptimistic] = useOptimistic(state, updateFn)` — immediately shows a temporary optimistic state via `updateFn(state, value)` while the real async update runs, then automatically resets to match `state` once it finishes.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#useoptimistic)

</details>

<details>
<summary><strong>25. Explain <code>useTransition</code>.</strong></summary>

`const [isPending, startTransition] = useTransition()` — marks state updates inside `startTransition` as non-blocking, interruptible background transitions while keeping all other updates urgent.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usetransition)

</details>

<details>
<summary><strong>26. Explain <code>useSyncExternalStore</code>.</strong></summary>

`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` — subscribes to an external mutable store (used under the hood by libraries like Redux). `subscribe(listener)` adds the listener to a set and returns an unsubscribe cleanup; `getSnapshot` returns a cached/immutable snapshot; `getServerSnapshot` is required for SSR.

→ Deep dive: [03 · Hooks Reference](./03-hooks-reference.md#usesyncexternalstore)

</details>

---

## Modern APIs & `react-dom`

<details>
<summary><strong>27. How do you run a function on form submit without setting <code>onClick</code> on a button?</strong></summary>

Pass the function to the form's `action` attribute: `<form action={formAction}></form>`.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#form-action-attribute)

</details>

<details>
<summary><strong>28. Explain <code>useFormStatus</code>.</strong></summary>

`const { pending, data, method, action } = useFormStatus()` (from `react-dom`) — returns status of the parent `<form>`. Can only be called inside a **child** component of `<form>`.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#useformstatus-react-dom)

</details>

<details>
<summary><strong>29. Explain the <code>use()</code> API.</strong></summary>

Reads the value of a Promise or Context during render, integrates with Suspense & Error Boundaries, and (unlike Hooks) can be called conditionally.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#the-use-api)

</details>

<details>
<summary><strong>30. Explain the <code>cache()</code> API.</strong></summary>

Memoizes functions in React Server Components so repeated calls with the same arguments return the cached result immediately. Must be defined **outside** the component function.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#cache-api-react-server-components)

</details>

<details>
<summary><strong>31. Explain <code>React.lazy</code> and how to use it.</strong></summary>

Code-splits a component out of the main bundle until needed. Takes a function returning a dynamic `import()` Promise (default export) and should be wrapped in `<Suspense fallback={...}>`.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#reactlazy--suspense-code-splitting)

</details>

<details>
<summary><strong>32. Explain <code>flushSync</code>.</strong></summary>

`flushSync(callback)` (from `react-dom`) — executes state updates inside the callback synchronously so the real DOM updates immediately instead of batching asynchronously. Escape hatch — use sparingly.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#flushsync-react-dom)

</details>

<details>
<summary><strong>33. Explain <code>preconnect</code> in <code>react-dom</code>.</strong></summary>

`preconnect("https://example.com")` — hints the browser to eagerly open a full connection (DNS + TCP + TLS) to an origin you expect to load resources from.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#preconnect-react-dom)

</details>

<details>
<summary><strong>34. Explain <code>prefetchDNS</code> in <code>react-dom</code>.</strong></summary>

`prefetchDNS("https://example.com")` — hints the browser to eagerly resolve the IP address (DNS lookup only) of a server you expect to load resources from.

→ Deep dive: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md#prefetchdns-react-dom)

</details>
