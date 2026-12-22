---
description: Start an implementation record from the template
agent: docs
---

Record this completed work: $ARGUMENTS

Steps:

1. Read `docs/CONVENTIONS.md` and the `documentation` and `asd-ste100` skills.
2. List `docs/implementation/` and pick the next free number `NNN` (three digits).
3. Copy `docs/implementation/IMPLEMENTATION-TEMPLATE.md` to
   `docs/implementation/NNN-short-title.md` with a short kebab-case title.
4. Reconstruct goal, changes, implementation, and verification from the
   conversation, `git status`, diffs, and changed files.
5. In the command table, record Run from, Target, Access (RO or Write), and
   Scope (local or cluster) for each important command. Never infer where a
   command ran. Mark missing details `Not captured`.
6. Link related ADRs with wikilinks from the vault root. Never record secrets.
7. Write in ASD-STE100 style. Report the file created and what is not yet verified.
