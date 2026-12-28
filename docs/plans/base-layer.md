---
created: 2026-12-20
tags:
  - ai-generated
  - k3s
  - gitops
  - homelab
  - thesis
  - base-layer
---

# K3s GitOps thesis: base layer plan (vmbr1 + cluster-gw + mgmt)

Scope: the **base layer** that must exist before the K3s cluster can be built: the isolated network segment `vmbr1`, a gateway LXC (`cluster-gw`) and a management LXC (`mgmt`).

Where this plan conflicts with [[plans/cluster]] (section Network, defect #8, Phase 1), this plan reflects the later decision. The cluster plan is intentionally not modified. Secrets stay in the cluster plan; they do not conflict.

Status legend:

- **decided**: stated by the author.
- **proposed**: suggested, awaiting confirmation.
- **verify**: unproven assumption that must be tested before it is relied on.

## 1. Goal

- The goal is the K3s cluster itself and that it is **recreatable**. `make up` (or any other script) is only a tool, not the goal.
- Definition of "recreatable" (**proposed**): starting from clean VMs and a working base layer, the repository content plus a declared list of manual inputs produces the same end state (nodes `Ready`, workloads running, data back on the same disk) with no other manual steps.
- Separate property: the zone comes back by itself after a host reboot (see section 8).
- Out of scope here: monitoring, service selection, secret tooling, external access (see open TODOs in [[plans/cluster]]).

## 2. Architecture

```mermaid
flowchart TB
    NET(("Internet"))
    ROUTER["Router 192.168.1.1"]
    VPN["Operator laptop via homelab WireGuard"]
    GH[("GitHub private monorepo")]
    subgraph PVE["Proxmox VE host globalstarving"]
        subgraph L0["Layer 0: vmbr0, homelab LAN 192.168.1.0/24"]
            LXCS["Existing LXCs: Nextcloud, Jellyfin, Homarr, WireGuard, Tailscale, nginx proxy"]
        end
        subgraph L1["Layer 1: base layer, dual-homed LXCs"]
            GW["cluster-gw LXC (traffic path)\neth0: 192.168.1.x\neth1: 10.10.10.1\nNAT, LAN deny, DNS"]
            MGMT["mgmt LXC (control path)\neth0: 192.168.1.x\neth1: 10.10.10.5\nOpenTofu, Ansible, kubectl, flux"]
        end
        subgraph L2["Layer 2: vmbr1, K3s zone 10.10.10.0/24 (host has no IP here)"]
            CP["k3s server nodes .20-.29"]
            AG["k3s agent nodes .30-.99"]
        end
    end
    VPN --> MGMT
    GW -->|"NAT via vmbr0"| ROUTER
    ROUTER --> NET
    GW --- CP
    GW --- AG
    MGMT -->|"SSH / 6443"| CP
    MGMT -->|"SSH / 6443"| AG
    GH -->|"Flux reconcile"| CP
```

- The PVE host is on layer 0 only. It has no IP on `vmbr1` and does not route for it.
- Only `cluster-gw` routes (traffic path). `mgmt` administers the cluster (control path) and does not forward packets.
- The zone can be detached as a whole: remove `cluster-gw` and `vmbr1`, the host and the LAN are unchanged.

## 3. Captured host state (2026-12-19)

From outputs pasted by the author:

- Host `globalstarving`: `pve-manager/9.2.25`, kernel `7.0.14-26-pve`.
- `/etc/network/interfaces`: `vmbr0` static `192.168.1.146/24`, gateway `192.168.1.1`, bridge port `nic0`, ends with `source /etc/network/interfaces.d/*`. `interfaces.d/` is empty. `ifupdown2` `3.3.0-1+pmx12` is installed.
- `iptables` points to `iptables-legacy` (manual alternative). `nft list ruleset` is empty, the `nftables` service is disabled.
- PVE firewall is enabled (`cluster.fw`: `enable: 1`). Host INPUT accepts `10.0.0.0/24` and `192.168.1.0/24`, everything else is dropped.
- `net.ipv4.ip_forward = 0`, `net.bridge.bridge-nf-call-iptables = 1`.
- Laptop WireGuard interface address is `10.0.0.4/32`. The WireGuard route on the laptop covers only `192.168.1.0/24`.
- Backup taken on the host: `/root/net-backup-2026-12-19/` (`interfaces`, `iptables-legacy.save`, `ip_forward.before`).
- Nothing else has been changed on the host.

## 4. Decisions

| # | Decision | Status |
|---|---|---|
| 1 | The PVE host gets only an empty bridge `vmbr1` (no IP, no `ip_forward`, no iptables). `vmbr0`, the INPUT chain and the PVE firewall are not touched. | decided |
| 2 | Routing, NAT, LAN deny and DNS live in a dedicated `cluster-gw` LXC. `mgmt` is a separate LXC. | decided |
| 3 | `cluster-gw` type: unprivileged LXC first, a small VM as fallback, privileged LXC only as a last resort with a documented reason. | decided |
| 4 | Two-stage bootstrap: stage 1 runs from the laptop directly against the PVE host over SSH and creates `cluster-gw` and `mgmt`. Stage 2 (cluster layer) runs from `mgmt`. | decided |
| 5 | Stage 1 tooling (Ansible over SSH, OpenTofu or a script), and whether to prove it by hand first and codify afterwards. | open, proposed: manual proof first, then Ansible |
| 6 | IP plan (section 5). | decided |
| 7 | DNS on `cluster-gw` (dnsmasq), names `<host>.internal` (section 6). | decided |
| 8 | Boot: native `on_boot` and startup order, declared in OpenTofu. A Go start script is a later idea only. | decided |
| 9 | Data lives on a single disk in the lab, no backup or replication. Production would use a different storage backend. | decided |
| 10 | Teardown order instead of persistent state (section 9). Simple first, fancy later. | decided |
| 11 | Registry pull-through cache: later, address reserved. | decided |

## 5. IP plan

Subnet `10.10.10.0/24` on `vmbr1`, static addresses only (cloud-init and LXC config, no DHCP). The ranges are conventions: all machines share one L2 segment, so a range boundary does not isolate anything by itself.

| Range | Role |
|---|---|
| `.1` | `cluster-gw` (zone side) |
| `.2-.3` | reserved: second `cluster-gw` for a future VRRP pair |
| `.4-.9` | `mgmt` (`.5`), `.6` reserved for a second `mgmt` |
| `.10-.19` | infrastructure services (registry cache `.10`, later) |
| `.20-.29` | K3s server nodes |
| `.30-.99` | K3s agent nodes |
| `.100-.199` | temporary and test machines |
| `.200-.254` | reserved |

- `10.10.0.0/16` is reserved for lab zones, the K3s zone is `10.10.10.0/24`.
- No overlap with the WireGuard range (`10.0.0.0/24`) or the K3s default pod and service ranges (`10.42.0.0/16`, `10.43.0.0/16`).
- LAN-side addresses of `cluster-gw` and `mgmt`: static `192.168.1.x`, outside the router DHCP pool. **Open**: the DHCP range and the chosen addresses are not captured yet.

## 6. Names and DNS

- Resolver: dnsmasq on `cluster-gw`, listening on `eth1` only (`interface=eth1`, `bind-interfaces`), upstream `1.1.1.1` and `1.0.0.1`.
- dnsmasq is authoritative for `internal` (`local=/internal/`). Records are generated from Git (inventory or tofu outputs), so internal names do not leak upstream.
- Machine names: `cluster-gw.internal`, `mgmt.internal`, `k3s-server-01.internal`, and so on. The suffix (`internal` or `k3s.internal`) is open. `.local` is avoided (mDNS), `.internal` is designated by ICANN for private use.
- Naming the machines is a **DNS-level** concern. Ingress (Traefik) routes HTTP by hostname to services and only needs DNS records that point at the node IPs (for example a wildcard `*.apps.internal` to a server node, later). Egress (outbound NAT through `cluster-gw`) is unrelated to names.
- Inside the cluster, services get `*.svc.cluster.local` names from CoreDNS. CoreDNS forwards other names to the node resolver (`cluster-gw`), so pods should also resolve `*.internal` (**verify**).
- Declared limitation: the zone cannot resolve homelab LAN names (for example Jellyfin). It cannot reach the LAN either.
- `mgmt` must resolve `internal` through `cluster-gw` (split DNS or `cluster-gw` as primary resolver). **Open** implementation detail.

## 7. cluster-gw and mgmt rule sets

`cluster-gw` ruleset sketch. This is an illustration, not a final ruleset, and must be verified in Phase 1b:

```nft
table inet cluster_gw {
  chain input {
    type filter hook input priority filter; policy drop;
    ct state established,related accept
    iifname "lo" accept
    iifname "eth1" udp dport 53 accept
    iifname "eth1" tcp dport 53 accept
    iifname "eth1" icmp type echo-request accept
  }
  chain forward {
    type filter hook forward priority filter; policy drop;
    ct state established,related accept
    iifname "eth1" oifname "eth0" ip daddr { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10, 169.254.0.0/16 } drop
    iifname "eth1" oifname "eth0" meta nfproto ipv4 accept
  }
}
table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname "eth0" ip saddr 10.10.10.0/24 masquerade
  }
}
```

Design notes:

- The filter is by destination IP, not by interface: traffic to the internet leaves through the same interface (`eth0`, the LAN) as traffic to the LAN, so private ranges are dropped and public destinations are accepted. Replies pass by connection tracking.
- `input` with `policy drop`: nothing may talk to `cluster-gw` itself except DNS and ICMP from the zone.
- Family `inet` covers IPv4 and IPv6. IPv6 is not used and nothing is accepted for it. IPv6 forwarding stays off.
- `ct state established,related` makes the rules describe only who may start a connection, and lets ICMP errors (path MTU) through.
- LXC NICs of `cluster-gw` and `mgmt`: `firewall=0` set explicitly, so only this ruleset applies.
- `cluster-gw` has no sshd. It is managed from the PVE host with `pct exec`. An Ansible connection plugin for this exists (`proxmox_pct_remote`, **verify**).
- `ip_forward=1` is set inside `cluster-gw` only. The PVE host stays at `0`. Works in an unprivileged LXC: **verify**.
- The zone is isolated from the LAN, not from the internet. Egress is unfiltered for now.
- `mgmt` (**proposed**): no forwarding, `input` policy drop from the zone side except replies (nodes cannot start connections to `mgmt`), sshd on the LAN leg only, key-only.

## 8. Boot order and power state

- `cluster-gw`: `onboot=1`, startup order 1. `mgmt`: order 2. Node VMs: order 3 with an up delay. All declared in OpenTofu (`on_boot`, `startup`).
- Proxmox waits a fixed delay, it does not check readiness (for example `cluster-gw` egress). Nodes retry, so this is acceptable for now.
- VirtioFS host directories must be mounted before the VMs start (**verify** the host mount ordering).
- Later idea, not part of the base: a Go "boot orchestrator" on `mgmt`. It would be idempotent and readiness-aware (starts the node VMs once `cluster-gw` egress works). It needs a single owner of the VM power state, because OpenTofu (`started = true`) and the script would otherwise fight.

## 9. Rebuild, teardown and manual inputs

- Teardown order: cluster VMs (OpenTofu destroy, or destroy every VM in the `k3s` pool) -> `mgmt` -> `cluster-gw`. Build order is the reverse: `cluster-gw` -> `mgmt` -> cluster.
- Reason: the cluster-layer OpenTofu state lives on `mgmt` ([[plans/cluster]]). Rebuilding `mgmt` first would leave the VMs without state.
- Declared manual inputs (to be completed):
  - GitHub PAT for the one-time Flux bootstrap.
  - Kubernetes Secrets applied manually (source of truth: the password manager).
  - Scoped PVE API token on `mgmt` (limited to the `k3s` pool).
  - Node SSH key (location to be decided).
  - The root SSH key to the PVE host stays on the laptop and is used only in stage 1. `mgmt` never gets root on the PVE host.

## 10. Phases and acceptance

### Phase 1a: empty bridge on the host

`/etc/network/interfaces.d/vmbr1`:

```text
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```

Done when:

- `ifquery vmbr1` shows the configuration and `ifup vmbr1` succeeds.
- `ip -br a` lists `vmbr1`. State `DOWN` or `NO-CARRIER` is expected until a guest is attached.
- Existing LXCs and the Proxmox web UI are unaffected, `ip_forward` is still `0`, no new iptables rules.
- Persistence: verified at the next planned host reboot (not captured yet).

Rollback: `ifdown vmbr1`, remove the file.

### Phase 1b: cluster-gw LXC

- Debian 13 LXC template (`pveam`, **verify** availability).
- Unprivileged LXC: `net0` on `vmbr0` (static LAN IP, `firewall=0`), `net1` on `vmbr1` (`10.10.10.1/24`, no gateway, `firewall=0`).
- Inside: `ip_forward=1`, nftables ruleset, dnsmasq.
- Test machine on `vmbr1` (address from `.100-.199`, gateway and DNS `10.10.10.1`).

Done when:

- The test machine reaches the internet and resolves public names and `cluster-gw.internal`.
- The test machine cannot reach an existing LAN host (an LXC or `192.168.1.250`), the router or the PVE host `192.168.1.146`.
- The test machine cannot reach any `cluster-gw` service except DNS and ICMP.
- Existing LXCs and the Proxmox web UI are unaffected.
- Ruleset and sysctl persist after a `cluster-gw` restart. Start after a host reboot is verified at the next planned reboot.

Fallback gate: if forwarding or NAT does not work in an unprivileged LXC, retry as a small VM before considering a privileged LXC.

### Phase 1c: mgmt LXC

Separate tasks: `mgmt` LXC, scoped PVE token, Debian 13 VM template. Stage 2 (OpenTofu, Ansible, Flux) continues from [[plans/cluster]] phases 2 to 5, with the nodes on `vmbr1` and addresses from section 5.

### Later (not now)

- Pull-through registry cache LXC at `.10` (it must live outside the nodes: an in-cluster cache is empty after a full rebuild). Candidates: `registry:2` per upstream, or Zot. K3s embedded registry mirror (Spegel) only complements it. Harbor is too heavy.
- `keepalived` pair of `cluster-gw` (`.2-.3`) and a second `mgmt` (`.6`). Production framing: the architecture allows redundancy on several hosts, the single-host lab does not implement it and the host itself remains the single point of failure.
- Go boot orchestrator (section 8).
- Explicit, Git-managed DNAT exceptions on `cluster-gw` if services are ever published.

## 11. Risks and items to verify

- `cluster-gw` in an unprivileged LXC: forwarding, nftables masquerade and shared host kernel modules are unproven.
- The `bridge-nf-call-iptables=1` setting makes node to node traffic (for example VXLAN) pass the host netfilter and conntrack. Measure, do not assume a problem.
- RAM: host free memory next to the running LXCs is not measured. `mgmt` at 512 MiB may be tight for OpenTofu plus Ansible. `cluster-gw` needs roughly 128 MiB (estimate).
- Scoped token and VirtioFS: the directory mapping likely needs the `Mapping.Use` privilege (**verify**).
- Phase 0 leftover: `k3s-ansible` support for Debian 13.
- Pinning is incomplete. Add: Debian cloud image (checksum), LXC template, container image digests, Helm chart versions, apt state.
- Measurement validity: image pulls from the internet add variance and may hit registry rate limits. Measure cold and warm runs separately.
- Stronger database test: besides `kill -9` on Postgres, hard-stop the VM (`qm stop`) during `pgbench`.
- `mgmt` holds the zone keys (token, node SSH key, kubeconfig, PAT) and is the most valuable target.

## 12. Decisions that need an ADR

The reasoning below is the author's where marked. Anything else is "Not captured" and must be supplied by the author, not invented.

| Decision | Author's stated reasoning (2026-12-20) | Alternatives discussed |
|---|---|---|
| NAT and firewall placement: `cluster-gw` LXC | The cluster becomes a fully detachable section. The PVE host is not changed. GitOps-compatible (firewall rules in Git). Each LXC has its own single task. The architecture becomes portable. Production could run `cluster-gw` and `mgmt` redundantly. | NAT on the PVE host (iptables in `interfaces.d`); NAT in the `mgmt` LXC; `cluster-gw` as VM. |
| Two-stage bootstrap | No cluster keys need to be stored on the laptop. `mgmt` runs stage 2. | Not captured |
| Stage 1 tooling | Not captured | Ansible, OpenTofu, script |
| Disposable cluster, data on one disk | Same reasoning as `cluster-gw` HA: production would use a different backend. | Backup, replicated storage |
| Teardown order instead of persistent state | Simple first, fancy later. | State kept outside `mgmt` |
| Native boot order instead of Go start script | Go script later. | Go boot orchestrator |
| Unfiltered egress | Not captured | Egress allow-list |
| Definition and method of the recreatability measurement | Not captured | Not captured |
| `mgmt` security model | Not captured | Not captured |

## 13. Open items

- [ ] LAN IPs for `cluster-gw` and `mgmt` (router DHCP range unknown).
- [ ] Stage 1 tool, and manual proof first or codified from the start.
- [ ] Confirm the definition of "recreatable" (section 1).
- [ ] VMIDs for `cluster-gw` and `mgmt`. Guest IDs seen in `ip -br a`: 100, 101, 102, 103, 122, 130, 204, 205, 250, 901.
- [ ] DNS suffix: `internal` or `k3s.internal`.
- [ ] `mgmt` resolver configuration (split DNS).
- [ ] Persistence check at the next planned host reboot.
- [ ] Phase 0 leftovers: `k3s-ansible` with Debian 13, scoped token with VirtioFS mappings.
- [ ] Implementation records and ADRs when requested (documentation skill).
