# File Inclusion (LFI / RFI) Notes & Lab Template

## Overview
- **Local File Inclusion (LFI):** Application includes unintended local files via manipulated path parameters (e.g., path traversal `../`).
- **Remote File Inclusion (RFI):** Application fetches and executes/renders files from an external URL (possible when remote includes are enabled and input is unvalidated).

## Primary Defenses
1. Avoid passing user input directly into filesystem or include functions.
2. Use strict **allow-lists** or indirect ID mapping.
3. Canonicalize paths and verify the resolved path stays inside the intended directory.
4. Disable unnecessary PHP/server settings (e.g., `allow_url_include = Off`).

## My Lab Findings (Authorized Lab Only)
- **Lab App:** `[e.g., DVWA / Mutillidae]`
- **Observations:** `[Document your findings and remediation checks]`
