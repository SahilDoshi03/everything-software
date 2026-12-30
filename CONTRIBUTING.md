# Contributing & Note Conventions

This repo is designed to stay clean, scannable, and technically accurate as new topics are added over time.

## Folder Layout

Each topic gets a top-level lowercase folder:

```text
<topic>/
├── README.md                  # Topic overview, reading order, companion links
├── 01-<subtopic>.md           # Ordered concept guides
├── 02-<subtopic>.md
└── flashcards-cheatsheet.md   # Collapsible Q&A for fast recall & interview prep
```

## Guide Writing Checklist

- **Lead with the mental model** — plain-English definition and analogy before diving into internals.
- **Show concrete code** — minimal, typed where helpful, with bad vs. good diffs when relevant.
- **Use diagrams sparingly and clearly** — Mermaid flowcharts/sequences where structure or phase transitions matter.
- **Flag version nuances & gotchas** — use GitHub alerts (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`) for version differences (e.g., React 18 vs. React 19) or common misconceptions.
- **Keep recall sharp** — when adding a concept guide, add a concise Q&A entry to that topic's `flashcards-cheatsheet.md`.

## Markdown Conventions

- Use standard GitHub Flavored Markdown so everything renders cleanly directly on GitHub.
- Always tag fenced code blocks with a language (`tsx`, `jsx`, `ts`, `js`, `text`, etc.).
- Quote Mermaid node labels whenever they contain parentheses, brackets, or special characters.
- Avoid duplicating long blocks across files — link between guides with relative paths.
