# DMVPN Lab – Testing and Verification

## 1. Overview

This directory contains operational verification outputs and end-to-end connectivity test results collected from the Cisco Modeling Labs DMVPN enterprise network.

The evidence demonstrates routing operation, VPN security associations, gateway redundancy, WAN monitoring, Layer 2 switching, provider routing, and connectivity between enterprise locations.

## 2. Routing and VPN Verification

The following operational information was collected from the enterprise routers:

- EIGRP neighbor relationships and routing tables.
- IKEv1 ISAKMP security associations.
- IPsec security associations and encryption/decryption counters.
- IP SLA statistics and object tracking status.
- Default route installation and selection.
- HSRP active and standby states.

## 3. Provider BGP Verification

BGP operation was verified between the two simulated ISP routers.

The collected outputs include:

- BGP neighbor summary.
- BGP routing information.
- Installed BGP routes.

The provider routers successfully established their eBGP relationship between AS 65001 and AS 65002.

## 4. Layer 2 Switching Verification

HQ and Branch 1 switch outputs document:

- VLAN configuration and access-port assignments.
- Trunk operation and native VLAN configuration.
- PAgP EtherChannel formation and member status.
- Rapid-PVST root bridge selection and spanning-tree operation.

## 5. End-to-End Connectivity Testing

Connectivity was tested between workstations at HQ, Branch 1, and Branch 2.

The tests covered the following endpoints:

| Source | Destination |
|---|---|
| HQ jumpbox | Branch 1 WS1 |
| HQ jumpbox | Branch 1 WS2 |
| HQ jumpbox | Branch 2 workstation |
| Branch 1 WS1 | HQ jumpbox |
| Branch 1 WS1 | HQ server |
| Branch 1 WS1 | Branch 2 workstation |
| Branch 1 WS2 | HQ jumpbox |
| Branch 1 WS2 | Branch 2 workstation |
| Branch 2 workstation | HQ jumpbox |
| Branch 2 workstation | Branch 1 WS2 |

All recorded ICMP connectivity tests completed with zero packet loss.

## 6. Failover and Recovery Testing

WAN failover and recovery were tested by disabling and restoring selected WAN interfaces.

The tests verified:

- HSRP role transitions following tracked WAN failures.
- Recovery of the preferred HSRP active router.
- DMVPN tunnel recovery following WAN restoration.
- Operation of tracked primary and floating backup default routes at Branch 2.

## 7. Evidence Organization

Test files are organized by device and verification category.

| Filename convention | Evidence |
|---|---|
| `*-eigrp-neighbors.txt` | EIGRP neighbor relationships |
| `*-eigrp-routes.txt` | EIGRP routing information |
| `*-isakmp-sa.txt` | IKEv1 security associations |
| `*-ipsec-sa.txt` | IPsec security associations |
| `*-hsrp.txt` | HSRP operational status |
| `*-ip-sla.txt` | IP SLA statistics |
| `*-tracking.txt` | Object tracking status |
| `*-default-route.txt` | Default route selection |
| `*-bgp.txt` | ISP BGP verification |
| `*-connectivity.txt` | Workstation connectivity tests |
| `*-etherchannel.txt` | EtherChannel status |
| `*-spanning-tree.txt` | Spanning-tree status |
| `*-trunking.txt` | Trunk configuration and status |
| `*-vlans.txt` | VLAN configuration |

Individual files identify the device or workstation from which the verification output was collected.

