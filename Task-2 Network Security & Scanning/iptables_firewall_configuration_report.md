# Report: Basic Firewall Configuration with `iptables`

**Date:** January 03, 2027  
**Analyst:** Yash Patel (`APSPL2652401`)  
**Objective:** Configure a default-deny host firewall baseline using Linux `iptables`, selectively permit essential traffic, and implement rate-based rules to detect and block active port scanning attempts.

---

## 1. Tools Used

- **`iptables`:** Linux Netfilter command-line utility used to define stateful packet filtering rules and custom chains.
- **`nmap`:** Network scanner used to test and validate port scan detection and blocking behavior.

---

## 2. Methodology and Implementation

### Phase 1: Establishing a Default-Deny Policy

Starting from a permissive default-accept state, the `INPUT` chain was hardened to reject unsolicited inbound traffic while preserving active outbound sessions and local IPC:

1. **Set Default `INPUT` Policy to `DROP`:**
   ```bash
   sudo iptables -P INPUT DROP
   ```
2. **Allow Established and Related Return Traffic:**
   ```bash
   sudo iptables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
   ```
3. **Allow Loopback Interface (`lo`) Traffic:**
   ```bash
   sudo iptables -A INPUT -i lo -j ACCEPT
   ```

### Phase 2: Dynamic Port Scan Detection & Blocking

Using the `recent` match module, a dedicated `PORTSCAN` chain was configured to track incoming TCP SYN packets per source IP and drop scanners exceeding 5 connection attempts within 60 seconds:

```bash
# Flush existing rules
sudo iptables -F

# Create and link custom scan-detection chain
sudo iptables -N PORTSCAN
sudo iptables -A INPUT -p tcp --syn -j PORTSCAN

# Drop sources exceeding 5 SYN probes in 60 seconds
sudo iptables -A PORTSCAN -m recent --name SCAN --update --seconds 60 --hitcount 5 -j DROP

# Track new source IPs
sudo iptables -A PORTSCAN -m recent --name SCAN --set -j ACCEPT
```

### Phase 3: Verification with `nmap`

- **Verification Command:** `nmap -v 127.0.0.1`
- **Observed Behavior:** Initial probes reached the target until the `hitcount 5` threshold triggered within the 60-second window. Subsequent probes were silently dropped by the `PORTSCAN` chain, causing `nmap` to classify remaining ports as `filtered`.

### Phase 4: Post-Test Cleanup

After validation, temporary test rules were flushed, the `PORTSCAN` chain was removed, and default chain policies were restored to avoid disrupting lab connectivity.

---

## 3. Conclusion

1. **Default-Deny Baseline:** Dropping unsolicited inbound traffic minimizes exposure even when new services start unexpectedly.
2. **Behavioral Filtering:** Combining `conntrack` with `recent` enables `iptables` to dynamically throttle reconnaissance scans rather than relying solely on static rules.
3. **Empirical Verification:** Testing rules directly with `nmap` confirms firewall enforcement behaves as intended.