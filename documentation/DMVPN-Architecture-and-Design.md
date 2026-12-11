# DMVPN Architecture and Design

## 1. Network Architecture Overview

### 1.1 Project Overview

This project implements an enterprise WAN using Cisco Dynamic Multipoint VPN (DMVPN) in a simulated Cisco Modeling Labs (CML) environment.

The design connects a headquarters (HQ) location and two remote branches using encrypted DMVPN tunnels across a simulated service-provider network. It incorporates redundant hub routers, redundant WAN connectivity at selected sites, dynamic routing, first-hop gateway redundancy, and Layer 2 switching resilience.

The objective is to demonstrate a practical enterprise network design that supports secure site-to-site connectivity, routing convergence, and recovery from selected network failures.

### 1.2 Topology Overview

The network consists of three enterprise locations:

- **Headquarters:** Two DMVPN hub routers, two interconnected Layer 2 switches, a jumpbox, and a server.
- **Branch 1:** Two routers, two interconnected Layer 2 switches, and two workstations. Each router provides a separate WAN path.
- **Branch 2:** One router, an unmanaged LAN switch, and one workstation. The router connects to both simulated service providers.

Two simulated ISP routers provide the WAN underlay. They are interconnected and exchange routes using external Border Gateway Protocol (eBGP).

The enterprise routers use static default routes toward their respective service-provider connections. BGP is confined to the ISP routers; it is not configured on the enterprise hubs or spokes.

### 1.3 DMVPN Design

The network uses a dual-hub DMVPN design with two independent multipoint GRE (mGRE) and IPsec overlays.

| Tunnel | Hub | Overlay network |
|---|---|---|
| Tunnel0 | HQ1 | 10.8.1.0/24 |
| Tunnel1 | HQ2 | 10.9.1.0/24 |

Both Branch 1 routers and the Branch 2 router participate in the appropriate hub-and-spoke overlays.

The two overlays provide alternate paths through separate hub routers and simulated ISP connections. NHRP provides dynamic mapping between tunnel addresses and public-facing NBMA addresses.

IPsec protects the GRE tunnel traffic. The implementation uses IKEv1, AES encryption, SHA-512 HMAC authentication, and Perfect Forward Secrecy using Diffie-Hellman Group 14.

### 1.4 Routing Design

Enhanced Interior Gateway Routing Protocol (EIGRP), autonomous system 1, provides dynamic routing across the enterprise network.

EIGRP operates across the DMVPN tunnels and selected internal transit interfaces. User-facing VLAN interfaces are configured as passive interfaces so their networks can be advertised without forming unnecessary EIGRP adjacencies.

The two hub routers exchange routing information across the HQ transit network. Branch 1's two routers also exchange routing information across their internal transit network.

Branch 2 learns enterprise routes through both DMVPN hubs.

### 1.5 Redundancy and Resilience

The design incorporates redundancy at multiple layers:

- **WAN:** Dual hubs and separate ISP paths provide alternate WAN connectivity.
- **First-hop routing:** HSRP provides redundant default gateways at HQ and Branch 1.
- **WAN monitoring:** IP SLA operations and object tracking monitor provider reachability and influence HSRP priorities or static-route selection.
- **Layer 2:** HQ and Branch 1 each use two interconnected switches with a two-member PAgP EtherChannel.
- **Spanning tree:** Rapid-PVST provides loop prevention, with the designated primary switches configured as root bridges.

### 1.6 Simulated Environment

The topology runs in Cisco Modeling Labs. The ISP routers represent service-provider connectivity and provide a controlled environment for testing routing and WAN failover.

The lab is isolated and does not provide actual Internet access. Provider loopbacks are used as IP SLA monitoring destinations.

## 2. IP Addressing and Device Roles

### 2.1 Enterprise Router Roles

| Device | Location | Role |
|---|---|---|
| HQ1 | Headquarters | Primary DMVPN hub |
| HQ2 | Headquarters | Secondary DMVPN hub |
| BRANCH1_1 | Branch 1 | Primary branch router |
| BRANCH1_2 | Branch 1 | Secondary branch router |
| BRANCH_2 | Branch 2 | Dual-provider

## 3. Routing, Redundancy, and WAN Failover

### 3.1 EIGRP Routing

EIGRP autonomous system 1 provides dynamic routing between headquarters and the remote branches.

EIGRP adjacencies are established across the DMVPN tunnel interfaces and the internal transit VLAN 99 networks at HQ and Branch 1.

The routers use `passive-interface default` to prevent unnecessary neighbor formation. The tunnel interfaces and VLAN 99 transit interfaces are explicitly enabled for EIGRP adjacency formation.

User-facing VLAN interfaces remain passive while their connected networks are advertised through EIGRP.

This design provides:

