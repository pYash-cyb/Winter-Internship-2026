# Cross-Site Scripting (XSS) — Reflected & Stored Analysis

**Analyst:** Yash Patel (`APSPL2652401`)  
**Target:** Mutillidae on Metasploitable2 VM (`192.168.56.4`)  

---

## 1. Scope

Evaluate client-side script injection vectors (Reflected and Stored XSS) caused by missing input validation and missing HTML output encoding, and document defense-in-depth mitigations.

---

## 2. Reflected XSS (Non-Persistent)

- **Mechanism:** Unencoded query/search input is immediately echoed into the HTTP response DOM.
- **Test Payload:**
  ```html
  <script>alert('Reflected XSS Success!')</script>
  ```
- **Observation:** The browser executed the injected JavaScript and rendered an alert dialog, confirming execution context control via crafted URLs.

---

## 3. Stored XSS (Persistent)

- **Mechanism:** Malicious HTML/JavaScript submitted into a persistent field (Blog / Guestbook) is stored in the backend database and executed for every subsequent visitor.
- **Test Payload:**
  ```html
  <h1>HACKED!</h1><script>document.body.innerHTML = 'HACKED by Stored XSS!'</script>
  ```
- **Observation:** Every viewer loading the guestbook page had their rendered DOM overwritten automatically, demonstrating persistent client-side impact (session theft, defacement, forced actions).

---

## 4. Remediation

1. **Context-Aware Output Encoding:** Escape untrusted input (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` in HTML body contexts) prior to rendering.
2. **Strict Input Validation:** Reject unexpected markup where plain text is expected.
3. **Content Security Policy (CSP):** Restrict inline script execution and unauthorized script origins (`script-src 'self'`).