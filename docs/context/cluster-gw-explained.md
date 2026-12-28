# cluster-gw explained

An educational walkthrough of how the `cluster-gw` LXC was built and why. This is a companion to the formal implementation record.

This explains what we built on the Proxmox VE 9.2.25 host `globalstarving`: `cluster-gw`, the gateway that connects an isolated K3s network to the internet while keeping it walled off from the home LAN. It walks each step in order: what the command did, why the design needs it, and how we checked it. The design is described in [[plans/base-layer]].

## The network, in one picture

Two bridges exist on the host:

- `vmbr0` — the home LAN, `192.168.1.0/24`, router at `192.168.1.1`. The PVE host sits here at `192.168.1.146`.
- `vmbr1` — a new, isolated bridge with **no host IP**. This is the K3s zone, `10.10.10.0/24`.

`cluster-gw` is **dual-homed**: it has one foot in each network.

- `eth0` on `vmbr0` = `192.168.1.253` (LAN side)
- `eth1` on `vmbr1` = `10.10.10.1` (zone side)

Because the host has no address on `vmbr1`, it cannot route for that network and is not in the traffic path. Only `cluster-gw` bridges the two. That makes the whole zone detachable: remove `cluster-gw` and `vmbr1`, and the LAN is untouched.

The target behaviour: a machine in `10.10.10.0/24` can reach the **internet** (through `cluster-gw`) but cannot reach the **home LAN**, the router, or the PVE host. Isolated from the LAN, not from the internet.

## Key concepts first

**Unprivileged LXC.** An LXC is a Linux container: it shares the host's kernel instead of booting its own, like a VM would. *Unprivileged* means root inside the container is **not** root on the host. The container's UID 0 is mapped to a harmless high UID (e.g. 100000) on the host, so a breakout gains nothing. The trade-off is that the kernel blocks some privileged operations inside the container. That is exactly why this box was a risk (see step 3).

**IP forwarding.** By default a Linux host drops any packet whose destination is not itself. `net.ipv4.ip_forward=1` flips it into a router: it accepts a packet arriving on one interface and passes it out another. Without this, `cluster-gw` would receive zone packets and throw them away.

**NAT / masquerade.** A packet from `10.10.10.100` carries that address as its source. If `cluster-gw` forwarded it to the internet unchanged, the reply would be sent back to `10.10.10.100`, an address the public internet cannot route. *Masquerade* rewrites the source to `cluster-gw`'s own LAN address (`192.168.1.253`), remembers the mapping, and rewrites replies back on the way in. This is how a private zone shares one real address to reach the internet, the same trick a home router does.

## Step 1 — An empty bridge on the host

We created `vmbr1` with `bridge-ports none`: a virtual switch with no physical NIC attached and no IP for the host. It only connects the guests plugged into it.

**Why:** the zone must be its own L2 segment with no path to the LAN at the switch level, and the host must stay out of it. An empty, host-IP-less bridge gives exactly that.

**Verified:** `vmbr1` appears in the interface list; the host's `ip_forward` is still `0`; no new iptables rules appeared. The host was not turned into a router and its firewall was not touched.

## Step 2 — Create the container

`pct create 601` built the LXC from the Debian 13 template: unprivileged, 1 core, 256 MB RAM, 4 GB root disk, the two NICs described above, `onboot=1`, startup order `1`. Both NICs have the Proxmox per-guest firewall disabled (`firewall=0`).

**Why these choices:**
- **Unprivileged** for least privilege (see concept above).
- **Small** because this box only routes and resolves names; it stores nothing, so no VirtioFS shares are attached.
- **`onboot=1`, order 1** so the gateway comes up first after a host reboot, before anything that depends on it.
- **`firewall=0`** so Proxmox's own per-NIC firewall does not silently filter packets. All filtering lives in one place we control: nftables inside the container (step 5). One ruleset, no hidden second layer.

## Step 3 — Prove forwarding and nftables work in an unprivileged LXC

This was the project's biggest unknown. An unprivileged container shares the host kernel and has reduced capabilities, so it was genuinely uncertain whether it could enable IP forwarding and load an nftables ruleset at all. If it couldn't, the fallback was a full VM.

We tested it directly: `sysctl -w net.ipv4.ip_forward=1` succeeded, and nftables was usable inside the container.

**Result:** it works, and it works **without** the `nesting=1` container feature, so we left that off. That keeps the container at the minimum privilege it needs. The fallback-to-VM path was not required.

## Step 4 — Make forwarding persistent, drop IPv6

`sysctl -w` only lasts until reboot. We wrote `/etc/sysctl.d/99-cluster-gw.conf` with:

- `net.ipv4.ip_forward=1`
- `net.ipv6.conf.all.disable_ipv6=1`
- `net.ipv6.conf.default.disable_ipv6=1`

**Why:** forwarding must survive reboots, or the gateway stops routing after any restart. IPv6 is disabled because the zone is IPv4-only; leaving IPv6 on would create a second, unfiltered path that our ruleset does not cover. Turning it off removes that whole surface.

