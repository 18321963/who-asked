# Who-asked GitHub review and retro

**Status: Draft — repository publication and operational setup remain.**

## Purpose

Use Orca to screen GitHub pull requests and selected Issues for `who-asked` review, route applicable work to GPT-6.2-sol for a requirement-basis and scope assessment, and then use `retro` to look for evidence-backed improvements to `who-asked`.

This workflow assesses and records work. It does not implement proposed code changes or modify the `who-asked` skill automatically.

## Runtime and isolation

- Use a dedicated Orca bot named `who-asked-review` for this workflow so its GitHub connection, mounted skills, review/retro context, and run history are isolated from other bots.
- Orca dispatches GitHub events. OpenCode uses the dedicated bot's configured default free model to screen items; GPT-6.2-sol performs both `who-asked` review and retro, reusing the same context.
- Mount `who-asked` and `retro` for the dedicated bot.
- The dedicated bot must have a GitHub connector and access to the target repository before event automations can run.

## Events and screening

### Pull requests

- Screen a pull request when it is opened or receives new commits.
- OpenCode decides whether the change needs requirement-basis and scope review by `who-asked`.
- On a new commit, rerun screening/review as appropriate and update the existing current summary comment rather than posting a second top-level summary.

### Issues

- Screen a newly opened Issue. An explicit `scope-review:run` label routes it directly to GPT-6.2-sol.
- Without that label, OpenCode checks whether the body describes a design/solution evaluation or debugging investigation. Ordinary Issues are skipped.
- When OpenCode is uncertain, add `scope-review:skipped`; do not call GPT or post a comment. Adding `scope-review:run` later is the manual retry path.
- On a completed review, remove `scope-review:run` and `scope-review:skipped`, then add `scope-review:done`.
- If a user manually adds `scope-review:run` to an Issue labeled `scope-review:done`, remove `done` and rerun the review.
- Use a GitHub `issues.edited` webhook to catch Issue edits. Trigger only when the Issue body changed and either `scope-review:run` is present or the Issue has no `scope-review:*` label. Title-only edits do not trigger. An Issue with `done` or `skipped` is not automatically re-reviewed on body edit; the user can add `run` to request another review.

### Loop prevention

- Ignore events authored by the workflow bot, including its comments, Issues, and label changes. A human adding `scope-review:run` is an intentional rerun trigger.
- Deduplicate repeated events for the same repository item and commit/revision while a run is active or already completed.

## Reasoning phase

Complete these steps before ordinary GitHub publication:

1. OpenCode screens the event and decides whether `who-asked` applies.
2. For a selected item, GPT-6.2-sol runs `who-asked` against the task/change and available requirement sources. The review identifies the review basis, distinguishes supported work from unsupported scope, and assesses the minimum scope needed to validate the current core user path.
3. GPT-6.2-sol runs `retro` in the same context and produces any evidence-backed `who-asked` improvement candidate.

Red flags require evidence; they are not automatic rejection:

- speculative abstractions for hypothetical future needs
- drive-by refactoring without a separate need or reported problem
- optimization without a reported bottleneck, complaint, or other evidence
- substantial handling for unlikely cases without grounding in the need or actual use context

Do not publish review comments, create retro Issues, or change completion labels during this reasoning phase. If any reasoning step fails, make zero GitHub writes for that run. Retry the failed step once; after a second failure, report the stage and item link to the bot's Orca conversation and wait for a human rerun.

## Publication phase

After all reasoning steps succeed, publish routine, low-risk findings as ordinary GitHub comments. For automatically routed Issues, add `scope-review:run` at the start of this publication phase if it is not already present; this preserves a manual rerun path if a later GitHub write fails. On a pull request, keep one current summary comment containing the hidden marker `<!-- who-asked-review -->`. When new commits arrive, edit that comment and retain the previous conclusion in a `<details>` history section.

Require approval only when a conclusion says to stop implementation/merge or recommends abandoning or redoing the current design. Other scope concerns and deferrable work publish automatically as routine comments.

For an approval-required conclusion, pause publication: add `scope-review:pending-approval` to the PR and send the exact draft to the user in the dedicated bot's Orca conversation. These are the only pre-approval publication writes; defer review comments and retro Issues. Each approval message includes `owner/repo#PR`, the current commit, and the full draft. The user confirms or edits it in that message's context; before publishing, the bot repeats the exact conclusion it is about to publish. Do not create a draft GitHub Issue for this checkpoint.

If a new commit arrives while approval is pending, invalidate the old draft, rerun the reasoning phase for the new commit, and send a replacement approval message that explicitly says it supersedes the prior draft. Never publish an approval for an outdated commit.

## Retro Issue policy

After each completed review, run a lightweight retro using the `retro` skill in the same GPT-6.2-sol context. Limit the retro to `who-asked` itself: missed findings, false positives, rule conflicts, and review-process gaps. Exclude unrelated environment improvements.

Only a hard signal authorizes an improvement Issue: a missed finding, a false positive, or a conflict between skill rules. During publication, search for an existing open Issue about the same improvement. If one exists, add the new case as a comment; otherwise create one Issue. Routine review conclusions remain on the PR/Issue comment, while improvement tracking lives in GitHub Issues.

## Failure handling

Treat screening, review, retro, and GitHub publication as one review run for completion-state purposes. Run all reasoning first and buffer its complete outputs. On reasoning failure, make zero GitHub writes. On publication failure, keep any existing `scope-review:run`, do not mark the item `scope-review:done`, and do not publish incomplete comments or duplicate retro Issues. Retry the failed step once. Before retrying publication, read the current comments, open Issues, and labels; update an existing marked PR summary, reuse a matching open Issue, and apply only missing label or publication steps. Give each review run a stable key based on the repository item and reviewed revision (PR head commit; Issue body revision or manual-run revision). Include that key in hidden metadata on review and retro case comments; if the key is already present, skip the duplicate write. After a second failure, report the failed stage (`OpenCode screening`, `GPT review`, `retro`, or GitHub publication) and GitHub item link to the bot's Orca conversation, then wait for a human rerun.

For an automatically routed Issue that did not already have `scope-review:run`, set `run` at the start of publication so it remains available if a later GitHub write fails. Clear `run` and `skipped` and apply `scope-review:done` only after every required publication step succeeds.

## Open decisions and implementation blockers

- Create/publish this skill's GitHub repository as `18321963/who-asked`; the target is not an unrelated existing repository.
- Configure a GitHub `issues.edited` webhook into the dedicated Orca bot automation; built-in Orca events alone do not provide this trigger.
