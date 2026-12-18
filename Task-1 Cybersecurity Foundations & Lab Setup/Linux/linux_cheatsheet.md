# Linux Quick Cheatsheet for Security Labs

## Users & Privilege
- `whoami` — Current username
- `id` — UID, GID, and group memberships
- `sudo -l` — List allowed sudo commands
- `cat /etc/passwd` — Local user account listing (world-readable)

## Text Processing & Pipes
- `|` — Pipe stdout of one command into stdin of another
- `>` / `>>` — Redirect stdout (overwrite / append)
- `head -n 20 <file>` / `tail -n 20 <file>` — First/last lines
- `cut`, `awk`, `sort`, `uniq`, `wc -l` — Filter and summarize text output

## System & Package Management (Debian/Kali)
- `uname -a` — Kernel and OS details
- `sudo apt update && sudo apt upgrade` — Refresh package index and upgrade packages
- `systemctl status <service>` — Check service status

## My Notes
- `[Add handy one-liners you learn during the internship]`
