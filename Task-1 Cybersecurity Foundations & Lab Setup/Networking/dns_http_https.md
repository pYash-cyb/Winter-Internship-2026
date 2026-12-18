# DNS, HTTP, and HTTPS

## DNS (Domain Name System)
Translates human-readable domain names (e.g., `example.com`) into IP addresses.
- **Common record types:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `NS` (name server), `TXT` (verification/SPF).
- **Typical port:** UDP/TCP `53`.

## HTTP (Hypertext Transfer Protocol)
- Stateless application-layer protocol for web communication (default port `80`).
- **Transmits data in plaintext** — headers, cookies, and credentials can be sniffed on the path.
- Common methods: `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`.

## HTTPS (HTTP Secure)
- HTTP wrapped in **TLS** (default port `443`).
- Provides **confidentiality** (encryption), **integrity** (tamper detection), and **authentication** (server certificates).

## My Notes
- `[Add HTTP status codes or Wireshark observations from your lab]`
