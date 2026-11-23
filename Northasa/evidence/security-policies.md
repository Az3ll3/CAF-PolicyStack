# Security Policy & Architecture Guide

**Project:** Active/Active ASA Edge for a 150-User Enterprise  
**Design:** Dual-Lane High Availability, Multi-Context Firewalls, Micro-Segmentation, and Switchport Hardening

---

## Architecture Overview

Rules sit where the traffic can be seen. Traffic moving between internal departments never traverses the firewall, so the Layer 3 distribution switches (`DSW01` / `DSW02`) enforce east-west policy via SVI ACLs. Traffic heading to the WAN, entering from the WAN, or crossing into the DMZ passes through the Active/Active Cisco ASA pair (`FW-ASA01` / `FW-ASA02`).

| Network Tier | Role | Implementation |
| :--- | :--- | :--- |
| **Internet (WAN)** | Untrusted external network | Dual ISP links with anti-spoofing filters (`ACL-ISP-IN`) |
| **Edge Routers (`EDGE-RTR01/02`)** | Dual-homed WAN gateway | VRRP pair (`VIP: 203.0.113.1`), IP SLA monitoring (5s probe, `-30` priority drop) |
| **Firewalls (`FW-ASA01/02`)** | Perimeter and DMZ enforcement | Cisco ASA pair in Active/Active mode split into two contexts (`CTX-DSW01`, `CTX-DSW02`) |
| **DMZ (`VLAN 300`)** | Public-facing services | Isolated segment hosting `DMZ-WEB` (`172.16.10.10`) and `DMZ-DNS` (`172.16.10.11`) |
| **Distribution (`DSW01/02`)** | Core routing and east-west ACLs | Layer 3 switches aligned per lane with synchronized SVI ACLs and VRRP |
| **Departments & Wi-Fi** | Segmented user/server VLANs | Finance (10), HR (20), IT (30), Sales (40), Servers (50), Voice (60), Printers (70), MGMT (80), APs (85), Guest (90), Corp Wi-Fi (100), BYOD (110) |

---

## Policy Summary & Verification Proof

| Security Control | Enforced By | Verification Proof |
| :--- | :--- | :--- |
| Finance and HR can access only their own application server | SVI ACLs on `DSW01` / `DSW02` | Configured (`test 11`) |
| Guests and BYOD get Internet access and zero internal reachability | SVI ACLs + ASA `ACL-INSIDE-IN` | Configured (`test 10`) |
| Printers, IP phones, and APs only answer; they never initiate flows | SVI ACLs + ASA | Configured |
| Internet can reach only the public web and DNS servers | ASA `ACL-OUTSIDE-IN` (`CTX-DSW01`) | ACL hit counts (`www: 4`, `deny: 15`) |
| A compromised DMZ server cannot pivot into the corporate LAN | ASA `ACL-DMZ-IN` (`CTX-DSW01`) | `17` deny hits; `packet-tracer` drop |
| The only traffic the DMZ may send inside is Syslog | ASA `ACL-DMZ-IN` | `1` syslog permit hit (`UDP/514`) |
| IT traffic to the B2B partner always exits from one approved IP | Twice NAT on `CTX-DSW02` | NAT `translate` / `untranslate` counters |
| Service continues if one ISP link or firewall unit fails | VRRP + IP SLA, ASA Active/Active failover | Failover state and ping validation |
| All unpermitted traffic is dropped and logged | Explicit `deny ... log` at the end of every ACL | Deny counters and central Syslog |

---

## Access Control Matrix

*Read across from **Source VLAN** to **Destination**:*

| From | Own App Server | IT / MGMT / Other Staff VLANs | Printers (`VLAN 70`) | Internet | Public Website (DMZ) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Finance (`10`)** | Only `SRV-FIN01` (`443`) | No | Yes (`9100`) | Yes, via ASA | Yes, web (`80/443`) |
| **HR (`20`)** | Only `SRV-HR01` (`443`) | No | Yes (`9100`) | Yes, via ASA | Yes, web (`80/443`) |
| **IT (`30`)** | Admin (`SSH/HTTPS/RDP`) | MGMT: `SSH/HTTPS/ICMP`; WLC: `SSH/HTTPS` | `HTTP/9100/ICMP` | Yes, via ASA | Yes, web and `SSH` |
| **Sales (`40`)** | No | No | Yes (`9100`) | Yes, via ASA | Yes, web (`80/443`) |
| **Corp Wi-Fi (`100`)** | No | No | Yes (`9100`) | Yes, via ASA | Yes, web (`80/443`) |
| **Guest (`90`), BYOD (`110`)** | No | No | No | Web and DNS only | No |
| **Servers (`50`)** | Replies only | Replies, Syslog out (`UDP/514`) | No | `HTTPS` and `DNS` only | No |
| **Printers, Voice, APs** | No | Replies / Syslog only | No | No | No |
| **MGMT (`80`)** | Yes | Yes, full | Yes | Yes, via ASA | *See Note 1* |

