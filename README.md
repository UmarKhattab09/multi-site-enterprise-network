# Multi-Site Enterprise Network (Cisco Packet Tracer)

A simulated enterprise network connecting a headquarters and two branch offices over redundant WAN paths. It is designed to keep users connected when a gateway router or the primary WAN switch fails.

**Technologies:** Multi-Area OSPF · HSRPv2 · VLANs and 802.1Q trunking · Router-on-a-stick · Split-scope DHCP · PAT · Extended and standard ACLs · DNS/HTTP · SNMP

## Contents

- [Topology](#topology)
- [Key Features](#key-features)
- [IP Addressing](#ip-addressing)
- [How to Run](#how-to-run)
- [Verification](#verification)
- [Limitations and Next Steps](#limitations-and-next-steps)

## Topology

![Packet Tracer topology](topology.png)

### Logical view

```mermaid
flowchart TB
    WEB["Public Server<br/>8.8.8.8<br/>DNS + HTTP"] --- ISP["R-ISP"]
    ISP --- SW1["ISP-SW1 (primary)<br/>203.0.113.0/28"]
    ISP --- SW2["ISP-SW2 (backup, cost 100)<br/>192.51.100.0/28"]

    subgraph HQ["Headquarters - OSPF Area 0"]
        R1["HQ-R1<br/>Active: VLAN 10"]
        R2["HQ-R2<br/>Active: VLAN 20"]
        R3["HQ-R3<br/>Active: VLAN 30"]
        R4["HQ-R4<br/>Standby"]
        HSW1["HQ-SW1"]
        HSW2["HQ-SW2"]
        SNMP["SNMP-Server<br/>10.10.30.10"]
        R1 --- HSW1
        R2 --- HSW1
        R3 --- HSW2
        R4 --- HSW2
        HSW1 ---|"Trunk: VLANs 10, 20, 30"| HSW2
        HSW2 --- SNMP
    end

    subgraph B1["Branch 1 - OSPF Area 1"]
        BR1["BR1-R1 (ABR)"] --- BSW1["BR1-SW1"] --- PC1["Branch 1 PCs<br/>10.1.0.0/24"]
    end

    subgraph B2["Branch 2 - OSPF Area 2"]
        BR2["BR2-R1 (ABR)"] --- BSW2["BR2-SW1"] --- PC2["Branch 2 PCs<br/>10.2.0.0/24"]
    end

    SW1 --- R1 & R2 & R3 & R4 & BR1 & BR2
    SW2 -.- R1 & R2 & R3 & R4 & BR1 & BR2
```

Solid WAN lines are the primary path. Dotted lines are the backup path.

## Key Features

### Redundant WAN paths
Every site router connects to both ISP switches. An OSPF cost of `100` on the `ISP-SW2` path makes `ISP-SW1` preferred, and traffic moves to the backup path if the primary fails.

### Gateway redundancy and load sharing
Four HQ routers run HSRPv2 with `preempt`. Active gateway duties are split by VLAN, so more than one router forwards traffic during normal operation.

| VLAN | Name | Subnet | Virtual gateway | Active router |
| :--- | :--- | :--- | :--- | :--- |
| 10 | Staff | `10.10.10.0/24` | `10.10.10.1` | HQ-R1 |
| 20 | Sales | `10.10.20.0/24` | `10.10.20.1` | HQ-R2 |
| 30 | Servers_Mgmt | `10.10.30.0/24` | `10.10.30.1` | HQ-R3 (backup: HQ-R4) |

### Multi-Area OSPF

| Area | Networks |
| :--- | :--- |
| 0 (backbone) | WAN links, public server subnet, HQ VLANs |
| 1 | Branch 1 LAN, `10.1.0.0/24` (ABR: BR1-R1) |
| 2 | Branch 2 LAN, `10.2.0.0/24` (ABR: BR2-R1) |

User-facing LAN interfaces are set to `passive-interface`, so they do not send OSPF hellos to end devices.

### DHCP, DNS and HTTP
- Non-overlapping DHCP pools are split across the four HQ routers.
- Each branch router serves its own local pool.
- Clients use `8.8.8.8` for DNS and can open `company.com`, hosted on the public server.

### PAT with internal traffic exemption
The extended ACL `NAT_INTERNET` exempts internal `10.0.0.0/8` traffic from translation. Internet-bound traffic is translated to the router's public WAN address.

### SNMP monitoring
The SNMP server at `10.10.30.10` polls the routers and the switch management interfaces. Standard ACL `10` restricts SNMP access.

## IP Addressing

### Routers

All routers are Cisco 2911s. WAN subnets use `/28` masks and LAN subnets use `/24`.

| Router | WAN 1, primary (`G0/0`) | WAN 2, backup (`G0/1`) | LAN (`G0/2`) |
| :--- | :--- | :--- | :--- |
| HQ-R1 | `203.0.113.2` | `192.51.100.2` | `10.10.x.2` (subinterfaces) |
| HQ-R2 | `203.0.113.3` | `192.51.100.3` | `10.10.x.3` (subinterfaces) |
| HQ-R3 | `203.0.113.4` | `192.51.100.4` | `10.10.x.4` (subinterfaces) |
| HQ-R4 | `203.0.113.5` | `192.51.100.5` | `10.10.x.5` (subinterfaces) |
| BR1-R1 | `203.0.113.6` | `192.51.100.6` | `10.1.0.1` |
| BR2-R1 | `203.0.113.7` | `192.51.100.7` | `10.2.0.1` |

For HQ routers, `x` is the VLAN ID: 10, 20 or 30.

| R-ISP interface | Address | Connects to |
| :--- | :--- | :--- |
| `G0/0` | `8.8.8.1/24` | Public server |
| `G0/1` | `203.0.113.1/28` | ISP-SW1 |
| `G0/2` | `192.51.100.1/28` | ISP-SW2 (OSPF cost 100) |

### Servers and switches

| Device | Role | Address | Gateway |
| :--- | :--- | :--- | :--- |
| Public server | DNS and HTTP | `8.8.8.8/24` | `8.8.8.1` |
| SNMP-Server | Network monitoring | `10.10.30.10/24` | `10.10.30.1` |
| HQ-SW1 | HQ access switch | `10.10.30.6/24` | `10.10.30.1` |
| HQ-SW2 | HQ access switch | `10.10.30.7/24` | `10.10.30.1` |
| BR1-SW1 | Branch 1 access switch | `10.1.0.2/24` | `10.1.0.1` |
| BR2-SW1 | Branch 2 access switch | `10.2.0.2/24` | `10.2.0.1` |

## How to Run

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (built with version 9.0.1).
2. Download this repository and open `Project1.pkt`.
3. Wait for the link lights to turn green and for OSPF and HSRP to converge.
4. Run the checks below.

## Verification

### Show commands

| Command | Expected result |
| :--- | :--- |
| `show ip ospf neighbor` | Neighbors appear over both ISP switches |
| `show ip route ospf` | Intra-area (`O`) and inter-area (`O IA`) routes are present |
| `show standby brief` | Active and standby roles match the HSRP table |
| `show ip nat translations` | Internet sessions are translated; HQ-to-branch traffic is not |

### Functional tests

| Test | Steps | Expected result |
| :--- | :--- | :--- |
| Site-to-site | Ping a branch PC from an HQ PC | Replies received, no NAT entry created |
| Web access | Browse to `company.com` from any PC | Page loads |
| Gateway failover | Run a continuous ping to a branch PC from a VLAN 10 PC, then power off HQ-R1 | Another HQ router becomes active and pings resume |
| WAN failover | Run a continuous ping between sites, then power off ISP-SW1 | OSPF reroutes through ISP-SW2 and pings resume |
| SNMP | In the MIB Browser on SNMP-Server, query OID `.1.3.6.1.2.1.1.5` (sysName) using the `COMPANY_RO` community | The device hostname is returned |

## Limitations and Next Steps

This is a lab simulation, not a production deployment.

- **Single ISP router:** the WAN paths are redundant, but both end at `R-ISP`. A second ISP router would remove that single point of failure.
- **OSPF shared with the ISP:** this keeps the lab simple. A production design would normally use BGP or static routing at the provider edge.
- **Unencrypted site-to-site traffic:** IPsec tunnels between HQ and the branches would protect it.
- **SNMP community strings:** these are sent in plain text. SNMPv3 would add authentication and encryption.

## Author

**Raja Umar Khattab**
MS Computer Science candidate, Western Kentucky University
