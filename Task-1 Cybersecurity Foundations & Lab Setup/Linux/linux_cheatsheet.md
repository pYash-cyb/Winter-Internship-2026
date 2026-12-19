# Linux Cheat Sheet (Cybersecurity Focus)

## File & Directory Operations

| Command | Description |
|---|---|
| `ls -la` | List all files including hidden items and permissions |
| `cd <dir>` | Change working directory |
| `pwd` | Print current working directory path |
| `mkdir <dir>` | Create a new directory |
| `rm -r <dir>` | Recursively delete files or directories |

---

## File Permissions & Ownership

| Command | Description |
|---|---|
| `chmod 755 <file>` | Modify access permissions (`rwxr-xr-x`) |
| `chown user:group <file>` | Change file owner and group |
| `ls -l` | Inspect detailed permissions and ownership |

Permission bits: `r` = read (`4`), `w` = write (`2`), `x` = execute (`1`).

---

## Package Management (APT)

| Command | Description |
|---|---|
| `sudo apt update` | Refresh local package index |
| `sudo apt install <pkg>` | Install a package |
| `sudo apt remove <pkg>` | Uninstall a package |

---

## Networking & Diagnostics

| Command | Description |
|---|---|
| `ip a` | Show network interfaces and assigned IP addresses |
| `ifconfig` | Legacy network interface utility |
| `ping -c 4 <host>` | Verify ICMP reachability |
| `netstat -tulnp` / `ss -tulnp` | List active listening ports and sockets |
| `traceroute <host>` | Inspect network path hops to target |

---

## System & Process Monitoring

| Command | Description |
|---|---|
| `whoami` | Print effective current username |
| `uname -a` | Display kernel and OS architecture details |
| `df -h` | Check filesystem disk usage |
| `free -h` | Check system memory usage |
| `ps aux` | List running processes |
| `top` / `htop` | Live process and resource monitor |
| `kill -9 <PID>` | Terminate a process by PID |

---

## Operational Notes

- Always verify command syntax before running with `sudo`.
- Inspect downloaded scripts before executing them.
- Keep package lists updated inside your Kali Linux lab VM.
