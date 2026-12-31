# Lab 03: STP, Rapid PVST+, PortFast & BPDU Guard

[← Back to all labs](../README.md)

## Objective

Control the Layer 2 loop-free topology, choose the root bridge deliberately, and speed up access-port convergence without opening the door to loops.

## Topology

_Topology diagram and device details are in the lab file (`03-stp-rapid-pvst.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- Root bridge election with bridge priority
- Port roles, port states and path selection
- Rapid PVST+ as the spanning-tree mode
- PortFast and BPDU Guard on access ports
- Verification of topology and port roles

## Key commands

```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
spanning-tree vlan 10 priority 4096
interface range fa0/1-10
 spanning-tree portfast
 spanning-tree bpduguard enable
show spanning-tree
show spanning-tree vlan 10
```

## Lab files

| File | Description |
|------|-------------|
| `03-stp-rapid-pvst.pkt` | Cisco Packet Tracer topology file |
| `03-stp-rapid-pvst.pdf` | Step-by-step walkthrough of the lab |
