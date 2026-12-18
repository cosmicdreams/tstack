---
name: catch-up
description: Trigger this if the user says 'catch up' about this thread's own work (its branch, PR, or task). Not for a "catch me up" summary of Jira, Slack, or out-of-office activity (twg-context-discovery).
---

# Catch Up

Get the user back into flow on an old thread, or settle it if the work is no
longer needed. Judge the real state of the work from every branch that touches
it, whoever moved it. Authorship is a label on what you find, never a reason
for the decision.

Read [project context](../full-send/references/project-context.md) first.

A "catch up" request authorizes reading everything below, cleaning up
resources this task started, and settling this thread. Closing PRs or issues,
posting comments, and pushing need the user's yes first (step 6). Never merge,
and never close someone else's PR.

## 1. Pin down this thread's work

From the thread, record its goal, ticket key (Jira or Beads), worktree,
branch, head SHA, and PR. Fetch `origin` (and `upstream` when it exists) so
remote branches are current.

## 2. Find all related work

Search everywhere the same work could live, not only this branch:

- **Branches and worktrees:** `git worktree list` and local and remote branch
  names that contain the ticket key or topic.
- **Same change:** `git cherry` and patch IDs to find this thread's commits on
  other branches; `git log --all -S<symbol>` or `-G<pattern>` for the same fix
  written differently.
- **PRs:** open, merged, and closed PRs that name the ticket or touch the same
  files.
- **Threads:** in T3 Code, `t3_thread_search` for the ticket key, branch, and
  topic. Read each match to see how far it got. The search covers active
  threads only and is not exhaustive; say so when it finds nothing.
- **Tickets:** the Jira or Beads status of the ticket, where configured.

## 3. Assess the real state

For each related item, record one state: merged, complete but unmerged,
partial, abandoned, or superseded. Check whether the problem still exists on
the freshly fetched branch this work targets (the PR's base, or the release
branch the ticket names), not only the default branch. The furthest-along item is the real state of
the work, wherever it lives.

## 4. Attribute each advance

Label who moved each item, from evidence only:

- **Agent for you:** the user's identity plus positive evidence of an agent:
  a `Co-Authored-By` agent trailer, a "Created with <model> in <harness>"
  line, or a T3 or other agent thread that made the branch or its commits.
- **You:** the user's identity plus positive evidence the user wrote it, such
  as the user saying so. A missing agent trailer is not that evidence: agent
  attribution is often off.
- **You or an agent for you:** the user's identity and nothing more.
- **Someone else:** another author or login. Split it the same way into the
  person or an agent working for them.
- **Unknown:** no clear signal. Never guess.

## 5. Decide

- **DROP** only on objective evidence: the change is merged on the target
  branch, the problem no longer exists there, or another branch that is merged
  or still active covers this thread's whole goal on the same target branch
  (a fix on the default branch does not cover a release branch that still
  needs it). An abandoned branch never
  replaces live work. If this thread holds commits the replacement lacks,
  name them and ask instead of dropping. Whether the work still matters enough is a
  question for the user, not a drop reason.
- **CONTINUE** when this thread holds the furthest-along work, or the evidence
  for dropping is borderline.
- **CHOOSE** when two or more branches are partial and none covers the other.
  Ask the user which to keep, recommendation first, and name anything worth
  carrying over.

## 6A. DROP: clean up and settle

1. **Clean up** what this task started, strictly by recorded handle (task ID,
   PID after checking its command line, database or branch name), never by
   port, process name, or pattern: dev servers, watchers, tunnels, preview
   processes. Stop the task's DDEV project with `ddev stop`; never
   `ddev delete`. Leave shared data, worktrees, branches, and uncommitted user
   files in place, and list them. In T3 Code, call `unwatch_pull_request` if
   this thread watches a PR.
2. **Ask before outward actions.** If any of this thread's PRs or issues are
   still open, ask once with the question tool: the evidence, and the exact
   closes and comments you propose, recommendation first. Each comment
   (a close reason, or a note on another person's PR that ours was closed in
   favor of theirs) goes through `leaving-pr-comments` and its worth-it gate.
   When closing in favor of someone else's open PR, leave the shared issue
   open for their PR to close. With nothing open, there is nothing to ask.
3. **Settle.** If you asked in step 2, wait for the user's answer; an
   unanswered question is not approval, so leave the thread unsettled. With
   nothing to ask, or once the user answered and every approved action
   succeeded, call
   `t3_thread_organize` with `settle` as your last tool call in T3 Code, then
   post a brief receipt naming the work that replaces this thread. If an
   action failed, report the blocker and leave the thread unsettled. If the
   user rejects the drop, continue with 6B.

## 6B. CONTINUE: modernize and summarize

1. **Modernize** with the `modernize` skill's checks, with one override:
   catch-up does not inherit modernize's push grant. Check base-branch changes
   since divergence for conceptual conflicts, not only textual ones. Rebase in
   a sibling worktree, never in the main reference checkout or one with the
   user's uncommitted edits, then verify with `git range-diff` and focused
   checks. If the implementation no longer fits, stop before rebasing and give
   the smallest credible rewrite. With a PR, ask before pushing the rebased
   branch. With no PR, rebase a clean local branch onto its target, leave
   uncommitted edits untouched, and do not touch the remote.
2. **Summarize** so the user can read it in 15 seconds. Leave the thread
   unsettled. No commit logs or diff retelling:
   - **What this is:** one sentence on the problem and whether it still
     matters.
   - **Real state:** the furthest-along branch or PR, its state, and who moved
     it, for example "fixed on `AHRIPS-723-alt`, unmerged, by an agent for you
     (thread link), 3 days ago".
   - **Other related work:** one line each, with its state and author label.
   - **What's left:** one to three bullets of real blockers or work.
   - **Next step:** one action or decision, recommendation first.
