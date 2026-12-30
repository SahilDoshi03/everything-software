# 02 · Rendering & Fiber Internals

How React turns a state change into minimal DOM updates, why Fiber replaced the legacy Stack Reconciler, how double buffering and priority lanes keep the UI responsive without tearing, and how Hooks live inside Fiber nodes as a linked list.

---

## How React Diffs & Applies Updates (Step by Step)

When state changes in a component, React does **not** touch the real DOM immediately and does **not** rebuild the entire DOM from `<App />` down. It executes:

### Step 1: Create the New React Element Tree

React calls the updated component function again, producing a brand-new tree of lightweight **React Element** objects in memory.

### Step 2: Diff New Elements vs. Old Fiber Nodes — O(n³) → O(n)

General tree edit-distance diffing takes **O(n³)** time — for 1,000 nodes that's roughly **1 billion comparisons**, blowing past the **16.6 ms** budget of a 60fps frame. React achieves **O(n)** linear reconciliation by walking the new React Element tree level-by-level alongside the existing **Fiber tree** (which holds previous state, props, and real DOM references) and checking three rules in strict order:

1. **Check the `key` (matching siblings in lists):**
   React uses `key` to match each new React Element in an array to its previous Fiber node. If the `key` changed, React tears down the old Fiber node and DOM subtree and mounts a fresh node.
2. **Check the `type` (same vs. different element type):**
   Once matched by `key` (or position), React compares `newElement.type` against `oldFiber.type`. If the type changed — e.g., `<div><Counter /></div>` becomes `<section><Counter /></section>`, or `<UserPanel />` becomes `<AdminPanel />` — React **stops diffing that subtree immediately**. It unmounts the old Fiber and destroys its real DOM subtree (wiping state, refs, and running cleanups), then mounts a brand-new `<section>` and `<Counter />` from scratch.
3. **Check the `props` (same type):**
   If both `key` and `type` match — e.g., `<div className="red">` becomes `<div className="blue">` — React **reuses** the existing Fiber node and its real DOM node. It flags only the changed attributes (`className`) for update and continues diffing children one by one.

### Step 3: Commit Only the Minimal Changes

After reconciliation finishes, React applies only the flagged DOM mutations in one synchronous batch.

> [!NOTE]
> Even though React starts the reconciliation pass at the root Fiber internally, clean subtrees with no pending state updates or unchanged props (e.g., memoized components or children passed by reference) bail out without re-executing component functions or mutating the DOM.

```mermaid
flowchart TD
    A["State change queued"] --> B["Call component function -> New React Elements"]
    B --> C{"Same key as old Fiber?"}
    C -- No --> D["Unmount old Fiber & DOM subtree; mount new"]
    C -- Yes --> E{"Same element.type?"}
    E -- No --> D
    E -- Yes --> F["Reuse Fiber & DOM node; diff changed props"]
    F --> G["Walk children & flag minimal updates"]
    G --> H["Commit Phase: batch real DOM mutations"]
```

---

## What Is React Fiber? (And Why It Replaced the Stack Reconciler)

**Fiber** is React's reconciliation engine. Its core goal is to turn rendering from **one unbreakable block of work** into **small, pauseable, prioritizable units of work**.

### Why the Old Stack Reconciler Froze Apps

JavaScript is **single-threaded**: the browser runs JS (rendering, event handlers), animations, and input handling on the same main thread.

The legacy Stack Reconciler relied on **recursion on the JavaScript call stack**. When an update fired near the top of a large tree, React recursively called every child until the entire tree finished:

- Once started, recursion **could not be paused**.
- The main thread stayed completely locked.
- Clicks, typing, and animations dropped frames until rendering completed.

### How Fiber Solves It

Fiber replaced call-stack recursion with a **linked-list tree of long-lived, mutable JS objects called Fiber nodes**. Each Fiber points to:

- `child` — first nested child Fiber
- `sibling` — next peer Fiber at the same level
- `return` — parent Fiber to climb back up to
- `alternate` — matching Fiber in the opposite tree (`current` ↔ `workInProgress`)

Every component and DOM node in your app gets a corresponding Fiber node. Because the tree is a linked list, React walks it using a **plain `while` loop** instead of recursion — pausing between units whenever higher-priority work arrives, saving a single pointer (`workInProgress`), yielding to the browser, and resuming later.

---

## Traversal: Before Fiber vs. After Fiber

| | Before Fiber (Stack Reconciler) | With Fiber |
| --- | --- | --- |
| **Data Structure** | Implicit JS call stack recursing over React Elements | Explicit linked-list tree of Fiber nodes (`child`, `sibling`, `return`) |
| **Interruptible?** | No — must run to completion | Yes — iterative `while` loop yields between Fiber units |
| **Work Step** | Recurse straight into children and mutate inline | Compare Fiber vs. React Element, flag changes, step to next pointer |

### Depth-First Fiber Walk

1. Start at the top Fiber node and compare it with the top React Element.
2. If **`type` and `key` match**, reuse the existing Fiber. Otherwise, allocate a new Fiber from scratch.
3. Compare **`props`** and flag changed attributes for the Commit Phase.
4. Reconcile children and rewire linked-list pointers if nodes were added or removed.
5. Advance depth-first to the next unit of work:
   - If **`fiber.child`** exists → move to `fiber.child`.
   - Else if **`fiber.sibling`** exists → move to `fiber.sibling`.
   - Else → climb up via **`fiber.return`** and check its sibling until reaching the root.

