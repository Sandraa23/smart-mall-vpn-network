# Smart Mall Network with IPsec VPN & IoT Integration  
**Computer Networks Course Project – November 2025 | Cisco Packet Tracer**

### Project Overview
Designed a secure multi-branch shopping mall network using **site-to-site IPsec VPN** over the public Internet. Headquarters can centrally monitor and remotely control IoT devices (smart lights, ACs, CCTV, smoke detectors) across all branches with full encryption.

### Key Features Implemented
- Site-to-site IPsec VPN with ESP-3DES encryption and MD5-HMAC
- IKE Phase 1 & Phase 2 (ISAKMP policy + transform-set + crypto map)
- Pre-shared key authentication
- Access-lists defining encrypted traffic between HQ (172.16.1.0/24) and Branch (192.168.10.0/24)
- Static + default routing via ISP
- DHCP server for automatic IP assignment
- Wireless access points (WRT300N) connecting all IoT devices
- Real-time remote monitoring and control from HQ

### Network Topology
![Smart Mall Network Topology](topology.png)

### Full Working Simulation
Download and open in Cisco Packet Tracer:  
[smart-mall-network.zip](smart-mall-network.zip) *(complete working .pkt file inside)*

