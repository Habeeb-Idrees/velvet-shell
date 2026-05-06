# velvet-shell

A reusable methodology skill for [Claude Code](https://claude.com/claude-code) that builds beginner-safe apps in **weekly vertical slices**. It captures a plan-before-code, scope-frozen, end-of-change-reported way of working — proven over multiple multi-week build cycles — and applies it to any new project, regardless of stack.

It does **not** prescribe a stack. It **does** prescribe a rhythm: every week starts with a checklist, ends with notes, and every change ends with a 6-bullet report.

## What it gives you

- **An eight-rule build philosophy** that gets baked into every project's `CLAUDE.md` — plan before code, vertical slices only, idempotent generators, end-of-change reports, no silent refactors, etc.
- **A weekly cadence** — `week-start` writes a build-manager checklist before any code is written; `week-end` writes the weekly notes after; both feed CLAUDE.md's `## Phase scope` block so prior weeks anchor what's currently in scope.
- **Scope defense** — `scope-check` warns when a request trips the project's locked-out list. Cheerful refusal, not a hard block.
- **GitHub-ready** — `github-init` handles the first push to a private GitHub repo without ever modifying your global git config. No-reply email, repo-scoped identity, web-UI fallback when `gh` CLI isn't installed.

## Subcommands

```
/velvet-shell new-app <name>           Day 1: scaffold a new project (CLAUDE.md, docs/, Week 1 stub)
/velvet-shell github-init              One-time: push to a private GitHub repo (no global git config touched)
/velvet-shell week-start <N>           Beginning of week N: generate the build-manager checklist
/velvet-shell week-end <N>             End of week N: generate the weekN-notes.md and update Phase scope
/velvet-shell session-end              End of any change: emit the 6-bullet end-of-change report
/velvet-shell scope-check              Anytime: check the user's current ask against the locked Phase scope
```

See [`SKILL.md`](SKILL.md) for the full per-subcommand specification.

## Install

Clone into Claude Code's user skills directory:

```bash
# macOS / Linux
git clone https://github.com/Habeeb-Idrees/velvet-shell.git ~/.claude/skills/velvet-shell

# Windows (PowerShell)
git clone https://github.com/Habeeb-Idrees/velvet-shell.git "$env:USERPROFILE\.claude\skills\velvet-shell"
```

Restart Claude Code (or start a new session). The skill announces itself as `/velvet-shell` and is available from any project directory.

## A typical project lifecycle

```
/velvet-shell new-app <slug>          # scaffold CLAUDE.md, docs/, week1 stub
/velvet-shell week-start 1            # plan Week 1 before any code
... build sessions, each closed with /velvet-shell session-end ...
/velvet-shell week-end 1              # weekly notes + Phase scope updated
/velvet-shell github-init             # first push to a private GitHub repo
/velvet-shell week-start 2            # plan Week 2
...
```

## Why this exists

Every long-running project this skill was forged on shared a few failure modes the methodology defends against:

- **Scope creep mid-week** — solved by writing the checklist *before* code and the locked Phase scope block.
- **"What did we ship in Week N again?"** — solved by mandatory end-of-change reports and weekly notes.
- **Premature abstraction** — solved by Rule 8: duplication is OK in Week 1.
- **Architecture drift** — solved by Rule 6: never silently refactor.

The skill is opinionated on rhythm, agnostic on stack. Use it for Next.js, FastAPI, Rails, Phoenix, Django, Go services, or pure Python ML projects — the generated CLAUDE.md doesn't care.

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, adapt it. Attribution appreciated but not required.

## Contributing

This is a personal methodology skill. Issues and discussions are welcome; PRs that change the build philosophy itself will be considered carefully (the eight rules are load-bearing). Anything that improves the templates or the subcommand specs is fair game.
