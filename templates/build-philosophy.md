# Build philosophy (strict)

1. **Plan before code.** For any non-trivial task, first state the plan, files to touch, and why — then proceed only on small steps.
2. **Vertical slices only.** Each step ends in something runnable and demoable.
3. **Clarity over cleverness.** No premature abstractions, no generic "policies" tables, no speculative config.
4. **Idempotent generators.** Re-running a generator (seed, scaffolder, demand calculator) replaces prior generated rows for the same scope; it never duplicates.
5. **End every change with a report**: what changed, files touched, how to run, how to test, what's missing, risks/debt.
   5a. **For any complex or multi-step task, create a to-do list up front** and update it as steps are completed. This lets the owner track progress step by step.
6. **Never silently refactor architecture.** Explain first.
7. When something is unclear, pick the simplest workable option and state the assumption.
8. **Duplication is OK in Week 1.** Resist the urge to extract abstractions until the second or third near-identical occurrence makes the right shape obvious.
