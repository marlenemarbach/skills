---
name: meaningful-review
description: Adversarial, read-only code review of changes for correctness, security and maintainability. 
argument-hint: "[PR number | branch | commit range | paths]  (default: uncommitted changes, else branch vs. base)"
disable-model-invocation: true
model: claude-opus-5-5
allowed-tools: Read, Grep, Glob, Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(git status:*), Bash(git merge-base:*), Bash(git rev-parse:*), Bash(git branch:*), Bash(git blame:*), Bash(gh pr view:*), Bash(gh pr diff:*)
---

Perform an adversarial review, looking for the following attributes:

- Consistency.
- Difficult to understand code.
- High cognitive load.
- If you have to read a block of code multiple times, it’s an indicator that the code needs improvement.
- Improvements on naming.
- Code which is prone to bugs (even if it’s not buggy yet).
- Inflexible, rigid, hard to refactor implementations.
- Code which doesn’t scale well.
- Missing tests.
- There’s an easier solution with additional advantages.

If correctness is not clear from the context, ask the user for clarification.

If you need a paragraph-long comment to justify why the workaround is OK, the code is wrong — fix the code.

