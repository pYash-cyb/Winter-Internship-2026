# Wireshark Packet Analysis Report

**Author:** Yash Patel  
**Date:** `[YYYY-MM-DD]`  
**Environment:** `[Your Kali Linux Lab VM & Interface]`

## 1. Objective
Capture and inspect common network protocols (DNS, HTTP, unencrypted vs. encrypted traffic) and analyze how anomalous traffic patterns appear in Wireshark.

## 2. Phase 1: Protocol Capture & Filtering
- **Interface Captured:** `[e.g., eth0]`
- **Display Filters Used:** `dns`, `http`, `ftp`
- **Observations:**
  - `[Document DNS query/response details]`
  - `[Document HTTP request/response observations]`

## 3. Phase 2: Unencrypted Protocol Risk Analysis
- **Test Setup:** `[Use your own local lab/dummy test account — never real credentials]`
- **Observation:** `[Explain why plaintext protocols expose sensitive data and why TLS/SFTP/SSH should be used]`

## 4. Phase 3: Anomalous Traffic Analysis (Isolated Lab Only)
- **Filter Used:** `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- **Observed Pattern:** `[Describe packet rate, flags, source/destination patterns]`

## 5. Screenshots
`![Wireshark Analysis](./screenshots/wireshark_analysis.png)` *(save your screenshot in `./screenshots/`)*

## 6. Conclusion & Takeaways
- `[Summarize key security lessons learned]`
