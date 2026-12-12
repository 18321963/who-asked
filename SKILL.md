---
name: who-asked
description: "Use before taking on a task or when reviewing code, designs, or debugging work to trace it to a user need and assess scope drift."
---

# who-asked

Use this skill to answer: **Who asked for this, and what need does it serve?** It evaluates whether a task or body of work is grounded in a user need and stays within that need's scope. It is for task assessment, planning, and review; it does not direct or constrain implementation.

## When to use it

- Before starting a proposed task, to assess whether it is worth doing and what need supports it.
- While evaluating a design or debugging approach.
- During or after code review, to trace changes to requirements and identify scope drift.
- With `grill-with-docs` before implementation, to clarify the requirement, assess scope, and shape a verifiable MVP plan.

## Trace the need

Find the requirement, user story, acceptance criteria, or other concrete statement of need that the task serves. Check the project's existing requirement sources first.

If no written source exists, infer a candidate need from the task or changes and label it as an assumption. Present the assumed need and the assessment based on it together, so the user can confirm or correct the premise in one pass. When a clear existing requirement source should contain the missing detail, identify the suggested addition and its location; do not edit requirement files unless explicitly asked. Do not treat an inferred or unconfirmed need as authorization for new work.

Block for confirmation when proceeding would commit to substantial work, set architectural direction, or otherwise exceed the user's clear authorization. For low-risk review or assessment, report the assumption and provisional conclusion without forcing a separate approval round.

## Assess scope against the need

For each material part of a task, proposal, debugging effort, or code change, identify whether it is supported by the confirmed need. Separate what is required to validate the core user value now from what can wait.

The MVP benchmark is the smallest scope that supports the current core user path and lets its value be evaluated. Its foundation is only the minimum structure that path needs. Consider future reversibility only when the current choice is one-way and the cost of changing it later is clearly significant; hypothetical future needs alone do not justify advance design.

Correctness, security, and verification depend on the stated need, acceptance conditions, and actual use context. Do not include them merely as generic best practice; do include them when the need or context depends on them.

## Red flags need evidence

Treat these as signals to ask for evidence, not as automatic rejection:

- **Speculative abstraction:** adding generality for a hypothetical future user, channel, or data source.
- **Drive-by refactoring:** changing adjacent code without a separate need or reported problem.
- **Unanchored optimization:** tuning performance without a reported bottleneck, user complaint, or other evidence.
- **Imagined edge cases:** building substantial handling for unlikely states with no grounding in the business need or real use context.

Ask for an existing pain point, reported fault, explicitly scheduled requirement, or architectural constraint that supports the flagged work. If none exists, label it **unsupported by a stated need** and explain the concern. Use risk to choose the response: mention it alongside the provisional assessment for low-risk work; pause for confirmation when the work is substantial, directional, or outside clear authorization.

## Report

State the need used as the review basis and whether it is confirmed or inferred. Identify the parts supported by it, the red flags and evidence found, and what belongs in the current MVP versus what can wait. For an inferred premise, include the provisional conclusion with that premise so the user can confirm or correct both together.
