# Lab 1: Small office network

A small office where Staff and Guest share the same switches but stay separated. One router handles traffic between VLANs, hands out IP addresses, and blocks Guest from Staff and the switch management network.

**Built in:** Cisco Packet Tracer 9.0.1, with one 2911 router, two 2960 switches and six PCs

![Topology](topology.png)

## Design

| VLAN | Name | Subnet | Gateway | Members |
|---|---|---|---|---|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 | PC0, PC1, PC3, PC4 |
| 20 | Guest | 192.168.20.0/24 | 192.168.20.1 | PC2, PC5 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | S1 (.2), S2 (.3) |

## What I configured

- VLANs and access ports on both switches
- 802.1Q trunks that carry only VLANs 10, 20 and 99
- Router-on-a-stick with one subinterface per VLAN
- DHCP pools for Staff and Guest, with .1 to .10 reserved
- A management IP on each switch in VLAN 99
- SSH version 2 with local login, and Telnet turned off
- An extended ACL that blocks Guest from Staff and Management

## Tests

| From | To | Expected | Result |
|---|---|---|---|
| Guest PC (PC2) | Its gateway, 192.168.20.1 | Works | Pass |
| Guest PC (PC2) | Staff PC, 192.168.10.11 | Blocked | Pass |
| Guest PC (PC2) | Switch management IPs, 192.168.99.2 and .3 | Blocked | Pass |
| Guest PC (PC2) | DHCP renewal with the ACL on | Works | Pass |
| Guest PC (PC2) | Telnet to R1 | Refused | Pass |
| Staff PC (PC4) | Staff PCs, 192.168.10.12 and .13 | Works | Pass |
| Staff PC (PC4) | S1 management IP, 192.168.99.2 | Works | Pass |
| Staff PC (PC4) | SSH to S1 | Login prompt | Pass |

The match counts on R1 after the Guest tests show the ACL doing the blocking:

```
R1#show access-lists
Extended IP access list Block-guest
    10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 (4 match(es))
    15 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255 (8 match(es))
    20 permit ip any any (9 match(es))
```

## Troubleshooting

- **The DHCP exclusions covered both pools.** I had used a subnet mask in `ip dhcp excluded-address`, where the command expects an end address. I changed it to exclude only .1 to .10.
- **Guest could still reach Staff.** `show access-lists` had zero matches, which showed the ACL was on the wrong subinterface. I moved it to G0/1.20 and added a rule for Management.
- **Guest could reach the switches without crossing the router.** Both switches had extra IPs in VLANs 10 and 20. I removed them, so the switches only answer in VLAN 99.

## Files

- [R1.txt](R1.txt), [S1.txt](S1.txt), [S2.txt](S2.txt): running configs, with password hashes and the router serial number removed
