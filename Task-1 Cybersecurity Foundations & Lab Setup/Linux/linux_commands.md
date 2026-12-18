# Essential Linux Commands

## Navigation & Files
```bash
pwd                     # Print working directory
ls -la                  # List files including hidden files & permissions
cd <dir>                # Change directory
cp <src> <dst>          # Copy file
mv <src> <dst>          # Move or rename file
rm <file>               # Remove file
cat <file>              # Print file contents
less <file>             # View file page by page
find /path -name "*.md" # Search files by name
grep -rn "text" .       # Search text recursively
```

## Permissions & Ownership
```bash
chmod 644 <file>        # Owner rw-, group r--, others r--
chmod +x <script.sh>    # Make script executable
chown user:group <file> # Change owner and group
```

## Processes & Networking
```bash
ps aux                  # List running processes
top                     # Live process monitor
ip a                    # Show network interfaces & IP addresses
ss -tulnp               # Show listening TCP/UDP sockets
ping -c 4 <host>        # Check basic reachability
```

## My Notes
- `[Add commands you practiced in your Kali VM]`
