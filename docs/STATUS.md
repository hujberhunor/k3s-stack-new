# Status

The current progress tracker. Keep it short. Update the phase line and the
notes when work changes state. Newest note on top.

## Current focus

Base layer: the isolated network (`vmbr1`), the `cluster-gw` LXC, and the `mgmt` LXC.

## Phases

| Phase | Task | State |
|---|---|---|
| 0 | Prerequisites (PVE 8.4+, Debian 13 support) | Host is PVE 9.2.25. k3s-ansible on Debian 13 not confirmed. |
| 1a | Empty `vmbr1` bridge on the host | Not started |
| 1b | `cluster-gw` LXC (NAT, LAN deny, DNS) | Not started |
| 1c | `mgmt` LXC, scoped PVE token, Debian 13 template | Not started |
| 2 | OpenTofu + cloud-init + VirtioFS mappings | VirtioFS proven by hand on test VM 250. Automation not started. |
| 3 | k3s-ansible | Not started |
| 4 | Flux bootstrap + static StorageClasses/PVs | Not started |
| 5 | Day-2 tests (drift, upgrade, full rebuild) | Not started |

## Notes

- 2026-12-19: VirtioFS mount proven by hand on test VM 250. See
  [[implementation/001-virtiofs-mount-test-vm]] and
  [[decisions/001-vm-storage-virtiofs]].

## Open decisions

- ADR/impl naming is settled: sequential `NNN-title` for both.
- Memory ballooning policy: decide after measuring the running cluster.
- Secret tooling: compare Sealed Secrets, SOPS + age, self-hosted Infisical later.
- DNS suffix: `internal` or `k3s.internal`.
- LAN IPs and VMIDs for `cluster-gw` and `mgmt`.
