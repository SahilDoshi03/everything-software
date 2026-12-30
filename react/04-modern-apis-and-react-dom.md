# 04 · Modern React APIs & `react-dom` Utilities

Forms with Actions, the `use()` API, Server Component `cache()`, code splitting with `React.lazy` & `Suspense`, plus `react-dom` escape hatches and browser resource hints.

---

## Forms & Actions

### Form `action` Attribute

To run a function on form submission **without** wiring up an `onClick` handler on the submit button, pass a function directly to the form's `action` attribute:

```tsx
<form action={formAction}>
  <input name="email" type="email" />
  <button type="submit">Subscribe</button>
</form>
```

React automatically invokes `formAction(formData)` inside a transition when the form submits (and pairs naturally with [`useActionState`](./03-hooks-reference.md#useactionstate) and `useFormStatus`).

---

### `useFormStatus` (`react-dom`)

Gives a child component status details about its **parent `<form>`** submission.

```tsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending, data, method, action } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? "Submitting..." : "Submit"}
    </button>
  );
}
```

> [!WARNING]
> `useFormStatus()` **must** be called inside a component rendered as a **child** of the `<form>` element — calling it in the same component that renders `<form>` will not report that form's status.

---

## Data, Resources & Code Splitting

### The `use()` API

Reads the value of a resource — either a **Promise** or a **Context** — directly during render.

```tsx
import { use } from "react";

function MessageComponent({ messagePromise }: { messagePromise: Promise<string> }) {
  const message = use(messagePromise);
  const theme = use(ThemeContext);

  return <p style={{ color: theme.fg }}>{message}</p>;
}
```

- Integrates natively with **`<Suspense>`** (shows fallback while the Promise is pending) and **Error Boundaries** (catches rejected Promises).
- Unlike Hooks, `use()` **can be called conditionally** (inside `if` blocks and loops) — making it strictly more flexible than `useContext`.

> [!WARNING]
> Pass a **stable / cached Promise** (created outside render, passed as a prop, or returned from a Server Component). Creating a fresh `fetch()` Promise directly inside render will recreate it on every render pass.

---

### `cache()` API (React Server Components)

Memoizes the result of a function (typically data-fetching or expensive computations) in **React Server Components**. Calling the wrapped function again with the same arguments returns the cached result almost instantaneously.

```ts
import { cache } from "react";

const getData = cache(async (val: number) => {
  await new Promise((resolve) => setTimeout(resolve, 2000));
  return val;
});
```

> [!IMPORTANT]
> Define `cache(...)` **outside** of your React component function. Calling `cache()` inside a component creates a brand-new cache wrapper on every render, defeating memoization.

---

### `React.lazy` & `<Suspense>` (Code Splitting)

`React.lazy` omits a component from the main JavaScript bundle until it is actually needed — reducing initial bundle size via **code splitting**.

- Takes a loader function returning a `Promise` that resolves to a module with a **`default` export**.
- The component does not load until rendered and the promise resolves.
- Recommended (and required in practice) to wrap in `<Suspense fallback={...}>` so users see a fallback UI while the chunk downloads.

```tsx
import { lazy, Suspense } from "react";

const Flashcard = lazy(() => import("./Flashcard"));

export function StudyView() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Flashcard />
    </Suspense>
  );
}
```

---

## `react-dom` Escape Hatches & Resource Hints

### `flushSync` (`react-dom`)

Forces React to flush any state updates inside the callback **synchronously**, updating the real DOM immediately instead of batching asynchronously.

```ts
import { flushSync } from "react-dom";

flushSync(() => {
  setSomething(123);
});
// Real DOM is already updated here
```

> [!WARNING]
> `flushSync` is an escape hatch — forcing synchronous commits bypasses batching and can hurt performance. Use it only when integrating with third-party DOM APIs or browser behaviors (like immediate scroll/focus measurement) that must see the updated DOM on the very next line.

---

### `preconnect` (`react-dom`)

Gives the browser a hint to **eagerly open a connection** (DNS + TCP + TLS handshake) to a server you expect to load resources from soon.

```ts
import { preconnect } from "react-dom";

preconnect("https://example.com");
```

If the browser honors the hint, subsequent requests to that origin skip connection setup latency and load faster.

---

### `prefetchDNS` (`react-dom`)

Gives the browser a hint to **eagerly look up the IP address (DNS resolution)** of a server you expect to load resources from.

```ts
import { prefetchDNS } from "react-dom";

prefetchDNS("https://example.com");
```

| Hint | What It Does | When to Prefer |
| --- | --- | --- |
| `preconnect(url)` | DNS lookup + TCP/TLS handshake | High-confidence origins you know you'll fetch from imminently (CDNs, APIs, fonts) |
| `prefetchDNS(url)` | DNS lookup only (lighter weight) | Origins you *might* request from or want to warm cheaply without holding open sockets |

---

Previous: [03 · Hooks Reference](./03-hooks-reference.md) · Next: [Flashcards Cheatsheet](./flashcards-cheatsheet.md)
