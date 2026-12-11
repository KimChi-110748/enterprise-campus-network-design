# Enterprise Campus Network Design

A multi-floor enterprise network designed and simulated in **Cisco Packet Tracer**.
The building has four floors. Each floor has its own Layer 3 switch and router,
and every department is separated into its own VLAN.

![Packet Tracer topology](Enterprise_network_project.png)

## Topology

| Floor | Departments (VLAN) | Distribution | Router |
|-------|--------------------|--------------|--------|
| 1 | Management (10), Research (20), HR (30) | 3650-24PS L3 switch | 2911 |
| 2 | Marketing (40), Accounting (50), Finance (60) | 3650-24PS L3 switch | 2911 |
| 3 | Logistics (70), Customer (80), Guest (90) | 3650-24PS L3 switch | 2911 |
| 4 | Admin (100), ICT (110), Servers (120) | 3650-24PS L3 switch | 2911 |

Each department has a 2960-24TT access switch, a PC, a printer and a wireless access point.
The 4 floor routers are linked together in a ring. Every L3 switch has
uplinks to two routers for redundancy.

**Server farm (VLAN 120):** DHCP server, Email server, HTTP server.

### Logical diagram

![Logical diagram](Bank%20Network%20Topology.drawio%20(1).png)

## Features

- **VLAN segmentation:** one VLAN per department
- **Inter-VLAN routing:** SVIs on the Layer 3 switches
- **Centralised DHCP:** `ip helper-address` on every SVI forwards requests to the DHCP server
- **OSPF (process 10, area 0):** dynamic routing between L3 switches and routers over /30 point-to-point links
- **Trunking:** 802.1Q trunks between access, distribution and router layers
- **Port security:** access ports limited to 2 MAC addresses, sticky learning, shutdown on violation
- **Basic device hardening:** hostnames, MOTD banners, console/VTY passwords, SSH (RSA 1024), `service password-encryption`

## Addressing (Floors 3–4 example)

| VLAN | Name | Subnet | Gateway |
|------|------|--------|---------|
| 70 | Logistics | 192.168.11.128/26 | 192.168.11.129 |
| 80 | Customer | 192.168.11.192/26 | 192.168.11.193 |
| 90 | Guest | 192.168.12.0/26 | 192.168.12.1 |
| 100 | Admin | 192.168.12.64/26 | 192.168.12.65 |
| 110 | ICT | 192.168.12.128/26 | 192.168.12.129 |
| 120 | Servers | 192.168.12.192/26 | 192.168.12.193 |

Router links: `10.10.10.40/30`, `10.10.10.44/30`

## Files

| File | Purpose |
|------|---------|
| `Enterprise_network_project.png` | Packet Tracer topology |
| `Bank Network Topology.drawio (1).png` | Logical diagram (draw.io) |
| `config core layer.txt` | Base config for core router |
| `en.txt` | Base config for Layer 3 switch |
| `sw config.txt` | Base config for Layer 2 access switch |
| `vlan.txt` | VLAN creation + SVIs + DHCP relay |
| `vlan right.txt` | DHCP helper-address update |
| `conf vlan.txt` | Access port + port-security config |
| `conf trunk.txt` | Trunk ports on L3 switch |
| `conf ospf.txt` | OSPF routing |

## Tools

- Cisco Packet Tracer
- draw.io

> ⚠️ This is a lab project. The configs use the demo password `cisco`. Don't reuse them on real equipment.
