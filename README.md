# Enterprise Campus Network Design & Implementation

**A Multi-Building Enterprise Campus Network Lab using PNETLab**

## Project Overview

This project demonstrates the design and implementation of an enterprise campus network infrastructure for a university environment.

The network includes multiple campus buildings, a dedicated Data Center, network segmentation, routing, redundancy, and centralized Windows Server services.

The project was implemented and documented using PNETLab.

## Network Architecture

The infrastructure consists of:

- Two campus buildings with separate departmental VLANs.
- A centralized Data Center.
- Dedicated Network Management VLAN.
- Redundant network gateways.
- Centralized network services.

## Network Topology

### Main Campus Network
![Campus Network](Campuse-Network.JPG)

### Branch 1
![Branch 1](Branch1.JPG)

### Branch 2
![Branch 2](Branch2.JPG)

### Data Center
![Data Center](Data-center.JPG)

## Technologies & Protocols

| Category | Technologies |
|---|---|
| Switching | VLANs, Trunking, EtherChannel |
| Routing | Inter-VLAN Routing, OSPF |
| Redundancy | HSRP, Rapid-PVST+ |
| Server Infrastructure | Windows Server |
| Network Services | Active Directory, DNS, DHCP, AAA, SYSLOG |
| Network Management | Management VLAN |

## VLAN Distribution

| Network Segment | VLAN IDs |
|---|---|
| Left Building | 10, 20, 30, 40 |
| Right Building | 50, 60, 70, 80 |
| Network Management | 100 |
| Data Center | 110, 120, 130, 140 |

### Data Center Services

| VLAN | Service |
|---|---|
| 110 | Domain Controller & DNS |
| 120 | AAA |
| 130 | DHCP |
| 140 | SYSLOG |

## Project Documentation

Detailed technical documentation is available below:

- [Network Architecture](Documentation/Network-Architecture.md)
- [VLAN & IP Addressing](Documentation/VLAN-and-IP-Addressing.md)
- [Routing & Redundancy](Documentation/Routing-and-Redundancy.md)
- [Data Center Services](Documentation/Data-Center-Services.md)

## Configuration Files

Device-oriented Cisco IOS-style configuration baselines and templates are organized by network layer:

- [VLAN Database](Configurations/01-VLAN-Database.cfg)
- [Access Switches](Configurations/Access-Switches/)
- [Distribution Switches](Configurations/Distribution-Switches/)
- [Core Switches](Configurations/Core-Switches/)
- [Edge Router](Configurations/Edge-Router/)
- [Data Center Access Switches](Configurations/Data-Center-Access-Switches/)

**Configuration note:** These files document the intended device roles and provide configuration baselines/templates. Interface IDs, IP addressing, routing parameters, HSRP groups, and other topology-specific values must be checked against the actual lab before applying. Commented examples and placeholders are not complete, ready-to-deploy configurations.

## Lab Environment

- **Platform:** PNETLab
- **Network Devices:** Cisco IOL L2 and IOL L3
- **Server Platform:** Windows Server

## Project Scope

The project covers network design, implementation, logical segmentation, routing, redundancy, and centralized Data Center services.

## Author

**Ahmed Abouzeid**

[GitHub Profile](https://github.com/abouzeidahmed)
