# Netcat (`nc`) Introduction

Netcat is a lightweight networking utility for reading and writing raw data across TCP and UDP connections.

---

## Common Use Cases
- Port scanning and reachability checks
- Service banner grabbing
- Simple file transfers
- Reverse/bind shell debugging in authorized lab environments

---

## Common Netcat Commands

### Port Scan
```bash
nc -zv 192.168.56.4 1-1000
```

### Banner Grabbing
```bash
nc -nv 192.168.56.4 80
```

### Listening on a Local Port
```bash
nc -lvp 4444
```

---

## Netcat in Cybersecurity

Often referred to as the "Swiss Army Knife" of TCP/IP networking due to its flexibility in troubleshooting and security testing.