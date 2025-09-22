OSPF with NAT/PAT for Multi-Site Connectivity

## 📌 Overview
This project builds a **two-site enterprise network** in Cisco Packet Tracer connected via an ISP.  
Both HQ sites use the same LAN subnet (`192.168.1.0/24`), requiring **NAT and PAT** to enable communication.  

Key features:
- **HQ1 Router:** Static NAT publishes the internal server (`192.168.1.10`) as `172.16.100.10`.
- **HQ2 Router:** PAT overload translates local PCs (`192.168.1.5`, `192.168.1.6`) to the WAN IP for outbound traffic.
- **ISP Router:** OSPF backbone between HQ1 and HQ2 to exchange routing information dynamically.
- **Switches + End Devices:** PCs at HQ2 reach the server at HQ1 using NAT/PAT + OSPF routing.

---

## ⚙️ Technologies
- **OSPF (Area 0)** for dynamic routing  
- **Static NAT** (server publishing)  
- **PAT (overload)** for client access  
- **Cisco Packet Tracer 8.x**

---

## 🧪 Validation
- PCs at HQ2 successfully ping the server at HQ1 using the global IP `172.16.100.10`.
- `show ip route` confirms OSPF propagation of the NAT subnet.  
- `show ip nat translations` shows both static and dynamic NAT/PAT entries.  

---

## 🎯 Learning Outcomes
- Applying **OSPF** for multi-site routing  
- Handling **overlapping private subnets**  
- Configuring **NAT & PAT** for enterprise scenarios  
- End-to-end **troubleshooting and verification** in Cisco Packet Tracer
