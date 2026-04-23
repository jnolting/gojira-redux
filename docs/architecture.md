# Gojira-Redux — Architecture

**Version:** v1
**Date:** 2026-04-22
**Status:** Design approved by Joseph. Implementation not yet started.

---

## Primary job

Redux's first job is **re-entry** — letting Joseph sit down cold and get oriented on any tracked project in under a minute. Planning, status tracking, and next actions all serve this. If a feature doesn't serve re-entry, it doesn't belong.

The primary interface is Claude Code in the terminal. Joseph opens Claude Code in the data repo, says "let's work on X," and Redux loads that project's context and drives from there.

The re-entry surface is a **two-layer card**: first screen shows `name · one-line status · winning-claim next-thing`. The second layer (history, decisions, children, artifacts) is pulled explicitly on command. Optimizes for "I just need to know where I am and what's next"; punishes nothing when depth is actually wanted.

---

## Design principles

Eight principles. Every feature decision derives from one of these. Conflicts between principles are resolved by the order below (1 is strongest).

1. **Re-entry first.** The primary job is cold re-entry in under a minute. Every feature serves this.
2. **Files are files.** Primary path is conversation; the file is the escape hatch. No forms, no locks, no checksums, no Claude-owned headers. Direct edit in vim is supported and must never break anything.
3. **Fields, not modes.** Projects don't declare a type or a current mode. They have fields. Resolvers claim off those fields. The card's state emerges.
4. **Pull, not push.** Redux answers when asked. It never initiates — no notifications, digests, or proactive signals.
5. **Read-only integration.** Redux reads from external sources (Google Calendar, Azure DevOps, Notion, email). It never writes to them. This invariant is load-bearing; breaking it anywhere breaks it everywhere.
6. **Explicit save, explicit wrap.** Exploration is free. Commitment is deliberate. Conversations do not auto-commit.
7. **Low activation friction.** Creating a project is three questions. Fields accrete organically as information becomes real.
8. **No surveillance.** Redux tracks project state, not user performance. No metrics on Joseph — ever. The slide from tracker to self-surveillance tool happens through metrics.

---

## Project model

### Files are files

One markdown file per project. YAML frontmatter holds structured fields; the body holds the Status section and the History section. Any editor can open it. `grep` / `rg` is a first-class tool. `git diff` shows what changed.

No checksums. No ownership headers. No locks. No magic comments. If Joseph edits `dad.md` in vim, Redux reads the new content on next access. Nothing to break, nothing to reconcile.

### Direct file operations are valid

"Files are files" cashed out concretely:

- **Deleting a project file in vim** (`rm projects/work/dean.md`) — project stops appearing in `/today`, in `work on X` fuzzy matches, anywhere. No tombstone, no reconciliation.
- **Creating a project file by hand** with valid YAML frontmatter and a Status section — Redux picks it up on the next scan. Useful for importing projects from elsewhere without going through `/new`.
- **Moving a file to `archive/`** by hand (`mv projects/personal/retro.md archive/`) — equivalent to a hypothetical archive command. Redux treats `projects/**/` as the live set; anything outside that scope is ignored.
- **Renaming a file** — the project is known by the new name. History stays intact.
- **Editing frontmatter or body in vim** — next read reflects the edits.

No Redux metadata lives outside the file itself. There is no shadow state to desynchronize.

### Field catalog

| Field | Type | Purpose | Maintained by |
|---|---|---|---|
| `name` | string | Display name | Set at `/new`, rarely changes |
| `area` | `work` \| `personal` | Determines directory | Set at `/new` |
| `status` (body section) | prose (2 sentences) | What's true now | Claude at `/wrap`, per status-writing spec |
| `imperative` | string \| null | Current Claude-written next action | Claude during conversation |
| `waiting_on` | `{what, chase_due?}` \| null | Blocker, optional chase date | Claude during conversation |
| `decisions_open` | list of strings | Unresolved decisions | Claude during conversation |
| `calendar` | string \| null | Google Calendar query (tag or keyword) | User at creation or organic |
| `cadence` | `{interval, last_completed}` \| null | Habit cadence | User at creation or organic |
| `children` | list of file paths | Child projects (rollup only) | Organic |
| `target_date` | date \| null | Self-declared deadline | Organic — Claude offers inline capture when user volunteers one |
| `silence_threshold` | duration \| null | Days of inactivity before silence-prompt fires; `null` disables | Set at `/new`, tunable |
| `shelved_until` | date \| null | Suppress all resolvers until this date | User command |
| `last_touched` | timestamp | Automatic; tracks real value changes in maintained fields | Automatic |

