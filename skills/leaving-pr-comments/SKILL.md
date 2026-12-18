---
name: leaving-pr-comments
description: Use whenever leaving comments on GitHub.
---

# Leaving PR Comments

Read [project context](../full-send/references/project-context.md) before
acting. Follow the project's checks, review policy, and communication rules.

Use the project's voice and bot reply syntax. Agent attribution is off
(Chris, 2026-10-27): do not add a model callout, robot emoji, signature
footer, or any other agent attribution to comments, replies, PR
descriptions, or commit messages, even where the project has no rule.

Before writing, run the gate in
[worth-it.md](../full-send/references/worth-it.md): one problem, proven,
smallest, asked for, worth the reviewer's time. If the comment fails it, do
not post; give the point to the user as a follow-up. Write the body to a file
and record the answers in `<body>.gate.json` beside it. If the project is in
worth-it.md's maintainer table, show the user the exact text and post only
after they approve it.

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Write the comment itself in a direct style:

- Lead with the conclusion. Five sentences or 150 words at most.
- Cite the relevant code, behavior, check, or reproduction, with its literal
  result. Say what you could not check.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.
- Leave out process narration, a retelling of the diff, design essays, side
  findings, headings, and requests to change other people's titles or code.

Preview the final Markdown before posting so quoting and blank lines render as
shown. After posting, verify that GitHub returned the comment or review URL.
Resolve a review thread only after its response was posted successfully.
