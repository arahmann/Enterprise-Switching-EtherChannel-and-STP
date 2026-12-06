# Enterprise Switching: EtherChannel & Spanning Tree Protocol (STP)

A Cisco Packet Tracer enterprise switching lab demonstrating VLAN segmentation, 802.1Q trunking, LACP EtherChannel, Rapid PVST+, root bridge election, Layer 2 loop prevention, and network recovery during link failures.

## Topology

The lab uses four Cisco 2960 switches in a redundant switching design, with two core switches, two access switches, and four end devices.

![Enterprise switching topology](./network%20topology.png)

**Devices**
- CORE-SW1 and CORE-SW2
- ACCESS-SW1 and ACCESS-SW2
- Four end devices (PC1–PC4)

## VLAN and IP Addressing

| VLAN | Name | Subnet | Connected devices |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | PC1, PC4 |
| 20 | IT | 192.168.20.0/24 | PC2 |
| 30 | USERS | 192.168.30.0/24 | PC3 |

| Device | Switch port | VLAN | IP address |
|---|---|---:|---|
| PC1 | ACCESS-SW1 Fa0/10 | 10 | 192.168.10.11 |
| PC2 | ACCESS-SW1 Fa0/11 | 20 | 192.168.20.11 |
| PC3 | ACCESS-SW2 Fa0/10 | 30 | 192.168.30.11 |
| PC4 | ACCESS-SW2 Fa0/11 | 10 | 192.168.10.12 |

All end devices use subnet mask `255.255.255.0`. This is a Layer 2 switching lab; no default gateway was configured.

## Technologies Implemented

### 1. VLAN segmentation
Created VLANs 10 (ADMIN), 20 (IT), and 30 (USERS) on all four switches and assigned access ports to the appropriate VLANs.

![VLAN configuration](./VLAN%20configuration.png)

### 2. 802.1Q trunking
Configured trunk links between the core switches and across the access layer. Trunks carry VLANs 10, 20, and 30.

![Trunk configuration](./trunk%20configuration.png)

### 3. LACP EtherChannel
Configured two LACP EtherChannels:
- **Port-channel 1:** CORE-SW1 to ACCESS-SW1, using FastEthernet 0/1–0/2.
- **Port-channel 2:** CORE-SW2 to ACCESS-SW2, using FastEthernet 0/1–0/2.

Both bundles were verified operational, with member interfaces bundled.

![EtherChannel 1 on CORE-SW1](./EtherChannel%201%20on%20CORE-SW1.png)

![EtherChannel 2 on CORE-SW2](./EtherChannel%202%20on%20CORE-SW2.png)

### 4. Rapid PVST+ and root bridge election
Enabled Rapid PVST+ on all switches. CORE-SW1 was configured as the primary root bridge for VLANs 10, 20, and 30; CORE-SW2 was configured as the secondary root bridge.

![CORE-SW1 root bridge](./CORE-SW1%20as%20root%20bridge.png)

### 5. Layer 2 loop prevention
The redundant link between ACCESS-SW1 and ACCESS-SW2 provides an alternate path. In the normal topology, Rapid PVST+ places the redundant path into an alternate/blocking state to prevent a Layer 2 loop.

![ACCESS-SW2 alternate blocking port](./ACCESS-SW2%20showing%20Fa03%20as%20Alternate%20Blocking.png)

## Failure and Recovery Testing

The lab includes controlled failure tests to verify redundancy and connectivity.

### EtherChannel member failure
One physical member of Port-channel 1 was shut down. The EtherChannel remained operational over the surviving member, and PC1-to-PC4 connectivity was maintained.

![EtherChannel member failure](./EtherChannel%20member%20failure.png)

![Connectivity during EtherChannel failure](./Connectivity%20during%20EtherChannel%20failure.png)

### STP path failover
Port-channel 1 was shut down to simulate loss of the primary path. Rapid PVST+ reconverged and moved the redundant access-layer link into forwarding state. Connectivity between PC1 and PC4 remained successful.

![STP failover](./STP%20failover.png)

![Connectivity during STP failover](./Connectivity%20during%20STP%20failover.png)

After the primary path was restored, the redundant link returned to its alternate/blocking state, confirming recovery to the normal topology.

## Verification

The following checks were used during the lab:

- `show vlan brief` — VLAN creation and access-port assignment.
- `show interfaces trunk` — trunk status and allowed VLANs.
- `show etherchannel summary` — EtherChannel state and LACP member status.
- `show spanning-tree vlan 10` (also VLANs 20 and 30) — root bridge, root port, designated port, and alternate port states.
- ICMP ping from PC1 to PC4 — end-to-end connectivity within VLAN 10.

**Observed results**
- Both EtherChannels reached the bundled state (`SU`), with member ports bundled (`P`).
- CORE-SW1 was the root bridge for VLANs 10, 20, and 30.
- ACCESS-SW2 showed the redundant Fa0/3 link as alternate/blocking during normal operation.
- EtherChannel member failure did not interrupt the tested PC1-to-PC4 connectivity.
- During primary-path failure, STP moved the redundant link to forwarding and PC1-to-PC4 ping remained successful.
- After restoration, STP returned Fa0/3 to alternate/blocking.

## Project Files

- [Download the Cisco Packet Tracer project](./Enterprise%20Switching%20%20EtherChannel%20and%20Spanning%20Tree%20Protocol%20(STP).pkt)
- [View the network topology](./network%20topology.png)

## Skills Demonstrated

VLAN configuration, access-port assignment, 802.1Q trunking, LACP EtherChannel, Rapid PVST+, STP root bridge election, Layer 2 loop prevention, redundancy, failover testing, troubleshooting, and Cisco IOS command-line verification.

## Lab Environment

- Cisco Packet Tracer
- Cisco Catalyst 2960-24TT switches
- PC-PT end devices
