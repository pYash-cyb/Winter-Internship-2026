# Nmap Basics

**Nmap** (Network Mapper) is used for host discovery, port scanning, service/version detection, and OS fingerprinting.

## Common Lab Flags
```bash
nmap -sn <subnet/24>      # Host discovery (ping sweep)
nmap -sS <target>         # TCP SYN scan (requires root/sudo)
nmap -sV <target>         # Service & version detection
nmap -O <target>          # OS detection (requires root/sudo)
nmap -p 1-1000 <target>   # Scan specific port range
nmap -oN scan.txt <target># Save normal output to file
```

> Only scan networks and hosts you own or have explicit written authorization to test.

## My Notes
- `[Add flags and lab notes here]`
