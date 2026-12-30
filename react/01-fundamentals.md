# 01 · React Fundamentals

Start here for the core mental models behind React: how it thinks about UI, what JSX actually turns into, how the Virtual DOM relates to the real browser DOM, and two essential primitives (`Fragment` and `StrictMode`).

---

## Imperative vs. Declarative Design

- **Imperative ("How"):** You give the computer a step-by-step list of instructions from start to finish on *how* to mutate the system into the desired state.
- **Declarative ("What"):** You simply state *what* the end result should look like for a given state, and let the system figure out the steps to get there.

### Real-World Analogy: Going to a Restaurant

- **Imperative (How):** You walk into the kitchen and tell the chef every single action: *"Grab a pan. Put it on the stove. Turn the heat to medium. Pour in 1 tbsp of oil. Crack two eggs. Wait 2 minutes. Put them on a plate. Bring them to my table."* (Or, shorter version: telling the chef every single step of how to make a roti.)
- **Declarative (What):** You sit at your table and say: *"I would like two sunny-side-up eggs"* (or *"I want a roti"*). You don't care about the pan, the stove, or the order of steps — the chef handles how to make it happen.

### Imperative (Vanilla JavaScript)

You manually locate the DOM node and command the browser to mutate it step by step, remembering to handle **both** directions:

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

You issue zero DOM mutation commands. You simply declare what the button looks like for any value of `isFollowing`:

```tsx
function FollowButton() {
  const [isFollowing, setIsFollowing] = useState(false);

  return (
    <button
      onClick={() => setIsFollowing(!isFollowing)}
      className={isFollowing ? "blue-bg" : "gray-bg"}
    >
      {isFollowing ? "Following" : "Follow"}
    </button>
  );
}
```

### Why React Is Declarative

Instead of tracking every possible transition between UI states yourself (`gray → blue`, `blue → gray`, loading → success → error), you describe UI as a function of state (`UI = f(state)`). React computes the minimal DOM mutations needed to match your declared tree.

---

## React Elements

When you write JSX, it compiles to `React.createElement(...)` (or the modern `jsx()` runtime transform), which returns a **plain, immutable JavaScript object** describing what you want on the screen:

```js
{
  $$typeof: Symbol(react.element),
  type: "div", // string for HTML tags, function ref for custom components
  key: null,   // extracted to top level (not in props)
  ref: null,   // extracted to top level (not in props)
  props: {
    className: "card",
    children: [ /* nested React elements or primitives */ ]
  }
}
```

Key properties:

- **Cheap to create** — they are plain JS objects, not DOM nodes.
- **Live purely in JavaScript memory** — creating one never touches the browser layout or painting pipeline.
- **Immutable & ephemeral** — they are thrown away and recreated on every render.

> [!NOTE]
> **React 19 update:** In React 19, `$$typeof` uses `Symbol.for("react.transitional.element")` and `ref` can be passed as a regular prop to function components (making `forwardRef` unnecessary in most cases). In React 18 and earlier, both `key` and `ref` were stripped out of `props` onto the top level of the element object.

---

## Virtual DOM (VDOM) vs. Real DOM Nodes

| Concept | What It Is | Cost & Characteristics |
| --- | --- | --- |
| **Virtual DOM (VDOM)** | Simply the tree of lightweight **React Element** objects living in JavaScript memory. | Cheap to construct, immutable, discarded on every render. |
| **Real DOM Nodes** | The heavy browser objects (`HTMLDivElement`, `HTMLButtonElement`, etc.) that control what the user actually sees and interacts with. | Expensive to create/mutate repeatedly; connected to layout, styling, accessibility, and paint pipelines. |

> [!TIP]
> The Virtual DOM isn't magic speed by itself — React pairs it with the **Fiber tree** and **heuristic diffing** so it only applies the minimal set of necessary mutations to the real DOM. See [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md).

---

## `<Fragment>` vs. `<>`

Both let you group multiple elements without adding an extra wrapper node to the DOM.

You **must** use explicit `<Fragment>` (instead of the shorthand `<>...</>`) whenever you need to pass a **`key` prop** — most commonly when mapping over a list:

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

`<StrictMode>` intentionally re-runs certain functions and effects twice to help you find subtle bugs early:

1. **Catch impure functions** — verifies components, state updaters, and memo callbacks produce the same output for the same inputs.
2. **Catch missing cleanups in Effects** — mounts, runs cleanup, and re-runs effects to expose leaked subscriptions, timers, or event listeners.

> [!NOTE]
> `<StrictMode>` checks only run in **development** builds — they have zero overhead in production.

---

Next: [02 · Rendering & Fiber Internals](./02-rendering-and-fiber.md)
