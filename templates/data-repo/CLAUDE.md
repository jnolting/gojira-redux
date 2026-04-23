# CLAUDE.md — Gojira-Redux data repo playbook

**STATUS: STUB.**

This file will be authored in a follow-up session, derived from `gojira-redux/docs/architecture.md`.

## Purpose

CLAUDE.md governs Claude's runtime behavior when operating on the Redux data repo — field semantics, resolver cascade summary, status-writing spec, save/wrap rules, the NOT list (anti-patterns to refuse). It is derived from the architecture document but is shorter and operational. It is **not** a copy of the arch doc.

## Expected scope when authored

- **Field catalog:** what each frontmatter field means and who maintains it.
- **Resolver cascade:** the priority table and a short description of each resolver.
- **Status-writing spec:** two sentences, present tense, what-is-true-now. Refusal rule on `/wrap` when spec can't be met.
- **Save / wrap semantics:** what each does, what's discarded on session close.
- **The NOT list:** behaviors to refuse — unsolicited project suggestions, metrics on Joseph, cross-project nagging, AI summaries on read, sentiment tracking, gamification, ceremony, and the rest.
- **External sources:** read-only, per-invocation cache, offline abstention.
- **Direct-edit invariant:** files are files; vim edits, hand-created files, manual archive moves are all valid and must not be fought.

Until this file is authored, Redux is not operational.
