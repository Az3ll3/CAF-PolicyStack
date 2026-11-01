# CAF L01:  ASA Initialization

>**Bring up a production-style ASA in EVE-NG: named security zones, correct addressing, and proven LAN/WAN reachability.**

## Skills

> `ACL Initialization` • `Standard ACLs` • `interface configs` • `Wildcard Masks` • `Traffic Filtering` • `ACL Configuration` • `Cisco IOS Verification`

---

## Topology

| **ASA CLI** | **LAN Host** |
| --- | --- |
| ![LAN ping tests](LAN-ping.png) | ![ASA ping tests](ASA-ping.png) |

---

## Design intent

- WAN is treated as untrusted (`security-level 0`)
- LAN is treated as trusted (`security-level 100`)
- LAN hosts use the ASA Inside interface as their default gateway
- Test hosts exist on **both** sides so ICMP can be proven, not guessed
- Addressing is shown in the topology diagram and in the ASA config snippet

---

## What I built

1. **Lab deployment**: ASA, WAN gateway, WAN test PC, and three LAN hosts in EVE-NG
2. **ASA initialization**:  interfaces enabled
3. **Zone identity**: `nameif Outside` / `nameif Inside` so later policy has a real security model to attach to
4. **Security levels**: 100 (Inside) vs 0 (Outside). This is the ASA’s default trust model before any ACL work
5. **Host addressing**: static IPv4 on all test nodes; LAN default gateway points at the firewall

This lab stops at **initialization and reachability**. Routing, NAT, and ACLs are out of scope on purpose.

---

## Takeaway

Validated traffic filtering through connectivity tests and ACL verification commands such as `show access-lists`.

---
