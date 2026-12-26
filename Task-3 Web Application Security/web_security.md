# Web Security Headers & Apache Hardening

**Analyst:** Yash Patel (`APSPL2652401`)  
**Target:** Apache HTTP Server on Metasploitable2 (`192.168.56.4`)  

---

## 1. Baseline Assessment

Evaluating `http://192.168.56.4/mutillidae/` against security header baselines revealed missing browser-enforced protections (`Grade D/F`), leaving pages exposed to clickjacking (`<iframe>` framing), MIME-type sniffing, and insecure transport downgrade.

---

## 2. Apache Configuration Hardening

1. **Enable `mod_headers`:**
   ```bash
   sudo a2enmod headers
   ```
2. **Add Security Headers inside `<VirtualHost>` (`/etc/apache2/sites-available/default`):**
   ```apache
   Header always set X-Frame-Options "DENY"
   Header always set X-XSS-Protection "1; mode=block"
   Header always set X-Content-Type-Options "nosniff"
   Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
   ```
3. **Restart Apache:**
   ```bash
   sudo /etc/init.d/apache2 restart
   ```

---

## 3. Header Security Summary

| Header | Configured Value | Protection Provided |
|---|---|---|
| `X-Frame-Options` | `DENY` | Blocks framing on external domains (clickjacking defense) |
| `X-XSS-Protection` | `1; mode=block` | Legacy browser reflected-XSS filter hint (pair with CSP) |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type confusion attacks |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Enforces HTTPS-only connections (HSTS) |

---

## 4. Conclusion

Re-scanning after applying the Apache configuration confirmed improved security posture (`Grade A/B` baseline), adding a lightweight server-level defense layer around web applications.