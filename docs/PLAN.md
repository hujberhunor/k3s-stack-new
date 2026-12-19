---
created: 2026-12-15
chat_id: 4577dc10-0e2a-41f6-9215-574067562600
tags:
  - ai-generated
  - k3s
  - gitops
  - homelab
  - thesis
---

# K3s GitOps thesis: revised plan after grilling session

Source: `K3s GitOps szakdolgozat_ Verdict & Implementation Plan (.md).md` (original plan).
This note records the decisions from the review, the defects found in the original plan, and the open TODOs.

## 1. Defects found in the original plan

| # | Defect | Resolution |
|---|---|---|
| 1 | Planned RAM was 1 + 3 + 2 + 2 = **8 GiB**, not 6 GiB. | New layout totals 6 GiB (see section 3). |
| 2 | Prometheus and services were assumed to use "leftover" host RAM. They run **inside** the K3s VMs and consume node RAM. | Monitoring and services are out of scope until the infrastructure is stable. |
| 3 | LXC bind mounts (`lxc.mount.entry`) do not work for KVM VMs. A SCSI disk is a block device, not a shared directory. | Use **VirtioFS** directory mappings. |
| 4 | K3s installs `local-path` as the default StorageClass. A PVC without a class lands silently on the 20 GB VM root disk and is lost on rebuild. | Install K3s with `--disable local-storage`. |
| 5 | Sharing the whole `/mnt/*-store` gives hostPath pods access to Nextcloud/Jellyfin data. Unprivileged LXC UIDs (+100000) conflict with real VM UIDs. | Share only `k3s/` subdirectories. LXCs and pods never write to the same directory. |
| 6 | Debian 12 left regular security support in June 2026 (LTS only). | Use **Debian 13 (trixie)**. |
| 7 | PVE memory ballooning can shrink VM RAM while kubelet still uses the boot-time value for allocatable memory. This causes OOM kills on small nodes. | Open TODO. Decide after measuring the running cluster. |
| 8 | An isolated K3s network still needs internet egress (image pulls, GitHub for Flux, apt) and a management path. | `vmbr1` + NAT on PVE, dual-homed mgmt LXC as bastion. |
| 9 | `vzdump` does not back up VirtioFS/bind-mounted directories. | Accepted: no backup needed. The cluster is disposable. |

## 2. Architecture

```mermaid
flowchart TB
    subgraph PVE["Proxmox VE host (i5 8th gen, 16 GiB)"]
        HDD[("/mnt/data-store/k3s (HDD)")]
        NVME[("/mnt/nvme-store/k3s (NVMe)")]
        NAT["NAT / masquerade\nvmbr1 -> internet\nvmbr1 -> LAN denied"]
        subgraph VMBR0["vmbr0 - homelab LAN"]
            LXCS["Existing LXCs\nNextcloud, Jellyfin, Homarr,\nWireGuard, Tailscale, nginx proxy"]
        end
        MGMT["mgmt LXC (512 MiB)\nOpenTofu / Ansible / kubectl / flux\nbastion: vmbr0 + vmbr1"]
        subgraph VMBR1["vmbr1 - isolated K3s subnet"]
            CP["k3s-server-01\n2 GiB, schedulable"]
            W1["k3s-worker-01\n1.75 GiB"]
            W2["k3s-worker-02\n1.75 GiB"]
        end
    end
    GH[(GitHub private monorepo)]
    VPN["Operator via homelab VPN"]

    HDD -. VirtioFS .-> CP & W1 & W2
    NVME -. VirtioFS .-> CP & W1 & W2
    VPN --> MGMT
    MGMT -->|SSH / 6443| CP & W1 & W2
    MGMT -->|PVE API, scoped token| PVE
    GH -->|Flux reconcile| CP
    VMBR1 --> NAT
```

## 3. Decisions

### Compute

| Machine | Type | RAM | Notes |
|---|---|---|---|
| mgmt | LXC | 512 MiB | Not part of the cluster. Manual bootstrap. |
| k3s-server-01 | KVM VM | 2 GiB | Control plane, also runs workloads (not HA). |
| k3s-worker-01 | KVM VM | 1.75 GiB | Agent. |
| k3s-worker-02 | KVM VM | 1.75 GiB | Agent. |
| **Total** | | **6 GiB** | |

- Node OS: Debian 13 cloud image, 20 GB root disk.
- Topology: 1 server + 2 agents.

### Storage