---

## 1. East-West Segmentation (Distribution Switch SVI ACLs)

Identical inbound ACLs run on the VLAN interfaces (SVIs) of both `DSW01` and `DSW02` so policy does not shift during a VRRP gateway failover. Every list follows the same order: permit DHCP, permit DNS to the internal server, permit ICMP to its own gateway, permit required business services, deny and log all other `10.10.0.0/16` traffic, then permit remaining traffic toward the ASA.

* **Finance (`VLAN 10`) & HR (`VLAN 20`):**
  * `ACL-V10-IN`: `permit tcp` to `SRV-FIN01` (`10.10.50.10` eq `443`); `tcp 9100` to printers (`10.10.70.0/24`); `deny 10.10.0.0/16 log`; `permit any` (to ASA).
  * `ACL-V20-IN`: Identical structure scoped to `SRV-HR01` (`10.10.50.11`).
* **IT Administration (`VLAN 30`):**
  * `ACL-V30-IN`: Permits `ICMP` to servers, printers, MGMT, and WLC; `SSH (22)` and `HTTPS (443)` to MGMT (`10.10.80.0/24`); `SSH`, `HTTPS`, and `RDP (3389)` to servers; `SSH` and `HTTPS` to WLC (`10.10.85.10`); `HTTP (80)` and `9100` to printers; `SSH` to the ASA transit subnet. All other internal traffic is denied and logged.
* **Sales (`VLAN 40`) & Corporate Wi-Fi (`VLAN 100`):**
  * `ACL-V40-IN` / `ACL-V100-IN`: `permit tcp 9100` to `10.10.70.0/24`; `deny 10.10.0.0/16 log`; `permit any`.
* **Servers (`VLAN 50`):**
  * `ACL-V50-IN`: `permit tcp any 10.10.0.0/16 established` (replies only); `udp 514` (Syslog) to `10.10.80.10`; DNS and DHCP server replies; `deny 10.10.0.0/16 log`; outbound `HTTPS (443)` and `DNS` to the Internet for updates.
* **Printers (`VLAN 70`), Voice (`VLAN 60`), & Access Points (`VLAN 85`):**
  * `ACL-V70-IN`: Established TCP replies and `echo-reply` to IT; deny and log rest.
  * `ACL-V60-IN`: DHCP and gateway ping only; deny and log rest.
  * `ACL-V85-IN`: Syslog to `10.10.80.10` and replies; deny and log rest.
* **Management (`VLAN 80`):**
  * `ACL-V80-IN`: DHCP, gateway ping, then `permit ip any`. Covers switch management IPs (`10.10.80.21–24`) and `SRV-LOG01` (`10.10.80.10`).
* **Guest Wi-Fi (`VLAN 90`) & BYOD (`VLAN 110`):**
  * `ACL-V90-IN` / `ACL-V110-IN`: `deny 10.10.0.0/16` and `172.16.0.0/12 log`; `permit any`. DHCP hands out external DNS (`8.8.8.8`, `1.1.1.1`) with 1-hour leases so guests never query internal DNS.

---

## 2. Perimeter & DMZ Enforcement (Cisco ASA Contexts)

Traffic leaving the LAN passes through the firewall context assigned to its lane:

* **Lane 1 (`CTX-DSW01` on `FW-ASA01`):** Sales, Voice, Printers, Wi-Fi, and DMZ interfaces.

* **Lane 2 (`CTX-DSW02` on `FW-ASA02`):** Finance, HR, IT, Servers, and Management.

### Inside Interface (`ACL-INSIDE-IN`)

* Permits IT (`10.10.30.0/24`) `SSH` to DMZ servers.
* Permits staff `HTTP/HTTPS` to `DMZ-WEB` (`172.16.10.10`), followed by `deny ip any OBJ-NET-DMZ log`.
* Permits staff `TCP 80/443` and `ICMP echo` outbound; restricts Guest/BYOD to `TCP 80/443` and `UDP 53`; restricts Servers to `TCP 443` and `UDP 53`; permits MGMT outbound (`permit ip`); ends with `deny ip any any log`.

### DMZ Containment (`ACL-DMZ-IN`)

