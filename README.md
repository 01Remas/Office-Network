# Office-Network
Small Office Network design using Cisco Packet Tracer
Office Network Design – Cisco Packet Tracer

Project Overview

This project demonstrates the design and configuration of a small office network using Cisco Packet Tracer.

The network was designed to connect multiple devices and provide basic network services, including automatic IP address assignment and domain name resolution.

Network Components

* Router
* Network Switch
* Server
* Network Printer
* Client PCs

Network Configuration

Network Address: 192.168.10.0/24

Device	IP Address	Configuration
Router	192.168.10.1	Static
Server	192.168.10.2	Static
Printer	192.168.10.3	Static
Client PCs	DHCP	Automatic

Services Configured

1. DHCP

Configured DHCP on the server to automatically assign IP addresses to client computers.

2. DNS

Configured DNS to resolve the domain name www.office.local to the server IP address 192.168.10.2.

3. Network Connectivity

Used the Ping command to verify connectivity between network devices.

4. DNS Verification

Used the nslookup command to verify successful domain name resolution.

Testing and Results

The following tests were performed:

* Verified IP address assignment using ipconfig.
* Tested connectivity to the router, server, and printer using ping.
* Verified DNS resolution using nslookup.
* Confirmed successful network communication between devices.

Result: Network connectivity and the configured DHCP and DNS services were successfully tested in Cisco Packet Tracer.

Skills Gained

* IP Addressing and Subnetting
* DHCP Configuration
* DNS Configuration
* Network Troubleshooting
* Connectivity Testing
* Cisco Packet Tracer

Project File

Download Office-Network.pkt from this repository and open it using Cisco Packet Tracer to explore the network topology and configurations.

Tools Used

Cisco Packet Tracer

## Project Screenshots

The following screenshots demonstrate the network topology, server configurations, IP addressing, and connectivity tests.

- [View Network Topology](Screenshots/Network-Topology.png)
- [View DHCP Configuration](Screenshots/DHCP-Configuration.png)
- [View DNS Configuration](Screenshots/DNS-Configuration.png)
- [View IP Configuration](Screenshots/IP-Configuration.png)
- [View Connectivity Test](Screenshots/Connectivity-Test.png)
