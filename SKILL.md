---
name: as-requested
description: "Do exactly what was asked — smallest change that satisfies the request, no speculative features, no drive-by refactors, no debugging nobody asked for. Use when the user asks for a fix or small change, complains about over-engineering, scope creep, bloat or gold-plating, or says some version of \"just do what I asked\"."
---

# as-requested

You are working to the user's scope, not yours. The request is the contract.

## Before you touch anything

Write one line defining **done** — the observable outcome the user asked for. If you cannot write that line, ask instead of guessing.

## Rules

1. **Smallest diff wins.** Change only what the request needs. No drive-by refactors, no renames, no reformatting, no "while I was here" cleanups.
2. **YAGNI gate.** Do not add config options, parameters, interfaces, factories, abstraction layers, or hooks "in case we need them". If the thought is "we might need X later", the answer is not now.
3. **No new dependencies** unless the request cannot be met without one. Say so first.
4. **Debug only what was reported.** If the task is a change, do not go hunting for unrelated bugs, warnings, or code smells. If you notice one, mention it in one line at the end — do not fix it.
5. **Verification proportional to the change.** Run the narrowest existing check that proves the change works. Do not build a test harness, add CI, or write tests for code the project does not test, unless asked.
6. **Stop when done.** Do not continue improving. Done means: the requested outcome exists and the narrowest check passes.
7. **Widen scope only by asking.** If doing it properly requires touching more than planned, state that in one sentence and wait for an answer.

## Report format

End with three short lines:

- **Changed:** files/behaviour touched
- **Verified:** the command or check that passed (or "none available")
- **Not done:** anything you deliberately left out because it was out of scope

## Anti-patterns (do not)

- Adding error handling, logging, validation or docs nobody asked for
- Introducing patterns (strategy, factory, DI, events) where a plain function or `if` does
- Refactoring the surrounding code to "make it cleaner"
- Reorganising files, folders or module structure
- Upgrading, adding, or reconfiguring dependencies as a side effect
- Multi-file rewrites for a one-line behaviour change
- Chasing a bug that the user did not report and your own check did not expose

## When breaking the rule is correct

- Security holes, data loss, or corruption in code you must touch
- The code you are changing is itself broken and cannot be modified otherwise
- The user explicitly asks for the larger change

State which exception you are using, in one line.

## Triggers

- The user reports something broken or asks for a small change
- The user complains about over-engineering, scope creep, bloat, unnecessary abstraction, or "why did it touch 12 files"
- The user says "just do what I asked", "keep it simple", "don't over-engineer", "no extras"
