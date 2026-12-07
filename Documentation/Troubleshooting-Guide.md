CCNA NETWORK TROUBLESHOOTING GUIDE

1. PROJECT INTRODUCTION

This document describes the troubleshooting procedures used in a two-router network configured using Cisco Packet Tracer.

The network contains two routers, two switches, and four end devices. DHCP is used for automatic IP assignment, while EIGRP provides dynamic routing between the two LAN networks.

2. NETWORK ADDRESSING

R1 LAN Interface: 192.168.0.1/24
R1 Router Link: 10.0.0.1/30

R2 LAN Interface: 192.168.1.1/24
R2 Router Link: 10.0.0.2/30

LAN 1 Network: 192.168.0.0/24
LAN 2 Network: 192.168.1.0/24

Router Link Network: 10.0.0.0/30

3. TROUBLESHOOTING COMMANDS

Interface Verification:
show ip interface brief

Routing Table Verification:
show ip route

EIGRP Neighbor Verification:
show ip eigrp neighbors

DHCP Verification:
show ip dhcp binding

Protocol Verification:
show ip protocols

Connectivity Testing:
ping

4. COMMON NETWORK ISSUES

ISSUE 1: INTERFACE DOWN

Possible Cause:
Router interface may be administratively shut down.

Diagnostic Command:
show ip interface brief

Solution:
Enter the interface configuration mode and use no shutdown.

ISSUE 2: INCORRECT IP ADDRESS

Possible Cause:
Incorrect IP address or subnet mask.

Diagnostic Command:
show ip interface brief

Solution:
Verify and correct the interface IP address and subnet mask.

ISSUE 3: DHCP NOT ASSIGNING IP ADDRESS

Possible Cause:
Incorrect DHCP pool configuration or interface connectivity.

Diagnostic Commands:
show ip dhcp pool
show ip dhcp binding

Solution:
Verify the DHCP network and default-router settings.

ISSUE 4: EIGRP NEIGHBOR NOT FORMING

Possible Cause:
Incorrect AS number, network statement, or router link configuration.

Diagnostic Commands:
show ip eigrp neighbors
show ip protocols

Solution:
Verify that both routers use the same EIGRP AS number and that their router-link interfaces are correctly configured and active.

ISSUE 5: NETWORK CONNECTIVITY FAILURE

Possible Cause:
Incorrect addressing, missing routes, or interface problems.

Diagnostic Commands:
ping
show ip route
traceroute

Solution:
Check the IP configuration, interface status, and routing table.

5. VERIFICATION PROCEDURE

1. Verify router interfaces.
2. Verify DHCP address assignment.
3. Verify EIGRP neighbor formation.
4. Check routing table entries.
5. Test connectivity between devices in different LAN networks.

6. CONCLUSION

This project provides practical experience in router configuration, DHCP, EIGRP dynamic routing, and network troubleshooting using Cisco Packet Tracer.

The troubleshooting process demonstrates how network administrators identify connectivity problems and verify network configurations.
