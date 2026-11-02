# CAF L03: ASA DMZ, OSPF & Least-Privilege ACLs

>**Three-server DMZ behind a Cisco ASA, OSPF to the upstream router, and per-host ICMP policy. Built and verified in EVE-NG.**

**Skills:** `Cisco ASA` · `DMZ design` · `802.1Q subinterfaces` · `OSPF` · `Extended ACLs` · `Least privilege` · `EVE-NG`

---

## Topology

![Network design](evidence/01-network-design.png)

---

## Design intent

- Each web server sits in its own VLAN and subinterface, so a compromised server can't reach its neighbours.
- All DMZ subinterfaces share security level 50, so inter-DMZ traffic is blocked by default.
- Routing is dynamic (OSPF) between the ASA and the WAN router instead of static routes.
- Access is granted per host and per flow. Everything else is denied.

---

## Configs

Step-by-step build commands (interfaces, DMZ switch, OSPF, ACL): [configs.md](configs.md)

## What I built

### 1. DMZ segmentation

ASA trunk (eth2) to the DMZ switch, three 802.1Q subinterfaces, one VLAN per web server.

![ASA DMZ interfaces](evidence/02-asa-dmz-interfaces.png)
![DMZ switch trunk](evidence/03-dmz-switch-trunk.png)

---

### 2. OSPF through the firewall

OSPF adjacency between the ASA and WAN-Internet, advertising the DMZ and inside networks.

![OSPF adjacency](evidence/04-ospf-adjacency.png)

**Troubleshooting:** The adjacency wouldn't form. The ASA's outside ACL was silently dropping OSPF hellos (IP protocol 89). Adding an explicit permit for OSPF to the ACL brought the neighbor to FULL. The firewall had been doing its job, so the fix was a deliberate exception, not a disabled policy.

---

### 3. Least-privilege ACLs

One ACL entry per host and per flow:

| Source | Loopback0 | Loopback1 |
| -------- | ----------- | ----------- |
| Web1 | Allow | Deny |
| Web2 | Deny | Allow |
| Web3 | Allow | Allow |

All other traffic is implicitly denied.

![ACL policy proof](evidence/05-acl-policy-proof.png)

Hit counters confirm the rules are matching live traffic:

![ACL hit counts](evidence/06-acl-hitcounts.png)

---

## Takeaway

A firewall's default-deny behavior is a feature. The right move when something breaks is a precise, minimal exception, not removing the control. This lab covers that loop: segment, route, restrict, then prove it with evidence.

---

## Files

- `configs.md`: sanitized running configs
- `evidence/`: CLI proof for every claim above
- `L03-DMZ-OSPF-ACL.unl`: EVE-NG lab file
