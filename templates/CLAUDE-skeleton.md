# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

{{APP_NAME}} — _<one-line description: what it does, who uses it, why it exists>_.

The full vision is being built in **weekly layers**. **Only implement the current week's scope.** When in doubt, refer to the latest `weekN-build-manager-checklist.md` in `docs/checklists/` for what's in scope, and the latest `weekN-notes.md` in `docs/notes/` for what's already done.

## Phase scope (do not jump ahead)

- _<this list grows one bullet per week as `/velvet-shell week-end N` runs>_

Out of scope until explicitly approved: _<list anything explicitly off the table — auth, Docker, drag-and-drop, multi-tenant, etc.>_

## Build philosophy (strict)

1. **Plan before code.** For any non-trivial task, first state the plan, files to touch, and why — then proceed only on small steps.
2. **Vertical slices only.** Each step ends in something runnable and demoable.
3. **Clarity over cleverness.** No premature abstractions, no generic "policies" tables, no speculative config.
4. **Idempotent generators.** Re-running a generator (seed, scaffolder, demand calculator) replaces prior generated rows for the same scope; it never duplicates.
5. **End every change with a report**: what changed, files touched, how to run, how to test, what's missing, risks/debt.
   5a. **For any complex or multi-step task, create a to-do list up front** and update it as steps are completed. This lets the owner track progress step by step.
6. **Never silently refactor architecture.** Explain first.
7. When something is unclear, pick the simplest workable option and state the assumption.
8. **Duplication is OK in Week 1.** Resist the urge to extract abstractions until the second or third near-identical occurrence makes the right shape obvious.

## Architecture

_<fill in once chosen — e.g., "FastAPI backend on port 8000 + Next.js frontend on port 3000, SQLite via SQLAlchemy, no auth.">_

### Data model

_<list tables/entities as they're added each week. Keep this section current; it's the contract.>_

## Commands

_<fill in the canonical run/test/build commands once they exist. Examples:>_

```bash
# Backend
# cd backend && <python> -m uvicorn app.main:app --reload

# Frontend
# cd frontend && npm run dev

# Tests
# ./scripts/test.sh
```

## Notes for future sessions

- The methodology this project follows is captured in the `velvet-shell` skill (`~/.claude/skills/velvet-shell/`). Run `/velvet-shell week-start <N>` at the beginning of each week and `/velvet-shell week-end <N>` at the end. After every non-trivial change, run `/velvet-shell session-end` to emit the standard report.
- Weekly checklists live in `docs/checklists/`. Weekly notes live in `docs/notes/`. Operator/release/deployment guides live in `docs/guides/`. Reference materials (screenshots, mocks, templates) live in `docs/references/`.
- _<Add app-specific notes here as they emerge: gotchas, pilot-target details, cross-platform rules, secret-handling rules, etc.>_

---

_Project scaffolded {{TODAY}} via `/velvet-shell new-app {{APP_SLUG}}`._
