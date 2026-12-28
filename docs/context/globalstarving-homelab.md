# Context — globalstarving homelab

Every agent reads this file at the start. It gives the physical environment of
the `globalstarving` Proxmox host. It does not give service details, project
plans, or build procedures.

**Accuracy rule:** The live Proxmox host is the source of truth. Verify every
value against the live host before you rely on it. Write IP addresses, paths,
VMIDs, ports, and state only from current host output.

**Verified against the live host:** 2026-12-28.

## How to work here

1. Default to read-only. Change the host, guests, network, or storage only when
   the owner asks.
2. Treat the values below as a snapshot. Check the live host when the task needs
   a current value.
3. When facts conflict, trust this order:
   1. Live Proxmox configuration and current command output.
   2. The repository configuration and inventory.
   3. This context file.
   4. Older notes.

## Proxmox host

- Hostname: `globalstarving`. The term **PVE** means this host.
- Platform: Proxmox VE 9.2.25. Kernel `7.0.14-26-pve`.
- CPU: Intel Core i5-8400. 4 cores.
- RAM: 16 GiB (15 GiB usable). This is a hard cap. One memory slot is faulty,
  so the board cannot hold more.
- Integrated Intel GPU. It is passed through to the media LXC.

## Storage

The host keeps persistent data. Guests must not keep the only copy of
application data on their root disk.

| Mount | Device | Size | Role |
|---|---|---|---|
| `/mnt/nvme-store` | `pve-nvme-store` LV (NVMe) | 98 GiB, 10% used | Configuration and fast data, such as databases. |
| `/mnt/data-store` | `sdc` | 1.8 TiB, 73% used, 474 GiB free | Bulk data, media, and backups. |
| `/mnt/data-store-1tb` | `sda` | 931 GiB | Extra bulk storage. |
| `/mnt/scratch` | `sdd` | 298 GiB | Scratch space. |
| `local-lvm` (thin `data`) | NVMe LVM-thin | 320 GiB, 25% used | Guest root disks. VG `pve`. |
| `local` | `/var/lib/vz` | 40 GiB | ISOs, templates, backups. |

`sdb` (233 GiB) is present but not mounted.

`/mnt/data-store` is 73% full. Watch free space before you place large data
there.

## Network

- `vmbr0` is the main LAN bridge. Subnet `192.168.1.0/24`. Gateway
  `192.168.1.1`. It connects to a consumer router.
- Host management address: `192.168.1.146/24` on `vmbr0`.
- `vmbr1` is a second bridge. It exists and is up, with no host IP. It is not
  on the LAN.
- The router is a SOHO box. The whole `192.168.1.0/24` is one flat pool. DHCP
  and static addresses share it, with no reservation list. Do not trust the
  guest config as the full picture. Before you assign a static address, scan
  the live subnet for free addresses. See the used addresses below, then scan.

### Used LAN addresses (`192.168.1.0/24`)

| Address | Guest | Assignment |
|---|---|---|
| `.1` | router gateway | — |
| `.146` | PVE host (`vmbr0`) | static |
| `.147` | wireguard (LXC 122) | static |
| `.148` | minecraft (LXC 130) | static |
| `.149` | vaultwarden (LXC 901) | static |
| `.201` | homarr (LXC 103) | static |
| `.214` | nginx-proxy-manager (LXC 102) | static |
| `.214` | NPM-old (LXC 104, stopped) | static, duplicate of 102 |
| `.245` | kaneo (LXC 204) | static |

DHCP guests, live addresses from the 2026-12-28 scan: tailscale (100) at
`.209`, pirate-ship (101) at `.210`, nextcloud (205) at `.221`. These can
change on the next lease. docker-template-v3 (9001) is stopped and did not
answer.

Note: LXC 102 and the stopped LXC 104 both claim `192.168.1.214`. No live clash
while 104 is stopped. Do not start 104 without changing its address.

### Live address scan (2026-12-28)

These 16 addresses answered an `arp-scan` of `192.168.1.0/24`. This is a
snapshot, not a lease list. A device that was off did not answer.

| Address | Owner |
|---|---|
| `.1` | router (Sagemcom) |
| `.64` | other LAN device (SDMC) |
| `.74` | other LAN device (D-Link) |
| `.90` | other LAN device (Whirlpool appliance) |
| `.124` | other LAN device (randomized MAC) |
| `.127` | other LAN device (LG) |
| `.147` | wireguard (122) |
| `.148` | minecraft (130) |
| `.149` | vaultwarden (901) |
| `.197` | other LAN device |
| `.201` | homarr (103) |
| `.209` | tailscale (100) |
| `.210` | pirate-ship (101) |
| `.214` | nginx-proxy-manager (102) |
| `.221` | nextcloud (205) |
| `.245` | kaneo (204) |

Proxmox guests use MAC prefix `bc:24:11:`.

### Find a free address

The config list is not complete. A DHCP lease can hold any address in the
pool. Scan the live subnet before you pick a static address.

Run from the PVE host:

```bash
apt-get install -y arp-scan        # if not present
arp-scan --interface=vmbr0 192.168.1.0/24
```

Or test one address before you use it (no reply across several tries suggests
free, but is not proof):

```bash
arping -I vmbr0 -c 3 192.168.1.160
```

Pick a static address only after a scan. A quiet address can still hold a DHCP
lease, so prefer an address outside the pool if the router lets you shrink it.

Check the live router and firewall before you assume filtering. PVE per-guest
firewall bridges (`fwbr*`) are active on several guests.

## Used VMIDs and addresses

New guests must avoid these VMIDs and the addresses in the network section.

| VMID | Name | Type | State |
|---:|---|---|---|
| 100 | `tailscale` | LXC | running |
| 101 | `pirate-ship` | LXC | running |
| 102 | `nginx-proxy-manager` | LXC | running |
| 103 | `homarr` | LXC | running |
| 104 | `NPM-old` | LXC | stopped |
| 122 | `wireguard` | LXC | running |
| 130 | `minecraft` | LXC | running |
| 204 | `kaneo` | LXC | running |
| 205 | `nextcloud` | LXC | running |
| 250 | `k3s-1` | VM | stopped |
| 901 | `vaultwarden` | LXC | running |
| 9001 | `docker-template-v3` | LXC | stopped |

Public ports in use: TCP `25565` (Minecraft) and UDP `51820` (WireGuard).
Verify current router port-forwarding before you change exposure.

The inventory above is from the live host on 2026-12-28. Refresh it with
`pct list` and `qm list`.

## k3s-1 VM (250)

- Debian 13 VM. Currently stopped.
- 4 cores, 4096 MB RAM, 32 GiB boot disk (`local-lvm:vm-250-disk-0`).
- Has a cloud-init drive. NIC is on `vmbr0`.
