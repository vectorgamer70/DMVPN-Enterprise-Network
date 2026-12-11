# Enterprise Dual-Hub DMVPN Network

## Project Overview

This project demonstrates the design, implementation, and testing of a resilient enterprise WAN using Cisco Dynamic Multipoint VPN (DMVPN), redundant hub and branch routers, dual simulated Internet service providers, and dynamic routing.

The network was built and tested in Cisco Modeling Labs (CML). It represents an enterprise headquarters with two remote branch offices and incorporates WAN redundancy, encrypted site-to-site connectivity, first-hop redundancy, and resilient Layer 2 switching.

## Network Topology

![Enterprise DMVPN Network Topology](diagrams/topology.JPG)

The topology consists of:

- **Headquarters:** Two redundant DMVPN hub routers, two interconnected Layer 2 switches, a jumpbox, and a server.
- **Branch 1:** Two routers, two interconnected Layer 2 switches, and two workstations.
- **Branch 2:** One dual-WAN router, an unmanaged LAN switch, and one workstation.
- **Internet service providers:** Two simulated ISP routers interconnected using external BGP.

## Design Objectives

- Implement a dual-hub DMVPN architecture.
- Provide redundant WAN connectivity through two simulated ISPs.
- Establish encrypted GRE-over-IPsec tunnels between headquarters and remote branches.
- Implement dynamic routing across the DMVPN overlays.
- Provide redundant default gateways using HSRP.
- Implement IP SLA monitoring and object tracking for WAN failover.
- Provide resilient Layer 2 connectivity using EtherChannel and Rapid Spanning Tree.
- Verify end-to-end connectivity between headquarters and branch workstations.

## Technologies and Protocols

| Technology | Implementation |
|---|---|
| DMVPN | Dual-hub, multipoint GRE |
| IPsec | IKEv1, AES, SHA-512 HMAC |
| Perfect Forward Secrecy | Diffie-Hellman Group 14 |
| Routing | EIGRP Autonomous System 1 |
| ISP routing | eBGP between AS65001 and AS65002 |
| First-hop redundancy | HSRP |
| WAN monitoring | IP SLA and object tracking |
| Layer 2 redundancy | EtherChannel using PAgP |
| Spanning Tree | Rapid-PVST |
| VLANs | VLAN 10, 20, and 99 |
| Inter-VLAN routing | Router-on-a-stick |
| Device management | SSH |

## Network Architecture

### Dual-Hub DMVPN

Two independent DMVPN overlays provide redundant connectivity between headquarters and the branch offices.

| Overlay | Hub | Branch 1 | Branch 2 |
|---|---|---|---|
| Tunnel0 | HQ1: 10.8.1.1 | 10.8.1.2 | 10.8.1.3 |
| Tunnel1 | HQ2: 10.9.1.1 | 10.9.1.2 | 10.9.1.3 |

Each overlay uses a separate NHRP network ID and its own ISP-facing WAN connection.

GRE tunnels are protected by IPsec using AES encryption, SHA-512 HMAC authentication, and PFS with Diffie-Hellman Group 14.

### Dynamic Routing

EIGRP AS 1 provides dynamic routing across the enterprise network.

The hub routers and Branch 1 routers also establish EIGRP adjacencies over their respective VLAN 99 transit networks. User-facing VLAN interfaces are configured as passive interfaces to prevent unnecessary EIGRP neighbor relationships while still advertising their networks.

Branch 2 participates in both DMVPN overlays and learns remote LAN networks through both hubs.

### WAN Resiliency

The headquarters and Branch 1 use redundant routers with HSRP to provide resilient default gateways.

IP SLA operations monitor reachability to the respective ISP loopback addresses. Object tracking adjusts HSRP priorities when the monitored path becomes unavailable.

Branch 2 uses two ISP connections, IP SLA monitoring, and tracked static default routes. A floating static default route provides an alternate path when the primary route becomes unavailable.

### Layer 2 Redundancy

Headquarters and Branch 1 each use two interconnected Layer 2 switches.

Two physical links between each switch pair form a Layer 2 EtherChannel using PAgP. Trunk links carry VLANs 10, 20, and 99, with VLAN 99 configured as the native VLAN.

Rapid-PVST provides spanning-tree protection, with the primary switch configured as the root bridge.

## IP Addressing and VLANs

### Headquarters

| VLAN | Name | Network | HSRP Gateway |
|---|---|---|---|
| 10 | Jumpbox | 10.1.10.0/24 | 10.1.10.1 |
| 20 | Servers | 10.1.20.0/24 | 10.1.20.1 |
| 99 | Management | 10.1.99.0/24 | 10.1.99.1 |

### Branch 1

| VLAN | Network | HSRP Gateway |
|---|---|---|
| 10 | 10.2.10.0/24 | 10.2.10.1 |
| 20 | 10.2.20.0/24 | 10.2.20.1 |
| 99 | 10.2.99.0/24 | 10.2.99.1 |

### Branch 2

| Network | Address |
|---|---|
| LAN | 10.3.1.0/24 |
| Router LAN interface | 10.3.1.1 |

## ISP Simulation

Two simulated ISP routers provide separate WAN connectivity for the enterprise sites.

- ISP 1 operates in BGP AS65001.
- ISP 2 operates in BGP AS65002.
- An eBGP relationship exchanges provider routes between the two ISP routers.
- Enterprise hub and branch routers use static default routes rather than running BGP.

The ISP environment simulates provider connectivity and does not provide actual Internet access.

## Testing and Verification

The completed network was tested for routing, redundancy, encrypted tunnel operation, and end-to-end connectivity.

Verification included:

- EIGRP neighbor relationships and learned routes.
- HSRP active and standby gateway operation.
- EtherChannel negotiation and member-link bundling.
- VLAN assignments and trunk operation.
- Rapid-PVST root bridge and root port selection.
- IP SLA operation, object tracking, and default route installation.
- IKEv1 and IPsec security association status.
- Encrypted packet counters and IPsec error counters.
- eBGP neighbor establishment and provider route exchange.
- WAN failover and recovery.
- End-to-end workstation connectivity between headquarters and both branches.

All recorded end-to-end ICMP connectivity tests completed with zero packet loss.

WAN failover and recovery were also tested to verify the redundancy mechanisms.

Detailed device configurations and verification outputs are included in the repository.

## Repository Structure

```text
DMVPN-Enterprise-Network/
├── README.md
├── configurations/
├── diagrams/
├── documentation/
|── testing/
├── LICENSE
└── .gitignore
```

## Lab Environment

The network was developed and tested using Cisco Modeling Labs.

The environment is isolated and uses simulated ISP connectivity. It is intended for educational purposes, technical demonstration, and professional portfolio presentation.

## Disclaimer

This is a laboratory implementation. Configurations, addressing, credentials, and security parameters are simplified for demonstration purposes and should be reviewed before any production deployment.
