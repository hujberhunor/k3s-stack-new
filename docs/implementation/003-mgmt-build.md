# 003: mgmt build (Phase 1c) and Ansible codification

- **Date:** 2026-12-28
- **Status:** Verified
- **Decisions:** [[decisions/005-cluster-access-model]], [[decisions/004-ansible-stage1-provisioning]]
- **Plan:** [[plans/base-layer#Phase 1c: mgmt LXC]]
- **Issues:** Not recorded

## Goal and outcome

Goal: build the `mgmt` LXC (Phase 1c), the control path for the K3s zone. Prove
it by hand, then codify the build in Ansible so it is reproducible from Git.

Outcome: `mgmt` (VMID 602) is running and reachable. SSH to the LAN leg works
key-only, DNS resolves through `cluster-gw`, and egress to the internet works.
The build is captured in `infrastructure/ansible/roles/mgmt/`.

This record covers only the `mgmt` LXC itself. The other two Phase 1c sub-tasks
(scoped PVE API token, Debian 13 VM template) are not started. The `mgmt`
nftables input policy and the control-path tooling (OpenTofu, Ansible, kubectl,
flux) are not built yet.

## Changes

- New unprivileged LXC 602 `mgmt`, dual-homed: `eth0` on `vmbr0`
  (`192.168.1.254/24`, gateway `192.168.1.1`), `eth1` on `vmbr1`
  (`10.10.10.5/24`, no gateway), both with `firewall=0`, `onboot=1`, startup
  order 2. Resolver `10.10.10.1` (cluster-gw), search domain `internal`.
  1 core, 512 MiB RAM, 512 MiB swap, 8 GiB root disk. No VirtioFS shares.
- Inside 602: operator public key in `/root/.ssh/authorized_keys`;
  `/etc/ssh/sshd_config.d/10-mgmt.conf` with `PasswordAuthentication no`.
- Repository: `infrastructure/ansible/roles/mgmt/tasks/main.yml` and
  `roles/mgmt/handlers/main.yml` filled in (were placeholders). Added the `mgmt`
  block, `mgmt_operator_keys`, and `zone_resolver` to `group_vars/all.yml`.

## Implementation

Host commands run on `PROXMOX_HOST` as `root`. In-container steps use
`pct exec 602 -- ...` and `pct push`, because the operator key was not yet in
place to allow SSH during the build.

1. Create the LXC (`pct create 602`, Debian 13 template, unprivileged, 1 core,
   512 MiB RAM, 512 MiB swap, 8 GiB root disk, the two NICs above, resolver
   `10.10.10.1`, search `internal`, `onboot=1`, startup order 2). Start it.
2. Authorize the operator key: stage the laptop public key on the host, then
   `pct push` it to `/root/.ssh/authorized_keys` (mode 600) in the container,
   with `/root/.ssh` at mode 700.
3. Enforce key-only sshd: write `/etc/ssh/sshd_config.d/10-mgmt.conf` with
   `PasswordAuthentication no` and restart `ssh`.

The Ansible role `roles/mgmt` reproduces steps 1 to 3: it checks `pct status`,
creates the LXC if absent, starts it idempotently, stages the operator keys from
`mgmt_operator_keys` and the sshd drop-in on the host, pushes both with
`pct push`, and restarts `ssh` through a handler on change. Shared values
(template, bridges, subnet, resolver, DNS suffix, IPs, VMID, resources) live in
`group_vars/all.yml`. This mirrors the `cluster_gw` role.

The operator key is a build parameter (`mgmt_operator_keys`), not hardcoded, per
[[decisions/005-cluster-access-model]]. A different operator or a team supplies
their own keys there.

## Important commands

| Command | Run from | Target | Purpose / result |
|---|---|---|---|
| `pct create 602 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst --hostname mgmt --unprivileged 1 --cores 1 --memory 512 --swap 512 --rootfs local-lvm:8 --net0 ...,bridge=vmbr0,ip=192.168.1.254/24,gw=192.168.1.1 --net1 ...,bridge=vmbr1,ip=10.10.10.5/24 --nameserver 10.10.10.1 --searchdomain internal --onboot 1 --startup order=2` | `PROXMOX_HOST` (root) | host | Created LXC 602 |
| `pct start 602` | `PROXMOX_HOST` (root) | host | Started the container; `pct exec 602 -- hostname` returned `mgmt` |
| `pct exec 602 -- install -d -m 700 /root/.ssh` then `pct push 602 <key> /root/.ssh/authorized_keys --perms 600` | `PROXMOX_HOST` (root) | 602 | Authorized the operator key for root SSH |
| `pct push 602 <drop-in> /etc/ssh/sshd_config.d/10-mgmt.conf --perms 644` then `pct exec 602 -- systemctl restart ssh` | `PROXMOX_HOST` (root) | 602 | Enforced `PasswordAuthentication no` |
| `ssh 192.168.1.254` (as the laptop user) | `LOCAL` | 602 | `Permission denied (publickey)` — key is under root, not the laptop user; confirms password auth is off |
| `ansible-playbook -i inventory.ini mgmt.yml --syntax-check` | `LOCAL` | — | Passed |

Working directory for the Ansible command: `infrastructure/ansible/`.

The sshd service on this Debian 13 template is named `ssh` (confirmed by the
author); the handler and restart use that name.

## Problems and resolution

- **`pct exec ... bash -c '...'` did not paste cleanly.** The quoting for the
  `authorized_keys` append broke when pasted into the host shell. Root cause:
  nested quotes in a one-liner. Resolution: switched to `pct push` of a staged
  key file, which needs no inline quoting. The Ansible role uses the same
  `pct push` approach.
- **First SSH attempt failed with `Permission denied (publickey)`.** The author
  ran `ssh 192.168.1.254`, which defaults to the laptop username, but the key is
  in root's `authorized_keys`. Root cause: wrong SSH user, not a key fault.
  Resolution: log in as `root@192.168.1.254`.

## Verification

- **Checks performed:** from inside the container and from the operator laptop,
  on 2026-12-28.
- **Evidence / result:**
  - Container up: `pct exec 602 -- hostname` returned `mgmt`.
  - SSH key-only on the LAN leg: `root@192.168.1.254` logs in with the operator
    key and no password prompt. A login as the laptop user is denied
    (`Permission denied (publickey)`).
  - Internal DNS: `getent hosts cluster-gw.internal` returned
    `10.10.10.1 cluster-gw.internal` (resolver on cluster-gw, search `internal`).
  - Internet egress: `ping -c1 1.1.1.1` returned 0% packet loss (10.4 ms),
    confirming NAT through cluster-gw.
  - Zone leg: `ping -c1 cluster-gw.internal` (`10.10.10.1`) returned 0% packet
    loss (0.021 ms).
  - Ansible: `--syntax-check` passed for `mgmt.yml`.
- **Not yet verified:**
  - The Ansible playbook end-to-end from a clean state. The role was written
    from the hand-verified build; it has not been run to create 602 from
    nothing.
  - Start after a planned **host** reboot.
  - That `192.168.1.254` is outside the router DHCP pool. A lease collision on
    the LAN leg is still a possible risk (DHCP range `Unknown`).

## Remaining work

- Prove the Ansible build: destroy LXC 602, run `ansible-playbook -i
  inventory.ini mgmt.yml`, then repeat the checks above.
- `mgmt` nftables input policy (base-layer section 7: drop from the zone side,
  accept replies only). Not built or tested.
- Control-path tooling on `mgmt`: OpenTofu, Ansible, kubectl, flux. Not
  installed.
- Scoped PVE API token and Debian 13 VM template (the other two Phase 1c
  sub-tasks).
- Verify persistence at the next planned host reboot.
- Confirm `192.168.1.254` is outside the router DHCP pool.
