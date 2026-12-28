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
- `docs/context/k3s-cluster.md` — standing facts about the cluster.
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
The `documentation` skill creates ADRs and implementation records. Use
`/doc-review` to check a record before you finish.
