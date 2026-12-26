# Burp Suite Advanced — Intruder Fuzzing Report

**Analyst:** Yash Patel (`APSPL2652401`)  
**Target:** Mutillidae Login Endpoint (`192.168.56.4`)  

---

## 1. Objective & Methodology

Use Burp Suite Proxy and Intruder (Sniper attack mode) to fuzz the authentication `username` parameter and detect injection or improper error-handling anomalies through HTTP status codes and response lengths.

---

## 2. Fuzzing Payload Set

```text
'
"
admin'--
<script>alert(1)</script>
!
```

---

## 3. Observed Intruder Results

| Payload Sent | HTTP Status | Response Length | Analysis |
|---|---|---|---|
| `test` (Baseline) | `200 OK` | `9,100` | Standard failed login page |
| `'` | `500 Internal Server Error` | `7,800` | **Critical:** Unhandled SQL syntax failure indicates likely SQL Injection |
| `<script>alert(1)</script>` | `200 OK` | `9,350` | Elevated byte count indicates unencoded reflection (potential XSS) |
| `admin'--` | `200 OK` | `9,100` | Monitors for comment-based SQL authentication bypass |

---

## 4. Conclusion

Response-length variance and HTTP `500` status anomalies in Burp Intruder reliably surface server-side input-handling weaknesses, highlighting parameters requiring manual verification, parameterization, and output encoding.