# Lab 06: OSPFv2 Single-Area & Multi-Area

[← Back to all labs](../README.md)

## Objective

Bring up OSPFv2 adjacencies in a single area, then extend the design to multiple areas and tune the protocol.

## Topology

_Topology diagram and device details are in the lab file (`06-ospfv2.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- OSPFv2 single-area configuration
- Multi-area design with area 0 as the backbone
- Router ID, network statements and passive interfaces
- DR/BDR election and interface cost
- Neighbor and routing-table verification

## Key commands

```cisco
router ospf 1
 router-id <router-id>
 network <network> <wildcard> area 0
 network <network> <wildcard> area 1
 passive-interface gi0/0
interface gi0/1
 ip ospf cost <cost>
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
```

## Lab files

| File | Description |
|------|-------------|
| `06-ospfv2.pkt` | Cisco Packet Tracer topology file |
| `06-ospfv2.pdf` | Step-by-step walkthrough of the lab |
