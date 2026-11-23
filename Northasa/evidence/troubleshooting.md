# Troubleshooting Log

**Project:** Active/Active ASA Edge for a 150-User Enterprise  
**Scope:** Layer 2/3 Switching, VRRP, Multi-Context ASA Failover, NAT, and MPF Inspection

These are the rules I ended up working by:

* **Prove the packet arrives before debugging policy.** A rule can be perfect and still never be evaluated.

* **Walk hop by hop, host toward firewall.** Next-hop ping, trunk table, VRRP state, route, then a capture on both sides of the ASA.

* **A counter at zero is a symptom, not a verdict.** Decide whether traffic never arrived, arrived and did not match, or was never meant to match.

* **Check which unit is active before reading counters.** A context's standby copy never sees traffic.

* **Do not weaken a control to make a test pass.** If a test tool fails against a strict policy, fix the test.

---

## Summary

| # | Problem | Layer | Root Cause | Output That Exposed It |
| :--- | :--- | :--- | :--- | :--- |
| **1** | LAN to Internet dead, ASA looked perfect | Switching | DSW ports facing the ASA were configured as access ports; the ASA sends tagged `802.1Q` | `0 packets` in capture; `Et0/0` missing from trunk table |
| **2** | Lane 2 transit unreachable | VLAN / Trunk | VLAN 901 not in the VLAN database or on `Po1` | `Allowed and active: 900` only; `VI901` stuck in `Init` |
| **3** | Lane 2 had no valid exit | Routing | `DSW02` default route pointed at lane 1 (`AD 250`) | `show ip route` showed `10.10.254.4`, distance `250` |
| **4** | `CTX-DSW02` NAT counters all zero | Operations | Read standby copy, and lane-2 path was down (entries 2 and 3) | Prompt showed `ASA01/CTX-DSW02`; ping `10.10.255.4` failed |
| **5** | Zero counters with different meanings | Verification | No traffic, inbound-only traffic, by design, or wrong unit | `untranslate` hits up while `translate` hits stayed `0` |
| **6** | VPCS web test: one connect, then timeouts | Test Tool | Raw VPCS payload dropped by HTTP inspection | Connect `ttl=63` once, `SendData` timeout; `drop 1` on HTTP inspect |
| **7** | Voice VLAN missing on IT-SRV bundles | Trunk Pruning | VLAN 60 absent from `Po12` / `Po22` allowed lists | `Po12` showed `30,50,80` instead of `30,50,60,80` |

---

## Detailed Log

### 1. LAN to Internet dead while the ASA looked perfect

* **Symptom:** LAN hosts could not reach `198.51.100.1`. Traffic inside the LAN worked, traffic on the WAN side worked, and the Internet could already reach the DMZ servers (static NAT showed `untranslate` hits). Only LAN to WAN failed. (WAN to LAN is supposed to fail: `ACL-OUTSIDE-IN` publishes only the DMZ web and DNS servers.)

* **What I checked, in order:**
  * Reviewed the ASA policy. `ACL-INSIDE-IN` permits ICMP for staff networks, PAT exists for the inside, and both routes exist. Nothing wrong on paper.
  * Ran `packet-tracer` from a Sales host (`10.10.40.50`). The firewall returned `Result: ALLOW` across route lookup, ACL, NAT (`203.0.113.4`), and ICMP inspection.
  * Captured on both sides of `CTX-DSW01` (`CAP-IN` and `CAP-OUT`) while pinging `198.51.100.1` from `SALES-PC01`. Both returned **`0 packet captured`**.
  * Tested the next hop from `DSW01`: `ping 10.10.254.4` returned `0 percent (0/5)` even though `show ip route 0.0.0.0` pointed to `10.10.254.4`.
  * Checked `show interfaces trunk` (`Et0/0` was not listed) and `show run interface e0/0`.

* **What made it click:** `packet-tracer` said allow while the capture on the inside interface showed zero packets, meaning the ASA never received the traffic. `show run interface e0/0` confirmed it was configured as an access port.