* **On `CTX-DSW01`:** Permits `DMZ-DNS` (`UDP/TCP 53` outbound), `DMZ-WEB` (`TCP 443` outbound), and `UDP 514` (Syslog) from both servers to `SRV-LOG01` (`10.10.80.10`). Blocks all other traffic with `deny ip 172.16.10.0/24 10.10.0.0/16 log` and `deny ip any any log`.

* **On `CTX-DSW02`:** Single `deny ip any any log` (owns no DMZ interfaces).

### Outside Ingress & Anti-Spoofing (`ACL-OUTSIDE-IN` & `ACL-ISP-IN`)

* **ASA Outside (`ACL-OUTSIDE-IN` on `CTX-DSW01`):** Permits `TCP 80/443` to `172.16.10.10` and `UDP/TCP 53` to `172.16.10.11` (rules reference the real private DMZ IPs, not the mapped public NAT IPs), followed by `deny ip any any log`. On `CTX-DSW02`, denies and logs all inbound WAN traffic.

* **Edge Routers (`ACL-ISP-IN`):** Applied inbound on each router's ISP interface to drop bogon and RFC1918 spoofed sources (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `127.0.0.0/8`) before traffic reaches the ASA pair.

---

## 3. Address Translation (NAT)

| Rule Type | Context | Technical Configuration |
| :--- | :--- | :--- |
| **Static NAT** | `CTX-DSW01` | Maps `DMZ-WEB` (`172.16.10.10` <-> `203.0.113.10`) and `DMZ-DNS` (`172.16.10.11` <-> `203.0.113.11`). |
| **Dynamic PAT** | Both | Translates Lane 1 staff outbound to `203.0.113.4` and Lane 2 staff outbound to `203.0.113.6`. |
| **Twice NAT (B2B Partner)** | `CTX-DSW02` | Translates IT (`10.10.30.0/24`) to `203.0.113.12` only when destination is partner IP `198.51.100.1`. |
| **Twice NAT (Hairpin Web)** | Both | Rewrites internal requests for `203.0.113.10` to `172.16.10.10`. Lane 2 sources are also SNATed to `172.16.10.3` so return traffic routes back through `CTX-DSW02`. |

---

## 4. Deep Packet Inspection (MPF)

* **HTTP Inspection (`PM-HTTP-STRICT`):** Applied on outside interfaces; drops connections on HTTP protocol violations or disallowed methods (`CONNECT`, `TRACE`, `PUT`, `DELETE`). Enforces `1,000` total connections, `50` max connections per client, `20` half-open connections per client, and a 30-minute idle timeout.

* **DNS & ICMP Inspection (`PM-DNS-STRICT`):** Enforces `max-length 512`, `dns-guard`, `protocol-enforcement`, and `nat-rewrite`, alongside global stateful `icmp` and `icmp error` inspection across both contexts.

---

## 5. High Availability & Layer 2 Security Controls

### High Availability

* **Active/Active ASA Failover:** Failover group 1 prefers `FW-ASA01` (`CTX-DSW01`), group 2 prefers `FW-ASA02` (`CTX-DSW02`) with preemption enabled. `FOLINK` (`192.168.255.0/30`) carries heartbeats/config sync; `STLINK` (`192.168.255.4/30`) replicates connection state.

* **Aligned Dual-Lane Topology:** STP root, VRRP master, transit VLAN (`900`/`901`), and active ASA context are aligned per lane so a single-device failure affects only one lane. `Po1` carries inter-lane traffic only.

* **WAN Failover:** `EDGE-RTR01` (priority `110`) and `EDGE-RTR02` (priority `100`) share VIP `203.0.113.1`; IP SLA probes every 5 seconds and decrements priority by `30` on failure.
* **Redundant Access Uplinks:** LACP port-channels (`Po11–Po14` and `Po21–Po24`) dual-home every access switch to both distribution switches.

### Switchport & Management Hardening

* **Port Security:** Sticky MAC learning, max `2` MACs on user ports (`violation restrict`), max `1` on server/printer ports, and `violation shutdown` on DMZ server ports.

* **BPDU Guard & PortFast:** Enabled on all host access ports.

* **DHCP Snooping & DAI:** Snooping enabled with trusted uplinks and a `15 pps` rate limit on host ports; Dynamic ARP Inspection enabled on DHCP-based VLANs only.

* **VLAN & Trunk Hygiene:** `vtp mode transparent` on all switches; unused ports shut down and assigned to dummy `VLAN 999`; native `VLAN 999` on all trunks; explicit `switchport trunk allowed vlan` pruning on every bundle.

* **Control Plane & Logging:** Telnet disabled; `SSHv2` restricted to IT (`10.10.30.0/24`) and MGMT (`10.10.80.0/24`); informational Syslog sent from all switches and ASA contexts to `SRV-LOG01` (`10.10.80.10`).
