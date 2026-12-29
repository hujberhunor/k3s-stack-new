# 005: Cluster access model and the single ingress crossing point

- **Date:** 2026-12-28
- **Status:** Accepted
- **Related:** [[decisions/003-cluster-gw-nat-placement]], [[plans/base-layer]], [[plans/cluster]]

## Context

The K3s zone is an isolated segment on `vmbr1` (`10.10.10.0/24`). The Proxmox
host has no address there, and `cluster-gw` is the only path in or out
([[decisions/003-cluster-gw-nat-placement]]). Phase 1c adds the `mgmt` control
LXC. Before building it, the project needed to settle who reaches the cluster
and how, because that shapes what `mgmt` and `cluster-gw` must allow.

Three questions came up:

1. How do operators (admins) reach the cluster to build and run it?
2. Do developers or other users get direct Kubernetes API access?
3. If a service or the API is ever published, where does the inbound traffic
   cross the zone boundary, and does that break the zone's independence?

Constraints from the plans:

- The zone must stay **detachable** as a unit: delete `cluster-gw` and `vmbr1`
  and the host and LAN are unchanged ([[plans/base-layer]] section 2). This is a
  clean-boundary property, not a physical air-gap. The cluster runs on
  `globalstarving` hardware and bridges.
- The host stays untouched ([[plans/base-layer]] Decision 1).
- External access is a later-phase item in both plans
  ([[plans/cluster]] section 5, [[plans/base-layer]] section 10). Any published
  service must not overlap the existing homelab reverse proxies.
- `mgmt` holds every zone secret (PVE token, node SSH private key, kubeconfig,
  later the Flux PAT) and is the most valuable target
  ([[plans/base-layer]] section 11).

## Decision

Separate access into two planes and name one crossing point.

1. **Operator plane (admins): `mgmt` SSH.** Admins operate the cluster over SSH
   to `mgmt` on its LAN leg only, key-only. This is all-or-nothing by nature:
   anyone with `mgmt` access holds every zone secret. The admin's public key is
   a build parameter, so a different operator (or a team) supplies their own
   keys; keys are not hardcoded. Team access is granted by adding public keys to
   that parameter and re-running the playbook, so access is declared in Git and
   survives a rebuild. A key added by hand on `mgmt` is a volatile override and
   is lost on the next rebuild.

2. **Ingress crossing point: a single Git-managed rule on `cluster-gw`.** If any
   service is ever published, the inbound traffic crosses the zone boundary at
   `cluster-gw` only, as an explicit Git-managed DNAT to the cluster's own
   Traefik ingress. No second reverse proxy is added. Traefik and ServiceLB are
   already the cluster's ingress; a separate proxy (for example a new
   nginx-proxy-manager) would duplicate them. This matches the reserved item in
   [[plans/base-layer]] section 10.

3. **Independence means detachable, not air-gapped.** All ingress, like the
   existing egress, crosses the single `cluster-gw` boundary. One declared
   inbound rule does not break detachability: removing `cluster-gw` and `vmbr1`
   still removes the whole zone.

**Deferred (open):** whether developers or users get any external access, and of
what kind. This is a later-phase decision and is not resolved here. The design
keeps the option open without forcing the choice. The candidates discussed are
in "Alternatives considered". Regardless of the choice, admins operate via
`mgmt` SSH and the API control plane is not required to leave the zone.

## Alternatives considered

The deferred user-access fork, with the options weighed in discussion:

| Option | Benefits | Drawbacks | Status |
|---|---|---|---|
| **A — No external access.** Zone sealed. Admins operate via `mgmt`. Developers deliver by Git commit; Flux reconciles. Nobody outside reaches the API or services. | Most independent and simplest; pure GitOps delivery; smallest attack surface; honest scope for a reproducibility thesis. | Nothing in the cluster is reachable by anyone but an admin on `mgmt`. | Candidate, deferred |
| **B — Publish services only.** One Git-managed DNAT on `cluster-gw` forwards an HTTP port to Traefik. No API exposure, no user kubeconfigs. Developers see URLs, not `kubectl`. | Same risk category as the existing homelab web apps; one app behind the cluster's own ingress; independence intact (one declared rule). | Widens the surface by one port to Traefik; needs TLS and hostname routing in Traefik. | Candidate, deferred |
| **C — Publish the Kubernetes API.** DNAT port `6443` to a server node; developers get scoped kubeconfigs (RBAC, per namespace). | Full `kubectl` access for users; per-namespace, per-verb restriction via RBAC. | Largest attack surface (the control plane is reachable); long-lived user credentials to issue and revoke; reachability needs a network path that must not route through the admin-only `mgmt`. | Candidate, deferred, least preferred |

