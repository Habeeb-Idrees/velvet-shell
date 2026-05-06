# Week {{WEEK_N}} Build Manager Checklist — {{APP_NAME}}

## Week {{WEEK_N}} objective

{{OBJECTIVE}}

By the end of Week {{WEEK_N}}, the app should let you:
- _<bullet 1: a thing the user/operator can do>_
- _<bullet 2>_
- _<bullet 3>_

Out of scope for Week {{WEEK_N}}:
{{OUT_OF_SCOPE}}

Week {{WEEK_N}} is about **<one-phrase theme>**, not **<the thing it's NOT about>**.

---

## Why Week {{WEEK_N}} matters

_<2–4 sentences explaining what previous weeks proved/built and why this week is the natural next step. Reference the most recent `weekN-1-notes.md` if it exists.>_

---

## Week {{WEEK_N}} success state

At the end of the last session, you should have:
{{SUCCESS_STATE}}

If _<one-sentence acceptance test the operator can perform end-to-end>_, Week {{WEEK_N}} is a success.

---

## Week {{WEEK_N}} project rules

### Rule 1
_<the most important guard for this week — e.g., "Do not let Claude add new scheduling intelligence this week.">_

### Rule 2
_<second guard>_

### Rule 3
_<third guard>_

### Rule 4 — Every session must end with:
- what changed
- what files changed
- how to run
- how to test
- what pain point / scope item it addressed
- what still feels rough

(This is the standard end-of-change report from the build philosophy.)

---

## Week {{WEEK_N}} guiding principle

**_<one-sentence north star — e.g., "Polish the path the operator actually walks.">_**

---

## Week {{WEEK_N}} feature priorities

### Priority 1 — _<highest-value thing>_
_<2–4 sentences>_

### Priority 2 — _<next>_
_<2–4 sentences>_

### Priority 3 — _<next>_
_<2–4 sentences>_

### Priority 4 — _<next, if needed>_
_<2–4 sentences>_

---

## Master session control prompt

Use this at the start of each Claude session for Week {{WEEK_N}}:

> We are in Week {{WEEK_N}} of a layered app build. Your job is to behave like a careful senior engineer. Do only the requested step. Do not add extra features. Before writing code, state the plan in 5 bullets max. After coding, report changed files, how to run, how to test, and any risks. Keep the architecture simple and beginner-friendly.

---

# Session 1 — _<title>_

## Goal
_<what this session produces>_

## Prompt
> _<the literal prompt to paste into Claude Code at the start of this session>_

## Acceptance check
- _<criterion 1>_
- _<criterion 2>_

---

# Session 2 — _<title>_

## Goal
_<what this session produces>_

## Prompt
> _<the literal prompt>_

## Acceptance check
- _<criterion>_

---

<!--
Repeat the Session block for every planned session ({{SESSION_COUNT}} total).
The skeleton above shows the shape; copy-paste and renumber as you fill in the week.
-->

---

## Suggested Week {{WEEK_N}} order of work

Safest sequence:
1. _<step>_
2. _<step>_
3. _<step>_

---

## What to prepare before coding Week {{WEEK_N}}

_<anything that must exist before Session 1 — a real test data set, an operator on standby, a reference document, an external account, etc.>_

---

## Control prompts if Claude goes off track

### If Claude tries to add scope outside Week {{WEEK_N}}
> Stop. Week {{WEEK_N}} is about _<theme>_. Defer that to a future week.

### If Claude overcomplicates infrastructure
> Keep it simple. Improve what exists rather than add new layers.

### If Claude becomes unclear
> Before continuing, explain in plain English how this gets us closer to Week {{WEEK_N}}'s success state.

---

## End-of-session manager checklist

At the end of every Week {{WEEK_N}} session, confirm:

- Did Claude only do the requested scope?
- Does the app still run?
- Do I know which files changed?
- Do I know how to test the changes?
- Did we avoid feature creep?

If any answer is no, do not move on yet.

---

## Suggested pacing

- 2 to 4 sessions per day
- _<any week-specific cadence note — e.g., "observe the operator workflow before over-polishing">_
- finish docs / notes / release artifacts before declaring the week done

---

## Immediate next steps

Before starting Week {{WEEK_N}} with Claude:
1. save this checklist
2. _<any prep step>_
3. start Session 1

When the week is done, run `/velvet-shell week-end {{WEEK_N}}` to close it out.
