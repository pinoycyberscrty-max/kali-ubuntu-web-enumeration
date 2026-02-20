# Kali → Ubuntu Web Enumeration Lab (Apache + Nmap + Nikto + Gobuster)

This project demonstrates a hands-on web enumeration workflow using Kali Linux to analyze an Apache web server hosted on an Ubuntu virtual machine. The goal is to identify exposed services, discover directories, and assess basic web server security using industry-standard tools.

---

## 🔧 Tools Used
- Kali Linux (attacker)
- Ubuntu Linux (target)
- Apache2 Web Server
- Nmap (service & version detection)
- Nikto (web vulnerability scanning)
- Gobuster (directory enumeration)
- VirtualBox (isolated lab environment)

---

## 🎯 Project Objective
To perform structured web enumeration against an Apache server, identify potential misconfigurations, and document findings in a professional, portfolio-ready format.

---

## 🌐 Apache Setup (Ubuntu Target)
Apache was installed and verified with:

sudo apt update sudo apt install apache2 -y systemctl status apache2


The default Apache page was accessible at:
http://10.0.2.3


---

## 📡 Nmap Scan Summary
Command used:
nmap -sC -sV -O 10.0.2.3


Key findings:
- **Port 22 (SSH)** open — OpenSSH 9.6p1
- **Port 80 (HTTP)** open — Apache/2.4.58
- OS fingerprint: Linux kernel 4.x–5.x

Full output saved in:  
`/scans/nmap_web.txt`

---

## 🔍 Nikto Scan Summary
Command used:
nikto -h httpl://10.0.2.3


Key findings:
- Missing security headers (X-Frame-Options, X-Content-Type-Options)
- ETag inode leak
- Allowed methods: GET, POST, OPTIONS, HEAD

Full output saved in:  
`/scans/nikto_results.txt`

---

## 📁 Gobuster Directory Enumeration
Command used:
gobuster dir -u http://-w/usr/share/wordlists/dirb/common.txt


Results included:
- `.htaccess` (403)
- `.htpasswd` (403)
- `.hta` (403)
- `index.html` (200)
- `server-status` (403)

Full output saved in:  
`/scans/gobuster_results.txt`

---

## 🧠 Skills Demonstrated
- Web server setup and verification  
- Service enumeration with Nmap  
- Web vulnerability scanning with Nikto  
- Directory brute forcing with Gobuster  
- Professional documentation and reporting  
- Lab isolation and safe testing practices  

---

## 📁 Repository Structure
