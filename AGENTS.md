# Project instructions

This is a K3s GitOps thesis project. The repository holds documentation only for
now: plans, decisions, implementation records, and context. The thesis goal is a
cluster that one command rebuilds from clean VMs, with data back on the same
disks and no other manual steps.

The documentation flow is the thesis deliverable. Good records come first.

## Where things are

- `docs/PLAN.md` — the main plan.
- `docs/infra-base-PLAN.md` — the base-layer plan (`vmbr1`, `gw`, `mgmt`).
- `docs/decisions/` — ADRs (why a decision was made).
- `docs/implementation/` — implementation records (what was done and verified).
- `docs/context/` — standing facts about the environment.
- `docs/STATUS.md` — the simple progress tracker.
- `docs/CONVENTIONS.md` — documentation standards. Read it before you write docs.

Precedence: where `infra-base-PLAN.md` and `PLAN.md` disagree on network or
secrets, `infra-base-PLAN.md` is the newer decision.

## Hard rules

- Never commit or push. The user does that. See the `git-readonly` skill.
- Never record secrets, tokens, keys, or passwords.
- Do not invent facts. Mark unknowns `Not captured` or `Unknown`.
- Keep the user's stated reasoning separate from your own technical assessment.
- Write docs in ASD-STE100 style (see the `asd-ste100` skill and `docs/CONVENTIONS.md`).

## Capturing work

Switch to the `docs` agent to record work. It writes only inside `docs/`.
Use `/adr` for a decision, `/implog` for completed work, and `/doc-review` to
check a record before you finish.
