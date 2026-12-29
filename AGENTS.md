# Project instructions

This is a K3s GitOps thesis project. The repository holds the documentation
(plans, decisions, implementation records, and context) and the infrastructure
code (`infrastructure/`) that builds the cluster. The thesis goal is a cluster
that one command rebuilds from clean VMs, with data back on the same disks and
no other manual steps.

The documentation flow is the thesis deliverable. Good records come first.

## Where things are

- `docs/plans/cluster.md` — the cluster plan.
- `docs/plans/base-layer.md` — the base-layer plan (`vmbr1`, `cluster-gw`, `mgmt`).
- `docs/decisions/` — ADRs. Each one records why a decision was made.
- `docs/implementation/` — implementation records. Each one records what was done and verified.
- `docs/context/globalstarving-homelab.md` — the Proxmox host environment.
  Read it before any work on the host, its network, or guest creation.
- `docs/context/k3s-cluster.md` — standing facts about the cluster.
  Read it before any work on the nodes, K3s, or the cluster network.
- `docs/STATUS.md` — the progress tracker.
- `docs/CONVENTIONS.md` — documentation standards. Read it before you write docs.
- `infrastructure/ansible/` — stage-1 Ansible (base-layer LXCs). One playbook
  per guest, plus `site.yml` to run them in order.

Precedence: where `base-layer.md` and `cluster.md` disagree on the network,
`base-layer.md` is the newer decision.

## Hard rules

- Never commit or push. The user does that. See the `git-readonly` skill.
- Documentation standards (secrets, honesty, naming, style) are in
  `docs/CONVENTIONS.md`.

## Capturing work

Switch to the `docs` agent to record work. It writes only inside `docs/`.
Run `/document` to write the record and update `docs/STATUS.md` in one step.
The `documentation` skill creates ADRs and implementation records. Use
`/doc-review` to check a record before you finish. See the task lifecycle below.

## The task lifecycle

A task is one PR's worth of work (for example: the `cluster-gw` manual test,
its Ansible playbook, and its docs). Every task follows the same steps in order:

1. **Plan** — agree what the task is and its "Done when" criteria before any
   change. The `plan` agent is the default for this. The criteria come from the
   phase's "Done when" line in `docs/plans/base-layer.md` or
   `docs/plans/cluster.md`.
2. **Execute** — switch to the `build` agent and do the work.
3. **Test (the gate)** — run the "Done when" checks. The task is not finished
   until they pass. If they fail, go back to Execute. Do not document unverified
   work.
4. **Document** — only after the gate passes. Run `/document` (the `docs` agent)
   to write the ADR or implementation record and update `docs/STATUS.md` in the
   same step.
5. **Done** — the task ends. Move to the next task.

`docs/STATUS.md` must reflect reality at the end of every task. A stale STATUS
misleads every later session, because it loads into every chat.
