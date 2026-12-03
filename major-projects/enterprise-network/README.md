# Project 1: Small Enterprise Network (VLANs, VLSM, DHCP Relay)

## Overview

This is a small company network I built in Cisco Packet Tracer. It's a simulation, not a real office. It has six departments (IT, HR, Finance, Management, Servers and Guest), one router and three switches, with 59 devices in total. Each department sits in its own VLAN. The router reaches all of them through one trunk cable, with a subinterface for each VLAN. A DHCP server in the Servers VLAN hands out addresses to the other departments through a relay on the router.

## Scenario and objectives

The scenario is made up, but it's a problem real offices have. Imagine everyone plugged into one flat network. A visitor's laptop would sit on the same network as Finance and the servers. I wanted a design that keeps each group separate and is planned properly.

My objectives were:

- Plan the addresses carefully. I split one block, `192.168.0.0/24`, into six subnets with VLSM, sized for each department.
- Give each department its own VLAN and its own gateway on the router.
- Give the servers fixed addresses, and everything else an address from DHCP, through a relay.
- Test it, and write down what I found, including what doesn't work yet.

Where it stands: the departments are separated into their own VLANs and subnets, but the router still allows traffic between all of them. My Test 4 shows a Guest PC reaching a Finance PC, which a real company wouldn't want. Fixing that with ACLs is planned for Project 2.

## Tools

Cisco Packet Tracer on Ubuntu, one 2901 router, three 2960 switches (SW1, SW2, SW3), 55 PCs and 4 servers. Everything was configured in the IOS command line.

## Network design

```
                          SW2 (Finance, Management, Servers)
                         /
Router -- trunk -- SW1 --
(2901)      (IT, HR)     \
                          SW3 (Guest)
```

SW1 sits in the middle. The router connects to SW1 over a single trunk, and SW2 and SW3 each connect to SW1 over a trunk.

| Department | Devices | VLAN | Subnet | Usable range | Gateway |
|---|---|---|---|---|---|
| Guest | 20 | 60 | 192.168.0.0/27 | .1 to .30 | 192.168.0.1 |
| IT | 12 | 10 | 192.168.0.32/28 | .33 to .46 | 192.168.0.33 |
| HR | 8 | 20 | 192.168.0.48/28 | .49 to .62 | 192.168.0.49 |
| Finance | 10 | 30 | 192.168.0.64/28 | .65 to .78 | 192.168.0.65 |
| Management | 5 | 40 | 192.168.0.80/28 | .81 to .94 | 192.168.0.81 |
| Servers | 4 | 50 | 192.168.0.96/29 | .97 to .102 | 192.168.0.97 |

**How I sized the subnets.** For each department I counted the devices, added one for the router's gateway, and picked the smallest block that fits. I placed the biggest block first and each block starts on a multiple of its own size, so nothing overlaps. Guest, then IT, HR and Finance, then Management and Servers, one after another. That uses 104 of the 256 addresses, so 152 are free (`.104` onward) for future networks.

**Two decisions I made on purpose:**

- Management needs 6 addresses, which would exactly fit a `/29`. I made it a `/28` instead (14 usable) so it has room to grow.
- Servers use static addresses, because other devices find them by address and it must not change after a restart. Everything else uses DHCP.

The Servers `/29` is tight: 4 servers plus the router leaves one spare address.

## Implementation

### Switch ports

| Switch | Ports | VLAN |
|---|---|---|
| SW1 | Fa0/1-12 (IT PCs) | 10 |
| SW1 | Fa0/13-20 (HR PCs) | 20 |
| SW1 | Fa0/24, trunk to the router | all |
| SW1 | Gi0/1 and Gi0/2, trunks to SW2 and SW3 | all |
| SW2 | Fa0/1-10 (Finance PCs) | 30 |
| SW2 | Fa0/11-15 (Management PCs) | 40 |
| SW2 | Fa0/16-19 (servers) | 50 |
| SW2 | Gi0/1, trunk to SW1 | all |
| SW3 | Fa0/1-20 (Guest PCs) | 60 |
| SW3 | Gi0/1, trunk to SW1 | all |

SW1 has all six VLANs created, even though it only has IT and HR PCs on it, because the traffic from SW2 and SW3 passes through it on the way to the router. A switch drops frames from a VLAN it doesn't know. I used `interface range` to configure the ports in groups, for example:

```
interface range fastEthernet 0/1 - 12
 switchport mode access
 switchport access vlan 10
```

### Router (router-on-a-stick)

The physical `G0/0` has no IP address. Each VLAN has a subinterface with its gateway. The relay command points to the DHCP server and is on every subinterface except Servers:

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.0.33 255.255.255.240
 ip helper-address 192.168.0.98
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.0.49 255.255.255.240
 ip helper-address 192.168.0.98
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.0.65 255.255.255.240
 ip helper-address 192.168.0.98
interface GigabitEthernet0/0.40
 encapsulation dot1Q 40
 ip address 192.168.0.81 255.255.255.240
 ip helper-address 192.168.0.98
interface GigabitEthernet0/0.50
 encapsulation dot1Q 50
 ip address 192.168.0.97 255.255.255.248
interface GigabitEthernet0/0.60
 encapsulation dot1Q 60
 ip address 192.168.0.1 255.255.255.224
 ip helper-address 192.168.0.98
