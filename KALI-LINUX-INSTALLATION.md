# 🐉 BankLab — Kali Linux Installation Guide

> **A deliberately vulnerable banking web application for security research and penetration testing practice.**  
> Built for Kali Linux using the native Apache2 + MariaDB + PHP stack. No XAMPP required.

---

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1 — Clone the Repository](#step-1--clone-the-repository)
3. [Step 2 — Install Required Software](#step-2--install-required-software)
4. [Step 3 — Start Services](#step-3--start-services)
5. [Step 4 — Link Project to Web Root](#step-4--link-project-to-web-root)
6. [Step 5 — Set File Permissions](#step-5--set-file-permissions)
7. [Step 6 — Import the Database](#step-6--import-the-database)
8. [Step 7 — Fix MariaDB Authentication for PHP](#step-7--fix-mariadb-authentication-for-php)
9. [Step 8 — Install phpMyAdmin (Optional)](#step-8--install-phpmyadmin-optional)
10. [Step 9 — Access the Lab](#step-9--access-the-lab)
11. [Test Accounts](#-test-accounts)
12. [Starting the Lab After Reboot](#-starting-the-lab-after-reboot)
13. [Troubleshooting](#️-troubleshooting)

---

## Prerequisites

Kali Linux 2023.x or later (fresh install or existing). You need:

- Terminal access
- `sudo` / root privileges
- Internet connection (for `apt` packages)

---

## Step 1 — Clone the Repository

Open a terminal and run:

```bash
cd ~
git clone https://github.com/mr-bala-kavi/bank-lab-kali-linux.git
cd bank-lab-kali-linux
```

> 💡 This creates the project folder at `/home/kali/bank-lab-kali-linux`

---

## Step 2 — Install Required Software

Kali Linux ships with Apache2, MariaDB, and PHP pre-installed. Run the commands below to make sure everything is present and up to date.

### Check what's already installed

```bash
apache2 -v          # Should show: Server version: Apache/2.x.x
php --version       # Should show: PHP 8.x.x
mysql --version     # Should show: mysql from MariaDB ...
```

### Install if missing

If any of the above commands fail with "command not found", install the full stack:

```bash
sudo apt update
sudo apt install -y apache2 mariadb-server php php-mysqli php-mbstring php-zip libapache2-mod-php
```

### Enable required Apache modules

```bash
sudo a2enmod rewrite
sudo a2enmod php8.4    # Replace 8.4 with your installed PHP version if different
```

> ✅ **Most Kali Linux installations already have all of this — you can skip to Step 3.**

---

## Step 3 — Start Services

Start Apache (web server) and MariaDB (database):

```bash
sudo systemctl start apache2
sudo systemctl start mysql
```

Verify both are running:

```bash
systemctl status apache2
systemctl status mysql
```

You should see `active (running)` for both. If not, see [Troubleshooting](#️-troubleshooting).

---

## Step 4 — Link Project to Web Root

Apache serves files from `/var/www/html/`. Create a symlink so Apache finds the project:

```bash
sudo ln -s /home/kali/bank-lab-kali-linux /var/www/html/bank-lab
```

Verify the symlink:

```bash
ls -la /var/www/html/bank-lab
# Expected: /var/www/html/bank-lab -> /home/kali/bank-lab-kali-linux
```

> ⚠️ If the symlink already exists and points to an old path, remove it first:
> ```bash
> sudo rm -f /var/www/html/bank-lab
> sudo ln -s /home/kali/bank-lab-kali-linux /var/www/html/bank-lab
> ```

---

## Step 5 — Set File Permissions

Allow Apache (`www-data`) to read and write to the project:

```bash
# Allow Apache to traverse your home directory
sudo chmod o+x /home/kali

# Give read/execute permission on all project files
sudo chmod -R 755 /home/kali/bank-lab-kali-linux

# Full write access to uploads and exports (required for file upload & RCE labs)
sudo chmod -R 777 /home/kali/bank-lab-kali-linux/uploads
sudo chmod -R 777 /home/kali/bank-lab-kali-linux/exports
```

---

## Step 6 — Import the Database

Create the `bank_lab` database and seed all test users, accounts, cards, and transactions:

```bash
sudo mysql -u root < /home/kali/bank-lab-kali-linux/setup.sql
```

Verify the import succeeded:

```bash
mysql -u root -e "USE bank_lab; SELECT id, username, password FROM users;"
```

Expected output — all 6 users:

```
+----+----------+-------------+
| id | username | password    |
+----+----------+-------------+
|  1 | alice    | password123 |
|  2 | bob      | qwerty999   |
|  3 | carol    | carol2024   |
|  4 | dave     | dave1234    |
|  5 | test     | Test@123    |
|  6 | admin    | Admin@123   |
+----+----------+-------------+
```

> ⚠️ **If you see `ERROR 1062: Duplicate entry`** — that's fine!  
> It means the database was already imported. Your data is intact, just ignore the error.

---

## Step 7 — Fix MariaDB Authentication for PHP

By default, Kali's MariaDB uses `unix_socket` authentication for root (only works with `sudo`).  
PHP cannot use `sudo`, so we switch root to password authentication with an **empty password** to match `db.php`:

```bash
sudo mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED BY ''; FLUSH PRIVILEGES;"
```

Test that PHP can connect directly:

```bash
mysql -u root -e "SELECT 'PHP connection OK';"
```

> 💡 **Why this step?**  
> Your `db.php` connects as `root` with no password. Without this fix, all pages return `Connection failed`.

---

## Step 8 — Install phpMyAdmin (Optional)

phpMyAdmin gives you a visual browser-based interface to manage the database — view tables, edit rows, run SQL queries.

### Install

```bash
sudo apt install -y phpmyadmin
```

> When the installer prompts for a web server, select **apache2** using Space then Enter.  
> When asked to configure the database with `dbconfig-common`, select **Yes** and leave the password blank.

### Enable in Apache

```bash
sudo ln -sf /etc/phpmyadmin/apache.conf /etc/apache2/conf-enabled/phpmyadmin.conf
sudo systemctl restart apache2
```

### Allow empty root password login

```bash
sudo sed -i "s|// \$cfg\['Servers'\]\[\$i\]\['AllowNoPassword'\] = TRUE;|\$cfg['Servers'][\$i]['AllowNoPassword'] = TRUE;|g" /etc/phpmyadmin/config.inc.php
```

### Access phpMyAdmin

Open: **http://localhost/phpmyadmin/**  
Login: **Username** = `root` | **Password** = *(leave blank)*

---

## Step 9 — Access the Lab

Open your browser and go to:

```
http://localhost/bank-lab/login.php
```

🎉 **BankLab is now live!**

### All available pages

| Page           | URL                                          |
|----------------|----------------------------------------------|
| 🔑 Login        | http://localhost/bank-lab/login.php          |
| 📝 Register     | http://localhost/bank-lab/register.php       |
| 📊 Dashboard    | http://localhost/bank-lab/dashboard.php      |
| 🛡️ Admin Panel  | http://localhost/bank-lab/admin.php          |
| 💳 Cards        | http://localhost/bank-lab/cards.php          |
| 💸 Transfer     | http://localhost/bank-lab/transfer.php       |
| 📄 Statements   | http://localhost/bank-lab/statements.php     |
| 🔍 Search       | http://localhost/bank-lab/search.php         |
| 📤 Upload       | http://localhost/bank-lab/upload.php         |
| 📥 Export       | http://localhost/bank-lab/export.php         |
| 🔔 Notifications| http://localhost/bank-lab/notifications.php  |
| 🌐 Webhook      | http://localhost/bank-lab/webhook.php        |
| 🔌 API          | http://localhost/bank-lab/api.php            |
| 🗄️ phpMyAdmin   | http://localhost/phpmyadmin/                 |

---

## 👤 Test Accounts

| Username | Password     | Role         | Account ID | Balance      |
|----------|--------------|--------------|------------|--------------|
| `alice`  | `password123`| Regular User | 101        | $12,500      |
| `bob`    | `qwerty999`  | Regular User | 102        | $4,820       |
| `carol`  | `carol2024`  | Regular User | 103        | $31,200      |
| `dave`   | `dave1234`   | Regular User | 104        | $9,600       |
| `test`   | `Test@123`   | Regular User | 105        | $1,000,000   |
| `admin`  | `Admin@123`  | System Admin | —          | Admin only   |

---

## 🔄 Starting the Lab After Reboot

Every time you reboot Kali, run these two commands to bring the lab back up:

```bash
sudo systemctl start apache2
sudo systemctl start mysql
```

Then open: **http://localhost/bank-lab/login.php** — all data is persistent.

### Make services start automatically on boot (optional)

```bash
sudo systemctl enable apache2
sudo systemctl enable mysql
```

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---------|-----|
| `403 Forbidden` in browser | Run `sudo chmod o+x /home/kali` |
| `Connection failed` PHP error | Re-run Step 7 (MariaDB auth fix) |
| Blank/white page | Check `sudo journalctl -u apache2 --no-pager \| tail -20` |
| `Duplicate entry` on SQL import | Safe to ignore — data already exists |
| Symlink not working | `sudo rm -f /var/www/html/bank-lab && sudo ln -s /home/kali/bank-lab-kali-linux /var/www/html/bank-lab` |
| `500 Internal Server Error` | Check `sudo tail -20 /var/log/apache2/error.log` |
| phpMyAdmin login fails | Re-run the AllowNoPassword sed command in Step 8 |
| Services not starting | Run `sudo systemctl status apache2` or `sudo systemctl status mysql` for details |
| Username taken but can't login | User exists in `users` but has no account — run: `mysql -u root bank_lab -e "SELECT u.id,u.username,a.id AS account_id FROM users u LEFT JOIN accounts a ON u.id=a.user_id;"` to find orphaned users |

---

## 🔓 Intentional Vulnerabilities (OWASP Top 10)

This lab intentionally contains the following vulnerabilities for practice:

| # | Vulnerability | Where |
|---|---------------|-------|
| A01 | Broken Access Control (IDOR) | `dashboard.php?account_id=101` → try 102, 103 |
| A01 | Missing Auth on Admin Panel | `/admin.php` accessible without admin login |
| A02 | Sensitive Data Exposure | Admin panel shows plaintext passwords |
| A03 | SQL Injection | `login.php`, `search.php` |
| A03 | Stored XSS | Transaction memo field in `transfer.php` |
| A07 | Open Redirect | `login.php?redirect=https://evil.com` |
| A08 | CSRF | `transfer.php` (see `csrf_poc.html`) |
| A10 | Unrestricted File Upload / RCE | `upload.php` |

See `OWASPTOP10.md` for detailed exploitation walkthroughs.

---

## 💡 Windows XAMPP vs Kali Linux — Quick Reference

| Feature        | Windows XAMPP                  | Kali Linux (Native)               |
|----------------|--------------------------------|-----------------------------------|
| Web root       | `C:\xampp\htdocs\`             | `/var/www/html/` (via symlink)    |
| Start services | XAMPP Control Panel            | `sudo systemctl start apache2 mysql` |
| DB engine      | MySQL                          | MariaDB (MySQL-compatible)        |
| PHP config     | `C:\xampp\php\php.ini`         | `/etc/php/*/apache2/php.ini`      |
| phpMyAdmin     | `http://localhost/phpmyadmin`  | `http://localhost/phpmyadmin`     |
| Project path   | `C:\xampp\htdocs\bank-lab\`    | `/home/kali/bank-lab-kali-linux/` |

---

*Happy Hacking! 🐉 — BankLab by [@mr-bala-kavi](https://github.com/mr-bala-kavi)*
