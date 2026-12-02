## 📖 Overview
This repository documents my hands-on Home Lab, designed to simulate real-world Security Operations Center (SOC) workflows. Using Kali Linux as the attacker and Ubuntu Server 24.04 as the victim, I demonstrate the complete lifecycle of a cyber attack: **Execution, Detection, and Defense.**

- **Attacker Node:** Kali Linux (10.0.2.4)
- **Victim Node:** Ubuntu Server 24.04 (10.0.2.3)
- **Network:** VirtualBox NAT Network

> ⚠️ All attacks were performed against my own virtual machines in an isolated lab.

---

## 🧪 Lab : Web Enumeration & Firewall Rate-Limiting

### 1. Real-World Context
Simulates the reconnaissance phase of web attacks, where automated scanners hunt for hidden admin panels or backup files, generating large amounts of web traffic.

### 2. The Attack (Execution)
**Reconnaissance:** Nmap discovered Apache 2.4.58 on port 80.

```bash
nmap -sV -p 80 10.0.2.3
```
![Nmap scan](Lab2-Web-Enumeration/nmap_scan.png)

**Directory brute-force:** Gobuster with the 220,557-word SecLists DirBuster medium list.

```bash
gobuster dir -u http://10.0.2.3 -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt
```
The standard dictionary missed the custom hyphenated directory name (only `/server-status` returned 403). Using Gobuster's pattern generation, I then discovered the hidden `/secret-admin` directory (HTTP 200).

![Gobuster scan](Lab2-Web-Enumeration/gobuster_scan.png)

### 3. The Detection (Analysis)
```bash
sudo tail -f /var/log/apache2/access.log
```
**Result:** Identified the attacker (10.0.2.4) via the User-Agent `gobuster/3.8.2` and hundreds of 404 responses within the same second.

![Apache log](Lab2-Web-Enumeration/apache_log.png)

### 4. The Defense (Remediation)
To block the scanner without taking the site offline, I enabled firewall rate-limiting:

```bash
sudo ufw limit 80/tcp
```
**Result:** On re-running the attack, UFW blocked the flood of connections and Gobuster hit "connection refused" and timeout errors.

![Gobuster after UFW](Lab2-Web-Enumeration/gobuster_after_ufw.png)

The firewall log confirms the block (`[UFW LIMIT BLOCK] ... SRC=10.0.2.4 DST=10.0.2.3 ... DPT=80`):

![UFW block log](Lab2-Web-Enumeration/ufw_block.png)

---

## 🛠️ Skills Demonstrated
- **Offensive Security:** Nmap, Gobuster, SecLists wordlists
- **Defensive Security:** UFW rate limiting, Apache hardening
- **Log Analysis:** `/var/log/apache2/access.log`, `/var/log/ufw.log`
- **Methodology:** Recon → Exploit → Detect → Defend
