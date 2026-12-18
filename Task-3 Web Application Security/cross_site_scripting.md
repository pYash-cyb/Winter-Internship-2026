# Cross-Site Scripting (XSS) Notes & Lab Template

## What Is XSS?
XSS allows untrusted scripts to execute in a victim's browser when input is rendered without proper context-aware output encoding or sanitization.

## Common Types
- **Reflected XSS:** Payload bounces off the server in an immediate response.
- **Stored (Persistent) XSS:** Payload is saved (e.g., comment/profile) and served to users.
- **DOM-based XSS:** Vulnerability occurs purely in client-side JavaScript sinks.

## Primary Defenses
1. Context-aware **output encoding** (HTML, attribute, JS, URL contexts).
2. Safe HTML sanitization libraries when rich text is required.
3. Strong **Content Security Policy (CSP)**.
4. Mark session cookies `HttpOnly` and `Secure`.

## My Lab Findings (Authorized Lab Only)
- **Lab App:** `[e.g., DVWA / PortSwigger Lab]`
- **Observations:** `[Document your lab steps and takeaways]`
