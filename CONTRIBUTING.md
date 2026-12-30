# Contributing to Everything Software

Thank you for helping turn this into one of the most useful, accurate, and readable engineering references on GitHub!

Every contribution counts — fixing a typo, clarifying an explanation, adding a version caveat, improving a diagram, proposing a new topic, adding Anki cards, or opening a full guide.

**Quick ways to help:**

- **Star the repo** so more developers discover it.
- **Open a PR** with fixes, new sections, better code examples, or new topics.
- **Open an Issue** to suggest improvements, request topics, or flag outdated APIs.

---

## Folder Layout

Each topic gets a top-level lowercase folder:

```text
<topic>/
├── README.md                  # Topic overview, reading order, Anki deck link
├── 01-<subtopic>.md           # Ordered concept guides
├── 02-<subtopic>.md
└── flashcards-cheatsheet.md   # Collapsible Q&A for fast recall & interview prep
```

---

## Guide Writing Checklist

- **Lead with the mental model** — plain-English explanation and (where useful) a crisp analogy before diving into internals.
- **Show concrete code** — minimal, typed where helpful, with bad vs. good diffs for common mistakes.
- **Verify technical accuracy** — double-check against official docs and note version differences (e.g., React 18 vs. React 19) using GitHub alerts (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`).
- **Keep diagrams readable** — use Mermaid flowcharts/sequences where control flow or data structure layout benefits from a visual.
- **Quote Mermaid labels** containing parentheses, brackets, slashes, or special characters so GitHub renders them cleanly.
- **Tag code blocks** with a language (`tsx`, `jsx`, `ts`, `js`, `text`, etc.).
- **Sync flashcards** — when adding a meaningful concept, add a concise Q&A entry to that topic's `flashcards-cheatsheet.md` so the cheatsheet and Anki exports stay complete.

---

## Submitting a Pull Request

1. Fork the repo and create a branch (e.g., `docs/react-use-effect-cleanup` or `feat/postgres-indexes`).
2. Keep edits focused and consistent with existing Markdown formatting.
3. Preview your rendered Markdown locally (or on GitHub) to confirm links, anchors, tables, and Mermaid diagrams render cleanly.
4. Open a PR using the repository PR template describing *what* changed and *why*.

Ideas, constructive critiques, and structural suggestions are always welcome via Issues!
