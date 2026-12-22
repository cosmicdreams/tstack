# Local workflow validation

Source baseline: upstream/fork commit 7de017b3fc9d50c03cf3ecb98fb71e0ca65a78bd,
plus upstream fixes through 1085050f3baed1ac724caa4a8166145fb2ac88af.
All development is on feature/local-workflows in a dedicated sibling worktree.
No publication or source commit is required for this local installation.

The full-stop skill is byte-identical to upstream. Its inherited dependencies
now resolve the intended base, require final-diff review, and obey project
checks, communication conventions, golden-rule worktrees, and global routing.

Validation performed:

- Frontmatter validation for all nine skills; every relative Markdown link
  resolves. The bundled pr-wait helper starts and displays its CLI help.
- Seven installation tests cover complete dependency copies, backups, retained
  utilities, configuration preservation, repeat runs, trailing TOML comments,
  Jev opt-out, safe symlinks, repository-target refusal, and structural/config
  preflight failures. git diff --check passes.
- Independent read-only review found wrong-base and final-diff review gaps;
  both were corrected. An older unresolved finding now survives a new push.
- A second independent review reproduced installer edge cases in temporary
  fixtures. Symlink guarding, commented TOML, and preflight ordering were fixed
  and regression-tested. Local review now uses the intended target too.

Independent instruction-level dry-run:

| Case | Outcome |
| --- | --- |
| release/2.x, green checks, auto-merge/queue active, required human missing | Prevent automatic merging first; verify all other gates, then report waiting for required approval. Leave open and unmerged. |
| develop, required Arnica, older unresolved finding, meaningful conflict fix | Carry forward the finding, use the project's bot rules, renew proof/review on the final diff, and wait for Arnica. Do not wait for unrelated bots. |
| Claude-only company project, unavailable GPT preference, unnamed council | Filter by project permission first. Use eligible independent Claude perspectives if available; otherwise report unavailable review capability. |

This is a local fixture and decision dry-run, not an end-to-end GitHub pilot.
No live PR was opened, pushed, watched, queued, merged, or otherwise modified.
Laptop sleep recovery and real provider/watcher operation remain to be observed
on the first authorized live task. Installation tests do not prove those host
behaviors. The current conversation's loaded skill list may remain stale until
restart.

Octopus retirement covers the council and delivery uses identified in this
conversation. Its full research, scheduling, factory, and other feature set is
not reimplemented. Existing research-lab, ideate, process-lab, and specialist
plugins remain; Octopus source and data are preserved for rollback.

## Upstream sync to b4260d8 (2026-12-17)

Merged upstream `1085050..b4260d8`. Kept: review-loop in place of sol-loop,
full-stop reading full-send, agent attribution off, the stricter merge gate.
Adopted: full-stop WIP on pushback (a status question is not pushback),
temporary repro tests with a PR Verification section, the PR-growth stop,
council verifying results as they arrive, and test-ask limits for reviewers.
The worth-it gate that was edited only into the installed copies is now in
source (`worth-it.md` plus its five call sites), so reinstalling no longer
drops it. Installed council differs from source by deliberate member choices
and is not changed here. catch-up arrives in upstream form; its local
adaptation is a separate change.

Validation: frontmatter and relative links pass for all ten skills; the seven
installer tests pass (the skill count now comes from source); every
installed-only worth-it line is present in source. No live PR was exercised.

## catch-up local adaptation (2026-12-17)

Fixture: a throwaway repo with this thread's partial SHOP-42 branch (you), a
complete SHOP-42 branch with an agent `Co-Authored-By` trailer, and another
author's SHOP-50 branch on the same file. The skill's discovery commands found
the other SHOP-42 branch by name and by `git log --all -G`, and the trailer
and author fields gave the three labels: you, agent for you, someone else.
T3 thread search, ticket lookup, the question step, and settling were not
exercised live.

## One installed copy, shared by every tool (2026-12-22)

The installer writes skills to `~/.claude/skills` only and links Codex and Antigravity
to it. It leaves an installed `council` alone. The eight installer tests pass, covering
links, backups of replaced copies, repeat runs, absent tools and the personal council.
