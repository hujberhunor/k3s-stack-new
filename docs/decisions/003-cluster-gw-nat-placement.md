# 003: NAT and DNS in a dedicated unprivileged cluster-gw LXC

- **Date:** 2026-12-28
- **Status:** Accepted
- **Related:** [[implementation/002-cluster-gw-build]], [[plans/base-layer]]

## Context

The K3s cluster runs on an isolated bridge (`vmbr1`, subnet `10.10.10.0/24`)
with no host IP. The zone needs outbound internet access (image pulls, GitHub
for Flux, apt) but must not reach the homelab LAN, the router, or the Proxmox
host. It also needs a DNS resolver. Something must route, NAT, filter, and
resolve for the zone.

Constraints from [[plans/base-layer]]:

- The Proxmox host stays untouched: no IP on `vmbr1`, no `ip_forward`, no new
  iptables rules, and the PVE firewall and `vmbr0` unchanged (Decision 1).
- The zone should be detachable as a whole, with the host and LAN unaffected.
- Firewall rules should live in Git (GitOps-compatible).

A standing risk was recorded in `docs/context/k3s-cluster.md`: IP forwarding,
nftables masquerade, and the shared host kernel modules were unproven inside an
**unprivileged** LXC on this host.

## Decision

Place routing, NAT, LAN deny, and DNS in a dedicated **unprivileged** LXC named
`cluster-gw` (VMID 601), separate from the `mgmt` control LXC. The host gets only
an empty `vmbr1` bridge.

`cluster-gw` is dual-homed: `eth0` on `vmbr0` (LAN, `192.168.1.253/24`) and
`eth1` on `vmbr1` (zone, `10.10.10.1/24`). Inside it: `net.ipv4.ip_forward=1`,
an nftables ruleset (masquerade plus a forward chain that drops traffic to
private ranges), and dnsmasq bound to the zone leg only.

The unprivileged container does not use the `nesting` feature. Forwarding and
masquerade were proven to work without it.

## Alternatives considered

| Option | Benefits | Drawbacks | Why not chosen |
|---|---|---|---|
| NAT on the PVE host (iptables in `interfaces.d`) | No extra guest | Changes the host; breaks the "host untouched" and detachable-zone goals; rules not in Git with the cluster | Conflicts with Decision 1 |
| NAT in the `mgmt` LXC | One fewer guest | Mixes the traffic path and the control path; `mgmt` holds the zone keys and should not also forward packets | Separation of concerns |
| `cluster-gw` as a small VM | Fewer kernel-sharing unknowns than an unprivileged LXC | More RAM and boot overhead on a 16 GiB host | Unprivileged LXC was proven to work, so the heavier option was not needed |
| Privileged LXC | Fewer capability limits | Weaker isolation for the box that is the security boundary | Not needed; unprivileged worked |

## Rationale

- **Author's stated reasoning** (base-layer plan, section 12): the cluster
  becomes a fully detachable section; the PVE host is not changed; the rules
  live in Git (GitOps-compatible); each LXC has a single task; the architecture
  becomes portable and could run `cluster-gw` and `mgmt` redundantly in
  production.
- **Agent assessment:** keeping the unprivileged container without `nesting` is
  least privilege for a box whose whole job is to be the security boundary
  between the zone and the LAN. The fallback to a VM (base-layer Decision 3) was
  not triggered because the forwarding and masquerade tests passed.

## Consequences

- Benefits:
  - The host matches its untouched baseline; the zone can be removed by deleting
    `cluster-gw` and `vmbr1`.
  - The ruleset and resolver config are plain files, suitable for Git and
    Ansible.
  - The unprivileged-LXC risk recorded in the cluster context is retired: both
    `ip_forward` and nftables masquerade work without `nesting`.
- Trade-offs / limitations:
  - `cluster-gw` is a single point of failure for zone egress and DNS. A VRRP
    pair is reserved (`10.10.10.2-.3`) but not implemented on the single host.
  - Egress is unfiltered for now (allow-list is a later item).
  - IPv6 is disabled inside the container; upstream AAAA records still return,
    and a node that tries IPv6 fails over to IPv4.
- Follow-up work:
  - Verify start after a planned host reboot (not only a container restart).
  - `mgmt` LXC (602), the control path, is a separate build.
