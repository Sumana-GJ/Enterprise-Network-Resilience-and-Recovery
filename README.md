# Enterprise Network Resilience and Recovery

## Project Overview

Designed and implemented a multi-site enterprise network using Cisco Packet Tracer, connecting two geographically separate sites through redundant WAN links.

The network uses OSPF for dynamic routing, EtherChannel for LAN link redundancy, and automatic failover to maintain connectivity during primary WAN link failures.

The project demonstrates enterprise networking concepts, network availability, redundancy, routing, and troubleshooting.

## Network Topology

The network consists of two sites:

**Site A**
- 1 Cisco 2911 Router (R1)
- 2 Cisco 2960 Switches (SW1, SW2)
- 2 End-user PCs (PC-A1, PC-A2)

**Site B**
- 1 Cisco 2911 Router (R2)
- 2 Cisco 2960 Switches (SW3, SW4)
- 2 End-user PCs (PC-B1, PC-B2)

Both sites are connected through:
- Primary WAN: Gigabit Ethernet
- Backup WAN: Serial connection

## Technologies and Protocols

- Cisco Packet Tracer
- IPv4 addressing and subnetting
- VLAN configuration
- Inter-network routing
- OSPF dynamic routing (Area 0)
- EtherChannel using LACP
- Trunking between switches
- WAN redundancy and automatic failover
- Network connectivity testing and troubleshooting

## IP Addressing Plan

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1/24 | Site A LAN 1 |
| R1 | G0/1 | 192.168.20.1/24 | Site A LAN 2 |
| R1 | G0/2 | 10.0.0.1/30 | Primary WAN |
| R1 | S0/2/0 | 10.0.0.5/30 | Backup WAN |
| R2 | G0/0 | 192.168.30.1/24 | Site B LAN 1 |
| R2 | G0/1 | 192.168.40.1/24 | Site B LAN 2 |
| R2 | G0/2 | 10.0.0.2/30 | Primary WAN |
| R2 | S0/2/0 | 10.0.0.6/30 | Backup WAN |

## VLAN Configuration

| Site | Switch | VLAN ID | VLAN Name |
|---|---|---|---|
| Site A | SW1 | 10 | DEPT_A1 |
| Site A | SW2 | 20 | DEPT_A2 |
| Site B | SW3 | 30 | DEPT_B1 |
| Site B | SW4 | 40 | DEPT_B2 |

## Key Implementations

### 1. OSPF Dynamic Routing
- Configured OSPF Process 1 in Area 0.
- Established OSPF neighbor relationships across both WAN links.
- Advertised all four LAN networks.
- Configured different OSPF interface costs to prioritize the Ethernet WAN connection over the Serial backup.

### 2. WAN Redundancy and Failover
- Configured Ethernet as the primary WAN connection.
- Configured Serial as the backup WAN connection.
- Verified automatic OSPF route convergence after shutting down the primary WAN interface.
- Confirmed that traffic successfully rerouted through the backup Serial connection.
- Restored the primary connection and verified that routing returned to Ethernet.

### 3. EtherChannel Redundancy
- Configured LACP EtherChannel between the switches at both sites.
- Bundled two physical links into one logical Port-Channel.
- Verified that connectivity remained available when one EtherChannel member link was disabled.
- Restored both links and confirmed normal EtherChannel operation.

### 4. End-to-End Connectivity
- Configured static IP addresses and default gateways on all four PCs.
- Verified connectivity between PCs and their respective gateways.
- Tested communication between devices across both sites.
- Confirmed successful communication through the primary and backup WAN paths.

## Testing and Validation

| Test | Expected Result | Outcome |
|---|---|---|
| PC-to-Gateway Connectivity | Successful ping | Passed |
| Site A-to-Site B Connectivity | Successful cross-site ping | Passed |
| OSPF Neighbor Adjacency | FULL state on both WAN links | Passed |
| Primary WAN Failure | Traffic reroutes through Serial | Passed |
| Primary WAN Restoration | Traffic returns to Ethernet | Passed |
| Site A EtherChannel Member Failure | Remaining link maintains channel | Passed |
| Site B EtherChannel Member Failure | Remaining link maintains channel | Passed |

**Note:** EtherChannel member-failure testing was individually performed on SW1 and SW3. Both switch pairs were verified operational, but individual failure testing on SW2 and SW4 was not performed.

## Project Outcome

Successfully implemented a multi-site enterprise network with redundant WAN connectivity, dynamic routing, and LAN link aggregation.

Validated network resilience through controlled link failures, routing convergence, and end-to-end connectivity tests.

## Files

- `Enterprise-Network-Resilience-and-Recovery.pkt` – Cisco Packet Tracer project file.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
