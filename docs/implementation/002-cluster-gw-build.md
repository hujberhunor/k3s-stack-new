# 002: cluster-gw build (Phase 1b) and Ansible codification

- **Date:** 2026-12-28
- **Status:** Verified
- **Decisions:** [[decisions/003-cluster-gw-nat-placement]], [[decisions/004-ansible-stage1-provisioning]]
- **Plan:** [[plans/base-layer#Phase 1b: cluster-gw LXC]]
- **Companion walkthrough:** [[context/cluster-gw-explained]]
- **Issues:** Not recorded

## Goal and outcome

Goal: build the `cluster-gw` LXC (Phase 1b) that does NAT, LAN isolation, and
DNS for the K3s zone, prove it by hand, and codify the build in Ansible so it is
reproducible from Git.

Outcome: `cluster-gw` (VMID 601) is running and passed all four Phase 1b
acceptance checks. The build is captured in `infrastructure/ansible/`. The
unprivileged-LXC forwarding and masquerade risk is retired.

## Changes

- Host `globalstarving`: empty bridge `vmbr1` already present from Phase 1a.
- New unprivileged LXC 601 `cluster-gw`, dual-homed: `eth0` on `vmbr0`
  (`192.168.1.253/24`), `eth1` on `vmbr1` (`10.10.10.1/24`), both with
  `firewall=0`, `onboot=1`, startup order 1. No VirtioFS shares.
- Inside 601: `/etc/sysctl.d/99-cluster-gw.conf` (ip_forward on, IPv6 off),
  `/etc/nftables.conf` (NAT + isolation), `/etc/dnsmasq.conf` (resolver on the
  zone leg).
- Repository: new `infrastructure/ansible/` tree (inventory, `group_vars`,
  `site.yml`, `cluster-gw.yml`, `mgmt.yml` placeholder, `roles/cluster_gw/`,
  `roles/mgmt/` placeholder). `AGENTS.md` updated: the repo holds docs and
  infrastructure code, not docs only.

## Implementation

All host commands run on `PROXMOX_HOST` as `root`. In-container steps run through
`pct exec 601 -- ...`, because `cluster-gw` has no sshd.

1. Create the LXC (`pct create 601`, Debian 13 template, unprivileged, 1 core,
   256 MiB RAM, 256 MiB swap, 4 GiB root disk, the two NICs above). Start it.
2. Probe the main risk first: inside 601, `sysctl -w net.ipv4.ip_forward=1`
   succeeded and `nft list ruleset` worked, with no `nesting` feature. This was
   the gate for staying with an unprivileged LXC instead of a VM.
3. Persist: write `/etc/sysctl.d/99-cluster-gw.conf` with
   `net.ipv4.ip_forward = 1`, `net.ipv6.conf.all.disable_ipv6 = 1`,
   `net.ipv6.conf.default.disable_ipv6 = 1`, then `sysctl --system`.
4. nftables: write `/etc/nftables.conf` with an `input` chain (policy drop,
   accept established/related, loopback, and DNS + ICMP echo from `eth1`), a
   `forward` chain (policy drop, accept established/related, drop `eth1`->`eth0`
   to private ranges `10/8, 172.16/12, 192.168/16, 100.64/10, 169.254/16`,
   accept other IPv4), and a `nat` postrouting `masquerade` for `10.10.10.0/24`
   out of `eth0`. Enable the `nftables` service so it loads on boot.
5. dnsmasq: install, then configure `/etc/dnsmasq.conf` with `interface=eth1`,
   `bind-interfaces`, `no-resolv`, upstream `1.1.1.1` and `1.0.0.1`,
   `local=/internal/`, `domain=internal`, and static records
   `cluster-gw.internal=10.10.10.1` and `mgmt.internal=10.10.10.5`. Enable and
   restart it.

The Ansible role `roles/cluster_gw` reproduces steps 1 to 5: it checks
`pct status`, creates the LXC if absent, starts it, pushes the sysctl and
nftables files with `pct push`, renders the dnsmasq config from a template, and
enables the services. Handlers apply sysctl and restart nftables and dnsmasq on
change. Shared values (template, bridges, subnet, DNS suffix `internal`, IPs,
VMIDs) live in `group_vars/all.yml`; the dnsmasq records are generated from a
list there.

## Important commands

| Command | Run from | Target | Purpose / result |
|---|---|---|---|
| `pct create 601 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst --unprivileged 1 --net0 ...,bridge=vmbr0,ip=192.168.1.253/24,gw=192.168.1.1 --net1 ...,bridge=vmbr1,ip=10.10.10.1/24 --onboot 1 --startup order=1` | `PROXMOX_HOST` (root) | host | Created LXC 601. Config confirmed with `cat /etc/pve/lxc/601.conf`; no `features` line (no nesting) |
| `sysctl -w net.ipv4.ip_forward=1` | `LXC 601` | 601 | Returned `1`; the unprivileged-LXC forwarding probe passed |
| `nft -f /etc/nftables.conf` then `nft list ruleset` | `LXC 601` | 601 | Loaded `table inet cluster_gw` and `table ip nat` with the masquerade rule |
| `systemctl enable --now nftables` | `LXC 601` | 601 | Service enabled; ruleset reloads on boot |
| `systemctl restart dnsmasq` then `ss -lnup \| grep :53` | `LXC 601` | 601 | Bound to `10.10.10.1:53` and `127.0.0.1:53` only, not the LAN leg |
| `ansible-playbook -i inventory.ini cluster-gw.yml --syntax-check` | `LOCAL` | — | Passed |

Working directory for the Ansible command: `infrastructure/ansible/`.

## Problems and resolution

- **sysctl applied on the host by mistake.** The persist step was first run at
  the host shell, not inside 601, which set `ip_forward=1` and disabled IPv6 on
  the Proxmox host. This violates the "host untouched" rule. Reverted on the host
  (`rm /etc/sysctl.d/99-cluster-gw.conf`, reset the three sysctls to their
  defaults, confirmed host `ip_forward` back to `0`), then re-ran the step inside
  the container. Root cause: the command was pasted at the wrong shell prompt.
- **dnsmasq first start read `/etc/resolv.conf` and bound `0.0.0.0:53`.** The
  first `systemctl enable --now dnsmasq` logged `using nameserver 192.168.1.1`
  and `ss` showed it on all interfaces, including the LAN leg. Root cause: the
  running process predated the final config. A `systemctl restart dnsmasq` loaded
  the correct config; `ss` then showed `10.10.10.1:53` only and the log showed
  upstream `1.1.1.1`/`1.0.0.1`. `dnsmasq --test` reported OK and
  `/etc/dnsmasq.d/` held only the stock `README`.

## Verification

- **Checks performed:** the four Phase 1b acceptance checks, from a throwaway
  test LXC on `vmbr1` at `10.10.10.100` (gateway and DNS `10.10.10.1`), plus a
  container reboot for persistence.
- **Evidence / result:**
  - Persistence: after `reboot` of 601, host `pct exec 601 -- cat
    /proc/sys/net/ipv4/ip_forward` returned `1` and `nft list ruleset` showed
    `table inet cluster_gw`.
  - Internet: `ping -c2 1.1.1.1` from the test box, 0% packet loss.
  - Public DNS: `getent hosts google.com` resolved.
  - Internal DNS: `getent hosts cluster-gw.internal` returned
    `10.10.10.1 cluster-gw.internal`.
  - Isolation: `ping -c2 -W2` to `192.168.1.1` (router), `192.168.1.146` (PVE
    host), and `192.168.1.147` (a LAN LXC) all returned 100% packet loss.
  - The test box was destroyed after the checks (`pct stop 199`,
    `pct destroy 199`).
  - Ansible: `--syntax-check` passed for `cluster-gw.yml` and `site.yml`.
- **Not yet verified:**
  - Start after a planned **host** reboot (only a container reboot was tested).
  - The Ansible playbook end-to-end from a clean state. It was written from the
    hand-verified build, not yet run to create 601 from nothing.

## Remaining work

- Prove the Ansible build: destroy LXC 601, run `ansible-playbook -i
  inventory.ini cluster-gw.yml`, then repeat the Phase 1b acceptance test.
- Verify persistence at the next planned host reboot.
- Build the `mgmt` LXC (602), Phase 1c. The `mgmt` playbook and role are
  placeholders.
- `getent hosts google.com` returned an IPv6 address; nodes will see AAAA
  records although the zone has no IPv6 path. Decide later whether to filter
  AAAA at dnsmasq.
