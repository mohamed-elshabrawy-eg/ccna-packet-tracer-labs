# Lab 10: Standard & Extended ACLs

[← Back to all labs](../README.md)

## Objective

Control traffic with standard and extended access lists and apply them on the right interface in the right direction.

## Topology

_Topology diagram and device details are in the lab file (`10-acls.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- Standard ACLs (filter by source) placed near the destination
- Extended ACLs (protocol, source, destination, port) placed near the source
- Wildcard masks
- Applying ACLs to interfaces and verifying hit counts

## Key commands

```cisco
access-list 10 permit <host-or-network> <wildcard>
access-list 100 permit tcp <source> <wildcard> <destination> <wildcard> eq 80
access-list 100 deny ip any any
interface gi0/1
 ip access-group 100 in
show access-lists
show ip interface gi0/1
```

## Lab files

| File | Description |
|------|-------------|
| `10-acls.pkt` | Cisco Packet Tracer topology file |
| `10-acls.pdf` | Step-by-step walkthrough of the lab |
