# 03 · React Hooks Reference

A complete reference for React's built-in Hooks — grouped by purpose: state, effects & external stores, refs, memoization, context, utilities, concurrent rendering, and React 19 Actions.

> For how Hooks are stored internally on Fiber nodes as a linked list (`memoizedState`, `baseState`, `baseQueue`, `queue`, `next`), see [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md#how-hooks-are-stored-on-fiber-nodes).

---

## State

### `useState`

Declares a state variable scoped to a component instance.

```ts
const [state, setState] = useState(initialStateOrFn);
```

Key mechanics every React engineer should know:

1. **State is a snapshot per render:** Calling `setCount(count + 1)` three times in one click handler reads the **same** `count` snapshot (`0`) all three times → result is `1`, not `3`.
2. **Use functional updaters when deriving from previous state:**
   ```ts
   setCount((prev) => prev + 1);
   setCount((prev) => prev + 1);
   setCount((prev) => prev + 1); // Result: 3
   ```
3. **Automatic batching (React 18+):** Multiple `setState` calls inside event handlers, `setTimeout`, Promises, and native event listeners are batched into a single re-render.
4. **Lazy initialization:** Pass a function reference (don't call it!) when initial state is expensive:
   ```ts
   // BAD — runs parseBigJson() on EVERY render
   const [data, setData] = useState(parseBigJson());

   // GOOD — React calls it only once on initial mount
   const [data, setData] = useState(() => parseBigJson());
   ```
5. **Bails out on identical values:** React compares old vs. new state with `Object.is` — always return a new object/array reference rather than mutating in place.

---

### `useReducer`

Similar to a reducer in Redux: centralizes multiple or complex related state transitions in one pure function.

```ts
const [state, dispatch] = useReducer(reducer, initialArg, init?);
```

- **`state`** — current state.
- **`dispatch`** — accepts an action object and calls `reducer`.
- **`reducer`** — pure function `(state, action) => newState`.
- **`init`** *(optional)* — initializer taking `initialArg` and returning initial state.

```tsx
import { useReducer } from "react";

const reducer = (state: number, action: { type: "increment" }) => {
  return state + 1;
};

export default function Counter() {
  const [count, dispatch] = useReducer(reducer, 0);

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
    </>
  );
}
```

> [!TIP]
> Reach for `useReducer` when next state depends on previous state across several fields, when multiple event handlers mutate the same state machine, or when you want to test transition logic as a pure function outside React.

---

## Effects & External Stores

### `useEffect`

Synchronizes a React component with an **external system** (network subscriptions, timers, DOM listeners, browser APIs, analytics) *after* the browser paints.

```ts
useEffect(() => {
  const controller = new AbortController();
  fetchUser(userId, controller.signal).then(setUser);

  // Cleanup runs before the next effect execution AND on unmount
  return () => controller.abort();
}, [userId]); // Dependency array
```

#### Dependency Array Modes

| Dependency Argument | When the Effect Runs |
| --- | --- |
| `[a, b]` | On mount, and whenever `a` or `b` changes (`Object.is`) |
| `[]` | Once after initial mount (cleanup runs on unmount) |
| *(omitted)* | After **every** render (usually a bug — avoid unless intentional) |

#### Common Pitfalls

- **Stale closures:** Omitting a reactive value read inside the effect causes it to keep seeing the value from an older render. Always declare every reactive value used inside (or use functional updaters like `setCount((c) => c + 1)`).
- **Missing cleanup:** Always clear `setInterval` / `setTimeout`, remove event listeners, close WebSockets, and abort stale `fetch` calls to prevent memory leaks and race conditions.
- **When *NOT* to use `useEffect`:**
  - Deriving state from props/state → compute inline during render (or `useMemo` if expensive).
  - Handling user interactions → put logic directly in the event handler.
  - Resetting state when a prop changes → pass a `key` to the child (`<Profile key={userId} />`).

---

### `useLayoutEffect`

Identical signature to `useEffect`, except it fires **synchronously after DOM mutations and before the browser paints**.

- Used for **measuring DOM layout** (e.g., tooltip width/bounds) or repositioning elements before a visual flicker occurs.

> [!WARNING]
> Because `useLayoutEffect` blocks painting, prefer `useEffect` by default and use `useLayoutEffect` only when synchronous measurement or flicker prevention requires it.

---

### `useSyncExternalStore`

Safely subscribes a React component to an external (non-React) mutable store without tearing during concurrent renders. Most apps don't call it directly — libraries like Redux and Zustand use it under the hood.

```ts
const snapshot = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?);
```

- **`subscribe(listener)`** — registers `listener` (e.g., in a `Set`) and returns an unsubscribe cleanup function. Invoke all listeners whenever external state updates.
- **`getSnapshot()`** — returns the current store snapshot on the client.
- **`getServerSnapshot()`** *(required for SSR)* — returns the initial snapshot during server rendering and hydration.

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
> `getSnapshot` must return a **cached/immutable** value while the store is unchanged. Returning a brand-new object/array on every call causes an infinite re-render loop.

---

## Refs

### `useRef`

Holds a **mutable** value that **persists across renders** without triggering a re-render when changed.

- Returns `{ current: initialValue }`.
- Passing a ref to a JSX element (`<input ref={inputRef} />`) lets React automatically populate `inputRef.current` with that DOM node on mount (and reset it to `null` on unmount).

```tsx
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current?.focus(); // Imperative focus without re-rendering
```

### Callback Refs

Instead of `{ current }`, you can pass a **function** as `ref` — React calls it when the DOM node attaches (and in React 19, you can return a cleanup function directly!):

```tsx
<div
  ref={(node) => {
    if (!node) return;
    const observer = new ResizeObserver(handleResize);
    observer.observe(node);
    return () => observer.disconnect(); // React 19 cleanup function!
  }}
/>
```

> [!TIP]
> Use `useState` when a change should update the screen. Use `useRef` for DOM handles, timer IDs, or mutable instance values that shouldn't trigger re-renders.

---

### `useImperativeHandle`

Restricts or customizes what a child component exposes to a parent's `ref` — exposing only chosen methods instead of the raw DOM node (or exposing any custom imperative handle).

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

> [!NOTE]
> **React 19 vs. React 18:** React 19 lets function components accept `ref` directly as a regular prop (as above). In React 18 and earlier, wrap the component with **`forwardRef((props, ref) => ...)`**.

---

## Performance & Memoization

### `useMemo`

Caches the **return value** of a zero-argument calculation function between re-renders until a dependency changes.

```ts
const cachedValue = useMemo(fn, [dependencies]);
```

### `useCallback`

Caches a **function reference** between re-renders so JavaScript doesn't allocate a new function identity on every render.

```ts
const cachedFn = useCallback(fn, [dependencies]);
```

| Hook | What It Caches | Typical Use |
| --- | --- | --- |
| `useMemo(fn, deps)` | **Result** (return value) of `fn()` | Expensive derived calculations; stable object/array props |
| `useCallback(fn, deps)` | **Function reference** `fn` itself | Stable callbacks for `React.memo` children or Hook dependency arrays |

> [!TIP]
> Remember: `useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`. See [04 · Performance & Patterns](./04-performance-and-patterns.md) for when memoization helps vs. hurts.

---

## Context, Accessibility IDs & Debugging

### Context (`createContext` + `useContext`)

Share state across a subtree without prop drilling:

1. **Create** the Context:
   ```ts
   const UserContext = createContext<User | null>(null);
   ```
2. **Provide** a value:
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
3. **Consume** (ideally wrapped in a custom hook that guards against `null`):
   ```ts
   export function useUser() {
     const user = useContext(UserContext);
     if (!user) throw new Error("useUser must be used within a UserContext provider");
     return user;
   }
   ```

> [!WARNING]
> Every consumer of a Context re-renders whenever the provider's `value` reference changes (`Object.is`). Memoize object values with `useMemo` or split fast-changing state from stable state/dispatch contexts. In React 19+, you can also read Context conditionally with [`use()`](./05-ssr-modern-apis-and-react-dom.md#the-use-api).

---

### `useId`

Generates unique, SSR-hydration-safe IDs for accessibility attributes (`aria-describedby`, `htmlFor`/`id`).

```tsx
const passwordHintId = useId();

return (
  <>
    <input type="password" aria-describedby={passwordHintId} />
    <p id={passwordHintId}>Must be at least 8 characters.</p>
  </>
);
```

> [!NOTE]
> Do **not** use `useId()` to generate `key` props in lists — keys should come from your data IDs.

---

### `useDebugValue`

Displays a readable label next to a custom hook in **React DevTools** (*Components → Hooks*).

```ts
useDebugValue(value, format?);
```

- The optional `format(value)` function runs **only when React DevTools is open**, avoiding runtime overhead in normal sessions.

---

## Concurrent Rendering

### `useTransition` & `startTransition`

Marks state updates as non-blocking, interruptible **transitions** so heavy UI updates never freeze urgent interactions like typing or clicking.

```ts
const [isPending, startTransition] = useTransition();
```

- Wrap lower-priority state updates in `startTransition(() => { ... })` (React 19 also supports `async` functions inside `startTransition`).
- Updates outside `startTransition` execute urgently as usual.
- `isPending` is `true` while the transition is still pending.
- Need a transition outside a React component? Import standalone `startTransition` directly from `"react"` (no `isPending` flag).

---

### `useDeferredValue`

Defers updating a non-urgent value so urgent updates (like typing into a search box) stay snappy.

```ts
const deferredValue = useDeferredValue(value);
```

When `value` changes, React runs two passes:

1. **Urgent render** with the new `value` (updating the `<input>` immediately) while `deferredValue` keeps the previous stale value.
2. **Interruptible background render** with the new `deferredValue` after urgent work finishes.

> [!NOTE]
> Wrap the heavy child receiving `deferredValue` in **`React.memo`** so React skips re-rendering it during pass #1 (otherwise it re-renders twice unnecessarily).

---

## React 19 Actions & Optimistic UI

### `useActionState`

Updates component state based on the result of an Action (including form actions and async side effects).

```ts
const [state, dispatchAction, isPending] = useActionState(
  reducerAction,
  initialState,
  permalink?
);
```

- **`state`** — current state (`initialState`, then the latest return value of `reducerAction`).
- **`dispatchAction`** — invokes the action with an optional `actionPayload` (or `FormData` when attached to `<form action={dispatchAction}>`).
- **`isPending`** — `true` while the action transition is running.
- **`reducerAction(prevState, actionPayload)`** — computes and returns the next state.
- **`permalink`** *(optional)* — URL for progressive enhancement before JS hydration finishes.

Multiple triggers are **queued** in order, and passing `dispatchAction` directly to `<form action={...}>` automatically runs inside a transition without calling `startTransition` manually.

---

### `useOptimistic`

Shows an **immediate optimistic UI update** while the real async request completes in the background.

```ts
const [optimisticState, addOptimistic] = useOptimistic(state, updateFn);
```

- **`optimisticState`** — mirrors `state` when idle, and shows the optimistic result while an async transition/action is pending.
- **`addOptimistic(payload)`** — passes a temporary payload to `updateFn`.
- **`updateFn(currentState, optimisticValue)`** — pure reducer-like function returning the temporary optimistic state.

Once the async action settles and real `state` updates (or fails), `optimisticState` automatically reconciles back to `state`.

---

Previous: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md) · Next: [04 · Performance & Patterns](./04-performance-and-patterns.md)
