# TryHackMe-Report
My TryHackMe Report for Lab L01-B04
# TryHackMe: Simple CTF — Lab Submission & Reconnaissance Report

**Lab Room:** TryHackMe — Simple CTF (`easyctf`)  
**Date:** November 28, 2026  
**Workstation / Environment:** Kali Linux (`~/simple-ctf`) over OpenVPN (`tun0`)  
**Scanned Target IP in Evidence:** `10.48.138.229` (subsequent lab session/IP context: `10.44.184.22`)  
**Submission Status:** Partial / Incomplete — Reconnaissance evidence captured; post-recon enumeration, exploitation, and privilege escalation not completed due to connection timeouts, instance resets, and time constraints


## Proof & Limitations Disclosure

![Nmap Full-Port Scan Output](131565.jpeg)

### Limitation & Scope Disclosure
- **Single Screenshot Evidence:** `131565.jpg` is the **only** proof screenshot captured for this submission. No screenshots or verified outputs were captured for FTP file retrieval (`ForMitch.txt`), web directory enumeration, CMS Made Simple exploitation, user flag access, or root privilege escalation.
- **Network Timeouts & Instance Changes:** Following the Nmap scan recorded in `131565.jpg`, later connection attempts to FTP and HTTP experienced connection timeouts (`100%` packet loss on ICMP/timeouts on `curl`), alongside lab instance expirations/restarts and IP changes (`10.48.138.229` and `10.44.184.22`), even after switching OpenVPN profiles/regions.
- **Wordlist Path Issue:** Running `gobuster` with `/usr/share/wordlists/dirb/common.txt` failed locally because that file did not exist at that path on the Kali machine (`stat ... no such file or directory`).
- **Unverified / Unfinished Phases:** Because of the connectivity/instance interruptions and submission deadline, the following steps were **not completed** and are not claimed as achieved:
  - Retrieving and reading `ForMitch.txt` over FTP
  - Complete web directory and application enumeration (including confirming `/simple` / CMS Made Simple version `2.2.8` in a captured screenshot)
  - Initial foothold / exploitation and SSH (`2222`) access
  - Privilege escalation and flag capture

## Reconnaissance Findings (Verified From Screenshot `131565.jpg`)

- **Command Executed:** `nmap -sC -sV -p- -T4 10.48.138.229` (Nmap `7.99`, timestamp `2026-11-28 07:45 -0500`)
- **Host Status:** Host is up (`0.078s` latency), with `65532` TCP ports reported as `filtered (no-response)`
- **Port 21/tcp (`ftp` — `vsftpd 3.0.3`):**
  - Anonymous FTP login is allowed (`FTP code 230`)
  - Directory listing timed out (`Can't get directory listing: TIMEOUT`)
  - `ftp-syst` status indicates plain-text control and data connections, a `300`-second session timeout, and no session bandwidth limit
- **Port 80/tcp (`http` — `Apache httpd 2.4.18 (Ubuntu)`):**
  - Default title reported as `Apache2 Ubuntu Default Page: It works`
  - `http-robots.txt` reports `2` disallowed entries, including `/openemr-5_0_1_3`
