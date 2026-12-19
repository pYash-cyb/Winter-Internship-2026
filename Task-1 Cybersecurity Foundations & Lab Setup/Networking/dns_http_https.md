# DNS, HTTP, and HTTPS

---

## DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses.

### Example
```text
www.google.com -> 142.250.183.36
```

### Common DNS Record Types
- `A` – IPv4 address mapping
- `AAAA` – IPv6 address mapping
- `MX` – Mail exchange server
- `CNAME` – Canonical alias record

---

## HTTP (HyperText Transfer Protocol)

HTTP is an application-layer protocol for transferring web resources.

### Characteristics
- Stateless request/response model
- Transmits data in plaintext
- Susceptible to sniffing and Man-in-the-Middle (MITM) interception

---

## HTTPS (HyperText Transfer Protocol Secure)

HTTPS wraps HTTP inside TLS/SSL encryption.

### Key Features
- Encrypts traffic in transit using SSL/TLS
- Preserves confidentiality and data integrity
- Authenticates server identity via digital certificates

---

## HTTP vs. HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | None (plaintext) | TLS/SSL encrypted |
| Default Port | `80` | `443` |
| Transport Security | Vulnerable to MITM/sniffing | Protects confidentiality & integrity |

---

## Cybersecurity Relevance

- DNS spoofing/hijacking can redirect users to malicious endpoints.
- Unencrypted HTTP traffic exposes credentials and session cookies on the wire.
- Properly configured HTTPS protects sensitive web communications.