```

### DHCP server

The DHCP server is `192.168.0.98` (static, in the Servers VLAN). The clients' DHCP requests are broadcasts, and a router doesn't forward broadcasts, so each client VLAN needs the relay to reach a server on a different network. I made one pool per department:

| Pool | Gateway | Start | Mask | Max users |
|---|---|---|---|---|
| IT | 192.168.0.33 | 192.168.0.34 | 255.255.255.240 | 13 |
| HR | 192.168.0.49 | 192.168.0.50 | 255.255.255.240 | 13 |
| Finance | 192.168.0.65 | 192.168.0.66 | 255.255.255.240 | 13 |
| Management | 192.168.0.81 | 192.168.0.82 | 255.255.255.240 | 13 |
| Guest | 192.168.0.1 | 192.168.0.2 | 255.255.255.224 | 29 |

The max users is one less than the usable addresses, because the gateway takes one. <!-- confirm: the other three servers use .99, .100 and .101 as static addresses -->

## Testing and validation

**Switch and router checks**

- `show vlan brief` on each switch showed the right ports in the right VLANs.
- `show interfaces trunk` on SW1 listed three trunk ports (`Fa0/24`, `Gi0/1`, `Gi0/2`), all carrying VLANs 1, 10, 20, 30, 40, 50 and 60. SW2's `Gi0/1` was trunking too.
- `show ip interface brief` on the router showed all six subinterfaces `up/up` with the right gateways.

**DHCP**

| Department | Address received | Gateway |
|---|---|---|
| IT | 192.168.0.35 | .33 |
| HR | 192.168.0.51 | .49 |
| Finance | 192.168.0.67 | .65 |
| Management | 192.168.0.83 | .81 |
| Guest | 192.168.0.2 and .4 | .1 |

Every address was inside its department's range, with the right mask.

**Connectivity**

| # | Test | From | To | Should it work? | Result |
|---|---|---|---|---|---|
| 1 | Same VLAN | IT PC | IT PC (`.34`) | Yes | 4/4 replies, TTL 128 |
| 2 | Different VLAN | IT PC | Finance PC (`.66`) | Yes | 4/4 replies, TTL 127 |
| 3 | To the server | Guest PC | DHCP server (`.98`) | No | 4/4 replies, TTL 127 |
| 4 | Guest to internal | Guest PC (`.4`) | Finance PC (`.66`) | No | 3/4 replies, TTL 127 |

The TTL tells the story: 128 means no router was crossed, and 127 means the packet went through the router once. The first packet of a ping often times out, because ARP has to learn the addresses first.

Tests 3 and 4 are findings. A guest can reach an internal server and the Finance department, and the company wouldn't want that. The VLANs separate the departments, but they don't stop the router from passing traffic between them.

## Troubleshooting and mistakes

- **The first DHCP request failed, the second worked.** The router has to learn the DHCP server's MAC address with ARP before it can forward the request, so the first attempt can time out. It's not a fault.
- **An IT PC got `.35`, not `.34`.** I had set another IT PC to `.34` by hand for an earlier test, so the server skipped it. It avoided a duplicate address here, but in a real network I'd exclude static addresses from the pools.
- **Planning mistakes I caught before building:** I first set the pool sizes one too high (14 and 30), which would have handed out the broadcast address, because I forgot the gateway uses one address. I also first planned SW1 with only two VLANs and no trunks on its uplinks, which would have dropped the traffic from SW2 and SW3, and I typed the relay command in the wrong order (`ip-helper address`).

## Security considerations

- **Guests can reach internal systems.** Nothing restricts traffic between VLANs yet. ACLs on the router would fix this.
- **Unused switch ports** (for example `Fa0/21` to `Fa0/24` and `Gi0/2` on SW2 and SW3) are active and sitting in VLAN 1. Someone could plug in and join the default VLAN.
- **The trunks use the default native VLAN (1)**, which attackers can abuse for VLAN hopping.
- **CDP is on**, which tells anyone connected which devices and ports are around.
- **DHCP trusts whoever answers first.** A rogue DHCP server could hand out a fake gateway. DHCP snooping would stop that.
- **No management hardening yet.** There's no SSH, and I haven't chosen the spanning tree root on purpose.

## What I learned

- Plan the addressing on paper first. VLSM works if you place the biggest block first and start every block on a multiple of its own size.
- A subnet's broadcast address is `start + size - 1`, and the gateway takes one of the usable addresses. I got this off by one more than once.
- A trunk has two ends, and every switch that traffic passes through must know the VLANs.
- A DHCP relay is needed whenever the server is on a different network, because routers don't forward broadcasts.
- A test table needs evidence, like the TTL, not just the word "success".

## Challenges

The hardest parts for me were the off-by-one mistakes in the address ranges, and understanding that a VLAN and a subnet go together but aren't the same thing. Working through the pool sizes carefully fixed most of it.

## What I'd improve next

- Add ACLs so Guest can't reach internal systems (Project 2)
- Add a Guest Wi-Fi network with its own SSID and WPA2
- Shut down unused ports and move them to an unused VLAN
- Change the native VLAN, and turn off CDP on user ports
- Add SSH for management and choose the spanning tree root on purpose
- Use the free addresses (`.104` onward) for new VLANs, such as cameras or voice

## Screenshots

Project1 Topology
![Topology](screenshots/project1-topology.png)
Show vlan Brief on SW1, SW2 and SW3
![show vlan brief on SW1, SW2 and SW3](screenshots/project1-show-vlan-brief1.png)
![show vlan brief on SW1, SW2 and SW3](screenshots/project2-show-vlan-brief1.png)
![show vlan brief on SW1, SW2 and SW3](screenshots/project3-show-vlan-brief1.png)
show interface trunk on SW1
![show interfaces trunk on SW1](screenshots/project1-show-interfaces-trunk.png)
Router Subinterfaces
![Router subinterfaces](screenshots/project1-router-subinterfaces.png)
DHCP pools on server
![DHCP pools on the server](screenshots/project1-dhcp-pools.png)
ipconfig
![ipconfig from each department](screenshots/project1-dhcp-results.png)
Test results
![Test results, including the Guest to Finance finding](screenshots/project1-tests.png)
