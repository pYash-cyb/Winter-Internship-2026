# SQL Injection (SQLi) Notes & Lab Template

## What Is SQL Injection?
SQLi occurs when untrusted user input is concatenated directly into a database query, allowing an attacker to alter query logic.

## Common Types
- **In-band (Classic):** Error-based, UNION-based.
- **Inferential (Blind):** Boolean-based, time-based.
- **Out-of-band (OAST):** Exfiltration via secondary channel (e.g., DNS).

## Primary Defenses
1. **Parameterized queries / prepared statements** (primary defense).
2. Strict server-side input validation (allow-lists where possible).
3. Least-privilege database accounts.
4. Suppress verbose database error messages in production.

## My Lab Findings (Authorized Lab Only)
- **Lab App:** `[e.g., DVWA / PortSwigger Lab]`
- **Observations:** `[Document what you tested and how you fixed/mitigated it]`
