# Lab 01: VLANs, Trunking & Inter-VLAN Routing

[← Back to all labs](../README.md)

## Objective

Segment a switched network into separate VLANs, carry the VLANs between switches over 802.1Q trunk links, and route traffic between them with a router on a stick.

## Topology

_Topology diagram and device details are in the lab file (`01-vlan-trunking.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- VLAN creation and access port assignment
- Trunk ports and 802.1Q encapsulation, allowed VLAN lists
- Inter-VLAN routing with router subinterfaces (router on a stick)
- Verification of VLANs, trunks and the routing table

## Key commands

```cisco
vlan 10
 name <vlan-name>
interface range fa0/1-10
 switchport mode access
 switchport access vlan 10
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface gi0/0.10
 encapsulation dot1Q 10
 ip address <gateway-ip> <mask>
show vlan brief
show interfaces trunk
show ip route
```

## Lab files

| File | Description |
|------|-------------|
| `01-vlan-trunking.pkt` | Cisco Packet Tracer topology file |
| `01-vlan-trunking.pdf` | Step-by-step walkthrough of the lab |
