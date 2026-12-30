# 01 · React Fundamentals

Core mental models behind React: how declarative UI works, what JSX compiles into, how components compose data and UI, how lists/keys and events behave, and the purity rules React relies on.

---

## Imperative vs. Declarative Design

- **Imperative ("How"):** You give the computer a step-by-step sequence of commands explaining *how* to mutate the system into the target state.
- **Declarative ("What"):** You describe *what* the end result should look like for a given state and let the framework figure out the steps to get there.

### Real-World Analogy: Going to a Restaurant

- **Imperative (How):** Walking into the kitchen and instructing the chef step by step: *"Grab a pan. Put it on the stove. Turn the heat to medium. Pour in 1 tbsp of oil. Crack two eggs. Wait 2 minutes. Plate them. Bring them to my table."*
- **Declarative (What):** Sitting at your table and saying: *"Two sunny-side-up eggs, please."* You don't manage the pan, stove, or step order — the chef handles how to make it happen.

### Imperative (Vanilla JavaScript)

You manually look up DOM nodes and mutate them step by step, remembering to undo every change when switching back:

```js
let isFollowing = false;
const button = document.getElementById("follow-btn");

button.addEventListener("click", () => {
  isFollowing = !isFollowing;
  if (isFollowing) {
    button.textContent = "Following";
    button.classList.add("blue-bg");
    button.classList.remove("gray-bg");
  } else {
    button.textContent = "Follow";
    button.classList.add("gray-bg");
    button.classList.remove("blue-bg");
  }
});
```

### Declarative (React)

You issue zero DOM mutation commands. You declare what the button looks like for any value of `isFollowing`:

```tsx
function FollowButton() {
  const [isFollowing, setIsFollowing] = useState(false);

  return (
    <button
      onClick={() => setIsFollowing((prev) => !prev)}
      className={isFollowing ? "blue-bg" : "gray-bg"}
    >
      {isFollowing ? "Following" : "Follow"}
    </button>
  );
}
```

React treats UI as a function of state (`UI = f(state)`) and computes the minimal DOM updates needed to match your declared tree.

---

## React Elements

JSX compiles to `React.createElement(...)` (or the modern `jsx()` runtime transform), returning a **plain, immutable JavaScript object** describing what you want on screen:

```js
{
  $$typeof: Symbol(react.element),
  type: "div", // string for HTML tags, function ref for custom components
  key: null,   // extracted to top level (not in props)
  ref: null,   // extracted to top level in React 18; regular prop in React 19
  props: {
    className: "card",
    children: [ /* nested React elements or primitives */ ]
  }
}
```

Key properties:

- **Cheap to create** — plain JS objects, not browser DOM nodes.
- **Live purely in JavaScript memory** — never trigger layout or paint by themselves.
- **Immutable & ephemeral** — discarded and recreated on every render.

> [!NOTE]
> **React 19 update:** `$$typeof` changed to `Symbol.for("react.transitional.element")` and `ref` is now passed as a regular prop to function components (making `forwardRef` unnecessary for most new code).

---

## Virtual DOM (VDOM) vs. Real DOM Nodes

| Concept | What It Is | Cost & Characteristics |
| --- | --- | --- |
| **Virtual DOM (VDOM)** | The tree of lightweight **React Element** objects living in JavaScript memory. | Cheap to construct, immutable, recreated on every render. |
| **Real DOM Nodes** | The heavy browser objects (`HTMLDivElement`, `HTMLButtonElement`, etc.) that control what the user sees and interacts with. | Expensive to create/mutate repeatedly; wired into style, layout, paint, and accessibility trees. |

> [!TIP]
> The Virtual DOM isn't inherently "faster than direct DOM writes" — React's win comes from pairing lightweight element trees with the **Fiber tree** and **O(n) heuristic diffing** so it only commits minimal DOM mutations. See [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md).

---

## Components, Props & Composition

React favors **composition over inheritance**: build small, focused components that accept read-only `props` and compose UI using `children` (or named slot props).

```tsx
function Card({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}
```

- **Props are read-only** — never mutate `props` inside a component.
- **One-way data flow** — data flows top-down via props; children communicate upward via callback props.
- **Lifting state up** — when two sibling components must stay in sync, move the shared state to their closest common parent and pass the state + setter down as props.
- **`children` composition bonus** — passing JSX as `children` lets a wrapper re-render without forcing the passed child elements to re-execute, because the parent didn't recreate those element objects.

---

## Conditional Rendering

Common patterns in JSX:

```tsx
// 1. Ternary for A vs. B
{isLoading ? <Spinner /> : <Feed />}

// 2. Logical && when rendering nothing on false
{error && <ErrorBanner message={error} />}

// 3. Early return for cleaner branching
if (!user) return <LoginPrompt />;
return <Dashboard user={user} />;
```

