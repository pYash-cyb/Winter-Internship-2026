# Linux Commands – Basics

Linux is a foundational operating system for security engineering and penetration testing, with Kali Linux serving as a primary Debian-based security distribution.

---

## 1. File and Directory Commands

### `ls`
Lists files and directories.
```bash
ls
ls -la
```

### `cd`
Changes the current working directory.
```bash
cd Documents
cd ..
```

### `pwd`
Displays the full path of the current directory.
```bash
pwd
```

### `mkdir`
Creates a new directory.
```bash
mkdir test_folder
```

### `rm`
Deletes files or directories.
```bash
rm file.txt
rm -r folder_name
```

---

## 2. File Viewing Commands

### `cat`
Displays file contents directly to standard output.
```bash
cat file.txt
```

### `less`
Views large text files interactively page by page.
```bash
less file.txt
```

---

## 3. File Permissions & Ownership

### `chmod`
Modifies read, write, and execute permissions.
```bash
chmod 755 script.sh
chmod +x script.sh
```

### `chown`
Updates user and group ownership of files.
```bash
sudo chown user:user file.txt
```

---

## 4. Package Management (APT)

```bash
sudo apt update
sudo apt install nmap
```

---

## 5. Networking Commands

```bash
ifconfig
ip a
ping google.com
netstat -tulnp
traceroute google.com
```