- Dynamic exchange of enterprise LAN routes.
- Route learning between both HQ hubs and the branch routers.
- Alternate paths to enterprise networks through the dual-hub DMVPN architecture.
- Reduced exposure of EIGRP neighbor formation on user-facing networks.

Branch 2 establishes EIGRP adjacencies with both HQ hubs across Tunnel0 and Tunnel1. It learns HQ and Branch 1 networks through both hubs.

### 3.2 HSRP Gateway Redundancy

Hot Standby Router Protocol (HSRP) provides redundant default gateways at HQ and Branch 1.

Each site uses HSRP group 1 on VLANs 10, 20, and 99. The virtual gateway addresses are used by the connected LAN devices.

The primary and secondary routers use different HSRP priorities.

| Site | Router | Priority | Initial role |
|---|---|---:|---|
| HQ | HQ1 | 150 | Active |
| HQ | HQ2 | 100 | Standby |
| Branch 1 | BRANCH1_1 | 150 | Active |
| Branch 1 | BRANCH1_2 | 100 | Standby |

All HSRP groups use preemption. This allows a router with the higher priority to resume the active role after recovering, provided its tracked conditions permit it.

The virtual gateway addresses are:

| Site | VLAN 10 | VLAN 20 | VLAN 99 |
|---|---|---|---|
| HQ | 10.1.10.1 | 10.1.20.1 | 10.1.99.1 |
| Branch 1 | 10.2.10.1 | 10.2.20.1 | 10.2.99.1 |

### 3.3 IP SLA and Object Tracking

IP SLA operations monitor reachability to the simulated ISP loopbacks.

Each router uses an ICMP echo operation with a five-second frequency. The probes use the corresponding WAN interface as their source.

| Router | SLA target | Source interface | Tracking object |
|---|---|---|---|
| HQ1 | 8.8.8.8 | G0/0 | Track 10 |
| HQ2 | 9.9.9.9 | G0/0 | Track 20 |
| BRANCH1_1 | 8.8.8.8 | G0/0 | Track 10 |
| BRANCH1_2 | 9.9.9.9 | G0/0 | Track 20 |
| BRANCH_2 | 8.8.8.8 | G0/0 | Track 10 |
| BRANCH_2 | 9.9.9.9 | G0/2 | Track 20 |

The tracking objects are used differently depending on the site:

- At HQ and Branch 1, tracking is associated with HSRP. A failed SLA operation reduces the corresponding router's HSRP priority.
- At Branch 2, tracking is associated with static default routes to control primary and backup provider selection.

The SLA targets are the directly reachable provider loopbacks. Consequently, the probes verify reachability to those monitoring destinations, but do not independently guarantee connectivity beyond the provider router.

### 3.4 HSRP Priority Adjustment

At HQ and Branch 1, the primary routers have an initial HSRP priority of 150, while the secondary routers have a priority of 100.

The primary routers use a tracking decrement of 60. If their monitored provider becomes unreachable, their priority falls to 90.

The secondary routers use a tracking decrement of 30. If their monitored provider becomes unreachable, their priority falls to 70.

This allows the secondary router to become active when the primary router loses its monitored WAN path.

When the primary path recovers, its priority returns to its configured value. With preemption enabled, it can reclaim the active role.

### 3.5 Branch 2 Default-Route Failover

Branch 2 has one router with two independent WAN connections.

Its default routes are configured as follows:

| Path | Next hop | Administrative distance | Tracking |
|---|---|---:|---|
| Primary ISP1 | 3.3.3.1 | 1 | Track 10 |
| Backup ISP2 | 6.1.1.1 | 200 | Track 20 |

The ISP1 route is preferred under normal operating conditions.

If Track 10 goes down, the primary default route is removed and the floating static route through ISP2 becomes eligible for installation, provided Track 20 remains up.

When the primary provider path recovers, the preferred route through ISP1 is reinstalled.

### 3.6 Failover and Recovery Testing

WAN failover and recovery were tested by disabling and restoring selected WAN interfaces.

The tests verified that:

- HSRP transitioned to the secondary router when the primary router's tracked WAN path failed.
- The backup router resumed the active role when its priority became higher.
- The primary router reclaimed the active role after its monitored path recovered.
- DMVPN connectivity recovered following WAN restoration.
- Branch 2's tracked static default routes provided primary and backup provider selection.

These tests demonstrate the interaction between IP SLA, object tracking, HSRP, and static routing.

## 4. DMVPN Tunnel and IPsec Security Design

### 4.1 Multipoint GRE Architecture

The network uses two independent multipoint GRE (mGRE) tunnel interfaces to provide encrypted connectivity between headquarters and the remote branches.

- Tunnel0 connects the enterprise routers through HQ1.
- Tunnel1 connects the enterprise routers through HQ2.

