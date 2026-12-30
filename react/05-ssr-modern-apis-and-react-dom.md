# 05 · SSR, Modern APIs & `react-dom`

Server vs. Client Components, Server Actions, hydration, modern React 19 primitives (`<form action>`, `useFormStatus`, `use()`, `cache()`), code splitting with `React.lazy` & `<Suspense>`, and `react-dom` escape hatches and resource hints.

---

## Server Components vs. Client Components (RSC)

React Server Components (RSC) split rendering between the **server** and the **browser** at the component boundary:

| | Server Components *(default in RSC frameworks)* | Client Components (`"use client"`) |
| --- | --- | --- |
| **Where They Run** | Server only (never shipped to browser JS bundle) | Pre-rendered on server (SSR) + hydrated & executed in browser |
| **Can Be `async` & Directly Query DB / Secrets?** | **Yes** | No |
| **Can Use State, Effects & Browser APIs?** | No (`useState`, `useEffect`, `window`, `onClick` unavailable) | **Yes** |
| **Bundle Impact** | Zero JS sent to the client (huge win for heavy libraries like markdown/date parsers) | Included in client JS bundle |

### The `"use client"` Directive

Place `"use client"` at the top of a file to mark the **boundary** where client-side interactivity begins. Everything imported into that module becomes part of the client bundle — so push `"use client"` as far **down** the component tree (to interactive leaves) as possible.

> [!TIP]
> A Client Component can't *import* a Server Component directly, **but** a Server Component can pass a Server Component as `children` (or another prop) into a Client Component wrapper!

### `"use server"` & Server Actions

Place `"use server"` at the top of an `async` function (or file) to expose a **Server Action** — a server-executed function that Client Components and `<form action={...}>` can call directly over the network without manually building a REST endpoint:

```tsx
// app/actions.ts
"use server";

export async function subscribe(formData: FormData) {
  const email = String(formData.get("email") ?? "");
  await db.subscribers.insert({ email });
}
```

> [!WARNING]
> Treat every Server Action like a **public HTTP endpoint**: always validate inputs, check authentication/authorization, and never trust client-supplied IDs or roles.

---

## Hydration & Mismatch Pitfalls

During **Server-Side Rendering (SSR)**, the server sends ready-to-paint HTML so users see content immediately. **Hydration** (`hydrateRoot`) is React's process of walking that existing server HTML in the browser, building the initial Fiber tree, and attaching event listeners so the page becomes interactive — without throwing away and recreating the DOM.

```mermaid
flowchart LR
    S["1. Server renders HTML"] --> B["2. Browser paints static HTML immediately"]
    B --> J["3. JS bundle loads"]
    J --> H["4. hydrateRoot attaches Fibers & event listeners"]
    H --> I["5. Fully interactive app"]
```

### Common Causes of Hydration Mismatch Errors

A mismatch happens when the first client render produces different HTML than the server did:

- Calling `Date.now()`, `new Date().toLocaleString()`, or `Math.random()` directly during render.
- Branching on `typeof window !== "undefined"`, `localStorage`, or viewport width during the initial render.
- Invalid nested HTML (e.g., `<p><div>...</div></p>` or `<button><button>...</button></button>`), which the browser silently auto-corrects before React hydrates.

Fix: keep the initial client render identical to the server output; read browser-only values inside `useEffect` (or use `useSyncExternalStore` with a `getServerSnapshot`!).

---

## Forms & Actions

### Form `action` Attribute

To run a function on form submission **without** wiring `onClick` to a submit button, pass the function straight to `<form action={...}>`:

```tsx
<form action={formAction}>
  <input name="email" type="email" />
  <button type="submit">Subscribe</button>
</form>
```

React invokes `formAction(formData)` inside a transition automatically — pairing seamlessly with [`useActionState`](./03-hooks-reference.md#useactionstate) and `useFormStatus`.

---

### `useFormStatus` (`react-dom`)

Reads status details of the enclosing **parent `<form>`** submission.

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
> `useFormStatus()` **must** be called inside a component rendered as a **child** of `<form>`. Calling it inside the same component that renders `<form>` will not track that form's status.

---

## Data, Resources & Code Splitting

### The `use()` API

Reads the value of a **Promise** or **Context** directly during render.

```tsx
import { use } from "react";

function MessageComponent({ messagePromise }: { messagePromise: Promise<string> }) {
  const message = use(messagePromise);
  const theme = use(ThemeContext);

  return <p style={{ color: theme.fg }}>{message}</p>;
}
```

- Integrates natively with **`<Suspense>`** (renders fallback while the Promise is pending) and **Error Boundaries** (catches rejected Promises).
- Unlike Hooks, `use()` **can be called conditionally** (inside `if` statements and loops).

> [!WARNING]
> Pass a **stable / cached Promise** (created outside render, passed from a parent/Server Component, or cached). Creating a new `fetch()` Promise inside render restarts it on every render.

---

### `cache()` API (React Server Components)

Memoizes the result of a function per server request/render tree in **React Server Components**. Subsequent calls with the same arguments return the cached result immediately (eliminating duplicate DB/API calls across sibling components).

```ts
import { cache } from "react";

const getData = cache(async (val: number) => {
  await new Promise((resolve) => setTimeout(resolve, 2000));
  return val;
});
```

> [!IMPORTANT]
> Define `cache(...)` **outside** of your component function. Calling `cache()` inside a component allocates a fresh cache on every render and defeats memoization.

---

### `React.lazy` & `<Suspense>` (Code Splitting)

`React.lazy` splits a component out of the main bundle so it downloads only when rendered for the first time.

- Accepts a loader returning a `Promise` resolving to a module with a **`default` export**.
- Wrap in `<Suspense fallback={...}>` to display fallback UI while the chunk fetches.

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

Forces React to flush updates inside the callback **synchronously**, committing real DOM changes immediately rather than batching asynchronously.

```ts
import { flushSync } from "react-dom";

flushSync(() => {
  setSomething(123);
});
// Real DOM already reflects 123 here
```

> [!WARNING]
> `flushSync` bypasses batching and can hurt performance. Reserve it strictly for cases like integrating with imperative third-party DOM libraries or immediately reading updated DOM scroll/focus state.

---

### Browser Resource Hints (`react-dom`)

React 19 exposes declarative resource hints directly from `react-dom` (hoisted cleanly into `<head>`):

```ts
import { prefetchDNS, preconnect, preload, preinit } from "react-dom";

prefetchDNS("https://api.example.com");
preconnect("https://cdn.example.com");
preload("https://cdn.example.com/font.woff2", { as: "font", crossOrigin: "anonymous" });
preinit("https://cdn.example.com/widget.js", { as: "script" });
```

| API | What It Does | When to Use |
| --- | --- | --- |
| **`prefetchDNS(href)`** | Resolves IP address (DNS lookup only; lightest weight) | Origins you *might* request from soon |
| **`preconnect(href)`** | Opens full connection (DNS + TCP + TLS handshake) | High-confidence origins you'll fetch from imminently |
| **`preload(href, opts)`** | Downloads a resource early *without* executing it (`as: "font" \| "style" \| "script" \| "image"`) | Critical fonts, images, or scripts needed shortly |
| **`preinit(href, opts)`** | Downloads **and** executes/applies a script or stylesheet early | Critical styles/scripts needed immediately on interaction or paint |

---

Previous: [04 · Performance & Patterns](./04-performance-and-patterns.md) · Next: [Flashcards Cheatsheet](./flashcards-cheatsheet.md)