- PVE host paths: `/mnt/data-store/k3s` (HDD, normal files) and `/mnt/nvme-store/k3s` (NVMe, write-heavy and DB data).
- Transport: VirtioFS only (no NFS). Managed in OpenTofu with `bpg/proxmox`:
  - `proxmox_virtual_environment_hardware_mapping_dir` (directory mapping)
  - `virtiofs { mapping = ... }` block on `proxmox_virtual_environment_vm`
- Guest mount paths (identical on all nodes): `/mnt/data-store` and `/mnt/nvme-store`. Ansible configures and verifies the mounts.
- Kubernetes: static PVs and PVCs declared in Git, `persistentVolumeReclaimPolicy: Retain`.
- Two StorageClasses (HDD, NVMe) with no provisioner. No default class.
- K3s flag: `--disable local-storage`.
- Acceptance test: Postgres on the NVMe share, `pgbench` run, then `kill -9` and successful restart.

### Network

- Dedicated `vmbr1` bridge with its own subnet, static IPs set by cloud-init from OpenTofu variables.
- NAT on the PVE host for egress. Forwarding from `vmbr1` to the homelab LAN is denied.
- Access only through the mgmt LXC bastion (SSH tunnel, `kubectl port-forward`). No VPN route to `vmbr1`.
- Traefik and ServiceLB (K3s defaults) stay cluster-only. No overlap with the existing homelab reverse proxies. Nothing is published.

### GitOps and repository

- GitHub private monorepo:

```text
Makefile                 # make up: tofu apply -> ansible -> flux bootstrap
infrastructure/
  opentofu/
  ansible/
clusters/
  homelab/
    flux-system/
    infrastructure/      # StorageClasses, static PVs
    apps/
```

- Flux bootstrap uses a GitHub PAT once, read from the password manager. Flux stores its deploy key in the cluster.
- Pin versions: OpenTofu provider, K3s, k3s-ansible, Flux.

### Secrets

- Rule: no secret leaves the cluster, except copies kept in the password manager (KeePass / Vaultwarden / Bitwarden).
- Phase 1: apply Kubernetes Secrets manually with `kubectl apply`. The source of truth is the password manager.
- Proxmox API token: dedicated non-root PVE user, limited to a `k3s` resource pool. Stored on the mgmt LXC in a git-ignored file with mode `600`, with a copy in the password manager.
- OpenTofu state and kubeconfig: local on the mgmt LXC, git-ignored. Both are regenerated on rebuild.

### Rebuild definition (main thesis measurement)

- One command (`make up`) rebuilds the cluster from clean VMs.
- Static PVs point at the same host directories, so data comes back without manual steps.
- Backup: none. The cluster is disposable.

## 4. Phases and acceptance criteria

| Phase | Task | Done when |
|---|---|---|
| 0 | Verify prerequisites | PVE version supports VirtioFS directory mappings (8.4 or later). k3s-ansible supports Debian 13. |
| 1 | mgmt LXC, `vmbr1`, NAT, scoped PVE token, Debian 13 template | The mgmt LXC reaches the PVE API and `vmbr1`. The template can be cloned. |
| 2 | OpenTofu + cloud-init + VirtioFS mappings | After `tofu apply`, 3 VMs are reachable and the shares are mounted on all nodes. |
| 3 | k3s-ansible | All nodes are `Ready`, pod-to-pod networking works, and `local-path` is absent. |
| 4 | Flux bootstrap + static StorageClasses/PVs | A Git commit deploys a test workload with a static PV. The Postgres DB test passes. |
| 5 | Day-2 tests | Drift recovery, K3s upgrade, and a full `make up` rebuild with data retained are documented. |
| 6 (optional) | Laptop worker over a dedicated VPN | Only if time remains. It must not use the homelab WireGuard/Tailscale. |

## 5. Open TODOs

- **hostPath vs local PV**
  - hostPath without node affinity lets a pod restart on any node and still see the same data. It does not enforce RWO, so use `replicas: 1` and `strategy: Recreate`.
  - A local PV with `nodeAffinity` is safer against double writers, but the pod stays `Pending` if its node fails.
- **Memory ballooning:** decide after measuring RAM use on the running cluster. Candidates: fixed memory (`floating = 0`) plus kubelet `system-reserved` and eviction thresholds.
- **Secret tooling:** compare Sealed Secrets, SOPS + age, and self-hosted Infisical in a later phase. An encrypted ciphertext in Git is acceptable. Infisical Cloud is excluded by the "no secret leaves the cluster" rule. Self-hosted Infisical costs about 0.5-0.8 GiB RAM and has bootstrap ordering issues.
- **Monitoring (Prometheus) and service selection:** after the infrastructure is stable.
- **External access:** only if services are published later. It must not overlap with the existing reverse proxies.
