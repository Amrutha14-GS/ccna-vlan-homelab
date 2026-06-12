# CCNA Home Lab - Multi-VLAN Network with Inter-VLAN Routing

## Overview

This project demonstrates VLAN segmentation, 802.1Q trunking, and Router-on-a-Stick inter-VLAN routing using Cisco Packet Tracer.

## Network Design

| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 10 | Management | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Sales | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |

## Devices Used

- 1 Cisco 2911 Router
- 2 Cisco 2960 Switches
- 5 PCs
- Copper Straight-Through Cables

## Features Implemented

- VLAN Creation
- Access Port Configuration
- 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- Connectivity Verification

## Verification

Successful tests:

- PC IT1 → PC Mgmt1
- PC IT1 → PC Sales
- VLAN 10 Gateway Reachable
- VLAN 20 Gateway Reachable
- VLAN 30 Gateway Reachable

All pings completed successfully.

## Files

- vlan-home-lab.pkt
- router0-config.txt
- switch1-config.txt
- switch2-config.txt
- screenshots/

## Skills Demonstrated

- VLAN Configuration
- Trunk Configuration
- Subinterfaces
- Inter-VLAN Routing
- Troubleshooting
- Cisco IOS CLI