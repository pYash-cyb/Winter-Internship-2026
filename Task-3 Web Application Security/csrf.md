# Cross-Site Request Forgery (CSRF) Notes & Lab Template

## What Is CSRF?
CSRF tricks an authenticated user's browser into submitting an unintended state-changing request to a web application where the user already holds an active session.

## Primary Defenses
1. **Anti-CSRF synchronizer tokens** (unpredictable, per-session/per-request, verified server-side).
2. **`SameSite` cookie attribute** (`Lax` or `Strict`).
3. Re-authentication or confirmation for sensitive actions.
4. Checking `Origin` / `Referer` headers as defense in depth.

## My Lab Findings (Authorized Lab Only)
- **Lab App:** `[e.g., DVWA / PortSwigger Lab]`
- **Observations:** `[Document request flow, defenses observed, and takeaways]`
