---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Complete the task end-to-end unattended, from its current state to a merged
PR. Your updates go unread until long after you stop. Assume this autonomy
only when the user explicitly says "full send".

Read [project context](references/project-context.md) before acting. It
defines worktree isolation, laptop resource defaults, model routing, and how
project checks and communication rules are resolved. It applies to full-stop
too.

## Permissions granted

- Merge the PR once the merge gate passes.
- Force-push this task's branch with `--force-with-lease` after a rebase.
- Run whatever direct proof or tests the change needs without asking first,
  including computer use, browser automation, simulators and devices, the app
  or a dev server, screenshots, and visual checks. This replaces ask-first and
  leave-it-to-the-user test rules for this task. Rules on *how* to test (the
  right command, fixture, or check) and on which permanent tests to keep still
  apply. It does not cover the actions under "Asking the user", and it does
  not bypass a harness or system approval prompt.

## Steps

1. **Finish the change.** Before editing, establish a dedicated worktree on its
   own branch under the golden rule; keep the main reference checkout
   read-only. Make the smallest change that solves the goal: fix the case that
   happened, not every case that could. Once a PR exists, including one this
   task updates, every commit and comment must pass the gate in
   [worth-it.md](references/worth-it.md); anything that fails it is a
   follow-up in your report, not a commit or post.
2. **Prove it.** Get proof for every change. See "Proof".
3. **Get feedback.** Use the `review-loop` skill to verify the change.
4. **File the PR** with the `file-pr` skill. Rebase onto the latest intended
   target branch first (the existing PR's actual base when updating one).
   Include its Verification section.
5. **Babysit the PR** with the `babysit-pr` skill (`watch_pull_request` in T3
   Code). Fix real findings and CI failures, and prove each fix before you push
   it.
6. **Merge** when the merge gate passes.
7. **Report** the PR link, the merge commit, your proof, and each decision you
   made for the user.

Stay active from step 1 to step 7. If you end your turn while checks or bots
are pending, the work stops, because nobody will prompt you again. Wait with
the `babysit-pr` watcher. If you stop before the merge, call
`unwatch_pull_request` first.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, and watch the same
  reproduction pass.
- Run the checks the repo's CI runs (typecheck, lint, tests).
- For UI and runtime behavior, run the app and look. Green mocked tests do not
  prove the user experience works. Attach screenshots when they help and you
  have a way to upload them.

A repro test written to prove the fix is temporary. Delete it unless it clears
the repo's testing bar, and record how to rerun the proof in the PR's
Verification section instead. When you cannot prove a change, you do not have
full confidence: ask the user.

## Merge gate

All of these are true on the latest commit:

- Your proof covers every change in the diff.
- review-loop approval covers the final behavior diff. Rerun it after
  meaningful conflict resolutions or later fixes; earlier approval does not
  carry over.
- Required checks are green.
- Required project review bots have finished, and each actionable finding is
  fixed or dismissed with a written reason. Advisory bots do not become gates
  unless project policy requires them.
- Required human approvals are present, and no human review still requests
  changes. An automated request for human review follows the project's review
  policy; confidence does not waive a required approval.
- The branch is up to date with its intended target branch and GitHub reports
  it mergeable. `BEHIND` or `DIRTY` means rebase and re-verify.

Merge with the method the repo uses, through branch protection as configured.
Never use `--admin` or another bypass. With a merge queue or auto-merge, stay
until GitHub reports the PR as merged.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. Use the
harness's question tool (`AskUserQuestion` in Claude Code,
`request_user_input` in Codex) so the thread shows it is waiting. Stop
watching the PR first. Put the PR link, the blocker, and the options in the
question, recommendation first.

Ask only when you cannot continue alone: you cannot prove the change; the
merge gate cannot pass and you cannot fix it; the next step is outside the
grant (deleting data, touching production, changing things outside the repo,
closing a PR, force-pushing another branch); the goal is ambiguous in a way
that changes the result; or another PR makes this one obsolete. Decide
everything else yourself and list those decisions in the report.

If no question tool is available, or it returns no answer, take the safe path:
leave the PR open and unmerged, and start your final message with the
question.