* **Cause:** The DSW ports facing the firewall were configured as access ports in VLAN 900. The ASA sends VLAN 900 and 901 as tagged `802.1Q` frames on its subinterfaces. An access port discards tagged frames, while the link still showed `connected` and the ASA context showed `up/up`.
* **Fix (applied to both `DSW01` and `DSW02`):**

  ```ios
  interface Ethernet0/0
   description TO-FW-ASA0x eth3 (trunk: VLAN 900 901)
   no switchport access vlan
   no spanning-tree bpduguard enable
   switchport trunk encapsulation dot1q
   switchport mode trunk
   switchport trunk native vlan 999
   switchport trunk allowed vlan 900,901
   spanning-tree portfast trunk
   no shutdown
  ```

* **Verification:** `ping 10.10.254.4` succeeded and `Et0/0` appeared in the trunk table. NAT counters on `CTX-DSW01` then moved: Manual 1 `translate 14 / untranslate 17`, Auto 4 (inside PAT) `translate 22`.

* **Lesson:** I spent days on the most complicated device because it was the one I understood least. The fault was a switchport. Find where the packet stops before touching policy.

---

### 2. VLAN 901 did not exist, so lane 2 transit stayed down

* **Symptom:** After the trunk fix, `DSW02` still could not reach its firewall context (`ping 10.10.255.4` returned `0/5`).

* **Evidence:**
  * `show interfaces trunk` on `DSW02` showed `Et0/0` allowed `900-901`, but `Vlans allowed and active: 900`.
  * `Po1` allowed `10,20,...,110,900` (missing `901`).
  * `show vrrp brief` showed `VI901` stuck in `Init` with master `0.0.0.0`.

* **Cause:** VLAN 901 was never created in the local VLAN database, and it was missing from the `Po1` allowed list so the two distribution switches could not carry lane 2 transit between each other.

* **Fix (both DSWs):**

  ```ios
  vlan 901
   name TRANSIT-DSW02
  !
  interface Port-channel1
   switchport trunk allowed vlan add 901
  ```

* **Lesson:** Allowed is not active. Always read the `allowed and active` line.

---

### 3. DSW02 default route pointed at lane 1

* **Evidence:** `show ip route 0.0.0.0` on `DSW02` showed a static route with distance `250` pointing to `10.10.254.4` (`CTX-DSW01`, lane 1).

* **Cause:** A floating static route (`AD 250`) pointed at the lane 1 context. `DSW02` owns lane 2, so its exit must be `CTX-DSW02` at `10.10.255.4`.

* **Fix:**

  ```ios
  no ip route 0.0.0.0 0.0.0.0 10.10.254.4 250
  ip route 0.0.0.0 0.0.0.0 10.10.255.4
  ```

* **Lesson:** Check the default route on every switch and confirm it points at its own lane's context (`show run | include ip route`).

---

### 4. CTX-DSW02 NAT counters stayed at zero

* **Symptom:** `CTX-DSW01` had live hits (Manual 1: `14/17`, Auto 1: `untranslate 4`, Auto 4: `translate 22`), while every line on `CTX-DSW02` showed `translate_hits = 0` and `untranslate_hits = 0`.

* **Cause:** Two issues stacked: I was reading the prompt on `ASA01/CTX-DSW02` (where `CTX-DSW02` is the **standby** copy; it is active on `FW-ASA02`), and the lane-2 path was down prior to fixes 2 and 3.

* **Resolution:** Confirmed context ownership via `show failover` in the system context, fixed entries 2 and 3, generated traffic from lane-2 hosts (`FIN-PC01`, `IT-PC01`), and verified live counters on `FW-ASA02`.

---

### 5. Zero counters: four different meanings

