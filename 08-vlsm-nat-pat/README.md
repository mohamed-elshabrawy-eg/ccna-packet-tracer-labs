# Lab 08: VLSM Addressing Plan & NAT/PAT

[← Back to all labs](../README.md)

## Objective

Design a VLSM addressing plan for a multi-subnet network, then give the internal hosts internet access through NAT and PAT on the edge router.

## Topology

_Topology diagram and device details are in the lab file (`08-vlsm-nat-pat.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- VLSM subnetting and address planning
- Static and dynamic NAT
- PAT (NAT overload) on the outside interface
- Inside/outside interface roles and NAT verification

## Key commands

```cisco
access-list 1 permit <inside-network> <wildcard>
ip nat inside source list 1 interface gi0/0 overload
interface gi0/1
 ip nat inside
interface gi0/0
 ip nat outside
show ip nat translations
show ip nat statistics
```

## Lab files

| File | Description |
|------|-------------|
| `08-vlsm-nat-pat.pkt` | Cisco Packet Tracer topology file |
| `08-vlsm-nat-pat.pdf` | Step-by-step walkthrough of the lab |
