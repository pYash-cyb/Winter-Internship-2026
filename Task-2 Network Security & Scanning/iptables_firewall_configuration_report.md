# Firewall Configuration Report (`iptables`)

**Author:** Yash Patel  
**Date:** `[YYYY-MM-DD]`  
**Environment:** `[Your Linux Lab VM]`

## 1. Objective
Configure a default-deny `iptables` firewall policy, permit essential traffic, test dynamic port-scan mitigation, and restore the baseline state afterward.

## 2. Tools Used
- `iptables` — Linux Netfilter firewall management
- `nmap` — Verification against localhost/lab interface

## 3. Methodology & Commands
### Phase 1: Default-Deny Baseline
```bash
sudo iptables -P INPUT DROP
sudo iptables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
```

### Phase 2: Port-Scan Detection Rule (Lab Test)
```bash
# [Record the exact rules you tested and explain each flag]
```

### Phase 3: Verification Output
```text
[Paste your iptables -L -v -n and Nmap verification output here]
```

### Phase 4: Cleanup / Reset
```bash
# [Record how you restored default rules or persisted your intended policy]
```

## 4. Observations & Takeaways
- `[Document what changed before vs. after applying the rules]`