> [!WARNING]
> **The `0 && <Component />` trap:** In React, `false`, `null`, and `undefined` render nothing — but the number **`0` renders `"0"` on screen**. Always coerce counts to a boolean (`items.length > 0 && <List />`) or use a ternary.

---

## Lists & Keys

Keys give each sibling element a **stable identity** across renders so React can track insertions, deletions, and reorders accurately.

```tsx
// BAD — index key shifts identity when prepending, deleting, or reordering
// Before: ["Alice", "Bob"] → After: ["Zoe", "Alice", "Bob"]
// React thinks index 0 changed Alice→Zoe, index 1 changed Bob→Alice, and creates index 2!
{users.map((user, index) => (
  <UserRow key={index} user={user} /> // Scrambles local state & inputs
))}

// GOOD — stable, unique ID tied to the data record
{users.map((user) => (
  <UserRow key={user.id} user={user} /> // Reuses Alice & Bob, inserts only Zoe
))}
```

Rules for `key`:

- **Unique among siblings** (doesn't need to be globally unique across the whole app).
- **Stable across renders** — never generate keys inline with `Math.random()` or `crypto.randomUUID()`, which forces a full unmount/remount on every render.
- **Never passed as a prop** — `key` is consumed by React itself; pass `id={item.id}` separately if the child needs it.
- Using array `index` is only safe for **static lists** that are never reordered, filtered, or prepended.

---

## Events (`SyntheticEvent` & Event Delegation)

React wraps native browser events in a cross-browser **`SyntheticEvent`** object with the standard API (`e.preventDefault()`, `e.stopPropagation()`, `e.target`, `e.currentTarget`).

- **Event delegation:** Instead of attaching an event listener to every DOM button/input, React attaches delegated listeners at the **root container** (`createRoot(...)`) and dispatches events down the Fiber tree.
- **Bubbling:** Most React events bubble up through ancestors just like DOM events — call `e.stopPropagation()` to stop a click inside a modal/card from triggering a parent handler.
- **`onChange` on inputs:** Fires on every keystroke/value change (unlike native DOM `change`, which fires on blur for text inputs).

> [!NOTE]
> Use `e.currentTarget` (the element the handler is attached to) rather than `e.target` (the deepest clicked child) when you want a reliably typed element inside delegated handlers.

---

## Controlled vs. Uncontrolled Inputs

| Approach | Source of Truth | How You Read the Value | Best For |
| --- | --- | --- | --- |
| **Controlled** | React state (`value` + `onChange`) | Directly from state | Live validation, formatting, conditional submit buttons, synced inputs |
| **Uncontrolled** | The DOM itself (`defaultValue` + `ref` or `FormData`) | Via `ref.current.value` or `<form action={(fd) => ...}>` | Simple forms, native file inputs (`<input type="file" />`), minimizing re-renders |

```tsx
// Controlled — React owns the value
const [email, setEmail] = useState("");
<input value={email} onChange={(e) => setEmail(e.target.value)} />;

// Uncontrolled — DOM owns the value
<input name="email" defaultValue="" />;
```

> [!WARNING]
> Never switch an input between `value={undefined}` (uncontrolled) and `value="abc"` (controlled) during its lifetime — initialize controlled string state to `""`.

---

## `<Fragment>` vs. `<>`

Both group multiple sibling elements without emitting an extra wrapper node in the real DOM.

Use explicit `<Fragment>` instead of shorthand `<>...</>` whenever you need to attach a **`key` prop** — typically inside `.map()`:

```tsx
import { Fragment } from "react";

return posts.map((post) => (
  <Fragment key={post.id}>
    <h2>{post.title}</h2>
    <p>{post.body}</p>
  </Fragment>
));
```

---

## React `<StrictMode>`

`<StrictMode>` intentionally double-invokes certain functions and effects to surface bugs early:

1. **Catch impure functions** — verifies components, state updaters, and memo callbacks return the same output given the same inputs.
2. **Catch missing cleanups in Effects** — mounts, runs cleanup, and re-runs effects to expose leaked timers, subscriptions, or event listeners.

> [!NOTE]
> `<StrictMode>` checks run **only in development builds** — they are completely stripped out of production behavior and have zero production overhead.

---

## Rules of Purity & Immutability

React assumes **rendering is pure** — given the same `props`, `state`, and `context`, a component must return the same JSX without side effects.

- **Don't mutate inputs or external variables during render** (no pushing to prop arrays, no mutating objects in state, no calling `fetch()` directly in the render body).
- **Replace, don't mutate, state objects and arrays** — React checks state changes with `Object.is(prev, next)`. Mutating an array/object keeps the same reference, so React bails out and skips re-rendering:

```tsx
// BAD — mutates in place; same reference → React skips re-render
items.push(newItem);
setItems(items);

// GOOD — new array reference → React detects the change
setItems((prev) => [...prev, newItem]);
```

- **Side effects belong in event handlers or `useEffect`** (not during render).

---

Next: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md)
