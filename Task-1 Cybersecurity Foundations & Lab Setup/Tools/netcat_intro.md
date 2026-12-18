# Netcat (nc) Intro

**Netcat** reads and writes data across network connections using TCP or UDP. It is commonly used for debugging, banner grabbing, and simple connectivity checks.

## Common Lab Commands
```bash
nc -zv <target> 20-100    # Basic port connectivity check
nc -nv <target> 80        # Manual HTTP banner grabbing
nc -lvnp 4444             # Start a local TCP listener (lab only)
```

## My Notes
- `[Add your observations from testing against your lab VM]`
