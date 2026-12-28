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

Plans (`docs/plans/cluster.md`, `docs/plans/base-layer.md`) are forward-looking design.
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

Treat `docs/` as an Obsidian vault root. For links between notes inside `docs/`:

- Use Obsidian wikilinks, not relative Markdown links.
- Write the full path from the vault root, without the `docs/` prefix or `.md`
  extension, even when the target is nearby. Example:
  `[[decisions/001-vm-storage-virtiofs]]`.
- Link to a heading when useful: `[[decisions/001-vm-storage-virtiofs#Decision]]`.
- Add an alias only when it improves readability:
  `[[decisions/001-vm-storage-virtiofs|VM storage decision]]`.
- Link only to notes that exist or are created in the same task. Leave no
  broken links. Keep existing filenames; do not rename a note to reword a link.

Use Markdown links for external URLs and issue tracker links. Use inline code
for repository paths, commands, and files outside the `docs/` vault.
