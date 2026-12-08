# Prompt Builder instructions for Claude Code

## Start here

- Read [PROJECT_CONTROL.md](PROJECT_CONTROL.md) for roles and approval rules, [AI_WORK_RULES.md](docs/AI_WORK_RULES.md) for procedures, and the [roadmap](ROADMAP.md) for work in scope.
- Verify the default branch and relevant pull request heads before acting. Check current portfolio status through the owner-approved workspace when available. Report any conflict with a dated public checkpoint.

## Product constraints

- Keep Prompt Builder free-first, chatbot-independent, and usable offline as one standalone HTML file. A free chatbot tier is the baseline.
- Preserve compatibility for storage keys, presets, feature names, and saved data. Get owner approval for changes that need migration or new dependencies.
- Run the relevant browser tests in `tests/` and the [regression checklist](docs/REGRESSION_CHECKLIST.md). Report the exact commit, who verified each result, and any gaps.

## Approval and visibility

- The owner approves scope, pull request creation, merges, releases, publication, and settings changes. Merging to `main` publishes the live GitHub Pages site.
- Every branch and pull request in this repository is public. Use the approved private workspace for drafts, private evidence, and personal information.
- The PM prepares work and reviews evidence. Coding agents implement owner-authorized work and report results. Independent review requires a reviewer with no material involvement in the work being reviewed.
- Keep one primary implementation task active. At a checkpoint, record the head, evidence, blocker, and one next action.
