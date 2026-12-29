# Base-layer Ansible

Stage 1 of the K3s base layer: create and configure the base-layer LXCs on the
Proxmox host from the laptop. See the base-layer plan in `docs/plans/base-layer.md`.

Stage 1 runs against the PVE host over SSH as `root`. The playbooks call
`pct create`, `pct push`, and `pct exec` on the host, so they need no in-container
SSH and no scoped API token. That matches base-layer Decision 4 and the fact that
`cluster-gw` has no sshd (section 7).

## Layout

```
inventory.ini              # the PVE host (edit ansible_host for your host)
group_vars/all.yml         # shared values: template, bridges, subnet, DNS
site.yml                   # run the whole base layer in order (gw, then mgmt)
cluster-gw.yml             # play: create + configure cluster-gw (VMID 601)
mgmt.yml                   # play: create + configure mgmt (VMID 602)
roles/cluster_gw/
  tasks/main.yml           # create LXC, push config, enable services
  handlers/main.yml        # apply sysctl, reload nftables, restart dnsmasq
  files/99-cluster-gw.conf # sysctl: ip_forward on, IPv6 off
  files/nftables.conf      # NAT + LAN-isolation ruleset
  templates/dnsmasq.conf.j2
roles/mgmt/
  tasks/main.yml           # create LXC, authorize operator keys, key-only sshd
  handlers/main.yml        # restart ssh
```

One playbook per guest, plus `site.yml` to run them in build order
(`cluster-gw` -> `mgmt`, base-layer section 9). Add a new guest by adding its
playbook and role, then importing it in `site.yml`.

## What it does

It reproduces, step for step, the manual build proven on 2026-12-28:

1. Create the unprivileged LXC 601 if absent (two NICs, onboot, startup order 1,
   no VirtioFS shares). It is a routing box; it stores no data.
2. Start it.
3. Push `/etc/sysctl.d/99-cluster-gw.conf` and apply it (forwarding on, IPv6 off).
4. Push `/etc/nftables.conf` and enable the `nftables` service.
5. Install and configure `dnsmasq`, bound to `eth1` only, upstream Cloudflare,
   authoritative for `.internal`.

Every in-container change runs through `pct exec 601 -- ...` on the host. The
tasks are idempotent; a second run reports no change.

`mgmt` (VMID 602) follows the same pattern (`roles/mgmt`):

1. Create the unprivileged LXC 602 if absent (two NICs, resolver `10.10.10.1`,
   search `internal`, onboot, startup order 2).
2. Start it.
3. Push the operator keys (`mgmt_operator_keys`) to root's `authorized_keys`.
4. Push an sshd drop-in with `PasswordAuthentication no` and restart `ssh`.

## Run

The whole base layer, in order:

```bash
ansible-playbook -i inventory.ini site.yml
```

One guest only:

```bash
ansible-playbook -i inventory.ini cluster-gw.yml
```

Needs no collections: the tasks use `command`, `copy`, and `template`, so a
plain Ansible install works.

## Not covered here

- Scoped PVE API token, Debian 13 VM template, and the K3s node VMs (OpenTofu,
  stage 2).
- The `mgmt` nftables input policy and the control-path tooling (OpenTofu,
  Ansible, kubectl, flux) on `mgmt`. Not built yet.
- The Phase 1b acceptance test (throwaway box on `vmbr1`). Run it by hand; it is
  a check, not part of the build.

## Verify status

Written from the hand-verified builds. NOT yet run end-to-end from a clean state
through Ansible. Before relying on it for the thesis measurement, prove it:
destroy LXC 601 and 602, run `site.yml`, then repeat the Phase 1b and 1c checks.
