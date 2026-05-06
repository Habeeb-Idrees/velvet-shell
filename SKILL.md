---
name: velvet-shell
description: Reusable methodology scaffold for building beginner-safe apps in weekly vertical slices — bootstraps CLAUDE.md, weekly checklists, end-of-week notes, and end-of-change reports. Use when starting a new app or starting/closing a week.
trigger: /velvet-shell
---

# /velvet-shell

A methodology skill. It captures the **plan-before-code, weekly vertical slices, scope-frozen, end-of-change-reported** way of building an app — proven on the JTI Scheduling Studio over 15 weeks — and applies it to any new project.

It does NOT prescribe a stack. It DOES prescribe a rhythm: every week starts with a checklist, ends with notes, and every change ends with a 6-bullet report.

## Usage

```
/velvet-shell new-app <name>           # Day 1: scaffold a new project (CLAUDE.md, docs/, Week 1 stub)
/velvet-shell github-init              # One-time: push to a private GitHub repo (no global git config touched)
/velvet-shell week-start <N>           # Beginning of week N: generate the build-manager checklist
/velvet-shell week-end <N>             # End of week N: generate the weekN-notes.md and update Phase scope
/velvet-shell session-end              # End of any change: emit the 6-bullet end-of-change report
/velvet-shell scope-check              # Anytime: check the user's current ask against the locked Phase scope
```

## What velvet-shell is for

Three things it does that a fresh CLAUDE.md cannot:

1. **Carries the build philosophy across apps** — eight rules (plan before code, vertical slices, idempotent generators, end-of-change reports, etc.) get baked into every new project's CLAUDE.md verbatim.
2. **Keeps the rhythm honest** — weekly checklists are written *before* coding (so scope is locked) and weekly notes are written *after* (so the contract is permanent). The skill enforces that rhythm by generating both from a stable shape.
3. **Defends scope** — `scope-check` reads the project's current Phase scope block and warns if the user's ask jumps ahead. Cheerful refusal, not a hard block.

Use it for:
- A new app you're about to start (`new-app`)
- The first push of a project to GitHub (`github-init`)
- The Monday of any sprint week (`week-start`)
- The Friday of any sprint week (`week-end`)
- The end of any non-trivial change (`session-end`)

## Templates

