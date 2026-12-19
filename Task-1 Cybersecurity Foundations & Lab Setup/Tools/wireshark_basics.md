# Wireshark Basics

Wireshark is a graphical network protocol analyzer used to capture, filter, and inspect live packet traffic.

---

## Key Uses
- Monitoring real-time network traffic
- Investigating anomalous connections or attack signatures
- Troubleshooting latency and protocol handshakes
- Inspecting plaintext vs. encrypted application payloads

---

## Core Features
- Live packet capture on interfaces such as `eth0`
- Display filters for isolating protocols and IP conversations
- Deep packet dissection and TCP stream reconstruction

---

## Common Display Filters

```text
http
dns
ftp
tcp.port == 80
ip.addr == 192.168.56.4
tcp.flags.syn == 1 && tcp.flags.ack == 0
```
