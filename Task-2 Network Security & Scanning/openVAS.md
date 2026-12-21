# OpenVAS Vulnerability Scan Summary — Metasploitable2

**Date:** January 03, 2027  
**Analyst:** Yash Patel (`APSPL2652401`)  
**Target Host:** Metasploitable2 (`192.168.56.4`)

---

## Overview

An automated deep vulnerability assessment of the Metasploitable2 VM identified multiple critical and high-severity vulnerabilities caused by unpatched legacy software, plaintext protocols, and insecure service defaults.

## Critical Findings

- **`vsftpd 2.3.4` Backdoor (Port 21):** Enables unauthenticated remote attackers to trigger a root shell backdoor on port 6200.
- **`UnrealIRCd 3.2.8.1` Backdoor (Port 6667):** Contains a trojanized command-execution backdoor permitting full system takeover.
- **Apache Tomcat / AJP13 Legacy Vulnerabilities (Ports 8009 / 8180):** Outdated servlet container and weak manager credentials expose administrative deployment and code-execution vectors.

## High-Severity Findings

- **Legacy MySQL (`5.0.51a`) & PostgreSQL (`8.3`):** Outdated database engines exposed to local/remote privilege escalation and weak default authentication.
- **Outdated Apache HTTPD (`2.2.8`):** Vulnerable to multiple known CVEs, directory indexing, and information disclosure.
- **Cleartext Telnet (`Port 23`):** Transmits session authentication and commands without encryption.
- **Samba (`3.X`) Remote Flaws (`Ports 139 / 445`):** Outdated SMB service susceptible to known remote code execution vectors.

## Remediation Recommendations

1. Patch or decommission outdated services (`vsftpd`, `UnrealIRCd`, `Apache`, `Samba`, `MySQL`).
2. Disable cleartext administration protocols (`Telnet`, `rlogin`, `rsh`) and migrate to hardened SSH.
3. Enforce host-based firewall rules (`iptables`) restricting exposed ports strictly to required interfaces.