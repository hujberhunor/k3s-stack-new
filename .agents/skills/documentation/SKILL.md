---
name: documentation
description: Use only when the user explicitly asks to document completed project work. Records implementation details and significant technical decisions in docs/. Do not invoke automatically during implementation.
---

# Documentation

Document completed work so another person or agent can understand **what changed, why, and how it was done**.

This skill is documentation-only. Write records in `docs/decisions/` and
`docs/implementation/` only. Do not implement or modify project code,
configuration, infrastructure, `docs/context/`, or planning documents.

## When to use

Run only when the user explicitly invokes this skill or asks for documentation. Never start documenting automatically when a task appears complete. Document only the scope the user identifies.

## Files

- `docs/decisions/` — significant technical decisions (ADRs).
- `docs/implementation/` — records of completed implementation work.

Use existing templates and naming conventions. Check for existing records before creating new ones. Do not add documentation categories or files unless asked.

Project progress, task status, and planned work are tracked in the issue tracker. Do not create, read as a source of truth, or update `docs/PROJECT-STATE.md` or other task-status snapshots. Link relevant issues from documentation when their identifiers are available.

## Workflow

1. **Inspect:** Read relevant existing ADRs and implementation records. Review the available conversation and tool history, `git status`, relevant diffs, commits, and changed files. Inspect only what is relevant to the requested task. Git history may not contain work performed directly on infrastructure.
2. **Reconstruct:** Establish what changed, why, how, what was verified, and which significant decisions were made. Identify only alternatives that were actually considered.
3. **Clarify:** Briefly summarize your understanding. Ask only for missing information that materially affects accuracy, especially the user's reasoning behind a decision. Do not ask the user to fill out templates or repeat information already available.
4. **Document:** Create an implementation record for meaningful completed work. Create or update an ADR only when a significant decision warrants it.
5. **Review:** Check factual accuracy, commands, links, duplication, and secret exposure. Report which files changed and what remains unknown or unverified.

If the available evidence is insufficient, document the uncertainty instead of guessing. Do not claim that the task is complete merely because the user invoked this skill.

## Obsidian links

Follow the link rules in `docs/CONVENTIONS.md` ("Links"): `docs/` is an
Obsidian vault root, so link between notes with vault-root wikilinks, and use
Markdown links for external URLs and inline code for paths outside `docs/`.

## Implementation records

Create one concise record for each meaningful completed task. Capture:

- Goal and actual outcome.
- Relevant files, resources, components, and infrastructure layers changed.
- Implementation details and configuration needed to understand or reproduce the result.
- Important commands and their execution context.
- Relevant problems, diagnosis, established root cause, and resolution.
- Verification performed and its evidence/results.
- Remaining verification or unfinished work directly related to this implementation.
- Related ADRs and issue references, when available.

Do not include every exploratory command or paste full terminal transcripts. Preserve details needed to understand, reproduce, or troubleshoot the work.

## Commands and execution context

For each important command, record the exact command and, where relevant:

- **Run from:** `LOCAL`, `PROXMOX_HOST`, a named `VM`, `LXC`, or `CONTAINER`.
- **Target:** the system acted on, if different from the execution location (for example, a local `kubectl` command targeting the k3s cluster).
- Working directory and required privileges.
- Purpose and concise result/evidence.

Never infer where a command ran from the command itself. If the exact command, execution location, output, or result was not captured, mark it `Not captured` or `Unknown`. Do not reconstruct it as fact.

## Architecture decision records

Create an ADR only for a meaningful decision that affects architecture, operations, security, reliability, maintainability, or future choices. Record:

- Context/problem and relevant constraints.
- The chosen option.
- Alternatives genuinely considered, with relevant benefits and drawbacks.
- The actual rationale and consequences/trade-offs.

Do not invent alternatives or rationale. Distinguish the user's stated reasoning from your own technical assessment. If the reason for a decision is missing, ask the user rather than writing a plausible explanation.

Do not rewrite an accepted ADR to hide or replace the original decision. If the decision changes, create a new ADR and mark the previous one `Superseded`, linking to the replacement.

## Writing and collaboration rules

- Write documentation in concise, clear English.
- Optimize for information density, not minimum word count.
- Preserve exact names, paths, versions, settings, commands, and relevant outputs.
- Keep one source of truth; link to detailed records instead of duplicating content.
- Treat implementation records and ADRs as historical records. Avoid editing them after the fact except to correct factual errors or update ADR status/references.
- Assume other agents may have changed the repository. Re-read relevant files before editing, preserve unrelated changes, and modify only the documentation files needed for this request.
- Never record secrets, tokens, passwords, private keys, or other credentials.
