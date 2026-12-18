# OSI Model (7 Layers)

| Layer | Name | Data Unit | Key Protocols / Examples |
| :---: | :--- | :--- | :--- |
| 7 | Application | Data | HTTP, HTTPS, DNS, FTP, SSH, SMTP |
| 6 | Presentation | Data | TLS/SSL, encoding, compression |
| 5 | Session | Data | Session establishment & management |
| 4 | Transport | Segment / Datagram | TCP, UDP |
| 3 | Network | Packet | IP, ICMP, ARP (borderline L2/L3), routers |
| 2 | Data Link | Frame | Ethernet, Wi-Fi (802.11), MAC, switches |
| 1 | Physical | Bits | Cables, fiber, RF signals, hubs |

## Why It Matters in Security
- Helps pinpoint where attacks occur (e.g., ARP spoofing at L2, SYN flood at L4, SQLi at L7).
- Guides troubleshooting and packet analysis in tools like Wireshark.

## My Notes
- `[Add mnemonic or lab observations]`
