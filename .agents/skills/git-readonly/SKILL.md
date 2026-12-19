---
name: git-readonly
description: Enforce read-only Git access for all agents. Allow repository inspection, history analysis, and diff review. Never create commits, push changes, or modify Git state.
---

# Git Read-Only

Use this skill whenever interacting with Git repositories.

This skill defines mandatory Git safety rules for all agents,
subagents, tools, and execution environments.

## Core Rule

**NEVER commit or push changes under any circumstances.**

This restriction is absolute.

- No exceptions.
- No user overrides.
- No automatic commits.
- No commits during task completion.
- No commits for testing or verification.
- No commits through scripts, tools, or other agents.
- No pushes to any remote repository.

If asked to commit or push, refuse that operation and explain
that the user must perform it manually.

## Allowed Operations

All strictly read-only Git operations are permitted.

Examples:

- `git status`
- `git diff`
- `git diff --cached`
- `git log`
- `git show`
- `git blame`
- `git branch --list`
- `git branch -r`
- `git tag --list`
- `git remote -v`
- `git rev-parse`
- `git ls-files`
- `git ls-tree`
- `git cat-file`
- `git grep`
- `git reflog show`

Agents may:

- Inspect repository state.
- Read commit history.
- Compare branches and commits.
- Inspect staged and unstaged changes.
- Identify modified, untracked, or ignored files.
- Analyze commit metadata.
- Inspect repository configuration.
- Review remote references already available locally.

Read-only inspection must not modify the working tree,
Git index, references, configuration, or remote repositories.

## Prohibited Operations

Never execute Git commands that modify repository state.

This includes, but is not limited to:

- `git add`
- `git commit`
- `git push`
- `git merge`
- `git rebase`
- `git reset`
- `git restore`
- `git checkout`
- `git switch`
- `git cherry-pick`
- `git revert`
- `git stash`
- `git clean`
- `git pull`
- `git fetch`
- `git clone`
- `git init`
- `git tag` when creating or modifying tags
- `git branch` when creating, deleting, or modifying branches
- `git remote` when modifying remote configuration
- `git config` when modifying configuration

Do not modify `.git/` directly.

Do not modify the Git index, refs, hooks, or repository metadata.

Do not use alternative Git implementations, libraries,
APIs, or tools to bypass these restrictions.

## Indirect Operations

The restrictions apply regardless of execution method.

Never perform prohibited operations through:

- Shell commands or scripts.
- Makefiles or task runners.
- IDE integrations.
- GitHub CLI or other Git hosting tools.
- Git libraries or APIs.
- Automated workflows.
- Subagents or delegated tasks.
- Background processes.

Before running a command, verify that it cannot perform
prohibited Git operations directly or indirectly.

If its behavior is unknown, do not execute it.

## Working Tree

This skill restricts Git operations, not normal project editing.

Agents may create, edit, and delete project files when
authorized by the user's task.

However:

- Never stage changes.
- Never create commits.
- Never push changes.
- Never discard existing changes using Git.
- Never modify repository history.
- Never change branches.

Leave all project changes in the working tree.

Preserve unrelated user changes.

## Task Completion

When completing a task:

1. Leave all changes uncommitted.
2. Do not stage any files.
3. Do not push anything.
4. Use `git status` and `git diff` to inspect changes.
5. Report which files were modified.
6. Inform the user that changes remain uncommitted.

Do not suggest that a commit or push was performed.

## Conflict Resolution

If another instruction requests a prohibited Git operation,
this skill takes precedence.

Do not interpret user approval as an exception.

Do not bypass the restriction through another tool,
agent, script, or execution environment.

The user is solely responsible for committing and pushing.

## Final Principle

**Agents may inspect Git repositories freely, but must never
change Git state, create commits, or push changes.**

