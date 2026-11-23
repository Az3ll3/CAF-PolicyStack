# CAF Capstone: Active/Active ASA Edge for a 150-User Enterprise

> **Dual-ISP edge, two-lane L3 campus, and a Cisco ASA pair running Active/Active through two security contexts, with a DMZ, NAT, and per-door ACLs. Built and verified in EVE-NG.**

**Skills:** `Cisco ASA` · `Active/Active failover` · `Security contexts` · `Twice NAT` · `Static NAT / PAT` · `DMZ design` · `MPF inspection` · `VRRP + IP SLA` · `MSTP` `Etherchannel` `Traffic engineering` · `LACP` · `DHCP relay` · `DHCP snooping / DAI` · `Port security` · `link optimization` · `EVE-NG`

---

## Topology

![Network design](network-design/network-design.png)

Fictional 150-user company: wired and Wi-Fi, two ISP links, a firewall pair, and a DMZ publishing a web and a DNS server.

---

## Design intent

- **No idle firewall.** Two contexts, one per lane. CTX-DSW01 is active on FW-ASA01, CTX-DSW02 is active on FW-ASA02. If a box dies, the survivor carries both.
- **Two lanes, aligned end to end.** For each lane, the STP root, the VRRP master, the transit VLAN (900 / 901) and the firewall context are all on the same side. User traffic never crosses Po1 on its way out until unless one is dead.
- **Policy lives where the traffic is seen.** VLAN-to-VLAN rules are SVI ACLs on the DSWs. The ASA only sees Internet, DMZ and published-service traffic.
- **The DMZ can't become a doorway.** A compromised DMZ host can reach DNS, HTTPS updates and syslog, and nothing inside LAN.
- **The edge survives an ISP loss.** Each edge router tracks its ISP with IP SLA and drops its VRRP priority by 30 on failure, so the firewall never needs to know which ISP is live.
- **Default deny everywhere**, with every deny logged so each block becomes evidence.

---

## What I built

### 1. Two-lane L2/L3 campus

LACP bundles to both DSWs from every access switch, one MST instance per lane, VRRP master aligned with the STP root, trunk pruning, native VLAN 999, DHCP relay on every SVI.

**VRRP masters.** DSW01 is master for the lane-1 VLANs and DSW02 for the lane-2 VLANs, so each lane has one gateway.

![VRRP masters](evidence/img/p01-vrrp-brief.png)

**MST roots.** DSW01 is root for MST 0-1 (lane 1) and DSW02 is root for MST 2 (lane 2), matching the VRRP masters.

![MST roots](evidence/img/p02-mst-root.png)

**MST on the access layer.** Each access switch forwards on its home uplink and keeps the other as a blocked alternate, so every lane has one active path to the ASA pair.

![MST on ASW](evidence/img/p03-mst-on-access-layer.png)

### 2. Dual-ISP edge

EDGE-RTR01 (prio 110) and EDGE-RTR02 (prio 100) share VIP 203.0.113.1. IP SLA tracking drops the master's priority on ISP failure.

**Before failover.** EDGE-RTR01 is VRRP master with its ISP track up, and EDGE-RTR02 is backup.

![Before VRRP failover](evidence/img/p04-before-failover.png)

**After ISP1 loss.** The SLA probe fails, EDGE-RTR01's priority drops by 30, and EDGE-RTR02 becomes master.

![VRRP failover on ISP loss](evidence/img/p05-failover.png)

### 3. Active/Active ASA with contexts

Failover groups 1 and 2 (preempt), FOLINK for heartbeat and config, STLINK for connection state. The inside trunk carries VLAN 900 and 901. Outside and DMZ ports are shared through `mac-address auto`.

**Failover state.** Group 1 is active on FW-ASA01 and group 2 on FW-ASA02, so neither firewall is idle.

![show failover](evidence/img/p06-active-active-ASA.png)

**Security contexts.** The system context lists the admin context, CTX-DSW01 and CTX-DSW02 with their allocated interfaces.

![show context](evidence/img/p07-security-context.png)

### 4. NAT

Static NAT publishes DMZ-WEB (.10) and DMZ-DNS (.11). Dynamic PAT per context (.4 / .6). Twice NAT sends IT-to-partner traffic out as .12, and rewrites lane-2 users' source when they reach the DMZ so the servers can reply directly.

**NAT rules with live hit counts.** Static NAT, twice NAT and PAT lines all show hits after real traffic, so each rule is matched as i designed it to be.

![show nat detail](evidence/img/p13-nat-detail.png)

**Active translations.** Lane-1 users appear as .4, lane-2 users as .6, and IT toward the partner as .12.

