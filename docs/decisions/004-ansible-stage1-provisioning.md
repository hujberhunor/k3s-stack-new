# 004: Ansible for stage-1 base-layer provisioning

- **Date:** 2026-12-28
- **Status:** Accepted
- **Related:** [[implementation/002-cluster-gw-build]], [[decisions/003-cluster-gw-nat-placement]], [[plans/base-layer]]

## Context

Stage 1 of the base layer creates and configures the base-layer LXCs
(`cluster-gw`, later `mgmt`) on the Proxmox host. [[plans/base-layer]] Decision 4
fixes the execution model: stage 1 runs from the laptop directly against the PVE
host over SSH. Decision 5 left the stage-1 tool open, with a proposal of "manual
proof first, then Ansible". The manual proof is now done (see
[[implementation/002-cluster-gw-build]]), so the tool must be chosen and the
build codified.

Two properties shape the choice:

- The work has two halves: provision the LXC, then configure its insides
  (sysctl, nftables, dnsmasq).
- `cluster-gw` has no sshd (base-layer section 7); it is managed from the host
  with `pct exec`.
- The scoped PVE API token does not exist yet; it is a stage-2 concern.

OpenTofu with the `bpg/proxmox` provider is already the planned stage-2 tool for
the node VMs.

## Decision

Use **Ansible** for stage 1. The playbooks run against the PVE host as `root`
over SSH and use `pct create`, `pct push`, and `pct exec` on the host to both
create the container and configure its insides. OpenTofu stays the stage-2 tool
for the node VMs.

Layout: one playbook per guest (`cluster-gw.yml`, `mgmt.yml`), a `site.yml` that
imports them in build order, shared values in `group_vars/all.yml`, and a role
per guest under `infrastructure/ansible/`.

## Alternatives considered

| Option | Benefits | Drawbacks | Why not chosen |
|---|---|---|---|
| Ansible | One tool does both halves; reaches inside the no-sshd container via `pct exec` on the host; needs no API token; matches the base-layer stage-1 model | Procedural, no state file; teardown is a separate step | Chosen |
| OpenTofu (`bpg/proxmox`) | Declarative with state; `destroy` graph; same tool as stage 2 | Weak at in-container config; `remote-exec` needs sshd, which `cluster-gw` lacks; needs the scoped token, which does not exist yet | Poor fit for in-container config and the no-sshd box |
| Shell script | No dependency | No idempotence or inventory; hand-rolled | Ansible gives idempotence and structure for little cost |

## Rationale

- **Author's decision:** "Ansible for now." The base-layer plan already proposed
  Ansible for stage 1 (Decision 5).
- **Agent assessment:** Ansible does both the provision and the in-container
  config in one idempotent playbook, which OpenTofu cannot do cleanly for a
  container with no sshd. The `proxmox_pct_remote` connection plugin (base-layer
  section 7, marked verify) is sidestepped by having Ansible SSH to the host and
  run `pct exec`, the same mechanism used in the manual build. Splitting tools by
  what each is good at (Ansible for the LXCs, OpenTofu for the VMs) matches how
  the base-layer plan already divides stage 1 and stage 2.

## Consequences

- Benefits:
  - The verified `cluster-gw` build is reproducible from Git.
  - No API token or in-container sshd needed for stage 1.
  - Adding a guest is a new playbook plus a role, imported in `site.yml`.
- Trade-offs / limitations:
  - No state file; reproducibility rests on idempotent tasks and a separate
    teardown step (base-layer section 9 already chose teardown-order over state).
  - Two tools in the stack (Ansible and OpenTofu).
- Follow-up work:
  - Prove the playbook end-to-end from a clean state: destroy LXC 601, run
    `ansible-playbook`, then repeat the Phase 1b acceptance test. Not yet done.
  - Implement the `mgmt` role (currently a placeholder).
