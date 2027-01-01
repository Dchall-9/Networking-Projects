OVERVIEW

This project consists of 2 LANs that receive IP addresses using DHCP with 2 separate routers. Both LANs use one DNS server and are able to communicate using OSPF

There are 4 PCs, 3 Switches, 2 Routers and 1 DNS server

DHCP is enabled on both routers to assign IP addresses, default gateways and a DNS server to their LAN

VERIFICATION 

To test DNS resolution the "nslookup" command was used on the PCs on each LAN
Connectivity between both LANs was verified using ping commands on the PCs from one LAN to another 
Default gateway connectivity was verified using ping commands on PC
OSPF adjacencies were verified using "show ip ospf neighbor" command
Routes from one LAN to another were verified using "show ip route" command on router

CONCEPTS

Dynamic Host Configuration Protocol (DHCP)
Open Shortest Path First (OSPF) Routing
Domain Name System (DNS)
Inter-LAN Routing
IPv4 Addressing and Subnetting
Default Gateway Configuration
OSPF Neighbor Adjacency
Routing Table Verification 
Network Connectivity Testing
Network Troubleshooting
