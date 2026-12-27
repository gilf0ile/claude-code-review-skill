---
name: code-review
description: Review a diff, branch or PR like a senior engineer. Finds correctness bugs first, then security and maintainability issues, and skips style nits. Use when the user asks to review code, a PR, a branch, staged changes, or "my changes".
---

# Code Review

## 1. Get the change
- No target given: review `git diff` plus `git diff --staged`. If both are empty, review the current branch against the default branch (`git diff origin/HEAD...HEAD`). If `origin/HEAD` isn't set (`git rev-parse origin/HEAD` fails), run `git remote set-head origin --auto` once, or use `origin/main` (or `origin/master`) instead.
- PR number given: `gh pr diff <n>` and `gh pr view <n>` for the stated intent.
- Read the **full files** around each hunk, not just the diff. Most bugs live in the context.

## 2. Understand the intent
State in one sentence what the change is trying to do. If you can't tell, say so. That's a finding in itself.

## 3. Hunt, in this order
1. **Correctness:** wrong logic, off-by-one, null/undefined paths, wrong conditions, unhandled errors, race conditions, broken invariants, behavior changes that callers don't expect. For each changed function, check who calls it (`grep`) and whether they still work.
2. **Security:** injection (SQL, shell, HTML), missing auth/authorization on new endpoints, secrets in code, unsafe deserialization, SSRF, path traversal.
3. **Data:** migrations that lock large tables or can't be reversed, lost writes, missing transactions.
4. **Tests:** do the new tests fail without the change? Do they assert behavior, or only that a mock was called?
5. **Maintainability** (only if significant): duplicated logic that already exists elsewhere, misleading names, dead code.

## 4. Verify before reporting
For each candidate finding, try to prove it: trace the code path, run the test, or write a tiny repro. Drop anything you can't support. **False positives cost more than missed nits.**

## 5. Report
Most severe first. For each finding:
- `path/to/file.ext:line` **Title**
- What goes wrong, with a concrete input or scenario
- Suggested fix (a short code snippet if it helps)

End with a one-line verdict: **ship**, **ship after fixes**, or **needs rework**. If you found nothing, say so plainly. Don't invent issues to look thorough.