**Verified:** confirmed at step 7 after a reboot.

## Step 5 — The nftables firewall and NAT

We wrote `/etc/nftables.conf` and enabled the `nftables` systemd service so the ruleset loads on boot. Three parts:

**`input` chain, policy `drop`.** Governs traffic addressed *to `cluster-gw` itself*. Default is to drop everything; it only accepts:
- established/related (replies to connections the box started),
- loopback,
- DNS and ICMP echo (ping) **arriving on `eth1`** (the zone side).

So zone machines can use `cluster-gw` for DNS and can ping it, but nothing on the LAN can log into or probe it. The gateway exposes almost no surface.

**`forward` chain, policy `drop`.** Governs traffic passing *through* the box. Default drop; it accepts:
- established/related,
- traffic from `eth1` → `eth0`, **except** when the destination is a private range: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10`, `169.254.0.0/16`, which are dropped.

This is the heart of "internet yes, LAN no." The filter is on **destination IP**, not interface. Traffic to the LAN and traffic to the internet both leave through `eth0`, so you cannot tell them apart by interface alone. But LAN and router addresses are private; internet addresses are public. Drop the private destinations and accept the rest, and the zone reaches `1.1.1.1` while `192.168.1.x` is refused. The extra ranges (`100.64.0.0/10` carrier-grade NAT, `169.254.0.0/16` link-local) close side doors.

**`nat` table, postrouting masquerade for `10.10.10.0/24` leaving `eth0`.** As packets from the zone exit toward the LAN/internet, their source address is rewritten to `cluster-gw`'s `eth0` address. Without this, replies could never find their way back to a `10.10.10.x` host (see the NAT concept above).

Together: the forward chain decides *whether* a packet may pass; masquerade makes the allowed ones actually routable on the far side.

## Step 6 — dnsmasq for DNS

We installed dnsmasq and configured `/etc/dnsmasq.conf` to:

- `interface=eth1`, `bind-interfaces` — listen **only** on the zone side.
- `no-resolv` — ignore the container's own `/etc/resolv.conf`.
- forward to upstream `1.1.1.1` and `1.0.0.1`.
- `local=/internal/`, `domain=internal` — be authoritative for the `.internal` domain.
- static A records: `cluster-gw.internal` = `10.10.10.1`, `mgmt.internal` = `10.10.10.5`.

Then enabled the service.

**Why bind only to `eth1`:** the resolver should serve the zone and nothing else. If it listened on `eth0`, it would offer DNS to the whole home LAN, which is not its job and widens the attack surface. `bind-interfaces` makes dnsmasq attach to that one interface rather than the wildcard address.

**Why `no-resolv` and an explicit upstream:** `/etc/resolv.conf` inside a container is often whatever Proxmox injected (possibly a LAN resolver). Reading it could make `cluster-gw` depend on a LAN nameserver the zone is not supposed to touch, or create a loop. Pinning upstream to `1.1.1.1`/`1.0.0.1` makes name resolution deterministic and independent of the LAN.

**Why authoritative for `.internal`:** `.internal` is reserved for private use, so these names never leak to the public internet. The zone gets stable internal names (`cluster-gw.internal`, `mgmt.internal`) resolved locally, while everything else is forwarded upstream.

## Step 7 — Reboot and prove persistence

We rebooted the container and confirmed `ip_forward=1` and the full nftables ruleset were both still in place.

**Why it matters:** a gateway that loses its routing or firewall on reboot is useless for a cluster meant to come back by itself after a host restart. This proves steps 4 and 5 persist, not just hold until the next reboot.

## Step 8 — Acceptance test: the real goal

We created a throwaway test LXC on `vmbr1` at `10.10.10.100`, with gateway and DNS both set to `10.10.10.1` (`cluster-gw`). From it:

- `ping 1.1.1.1` **worked** → internet reachable through NAT.
- public DNS **resolved** → dnsmasq forwarding works.
- `cluster-gw.internal` **resolved to `10.10.10.1`** → the authoritative internal zone works.
- `ping 192.168.1.1` (router), `192.168.1.146` (PVE host), `192.168.1.147` (a LAN container) → **all 100% packet loss** → LAN isolation confirmed.

Then we destroyed the test LXC.

**Why this is the proof that counts:** it exercises the design end to end from a client's point of view. Internet and internal DNS succeed; every private LAN destination fails. That is the exact line the forward chain draws in step 5. The test box was disposable, so nothing was left behind in the zone.

## What we ended up with

`cluster-gw` (VMID 601) is a minimal, unprivileged, IPv4-only container that:
- routes the `10.10.10.0/24` zone to the internet with source NAT,
- blocks the zone from the LAN, router, and host by filtering on destination IP,
- serves and resolves names for the zone without exposing DNS to the LAN,
- and survives reboots.

The host itself was barely touched: one empty bridge, no forwarding, no host firewall changes. The zone is a clean, detachable unit.
