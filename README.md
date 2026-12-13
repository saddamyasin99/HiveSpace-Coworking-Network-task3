# HiveSpace-Coworking-Network-task3

## 1. Project Overview

This project is designed for HiveSpace Coworking using Cisco Packet Tracer.

The main purpose of this project is to create a small office network with three departments and enable communication between them through Inter-VLAN Routing.

The network uses VLANs, trunking, router sub-interfaces, and IP addressing.

## 2. Network Topology

The network consists of:

- One Cisco Router
- One Cisco Switch
- Front-Desk PCs
- Staff PCs
- Coworking PCs

### Network Connection

- Router GigabitEthernet0/0 connects to Switch FastEthernet0/7.
- Switch FastEthernet0/7 is configured as a trunk port.
- Each department is assigned a separate VLAN.
- Router sub-interfaces provide gateways for all three VLANs.

### Topology Diagram

```text
                 Cisco Router
                  Gig0/0
                     |
                     |
                Switch Fa0/7
                   TRUNK
                     |
          -----------------------
          |          |          |
       VLAN 10    VLAN 20    VLAN 30
      Front-Desk    Staff    Coworking
       Fa0/1-2     Fa0/3-4    Fa0/5-6
```

## 3. VLAN Configuration

| VLAN ID | VLAN Name | Switch Ports |
|---|---|---|
| 10 | Front-Desk | Fa0/1–Fa0/2 |
| 20 | Staff | Fa0/3–Fa0/4 |
| 30 | Coworking | Fa0/5–Fa0/6 |

## 4. IP Addressing Table

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Front-Desk PC 1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Front-Desk PC 2 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| Staff PC 1 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Staff PC 2 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| Coworking PC 1 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| Coworking PC 2 | 192.168.30.20 | 255.255.255.0 | 192.168.30.1 |

### Subnetting Information

All three departments use separate /24 networks.

- Network: 192.168.10.0/24
- Network: 192.168.20.0/24
- Network: 192.168.30.0/24

Subnet Mask: 255.255.255.0

Each network provides 254 usable host addresses.

## 5. Router Configuration

The router uses Router-on-a-Stick configuration.

Three sub-interfaces were created:

- GigabitEthernet0/0.10 – VLAN 10
- GigabitEthernet0/0.20 – VLAN 20
- GigabitEthernet0/0.30 – VLAN 30

Each sub-interface uses IEEE 802.1Q encapsulation and provides a default gateway for its VLAN.

## 6. Switch Configuration

Three VLANs were created on the switch:

- VLAN 10 – Front-Desk
- VLAN 20 – Staff
- VLAN 30 – Coworking

Access ports were assigned to their respective VLANs.

FastEthernet0/7 was configured as a trunk port allowing VLANs 10, 20, and 30.

## 7. Testing and Verification

The network was tested using ping commands between PCs in different VLANs.

| Source VLAN | Destination IP | Result |
|---|---|---|
| VLAN 10 | 192.168.20.10 | 3/4 replies |
| VLAN 10 | 192.168.30.20 | 3/4 replies |
| VLAN 20 | 192.168.10.10 | 4/4 replies |
| VLAN 20 | 192.168.30.10 | 3/4 replies |
| VLAN 30 | 192.168.10.20 | 3/4 replies |
| VLAN 30 | 192.168.20.20 | 4/4 replies |

Note: Initial ping requests timed out in some tests, but subsequent requests received replies. The saved outputs show 3 or 4 successful replies out of 4.

### Router Verification Commands

```cisco
show ip interface brief
show ip route
show running-config
```

### Switch Verification Commands

```cisco
show vlan brief
show running-config
show interfaces trunk
```

## 8. Troubleshooting Runbook

If a department cannot communicate with another department, follow these checks:

1. Check physical cable connections between the router and switch.
2. Verify VLAN creation and port assignments using `show vlan brief`.
3. Verify trunk configuration using `show interfaces trunk`.
4. Check router sub-interfaces using `show ip interface brief`.
5. Verify PC IP addresses, subnet masks, and default gateways.
6. Check routing table using `show ip route`.
7. Test connectivity again using ping commands.

## 9. Project Files

The repository contains the following files:

- `HiveSpace.pkt` – Cisco Packet Tracer network topology.
- `configs/router-config.txt` – Router configuration.
- `configs/switch-config.txt` – Switch configuration.
- `outputs/ping-tests.txt` – Inter-VLAN ping test results.
- `outputs/show-ip-interface-brief.txt` – Router interface status.
- `outputs/show-ip-route.txt` – Router routing table.

## 10. Conclusion

The HiveSpace Coworking network was configured using three VLANs and Router-on-a-Stick Inter-VLAN Routing.

The router provides communication between Front-Desk, Staff, and Coworking departments.

The project demonstrates basic networking concepts including VLAN configuration, trunking, router sub-interfaces, IP addressing, and network testing.


**Intern:** Saddam Yasin

**Field:** Networking
## Network Demonstration Video

A 2–3 minute demonstration of the
HiveSpace Coworking network in Cisco Packet Tracer.

Video Link: https://drive.google.com/file/d/1IEFlVyvsvjopFyRR4x97GmD0p7K36uhB/view?usp=drive_link
                           
    On a cold start, the first ping packet may time out while ARP resolves the destination MAC address. Subsequent ping packets receive replies successfully.
