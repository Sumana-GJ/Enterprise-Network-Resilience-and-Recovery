# Enterprise Network Resilience and Recovery — Cisco Packet Tracer

## 1. Project Overview

This project demonstrates the design, configuration, and validation of a simulated multi-site enterprise network using Cisco Packet Tracer.

The network connects two enterprise sites through a primary Ethernet WAN link and a backup Serial WAN link. Each site contains multiple LAN segments, with VLAN-based segmentation, inter-switch EtherChannel links, and OSPF dynamic routing.

The lab focuses on network availability, routing redundancy, link resilience, and connectivity recovery during network failures.

Network behavior was validated through Cisco IOS verification commands, routing table inspection, and end-to-end connectivity tests.

## 2. Project Objectives

- Design a redundant multi-site enterprise network topology.
- Configure separate LAN segments across two sites.
- Implement VLAN-based network segmentation.
- Configure inter-switch trunking.
- Implement EtherChannel using LACP for switch-link redundancy.
- Configure OSPF dynamic routing between routers.
- Establish primary and backup WAN connectivity.
- Configure OSPF route preference using interface costs.
- Validate automatic WAN failover and restoration.
- Test EtherChannel operation during individual member-link failures.
- Verify end-to-end connectivity between remote networks.
- Validate network behavior using Cisco IOS CLI commands.

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| Cisco IOS CLI | Device configuration and verification |
| Cisco 2911 Routers | Inter-site routing |
| Cisco 2960 Switches | LAN connectivity and switching |
| VLANs | Network segmentation |
| 802.1Q | Inter-switch trunking |
| EtherChannel | Switch-link redundancy |
| LACP | EtherChannel negotiation |
| OSPF | Dynamic routing |
| Ethernet WAN | Primary inter-site connectivity |
| Serial WAN | Backup inter-site connectivity |
| IPv4 Addressing | Network addressing and subnetting |

## 4. Network Topology

The simulated network consists of two enterprise sites connected through redundant WAN links.

**Site A:**
- R1 provides routing for two LAN segments.
- SW1 and SW2 provide LAN connectivity.
- PC-A1 and PC-A2 represent end-user devices.
- SW1 and SW2 are interconnected using an LACP EtherChannel.

**Site B:**
- R2 provides routing for two LAN segments.
- SW3 and SW4 provide LAN connectivity.
- PC-B1 and PC-B2 represent end-user devices.
- SW3 and SW4 are interconnected using an LACP EtherChannel.

**WAN Connectivity:**
- Primary WAN: Gigabit Ethernet point-to-point connection.
- Backup WAN: Serial point-to-point connection.
- OSPF dynamically selects the preferred route based on configured interface costs.

### Network Topology Diagram

![Complete Enterprise Network Topology](Packet_Tracer_Screenshots/01-Complete-Network-Topology.png)

## 5. IP Addressing and VLAN Configuration

The network uses separate IPv4 subnets for each LAN segment across both sites.

### IP Addressing Table

| Device | Interface | IP Address | Network |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1/24 | Site A LAN 1 |
| R1 | G0/1 | 192.168.20.1/24 | Site A LAN 2 |
| R1 | G0/2 | 10.0.0.1/30 | Primary WAN |
| R1 | S0/2/0 | 10.0.0.5/30 | Backup WAN |
| R2 | G0/0 | 192.168.30.1/24 | Site B LAN 1 |
| R2 | G0/1 | 192.168.40.1/24 | Site B LAN 2 |
| R2 | G0/2 | 10.0.0.2/30 | Primary WAN |
| R2 | S0/2/0 | 10.0.0.6/30 | Backup WAN |

### End-Device Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC-A1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-A2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC-B1 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC-B2 | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |

### VLAN Configuration

Each LAN segment is assigned a separate VLAN.

| Site | Switch | VLAN ID | VLAN Name | Network |
|---|---|---|---|---|
| Site A | SW1 | 10 | DEPT_A1 | 192.168.10.0/24 |
| Site A | SW2 | 20 | DEPT_A2 | 192.168.20.0/24 |
| Site B | SW3 | 30 | DEPT_B1 | 192.168.30.0/24 |
| Site B | SW4 | 40 | DEPT_B2 | 192.168.40.0/24 |

Each switch uses an access port for its connected end device and router-facing connection.

## 6. Switching and EtherChannel Configuration

VLANs are used to separate LAN segments into distinct broadcast domains.

Inter-switch connectivity is configured using 802.1Q trunking.

### EtherChannel Implementation

LACP-based EtherChannel is configured between the switch pairs at both sites.

- Site A: SW1 and SW2.
- Site B: SW3 and SW4.
- EtherChannel group: 1.
- Protocol: LACP.
- Mode: Active.
- Member interfaces: FastEthernet0/22 and FastEthernet0/23.

The EtherChannel provides a logical bundled link between switches, allowing traffic to continue over the remaining member link if one physical member fails.

### Site A EtherChannel Verification

![Site A EtherChannel Verification](Packet_Tracer_Screenshots/06-Site-A-EtherChannel-Verification.png)

### Site B EtherChannel Verification

![Site B EtherChannel Verification](Packet_Tracer_Screenshots/07-Site-B-EtherChannel-Verification.png)