---

## Double Buffering: Two Fiber Trees & Interruptible Rendering

React keeps **two** Fiber trees in memory:

1. **`current` tree** — mirrors what is currently visible on the user's screen.
2. **`workInProgress` tree** — a draft tree built and diffed off-screen in the background.

Work splits into **two distinct phases**:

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
| **1. Render Phase (Reconciliation)** | Yes — pause, resume, prioritize, or abort | **No** | Builds `workInProgress`, diffs old vs. new, flags changes. |
| **2. Commit Phase** | **No** (synchronous & atomic) | **Yes** | Walks flagged Fibers, flushes all DOM mutations, swaps `root.current = workInProgress`, runs `useLayoutEffect`. |

Because real DOM mutations only happen in the atomic Commit Phase, users **never see a half-rendered ("torn") UI**, even if the Render Phase is interrupted repeatedly.

---

## Priority Lanes & ~5ms Time Slicing

Not all updates deserve the same urgency. React assigns every update a **Lane** (a 31-bit bitmask representing priority levels):

| Priority Tier | Example Triggers | Scheduling Behavior |
| --- | --- | --- |
| **Sync / Discrete (`SyncLane`)** | Clicks, keystrokes, `flushSync`, form submit | Runs urgently; preempts background work immediately |
| **Continuous (`InputContinuousLane`)** | Scroll, mousemove, drag | High priority to keep interaction smooth |
| **Default (`DefaultLane`)** | Data fetch callbacks, timers | Normal batched priority |
| **Transition (`TransitionLane`)** | `startTransition`, `useTransition`, `useDeferredValue` | Low priority, interruptible, abortable if superseded |
| **Idle (`IdleLane`)** | Offscreen/deferred background work | Runs only when the main thread is idle |

### The Cooperative Work Loop

During concurrent renders, React processes one Fiber unit at a time and checks `shouldYieldToHost()` between units. React's Scheduler defaults to a **~5 ms time slice** so the browser always retains headroom inside a 16.6 ms (60fps) frame to paint and handle input:

```js
function workLoopConcurrent() {
  // Yield back to the browser once the ~5ms slice is up or urgent input arrives
  while (workInProgress !== null && !shouldYieldToHost()) {
    performUnitOfWork(workInProgress);
  }
}
```

If a user clicks or types during a slow `TransitionLane` render, React pauses the transition, handles the urgent `SyncLane` update and paints it first, then resumes — or discards and restarts — the stale `workInProgress` work.

> [!TIP]
> Bitmask lanes let React check, merge, and subset pending work with cheap bitwise ops (`pendingLanes & renderLanes`) — allowing multiple updates of different priorities to coexist safely in the same update queue.

---

## How State Persists on Plain JS Function Components

A React component is just a plain JavaScript function whose local variables vanish when it returns. **State persists between renders because it lives on the long-lived Fiber nodes**, not inside the function call frame.

---

## How Hooks Are Stored on Fiber Nodes

On every **function component Fiber**, Hooks are stored as a **singly linked list of Hook objects** in the **exact order they are called**.

```tsx
function Profile() {
  const [name, setName] = useState("Asha");             // Hook 1
  const [count, setCount] = useState(0);                // Hook 2
  useEffect(() => { document.title = name; }, [name]);  // Hook 3

  return <h1>{name}: {count}</h1>;
}
```

The function component Fiber (`type: Profile`) holds a `memoizedState` pointer to the first Hook object (host DOM Fibers like `type: "h1"` do not store Hooks):

```js
const fiber = {
  key: null,
  type: Profile,
  memoizedProps: { /* ... */ },
  memoizedState: hook1, // Head of the Hooks linked list
  // ...child, sibling, return, alternate...
};
```

```text
fiber.memoizedState ──► Hook 1 (useState "Asha")
                          └── .next ──► Hook 2 (useState 0)
                                          └── .next ──► Hook 3 (useEffect)
                                                          └── .next ──► null
```

---

## The Hook Object & How Its Fields Work

Every node in the Hooks linked list shares the same structure:

```js
{
  memoizedState: ..., // Only the CONTENTS of this field change per Hook type
  baseState: ...,
  baseQueue: ...,
  queue: ...,
  next: nextHook
}
```

| Field | Purpose |
| --- | --- |
| **`memoizedState`** | Current value for the Hook (e.g., current state for `useState`), or a pointer to an auxiliary object (e.g., an **Effect object** for `useEffect`). |
| **`baseState`** | The state value right before the first skipped (low-priority) update in `baseQueue`. |
| **`baseQueue`** | Holds skipped/pending updates so React can replay them consistently. On each render, incoming updates from `queue` merge into `baseQueue`: React walks start → end executing high-priority updates immediately while preserving skipped updates, then rebases subsequent passes in order to guarantee the exact final state. |
| **`queue`** | A circular linked list where new updates dispatched by `setState()` / `dispatch()` arrive first. |
| **`next`** | Pointer to the next Hook object called in this component (`null` for the last Hook). |

> [!WARNING]
> React matches Hooks **strictly by call order (linked-list position)**, never by variable name. Calling a Hook conditionally, after an early return, or inside a loop shifts the `.next` chain and corrupts state alignment.

---

Previous: [01 · Fundamentals](./01-fundamentals.md) · Next: [03 · Hooks Reference](./03-hooks-reference.md)
