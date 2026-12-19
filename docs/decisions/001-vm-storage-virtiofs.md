# 001: VM storage via VirtioFS directory mappings

- **Status:** Accepted
- **Date:** 2026-12-19
- **Implementation record:** [[implementation/001-virtiofs-mount-test-vm]]

## Context

The K3s nodes are disposable KVM VMs on the Proxmox host. The main thesis measurement is a one-command rebuild (`make up`) after which application data is back without manual steps, so persistent data must live on the Proxmox host (HDD and NVMe), outside the VMs. The existing LXCs use bind mounts (`lxc.mount.entry`) for this, which do not work for KVM VMs because a VM has its own kernel and a SCSI disk is a block device, not a shared directory.

Constraints taken from the plan ("K3s GitOps thesis - Revised Plan after Grilling"):

- Share only the `k3s/` subdirectories, not the whole `/mnt/*-store`, so pods cannot reach Nextcloud/Jellyfin data.
- The K3s network (`vmbr1`) stays isolated from the homelab LAN.
- No backup of the shared data is required; the cluster is disposable.

## Decision

Use **VirtioFS** through Proxmox directory mappings, one per storage tier:

| Mapping ID | Host path | Guest mount point | Purpose |
|---|---|---|---|
| `k3s-data` | `/mnt/data-store/k3s` | `/mnt/data-store` | HDD, normal files |
| `k3s-nvme` | `/mnt/nvme-store/k3s` | `/mnt/nvme-store` | NVMe, write-heavy and database data |

## Alternatives considered

| Option | Benefits | Drawbacks |
|---|---|---|
| LXC-style bind mount | Already used for the existing LXCs | Not possible for KVM VMs |
| Virtual block disk per VM | Native disk performance | Data is tied to the VM, not a shared directory; does not support the rebuild goal |
| NFS from the host | Widely used; storage could later move to another machine | Adds a network service on the host and a firewall path from `vmbr1`, which conflicts with the isolated network; UID/GID and locking concerns for databases |

## Rationale

- Stated in the plan: LXC bind mounts do not work for VMs, so VirtioFS directory mappings were chosen, and NFS was ruled out ("VirtioFS only (no NFS)").
- Claude's technical assessment (from the chat on 2026-12-19): VirtioFS needs no network path, keeps the `vmbr1` isolation intact, and can be managed from OpenTofu (`bpg/proxmox`). The data lives on the host independently of the VMs, which serves the rebuild measurement.
- The user's own reasoning for rejecting NFS beyond the plan is **not recorded**. Add it here if it differs.

## Consequences

- Requires Proxmox VE 8.4+ for directory mappings (version of this host: **Not captured**).
- Observed: the guest `df` shows the size of the underlying host filesystem, so there is no per-VM quota.
- Observed: after attaching the shares the VM was fully stopped and started; whether hot-plug works was not tested.
- Each guest sees the share root as the mount point: guest `/mnt/nvme-store/x` is host `/mnt/nvme-store/k3s/x`.
- Live migration is not possible with VirtioFS shares (Claude's assessment); not relevant on a single host.