The hub routers operate as DMVPN hubs, while the branch routers operate as spokes. Branch 2 participates in both overlays, providing alternate connectivity through either hub.

### 4.2 NHRP Configuration

Next Hop Resolution Protocol (NHRP) provides dynamic mapping between tunnel IP addresses and the NBMA addresses used by the underlying WAN.

Each DMVPN overlay uses a separate NHRP network ID:

| Tunnel | NHRP network ID |
|---|---:|
| Tunnel0 | 8 |
| Tunnel1 | 9 |

NHRP authentication is configured for the lab environment.

### 4.3 Tunnel Interface Parameters

Both tunnel overlays use the following interface parameters:

| Parameter | Configuration |
|---|---|
| Tunnel type | Multipoint GRE |
| Tunnel MTU | 1400 bytes |
| TCP MSS adjustment | 1360 bytes |
| Tunnel protection | IPsec profile DMVPN |

The reduced MTU and TCP MSS accommodate the additional overhead introduced by GRE and IPsec encapsulation.

### 4.4 IKEv1 Phase 1

Internet Key Exchange version 1 (IKEv1) establishes the security association used to negotiate IPsec protection.

The implementation uses:

| Parameter | Configuration |
|---|---|
| Encryption | AES |
| Authentication | Pre-shared key |
| Diffie-Hellman group | Group 14 |
| IKE version | IKEv1 |

The lab uses a common pre-shared key for its simulated environment.

### 4.5 IPsec Phase 2

IPsec protects the GRE tunnel traffic using a transform set and tunnel protection profile.

| Parameter | Configuration |
|---|---|
| Transform set | TRANSET |
| Encryption | ESP-AES |
| Integrity/authentication | ESP-SHA512-HMAC |
| Encapsulation mode | Tunnel |
| Perfect Forward Secrecy | Group 14 |
| Protection profile | DMVPN |

The IPsec profile is applied to the DMVPN tunnel interfaces, providing encryption and integrity protection for overlay traffic.

### 4.6 Security Association Verification

The following commands were used to verify the operation of the VPN security components:

- `show crypto isakmp sa`
- `show crypto ipsec sa`

The ISAKMP verification showed active IKEv1 security associations in the `QM_IDLE` state for the configured hub-and-spoke peers.

The IPsec verification showed active security associations with increasing encryption and decryption counters and no reported encapsulation or decapsulation errors during the recorded checks.

Both DMVPN overlays were verified as operational.

## 5. Layer 2 Switching and LAN Design

### 5.1 Switching Architecture

Headquarters and Branch 1 each use two interconnected Layer 2 switches to provide LAN connectivity and redundancy.

The switches use IEEE 802.1Q trunking to carry multiple VLANs between switches and to the router interfaces.

Branch 2 uses an unmanaged switch for its single LAN segment.

### 5.2 VLAN Design

HQ and Branch 1 use three VLANs to separate user, server, and management traffic.

**Headquarters VLANs**

| VLAN | Name | Network |
|---|---|---|
| 10 | JUMPBOX | 10.1.10.0/24 |
| 20 | SERVERS | 10.1.20.0/24 |
| 99 | MANAGEMENT | 10.1.99.0/24 |

**Branch 1 VLANs**

| VLAN | Name | Network |
|---|---|---|
| 10 | WS1 | 10.2.10.0/24 |
| 20 | WS2 | 10.2.20.0/24 |
| 99 | MANAGEMENT | 10.2.99.0/24 |

### 5.3 Inter-Switch Connectivity and EtherChannel

HQ and Branch 1 each use a two-member Layer 2 EtherChannel between their switches.

PAgP is used to negotiate the channel, with both ends configured in desirable mode.

The resulting Port-channel1 operates as an 802.1Q trunk carrying VLANs 10, 20, and 99. VLAN 99 is configured as the native VLAN.

Operational verification confirmed that both physical interfaces successfully joined the port-channel and that the resulting EtherChannel was operational.

### 5.4 Router-on-a-Stick

Inter-VLAN routing is provided by router subinterfaces connected to the switches through trunk links.

The router subinterfaces use 802.1Q encapsulation for their respective VLANs. HSRP provides the default gateway addresses for the HQ and Branch 1 VLANs.

This approach provides Layer 3 connectivity between the local VLANs without requiring Layer 3 switches.

### 5.5 Spanning Tree

Rapid Per-VLAN Spanning Tree Plus (Rapid-PVST+) provides Layer 2 loop prevention.

The primary switches at HQ and Branch 1 are configured with a lower spanning-tree priority for VLANs 10, 20, and 99, making them the root bridges.

The secondary switches retain their default priority and use the inter-switch EtherChannel as their root path.

Verification confirmed the expected root bridge selection and forwarding state across the VLANs.

### 5.6 Switch Management and Access

Each managed switch has a management SVI in VLAN 99.

