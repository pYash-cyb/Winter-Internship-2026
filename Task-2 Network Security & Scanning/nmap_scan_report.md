# Nmap Scan Report

**Author:** Yash Patel  
**Date:** `[YYYY-MM-DD]`  
**Target:** `[Lab Target VM & IP, e.g., Metasploitable2]`  
**Scanner:** `[Kali Linux VM & IP]`  
**Authorization:** Isolated local virtual lab network

## 1. Objective
Identify live services, open ports, software versions, and the operating system on the target lab VM.

## 2. Command Executed
```bash
nmap -sS -sV -O <target-ip>
```

- `-sS`: TCP SYN stealth scan
- `-sV`: Service and version detection
- `-O`: OS fingerprinting

## 3. Raw Nmap Output
```text
[Paste your own Nmap terminal output here]
```

## 4. Summary of Key Open Ports
| Port | Protocol | Service / Version | Risk Observation |
| :---: | :---: | :--- | :--- |
| `[ ]` | `tcp` | `[ ]` | `[ ]` |
| `[ ]` | `tcp` | `[ ]` | `[ ]` |
| `[ ]` | `tcp` | `[ ]` | `[ ]` |

## 5. OS Detection
- **Detected OS:** `[Fill in from output]`

## 6. Security Implications & Next Steps
- `[Document outdated/unnecessary services and plan deeper vulnerability scanning]`

## 7. Screenshots
`![Nmap Scan](./screenshots/nmap_scan.png)` *(add your screenshot to `./screenshots/`)*
