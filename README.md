# Network Architecture: Three-Site Company Network

Design, configuration and testing of a company network with offices in **Lisbon, Porto and Faro**, built in Cisco Packet Tracer. It covers VLANs, redundant switching with STP, VLSM addressing, static and dynamic (RIPv2) routing, DHCP and HTTP.

Developed by **José Romeiro** and **Rúben Lopes Fonseca** for the *Fundamentals of Computer Networks* course at ISCTE-IUL.

## Contents

- [Files](#files)
- [Highlights](#highlights)
- [Topology](#topology)
- [Layer 2: VLANs and STP](#layer-2-vlans-and-stp)
- [Layer 3: addressing](#layer-3-addressing)
- [Layer 3: routing](#layer-3-routing)
- [Services](#services)
- [Testing](#testing)
- [Try it yourself](#try-it-yourself)
- [Security considerations](#security-considerations)
- [What this project taught](#what-this-project-taught)

## Files

| File | Content |
| :--- | :--- |
| `static.pkt` | The network with static routing |
| `dynamic.pkt` | The same network with dynamic routing (RIPv2) |

## Highlights

- **3 cities, 7 wired VLANs and around 340 addresses**, including room for future Wi-Fi networks.
- **Redundancy at two levels:** a switch triangle in Lisbon, protected by STP, and a backup link between Porto and Faro.
- **Static and dynamic routing compared.** With RIPv2, traffic finds the path through Faro when the Lisbon-Porto fibre is cut.
- **Centralised DHCP.** One server in Lisbon gives addresses to all three cities through relay agents.

## Topology

```mermaid
flowchart TB
    RL[Lisbon router] ---|fibre| RP[Porto router]
    RL ---|fibre| RF[Faro router]
    RP -.-|backup link| RF
    RL --- SC[Switch room C]
    SC --- SA[Switch room A]
    SC --- SB[Switch room B]
    SA --- SB
    SC --- SRV[DHCP and HTTP servers]
    RP --- SP[Porto switch]
    RF --- SF[Faro switch]
```

| Site | Design | Main constraint |
| :--- | :--- | :--- |
| Lisbon | 4 rooms, 55 PCs and 2 servers | At most 2 twisted-pair cables between most adjacent rooms, so rooms A, B and C have their own switches |
| Porto | 1 room, 30 PCs | Backup link to Faro |
| Faro | 1 room, 16 PCs | Backup link to Porto |

The backup link simulates a telecom operator, with cable modems and a WAN cloud. The `.pkt` files contain a simplified version of the network, with a few PCs per department instead of all of them.

**Equipment:** Cisco 2811 routers in Porto and Faro, a modular router in Lisbon with two fibre interfaces, and Catalyst 2960-24TT switches.

## Layer 2: VLANs and STP

Each department has its own VLAN, and the servers are separated from the users.

| VLAN | Name | Used by |
| :--- | :--- | :--- |
| 10 | DCOM-LX | Lisbon, commercial |
| 20 | DTEC-LX | Lisbon, technical |
| 30 | SRV-LX | Lisbon, servers |
| 40 | DCOM-POR | Porto, commercial |
| 50 | DTEC-POR | Porto, technical |
| 60 | DCOM-FAO | Faro, commercial |
| 70 | DTEC-FAO | Faro, technical |

VLANs 80, 90 and 100 are reserved for Wi-Fi in Lisbon, Porto and Faro.

**Spanning Tree.** The three Lisbon switches form a triangle, so one link can fail without isolating a room. STP avoids the loop by blocking one port. For VLANs 10 and 20:

- **Root bridge:** the switch in room C. All priorities are equal, so the lowest MAC address wins.
- **Root ports:** the direct Gigabit links to room C, with cost 4 instead of 8 through the other switch.
- **Blocked port:** `Gig0/2` on the switch in room A. Costs are tied on the A-B link, and switch B has the lower bridge ID.

When an active link is removed, STP opens the blocked path and connectivity returns ([video](https://youtu.be/tEKRgNfEsmE)).

## Layer 3: addressing

A single `/24` has 254 usable addresses, which is not enough for around 340. The network therefore uses `10.10.86.0/23`, divided with VLSM so that each subnet has a suitable size:

| Subnet | VLAN | Network | Gateway | Usable addresses |
| :--- | :--- | :--- | :--- | :--- |
| WIFI-LX | 80 | `10.10.86.0/25` | `10.10.86.1` | 126 |
| WIFI-POR | 90 | `10.10.86.128/25` | `10.10.86.129` | 126 |
| DCOM-LX | 10 | `10.10.87.0/26` | `10.10.87.1` | 62 |
| WIFI-FAO | 100 | `10.10.87.64/26` | `10.10.87.65` | 62 |
| DTEC-LX | 20 | `10.10.87.128/27` | `10.10.87.129` | 30 |
| DCOM-POR | 40 | `10.10.87.160/27` | `10.10.87.161` | 30 |
| DCOM-FAO | 60 | `10.10.87.192/28` | `10.10.87.193` | 14 |
| DTEC-FAO | 70 | `10.10.87.208/28` | `10.10.87.209` | 14 |
| DTEC-POR | 50 | `10.10.87.224/28` | `10.10.87.225` | 14 |
| SRV-LX | 30 | `10.10.87.240/29` | `10.10.87.241` | 6 |

The links between routers use `/30` networks:

| Link | Network |
| :--- | :--- |
| Lisbon - Porto (fibre) | `192.168.87.100/30` |
| Lisbon - Faro (fibre) | `192.168.87.104/30` |
| Porto - Faro (backup) | `192.168.87.108/30` |

## Layer 3: routing

**Between VLANs.** Each router has one sub-interface per VLAN (router-on-a-stick), which is the gateway of that subnet.

**Between cities**, in two versions:

| | Static (`static.pkt`) | Dynamic (`dynamic.pkt`) |
| :--- | :--- | :--- |
| Routes | Written by hand on each router | Learnt from the neighbours with RIPv2 |
| Table size | Reduced with route aggregation: the two Faro `/28` subnets become one `/27` | Grows with the networks announced |
| When a link fails | Routes have to be changed by hand | Routes adapt automatically |

RIPv2 is needed instead of RIPv1 because it announces subnet masks, which VLSM depends on.

## Services

- **DHCP:** a server in Lisbon has one address pool per subnet. DHCP requests are broadcasts and do not cross routers, so each router works as a relay agent and forwards them to the server.
- **HTTP:** a second server in Lisbon hosts a page that can be opened from any city.

## Testing

| Test | Result |
| :--- | :--- |
| Same VLAN, same switch and different switches | Works directly, through the trunk links |
| Different VLANs | Works only through the router |
| Different cities | Works after the routes are configured |
| STP with a link removed | The blocked path opens and connectivity returns |
| RIPv2 with the Lisbon-Porto fibre cut | RIP packets go only through Faro, which becomes the path to Lisbon |
| ARP to another subnet | The reply carries the MAC address of the gateway, not of the destination |
| DHCP in Lisbon and in Porto | Addresses come from the right pool, directly or through the relay |
| HTTP from Porto to Lisbon | MAC addresses change along the way, and the TTL drops from 128 to 126 after two routers |

## Try it yourself

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) and open `dynamic.pkt`.
2. On a PC in Porto, open **Desktop > Command Prompt** and ping a PC in Lisbon.
3. Delete the fibre link between the Lisbon and Porto routers.
4. Wait for RIP to update the routes and ping again: the traffic now goes through Faro.
5. Repeat with `static.pkt` to see the difference.

Useful commands on the switches and routers:

```
show vlan brief
show interfaces trunk
show spanning-tree vlan 10
show ip route
```

## Security considerations

VLANs separate the departments, but the routers still allow traffic between all of them. These protections are **not implemented** in the project, and would be the next steps in a real network:

| Risk | Protection |
| :--- | :--- |
| Any department can reach any other one | Access control lists (ACLs) on the routers |
| ARP does not verify who replies, which allows ARP poisoning | Dynamic ARP Inspection |
| A fake DHCP server can give out a malicious gateway | DHCP snooping |
| A new switch can become the STP root and receive the traffic | BPDU Guard and Root Guard |
| A fake router can announce false RIP routes | RIPv2 authentication |
| Unknown devices can be plugged into free ports | Port security, and unused ports turned off |
| HTTP traffic can be read on the way | HTTPS |

## What this project taught

- How to turn physical limits, such as cables, rooms and ports, into a network design.
- How redundancy can cause problems, such as loops, and how STP solves them.
- How a packet changes at each hop, from the PC to the server.
- That many basic protocols, such as ARP, DHCP and RIP, trust whoever answers, which is where network security begins.