![show xlate](evidence/img/p14-xlate.png)

### 5. ACLs and deep inspection

One ACL per door (outside, DMZ, inside) on the ASA, plus per-VLAN ACLs on the DSWs. MPF drops abusive HTTP methods and caps connections to the web server. Strict DNS inspection on both contexts.

**Inbound to the web server: allowed.** `packet-tracer` from the Internet to the published address passes NAT, the outside ACL and inspection, and ends in `allow`.

![packet-tracer ALLOW](evidence/img/p08-packet-tracer-allow.png)

**DMZ to inside: dropped.** `packet-tracer` from DMZ-WEB toward an inside host is stopped by the explicit deny in `ACL-DMZ-IN`.

![packet-tracer DROP](evidence/img/p09-packet-tracer-drop.png)

### 6. DMZ

SW-DMZ01 hosts DMZ-WEB and DMZ-DNS behind both firewalls. The public address reaches the web server from the Internet, and DMZ to inside is denied and logged.

**Outside door.** Only web traffic to the DMZ web server and DNS to the DMZ DNS server are permitted, and everything else is denied and counted.

![ACL-OUTSIDE-IN hit counts](evidence/img/p10-dmz-outside-door.png)

**Containment.** DMZ-initiated traffic toward the LAN is denied (hit counts on the deny line), and the only exception is syslog to SRV-LOG01.

![ACL-DMZ-IN hit counts](evidence/img/p11-dmz-containment.png)

**HTTP inspection.** The policy on the outside interface inspects traffic to the web server, drops protocol-violating requests and enforces per-client connection limits.

![MPF HTTP inspection](evidence/img/p12-mpf-http.png)

**Syslog exception.** `packet-tracer` from DMZ-WEB to SRV-LOG01 on UDP 514 passes the DMZ ACL and ends in `allow`. Together with the drop above, this shows DMZ-to-LAN is denied everywhere except logging.

![packet-tracer syslog allow](evidence/img/p15-dmz-syslog-allow.png)

---

## Security policy

The full rule set, the business reason for each rule, and a screenshot proving each one are in [`Security-policies.md`](evidence/security-policies.md).

| Policy | Enforced by |
| --- | --- |
| Finance / HR reach only their own app server on 443 | SVI ACL |
| Guest and BYOD get Internet only, internal and DMZ denied | SVI ACL + ASA |
| Printers, voice, APs: reply only, no Internet | SVI ACL + ASA |
| Internet reaches only DMZ-WEB (80/443) and DMZ-DNS (53) | CTX-DSW01 |
| DMZ to inside denied, syslog only | CTX-DSW01 |
| IT to partner leaves as 203.0.113.12 | CTX-DSW02 twice NAT |

---

## Honest limits

- The ISP side is simulated by test hosts, so the SLA probes the ISP handoff instead of 8.8.8.8. In production it should probe a far target.
- One DHCP server (production runs two). Wi-Fi is simulated at the switch port, no WLC.
- Multiple-context mode has no threat detection, no dynamic routing and no VPN on the ASA, and each firewall must be able to carry both lanes alone.

---

## Takeaway

- **Redundancy is per context** The failover group is the unit of failover. Splitting traffic into two contexts is what lets both ASAs forward at once, and it requires each unit to be sized for the full load.

- **A lane is a unit of failure.** STP root, VRRP master, transit VLAN and firewall context must agree on the same side. If any one of them differs, traffic crosses Po1 and the lane boundary stops meaning anything.

- **Enforcement follows visibility.** The ASA never sees VLAN-to-VLAN traffic, so internal policy lives in SVI ACLs and must be identical on both distribution switches. The ASA covers only the LAN edge, the DMZ and the Internet.

- **Shared interfaces need care.** Both contexts use the same outside and DMZ ports, so `mac-address auto` separates their traffic. Rewriting lane-2 source addresses to the DMZ interface keeps replies returning through the context that owns the flow.

- **A counter is evidence only when traffic caused it.** Each rule in this lab was proven with generated traffic and hit counts. A rule with zero hits is unverified, or intentionally unreachable.

- **The cost of the design:** multiple-context mode removes threat detection, dynamic routing and VPN on the ASA.

Problems i faced and solved during the build are documented in [`Troubleshooting.md`](evidence/troubleshooting.md).

## Files

```text
CAF-Enterprise/
├─ README.md
├─ Topology.eve
├─ network-design/
│   └─ network-design.png
└─ evidence/
    ├─ Security-policies.md   (rules + demonstration)
    └─ img/           (screenshots referenced above)        
    └─ Troubleshooting.md      (problems and solutions)
```
