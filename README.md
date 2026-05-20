# footprinting-scanning
Performed footprinting and scanning on authorized/ isolated own lab.

Footprinting, Reconnaissance & Scanning

## Overview
This project demonstrates the process of footprinting, reconnaissance, and network scanning using various cybersecurity tools. The task includes gathering public information about a target, identifying hosts and services, detecting operating systems, and discovering possible vulnerabilities.

> ⚠️ This project was performed in a legal and authorized lab/testing environment only.

---

# Objectives

- Perform footprinting on a target domain
- Gather DNS and WHOIS information
- Enumerate hosts and services
- Perform host discovery and port scanning
- Detect operating systems and running services
- Identify potential vulnerabilities
- Document findings with screenshots and explanations

---

# Tools Used

| Tool | Purpose |
|------|----------|
| WHOIS | Domain registration information gathering |
| nslookup | DNS information lookup |
| theHarvester | Email, subdomain, and OSINT collection |
| recon-ng | Automated reconnaissance framework |
| Nmap | Network scanning and enumeration |

---

# Environment

- OS: Kali Linux
- Target: scanme.nmap.org / Local Lab VM
- Network Type: Authorized Testing Environment

---

# Footprinting & Reconnaissance

## 1. WHOIS

### Command
```bash
whois scanme.nmap.org
```

### Purpose
Used to gather:
- Domain ownership information
- Registrar details
- Name servers
- Domain creation and expiry dates

---

## 2. nslookup

### Command
```bash
nslookup scanme.nmap.org
```

### Purpose
Used to identify:
- IP addresses
- DNS records
- Name server information

---

## 3. theHarvester

### Command
```bash
theHarvester -d example.com -b bing
```

### Purpose
Used for:
- Email harvesting
- Subdomain discovery
- Open-source intelligence gathering

---

## 4. recon-ng

### Commands
```bash
recon-ng
```

```bash
marketplace install all
```

```bash
workspaces create task1
```

```bash
modules load recon/domains-hosts/bing_domain_web
```

```bash
options set SOURCE example.com
```

```bash
run
```

### Purpose
Automated reconnaissance and OSINT framework for collecting:
- Hosts
- Contacts
- Domains
- Subdomains

---

# Nmap Scanning

## 1. Host Discovery

### Command
```bash
nmap -sn scanme.nmap.org
```

### Purpose
Checks whether the host is online.

---

## 2. Basic Port Scan

### Command
```bash
nmap scanme.nmap.org
```

### Purpose
Identifies:
- Open ports
- Closed ports
- Filtered ports

---

## 3. Service Detection

### Command
```bash
nmap -sV scanme.nmap.org
```

### Purpose
Detects:
- Running services
- Service versions

---

## 4. Operating System Detection

### Command
```bash
sudo nmap -O scanme.nmap.org
```

### Purpose
Attempts to identify the target operating system.

---

## 5. Aggressive Scan

### Command
```bash
sudo nmap -A scanme.nmap.org
```

### Purpose
Performs:
- OS detection
- Service detection
- Script scanning
- Traceroute

---

## 6. Vulnerability Scan

### Command
```bash
nmap --script vuln scanme.nmap.org
```

### Purpose
Checks for common vulnerabilities and weak configurations.

---

# Screenshots

Add screenshots inside the `screenshots/` folder.

Example:
- whois.png
- nslookup.png
- theharvester.png
- recon-ng.png
- nmap-host-discovery.png
- nmap-service-scan.png
- nmap-os-detection.png

---

# Findings

| Scan Type | Findings |
|------------|----------|
| WHOIS | Domain registration information identified |
| DNS Lookup | IP address and DNS records discovered |
| Port Scan | Open ports identified |
| Service Detection | Running services and versions discovered |
| OS Detection | Linux-based OS detected |
| Vulnerability Scan | Possible weak configurations identified |

---

# Conclusion

The assessment successfully demonstrated the use of footprinting and scanning tools to gather information about a target system in an authorized environment. Open ports, active services, DNS information, and potential vulnerabilities were identified using industry-standard reconnaissance and scanning techniques.

---

# Repository Structure

```bash
task1-footprinting-scanning/
│
├── README.md
├── report.pdf
├── commands.txt
├── screenshots/
│   ├── whois.png
│   ├── nslookup.png
│   ├── theharvester.png
│   ├── recon-ng.png
│   ├── nmap-basic.png
│   ├── nmap-service.png
│   └── nmap-os.png
```

---

# GitHub Repository

Upload this project to GitHub:

```bash
git init
git add .
git commit -m "Task 1 - Footprinting and Scanning"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_LINK>
git push -u origin main
```

---

# Disclaimer

This project is intended for educational purposes only. All activities were performed in a legal and authorized environment.