Everything except `name`, `area`, and `last_touched` can be null or empty. A project with only those three is still a valid project — its resolvers just mostly abstain.

**Maintained fields** (used for `last_touched` purposes): `status`, `imperative`, `waiting_on`, `decisions_open`. Reads never update `last_touched`. No-op saves never update `last_touched`. Only real value changes do. Without this rule, silence-prompt never fires.

### File layout

```markdown
---
name: Dad
area: personal
calendar: "#dad"
cadence: null
target_date: null
silence_threshold: 10d
shelved_until: null
last_touched: 2026-04-19
waiting_on:
  what: "MRI results from Dr. Smith"
  chase_due: 2026-04-25
imperative: null
decisions_open: []
children: []
---

# Status
Waiting on MRI from Dr. Smith, expected this week. Dad stable, no new symptoms.

# History
## 2026-04-19
(Claude-written session notes from /wrap.)

## 2026-04-15
...
```

### Status-writing spec (normative)

The Status section is what Joseph reads on re-entry. A bad status is worse than no status — it gives false confidence.

**Rules:**
- **Exactly two sentences.** Not three. Not one.
- **Present tense.** What is true *now*, not what happened.
- **No summarization of the conversation.** Joseph doesn't care what was discussed; he cares about the current state of the project.
- **Load-bearing facts first.** Blockers, deadlines, current concrete state.

**Bad:**
- *"Discussed MRI results with user."* — describes the conversation, not the state.
- *"Working on documentation."* — vague, zero information.
- *"Multiple items open including X, Y, and Z; made progress on Y."* — meanders, past-tense.

**Good:**
- *"Waiting on MRI from Dr. Smith, expected this week. Dad stable, no new symptoms."*
- *"ICRS search page is ported and tested; next is Mega-Menu. Blocked on UX review from Kara."*
- *"Decided: one-desktop-per-Claude. Working on the launcher script; macOS-only so far."*

If Claude cannot honestly write a two-sentence status that survives the rules, Claude **refuses `/wrap`** and says why. Joseph decides what to do next — extend the session to resolve the underlying ambiguity, fall back to `/save`, or adjust the status manually in the file. Claude does not silently downgrade a `/wrap` to a `/save`.

---

## Resolvers

Resolvers are **pure functions over a project's fields**. Each either abstains or emits a `Claim { text, priority }`. The card's third slot shows the highest-priority claim. When fields change, claims change, card re-renders.

Projects do not declare a mode. Mode is emergent from field state.

### Default priority table

| Resolver | Fires when | Default priority |
|---|---|---|
| Blocked (chase-due) | `waiting_on.chase_due` ≤ today | 5 |
| Deadline (overdue) | `target_date` < today | 5 |
| Decision-pending | `decisions_open` non-empty | 4 |
| Scheduled (near-term) | linked calendar event within 24h | 4 |
| Deadline (near-term) | `target_date` within 7 days | 3 |
| Imperative | `imperative` non-null | 3 |
| Scheduled (normal) | linked calendar event upcoming beyond 24h | 2 |
| Cadence | `cadence.next_due` ≤ now | 2 |
| Rollup | project has children with open work | 1 |
| Blocked (passive) | `waiting_on` set; no chase_due or chase_due > today | 1 |
| Silence-prompt | `now − last_touched > silence_threshold` | 0 |

Multiple resolvers may claim simultaneously; highest priority wins.

**Shelving short-circuit:** if `shelved_until` is set and in the future, all resolvers abstain. The project will not appear in `/today` until the shelve date passes.

**Offline behavior:** resolvers that depend on external sources (Scheduled) abstain when the source is unreachable. Offline Redux still works for Imperative / Decision-pending / Blocked / Cadence / Deadline / Silence-prompt / Rollup.

### Proof walkthrough: Dad

Starting fields:
```yaml
name: Dad
status: "Last visit Thu. Doing OK. Med review with Dr. Smith."
calendar: "#dad"
last_touched: 2026-04-19
silence_threshold: 10d
```

Today is 2026-04-22.

**A — routine week, neurologist Thu 4/24 2pm.**
- Scheduled(normal) @ 2. Silence-prompt: 3d < 10d, abstains.
- **Winner:** Scheduled(normal).
- Card: *"Dad · doing OK, med review pending · Neurologist Thu 2pm."*

