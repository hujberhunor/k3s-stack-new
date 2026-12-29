---
description: Spin up a fresh session to build what this chat decided
---

The user wants a new session to carry out a task this chat has defined, without
the full history of this conversation. Focus: $ARGUMENTS

Write a self-contained briefing, then start a new session seeded with it.

The briefing must let a fresh agent build the thing with no access to this chat.
Include, in this order:

1. **Goal** — one or two sentences: what to build and why.
2. **Source of truth** — the ADRs, plans, and context files to read, as
   repository paths or `[[wikilinks]]`. Do not restate their content; point to it.
3. **Scope** — the files and systems the work must touch.
4. **Out of scope** — what not to do.
5. **Acceptance** — how the agent knows it is done (tests, checks, or the
   phase's "Done when" criteria).
6. **Open questions** — anything the agent must confirm with the user first.

Keep it short. Link to the docs instead of copying them. Do not invent facts,
commands, or decisions that this chat did not establish; mark gaps
`Open question`.

Show the briefing to the user and let them edit it before continuing.

Then create the new session with that briefing as its prompt:
run `tools.opencode.session.create` via the `execute` tool, passing a short
`title` and the briefing as `prompt`. Leave `directory` unset so it opens in
this project. Report the new session's ID and stop.
