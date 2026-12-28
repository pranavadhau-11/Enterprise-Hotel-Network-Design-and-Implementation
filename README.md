# 🏨 Enterprise Hotel Management Network Design & Implementation

## 📌 Project Overview

This project focuses on designing and implementing an enterprise-level hotel network infrastructure using **Cisco Packet Tracer**.

The network is designed to connect multiple departments across three floors of a hotel. It uses VLAN segmentation, inter-router connectivity, dynamic routing and wireless networking to provide organized and scalable network communication.

The main objective is to establish reliable communication between different hotel departments while maintaining logical network segmentation.

---

## 🎯 Project Objectives

- Design a multi-floor enterprise hotel network.
- Implement department-wise VLAN segmentation.
- Configure routing between three floor routers.
- Establish communication between different VLAN networks.
- Configure switching and trunk links.
- Provide wired and wireless network connectivity.
- Verify network communication and routing.
- Perform network troubleshooting and testing.

---

## 🏢 Network Architecture

The hotel network is divided into three floors.

### 1st Floor
- Reception Department
- Store Department
- Logistics Department

### 2nd Floor
- Sales Department
- Human Resources (HR)
- Finance Department

### 3rd Floor
- IT Department
- Administration Department

---

## 🌐 VLAN Configuration

Each department is assigned a separate VLAN to improve network organization and logical segmentation.

| VLAN ID | Department | Network Address |
|---|---|---|
| 10 | Reception | 192.168.1.0/24 |
| 20 | Store | 192.168.2.0/24 |
| 30 | Logistics | 192.168.3.0/24 |
| 40 | Sales | 192.168.4.0/24 |
| 50 | HR | 192.168.5.0/24 |
| 60 | Finance | 192.168.6.0/24 |
| 70 | IT | 192.168.7.0/24 |
| 80 | Administration | 192.168.8.0/24 |

---

## 🔧 Technologies & Tools Used

- Cisco Packet Tracer
- VLAN Configuration
- IP Addressing and Subnetting
- Router Configuration
- Switch Configuration
- OSPF Dynamic Routing
- DHCP
- Wireless Networking
- Network Troubleshooting
- ICMP / Ping Testing

---

## 🖥️ Network Topology

The network contains three routers connected through point-to-point transit networks.

### Complete Network Topology

![Complete Network Topology](images/01-full-topology.png)

### Core Router Connectivity

![Core Routing Mesh](images/02-core-routing-mesh.png)

### Floor-wise Network Design

![Floor 1 and Floor 2](images/03-floor1-floor2-details.png)

![Floor 3](images/04-floor3-details.png)

---

## ⚙️ Network Configuration

### Router Configuration
- Configured router interfaces.
- Assigned IP addresses to router interfaces.
- Established inter-router connectivity.
- Configured OSPF routing, if applicable.

### Switch Configuration
- Created department-wise VLANs.
- Assigned switch ports to respective VLANs.
- Configured trunk links where required.
- Connected end devices such as PCs and printers.

### Wireless Configuration
- Connected wireless access points.
- Configured wireless clients.
- Tested wireless connectivity.

### DHCP Configuration
- Configured DHCP for automatic IP address allocation, where implemented.
- Verified IP allocation on client devices.

---

## 🧪 Testing & Verification

The following tests are used to verify network functionality:

| Test | Purpose |
|---|---|
| `show vlan brief` | Verify VLAN creation and port assignments |
| `show ip route` | Verify routing table |
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `ping` | Test network connectivity |
| DHCP verification | Check automatic IP allocation |

### Verification Screenshots

**VLAN Verification**

![VLAN Verification](images/verification/show-vlan-brief.png)

**Routing Table**

![Routing Table](images/verification/show-ip-route.png)

**OSPF Neighbor Verification**

![OSPF Neighbors](images/verification/show-ip-ospf-neighbor.png)

**Ping Test Results**

![Ping Results](images/verification/ping-test-results.png)

---

## 📚 Key Learning Outcomes

- Understanding enterprise network architecture.
- Practical implementation of VLAN segmentation.
- Router-to-router communication.
- Dynamic routing concepts.
- Switch port and trunk configuration.
- Wireless network integration.
- Network troubleshooting and verification.

---

## 👨‍💻 Author

**Pranav Ravindra Adhau**

Mechanical Engineering Graduate | Aspiring Network Engineer

**Project:** Enterprise Hotel Management Network Design & Implementation

**Platform:** Cisco Packet Tracer

---

⭐ If you find this project useful, feel free to explore the configurations.