**B — Dad calls needing a prescription pickup. Claude writes `imperative: "Pick up lisinopril refill from Walgreens"`.**
- Imperative @ 3. Scheduled(normal) @ 2.
- **Winner:** Imperative.
- Card: *"Dad · doing OK, med review pending · Pick up lisinopril refill from Walgreens."* Neurologist appt moves to drill-down.

**C — it's now Wed 4/23; neurologist is tomorrow; imperative still open.**
- Scheduled(near-term) @ 4. Imperative @ 3.
- **Winner:** Scheduled(near-term).
- Card: *"Dad · … · Tomorrow 2pm neurologist — leave by 1:15."*

**D — waiting on MRI results. `waiting_on: {what: "MRI results", chase_due: 2026-04-25}`.**
- On 4/22: Blocked(passive) @ 1. Scheduled(normal) @ 2. **Winner:** Scheduled. Passive block is visible on drill-down only.
- On 4/25: Blocked(chase-due) @ 5. **Winner flips.** Card: *"Dad · … · Chase Dr. Smith: MRI results (overdue)."*

**E — no scheduled event, no activity, 12 days since last touch.**
- All resolvers abstain except Silence-prompt @ 0.
- Card: *"Dad · Last visit Apr 10 · Dormant 12 days — check in?"*

Model survives all five states with zero mode declarations. Card rewrites emerge purely from field state.

---

## Interaction loop

### Primary interface

Joseph opens Claude Code in `gojira-redux-data/`. The data repo has a `CLAUDE.md` that primes Claude on:
- Field catalog and meanings
- Resolver cascade and priority rules
- Status-writing spec (normative)
- Save / wrap semantics
- The NOT list (anti-patterns to refuse)

Most interactions are conversation. *"Work on Dean"* / *"show me Dad"* / *"what am I waiting on?"* / *"shelve retro gaming"* — Claude recognizes these from the CLAUDE.md playbook.

### Canonical verbs (slash-command shortcuts)

| Command | Purpose |
|---|---|
| `/today [work\|personal\|all]` | Ranked list by winning-claim category. Default scope: all. |
| `/new` | Start a new project (three-question interview). |
| `/save` | Commit current draft field updates to file. Session continues. |
| `/wrap` | Rewrite status, append history entry, save, git-commit. Session ends. No auto-push. |

All other operations are conversational. No additional commands in v1.

### Flow: `work on X`

1. Fuzzy-resolve *X* to a file under `projects/**/`. If ambiguous, list candidates. If no match, Claude asks "new project?"
2. Read the file.
3. Render the card: `name · status · winning-claim third slot`.
4. Offer drill-down pointers: history · decisions · children · artifacts.
5. Enter working conversation. Field updates accumulate in draft (in-memory) until `/save` or `/wrap`.

### Flow: `/new` — the project-definition interview

**Three questions, no fourth:**
1. Name?
2. Work or personal?
3. One sentence — what is this project and why does it exist?

Save a stub file with those three + empty structured fields. No calendar, no cadence, no imperative, no deadline required.

**Organic detection above the three-question floor.** If the user volunteers information during the interview or subsequent conversation that maps to a field, Claude offers inline capture:
- *"You mentioned 'before summer,' want to set a target date?"*
- *"You said 3x a week — want to set a cadence?"*
- *"You mentioned Dean's emails — want to link a source?"*
- *"You said 'first thing is X' — want me to set that as the imperative?"*

**Declining is zero-friction.** *"skip"* or silence moves on. Field stays empty. Never required.

**Escape hatches on the three core questions.** *"skip"* / *"I don't know yet"* is always valid. Name gets a placeholder slug. Area defaults to `personal`. Why can be empty.

**Anti-pattern to refuse:** a wizard that front-loads calendar, cadence, deadline, source, and first imperative before the project can exist. This violates principle 7. The silence-prompt resolver is the safety net for under-specified projects — they'll come back around.

### Flow: `/today`

1. Scan all `projects/**/*.md`.
2. Run the resolver cascade on each (respecting `shelved_until`).
3. Group by winning-claim category in priority order.
4. Rate-limit silence-prompts: **max 2 per call, rotating.**
5. Output the grouped list. No commentary, no ranking advice.

Output shape:

