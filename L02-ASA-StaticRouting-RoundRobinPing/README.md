# CAF L02: ASA Static Routing + ACL

> **Extend the ASA from L01 into a routed edge: static routes to remote WAN subnets, an ACL in place, and end-to-end reachability proven from every node.**

## Skills

> `Cisco ASA` • `Static Routing` • `Extended ACLs` • `Route Verification` • `Connectivity Testing` • `EVE-NG`

---

## Topology

![Network topology](LAB-TOPOLOGY/NETWORK-TOPOLOGY.png)

---

## Design intent

- Security zones:  `Inside` (security-level 100), `Outside` (security-level 0)
- ASA reaches remote WAN subnets through a single next-hop on Outside
- LAN is directly connected, so it needs no route
- Reachability is verified from the LAN host, the WAN host and the ASA itself

| Network         | Type           | Via                    |
|-----------------|----------------|------------------------|
| `10.1.1.0/24`   | Connected      | Inside                 |
| `203.10.1.0/24` | Connected      | Outside                |
| `170.1.1.0/24`  | Static `[1/0]` | `203.10.1.1` / Outside |
| `160.1.1.0/24`  | Static `[1/0]` | `203.10.1.1` / Outside |

---

## What I built

1. **Static routes** to `170.1.1.0/24` and `160.1.1.0/24` via `203.10.1.1`
2. **Extended ACL** `101` (`permit ip any any`) as a baseline policy
3. **Round-robin ping** between LAN, WAN and ASA, all successful

---

## Verification

| Check            | Command                 | Result                                           |
|------------------|-------------------------|--------------------------------------------------|
| Routing table    | `show route`            | 2 connected + 2 static entries                   |
| ACL matching     | `show access-list`      | `access-list 101` line 1, `hitcnt=7`             |
| Reachability     | `ping` from LAN/WAN/ASA | 0% loss on all paths                             |

**LAN host**
![LAN ping](LAB-TOPOLOGY/LAN-Ping.png)

**WAN host**
![WAN ping](LAB-TOPOLOGY/WAN-ping.png)

**ASA: ping**
![ASA ping](LAB-TOPOLOGY/ASA-ping.png)

**ASA: routing table + ACL**
![ASA route and ACL](LAB-TOPOLOGY/ASA-Routing-ACL.png)

---

## Takeaway

Routing and policy were verified on the ASA itself, not just by ping success. The routing table confirms the path and the ACL hit counter confirms live traffic matching the rule.

**Next:** L03, dynamic routing on the ASA
