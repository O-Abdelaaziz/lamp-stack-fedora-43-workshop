<div align="center">

# 🔦 LAMP Stack on Fedora 43 Server
*Authored & instructed by **Ouakala Abdelaaziz***

![LAMP Banner](https://i.postimg.cc/bJdKxr9W/Install-LAMP-in-Fedora-1.png)

[![Fedora](https://img.shields.io/badge/Fedora-43-51A2C4?style=for-the-badge&logo=fedora&logoColor=white)](https://fedoraproject.org/)
[![Apache](https://img.shields.io/badge/Apache-2.4-D22128?style=for-the-badge&logo=apache&logoColor=white)](https://httpd.apache.org/)
[![MariaDB](https://img.shields.io/badge/MariaDB-10.5-003545?style=for-the-badge&logo=mariadb&logoColor=white)](https://mariadb.org/)
[![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![phpMyAdmin](https://img.shields.io/badge/phpMyAdmin-5.x-6C78AF?style=for-the-badge&logo=phpmyadmin&logoColor=white)](https://www.phpmyadmin.net/)

**A complete, production-ready guide to deploying a full LAMP Stack on Fedora 43 Server.**
*From a bare system to a fully operational web server — step by step.*

[Prerequisites](#-prerequisites) • [Installation](#-what-is-lamp-stack) • [Testing](#part-5-complete-lamp-stack-testing) • [Security](#-security-best-practices) • [Troubleshooting](#-troubleshooting-guide)

</div>

---

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [What is LAMP Stack?](#-what-is-lamp-stack)
- [Part 1 — System Preparation](#part-1--system-preparation)
- [Part 2 — Apache Web Server](#part-2--install-apache-web-server)
- [Part 3 — MariaDB Database](#part-3--install-mariadb-database)
- [Part 4 — PHP](#part-4--install-php)
- [Part 5 — Full Stack Testing](#part-5-complete-lamp-stack-testing)
- [Part 6 — phpMyAdmin (Optional)](#part-6-install-phpmyadmin-optional)
- [Troubleshooting Guide](#-troubleshooting-guide)
- [Quick Reference](#-quick-reference)
- [Validation Checklist](#-validation-checklist)
- [Security Best Practices](#-security-best-practices)

---

## ✅ Prerequisites

Before you begin, make sure you have the following:

| Requirement | Details |
|---|---|
| 🖥️ **Fedora 43 Server** | Fresh installation with `sudo` / root access |
| 🌐 **Internet Connection** | Stable connection for package downloads |
| 🔥 **Firewall Access** | Ability to configure firewall rules |
| 🌍 **Domain Name** *(optional)* | For production hosting |
| 📌 **Static IP** *(recommended)* | For stable server deployment |

---

## 💡 What is LAMP Stack?

**LAMP** is an acronym for a collection of open-source software used together to host dynamic web applications:

| Letter | Component | Role |
|---|---|---|
| **L** | Linux | Host operating system (Fedora 43) |
| **A** | Apache | HTTP web server |
| **M** | MariaDB | MySQL-compatible database server |
| **P** | PHP | Server-side scripting language |

> 💬 **Why MariaDB?** MariaDB is a community-driven, drop-in replacement for MySQL with notable performance improvements and a fully open development model.

---

## Part 1 — System Preparation

### 1.1 Update the System

Always begin with a fully updated system to ensure compatibility and security:

```bash
# Update package repositories and upgrade all packages
sudo dnf upgrade -y
sudo dnf update -y

# Or one line format
sudo dnf upgrade --refresh -y 

# Clean package cache (optional but recommended)
sudo dnf clean all && sudo dnf autoremove -y 
```

### 1.2 Install Basic Dependencies

```bash
sudo dnf -y install vim bash-completion curl wget telnet net-tools
```

| Package | Purpose |
|---|---|
| `vim` | Powerful terminal text editor |
| `bash-completion` | Shell auto-completion |
| `curl` / `wget` | File downloading tools |
| `telnet` | Network troubleshooting |
| `net-tools` | Network utilities (`ifconfig`, `netstat`) |

### 1.3 Configure SELinux

SELinux enforces strict security policies that can interfere with web server operations. For development environments, set it to **permissive** mode:

```bash
# Check current status
sudo sestatus
```

```bash
# Temporarily set to permissive (until next reboot)
sudo setenforce 0

# Make it permanent
sudo sed -i 's/^SELINUX=.*/SELINUX=permissive/g' /etc/selinux/config
```

To completely disable SELinux (not recommended):

```bash
sudo sed -i 's/^SELINUX=.*/SELINUX=disabled/g' /etc/selinux/config
# Requires reboot to take effect
````

Verify the change:

```bash
cat /etc/selinux/config | grep SELINUX=
# Expected: SELINUX=permissive
```

> ⚠️ **Production Note:** For production servers, configure SELinux properly rather than disabling it. See the [SELinux Troubleshooting](#selinux-issues) section for proper context management.

---

## Part 2 — Install Apache Web Server

### 2.1 Installation

```bash
sudo dnf install httpd -y
```

### 2.2 Service Management

```bash
# Enable Apache to start on boot
sudo systemctl enable httpd

# Start the service
sudo systemctl start httpd

# Restart after config changes
sudo systemctl restart httpd

# Graceful reload (no dropped connections)
sudo systemctl reload httpd

# Check service status
sudo systemctl status httpd

# Stream live logs
sudo journalctl -u httpd -f
```

### 2.3 Firewall Configuration

Open HTTP and HTTPS ports using one of the following methods:

**Method 1 — By service name (recommended):**
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

**Method 2 — By port number:**
```bash
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent
sudo firewall-cmd --reload
```

**Method 3 — Combined shorthand:**
```bash
sudo firewall-cmd --add-service={http,https} --permanent
sudo firewall-cmd --reload
```

### 2.4 Verify Apache Installation

```bash
# Find your server's IP address
ip a | grep "inet" | grep -v "127.0.0.1"
```

Then open a browser and navigate to:
```
http://your-server-ip-address
```

✅ You should see the **Fedora Apache Test Page**.

> 📁 Apache web root: `/var/www/html`

### 2.5 Optional — Domain Configuration

If you have a domain pointing to your server:

```bash
sudo nano /etc/httpd/conf/httpd.conf
```

Add the following at the end of the file (replace `EXAMPLE_DOMAIN`):

```apache
ServerAdmin admin@EXAMPLE_DOMAIN
ServerName EXAMPLE_DOMAIN:80
```

```bash
sudo systemctl restart httpd
```

---

## Part 3 — Install MariaDB Database

### 3.1 Installation

```bash
sudo dnf install mariadb-server -y

# Alternative: install MySQL instead
# sudo dnf install mysql-server -y
```

### 3.2 Character Set Configuration

Set UTF-8 as the default character set for proper internationalization support:

```bash
sudo vim /etc/my.cnf.d/mariadb-server.cnf
```

Add the following under the `[mysqld]` section:

```ini
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
```

### 3.3 Service Management

```bash
# Enable MariaDB at boot:
sudo systemctl enable mariadb
# Start MariaDB service:
sudo systemctl start mariadb
# Restart after configuration changes:
sudo systemctl restart mariadb
# Check service status:
sudo systemctl status mariadb

# View real-time logs
sudo journalctl -u mariadb -f

# Verify MariaDB is listening on port 3306
ss -antpl | grep 3306
```

Expected output:
```
LISTEN 0  80  *:3306  *:*  users:(("mariadbd",pid=4542,fd=20))
```

### 3.4 Secure the MariaDB Installation

Run the interactive security script to remove dangerous defaults:

```bash
sudo mysql_secure_installation
```

Use the following answers:

| Prompt | Answer | Reason |
|---|---|---|
| Enter current root password | *(press Enter)* | No password set yet |
| Switch to unix_socket auth | `n` | Keep standard authentication |
| Change root password? | `n` | `sudo` access is sufficient |
| Remove anonymous users? | `y` | Remove default anonymous accounts |
| Disallow remote root login? | `y` | Root should only connect locally |
| Remove test database? | `y` | Remove the example database |
| Reload privilege tables? | `y` | Apply all changes immediately |

### 3.5 Create a Database and User

Access the MariaDB shell:

```bash
sudo mysql
```

Run the following SQL commands (replace credentials with your own):

```sql
-- Create a database
CREATE DATABASE webdata;

-- Create a dedicated user
CREATE USER 'webuser'@'localhost' IDENTIFIED BY 'YourStrong_Password123!';

-- Grant full privileges on the database
GRANT ALL ON webdata.* TO 'webuser'@'localhost';

-- Apply changes
FLUSH PRIVILEGES;

-- Exit
quit
```

> 🔐 **Password Tip:** Use a mix of uppercase, lowercase, numbers, and special characters.

### 3.6 Firewall Configuration for MariaDB

Only enable remote access if strictly required:

```bash
sudo firewall-cmd --add-service=mysql --permanent
sudo firewall-cmd --reload
```

> ⚠️ **Warning:** Remote database access is a security risk. Restrict by IP if enabled.

---

## Part 4 — Install PHP

### 4.1 Installation

```bash
sudo dnf install php -y
```

### 4.2 Install PHP Modules

```bash
sudo dnf install php-common php-mysqlnd php-cli php-mbstring php-pear \
  php-curl php-gd php-xml php-bcmath php-fpm php-zip php-json -y
```

| Module | Purpose |
|---|---|
| `php-mysqlnd` | MariaDB / MySQL connectivity |
| `php-mbstring` | Multi-byte string support |
| `php-curl` | HTTP requests from PHP |
| `php-gd` | Image processing |
| `php-xml` | XML parsing and generation |
| `php-bcmath` | Arbitrary precision mathematics |
| `php-zip` | ZIP archive handling |

> 📌 **Note for AlmaLinux / Rocky Linux:** The `php-mcrypt` package is unavailable — this is the only difference from Fedora.

### 4.3 Verify PHP Installation

```bash
php -v       # Check version
php -m       # List loaded modules
```

### 4.4 Test PHP with Apache

Restart Apache to load the PHP module:

```bash
sudo systemctl restart httpd
```

Create a test info file:

```bash
sudo nano /var/www/html/info.php
```

```php
<?php
phpinfo();
?>
```

Visit in your browser:
```
http://your-server-ip/info.php
```

✅ You should see the **PHP Configuration Page**.

> 🔒 **Remove this file after testing** — it exposes sensitive system information:
> ```bash
> sudo rm /var/www/html/info.php
> ```

---

## Part 5: Complete LAMP Stack Testing

### 5.1 Database Connection Test

Create a comprehensive PHP test file to verify all components are communicating:

```bash
sudo nano /var/www/html/phptest.php
```

```php
<html>
    <head>
        <title>LAMP Stack Test</title>
        <style>
            body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
            .success { color: green; font-weight: bold; }
            .error   { color: red;   font-weight: bold; }
            .card    { background: white; padding: 20px; border-radius: 8px;
                       box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        </style>
    </head>
    <body>
        <div class="card">
            <h1>LAMP Stack Verification</h1>
            <?php
            echo '<p class="success">✅ PHP is working correctly!</p>';

            $servername = "localhost";
            $username   = "webuser";                  // ← your username
            $password   = "YourStrong_Password123!";  // ← your password

            $conn = mysqli_connect($servername, $username, $password);

            if (!$conn) {
                echo '<p class="error">❌ Database connection failed: ' . mysqli_connect_error() . '</p>';
            } else {
                echo '<p class="success">✅ Database connection successful!</p>';
                mysqli_close($conn);
            }

            echo '<p>📱 PHP Version: ' . phpversion() . '</p>';
            ?>
            <hr>
            <p>🎉 LAMP Stack is fully operational on Fedora 43!</p>
        </div>
    </body>
</html>
```

Navigate to `http://your-server-ip/phptest.php`. Expected output:

```
✅ PHP is working correctly!
✅ Database connection successful!
📱 PHP Version: 8.x.x
```

### 5.2 Full Stack Verification

```bash
# Confirm all three services are running
sudo systemctl status httpd mariadb php-fpm

# Confirm ports are open and listening
sudo netstat -tulpn | grep -E '(80|443|3306)'

# Quick PHP sanity check
echo "<?php echo 'PHP works!'; ?>" | php
```

---

## Part 6: Install phpMyAdmin (Optional)

phpMyAdmin provides a graphical, browser-based interface for database management.

### 6.1 Installation

```bash
sudo dnf install phpMyAdmin -y

# Verify the installation
rpm -qi phpMyAdmin
```

### 6.2 Apache Configuration

```bash
sudo nano /etc/httpd/conf.d/phpMyAdmin.conf
```

**Option A — Allow all access** *(development only)*:
```apache
<Directory /usr/share/phpMyAdmin>
    AddDefaultCharset UTF-8
    Require all granted
</Directory>
```

**Option B — Restrict by IP** *(recommended)*:
```apache
<Directory /usr/share/phpMyAdmin/>
    Require ip 127.0.0.1
    Require ip ::1
    Require ip 192.168.1.0/24   # Your local network
    Require ip 203.0.113.0      # A specific remote IP
</Directory>
```

```bash
# Restart Apache:
sudo systemctl restart httpd
```

### 6.3 Access phpMyAdmin

```
http://your-server-ip/phpmyadmin
```

Login with `webuser` and your chosen password. To log in as `root`, first set a root password:

```bash
sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewRootPassword';"
```

### 6.4 Performance Optimization

**Enable PHP OpCache:**

```bash
sudo nano /etc/php.d/10-opcache.ini
```

```ini
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=4000
opcache.revalidate_freq=60
opcache.fast_shutdown=1
```

**Optimize MariaDB:**

```bash
sudo nano /etc/my.cnf.d/mariadb-server.cnf
```

Add under `[mysqld]`:

```ini
max_connections       = 150
query_cache_size      = 64M
innodb_buffer_pool_size = 1G
```

### 6.5 Security Hardening

**Rename the phpMyAdmin URL** (security through obscurity):

```bash
sudo mv /usr/share/phpMyAdmin /usr/share/phpmyadmin-secret
sudo sed -i 's/phpMyAdmin/phpmyadmin-secret/g' /etc/httpd/conf.d/phpMyAdmin.conf
sudo systemctl restart httpd
```

Access at: `http://your-server-ip/phpmyadmin-secret`

---

## 🔧 Troubleshooting Guide

### Apache Issues

| Problem | Solution |
|---|---|
| Apache won't start | `sudo journalctl -u httpd -n 50` |
| Port 80 already in use | `sudo netstat -tulpn \| grep :80` — find and stop conflicting service |
| Permission denied | Temporarily disable SELinux: `sudo setenforce 0` |
| Connection refused | Check firewall: `sudo firewall-cmd --list-all` |

### MariaDB Issues

| Problem | Solution |
|---|---|
| Can't connect to database | `sudo systemctl status mariadb` |
| Access denied for user | `sudo mysql -e "ALTER USER 'user'@'localhost' IDENTIFIED BY 'newpass';"` |
| Port 3306 not listening | `sudo grep bind-address /etc/my.cnf.d/mariadb-server.cnf` |
| Connection timeout | `sudo firewall-cmd --list-services` |

### PHP Issues

| Problem | Solution |
|---|---|
| PHP not processing | `sudo dnf install php` then restart Apache |
| Missing extensions | `sudo dnf search php-` to find available modules |
| White screen / blank page | Enable errors in `/etc/php.ini`: `display_errors = On` |
| File not found | Fix permissions: `sudo chown apache:apache /var/www/html/` |

### SELinux Issues

```bash
# View recent SELinux denials
sudo ausearch -m avc -ts recent

# Set proper context for web files
sudo chcon -R -t httpd_sys_content_t /var/www/html/

# Allow Apache to connect to databases
sudo setsebool -P httpd_can_network_connect_db 1
```

---

## 📖 Quick Reference

### Essential Commands

| Task | Command |
|---|---|
| **Apache** | |
| Restart Apache | `sudo systemctl restart httpd` |
| Apache status | `sudo systemctl status httpd` |
| Apache error log | `sudo tail -f /var/log/httpd/error_log` |
| **MariaDB** | |
| Access database shell | `sudo mysql` |
| Backup a database | `mysqldump -u user -p database > backup.sql` |
| Restore a database | `mysql -u user -p database < backup.sql` |
| **PHP** | |
| Check PHP syntax | `php -l filename.php` |
| Show PHP config | `php -i \| grep directive` |
| **Firewall** | |
| List all rules | `sudo firewall-cmd --list-all` |
| Add a service | `sudo firewall-cmd --add-service=http --permanent` |

### Directory Structure

| Path | Purpose |
|---|---|
| `/var/www/html/` | Website root directory |
| `/etc/httpd/conf/` | Apache main configuration |
| `/etc/httpd/conf.d/` | Additional Apache configurations |
| `/etc/my.cnf.d/` | MariaDB configuration |
| `/etc/php.ini` | PHP configuration |
| `/var/log/httpd/` | Apache log files |
| `/var/log/mariadb/` | MariaDB log files |

---

## ✔️ Validation Checklist

After completing the setup, verify each item:

- [ ] Apache responds on port 80 — `curl http://localhost`
- [ ] MariaDB service is running — `sudo systemctl status mariadb`
- [ ] PHP processes correctly — `php -v`
- [ ] PHP can connect to the database — test via `phptest.php`
- [ ] Firewall allows HTTP and HTTPS traffic
- [ ] SELinux is configured appropriately for your environment
- [ ] All services start automatically on boot — `sudo systemctl list-unit-files | grep enabled`
- [ ] `info.php` and `phptest.php` test files have been removed
- [ ] phpMyAdmin is accessible *(if installed)*

---

## 🔒 Security Best Practices

### 1. Enable Automatic Security Updates

```bash
sudo dnf install dnf-automatic -y
sudo systemctl enable --now dnf-automatic.timer
```

### 2. Set Correct File Permissions

```bash
sudo chown -R apache:apache /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

### 3. Disable Directory Listing

Edit `/etc/httpd/conf/httpd.conf` and change:
```apache
# Before
Options Indexes FollowSymLinks

# After
Options FollowSymLinks
```

### 4. Harden PHP Settings

```bash
sudo nano /etc/php.ini
```

```ini
expose_php         = Off
display_errors     = Off
log_errors         = On
allow_url_fopen    = Off
allow_url_include  = Off
```

### 5. Add Apache Security Headers

Add to `/etc/httpd/conf/httpd.conf`:

```apache
Header always set X-Frame-Options        "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set X-XSS-Protection       "1; mode=block"
```

### 6. Harden the Database

```bash
# Remove empty/anonymous users
sudo mysql -e "DELETE FROM mysql.user WHERE User='';"

# Drop the test database
sudo mysql -e "DROP DATABASE IF EXISTS test;"

# Reload privileges
sudo mysql -e "FLUSH PRIVILEGES;"
```

### 7. Install a Free SSL Certificate

```bash
sudo dnf install certbot python3-certbot-apache -y
sudo certbot --apache
```

---

## 📎 Appendix: Virtual Host Configuration

```apache
# /etc/httpd/conf.d/example.com.conf
<VirtualHost *:80>
    ServerName        example.com
    ServerAlias       www.example.com
    ServerAdmin       webmaster@example.com
    DocumentRoot      /var/www/html/example

    <Directory /var/www/html/example>
        Options       FollowSymLinks
        AllowOverride All
        Require       all granted
    </Directory>

    ErrorLog  /var/log/httpd/example-error.log
    CustomLog /var/log/httpd/example-access.log combined
</VirtualHost>
```

---

## 📝 Final Notes

- **Backup regularly** — automate backups for `/var/www/html` and all databases
- **Monitor logs** — review `/var/log/httpd/` and `/var/log/mariadb/` periodically
- **Consider caching** — Redis or Memcached can dramatically improve performance
- **Keep everything updated** — security patches are released frequently

---

<div align="center">

🎉 **Congratulations — your LAMP Stack is live on Fedora 43!**

*If you found this guide helpful, consider starring the repository.*

## 👨‍🏫 Instructor

**Ouakala Abdelaaziz**
> Feel free to reach out with questions or connect on [LinkedIn](https://www.linkedin.com/in/abdelaaziz-ouakala/) · [GitHub](https://github.com/O-Abdelaaziz/)

</div>