| Counter at Zero | What It Meant | Action |
| :--- | :--- | :--- |
| Everything at `0` right after clear or first look | No traffic generated yet | Generate traffic, then re-read |
| `Auto 1 / Auto 2`: `translate 0`, `untranslate 4` and `9` | Expected. DMZ servers only answer; sessions start from the Internet, so only `untranslate` rises | Document as inbound static NAT hits |
| `Manual 1` and `Auto 4` at `0` while `Auto 1` and `2` had hits | Internet-to-DMZ worked, but no LAN traffic reached the ASA (the clue for entry 1) | Investigate the LAN path |
| `Auto 3` (DMZ dynamic PAT) at `0` | By design. `ACL-DMZ-IN` blocks DMZ-initiated traffic before NAT, apart from static mappings | Leave it. Do not add a permit just to move a counter |
| `CTX-DSW02` all zero | Standby unit read, and lane-2 path down | See entry 4 |

---

### 6. VPCS web test connects once, then times out

* **Evidence:** Running `ping 203.0.113.10 -3 -p 80` from `TST-WAN01` returned `Connect 80@203.0.113.10 seq=1 ttl=63` once, followed by `SendData` and `Connect` timeouts.

* **What it proves:** The initial connect with `ttl=63` passed through the ASA to `DMZ-WEB` and incremented `untranslate_hits` on the static NAT rule, confirming NAT, routing, and `ACL-OUTSIDE-IN` work.

* **Probable cause:** VPCS sends a raw payload rather than a valid HTTP request. `PM-HTTP-STRICT` enforces `protocol-violation action drop-connection`, tearing down the flow at the first data packet (`HTTP inspect` logged `packet 16, drop 1`), and retries reuse the same source port against the stale connection.

* **Verification commands:** `show logging | include 415`, `show asp drop`, `show conn | include 172.16.10.10`.

* **Decision:** Kept strict HTTP inspection intact. A strict policy dropping malformed payloads is the intended behavior; use a Linux node with `curl` for real HTTP tests.

---

### 7. Voice VLAN missing on the IT-SRV bundles

* **Evidence:** Found during pre-deployment audit: `show interfaces trunk` on `DSW01` showed `Po12` carrying `30,50,80` instead of `30,50,60,80`.

* **Cause and fix:** VLAN 60 was missing from the allowed list on both ends of the bundles (`DSW01 Po12`, `DSW02 Po22`, and `ASW-IT-SRV Po12/Po22`). Added `switchport trunk allowed vlan add 60` across all four interfaces.

---

## Behaviours That Looked Like Faults But Are By Design

* **WAN to LAN fails:** `ACL-OUTSIDE-IN` permits only TCP `80/443` to `DMZ-WEB` and DNS (`53`) to `DMZ-DNS`, then denies and logs everything else.

* **Plain ICMP ping to `203.0.113.10` fails:** Only TCP `80/443` is permitted to the web server; test with a TCP connection.

* **After ISP failover test, ping `198.51.100.5` instead of `.1`:** `TST-WAN` (`.1`) sits behind the shut-down link; the second ISP handoff is `.5`.

* **`Auto NAT` line 3 stays at zero:** `ACL-DMZ-IN` blocks uninitiated DMZ outbound flows before NAT.

---

## Diagnostic Order I Now Use

*Stop at the first step that fails:*

| Step | Device | Command | What It Verifies |
| :--- | :--- | :--- | :--- |
| **1** | Host | `show ip` / `ping <default-gateway>` | Local L2 connectivity and DHCP lease |
| **2** | DSW | `show vrrp brief` | Whether this switch is VRRP master for the VLAN |
| **3** | DSW | `ping <ASA-inside-address>` | L3 reachability to the firewall transit interface |
| **4** | DSW | `show interfaces trunk` | Whether the uplink is trunking and the VLAN is active |
| **5** | DSW | `show ip route 0.0.0.0` | Right lane and right ASA context next hop |
| **6** | ASA (System) | `show failover` | Which physical unit owns the active context |
| **7** | ASA (Context) | `show interface ip brief` / `show route` | Interface state and routing table inside the context |
| **8** | ASA (Context) | `packet-tracer input <if> ...` | Simulated ACL, NAT, and inspection decision |
| **9** | ASA (Context) | `capture CAP-IN` / `capture CAP-OUT` | Whether packets actually arrive and leave |
| **10** | ASA (Context) | `show nat detail` / `show xlate` / `show asp drop` | Live translations and hardware/inspection drops |
