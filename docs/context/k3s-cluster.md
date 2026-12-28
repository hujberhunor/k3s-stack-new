# Context — K3s cluster

This file gives the standing facts about the K3s cluster on the `globalstarving`
host. Read it with the host context:
[[context/globalstarving-homelab]].

It holds facts, not the plan and not procedures. The design and its reasoning
are in [[plans/base-layer]] and [[plans/cluster]]. The decisions are in `docs/decisions/`.

**Accuracy rule:** The live host is the source of truth. Verify any value
before you rely on it. Do not invent addresses, paths, or state.

## Network

- The cluster runs on `vmbr1`, a bridge isolated from the LAN. The PVE host has
  no address on it.
- Planned cluster subnet: `10.10.10.0/24`.
- A `cluster-gw` LXC does NAT and DNS for the cluster subnet. A `mgmt` LXC is the
  control path. Both reach the LAN on `vmbr0`.
- The free LAN addresses for `cluster-gw` and `mgmt` are not yet chosen. Scan the LAN
  first. See the host context for how.

## Storage

- The cluster keeps persistent data on the host, not in guest root disks.
- Host paths: `/mnt/data-store/k3s` (HDD, bulk) and `/mnt/nvme-store/k3s`
  (NVMe, fast). These directories are created when the cluster is built.
- The VMs reach these paths through VirtioFS directory shares.

## Guests

- `k3s-1` (VM 250) is the current lab VM: Debian 13, 4 cores, 4 GiB RAM,
  32 GiB disk. The owner proved the VirtioFS shares by hand on it.
- The full cluster plan adds a server VM, agent VMs, the `cluster-gw` LXC, and the
  `mgmt` LXC. See [[plans/base-layer]].

## Known risk

NAT, IP forwarding, and nftables masquerade inside an unprivileged LXC are not
yet proven on this host. The `cluster-gw` LXC needs all three. Test them early. Fall
back to a VM for `cluster-gw` if the unprivileged LXC cannot do it.
