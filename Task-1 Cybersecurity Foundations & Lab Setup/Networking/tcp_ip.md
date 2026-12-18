# TCP/IP Model & Key Concepts

## TCP/IP Layers (4-Layer Model)
1. **Application:** HTTP/S, DNS, SSH, FTP, SMTP (maps to OSI 5–7)
2. **Transport:** TCP (reliable, connection-oriented) and UDP (fast, connectionless)
3. **Internet:** IPv4, IPv6, ICMP (routing & addressing)
4. **Network Access / Link:** Ethernet, Wi-Fi, MAC addressing (maps to OSI 1–2)

## TCP Three-Way Handshake
1. Client → Server: `SYN`
2. Server → Client: `SYN-ACK`
3. Client → Server: `ACK`

## Common Ports Reference
| Port | Protocol | Service |
| :---: | :--- | :--- |
| 21 | TCP | FTP (plaintext) |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet (plaintext) |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP (plaintext) |
| 443 | TCP | HTTPS (TLS) |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |

## My Notes
- `[Add observations from inspecting traffic in your lab]`