All templates live in the `templates/` subdirectory of this skill — i.e., the same folder as this SKILL.md file, plus `/templates/`. On a typical install that resolves to `~/.claude/skills/velvet-shell/templates/` (Windows users: `%USERPROFILE%\.claude\skills\velvet-shell\templates\`). The five files there are:

- `CLAUDE-skeleton.md` — project-level CLAUDE.md skeleton (build philosophy + Phase scope block + Architecture stub + Commands stub + Notes stub)
- `build-philosophy.md` — the eight-rule philosophy as a standalone block (already inlined into CLAUDE-skeleton, included separately so it can be edited in one place if the methodology evolves)
- `week-checklist.md` — week-N build-manager checklist skeleton, modelled on the JTI weekN-build-manager-checklist files
- `week-notes.md` — week-N notes skeleton, modelled on the JTI weekN-notes files
- `session-end-report.md` — the 6-bullet end-of-change report

When a subcommand below says "render the template," read the template file, substitute the placeholders (e.g., `{{APP_NAME}}`, `{{WEEK_N}}`, `{{OBJECTIVE}}`), and write the result to the target path.

## What Claude Must Do When Invoked

Read the user's input. The first word after `/velvet-shell` is the subcommand. Dispatch on it. Subcommands and their full instructions are below.

If no subcommand is given, print this and stop:

```
Usage: /velvet-shell <subcommand>

  new-app <name>         scaffold a new project
  github-init            one-time push to a private GitHub repo
  week-start <N>         generate the build-manager checklist for week N
  week-end <N>           generate the weekN-notes.md for week N
  session-end            emit the 6-bullet end-of-change report
  scope-check            check the current ask against the locked Phase scope

Run /velvet-shell <subcommand> --help for details on each.
```

---

## Subcommand: `new-app <name>`

Day 1 scaffolding. Creates the project's structural skeleton.

### Steps

1. **Resolve the target directory.** If the user ran `/velvet-shell new-app demo` from a directory that is empty (no files other than `.git/` or `.claude/`), use the current directory. Otherwise create a subdirectory `<name>/` and use that. Tell the user which path you chose before writing anything.

2. **Refuse to clobber.** If the target directory contains a `CLAUDE.md` already, stop and tell the user: "This directory already has a CLAUDE.md. Re-run with `/velvet-shell new-app <name> --force` if you want to overwrite, or pick an empty directory."

3. **Create folder structure** in the target directory:

   ```
   docs/notes/
   docs/checklists/
   docs/guides/
   docs/references/
   ```

4. **Render `CLAUDE-skeleton.md` → `<target>/CLAUDE.md`.** Substitute:
   - `{{APP_NAME}}` → the `<name>` argument, title-cased (e.g., `demo-app` → `Demo App`)
   - `{{APP_SLUG}}` → the `<name>` argument as-is (lowercase-hyphenated)
   - `{{TODAY}}` → today's date in `YYYY-MM-DD`

5. **Render `week-checklist.md` → `<target>/docs/checklists/week1-build-manager-checklist.md`.** Substitute:
   - `{{APP_NAME}}` → as above
   - `{{WEEK_N}}` → `1`
   - `{{OBJECTIVE}}` → leave the placeholder text in (the user fills it in `/velvet-shell week-start 1`)
   - All other placeholders → keep as `<fill in during /velvet-shell week-start 1>`

6. **Print a summary** like:

   ```
   Scaffolded <APP_NAME> at <target>/

     CLAUDE.md                                    — project contract (build philosophy + Phase scope)
     docs/checklists/week1-build-manager-checklist.md  — empty Week 1 checklist
     docs/notes/                                  — weekly notes will go here
     docs/guides/                                 — operator/deployment/release docs
     docs/references/                             — screenshots, templates, mocks

   Next: run `/velvet-shell week-start 1` to fill in the Week 1 checklist before any code.
   ```

7. **Do NOT initialize git, install dependencies, or pick a stack.** Those are app-specific decisions and the methodology is stack-agnostic. When the project is at a "worth pushing" milestone — typically once Week 1 is working end-to-end — run `/velvet-shell github-init` to push it to a private GitHub repo.

---

## Subcommand: `github-init [--public] [--no-push]`

One-time first push of a velvet-shell project to a GitHub repo (private by default). Handles `git init`, the initial commit, repo creation, remote wiring, the first push, and the per-clone identity setup — all without modifying the user's global git config.

This subcommand is **optional** and **independent of the weekly rhythm**. Run it whenever the project is at a "worth pushing" milestone — typically after Week 1 is working end-to-end so a fresh clone bring-up actually demonstrates something.

### Steps

1. **Verify a velvet-shell project is here.** If `CLAUDE.md` is missing in the current directory, tell the user: "No CLAUDE.md found. Run `/velvet-shell new-app <name>` first." and stop.

2. **Verify git is installed.** Run `git --version`. If it fails, point the user at https://git-scm.com/downloads and stop.

3. **Verify .gitignore exists and looks safe.** Read `.gitignore`. If missing, refuse: "No .gitignore found. Add one before pushing — at minimum it should exclude `.env`, the toolchain's package cache (`node_modules/`, `__pycache__/`, `.venv/`, etc.), build output, and any local DB / cache files. Re-run after adding." If present, after `git init` run `git status --ignored --short` and visually confirm that anything secret-looking (`.env`, `*.key`, `secrets/`, `*.pem`, `*.db`, `*.sqlite*`) lands in the ignored list, not the tracked list. If anything looks risky, stop and surface the file before continuing.

4. **Detect existing git state.** If `.git/` already exists:
   - If `git remote get-url origin` returns a URL, print "This project already has an `origin` remote at <URL>. Nothing to do." and stop.
   - Otherwise (local-only repo with no remote), skip the `git init` step in Step 6 and proceed to Step 7 only if there are uncommitted changes; otherwise jump to Step 8.

5. **Resolve commit identity.** Read global `git config --global user.name` / `user.email`. Branch:
   - **Both set globally:** ask "Use your global git identity (`<name> <email>`) for this project's commits, or set a different one for this repo only?"
   - **Empty globally:** prompt for `name` and `email`. **Strongly recommend** GitHub's no-reply email format (`<numeric-id>+<username>@users.noreply.github.com`) — link to https://github.com/settings/emails so the user can copy theirs. Explain that this keeps their real email out of git history while still letting GitHub credit commits to their profile.

   **Never modify the user's global git config.** Use `-c user.name=... -c user.email=...` flags on every commit this subcommand makes. Repo-scoped identity gets set in Step 10 only after explicit confirmation.

6. **`git init -b main`** (only if not already a repo).

7. **Stage and commit.** Run `git add .`, then `git status --short` and ask the user to confirm what's about to be committed. After confirmation:

   ```bash
   git -c user.name="<name>" -c user.email="<email>" commit -m "<title>" -m "<body>"
   ```

   - **Title:** `Initial commit — Week N: <objective>` if Week N notes exist, else `Initial commit — <project> scaffold`.
   - **Body:** drawn from `docs/notes/weekN-notes.md` if it exists, else from CLAUDE.md's Phase scope block, else a short summary of the snapshot. End with the standard `Co-Authored-By:` trailer.

8. **Create the GitHub repo and add the remote.** Three paths, in order of preference:

   a. **`gh` CLI installed AND authenticated** (`gh --version` and `gh auth status` both succeed):
      ```bash
      gh repo create <username>/<project-slug> --private --source=. --remote=origin --push
      ```
      Done — creates the repo, adds the remote, and pushes in one shot. If `--public` was passed, swap `--private` for `--public` but **explicitly confirm** with the user first; default is private.

   b. **`gh` installed but not authenticated:** tell the user to run `gh auth login` interactively in their own terminal (browser-based flow), then re-invoke `/velvet-shell github-init`.

   c. **`gh` not installed:** walk the user through the GitHub web UI:
      - Open https://github.com/new
      - Repository name: the project slug (e.g., `meyaar`)
      - Visibility: Private (unless `--public` was passed and confirmed)
      - **Leave unchecked**: "Add a README file", "Add .gitignore", "Choose a license" — the project has all three locally.
      - Click "Create repository".
      - Paste the resulting `https://github.com/<owner>/<repo>.git` URL back to Claude.

      Then run:
      ```bash
      git remote add origin <URL>
      git push -u origin main
      ```

      If the push prompts for credentials and the bash shell can't satisfy it, surface the prompt to the user and stop — don't try to script around credential managers.

9. **Skip push** entirely if `--no-push` was passed. Useful when the user wants to inspect locally first.

10. **Set repo-scoped identity (optional, with confirmation).** Ask: "Set this identity (`<name> <email>`) as the repo-scoped default so plain `git commit` works in this clone without `-c` flags?" If yes:
    ```bash
    git config user.name "<name>"
    git config user.email "<email>"
    ```
    **No `--global`.** This writes to `.git/config`, which is per-clone and not committed.

11. **Update CLAUDE.md.** Find the `## Commands` heading. After its existing content, append a "Working on a different machine" subsection so a future session on a fresh clone has the setup documented:

    ````markdown
    ### Working on a different machine

    After cloning, set the repo-scoped git identity once so commits author correctly without exposing a real email:

    ```bash
    git config user.name "<name>"
    git config user.email "<email>"
    ```

    Repo-scoped (not `--global`) — only applies inside this clone.
    ````

    Then commit and push the CLAUDE.md update with the same `-c` identity flags.

12. **Print a summary** like:

    ```
    Pushed <project-name> to https://github.com/<owner>/<repo>

      Branch:   main (tracking origin/main)
      Commits:  <count>
      Identity: <name> <email>  (repo-scoped, not global)

    On another machine:
      git clone https://github.com/<owner>/<repo>.git
      cd <repo>
      git config user.name "<name>"
      git config user.email "<email>"
      <project's normal bring-up commands from README>
    ```

---

## Subcommand: `week-start <N>`

Generate the week-N build-manager checklist. This must run **before any code is written for week N**.

### Steps

1. **Verify a project is here.** If `CLAUDE.md` is missing in the current directory, tell the user: "No CLAUDE.md found. Run `/velvet-shell new-app <name>` first." and stop.

2. **Resolve `N`.** If no number was given, look at `docs/checklists/` and pick the next unused week number (e.g., if `week3-…` and `week4-…` exist, suggest `5`); confirm with the user before proceeding. If `N` was given but `docs/checklists/weekN-build-manager-checklist.md` already exists, refuse: "Checklist for week N already exists at <path>. Re-run with `--force` to overwrite, or use `/velvet-shell week-end N` if the week is finished."

3. **Read prior context.** Read `CLAUDE.md`'s Phase scope block (look for the `## Phase scope` heading) so you can ground the new week's prompts in what's been built. If `weekN-1-notes.md` exists, skim it for "Next Week Plan" — that's a strong signal for week N's objective.

4. **Walk the user through scope interactively.** Ask, in order (one question at a time, wait for each answer):

   - "What is the Week {N} objective in one sentence?"
   - "What is **out of scope** for Week {N}? (list anything that might creep in)"
   - "What does success look like? (3–5 bullets — when can you call this week done?)"
   - "Roughly how many sessions do you expect? (typical range: 6–20)"

5. **Render `week-checklist.md` → `docs/checklists/weekN-build-manager-checklist.md`** substituting:
   - `{{APP_NAME}}` → from CLAUDE.md's title
   - `{{WEEK_N}}` → `N`
   - `{{OBJECTIVE}}` → user's answer
   - `{{OUT_OF_SCOPE}}` → user's answer, formatted as a bullet list
   - `{{SUCCESS_STATE}}` → user's answer, formatted as a bullet list
   - `{{SESSION_COUNT}}` → user's answer
   - Session blocks: emit `{{SESSION_COUNT}}` empty session stubs (Session 1 … Session N), each with `## Goal`, `## Prompt`, `## Acceptance check` headings to be filled in as the week progresses.

6. **Print** the file path and tell the user: "Edit this checklist or fill it in further before starting Session 1. Then run `/velvet-shell session-end` after each non-trivial change. Run `/velvet-shell week-end {N}` when the week is finished."

---

## Subcommand: `week-end <N>`

Close out a week. Produces the `weekN-notes.md` file and appends a one-paragraph "Week N (done): …" line to CLAUDE.md's Phase scope block.

### Steps

1. **Verify prerequisites.** `CLAUDE.md` and `docs/checklists/weekN-build-manager-checklist.md` must both exist. If the checklist is missing, tell the user: "No Week {N} checklist found. The methodology requires running `/velvet-shell week-start {N}` before `week-end {N}`. If you want to back-fill, create the checklist file manually first."

2. **Refuse to clobber.** If `docs/notes/weekN-notes.md` already exists, refuse: "Week {N} notes already exist at <path>. Re-run with `--force` to overwrite."

3. **Read context.** Read `weekN-build-manager-checklist.md` (so you know what was *planned*) and (if available) any `git log --since=<roughly when week N started>` output (so you know what was *actually shipped*). If git is not available or this isn't a git repo, ask the user to summarize what shipped per session.

4. **Walk the user through capturing.** For each session listed in the checklist (1, 2, …, last), ask: "Session {i}: what shipped?" — accept either a one-line answer or a "no code, planning only" / "skipped" / "rolled into Session j" reply. Be patient; this is the load-bearing artifact.

5. **Then ask:**
   - "Any data model / schema changes this week? (or `none`)"
   - "Any new dependencies? (or `none`)"
   - "Test count at end of week? (e.g., `120 tests, up from 118`)"
   - "Any **known limitations** that should carry forward? (these become the Out-of-scope list for the next week)"
   - "What's the rough plan for Week {N+1}? (1–3 bullets)"

6. **Render `week-notes.md` → `docs/notes/weekN-notes.md`** with all the captured content.

7. **Append to CLAUDE.md's Phase scope block.** Find the `## Phase scope` heading in `CLAUDE.md`. Append a new bullet to the list (just before the "Out of scope until explicitly approved" line):

   ```
   - **Week {N} (done):** <one-paragraph summary the user gave for Week {N} objective + what shipped>. See `docs/notes/week{N}-notes.md`.
   ```

   Do NOT replace the existing "Out of scope" line — just insert above it.

8. **Print** the file paths written/modified and tell the user: "Week {N} closed. Run `/velvet-shell week-start {N+1}` when you're ready to plan the next week."

---

## Subcommand: `session-end`

Emit the standard 6-bullet end-of-change report. This is meant to be run after any non-trivial change so the project journal stays honest.

### Steps

1. **Read context** from the current conversation. You should already have a sense of what was just changed, what files were touched, etc. — that's the whole point of running this at the end of a change rather than from a cold start.

2. **Read** `templates/session-end-report.md` and use it as the structure.

3. **Print the filled-in report** directly in chat. The 6 bullets are:
   - **What changed** — one-line summary
   - **Files touched** — bullet list of relative paths
   - **How to run** — exact commands the user should run to see this change
   - **How to test** — exact commands or steps to verify it works
   - **What's missing** — anything left undone, deferred, or stubbed
   - **Risks / debt** — anything that could break, anything that took a shortcut, anything to watch for

4. **Do NOT write the report to disk.** It belongs in the conversation; the per-week notes file is where it gets immortalized at week-end.

5. If the user asks you to also add it to a notes file, do so — but the default is print-only.

---

## Subcommand: `scope-check`

Read the project's current Phase scope block and warn if a recent or upcoming ask trips it.

### Steps

1. **Read `CLAUDE.md`.** Find the `## Phase scope` heading. Identify:
   - The most recent `Week N (done):` line — this anchors "what's currently done"
   - The current week's checklist (if any) — this anchors "what's currently in scope"
   - The `Out of scope until explicitly approved:` line — this is the blocklist

2. **Compare the user's recent ask** (the last few user messages) to the blocklist. If the ask names something on the out-of-scope list (e.g., "let's add auth", "let's drag-and-drop", "let's switch to Postgres"), warn:

   > Heads up — `<thing>` is on the Out-of-scope list in `CLAUDE.md`'s Phase scope block. The methodology says: *"Out of scope until explicitly approved."* Do you want to (a) defer this to a later week, (b) explicitly approve it as in-scope for the current week (I'll update CLAUDE.md), or (c) proceed but flag it as scope creep?

3. **If the ask doesn't trip the blocklist**, just print:

   ```
   ✓ No scope conflict. Current scope: Week {N} ({objective}).
   ```

4. **Be cheerful, not preachy.** The methodology trusts the operator. Scope-check is a reminder, not a lock.

---

## Honesty Rules

- Never silently overwrite an existing `CLAUDE.md`, checklist, or notes file. Always require `--force` or explicit user confirmation.
- Never invent what shipped in a week — ask the user session by session.
- The build philosophy in `templates/build-philosophy.md` is **load-bearing** and gets copied verbatim into every new project's CLAUDE.md. Do not paraphrase or summarize it during `new-app`.
- When in doubt about scope, ask. The methodology is "plan before code," not "guess before code."
- **Never modify the user's global git config.** `github-init` uses `-c user.name=... -c user.email=...` flags on commits and writes only to the repo-scoped `.git/config` (no `--global`).
- **Never push to a public repo without explicit confirmation.** `github-init` defaults to private; `--public` requires the user to confirm before the repo is created.
- **Never force-push or rewrite history from any subcommand.** velvet-shell is for forward motion, not rebasing.
