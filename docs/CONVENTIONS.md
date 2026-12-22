# Documentation conventions

Read this before you write or edit docs. These rules apply to every agent.

## Write in ASD-STE100

Write clear, human-readable English. Use the `asd-ste100` skill.

1. Use simple, common words. One meaning per word.
2. Use active voice and simple tenses.
3. Keep sentences short. One idea per sentence.
4. Lead with the action or the key fact.
5. Include only the necessary information.

## Three document types

- **ADR** (`docs/decisions/`) — a significant decision and why it was made.
- **Implementation record** (`docs/implementation/`) — what was done, how, and
  the verification evidence.
- **Status** (`docs/STATUS.md`) — the current progress tracker. Keep it short.

Plans (`docs/PLAN.md`, `docs/infra-base-PLAN.md`) are forward-looking design.
Context (`docs/context/`) holds standing facts about the environment.

## Naming

Use a sequential number and a short kebab-case title for both ADRs and
implementation records:

- `docs/decisions/NNN-short-title.md`
- `docs/implementation/NNN-short-title.md`

Use the next free number. Pad to three digits (`001`, `002`). Keep existing
filenames. Do not renumber old records.

## Status, not an issue tracker

Track progress in `docs/STATUS.md` for now. There is no issue tracker in this
repository yet. Do not assume a `PROJECT-STATE.md` file or an external tracker.
When a GitHub issue or thesis repository exists, link it from the record.

## Honesty

- Do not invent facts, commands, outputs, versions, or reasons.
- Mark missing details `Not captured` or `Unknown`.
- Keep the author's stated reasoning separate from an agent's assessment.
- Never record secrets, tokens, keys, or passwords.

## Commands in records

For each important command, record:

- **Run from:** `LOCAL`, `PROXMOX_HOST`, or a named VM, LXC, or container.
- **Target:** the system acted on, if different from the run location.
- **Access:** `RO` (read-only) or `Write`.
- **Scope:** `local` or `cluster`.
- Working directory and privileges when they matter.
- Purpose and result.

Never infer where a command ran from the command text. Mark it `Not captured`
if you do not know.

## Links

Treat `docs/` as an Obsidian vault root. Link between notes with wikilinks from
the vault root, without the `docs/` prefix or `.md` extension. Example:
`[[decisions/001-vm-storage-virtiofs]]`. Use Markdown links for external URLs.
Use inline code for repository paths and commands outside `docs/`.
