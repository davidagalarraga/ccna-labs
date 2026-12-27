# Lab 2: Two offices with OSPF and NAT

A main office and a branch office share routes through OSPF and reach the internet through one public IP. Three routers form a triangle, so traffic reroutes by itself when a link fails.

**Built in:** Cisco Packet Tracer 9.0.1, with four 2911 routers, two 2960 switches, four PCs and one server

![Topology](topology.png)

## Design

| Network | Subnet | Addresses |
|---|---|---|
| Main office | 192.168.10.0/24 | R1 is .1, PCs use DHCP |
| Branch office | 192.168.20.0/24 | R2 is .1, PCs use DHCP |
| R1 to R2 | 10.0.12.0/30 | R1 is .1, R2 is .2 |
| R1 to R3 | 10.0.13.0/30 | R1 is .1, R3 is .2 |
| R2 to R3 | 10.0.23.0/30 | R2 is .1, R3 is .2 |
| R3 to ISP | 203.0.113.0/30 | ISP is .1, R3 is .2 |
| Internet server | 198.51.100.0/24 | ISP is .1, server is .10 |

## What I configured

- Single-area OSPF on R1, R2 and R3, with passive interfaces facing the PCs
- A DHCP pool for each office on its own router
- A static default route on R3, shared with R1 and R2 through OSPF
- PAT on R3, so both offices share 203.0.113.2
- No routes to either office on the ISP router, so replies only get back because of NAT

## Tests

| Test | Result |
|---|---|
| R1, R2 and R3 each have two OSPF neighbors in FULL state | Pass |
| PC0 (main office) reaches PC2 (branch office) | Pass |
| PC0 and PC2 both reach the internet server | Pass |
| Traffic reroutes through R3 when the R1 to R2 link goes down | Pass |
| The direct path returns when the link comes back up | Pass |

## Link failure

I shut down G0/1 on R1, which is the direct link to the branch office. OSPF moved the route to R3 without any changes from me.

| | Link up | Link down |
|---|---|---|
| Route to 192.168.20.0 | `[110/2] via 10.0.12.2` | `[110/3] via 10.0.13.2` |
| Path from PC0 to PC2 | R1, R2 | R1, R3, R2 |

Trace with the link up:

```
C:\>tracert 192.168.20.11
  1   0 ms   0 ms   0 ms   192.168.10.1
  2   0 ms   0 ms   0 ms   10.0.12.2
  3   0 ms   0 ms   0 ms   192.168.20.11
```

Trace with the link down:

```
C:\>tracert 192.168.20.11
  1   0 ms   0 ms   0 ms   192.168.10.1
  2   0 ms   0 ms   0 ms   10.0.13.2
  3   0 ms   0 ms   0 ms   10.0.23.1
  4   0 ms   0 ms   1 ms   192.168.20.11
```

## NAT

R3's table after a branch PC pings the server. The private address becomes R3's public one, and the numbers after the colon keep each conversation separate.

```
R3#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.2:5     192.168.20.11:5    198.51.100.10:5    198.51.100.10:5
icmp 203.0.113.2:6     192.168.20.11:6    198.51.100.10:6    198.51.100.10:6
icmp 203.0.113.2:7     192.168.20.11:7    198.51.100.10:7    198.51.100.10:7
icmp 203.0.113.2:8     192.168.20.11:8    198.51.100.10:8    198.51.100.10:8
```

## Troubleshooting

- **The ISP link was in OSPF.** 203.0.113.0/30 showed up as an OSPF route on R1, which meant R3 was running OSPF toward the provider. Removing that `network` line on R3 fixed it, and the offices stayed online through the default route.

## Files

- [R1.txt](R1.txt), [R2.txt](R2.txt), [R3.txt](R3.txt), [ISP.txt](ISP.txt): running configs, with serial numbers removed
