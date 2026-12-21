# Network Reconnaissance Notes & Lab Exercises

**Analyst:** Yash Patel (`APSPL2652401`)

---

## 1. Passive Reconnaissance

Passive reconnaissance gathers publicly accessible information about a target domain or organization without sending active probes to its infrastructure.

### `whois`
Queries public WHOIS registries for domain ownership, registrar details, registration timestamps, and authoritative name servers.

```text
┌──(yash㉿YashPatel)-[~]
└─$ whois google.com
   Domain Name: GOOGLE.COM
   Registry Domain ID: 2138514_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.markmonitor.com
   Registrar URL: http://www.markmonitor.com
   Updated Date: 2019-09-09T15:39:04Z
   Creation Date: 1997-09-15T04:00:00Z
   Registry Expiry Date: 2028-09-14T04:00:00Z
   Registrar: MarkMonitor Inc.
   Registrar IANA ID: 292
   Name Server: NS1.GOOGLE.COM
   Name Server: NS2.GOOGLE.COM
   Name Server: NS3.GOOGLE.COM
   Name Server: NS4.GOOGLE.COM
```

### `nslookup`
Queries DNS servers to resolve IPv4 (`A`), IPv6 (`AAAA`), and mail exchange (`MX`) records.

```text
┌──(yash㉿YashPatel)-[~]
└─$ nslookup google.com
Non-authoritative answer:
Name:   google.com
Address: 142.250.183.174
Name:   google.com
Address: 2404:6800:4007:815::200e
```

### Google Dorking & Shodan
- **Google Dorking:** Uses targeted search operators (`site:`, `inurl:`, `filetype:`) to locate indexed public endpoints or misconfigured documents.
- **Shodan:** Indexes internet-facing banners and open ports passively collected across public IP space.

---

## 2. Active Reconnaissance

Active reconnaissance interacts directly with target hosts inside an authorized scope to confirm live machines and service banners.

### Ping Sweep (Host Discovery)
```bash
nmap -sn 192.168.56.0/24
```
Identifies live lab VMs on the VirtualBox Host-Only subnet.

### Banner Grabbing
```bash
nc -nv 192.168.56.4 80
```
Connects directly to an open port to retrieve software headers and version banners.