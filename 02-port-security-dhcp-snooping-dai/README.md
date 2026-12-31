# Lab 02: Port Security, DHCP Snooping & Dynamic ARP Inspection

[← Back to all labs](../README.md)

## Objective

Harden access ports and protect the Layer 2 network against rogue devices, rogue DHCP servers and ARP spoofing.

## Topology

_Topology diagram and device details are in the lab file (`02-port-security-dhcp-snooping-dai.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- Port security: maximum MAC addresses, sticky learning, violation modes
- DHCP snooping: trusted and untrusted ports, VLANs, rate limiting
- Dynamic ARP Inspection on top of the DHCP snooping binding table
- Recovering an err-disabled port

## Key commands

```cisco
interface fa0/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
ip dhcp snooping
ip dhcp snooping vlan 10
interface gi0/1
 ip dhcp snooping trust
ip arp inspection vlan 10
interface gi0/1
 ip arp inspection trust
show port-security interface fa0/1
show ip dhcp snooping binding
show ip arp inspection
```

## Lab files

| File | Description |
|------|-------------|
| `02-port-security-dhcp-snooping-dai.pkt` | Cisco Packet Tracer topology file |
| `02-port-security-dhcp-snooping-dai.pdf` | Step-by-step walkthrough of the lab |
