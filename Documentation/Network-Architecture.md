# Network Architecture

## 1. Architecture Overview
The project implements a hierarchical campus network architecture designed to provide structured connectivity, scalability, and redundancy.

## 2. Network Layers

### Core Layer
- Provides connectivity between major network segments.
- Connects the campus distribution infrastructure to external networks.

### Distribution Layer
- Aggregates connections from access switches.
- Supports Layer 3 routing and network redundancy.

### Access Layer
- Provides connectivity to end-user devices.
- Connects PCs and other endpoint devices to the campus network.

## 3. Network Segmentation
The network uses VLANs to logically separate network segments and organize connected devices.

## 4. Network Redundancy
HSRP is used to provide gateway redundancy, while Rapid-PVST+ supports Layer 2 loop prevention.

## 5. Data Center Infrastructure
The topology includes a dedicated Data Center environment with Windows Server infrastructure and supporting network services.

## 6. Branch Connectivity
The design includes two branch network topologies connected as part of the overall network infrastructure.

## 7. Lab Environment
- PNETLab
- Cisco Network Devices
- Windows Server

