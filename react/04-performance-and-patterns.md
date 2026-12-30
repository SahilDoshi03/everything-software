# 04 · Performance & Architecture Patterns

Why components re-render, how to avoid wasted subtree work and accidental remounts, what the React Compiler automates, and essential architecture patterns (Custom Hooks, Error Boundaries, Portals).

---

## Why Components Re-render

A React component re-renders for exactly **three** reasons:

1. **Its own state changed** (`useState`, `useReducer`, `useSyncExternalStore` snapshot change).
2. **Its parent component re-rendered** (default React behavior — *even if the child's props didn't change!*).
3. **A Context it consumes changed value** (any `Object.is` change on the provider's `value` prop).

> [!NOTE]
> **Re-rendering ≠ DOM mutation.** A re-render means React calls your component function again and diffs its new React Elements against the previous Fiber tree. If nothing changed in the output, React touches zero real DOM nodes — though expensive render logic or huge unmemoized trees can still burn CPU.

---

## `React.memo` (and When *Not* to Memoize)

`React.memo` wraps a component so React skips re-rendering it when its parent re-renders **and** every prop is shallowly equal (`Object.is`) to the previous render.

```tsx
const Chart = React.memo(function Chart({ data }: { data: Point[] }) {
  return /* expensive SVG / canvas chart */;
});
```

### Common Trap: Unstable References Break `React.memo`

```tsx
function Dashboard() {
  const [filter, setFilter] = useState("");
  // New object and new function identity on EVERY render → React.memo is defeated!
  return <Chart options={{ smooth: true }} onSelect={() => {}} />;
}
```

Fix it by stabilizing non-primitive props with `useMemo` / `useCallback` (or moving static objects outside the component).

### When *Not* to Memoize

- **Cheap leaf components** — shallow prop comparison can cost more than just re-rendering a tiny JSX snippet.
- **Components whose props change on almost every render** — you pay the comparison cost *and* still re-render.
- **State/composition can solve it first** — **push state down** into the smallest leaf that needs it, or **pass heavy JSX as `children`** so parent state updates never recreate those child element objects.

---

## The Element-Type Swap Trap (Accidental Subtree Remounts)

When React diffs two renders, it checks `element.type` **before** calling any component function or comparing props. Changing `element.type` tears down the **entire subtree** — wiping state, refs, focus, scroll position, and video playback — and remounts from zero.

### Trap 1: Swapping HTML Tags

```tsx
// BAD — type flips between "div" and "aside" → FULL SUBTREE TEARDOWN
function PlayerCard({ isPinned }: { isPinned: boolean }) {
  if (isPinned) {
    return (
      <aside className="player pinned">
        <VideoPlayer /> {/* Unmounted! Playback, state & refs wiped */}
      </aside>
    );
  }
  return (
    <div className="player">
      <VideoPlayer />
    </div>
  );
}

// GOOD — keep one stable element type and toggle className / data-*
const VideoPlayer = React.memo(function VideoPlayer() {
  return /* heavy player UI */;
});

function PlayerCard({ isPinned }: { isPinned: boolean }) {
  return (
    <div className={isPinned ? "player pinned" : "player"}>
      <VideoPlayer /> {/* DOM node kept · props unchanged → skipped */}
    </div>
  );
}
```

### Trap 2: Picking Between Two Wrapper Component Functions

```tsx
// BAD — even if BOTH return <div>, React compares function identity first
// (MobileLayout !== DesktopLayout) → unmounts VideoPlayer on resize!
const Layout = isMobile ? MobileLayout : DesktopLayout;
return (
  <Layout>
    <VideoPlayer />
  </Layout>
);

// GOOD — one stable wrapper component receiving mode as a prop
return (
  <Layout mode={isMobile ? "mobile" : "desktop"}>
    <VideoPlayer />
  </Layout>
);
```

### Trap 3: Defining a Component Inside Another Component

```tsx
// BAD — Inner is a brand-new function reference on EVERY render of Outer!
function Outer() {
  const [count, setCount] = useState(0);
  function Inner() {
    return <input />; // Loses focus & resets state every time count changes
  }
  return <Inner />;
}
```

Always declare components at module top level.

---

## React Compiler (Auto-Memoization)

The **React Compiler** is a build-time compiler (compatible with React 19+ and opt-in for React 17/18 via runtime) that analyzes component and Hook code and **automatically inserts fine-grained memoization** for values, callbacks, and JSX subtrees.

- Eliminates most manual `useMemo`, `useCallback`, and `React.memo` boilerplate.
- Requires components and Hooks to follow the **Rules of React** (pure renders, immutable props/state, valid Hook call order) — otherwise the compiler safely skips optimizing that component.
- Manual `useMemo`/`useCallback` remain useful as explicit semantic escape hatches (e.g., guaranteeing a stable Effect dependency in legacy code) while adopting the compiler incrementally.

---

## Custom Hooks & Rules of Hooks

A **custom Hook** is any JavaScript function whose name starts with `use` and calls one or more built-in (or custom) Hooks to share **stateful logic** — not state itself (every component calling the Hook gets its own independent Fiber-backed state slots).

```tsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((prev) => !prev), []);
  return [on, toggle] as const;
}
```

### The Two Rules of Hooks

1. **Only call Hooks at the top level** — never inside `if` conditions, loops, nested functions, or after early returns (preserves linked-list order on the Fiber node).
2. **Only call Hooks from React functions** — function components or other custom Hooks (not regular utility functions or class components).

---

## Error Boundaries

An **Error Boundary** catches JavaScript errors thrown during **rendering, lifecycle methods, or constructors** in its child subtree and displays a fallback UI instead of crashing the whole app.

React does not yet ship a built-in Hook for Error Boundaries, so apps either write a small class component implementing `getDerivedStateFromError` + `componentDidCatch`, or use the community standard `react-error-boundary` package:

```tsx
import { Component, type ReactNode } from "react";

type Props = { fallback: ReactNode; children: ReactNode };
type State = { hasError: boolean };

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error("Boundary caught:", error, info.componentStack);
  }

  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

> [!WARNING]
> Error Boundaries do **NOT** catch errors inside: event handlers (use `try/catch`), async callbacks (`setTimeout`, unhandled Promises unless surfaced via `use()` or state), SSR itself, or errors thrown inside the boundary component itself.

---

## Portals (`createPortal`)

`createPortal(children, domNode)` (`react-dom`) lets a component render its children into a **different DOM node** outside its parent's DOM hierarchy — ideal for modals, tooltips, toast notifications, and popovers that must escape `overflow: hidden` or `z-index` stacking contexts.

```tsx
import { createPortal } from "react-dom";

function Modal({ children }: { children: React.ReactNode }) {
  return createPortal(<div className="modal-backdrop">{children}</div>, document.body);
}
```

> [!TIP]
> Even though the DOM node moves to `document.body`, the child **stays in its original React tree** — Context, state, and React event bubbling still travel through the logical React parent as usual!

---

Previous: [03 · Hooks Reference](./03-hooks-reference.md) · Next: [05 · SSR, Modern APIs & `react-dom`](./05-ssr-modern-apis-and-react-dom.md)
