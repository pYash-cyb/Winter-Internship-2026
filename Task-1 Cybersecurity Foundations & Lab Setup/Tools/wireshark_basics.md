# Wireshark Basics

**Wireshark** is a graphical network protocol analyzer used to capture and inspect packets in real time or from saved capture files.

## Useful Display Filters
- `dns` — DNS queries and responses
- `http` — Unencrypted HTTP traffic
- `ftp` — FTP control traffic
- `tcp.flags.syn == 1 && tcp.flags.ack == 0` — Initial TCP SYN packets
- `ip.addr == <ip>` — Filter traffic to or from a specific IP

## Helpful Features
- **Follow → TCP Stream:** Reconstruct a conversation across packets.
- **Statistics → Protocol Hierarchy:** Quick breakdown of captured protocols.

## My Notes
- `[Add filters you practiced]`
