# Workers Knowledge Base

A single Obsidian vault holding knowledge for all workers, one folder per worker,
version-controlled with git.

## How it's organized

```
Workers Knowledge Base/   ← open THIS folder as the vault in Obsidian
├── _Shared/              ← FAQs, templates, glossary shared across workers
├── Thrivewell/           ← one folder per worker
└── ...                   ← add a new folder for each new worker
```

## Conventions

- **Open the top-level folder as the vault** — not the individual worker folders.
  Cross-worker `[[wikilinks]]`, global search, and the graph all work because it's
  one vault.
- **One folder per worker.** Keep anything reusable in `_Shared/`.
- The `_` prefix on `_Shared` keeps it sorted to the top of the file list.

## Adding a new worker

1. Create a new folder at the top level (e.g. `Acme/`).
2. Add notes inside it.
3. Commit.

## Git

`.obsidian/workspace.json` and OS cruft are git-ignored (see `.gitignore`) so live
UI state doesn't create noise or merge conflicts. The rest of the Obsidian config
(plugins, theme, hotkeys) is tracked so your setup travels with the repo.