```
Today — 2026-04-22

BLOCKED (chase-due today)
  — none —

DECISION-PENDING
  Orchestration system — decide: one desktop per Claude vs tmux

SCHEDULED (near-term)
  Dad — Neurologist Thu 2pm (in 2 days)
  Dean — review call with Dean 4pm (today)

IMPERATIVE
  Remove knockout (ICRS) — port search-page to vanilla JS
  RE-Documentation — triage v8 pages 42–60

CADENCE (due)
  Drone — practice session due (last: 4d ago)
  Bass — practice session due (last: 3d ago)

DORMANT
  Retro gaming — 23 days. Shelve or resume?
```

### Save and wrap semantics

| Command | Writes file? | Updates `last_touched`? | Appends history? | Git commit? |
|---|---|---|---|---|
| `/save` | Only if any maintained field changed | Only on real change | No | No |
| `/wrap` | Yes; rewrites `status` section | Only on real change | Yes, timestamped block | Yes — one commit, Claude-written one-line message |
| (end of session, no command) | No | No | No | No |

**Exploratory conversations evaporate** if uncommitted. This is a feature. Lets Joseph have conversations that don't go anywhere without polluting the record.

**Session-close without `/save` or `/wrap` discards all draft changes.** Deliberate, but stated plainly so it is not a surprise. If Claude Code closes, the session times out, or Joseph exits without issuing either command, every pending field update is gone and the file on disk is untouched.

**Draft visibility.** During a session, if Joseph asks *"what have we changed?"*, Claude shows the current draft diff against the file on disk. No checksums, no locks — just the diff for awareness.

**`/wrap` triggers are explicit only.** No inference from topic switches, no inference from time elapsed, no inference from silence. Joseph types `/wrap` or says "wrap."

---

## Resurfacing

Pull-only. Redux surfaces information when Joseph asks; never before.

### Primary surface

`/today` (see shape above). No daily briefing. No morning digest. No scheduled prompt. No OS notification. If Joseph doesn't run `/today`, nothing surfaces.

### Silence-prompt defaults (tunable per-project)

| Project shape | Default `silence_threshold` |
|---|---|
| Active work project | 7d |
| Ongoing domain (Dad, learning) | 10d |
| Hobby (Drone, Bass, retro, 3d printing) | 45d |
| Rollup child | Inherit from parent; fallback 30d |
| Explicit `null` | Never fires silence-prompt |

### Shelving

Field: `shelved_until: <date>`. Invoked conversationally: *"shelve retro gaming for 30 days."* All resolvers abstain until the date passes.

Purpose: prevents the "I keep seeing this and dismissing it" failure by making dismissal explicit and time-boxed. Shelving is **not archival** — archival is moving to `archive/`, a separate operation that removes the project from `/today` permanently.

---

## Storage

### Location

**Primary store:** a separate private GitHub repository `gojira-redux-data/`. Distinct from the tool repo.

**Privacy choice (explicit, not default):** Data lives on GitHub private. Revisit if content sensitivity shifts — e.g., if Joseph onboards content he wouldn't want to depend on GitHub's private-repo access controls for, or if a local-only backend becomes preferable. This is a deliberate tradeoff, documented here so future decisions can treat it as reopenable rather than baked-in.

### Directory structure

```
gojira-redux-data/
├── CLAUDE.md                  # primes Claude on the Redux playbook
├── .gitignore                 # excludes drafts, scratch, cache
├── projects/
│   ├── work/
│   │   ├── dean.md
│   │   ├── remove-knockout-icrs.md
│   │   └── ...
│   └── personal/
│       ├── dad.md
│       ├── drone.md
│       └── home-tasks.md
└── archive/
    └── (abandoned/done projects, moved by hand)
```

Single repo for v1. Splitting into `work` and `personal` repos deferred; only revisited if content sensitivity forces it.

### External sources are read-only

Principle 5 restated: Redux **reads** Google Calendar, Azure DevOps, Notion, email, whatever else. Redux **never writes** to those sources.

**Caching model: per-invocation dedup, no persistence.** Resolvers fetch external state live. Within a single `/today` invocation (or a single `work on X` card render), identical `(source, query)` pairs are cached in memory for the lifetime of that run so a resolver doesn't double-fetch when multiple projects share a source or multiple resolvers on one project reference the same query. The cache is discarded at end of run. Every new invocation starts empty. No persistent cache, no stale state to invalidate.

If offline or the source errors, the relevant resolver abstains gracefully.

### Git hygiene

