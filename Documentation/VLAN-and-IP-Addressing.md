# VLAN & IP Addressing Scheme

## 1. Overview
The campus network uses VLAN segmentation to logically separate departments, network services, and management traffic across the university buildings and Data Center.

## 2. Left Building

| VLAN ID | Department |
|---|---|
| 10 | Administration |
| 20 | Human Resources (HR) |
| 30 | Finance |
| 40 | Student Affairs |

## 3. Right Building

| VLAN ID | Department |
|---|---|
| 50 | Academic Affairs |
| 60 | Information Technology (IT) |
| 70 | Library |
| 80 | Computer Labs |

## 4. Data Center

| VLAN ID | Service | Description |
|---|---|---|
| 110 | DC & DNS | Domain Controller and DNS Services |
| 120 | AAA | Authentication, Authorization & Accounting |
| 130 | DHCP | Dynamic Host Configuration Protocol |
| 140 | SYSLOG | Centralized Network Logging |

## 5. Network Management

| VLAN ID | Name | Purpose |
|---|---|---|
| 100 | Network Management | Management of network infrastructure devices |

## 6. Gateway Redundancy
HSRP is implemented to provide default gateway redundancy.

- HSRP Virtual IP: 192.168.1.254

## 7. Summary
The VLAN structure provides logical segmentation for university departments, Data Center services, and network management, supporting an organized and scalable campus network architecture.

*Note: Department names represent a proposed logical organization for this lab environment. Service assignments follow the implemented lab design.*
