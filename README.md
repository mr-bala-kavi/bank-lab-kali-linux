# 🏦 BankLab — Intentionally Vulnerable Banking Application

> **A hands-on penetration testing lab built with PHP & MariaDB for Kali Linux.**  
> Practice real-world OWASP Top 10 web application attacks in a safe, controlled environment.  
> No XAMPP needed — runs natively on Kali Linux with Apache2 + MariaDB + PHP.

![BankLab Dashboard](assets/preview.png)

---

## 📋 Table of Contents

- [What is BankLab?](#-what-is-banklab)
- [Vulnerabilities Included](#-vulnerabilities-included)
- [Requirements](#-requirements)
- [Quick Setup — Kali Linux](#️-quick-setup--kali-linux)
- [Test Accounts](#-test-accounts)
- [Attack Surface](#️-attack-surface)
- [Penetration Testing Tools](#-penetration-testing-tools)
- [Project Structure](#-project-structure)
- [Disclaimer](#️-disclaimer)

---

## 🎯 What is BankLab?

**BankLab** is a realistic, fully functional internet banking web application that is **intentionally vulnerable**. It simulates what a real bank's web portal might look like, complete with:

- ✅ Login & session management
- ✅ User registration with welcome bonus
- ✅ Account dashboard with balances & charts
- ✅ Money transfers between accounts
- ✅ Transaction history with memo field
- ✅ Credit/Debit card management (Freeze, Unblock, Request)
- ✅ Financial analytics & spending charts
- ✅ Profile management
- ✅ Notifications center
- ✅ File upload (profile photo / RCE target)
- ✅ Bank statement download
- ✅ Export reports
- ✅ Webhook notification settings
- ✅ Search functionality
- ✅ Admin panel (hidden target)
- ✅ REST API (`api.php`)

The app looks and feels **real and professional** — students must discover vulnerabilities on their own, just like in real-world penetration testing engagements.

---

## 🔓 Vulnerabilities Included

BankLab contains **19 intentional vulnerabilities** spanning the OWASP Top 10:

| # | Vulnerability | Location | Severity |
|---|--------------|----------|----------|
| 1 | SQL Injection (Auth Bypass) | `login.php` | 🔴 Critical |
| 2 | IDOR (Account Takeover) | `dashboard.php`, `transactions.php` | 🔴 Critical |
| 3 | Stored XSS | `transfer.php` memo field | 🟠 High |
| 4 | Reflected XSS | `search.php?q=` | 🟠 High |
| 5 | CSRF (Silent Transfer) | `transfer.php` | 🟠 High |
| 6 | Unrestricted File Upload / RCE | `upload.php` | 🔴 Critical |
| 7 | Local File Inclusion / Path Traversal | `statements.php?file=` | 🔴 Critical |
| 8 | Command Injection | `export.php` report name | 🔴 Critical |
| 9 | SSRF | `webhook.php` test URL | 🟠 High |
| 10 | Open Redirect | `login.php?redirect=` | 🟡 Medium |
| 11 | Username Enumeration | `login.php` error messages | 🟡 Medium |
| 12 | Broken Access Control (Admin) | `admin.php` | 🔴 Critical |
| 13 | Business Logic Flaw | `transfer.php` negative amounts | 🟠 High |
| 14 | Mass Assignment | `api.php?endpoint=update_profile` | 🔴 Critical |
| 15 | API IDOR | `api.php?endpoint=account&id=N` | 🟠 High |
| 16 | Hardcoded API Keys | `api.php` source code | 🟠 High |
| 17 | API SQLi + User Enumeration | `api.php?endpoint=search` | 🟠 High |
| 18 | Insecure CORS | `api.php` | 🟡 Medium |
| 19 | Plaintext Password Storage | `users` table / admin panel | 🔴 Critical |

> 📖 See `OWASPTOP10.md` for detailed exploitation walkthroughs for every vulnerability.

---

## 🖥️ Requirements

| Component | Version |
|-----------|---------|
| **OS** | Kali Linux 2023.x or later |
| **Apache2** | 2.4+ (pre-installed on Kali) |
| **MariaDB** | 10+ (pre-installed on Kali) |
| **PHP** | 8.0+ (pre-installed on Kali) |
| **Browser** | Firefox / Chromium (pre-installed on Kali) |
| **Git** | Any (pre-installed on Kali) |

> ✅ Kali Linux ships with everything needed. No XAMPP or extra software required.

---

## ⚙️ Quick Setup — Kali Linux

> 📄 For the full detailed guide with explanations, see **[KALI-LINUX-INSTALLATION.md](KALI-LINUX-INSTALLATION.md)**

### 1. Clone the repository

```bash
cd ~
git clone https://github.com/mr-bala-kavi/bank-lab-kali-linux.git
cd bank-lab-kali-linux
```

### 2. Start Apache and MariaDB

```bash
sudo systemctl start apache2
sudo systemctl start mysql
```

### 3. Link project to web root

```bash
sudo ln -s /home/kali/bank-lab-kali-linux /var/www/html/bank-lab
```

### 4. Set file permissions

```bash
sudo chmod o+x /home/kali
sudo chmod -R 755 /home/kali/bank-lab-kali-linux
sudo chmod -R 777 /home/kali/bank-lab-kali-linux/uploads
sudo chmod -R 777 /home/kali/bank-lab-kali-linux/exports
```

### 5. Import the database

```bash
sudo mysql -u root < /home/kali/bank-lab-kali-linux/setup.sql
```

### 6. Fix MariaDB authentication for PHP

```bash
sudo mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED BY ''; FLUSH PRIVILEGES;"
```

### 7. Open the lab

```
http://localhost/bank-lab/login.php
```

🎉 **BankLab is live!**

---

### 🗄️ phpMyAdmin (Database GUI)

Install the visual database manager to browse and edit tables in the browser:

```bash
sudo apt install -y phpmyadmin
sudo ln -sf /etc/phpmyadmin/apache.conf /etc/apache2/conf-enabled/phpmyadmin.conf
sudo sed -i "s|// \$cfg\['Servers'\]\[\$i\]\['AllowNoPassword'\] = TRUE;|\$cfg['Servers'][\$i]['AllowNoPassword'] = TRUE;|g" /etc/phpmyadmin/config.inc.php
sudo systemctl restart apache2
```

Access: **http://localhost/phpmyadmin/** → Username: `root` → Password: *(blank)*

---

## 👤 Test Accounts

| Username | Password     | Role         | Account ID | Balance    |
|----------|--------------|--------------|------------|------------|
| `alice`  | `password123`| Regular User | 101        | $12,500    |
| `bob`    | `qwerty999`  | Regular User | 102        | $4,820     |
| `carol`  | `carol2024`  | Regular User | 103        | $31,200    |
| `dave`   | `dave1234`   | Regular User | 104        | $9,600     |
| `test`   | `Test@123`   | Regular User | 105        | $1,000,000 |
| `admin`  | `Admin@123`  | System Admin | —          | Admin only |

> ℹ️ The **admin account** is a hidden target — students must discover how to reach the admin panel themselves.  
> 💡 **IDOR hint:** Account IDs are sequential starting from `101`. Try changing the `?account_id=` parameter.

---

## 🗺️ Attack Surface

| Page | URL | What to Test |
|------|-----|--------------|
| Login | `/login.php` | SQLi auth bypass, username enumeration, open redirect |
| Register | `/register.php` | Mass registration, weak validation |
| Dashboard | `/dashboard.php?account_id=101` | IDOR — change ID to 102, 103... |
| Transfer | `/transfer.php` | CSRF, stored XSS in memo, negative amounts |
| Transactions | `/transactions.php` | Stored XSS rendering, IDOR |
| Search | `/search.php?q=` | Reflected XSS, SQL injection |
| Statements | `/statements.php?file=` | LFI / Path Traversal |
| Upload | `/upload.php` | Unrestricted file upload → RCE webshell |
| Export | `/export.php` | Command injection via report name |
| Webhook | `/webhook.php` | SSRF — internal service scan |
| API | `/api.php` | IDOR, SQLi, mass assignment, CORS, hardcoded keys |
| Admin | `/admin.php` | Broken access control, plaintext passwords |
| CSRF PoC | `/csrf_poc.html` | Ready-made CSRF attack page |

---

## 🛠️ Penetration Testing Tools

### Install all tools at once

```bash
sudo apt update
sudo apt install -y sqlmap nikto gobuster ffuf wfuzz hydra \
  burpsuite netcat-openbsd nmap seclists dirsearch beef-xss curl
```

### Tool Reference

| Tool | Purpose | Example Command |
|------|---------|----------------|
| **Burp Suite** | Intercept requests, IDOR, CSRF PoC | `burpsuite &` |
| **sqlmap** | Automated SQL injection | `sqlmap -u "http://localhost/bank-lab/login.php" --data="username=admin&password=x" --dbs` |
| **gobuster** | Directory discovery | `gobuster dir -u http://localhost/bank-lab/ -w /usr/share/wordlists/dirb/common.txt` |
| **ffuf** | Parameter fuzzing | `ffuf -u "http://localhost/bank-lab/dashboard.php?account_id=FUZZ" -w ids.txt` |
| **hydra** | Brute force login | `hydra -L users.txt -P passwords.txt localhost http-post-form "/bank-lab/login.php:username=^USER^&password=^PASS^:No account"` |
| **nikto** | Web vulnerability scan | `nikto -h http://localhost/bank-lab/` |
| **curl** | API testing & manual PoC | `curl -s "http://localhost/bank-lab/api.php?endpoint=account&id=1"` |
| **netcat** | Reverse shell listener | `nc -lvnp 4444` |
| **beef-xss** | XSS browser exploitation | `sudo beef-xss` |
| **nmap** | Port scanning (SSRF target) | `nmap -sV localhost` |

---

## 📁 Project Structure

```
bank-lab-kali-linux/
├── index.php              → Redirect to login
├── login.php              → Login (SQLi, open redirect, enumeration)
├── register.php           → Registration (mass registration, weak validation)
├── logout.php             → Session destroy
├── dashboard.php          → Account overview (IDOR via ?account_id=)
├── transfer.php           → Money transfer (CSRF, stored XSS, business logic)
├── transactions.php       → History (stored XSS, IDOR)
├── cards.php              → Card management (freeze/unblock/request)
├── analytics.php          → Spending charts
├── profile.php            → Profile editor
├── notifications.php      → Alerts center
├── search.php             → Search (reflected XSS, SQLi)
├── statements.php         → Statement download (LFI/Path Traversal)
├── upload.php             → File upload (→ RCE webshell)
├── export.php             → Export (command injection)
├── webhook.php            → Webhooks (SSRF)
├── admin.php              → Admin panel (broken access control, plaintext passwords)
├── api.php                → REST API (IDOR, SQLi, mass assignment, CORS)
├── db.php                 → MariaDB connection (root, no password)
├── csrf_poc.html          → Ready-made CSRF attack PoC
├── setup.sql              → Database schema + seed data
├── assets/
│   ├── style.css          → Global stylesheet
│   └── preview.png        → Dashboard screenshot
├── uploads/               → Uploaded files land here (webshells!)
├── exports/               → Generated export files
├── KALI-LINUX-INSTALLATION.md  → Full setup guide for Kali Linux
└── OWASPTOP10.md          → Exploitation walkthroughs for all 19 vulns
```

---

## ⚠️ Disclaimer

> **BankLab is for educational purposes only.**  
> All vulnerabilities are **intentional** and designed for learning.  
> Do **NOT** deploy this application on a public server or production environment.  
> Only use this lab on your own machine or an isolated private network.  
> The author is not responsible for any misuse of this project.

---

## 👨‍💻 Author

**Balakavi** — Security Researcher & Educator  
GitHub: [@mr-bala-kavi](https://github.com/mr-bala-kavi)

---

*Happy Hacking! 🐉*
