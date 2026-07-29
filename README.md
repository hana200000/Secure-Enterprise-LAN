# 🛡️ Secure Enterprise LAN Architecture

## 📖 Project Overview
This project demonstrates the design, deployment, and configuration of a secure enterprise Local Area Network (LAN)[cite: 1]. It implements a multi-layered security architecture with logical segmentation, secure communication protocols, and intrusion detection systems to isolate traffic and protect against unauthorized access[cite: 1].

## 🎯 Objectives
- **Network Segmentation:** Isolate traffic between zones using VLANs and Virtual Switches[cite: 1].
- **Security Services:** Deploy secure communication services including TLS, HTTPS, WAF, and RADIUS[cite: 1].
- **Intrusion Detection & Firewall:** Protect internal network zones against unauthorized access using firewall rules and IDS[cite: 1].

## 🏗️ Network Topology
The virtual environment consists of four main components[cite: 1]:
- **Security Gateway (Firewall/IDS):** Filters all inbound and outbound traffic, running Snort IDS to detect intrusions in real time[cite: 1].
- **Web Server VM (PCB):** Hosts a secure Apache web server with TLS/HTTPS and ModSecurity WAF enabled[cite: 1].
- **Management VM (PCA):** Administrative node used for traffic monitoring via Wireshark and verifying security policy enforcement[cite: 1].
- **Attacker VM (Kali Linux):** Simulated adversary used to launch test attacks and verify firewall rules, IDS alerts, and WAF defenses[cite: 1].

## 🔒 Key Security Implementations

### 1. Logical Segmentation & Firewall
- **VLANs & VACLs:** VLAN 10 dedicated for Web Servers and VLAN 20 for Internal Users[cite: 1]. VLAN Access Control Lists (VACLs) are enforced on the virtual switch to restrict inter-VLAN communication[cite: 1].
- **iptables:** Deployed on the Gateway VM to drop all unauthorized traffic from untrusted zones (e.g., ICMP pings blocked)[cite: 1].

### 2. Intrusion Detection System (IDS)
- **Snort IDS:** Deployed on the Gateway VM to inspect all network traffic entering or leaving the internal zone[cite: 1]. Generates real-time alerts for suspicious activity from the attacker VM[cite: 1].

### 3. Web & Application Security
- **End-to-End Encryption:** TLS encryption configured using OpenSSL certificates, forcing all HTTP traffic to HTTPS[cite: 1].
- **ModSecurity WAF:** Inspects and filters HTTP requests against OWASP rule sets, protecting against command-based attacks like SQL Injection, XSS, and Remote Code Execution[cite: 1]. 

### 4. Wireless Authentication
- **802.1X Auth:** Replaced shared-key (PSK) authentication with enterprise-grade per-user credential verification using a FreeRADIUS server[cite: 1].

### 5. Traffic Analysis
- **Deep Inspection:** Wireshark utilized on the Management VM to capture and inspect traversing packets, validating end-to-end encryption and policy enforcement[cite: 1].

## 👥 Team
- Mohamed Ahmed
- Hana Emad
- Habiba Ehab
- Youssef Bassem
- Mark Bassem

*Supervised by:* Dr. Marwa[cite: 1]
