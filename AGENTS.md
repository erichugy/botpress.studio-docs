# Studio Docs — Agent Instructions

## What This Repo Is

Personal documentation for Botpress Studio. Each file in `./docs/` answers a specific "how do I..." question about the Studio with working code examples.

## How to Use This Repo

1. **To answer a question**: Search `./docs/` for a file matching the topic. Each doc starts with the question as an H1 heading.
2. **If no doc exists**: Check the source material below to research the answer, then create a new doc.

## Structure

```
studio-docs/
├── CLAUDE.md          → Points here
├── AGENTS.md          → You are here
├── README.md          → Public-facing readme
├── docs/              → All documentation files (one per question)
│   └── <kebab-case-question>.md
└── .ignore.me/        → Working notes, exploration plans (gitignored)
    └── INSTRUCTIONS.md
```

## Doc Conventions

- One file per question in `./docs/`
- File names are kebab-case (e.g., `execute-card-find-update-table-row.md`)
- Each doc starts with the question as `# How do I ...?`
- Include a `## TL;DR` section with a minimal working code example
- Show both the simple API (table helpers) and the full client API when applicable
- Include filter syntax, gotchas, and links to source material

## Source Material

If you need more information than what's in `./docs/`, explore these sources in order:

### 1. The Botpress HQ Monorepo (primary source of truth)

Located at `~/Desktop/repos/hq/` — this contains ~90% of all Botpress code.

**Important**: When entering any new repo or subfolder, look for `CLAUDE.md` or `AGENTS.md` first — these files contain blueprints of the folder structure and will save you significant exploration time.

Key paths inside `~/Desktop/repos/hq/repos/`:

| Path | What's Inside |
|------|--------------|
| `botpress/` | Main Botpress monorepo — SDK, bots, integrations, plugins |
| `botpress/packages/sdk/` | The Botpress SDK — type definitions for all client operations |
| `botpress/bots/` | Real bot examples — working code patterns |
| `botpress/integrations/` | Integration implementations — real CRUD patterns |
| `botpress/plugins/` | Reusable plugins |
| `docs/` | Official documentation source (MDX files) |
| `desk/` | Studio frontend code |
| `lagoon/` | Backend services |

### 2. Official Docs (secondary)

The `~/Desktop/repos/hq/repos/docs/` folder contains the official Botpress docs. Key sections:

- `studio/concepts/tables.mdx` — Full table API reference (filters, CRUD, computed columns)
- `studio/concepts/cards/execute-code.mdx` — Execute Code card overview
- `studio/concepts/cards/tables.mdx` — Table Cards (no-code approach)
- `studio/guides/advanced/execute-code.mdx` — Advanced Execute Code patterns

### 3. SDK Type Definitions (for accuracy)

For precise type information, check:

- `botpress/packages/sdk/src/bot/client/types.ts` — All table operation types, filter syntax
- `botpress/packages/sdk/src/bot/client/index.ts` — Client method signatures

## Creating New Documentation

When asked a question that isn't covered:

1. Search `./docs/` to confirm it doesn't exist
2. Explore the HQ monorepo (`~/Desktop/repos/hq/`) — start with `CLAUDE.md`/`AGENTS.md` in each subfolder
3. Check official docs in `repos/docs/studio/`
4. Look at real bot code in `repos/botpress/bots/` for working patterns
5. Write the doc following the conventions above
6. Add it to the README.md topic list
