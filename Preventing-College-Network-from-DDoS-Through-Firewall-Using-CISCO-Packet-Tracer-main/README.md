
This project analyzes and implements a secure university network topology using **Cisco Packet Tracer**, focusing on protection against **Distributed Denial-of-Service (DDoS) attacks** using firewalls.

The network simulates various campus environments (academic blocks, hostel areas, labs, and servers) and demonstrates how firewall configurations can mitigate DDoS threats while ensuring normal functionality.

---

## 📌 Project Overview

**Title:** Prevention of DDoS Attack Through Firewall in University Network: An Analysis
**Institution:** Birla Institute of Technology, Mesra (Patna Campus)
**Course:** Bachelor of Computer Applications
**Year:** 2023

**Team Members:**

* Shruti Singh (BCA/15009/20)
* Sarvesh Agrawal (BCA/15010/20)
* Rajesh Raj (BCA/15039/20)
* Satyam Kumar (BCA/15036/20)

---

## ✅ Objectives

* Design a university network topology using Cisco Packet Tracer
* Implement a firewall to prevent DDoS attacks
* Configure devices such as routers, switches, servers, wireless routers, and hosts
* Simulate DDoS attacks and observe firewall prevention
* Test DNS and Web server accessibility under protected and unprotected environments

---

## 🏛️ Network Design

The university network includes:

### 🏫 Campus Area

* Academic Block A & B
* Library
* LAB
* IT Consulting
* Server Center

### 🏠 Hostel Area

* Boys Hostel
* Girls Hostel

### 🔌 Devices Used

| Device                               | Quantity |
| ------------------------------------ | -------- |
| Wired Routers (1841)                 | 4        |
| Wireless Routers (Home Router-PT-AC) | 7        |
| Switches (2960-24TT)                 | 3        |
| Web Server                           | 1        |
| DNS Server                           | 1        |
| PCs                                  | 15       |
| Laptops                              | 12       |
| Smartphones                          | 4        |

---

## ⚙️ Tools & Requirements

* Cisco Packet Tracer
* 8 GB RAM (recommended)
* 16 GB storage
* Processor with 11,000+ CPU score
* Windows/Linux/Mac system

---

## 🧱 Key Configurations

* **IP addressing** for all hosts and servers
* **RIP routing** for router communication
* **Wireless SSID & Passwords** configured across departments
* **Firewall rules** implemented to protect internal network
* **Web and DNS server setup** for service testing

---

## 🛡️ DDoS Simulation

Two attack scenarios were performed:

1. **Without Firewall** (Campus side)
2. **With Firewall** (Hostel side)

Traffic flooding using:

```
ping -n 111 192.168.3.2
```

✅ Firewall successfully blocked malicious traffic when enabled.

---

## 📊 Results

* Successful packet transmission across the network
* DNS and Web servers responded correctly
* Firewall blocked simulated DDoS traffic
* Secure connectivity in hostel area vs. campus area

---

## 📌 Conclusion

The project proves that:

* Firewalls are effective in mitigating internal DDoS attacks
* Cisco Packet Tracer provides a practical simulation environment
* Network segmentation + routing protocols enhance security

---

## 🚀 Future Scope

* Integration with IDS/IPS systems
* Use of machine learning for traffic monitoring
* Cloud-based DDoS mitigation
* Enhanced routing & auto-scaling security rules

---

## 📂 Repository Contents

```
├── /Project Files
│   ├── REPORT PREVENT of DDoS THROUGH FIREWALL.pdf
│   ├── Network Topology (Packet Tracer File)
│   ├── Screenshots & Configs
└── README.md
```