EtherChannel operation was verified using:

```text
show etherchannel summary
```

The output confirmed the Port-Channel interface was operational and the member links were bundled.

## 7. Dynamic Routing — OSPF

OSPF is configured between R1 and R2 to exchange routing information between Site A and Site B.

Both WAN links participate in OSPF Area 0.

### OSPF Route Preference

OSPF interface costs are configured to prioritize the Ethernet WAN connection over the Serial WAN connection.

| WAN Link | Interface | OSPF Cost | Preference |
|---|---|---:|---|
| Primary WAN | GigabitEthernet0/2 | 10 | Preferred |
| Backup WAN | Serial0/2/0 | 100 | Backup |

The Ethernet WAN provides the preferred route under normal operating conditions.

If the primary WAN link becomes unavailable, OSPF recalculates the routing paths and uses the Serial WAN connection.

### OSPF Neighbor Verification

![OSPF Neighbor Verification](Packet_Tracer_Screenshots/02-OSPF-Neighbor-Verification.png)

OSPF neighbor relationships were verified using:

```text
show ip ospf neighbor
```

Both WAN connections were verified as established OSPF adjacencies.

## 8. WAN Redundancy and Failover

The network implements primary and backup WAN connectivity between the two enterprise sites.

### Primary WAN

The Gigabit Ethernet connection between R1 and R2 is used as the primary WAN path.

### Backup WAN

A Serial point-to-point connection provides an alternate path between the routers.

The higher OSPF cost on the Serial interface ensures that it is preferred only when the primary Ethernet connection is unavailable.

### WAN Failover Verification

The primary Ethernet WAN interface on R1 was administratively shut down to simulate a link failure.

OSPF subsequently selected the backup Serial WAN path.

![WAN Failover Backup Route](Packet_Tracer_Screenshots/03-WAN-Failover-Backup-Route.png)

The routing table confirmed that remote LAN routes were reachable through the backup Serial interface.

### Backup WAN Connectivity Testing

End-to-end connectivity was tested between the Site A and Site B end devices while the primary WAN link was unavailable.

![Backup WAN End-to-End Connectivity](Packet_Tracer_Screenshots/04-Backup-WAN-End-to-End-Connectivity.png)

Successful repeated ping tests confirmed connectivity between the remote LAN segments through the backup WAN connection.

### WAN Restoration

After restoring the primary Ethernet WAN interface, OSPF reconverged and preferred the Ethernet path again.

![WAN Restoration and Primary Route](Packet_Tracer_Screenshots/05-WAN-Restoration-Primary-Route.png)

The routing table confirmed the restored primary route through GigabitEthernet0/2.

## 9. Network Validation and Testing

Network operation was validated through Cisco IOS commands, routing table inspection, and end-to-end connectivity tests.

### Connectivity Testing

- Verified connectivity between each PC and its default gateway.
- Tested communication between Site A and Site B LAN segments.
- Verified end-to-end connectivity between remote PCs.
- Repeated ping tests to confirm stable connectivity.

### WAN Failover Testing

- Administratively disabled the primary Ethernet WAN interface.
- Verified that OSPF selected the backup Serial WAN route.
- Tested connectivity between remote LAN segments through the backup link.

### WAN Restoration Testing

- Restored the primary Ethernet WAN interface.
- Verified OSPF route reconvergence.
- Confirmed that the primary Ethernet route was preferred again.

### EtherChannel Resilience Testing

- Verified LACP EtherChannel formation at both sites.
- Tested an individual member-link failure on SW1.
- Tested an individual member-link failure on SW3.
- Confirmed that the Port-Channel remained operational using the remaining member link.

Individual member-link failure testing was performed on SW1 and SW3. SW2 and SW4 were verified for normal EtherChannel formation but were not separately subjected to member-link failure testing.

## 10. Verification Commands

The following Cisco IOS commands were used during configuration and validation.

| Command | Purpose |
|---|---|
| `show ip interface brief` | Verify interface status and IP addressing |
| `show ip route` | Inspect the routing table |
| `show ip route ospf` | Verify OSPF-learned routes |
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `show ip ospf interface brief` | Inspect OSPF-enabled interfaces |
| `show etherchannel summary` | Verify EtherChannel status |
| `show interfaces trunk` | Verify trunk interfaces |
| `show vlan brief` | Verify VLAN configuration |
| `show running-config` | Inspect device configuration |

## 11. Skills Demonstrated

- Multi-site enterprise network design
- IPv4 addressing and subnetting
- VLAN configuration and segmentation
- 802.1Q trunking
- EtherChannel configuration using LACP
- Layer 2 link redundancy
- OSPF dynamic routing
- Primary and backup WAN configuration
- OSPF route preference and interface costs
- WAN failover and restoration
- Network connectivity testing
- Cisco IOS CLI troubleshooting and verification
- Network resilience and recovery
- Technical documentation

## 12. Project Files

- `Enterprise-Network-Resilience-and-Recovery.pkt` — Cisco Packet Tracer topology and device configurations.
- `Packet_Tracer_Screenshots/` — Screenshots documenting the network topology, OSPF verification, WAN failover, connectivity testing, WAN restoration, and EtherChannel verification.
