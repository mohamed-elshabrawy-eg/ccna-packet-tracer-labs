# Lab 11: Device Management: SSH, NTP, Syslog & SNMP

[← Back to all labs](../README.md)

## Objective

Manage network devices securely and keep them observable: encrypted remote access, accurate time, central logging and monitoring.

## Topology

_Topology diagram and device details are in the lab file (`11-device-management.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- SSH access: domain name, RSA keys, local users, vty lines
- NTP for consistent time across devices
- Syslog to a central server
- SNMP for monitoring
- Verification of each service

## Key commands

```cisco
ip domain-name <domain>
crypto key generate rsa modulus 2048
username <user> privilege 15 secret <password>
line vty 0 4
 transport input ssh
 login local
ntp server <ntp-server-ip>
logging host <syslog-server-ip>
snmp-server community <community> ro
snmp-server host <nms-ip> version 2c <community>
show ip ssh
show ntp status
show logging
show snmp
```

## Lab files

| File | Description |
|------|-------------|
| `11-device-management.pkt` | Cisco Packet Tracer topology file |
| `11-device-management.pdf` | Step-by-step walkthrough of the lab |
