# Reconnaissance Notes & Lab Log

**Author:** Yash Patel  
**Date:** `[YYYY-MM-DD]`

## Passive Reconnaissance
Gathering publicly available information without directly probing the target.
- `whois <domain>` — Domain registration details
- `nslookup <domain>` / `dig <domain>` — DNS lookups
- Search engine operators (Google Dorking) — Publicly indexed exposures
- Shodan — Publicly indexed device/service metadata

### My Lab Output
```text
[Paste your sanitized passive recon output here]
```

## Active Reconnaissance
Directly interacting with authorized lab systems to discover live hosts and services.
- Ping sweep: `nmap -sn <lab-subnet/24>`
- Banner grabbing: `nc -nv <target-ip> <port>`

### My Lab Output
```text
[Paste your active recon output from your isolated lab here]
```

## Key Takeaways
- `[Summarize differences between passive and active recon]`
