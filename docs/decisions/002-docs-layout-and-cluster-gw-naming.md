# 002: Documentation layout, cluster-gw naming, and single-source conventions

- **Date:** 2026-12-28
- **Status:** Accepted
- **Related:** [[decisions/001-vm-storage-virtiofs]]

## Context

The repository had grown two plan files at the `docs/` root (`PLAN.md` and
`infra-base-PLAN.md`) and several agent skills with overlapping text. Three
problems followed:

- The two plans disagreed on who owns the network. The base-layer plan already
  held the newer network and NAT design, but the cluster plan still described
  its own `vmbr1` + NAT, so a reader could not tell which plan was authoritative.
- The gateway LXC was named `gw`, a name general enough to collide with other
  gateways in the homelab and in conversation.
- The read-only Git rule, the documentation scope rule, and the Obsidian link
  rules were each stated in more than one place. The same rule in two files
  drifts apart over time.

Constraints: the documentation flow is the thesis deliverable, so records and
conventions must stay consistent. The `git-readonly` skill forbids the agent
from committing, so every change is left in the working tree for the author.

## Decision

Reorganize documentation and skills around a single source of truth for each
concern:

1. **Plan layout.** Move the plans under `docs/plans/`: `PLAN.md` →
   `docs/plans/cluster.md`, `infra-base-PLAN.md` → `docs/plans/base-layer.md`.
2. **Network ownership.** The base-layer plan owns `vmbr1`, the subnet, NAT, the
   LAN deny, and the `mgmt` bastion. The cluster plan links to it instead of
   restating the network design (defect #8 and the Network section now point at
   [[plans/base-layer]]).
3. **Gateway naming.** Rename the gateway LXC from `gw` to `cluster-gw`
   everywhere (plans, status, context notes, the verify-and-stop skill).
4. **Git read-only skill.** Condense `git-readonly` from four restatements of
   the rule to one positively phrased core rule, and record that a tracked file
   is moved with plain `mv`, not `git mv`, because `git mv` stages the change.
5. **Documentation link rules.** Make `docs/CONVENTIONS.md` ("Links") the single
   source for Obsidian link rules. The `documentation` skill now links to it
   instead of repeating the rules, and its scope limit is stated once.
6. **Config pointers.** Update every reference to the moved or renamed items:
   `AGENTS.md`, `docs/STATUS.md`, `docs/context/` notes, and `opencode.jsonc`
   (`instructions` now lists `docs/plans/cluster.md` and
   `docs/plans/base-layer.md`).

## Alternatives considered

| Option | Benefits | Drawbacks | Why not chosen |
|---|---|---|---|
| Keep plans at the `docs/` root | No file moves | The root stays cluttered; no clear home for future plans | A `plans/` folder scales and reads better |
| Keep the `gw` name | No rename churn | Ambiguous; collides with other gateways | `cluster-gw` is unambiguous for little cost |
| Leave each rule stated in every skill | Each skill reads standalone | The same rule drifts apart across files | One source per rule is easier to keep correct |
| Keep both plans describing the network | Each plan reads standalone | Two conflicting network designs; unclear authority | One owner (base layer) removes the conflict |

## Rationale

- **Leveling / portability** (author's stated reasoning): the base layer should
  be a section that can be detached on its own, with the PVE host left
  untouched and the rules kept in Git (GitOps-compatible). This is consistent
  with the base-layer plan, section 12.
- **Unambiguous naming** (author's stated reasoning): `gw` was too general and
  could be confused with other gateways, so `cluster-gw` names it clearly.
- **Single source of truth** (agent assessment): a rule repeated across files
  drifts; folding each rule to one place keeps the documentation flow, the
  thesis deliverable, internally consistent.

## Consequences

- Benefits:
  - One authoritative plan per layer, with the cluster plan deferring network
    ownership to the base layer.
  - The `cluster-gw` name is unambiguous across plans, status, and context.
  - Each read-only, scope, and link rule lives in one place.
- Trade-offs / limitations:
  - A one-time rename touched many files, so older commits and any external
    notes still use `PLAN.md`, `infra-base-PLAN.md`, and `gw`.
  - The moves were staged as renames in Git. The author commits them; the agent
    does not (see the `git-readonly` skill).
- Follow-up work:
  - Verify no remaining references to the old paths or the `gw` name outside the
    files already updated.
  - This ADR records a documentation and naming decision only; no infrastructure
    changed.
