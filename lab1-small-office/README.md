# Lab 1: Small office network

A small office where Staff and Guest share the same switches but stay separated. One router handles traffic between VLANs, hands out IP addresses, and blocks Guest from Staff and the network gear.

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

## What broke and how I fixed it

**DHCP exclusions covered everything.** I typed a subnet mask after `ip dhcp excluded-address`, but the command takes a first and last address. The router read it as a range up to 255.255.255.0, so both pools were excluded. I removed those lines and excluded only .1 to .10 in each subnet.

**The ACL did nothing.** I applied it to empty subinterfaces (G0/1.1 and G0/1.2) instead of the real Guest one (G0/1.20). A ping from Guest to Staff still went through, and `show access-lists` had no matches. Moving it to G0/1.20 fixed it. I also added a second deny rule, because the first version only covered Staff and not Management.

**Guest could reach the switches without going through the router.** I had given each switch an IP in VLANs 10 and 20. Guest could open an SSH login on 192.168.20.2 directly, and the router's ACL never saw that traffic. I removed those interfaces, so the switches only have an IP in VLAN 99.

## What I would improve

- Guest can still reach the SSH login on R1 through its own gateway address. An `access-class` on the VTY lines would limit logins to Staff.
- The console ports have no password.
- Unused switch ports are still on. They should be shut down.

## Files

- [R1.txt](R1.txt), [S1.txt](S1.txt), [S2.txt](S2.txt): running configs, with password hashes and the router serial number removed
