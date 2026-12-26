# Cross-Site Request Forgery (CSRF) Analysis

**Analyst:** Yash Patel (`APSPL2652401`)  
**Target:** Mutillidae Password-Change Endpoint (`192.168.56.4`)  

---

## 1. Objective

Demonstrate how missing request-origin verification allows an external page to trigger an unintended state-changing action using an authenticated user's session cookie, and document Anti-CSRF token protection.

---

## 2. Vulnerability & Exploitation Flow

### Root Cause
The password-change endpoint relied solely on the browser's automatically attached session cookie without validating a per-session unpredictable CSRF token or requiring current-password re-verification.

### Attack Steps
1. **Capture Legitimate Request:** Intercepted an authenticated password-change request in Burp Suite Proxy (`new_password`, `confirm_password`).
2. **Generate Proof-of-Concept (`csrf_attack.html`):** Built an auto-submitting hidden HTML form targeting the vulnerable endpoint with a test password (`Hacked123`).
3. **Trigger in Victim Session:** Opening the PoC page while authenticated caused the browser to submit the state-changing request silently with the active session cookie, altering the user's password without consent.

---

## 3. Mitigation: Synchronizer Anti-CSRF Tokens & `SameSite` Cookies

1. **Cryptographically Random CSRF Token:** Generate an unpredictable token bound to the user's active server session.
2. **Embed in State-Changing Forms:** Include the token as a hidden form field or custom request header.
3. **Strict Server Validation:** Reject any state-changing request missing a valid session-matched token.
4. **Cookie Hardening:** Set `SameSite=Lax` or `SameSite=Strict` on session cookies to block cross-origin credentialed form submissions.

This defense ensures external origins cannot forge authenticated requests even when a user remains logged in.