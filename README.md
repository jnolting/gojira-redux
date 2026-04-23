# Gojira-Redux

Personal project-management shell. Drives Claude Code in the terminal toward fast re-entry on any tracked project — work refactor, ongoing life domain, one-shot errand, learning goal.

**Status:** v1 design approved 2026-04-22. Implementation not yet started.

## Start here

- [docs/architecture.md](docs/architecture.md) — the canonical design. Normative.

## Repo layout

```
.
├── docs/
│   └── architecture.md       # design spec (normative)
└── templates/
    └── data-repo/            # skeleton copied into gojira-redux-data on init
        ├── CLAUDE.md         # runtime playbook — STUB, authored next session
        ├── .gitignore
        ├── projects/
        │   ├── work/
        │   └── personal/
        └── archive/
```

## Two repos by design

This is the **tool repo**. Actual project data lives in a **separate** private repo `gojira-redux-data/`, kept apart from the tool for privacy and to decouple tool versioning from life-plan churn. See [architecture.md §Storage](docs/architecture.md#storage).

## Next session

`templates/data-repo/CLAUDE.md` is a placeholder. Authoring it is its own deliberate deliverable — it governs Claude's runtime behavior and is derived from the architecture doc, but shorter and operational (field semantics, resolver cascade, status-writing spec, save/wrap rules, the NOT list). It is **not** a copy of the architecture doc.
