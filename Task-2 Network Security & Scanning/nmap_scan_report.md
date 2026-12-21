# Task 2: Nmap Scan Analysis — Metasploitable2

**Date:** January 02, 2027  
**Analyst:** Yash Patel (`APSPL2652401`)  
**Target VM:** Metasploitable2 (`192.168.56.4`)  
**Scanning Host:** Kali Linux VM (`192.168.56.3`)

---

## 1. Scan Configuration & Command

An authenticated-free SYN stealth scan combined with service version detection and OS fingerprinting was executed against the isolated Host-Only lab target:

```bash
sudo nmap -sS -sV -O 192.168.56.4
```

- `-sS`: TCP SYN stealth (half-open) scan for fast open-port enumeration.
- `-sV`: Banner grabbing and service/version identification.
- `-O`: TCP/IP stack OS fingerprinting.

---

## 2. Raw Nmap Output

```text
┌──(yash㉿YashPatel)-[~]
└─$ sudo nmap -sS -sV -O 192.168.56.4
Starting Nmap 7.95 ( https://nmap.org ) at 2027-01-02 14:20 IST
Nmap scan report for 192.168.56.4
Host is up (0.025s latency).
Not shown: 976 closed tcp ports (reset)
PORT      STATE SERVICE     VERSION
21/tcp    open  ftp         vsftpd 2.3.4
22/tcp    open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp    open  telnet      Linux telnetd
25/tcp    open  smtp        Postfix smtpd
53/tcp    open  domain      ISC BIND 9.4.2
80/tcp    open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp   open  rpcbind     2 (RPC #100000)
139/tcp   open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp   open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp   open  exec        netkit-rsh rexecd
513/tcp   open  login
514/tcp   open  shell       Netkit rshd
1099/tcp  open  java-rmi    GNU Classpath grmiregistry
1524/tcp  open  bindshell   Metasploitable root shell
2049/tcp  open  nfs         2-4 (RPC #100003)
2121/tcp  open  ftp         ProFTPD 1.3.1
3306/tcp  open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp  open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp  open  vnc         VNC (protocol 3.3)
6000/tcp  open  X11         (access denied)
6667/tcp  open  irc         UnrealIRCd
8009/tcp  open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp  open  http        Apache Tomcat/Coyote JSP engine 1.1
44176/tcp open  status      1 (RPC #100024)
MAC Address: 08:00:27:EF:74:9B (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6
OS details: Linux 2.6.9 - 2.6.33
Network Distance: 1 hop
Service Info: Hosts:  metasploitable.localdomain, irc.Metasploitable.LAN; OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Nmap done: 1 IP address (1 host up) scanned in 32.97 seconds
```

---

## 3. Analysis of Exposed Services

- **Port 21 (`vsftpd 2.3.4`):** Known critical backdoor (`CVE-2011-2523`) enabling unauthenticated root shell execution.
- **Port 22 (`OpenSSH 4.7p1`):** Legacy SSH daemon vulnerable to weak-credential attacks and older protocol flaws.
- **Port 23 (`Telnet`):** Unencrypted remote login service exposing credentials in plaintext.
- **Port 80 (`Apache httpd 2.2.8`):** Outdated HTTP server hosting vulnerable test web apps (Mutillidae, DVWA).
- **Ports 139 / 445 (`Samba 3.X`):** Legacy SMB file-sharing stack exposed to remote command execution vulnerabilities.
- **Port 1524 (`bindshell`):** Direct unauthenticated Metasploitable root shell listener.
- **Ports 3306 / 5432 (`MySQL 5.0.51a`, `PostgreSQL 8.3`):** Legacy database servers exposed directly on network interfaces.
- **Port 6667 (`UnrealIRCd`) & Port 8180 (`Apache Tomcat 1.1`):** Exposed IRC and servlet engines susceptible to known exploits.

**Operating System Fingerprint:** `Linux 2.6.9 - 2.6.33` (VirtualBox virtual NIC `08:00:27:EF:74:9B`).

---

## 4. Conclusion

The scan revealed 24 exposed TCP services on Metasploitable2, including high-severity legacy daemons and direct backdoors. These results provide the target inventory for OpenVAS vulnerability scanning (Task 2) and controlled exploitation (Task 4).
