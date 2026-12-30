# 02 · Rendering & Fiber Internals

How React turns a state change into minimal DOM updates, why Fiber replaced the legacy Stack Reconciler, how double buffering avoids torn UI, and how Hooks are stored right inside Fiber nodes as a linked list.

---

## How React Diffs & Applies Updates (Step by Step)

When state changes in a component, React does **not** touch the real DOM right away and does **not** blindly re-render and replace the entire DOM from `<App />` down. It runs these steps:

### Step 1: Create the New React Element Tree

React calls the updated component function again, producing a brand-new tree of lightweight **React Element** objects in memory.

### Step 2: Compare New Elements vs. Old Fiber Nodes — O(n³) → O(n)

General tree edit-distance diffing takes **O(n³)** time (for 1,000 nodes, that's ~1 billion comparisons — an instant main-thread freeze past the 16.6 ms 60fps frame budget). React cuts this down to **O(n)** by walking the new React Element tree alongside the existing **Fiber tree** (which holds previous state, props, and references to real DOM nodes) and checking each node in a strict order:

1. **Check the `key` (matching in lists & siblings):**
   When diffing siblings in an array, React uses the `key` prop to match a new React Element to its corresponding old Fiber node across renders. If the `key` changed, React tears down the old Fiber node, destroys its real DOM node and everything inside it, and mounts a fresh node.
2. **Check the `type` (same vs. different element type):**
   Once matched by `key` (or position), React compares the new element's `type` against the old Fiber's `type`. If the type changed — for example, `<div><Counter /></div>` becomes `<section><Counter /></section>`, or `<UserPanel />` becomes `<AdminPanel />` — React **stops diffing that subtree immediately**. It tears down the old Fiber node and destroys its real DOM node and everything inside it (wiping out state and running cleanups), then mounts a brand-new `<section>` and `<Counter />` from scratch.
3. **Check the `props` (same type):**
   If both `key` and `type` match — for example, `<div className="red">` becomes `<div className="blue">` — React **reuses** the existing Fiber node and its real DOM node instead of destroying or rebuilding it. It marks only the changed attribute (`className`) for update and continues diffing the children inside one by one.

### Step 3: Commit Only the Minimal Changes

After diffing finishes, React applies only the exact list of necessary mutations to the real DOM in one synchronous batch.

> [!NOTE]
> Even though React starts the reconciliation pass at the root Fiber internally, subtrees with no pending state changes or unchanged props (e.g., memoized components or children passed by reference) can bail out without re-executing component functions or touching the DOM.

```mermaid
flowchart TD
    A["State change queued"] --> B["Call component function -> New React Elements"]
    B --> C{"Same key as old Fiber?"}
    C -- No --> D["Unmount old Fiber & DOM subtree; mount new"]
    C -- Yes --> E{"Same element.type?"}
    E -- No --> D
    E -- Yes --> F["Reuse Fiber & DOM node; diff changed props"]
    F --> G["Recurse/walk children & flag updates"]
    G --> H["Commit Phase: batch minimal DOM mutations"]
```

---

## What Is React Fiber? (And Why It Replaced the Stack Reconciler)

**Fiber** is React's modern reconciliation engine. Its core goal is to turn rendering from **one unbreakable block of work** into **small, pauseable, prioritizable units of work**.

### The Problem with the Old Stack Reconciler

JavaScript is **single-threaded** — the browser uses that same main thread to run JS (rendering, event handlers), animate the screen, and handle user input.

The old Stack Reconciler worked via **recursion on the JavaScript call stack**. When an update happened near the top of a large component tree, React recursively called every child below until the entire tree finished. Once recursion started:

- You could **not** pause it.
- The browser's main thread was completely locked.
- Clicks, keystrokes, and animations stalled and dropped frames.

### How Fiber Fixes It

Fiber replaced recursion on the JS call stack with a **linked-list tree of plain JS objects called Fiber nodes**. Each Fiber node holds pointers to:

- `child` — first nested child
- `sibling` — next peer at the same level
- `return` — parent Fiber to climb back up to
- `alternate` — corresponding Fiber node in the previous/other tree (`current` ↔ `workInProgress`)

Every component and DOM node in your app gets a corresponding Fiber node. Unlike ephemeral React Elements, Fiber nodes are **long-lived, mutable JavaScript objects**.

Because it is a linked list, React can traverse the tree with a **simple `while` loop** instead of recursion:

- After finishing each unit of work, React checks whether a higher-priority task (like a click or keystroke) is waiting.
- If yes, it simply saves a single pointer (`workInProgress`), yields control back to the browser, and resumes right where it left off when the browser is free.

---

## Traversal: Before Fiber vs. After Fiber

| | Before Fiber (Stack Reconciler) | With Fiber |
| --- | --- | --- |
| **Data Structure** | Implicit JS call stack via recursion directly over VDOM React Elements | Explicit linked-list tree of Fiber nodes (`child`, `sibling`, `return`) |
| **Interruptible?** | No — must run to completion once started | Yes — iterative `while` loop can yield between Fiber units |
| **Work Step** | Recurse straight into children and mutate inline | Compare Fiber vs. React Element, flag changes, step to next pointer |

### Step-by-Step Fiber Walk

1. Start at the top of the old Fiber tree and compare it against the top React Element.
2. If **`type` and `key` match**, reuse the same Fiber node. Otherwise, create a new Fiber from scratch.
3. Compare **`props`**, note which attributes changed, and mark them for updating during the Commit Phase.
4. Check children and rewire linked-list pointers if children were added or deleted.
5. Move to the next unit of work in **depth-first** order:
   - If there is a **`child`**, move to `fiber.child`.
   - Else if there is a **`sibling`**, move to `fiber.sibling`.
   - Else climb back up to the parent via **`fiber.return`** (and check its sibling).

---

## Double Buffering: Two Fiber Trees & Interruptible Rendering

React maintains **two** Fiber trees at all times:

1. **`current` tree** — represents what is currently rendered on the user's screen.
2. **`workInProgress` tree** — a draft tree actively being built and diffed off-screen in the background.

Interruptible rendering splits work into **two phases**:

```mermaid
flowchart LR
    subgraph Render["1. Render Phase (Reconciliation)"]
        R1["Build workInProgress Fiber tree"] --> R2["Diff old vs. new & flag changes"]
        R2 --> R3["Interruptible: pause, resume, prioritize, or abort"]
    end
    subgraph Commit["2. Commit Phase"]
        C1["Apply flagged mutations to real DOM"] --> C2["Flip root.current = workInProgress"]
        C2 --> C3["Run useLayoutEffect (synchronous)"]
    end
    Render --> Commit
```

| Phase | Interruptible? | Touches Real DOM? | What Happens |
| --- | --- | --- | --- |
| **1. Render Phase (Reconciliation)** | Yes — can pause, resume, prioritize, or abort | **No** | Builds the `workInProgress` tree, diffs old vs. new, flags what changed. |
| **2. Commit Phase** | **No** (synchronous & atomic) | **Yes** | Walks flagged Fibers, applies all DOM mutations, swaps `current = workInProgress`, and runs `useLayoutEffect`. |

Because DOM updates only happen in the atomic Commit Phase, the user never sees a half-finished or "torn" UI — even if the Render Phase gets interrupted ten times.

---

## How State Persists on Plain JS Function Components

A React component is just a plain JavaScript function whose local variables disappear as soon as it returns. **State persists between renders because it lives on the long-lived Fiber nodes**, not inside the function call frame.

---

## How Hooks Are Stored on Fiber Nodes

Hooks are stored as **objects in a singly linked list** on the component's Fiber node, strictly in the **exact order they are called** (which is why you cannot call Hooks conditionally or inside loops!).

Consider this component:

```tsx
function Profile() {
  const [name, setName] = useState("Asha");             // Hook 1
  const [count, setCount] = useState(0);                // Hook 2
  useEffect(() => { document.title = name; }, [name]);  // Hook 3

  return <h1>{name}: {count}</h1>;
}
```

The **function component Fiber node** (`type: Profile`) has a `memoizedState` field pointing to the **first Hook object**:

```js
const fiber = {
  key: null,
  type: Profile,                 // Function component Fiber (host DOM fibers like 'h1' don't hold Hooks)
  memoizedProps: { /* ... */ },
  memoizedState: hook1,          // <-- Pointer to the head of the Hooks linked list
  // ...child, sibling, return, alternate...
};
```

Each Hook object points to the next Hook object via `next`:

```text
fiber.memoizedState ──► Hook 1 (useState "Asha")
                          └── .next ──► Hook 2 (useState 0)
                                          └── .next ──► Hook 3 (useEffect)
                                                          └── .next ──► null
```

> [!NOTE]
> Host DOM Fiber nodes (like `type: "h1"`) have `memoizedState: null` — Hooks only live on **function component** Fibers. (The card note used `'h1'` as an illustrative Fiber shape, so keep that distinction in mind.)

---

## The Hook Object & How Its Fields Work

Every Hook node in the linked list shares the same base object shape:

```js
{
  memoizedState: ...,  // <-- Only the CONTENTS of this field change per hook type
  baseState: ...,
  baseQueue: ...,
  queue: ...,
  next: nextHook
}
```

| Field | Purpose |
| --- | --- |
| **`memoizedState`** | Stores the hook's current value (e.g., current state for `useState`), or a pointer to another object when a hook needs richer metadata (e.g., an **Effect object** for `useEffect`). |
| **`baseState`** | Holds the state value right before the first skipped (low-priority) update in `hook.baseQueue`. |
| **`baseQueue`** | Holds skipped/pending updates so React can replay them consistently. On every render, queued updates are merged into `baseQueue`: React walks start → end to run and render high-priority updates immediately while keeping the skipped updates intact, then re-runs from start → end with all updates in order to produce the final consistent state. |
| **`queue`** | A circular linked list of pending state updates — all updates dispatched via `setState()` / `dispatch()` first go here. |
| **`next`** | Pointer to the next Hook object called inside this component (or `null` for the last Hook). |

> [!WARNING]
> Because React identifies each Hook **purely by its position in this linked list** (not by name), calling a Hook inside an `if` branch, early `return`, or loop shifts the `next` chain on subsequent renders and breaks state alignment.

---

Previous: [01 · React Fundamentals](./01-fundamentals.md) · Next: [03 · Hooks Reference](./03-hooks-reference.md)
