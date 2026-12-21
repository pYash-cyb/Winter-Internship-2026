# Wireshark Network Analysis and Attack Simulation Report

**Date:** January 03, 2027  
**Analyst:** Yash Patel (`APSPL2652401`)  
**Objective:** Capture and inspect common application/transport protocols (HTTP, DNS, FTP), demonstrate plaintext credential exposure, and analyze the packet signature of a simulated TCP SYN flood using `hping3`.

---

## 1. Environment & Tools

- **Wireshark:** Packet capture and protocol dissection tool running on `eth0`.
- **`hping3`:** Packet crafting tool used to simulate controlled TCP SYN flood traffic.
- **Platform:** Kali Linux VM (`yash@YashPatel`) in Oracle VirtualBox.

---

## 2. Analysis Phases

### Phase 1: Multi-Protocol Capture & Display Filtering

1. **Capture Setup:** Started live capture on `eth0` inside Kali Linux.
2. **Traffic Generation:** Generated HTTP and DNS queries via browser navigation (`http://http.net`) and FTP control-channel traffic (`ftp.debian.org`).
3. **Protocol Isolation:** Applied Wireshark display filters:
   - `dns` — Inspected domain queries and resolved IP answers.
   - `http` — Observed unencrypted HTTP GET requests and response headers.
   - `ftp` — Isolated FTP session establishment and command exchanges.

### Phase 2: Cleartext FTP Credential Exposure

1. Applied the `ftp` display filter to locate `USER` and `PASS` authentication packets.
2. Selected **"Follow > TCP Stream"** on the FTP control session.
3. **Finding:** Both the username and password appeared verbatim in plaintext inside the reconstructed TCP stream, illustrating why unencrypted FTP must never be used for sensitive authentication.

### Phase 3: TCP SYN Flood Simulation & Traffic Signature

1. **Filter Applied:** `tcp.flags.syn == 1 and tcp.flags.ack == 0`
2. **Simulation Command (loopback/lab target `10.0.2.15`):**
   ```bash
   sudo hping3 -S --flood -V 10.0.2.15
   ```
3. **Observed Indicators:**
   - **Packet Saturation:** Thousands of `[SYN]` packets per second without corresponding `ACK` completions.
   - **Targeted Destination:** Traffic converged exclusively on `10.0.2.15`.
   - **Randomized Source Addresses:** Spoofed source IPs prevented normal three-way handshake completion and obscured the true sender.

---

## 3. Key Takeaways

1. **Use Encrypted File Transfer:** Replace legacy FTP with SFTP or FTPS to protect credentials in transit.
2. **Recognize Flood Telemetry:** High-rate half-open SYN bursts from rotating source IPs toward a single host are a textbook DoS indicator mitigated via SYN cookies and rate-limiting rules.
3. **Packet Visibility:** Wireshark provides ground-truth protocol evidence during both security testing and incident triage.