# 03 · React Hooks Reference

A concise, engineer-focused reference for every Hook covered so far — grouped by mental model: state & refs, memoization, effects & external stores, context & utilities, concurrent rendering, and React 19 Actions.

> For how Hooks are stored internally on Fiber nodes as a linked list (`memoizedState`, `baseState`, `baseQueue`, `queue`, `next`), see [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-hooks-are-stored-on-fiber-nodes).

---

## State & Refs

### `useReducer`

Similar to a reducer in Redux and serves the same purpose: centralizing complex or related state transitions in one place.

```ts
const [state, dispatch] = useReducer(reducer, initialArg, init?);
```

- **`state`** — the current state.
- **`dispatch`** — takes an object (called an *action*) and invokes `reducer`.
- **`reducer`** — pure function `(state, action) => newState`.
- **`init`** *(optional)* — initializer function that takes `initialArg` and returns the initial state (useful for lazy/expensive initial state computation).

```tsx
import { useReducer } from "react";

const reducer = (state: number, action: { type: "increment" }) => {
  return state + 1; // Returns new state
};

export default function Counter() {
  const [count, dispatch] = useReducer(reducer, 0); // Initial state = 0

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
    </>
  );
}
```

---

### `useRef`

Stores a **mutable** value that **persists across renders** without triggering a re-render when updated.

- Returns a plain object with a single property: `{ current: initialValue }`.
- When you pass a ref to a JSX element (`<input ref={inputRef} />`), React automatically sets `inputRef.current` to the underlying DOM node on mount (and back to `null` on unmount).

```tsx
const inputRef = useRef<HTMLInputElement>(null);
// Focus without causing a re-render:
inputRef.current?.focus();
```

> [!TIP]
> Use `useState` for values that should update the UI when changed. Use `useRef` for DOM node handles, timer IDs, or previous values that persist across renders without re-rendering.

---

### `useImperativeHandle`

Customizes the ref handle exposed from a child component to its parent so the parent only receives specific methods or values instead of full access to the underlying DOM node. (Technically, you can expose any custom object from child to parent.)

```tsx
import { useImperativeHandle, useRef, type Ref } from "react";

type InputHandle = { focus: () => void };
type MyCompProps = { inputRef: Ref<InputHandle> };

const MyComp = ({ inputRef }: MyCompProps) => {
  const localRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(
    inputRef,
    () => ({
      focus() {
        localRef.current?.focus();
      },
    }),
    []
  );

  return <input ref={localRef} />;
};
```

Here, `inputRef` in the parent only gets access to `focus()`, not the full `HTMLInputElement`.

> [!NOTE]
> **React 19 vs. React 18:** Passing `ref` directly as a regular prop (as above) works in **React 19+**. In React 18 and earlier, wrap the child component in `forwardRef((props, ref) => ...)`.

---

## Performance & Memoization

### `useMemo`

Caches the **return value** of a calculation function between re-renders.

```ts
const cachedValue = useMemo(fn, [dependencies]);
```

- `fn` takes **no parameters** and computes and returns the value to cache.
- React recomputes `fn()` only when a value in `[dependencies]` changes (compared via `Object.is`).

---

### `useCallback`

Caches a **function reference** between re-renders.

```ts
const cachedFn = useCallback(fn, [dependencies]);
```

Because JavaScript creates a brand-new function reference on every render, `useCallback` preserves referential equality — useful when passing callbacks to `React.memo` children or listing them in Hook dependency arrays.

| Hook | What It Caches | Typical Use |
| --- | --- | --- |
| `useMemo(fn, deps)` | **Result** (return value) of calling `fn()` | Skipping expensive derived calculations; keeping computed objects/arrays referentially stable |
| `useCallback(fn, deps)` | **Function reference** `fn` itself | Preventing unnecessary re-renders of memoized children or effect re-runs caused by new function identity |

---

## Effects & External Stores

### `useLayoutEffect`

Identical signature to `useEffect`, except it runs **synchronously after DOM mutations and before the browser paints the screen**.

- Primarily used for **measuring layout** (e.g., tooltip width/position) or applying immediate visual adjustments before the user sees a flicker.

> [!WARNING]
> Because `useLayoutEffect` blocks browser paint, prefer `useEffect` by default and reach for `useLayoutEffect` only when visual flicker or synchronous DOM measurement requires it.

---

### `useSyncExternalStore`

Subscribes a React component to an external (non-React) mutable store safely — preventing tearing during concurrent rendering. Most app developers won't call this directly; libraries like Redux use it under the hood.

```ts
const snapshot = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?);
```

- **`subscribe(listener)`** — registers a callback listener (e.g., in a `Set`) and returns an unsubscribe cleanup function. Whenever external state changes, invoke every listener so React re-renders subscribers.
- **`getSnapshot()`** — returns the current store value (snapshot) on the client.
- **`getServerSnapshot()`** *(optional, required for SSR)* — returns the initial snapshot when rendered on the server (and during hydration).

```ts
type Todo = { id: number; todo: string };

let todos: Todo[] = [];
const listeners = new Set<() => void>();

export const getTodos = () => todos;

export const subscribe = (listener: () => void) => {
  listeners.add(listener);
  return () => listeners.delete(listener);
};

export const addTodo = (todo: string) => {
  todos = [...todos, { id: Date.now(), todo }];
  listeners.forEach((listener) => listener());
};
```

