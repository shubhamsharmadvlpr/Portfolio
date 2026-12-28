---
description: Git workflow rule prohibiting direct pushes or merges into main without explicit user approval.
---
# Git Workflow Rules

## Never Merge or Push Directly to `main`

- **Never merge directly into `main` (or `master`) by any means** — including `git push` to `main`, `git merge`, `gh pr merge`, enabling auto-merge, or calling GitHub REST/GraphQL merge or ref-update APIs — **unless the user explicitly asks to merge or explicitly approves merging that specific PR/change.**
- **Default allowed workflow:**
  1. Create a new feature branch off `main`.
  2. Commit and push changes only to that branch.
  3. Open a Pull Request / Merge Request targeting `main` and share the link for the user to review and merge.
- **Do not finalize merges or delete remote branches** without explicit user confirmation.