- **One commit per `/wrap`.** Not auto-commit on every field change (noise). Not manual commit by Joseph (forgetting = silent loss of history).
- **Commit message is Claude-written, one line,** summarizing the session's actual changes. Example: `dad: MRI chase noted, neurologist Thu confirmed`.
- **No auto-push.** User-triggered, whenever sync is wanted.
- **`.gitignore` excludes draft / scratch state.** In-memory drafts never touch disk; any on-disk scratch (e.g., `.scratch/`, `*.draft.md`, temp session caches) must be ignored so exploratory work doesn't accidentally land via a blanket `git add`.

---

## What Redux does NOT do

Explicit constraints. These are bans, not TBDs.

1. No OS notifications, desktop popups, email digests, Slack/Discord pings, calendar holds, or any out-of-band signal.
2. No daily briefing, morning digest, or scheduled proactive summary.
3. No urgency escalation over time. "Dormant 40 days" renders the same as "dormant 14 days." No color-shift, no guilt framing.
4. No gamification — no streaks, XP, badges, completion scores.
5. No Claude-editorializing on priority. Resolvers rank; Claude does not override with opinions.
6. No auto-archival or auto-shelving. Projects leave active state only when Joseph says so.
7. No "streak broken" or "missed cadence" penalty signals. Cadence resolver fires with neutral `last: Nd ago`; no commentary.
8. No cross-project nagging inside a project view.
9. No auto-linking, auto-tagging, auto-categorization.
10. No recurring task templates. "Ceremony" is the Jira recurring-task failure mode.
11. No per-field history accretion (Jira-style comment threads on individual fields).
12. No dashboards. A screen of pie charts is information without action.
13. No AI-generated summaries on read. Status line + last history entry are what you read. Re-summarizing the full history each open drifts and introduces phantom facts.
14. No sentiment / mood / energy tracking. No "how are you feeling" prompts. No inferred emotional state. Redux tracks projects, not the user.
15. No unsolicited project suggestions. If Joseph didn't `/new` it, it doesn't exist. Claude does not propose projects based on things Joseph mentions.
16. **No metrics on the user.** No completion counts, no time-to-close, no "most-touched project," no velocity. Principle 8 as constraint.

---

## Banned (out of scope forever)

- **Cross-project dependency graph.** Engineering instinct; failure mode. Dependencies belong in status prose and `waiting_on`. Violates principles 3, 4, 7.
- **Bidirectional sync with Notion / ADO / Calendar / anything.** Violates principle 5.
- **ADO work-item creation from Redux.** Violates principle 5. The one-way-read invariant is load-bearing; breaking it anywhere breaks it everywhere.
- **Time tracking, estimation, project health scores.** Violates principle 8.
- **Multi-user / collaboration / shared projects.** Redux is Joseph's. Shared work lives in the team's authoritative tool.
- **Weekly review ceremony (`/review`).** "Ceremony" is the banned Jira recurring-task failure mode; violates principle 4. `/today` with different args covers any "look at everything" need.

---

## Grep is the search tool

Full-text search over project files is not a Redux feature. **Not deferred — not built.** If Joseph needs to find a string across projects, he runs `grep` or `rg`. Revisit only if grep stops being enough.

---

## Deferred (may revisit in a future version)

- **One-way publish-to-Notion digest.** Mirror each project's card to Notion for phone-side glance visibility. Revisit only if v1 use surfaces a real mobile need. (One-way only — writes to Notion as a mirror of Redux state, not a sync. Redux remains authoritative.)
- **Multiple data repos (work vs personal split).** Single repo for v1. Split only if content sensitivity forces it.

---

## Open tunings (expected to evolve with use)

- **Resolver priority ordering.** Defaults documented above; priorities are data, not code, and will be tuned in practice.
- **Silence-prompt thresholds.** Category defaults are starting guesses. Expect per-project adjustment.
- **Fuzzy-match tolerance for "work on X."** Start strict; loosen as collisions become frustrating.
- **Silence-prompt rotation policy for `/today`.** Max 2 per call is a starting choice; tune if dormant list feels undersurfaced or oversurfaced.

---

## Out-of-repo dependencies

- **Google Calendar.** Read-only, for Scheduled resolver. Query by tag or keyword.
- **Azure DevOps.** Read-only, when a project's source is wired to ADO work items.
- **Git + GitHub private.** Canonical store for `gojira-redux-data/`.
- **Claude Code CLI.** Primary interface.
- **Grep / ripgrep.** Search.

No other runtime dependencies in v1.