> [!WARNING]
> `getSnapshot` must return a **cached/immutable** value when the underlying store hasn't changed (don't allocate a fresh object/array inside `getSnapshot` on every call, or React will loop infinitely).

---

## Context, Accessibility IDs & Debugging

### Context (`createContext` + `useContext`)

Share state across a component tree without prop drilling in 3 steps:

1. **Create** the Context:
   ```ts
   const UserContext = createContext<User | null>(null);
   ```
2. **Provide** a value to descendants that need it:
   ```tsx
   // React 19+
   <UserContext value={user}>
     <Profile />
   </UserContext>

   // React 18 and earlier
   <UserContext.Provider value={user}>
     <Profile />
   </UserContext.Provider>
   ```
3. **Consume** the Context (preferably wrapped in a custom hook that handles the `null` case):
   ```ts
   export function useUser() {
     const user = useContext(UserContext);
     if (!user) throw new Error("useUser must be used within a UserContext provider");
     return user;
   }
   ```

> [!TIP]
> In React 19+, you can also read Context with the [`use()` API](./04-modern-apis-and-react-dom.md#the-use-api) — unlike `useContext`, `use()` can even be called conditionally.

---

### `useId`

Generates unique, stable IDs suitable for accessibility attributes (and SSR hydration-safe).

```tsx
const passwordHintId = useId();

return (
  <>
    <input type="password" aria-describedby={passwordHintId} />
    <p id={passwordHintId}>Must be at least 8 characters.</p>
  </>
);
```

---

### `useDebugValue`

Adds a readable label to custom hooks inside **React DevTools** (*Components → Hooks*).

```ts
useDebugValue(value, format?);
```

- **`value`** — the raw value to inspect (or pass to `format`).
- **`format`** *(optional)* — a formatting function that runs **only when React DevTools is open**, so expensive formatting has zero performance cost during normal usage.

The raw `value` — or the return value of `format(value)` if provided — is displayed next to the custom hook in React DevTools.

---

## Concurrent Rendering

### `useTransition`

Marks state updates as non-blocking, interruptible **transitions** so background rendering doesn't freeze urgent UI updates like typing or clicking.

```ts
const [isPending, startTransition] = useTransition();
```

- Wrap lower-priority state updates inside `startTransition(() => { ... })`.
- Everything outside `startTransition` runs at urgent priority immediately.
- `isPending` is `true` while the transition is still rendering in the background.

---

### `useDeferredValue`

Delays updating a derived/non-urgent value to keep the UI responsive during rapid changes (e.g., typing into a filter/search input).

```ts
const deferredValue = useDeferredValue(value);
```

When state changes, two passes happen:

1. **Immediate (urgent) re-render** with the new `value` (so the `<input>` updates instantaneously), while `deferredValue` still holds the **previous stale value**.
2. **Background (interruptible) re-render** with the new `deferredValue` after urgent updates finish. If the user types again mid-render, React interrupts and restarts with the latest value.

Example — filtering a large list based on search input:

- Typing updates the input immediately while the list stays responsive using the previous `deferredValue`.
- Then React renders the updated list in the background as an interruptible render.

> [!NOTE]
> To actually skip re-rendering the heavy child during pass #1 (urgent render), wrap that child in **`React.memo`** so React sees its `deferredValue` prop hasn't changed yet and reuses the previous output.

---

## React 19 Actions & Optimistic UI

### `useActionState`

Updates component state based on the result of an Action (including form actions and side effects).

```ts
const [state, dispatchAction, isPending] = useActionState(
  reducerAction,
  initialState,
  permalink?
);
```

- **`state`** — current state (starts as `initialState`, then becomes the last value returned by `reducerAction`).
- **`dispatchAction`** — function to invoke the action (inside `startTransition` or directly as `<form action={dispatchAction}>`). Accepts an `actionPayload` argument (e.g., `FormData` for forms).
- **`isPending`** — `true` while `dispatchAction` is executing (i.e., the transition is pending).
- **`reducerAction(prevState, actionPayload)`** — runs when `dispatchAction` is called and returns the next state.
- **`permalink`** *(optional)* — URL for progressive enhancement before JS hydration finishes.

Key behavior:

- Multiple triggered actions are **queued** and processed sequentially.
- When you pass `dispatchAction` directly to `<form action={dispatchAction}>`, you **don't** need to wrap it in `startTransition` manually — React automatically runs form actions inside a transition.

---

### `useOptimistic`

Shows an **immediate optimistic UI update** while the real async update is still running in the background.

```ts
const [optimisticState, addOptimistic] = useOptimistic(state, updateFn);
```

- **`optimisticState`** — starts as a copy of `state` (and mirrors `state` when no action is pending).
- **`addOptimistic`** *(similar to `dispatch` in `useReducer`)* — accepts an optimistic payload and passes it to `updateFn` to apply a temporary optimistic state.
- **`updateFn(currentState, optimisticValue)`** — pure function (like a reducer) that merges the temporary update into `currentState` and returns the optimistic state.

Once the real `state` finishes updating (and the async action/transition settles), `optimisticState` automatically resets to match the authoritative `state`.

---

Previous: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md) · Next: [04 · Modern APIs & `react-dom`](./04-modern-apis-and-react-dom.md)
