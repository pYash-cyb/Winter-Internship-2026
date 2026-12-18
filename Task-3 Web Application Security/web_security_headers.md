# HTTP Security Headers Hardening Report

**Author:** Yash Patel  
**Date:** `[YYYY-MM-DD]`  
**Target Lab App:** `[e.g., http://<lab-ip>/mutillidae/ or local test app]`

## 1. Objective
Inspect missing HTTP response security headers on a local lab web server, implement hardening headers, and verify the updated headers.

## 2. Baseline Check
```bash
curl -I http://<lab-ip>/
```
```text
[Paste baseline response headers here]
```

## 3. Headers to Implement & Purpose
| Header | Example Value | Purpose |
| :--- | :--- | :--- |
| `X-Frame-Options` | `DENY` (or CSP `frame-ancestors`) | Mitigates clickjacking |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type sniffing |
| `Content-Security-Policy` | `default-src 'self'` | Restricts allowed script/resource origins |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits referrer leakage |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Enforces HTTPS (use only on HTTPS sites) |

## 4. Configuration Applied
```text
[Paste the exact Apache/Nginx config snippet you added]
```

## 5. Verification After Changes
```text
[Paste updated curl -I response headers here]
```

## 6. Conclusion
- `[Summarize before vs. after security posture]`
