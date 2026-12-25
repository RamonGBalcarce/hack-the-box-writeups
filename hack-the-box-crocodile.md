# Hack The Box — Crocodile

**Platform:** Hack The Box, Starting Point
**Services:** FTP, port 21, vsftpd 3.0.3 and HTTP, port 80, Apache httpd 2.4.41
**Vulnerability:** Anonymous FTP login exposing credentials, hidden admin panel
**Status:** Completed

## Enumeration

```bash
nmap -sCV -Pn <target-ip> -oN escaneocrocodile.txt
```

Two open ports: **21/tcp, vsftpd 3.0.3**, with anonymous login allowed, and **80/tcp, Apache httpd 2.4.41**.

## Anonymous FTP

Open door first:

```bash
ftp <target-ip>
```

Username `anonymous`, empty password. Login successful, code **230**. Inside there were two files:

```text
allowed.userlist
allowed.userlist.passwd
```

Downloaded with `get` and read with `cat`. The user list included **admin**, and the password list included the admin password.

## Finding the hidden panel

The web page on port 80 was a company site with no visible login, so I brute-forced directories with Gobuster:

```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt
```

It found **dashboard**, the hidden admin panel with a `login.php` page. Logging in as **admin** with the password from the FTP files returned the flag.

## Lessons learned

- FTP on port **21** with anonymous login is an open door. Always look inside.
- Files left on an FTP server can contain **credentials** for other services.
- A web page with no visible login can hide an admin panel. **Gobuster** in `dir` mode finds hidden directories, and `-x` specifies file types to look for.
- Nmap's `-sC` switch runs the default scripts during a scan.
