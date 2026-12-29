# Status

The current progress tracker. Keep it short. Update the phase line and the
notes when work changes state. Newest note on top.

## Current focus

Base layer: the isolated network (`vmbr1`), the `cluster-gw` LXC, and the `mgmt` LXC.

## Phases

| Phase | Task | State |
|---|---|---|
| 0 | Prerequisites (PVE 8.4+, Debian 13 support) | Host is PVE 9.2.25. k3s-ansible on Debian 13 not confirmed. |
| 1a | Empty `vmbr1` bridge on the host | Done. Present on the host and used by 601 and 602. Persistence across a host reboot not yet verified. |
| 1b | `cluster-gw` LXC (NAT, LAN deny, DNS) | Done. Built and verified 2026-12-28. Codified in Ansible (not yet run clean). |
| 1c | `mgmt` LXC, scoped PVE token, Debian 13 template | `mgmt` LXC done. Built and verified 2026-12-28. Codified in Ansible (not yet run clean). Scoped PVE token and VM template not started. |
| 2 | OpenTofu + cloud-init + VirtioFS mappings | VirtioFS proven by hand on test VM 250. Automation not started. |
| 3 | k3s-ansible | Not started |
| 4 | Flux bootstrap + static StorageClasses/PVs | Not started |
| 5 | Day-2 tests (drift, upgrade, full rebuild) | Not started |

## Notes

- 2026-12-29: Next work is a rewrite of LXC creation: OpenTofu creates
  `cluster-gw` and `mgmt`, Ansible configures them over SSH. This supersedes
  [[decisions/004-ansible-stage1-provisioning]] once recorded. Plans are not in
  the repo yet. Not started.
- 2026-12-28: mgmt (LXC 602) built and verified. SSH key-only on the LAN leg,
  DNS through cluster-gw, and internet egress all pass. See
  [[implementation/003-mgmt-build]] and [[decisions/005-cluster-access-model]].
  Build codified in `infrastructure/ansible/roles/mgmt/` (not yet run clean).
  Scoped PVE token and Debian 13 VM template (the rest of Phase 1c) not started.
- 2026-12-28: cluster-gw (LXC 601) built and passed all four Phase 1b
  acceptance checks. Unprivileged-LXC forwarding and masquerade proven. See
  [[implementation/002-cluster-gw-build]], [[decisions/003-cluster-gw-nat-placement]],
  and [[decisions/004-ansible-stage1-provisioning]]. Build codified in
  `infrastructure/ansible/` (not yet run clean).
- 2026-12-19: VirtioFS mount proven by hand on test VM 250. See
  [[implementation/001-virtiofs-mount-test-vm]] and
  [[decisions/001-vm-storage-virtiofs]].

## Open decisions

- ADR/impl naming is settled: sequential `NNN-title` for both.
- Memory ballooning policy: decide after measuring the running cluster.
- Secret tooling: compare Sealed Secrets, SOPS + age, self-hosted Infisical later.
- DNS suffix: `internal` or `k3s.internal`.
