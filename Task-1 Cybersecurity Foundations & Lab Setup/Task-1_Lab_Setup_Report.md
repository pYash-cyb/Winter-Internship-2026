# Task 1: Lab Setup & Cybersecurity Foundations Report

**Name:** Yash Patel  
**Intern ID:** APSPL2652401  
**Date:** 19 December, 2026  
**Program:** ApexPlanet Software Pvt. Ltd. — Cybersecurity & Ethical Hacking Internship  

---

## 1. Objective

Configure an isolated, reproducible penetration-testing laboratory using Oracle VirtualBox, verify network connectivity between the attacker VM (Kali Linux) and target VM (Metasploitable2), validate packet capture visibility with Wireshark, and document foundational Linux, networking, and cryptography concepts.

---

## 2. Virtual Lab Architecture

| Component | Role | OS / Platform | Network Mode |
|---|---|---|---|
| **Attacker Machine** | Reconnaissance, scanning, traffic analysis, exploitation | Kali Linux (`yash@YashPatel`) | VirtualBox Host-Only Adapter + NAT |
| **Target Machine** | Intentionally vulnerable assessment host | Metasploitable2 (`Linux 2.6.24-16-server`) | VirtualBox Host-Only Adapter (`192.168.56.4`) |
| **Hypervisor** | Virtualization & private lab isolation | Oracle VirtualBox | Isolated Lab (`192.168.56.0/24`) |

---

## 3. Environment Verification & Evidence

### 3.1 Kali Linux Attacker VM
Kali Linux was installed and configured in Oracle VirtualBox as the primary security testing workstation (`yash@YashPatel`). Terminal access, package repositories, and built-in security toolsets (Nmap, Wireshark, Burp Suite, Netcat, OpenSSL) were verified.

![Kali Linux VM Terminal Setup](./Lab_Setup_Screenshots/kali_linux_screenshot.png)

### 3.2 Metasploitable2 Target VM
Metasploitable2 was deployed as an isolated target virtual machine and authenticated via default console credentials (`msfadmin/msfadmin`) to verify local shell access and network readiness.

![Metasploitable2 Console Login](./Lab_Setup_Screenshots/metasploitable_screenshot.png)

### 3.3 Wireshark Packet Capture Verification
Wireshark was launched on interface `eth0` inside Kali Linux to verify live packet capture, protocol dissection (TCP, TLSv1.3, HTTP, OCSP, QUIC), and hexadecimal payload inspection.

![Wireshark Live Packet Capture](./Lab_Setup_Screenshots/wireshark_packet_capture.png)

---

## 4. Foundational Study & Exercises Completed

- **Cybersecurity Notes:** CIA Triad, common threat categories, and attack vectors ([Notes](./Notes))
- **Linux Fundamentals:** Essential navigation, permissions, package management, and networking cheat sheet ([Linux](./Linux))
- **Networking Concepts:** OSI 7-layer model, TCP/IP suite, DNS, HTTP vs. HTTPS ([Networking](./Networking))
- **Cryptography & OpenSSL:** Symmetric/asymmetric encryption, hashing, and AES-256 file encryption demo ([Cryptography](./Cryptography))
- **Core Tool Familiarization:** Wireshark, Nmap, Burp Suite, and Netcat ([Tools](./Tools))

---

## 5. Conclusion

The VirtualBox Host-Only lab environment is operational and isolated from external production networks, establishing a safe baseline for network scanning (Task 2), web security testing (Task 3), exploitation (Task 4), and the capstone assessment (Task 5).