| Switch | Management IP |
|---|---|
| HQswitch1 | 10.1.99.10 |
| HQswitch2 | 10.1.99.11 |
| Branch1Sw1 | 10.2.99.10 |
| Branch1Sw2 | 10.2.99.11 |

The switches use their site's HSRP management VLAN gateway as the default gateway.

SSH is configured for remote management. Access to the VTY lines is restricted using an access control list.

## 6. Testing, Verification, and Results

### 6.1 Routing Verification

EIGRP operation was verified on all enterprise routers.

Commands used:

- `show ip eigrp neighbors`
- `show ip route eigrp`

Results confirmed that the expected hub, spoke, and internal transit adjacencies were established. Enterprise LAN networks were advertised and learned across the DMVPN overlays.

Branch 2 successfully learned HQ and Branch 1 routes through both hubs.

### 6.2 HSRP Verification

HSRP operation was verified on HQ1, HQ2, BRANCH1_1, and BRANCH1_2.

Command used:

- `show standby brief`

Results confirmed that the primary routers were active and the secondary routers were in standby state across VLANs 10, 20, and 99.

WAN failure testing also confirmed that HSRP could transition to the secondary router when the primary router's tracked WAN path became unavailable.

### 6.3 IP SLA and Tracking Verification

IP SLA and object tracking were verified on all enterprise routers.

Commands used:

- `show ip sla statistics`
- `show track`
- `show ip route`

The recorded operational results showed successful probe responses and active tracking objects.

Branch 2's routing table confirmed installation of the preferred default route through ISP1 under normal conditions. The floating default route through ISP2 was configured as the backup.

### 6.4 DMVPN and IPsec Verification

Both DMVPN overlays were verified using:

- `show crypto isakmp sa`
- `show crypto ipsec sa`

The recorded results showed active IKEv1 security associations in the `QM_IDLE` state and active IPsec security associations.

Encryption and decryption counters increased during traffic testing, with no reported encapsulation or decapsulation errors in the captured outputs.

### 6.5 BGP Provider Verification

eBGP operation was verified between the two simulated ISP routers.

Commands used:

- `show ip bgp summary`
- `show ip bgp`
- `show ip route bgp`

The BGP neighbor relationship between AS 65001 and AS 65002 was established. The ISP routers exchanged the expected provider and enterprise-facing transit reachability information.

BGP is limited to the simulated provider network. The enterprise routers use static default routes toward their providers.

### 6.6 Layer 2 Verification

The four managed HQ and Branch 1 switches were checked for VLAN, trunk, EtherChannel, and spanning-tree operation.

Commands used:

- `show vlan brief`
- `show interfaces trunk`
- `show etherchannel summary`
- `show spanning-tree`

Results confirmed:

- VLANs 10, 20, and 99 were active.
- Access ports were assigned to the expected VLANs.
- Trunk links carried the expected VLANs with VLAN 99 as native.
- Both physical EtherChannel members were bundled into Port-channel1.
- Rapid-PVST root bridge selection matched the intended design.

### 6.7 End-to-End Connectivity Testing

Workstation connectivity was tested between HQ, Branch 1, and Branch 2.

The following directed site-to-site relationships were verified:

| Source | Destination | Result |
|---|---|---|
| HQ jumpbox | Branch 1 WS1 | Successful |
| HQ jumpbox | Branch 1 WS2 | Successful |
| HQ jumpbox | Branch 2 workstation | Successful |
| Branch 1 WS1 | HQ jumpbox | Successful |
| Branch 1 WS1 | HQ server | Successful |
| Branch 1 WS1 | Branch 2 workstation | Successful |
| Branch 1 WS2 | HQ jumpbox | Successful |
| Branch 1 WS2 | Branch 2 workstation | Successful |
| Branch 2 workstation | HQ jumpbox | Successful |
| Branch 2 workstation | Branch 1 WS2 | Successful |

All recorded end-to-end ICMP tests completed with zero packet loss.

### 6.8 WAN Failover and Recovery

WAN failover and recovery were tested by disabling and restoring selected WAN interfaces.

Testing confirmed that the tracking mechanisms influenced HSRP gateway selection and that the redundant paths recovered following restoration of connectivity.

The tests also confirmed that the DMVPN tunnels and routing adjacencies recovered after WAN restoration.

### 6.9 Overall Results

The completed verification demonstrated the intended operation of:

- Dual-hub DMVPN connectivity.
- IKEv1 and IPsec encryption.
- EIGRP dynamic routing.
- HSRP gateway redundancy.
- IP SLA and object tracking.
- Branch 2 primary and backup default routes.
- ISP eBGP peering.
- VLANs, trunking, PAgP EtherChannel, and Rapid-PVST.
- End-to-end workstation connectivity across all three locations.