Alternatives for the crossing point and operator plane (decided above):

| Option | Benefits | Drawbacks | Why not chosen |
|---|---|---|---|
| Publish through the existing homelab nginx-proxy-manager (LXC 102) | Reuses an edge that already terminates TLS | Ties the zone to a LAN-side box; weakens the detachable-zone property; a second proxy in front of Traefik duplicates the cluster's own ingress | Breaks independence and duplicates Kubernetes' ingress |
| A second reverse proxy inside the zone, in front of Traefik | Familiar reverse-proxy model | Reinvents what Traefik and ServiceLB already do | Redundant |
| Give users `mgmt` SSH for `kubectl` | One access path | `mgmt` holds every zone secret; SSH there is full operator access, not a scoped user plane | Wrong plane for restricted users |

## Rationale

- **Author's stated reasoning:** the cluster should stay independent of
  `globalstarving`, which is why `cluster-gw` exists. A second
  nginx-proxy-manager for the cluster would reinvent what Kubernetes already
  does. The author is undecided on whether users or developers should have API
  access and prefers not to commit now. The author also noted that framing the
  platform as "services, not users" (publish web apps, no direct API) avoids the
  user-credential problem.
- **Agent assessment:** independence in this project means a detachable
  boundary, not a physical air-gap, because the cluster runs on the host's
  hardware and bridges. Any inbound traffic must cross `vmbr1` and sit on
  `globalstarving`; the design question is only where the single crossing point
  is and whether it stays Git-managed and revocable. `cluster-gw` is already
  that point for egress, so a narrow, declared ingress rule there is consistent
  and does not reduce detachability. Routing ingress through the cluster's own
  Traefik avoids a redundant proxy. Keeping the user-access fork open costs
  nothing in the base layer and avoids foreclosing a later choice. Publishing
  the API (option C) carries the largest surface and a credential-management
  burden, and the pure GitOps delivery model (option A) can remove the need for
  user API access entirely.

## Consequences

- Benefits:
  - Operators have one clear door (`mgmt` SSH), with keys declared in Git and a
    customer or team able to supply their own.
  - The zone keeps one crossing point for all ingress, Git-managed and
    revocable, so detachability holds.
  - No duplicate reverse proxy: the cluster's own Traefik is the ingress.
  - The hardest problem (public API plus user RBAC plus credential sprawl) is
    neither built nor foreclosed.
- Trade-offs / limitations:
  - "Independent" is detachable, not air-gapped. The cluster depends on
    `globalstarving` hardware and bridges, and any published service adds an
    inbound dependency from the LAN at `cluster-gw`.
  - `mgmt` SSH is all-or-nothing: there is no finer operator tier. Anyone whose
    key is added gets full cluster and scoped-host access.
  - The user-access question stays open; it must be decided before any user
    (as opposed to admin) can reach the cluster.
- Follow-up work:
  - Decide the deferred fork (A, B, or C) in a later phase and record it, with a
    network path that does not route through the admin-only `mgmt`.
  - Implement the operator-key parameter in the `mgmt` Ansible role (Phase 1c).
  - If a service is published, add the single `cluster-gw` DNAT to Traefik as a
    Git-managed rule (reserved in [[plans/base-layer]] section 10).

Additional note:
What if we point the vpn inside, so the vpn users (currently run by the globalstarving) can access the vmbr1 or the published services. 
We can say that the vpn that we use is "not necessary" and a necessity because im not in the same network as the cluster. 
In a company envireent the users should be in the same network (even with vpn) as the cluster. So it is basically only issue for us. 

OR we can create a new vpn that works only for this vmbr1. For example the gw or a new lxc runs a wireguard that only points under the vmbr1 and then all of our problem is solved. 
The users have to use that vpn and the admins can use the "mgmt" vpn that has access to the hipervisors too. 
