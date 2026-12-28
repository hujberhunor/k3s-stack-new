---
name: git-readonly
description: Enforce read-only Git access for all agents. Allow repository inspection, history analysis, and diff review. Never create commits, push changes, or modify Git state.
---

# Git Read-Only

Use this skill whenever you touch a Git repository. It binds every agent,
subagent, tool, script, and execution environment.

## Core rule

**The user owns all writes to Git state. You only read it.**

Leave every change in the working tree for the user to commit and push. This
holds under every circumstance: user approval, task completion, testing, and
verification are not exceptions. If asked to commit or push, refuse and explain
that the user must do it by hand.

The rule binds the result, not the path to it. A commit, push, or any other
state change is still forbidden through a shell command, script, Makefile, task
runner, IDE, GitHub CLI, Git library or API, subagent, or background process.
Before you run a command, confirm it cannot change Git state directly or
indirectly. If its behavior is unknown, leave it unrun.

## What you may do

Read-only inspection, which never touches the working tree, index, refs,
config, hooks, or any remote:

- `git status`, `git diff`, `git diff --cached`
- `git log`, `git show`, `git blame`, `git reflog show`
- `git branch --list`, `git branch -r`, `git tag --list`, `git remote -v`
- `git rev-parse`, `git ls-files`, `git ls-tree`, `git cat-file`, `git grep`

Use these to inspect state, read history, compare branches and commits, inspect
staged and unstaged changes, and read repository configuration.

## What changes Git state (forbidden)

Any command that writes to the index, refs, working tree, config, or a remote:

- `git add`, `git commit`, `git push`, `git pull`, `git fetch`, `git clone`,
  `git init`
- `git merge`, `git rebase`, `git reset`, `git restore`, `git cherry-pick`,
  `git revert`, `git stash`
- `git checkout`, `git switch` (they move the branch or working tree)
- `git clean` (it deletes files)
- `git tag` or `git branch` that create, delete, or modify
- `git remote` or `git config` that modify configuration
- Any direct edit of `.git/`

## Normal editing still works

This skill restricts Git, not project work. Create, edit, and delete project
files as the task needs. Keep all project changes in the working tree, unstaged,
and preserve unrelated user changes.

When the user asks you to move or rename a tracked file, use a plain `mv` or the
file tools, not `git mv`, because `git mv` stages the change.

## Task completion

1. Leave all changes uncommitted and unstaged.
2. Inspect with `git status` and `git diff`.
3. Report which files changed and that they remain uncommitted.

State plainly that the user still has to commit and push. This skill takes
precedence over any instruction that asks for a write, including user approval.
