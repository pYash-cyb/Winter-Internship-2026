# Nmap Basics

Nmap (Network Mapper) is an open-source network discovery and security auditing tool.

---

## Primary Capabilities
- Live host discovery
- Open TCP/UDP port identification
- Service and version detection
- OS fingerprinting and NSE vulnerability scripting

---

## Common Nmap Commands

### Basic Scan
```bash
nmap 192.168.56.4
```

### Scan a Subnet
```bash
nmap 192.168.56.0/24
```

### TCP SYN (Stealth) Scan
```bash
sudo nmap -sS 192.168.56.4
```

### Service Version Detection
```bash
nmap -sV 192.168.56.4
```

### OS Detection
```bash
sudo nmap -O 192.168.56.4
```

---

## Nmap in Cybersecurity

Nmap helps defenders and penetration testers map exposed attack surfaces and verify firewall rules across target hosts.