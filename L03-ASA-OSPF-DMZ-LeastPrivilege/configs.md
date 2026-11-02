# Build

## 1. ASA interfaces and DMZ subinterfaces

```bash

int eth 0
 nameif INSIDE
 security-level 100
 ip add 10.1.1.2 255.255.255.0
int eth 1
 nameif OUTSIDE
 security-level 0
 ip add 203.10.1.2 255.255.255.0
int eth 2
 no shutdown
int eth 2.10
 vlan 10
 nameif WEB1
 security-level 50
 ip add 10.10.1.2 255.255.255.0

! Ethernet2.20 / WEB2 / 10.10.2.2 and Ethernet2.30 / WEB3 / 10.10.3.2 follow the same pattern
```

## 2. DMZ switch

```bash
vlan 10
 name WEB1

! vlan 20 WEB2, vlan 30 WEB3, vlan 99 NATIVE

int Eth 0/0
 sw tr en do
 sw tr na vl 99
 sw tr al vl 10,20,30
 sw mode tr
int eth 0/1
 sw mo ac
 sw ac vlan 10

! Et0/2 -> vlan 20, Et0/3 -> vlan 30
```

## 3. OSPF

```bash
! ASA
router ospf 3
 net 203.10.1.0 255.255.255.0 ar 0
 net 10.1.1.0 255.255.255.0 ar 0
 net 10.10.1.0 255.255.255.0 ar 0
 net 10.10.2.0 255.255.255.0 ar 0
 net 10.10.3.0 255.255.255.0 ar 0

! WAN-INTERNET
router ospf 3
 netw 203.10.1.0 0.0.0.255 area 0
 netw 22.2.2.0 0.0.0.255 area 0
 net 33.3.3.0 0.0.0.255 area 0
```

## 4. Access policy

```bash
access-list OUTSIDE_IN extended permit ospf any any
access-list OUTSIDE_IN extended permit icmp 203.10.1.0 255.255.255.0 10.1.1.0 255.255.255.0
access-list OUTSIDE_IN extended permit icmp host 22.2.2.2 host 10.10.1.1
access-list OUTSIDE_IN extended permit icmp host 33.3.3.3 host 10.10.2.1
access-list OUTSIDE_IN extended permit icmp host 22.2.2.2 host 10.10.3.1
access-list OUTSIDE_IN extended permit icmp host 33.3.3.3 host 10.10.3.1
access-group OUTSIDE_IN in interface OUTSIDE
```

| Source | Loopback0 (22.2.2.2) | Loopback1 (33.3.3.3) |
| -------- | ----------- | ----------- |
| Web1 | permit | deny |
| Web2 | deny | permit |
| Web3 | permit | permit |
