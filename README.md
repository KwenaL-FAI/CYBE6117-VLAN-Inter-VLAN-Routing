# VLAN Configuration and Inter-VLAN Routing Using Cisco Packet Tracer

**Course:** CYBE 6117 – Network System Administration and Security

**Institution:** NATIONAL HIGHER POLYTECHNIC INSTITUTE | University of Bamenda | CENTER FOR CYBERSECURITY AND MATHEMATICAL CRYPTOLOGY
**Academic Year:** 2026/2027  
**Student:** KWENA LUCIEN FAI  
**Option:** Professional Masters In cybersecurity (PMC).

---

## 1. Project Overview

This project demonstrates the design, configuration and testing of a small enterprise network using Cisco Packet Tracer.

The practical focuses on Virtual Local Area Networks (VLANs), IEEE 802.1Q trunking, inter-VLAN routing using the router-on-a-stick method, and the deployment of basic DNS and HTTP services.

The network is divided into separate departments to improve logical segmentation and demonstrate communication between different VLANs.

## 2. Project Objectives

- Create and configure departmental VLANs.
- Assign switch ports to the appropriate VLANs.
- Configure an IEEE 802.1Q trunk between the switch and router.
- Implement inter-VLAN routing using router subinterfaces.
- Configure DNS and HTTP services.
- Verify network connectivity and service accessibility.
- Examine network packets and VLAN tagging in simulation mode.

## 3. Tools and Technologies

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960-24TT Switch
- Ethernet-connected PCs and server
- VLANs and IEEE 802.1Q
- Router-on-a-stick inter-VLAN routing
- DNS and HTTP services

## 4. Network Design and IP Addressing

The network consists of four VLANs representing different departments.

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Sales | 192.168.1.0/26 | 192.168.1.1 |
| 20 | Finance | 192.168.1.64/26 | 192.168.1.65 |
| 30 | IT | 192.168.1.128/26 | 192.168.1.129 |
| 99 | Management | 192.168.1.192/26 | 192.168.1.193 |

**Subnet mask:** 255.255.255.192

### 4.1 Assigned Device Addresses

| Device | VLAN | IP Address |
|---|---|---|
| PC-S1 | 10 | 192.168.1.10 |
| PC-S2 | 10 | 192.168.1.11 |
| PC-F1 | 20 | 192.168.1.70 |
| PC-IT1 | 30 | 192.168.1.130 |
| SRV1-WEB | 30 | 192.168.1.140 |
| SW1 Management | 99 | 192.168.1.250 |

## 5. Network Configuration

### 5.1 VLAN Configuration

Four VLANs were created on the Cisco 2960 switch:

- VLAN 10 – Sales
- VLAN 20 – Finance
- VLAN 30 – IT
- VLAN 99 – Management

Switch access ports were assigned to their respective departmental VLANs.

### 5.2 Trunk Configuration

A trunk link was configured between SW1 GigabitEthernet0/1 and R1 GigabitEthernet0/0.

The trunk carries traffic for the configured VLANs using IEEE 802.1Q tagging.

### 5.3 Inter-VLAN Routing

Inter-VLAN routing was implemented using the router-on-a-stick technique.

Subinterfaces were configured on the router for VLANs 10, 20, 30 and 99. Each subinterface was assigned the corresponding VLAN gateway address and configured with the appropriate `encapsulation dot1Q` command.

## 6. DNS and HTTP Services

The server SRV1-WEB was configured with the IP address `192.168.1.140`.

The following services were enabled:

- **HTTP:** Enabled to provide access to the web service.
- **DNS:** Enabled with an A record mapping `www.g1.lab` to `192.168.1.140`.

This allowed clients to access the web server using both its IP address and its domain name.

## 7. Testing and Verification

The following tests were performed:

| Test | Expected Result |
|---|---|
| Communication between PC-S1 and PC-S2 | Successful |
| Initial communication between different VLANs before routing | Unsuccessful |
| Communication between different VLANs after routing | Successful |
| Access to the web server using its IP address | Successful |
| DNS resolution of `www.g1.lab` | Successful |
| Access to the web server using its domain name | Successful |
| Traceroute to a device in another VLAN | Successful |

Packet Simulation was also used to inspect network traffic, including ARP, ICMP, DNS, TCP and HTTP packets, as well as the IEEE 802.1Q VLAN tag.


## 8. Practical Evidence

The following screenshots demonstrate key stages of the network configuration, testing and verification.

### 8.1 Completed Network Topology

![Completed Network Topology](screenshots/13-completed-network-topology.png)

### 8.2 VLAN Configuration

![VLAN Verification](screenshots/02-vlan-verification.png)

### 8.3 Inter-VLAN Connectivity

![Inter-VLAN Connectivity](screenshots/08-inter-vlan-connectivity.png)

### 8.4 DNS and HTTP Services

![HTTP Access by Domain](screenshots/11-http-access-by-domain.png)

### 8.5 Packet Simulation and VLAN Tagging

![Packet Simulation](screenshots/12-packet-simulation.png)

## 9. Learning Outcomes

Through this practical exercise, the following concepts were demonstrated:

- Logical network segmentation using VLANs.
- Access-port and trunk-port configuration.
- IEEE 802.1Q frame tagging.
- Inter-VLAN communication through router subinterfaces.
- DNS name resolution and HTTP service access.
- Network connectivity testing and packet inspection.

## 10. Project File

The complete Cisco Packet Tracer project is available in this repository:

`CYBE6117_VLAN_InterVLAN_Routing_Lab2_Kwena_Lucien_Fai.pkt`

Download the file and open it using Cisco Packet Tracer to inspect the topology and configurations.

---

**Author:** KWENA LUCIEN FAI  
**Course:** CYBE 6117  
**Institution:** NATIONAL HIGHER POLYTECHNIC INSTITUTE Bamenda. | CENTER FOR CYBERSECURITY AND MATHEMATICAL CRYPTOLOGY.
