 <div align="center">

# Gestionnaire Libre de Parc Informatique (GLPI) Installation and Configuration on Kali Linux

Installing and configuring GLPI on Kali Linux using Apache HTTP Server, MariaDB, and PHP.

<p align="center">
  <img src="https://img.shields.io/badge/Project-GLPI%20Installation%20%26%20Configuration-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Application-GLPI-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Installation%20%26%20Configuration-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Technology-Apache%20%7C%20MariaDB%20%7C%20PHP-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Program-IAA-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Mentor-Waqas%20Karim%20(CCIE)-C00000?style=flat-square" />
  <img src="https://img.shields.io/badge/Facilitator-David%20Abran-C00000?style=flat-square" />
</p>

</div>

## 🖥️ Installation and Lab Overview

This project documents the installation and configuration of **GLPI (Gestionnaire Libre de Parc Informatique)** on Kali Linux, establishing a functional GLPI application environment.

The project focuses on preparing GLPI for deployment by configuring its web server, database, PHP environment, and local browser access. It demonstrates the installation process and the integration of the required components to make GLPI accessible through a web browser.

## 🎯 Lab Setup Objectives

The primary objectives of this project are to:

- Install and configure GLPI on Kali Linux.
- Install and configure the required web server and database.
- Configure PHP and its required extensions for GLPI.
- Set up Apache Virtual Host configuration.
- Configure local hostname resolution for browser access.
- Complete the initial GLPI installation and application setup.
- Verify GLPI accessibility through a web browser.
- Troubleshoot installation and configuration issues.
- Document the installation, configuration, and troubleshooting process..


## 🛡️ Lab Purpose and Scope

This project focuses on the installation and configuration of GLPI on Kali Linux, establishing the application environment and preparing it for use through a web browser.

It covers practical implementation in the following areas:

- GLPI application installation and setup
- Apache HTTP Server installation and configuration
- MariaDB database installation and configuration
- PHP environment setup and required extensions
- Apache Virtual Host configuration
- Local hostname resolution
- GLPI application initialization
- File ownership and permission configuration
- Installation verification and troubleshooting
- Technical documentation of the deployment process


## ⚙️ System Specifications

| 🧩 Component | ⚙️ Configuration |
|---|---|
| 🖥️ Host OS | Kali Linux 2026.3 |
| 🧠 Host RAM | 8 GB |
| ⚡ Processor | Intel Core i5 |
| 🖥️ Deployment Platform | Physical Host |
| 🗄️ Application | GLPI |
| 🌐 Web Server | Apache |
| 🗃️ Database Server | MariaDB |
| 🐘 Scripting Language | PHP |
| 🌍 Access URL | http://localhost/glpi |
| 🖥️ Agent Deployment | Virtual Machines |
| 🔍 Management Focus | IT Asset Management |
| 📦 Inventory Type | Hardware and Software |

## ⚙️ GLPI Installation and Configuration Setup Steps

## Step 1: Update Kali Linux

Update the Kali Linux package repositories and installed packages to ensure the host system is ready for GLPI installation.

**Commands:**

```bash
sudo apt update
sudo apt full-upgrade -y
```
## Step 2: Install and Configure Apache Web Server

Apache HTTP Server provides the web server environment for GLPI, handling incoming browser requests and delivering the application's web pages. It is installed and configured on Kali Linux to make the GLPI interface accessible through a web browser.

**Install Apache:**

```bash
sudo apt install apache2 -y
```

**Verify installation:**

```bash
apache2 -v
```

**Start and enable Apache:**

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

**Verify service status:**

```bash
sudo systemctl status apache2
```

<img width="1030" height="524" alt="Screenshot From 2026-12-01 22-56-52" src="https://github.com/user-attachments/assets/c9338a0b-20fa-4e63-91c6-62e2fb40ee4a" />


## Step 3: Install and Configure MariaDB

MariaDB provides the database services required by GLPI to store application data, user accounts, configurations, and IT asset records. This step covers its installation, service configuration, and verification on Kali Linux.

**Install MariaDB:**

```bash
sudo apt install mariadb-server -y
```

**Verify installation:**

```bash
mariadb --version
```

**Start and enable MariaDB:**

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

**Check service status:**

```bash
sudo systemctl status mariadb
```

MariaDB is installed and configured as the database service for GLPI.

<img width="1359" height="598" alt="Screenshot From 2026-12-01 23-39-21" src="https://github.com/user-attachments/assets/51657360-b0f8-4014-b18c-4cdda6a239b9" />

## Step 4: Install PHP and Required Extensions

Install PHP and the extensions required for GLPI to communicate with the web server and database.

**Installation command:**

```bash
sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-intl php-mbstring php-xml php-zip php-bz2 php-ldap php-apcu php-cli -y
```

**Verify installation:**

```bash
php -v
```
## Step 5: Configure the GLPI Database

Configure MariaDB with a dedicated database and user account for GLPI.

### Access MariaDB

```bash
sudo mariadb
```

### Create the GLPI Database and User

Execute the following SQL commands to create the database, assign a dedicated user, and grant the required privileges.

```sql
CREATE DATABASE glpi;

CREATE USER 'glpi'@'localhost' IDENTIFIED BY 'YOUR_STRONG_PASSWORD';

GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';

GRANT SELECT ON mysql.time_zone_name TO 'glpi'@'localhost';

FLUSH PRIVILEGES;
```

Replace `YOUR_STRONG_PASSWORD` with your chosen strong password.

### Verify Database Configuration

```sql
SHOW DATABASES;
SHOW GRANTS FOR 'glpi'@'localhost';
```

### Exit MariaDB

```sql
EXIT;
```

The GLPI database and dedicated user account are now configured for the application.

## Step 6: Download and Configure GLPI

Download and extract GLPI 12.0.2 into Apache's web root directory.

**Navigate to the web root:**

```bash
cd /var/www/
```

**Download GLPI:**

```bash
sudo wget https://github.com/glpi-project/glpi/releases/download/12.0.2/glpi-12.0.2.tgz
```

**Extract the archive:**

```bash
sudo tar -xvzf glpi-12.0.2.tgz
```

**Verify extraction:**

```bash
ls -l /var/www/
```

<img width="801" height="482" alt="Screenshot From 2026-12-02 00-49-55" src="https://github.com/user-attachments/assets/5ce36ce5-954d-4091-8f13-815352a80b6e" />


## Step 7: Configure Apache Virtual Host

Configure Apache to serve GLPI from its public directory, enabling browser access.

**Create Virtual Host configuration:**

```bash
sudo nano /etc/apache2/sites-available/glpi.conf
```

**Configure the Virtual Host:**

```apache
<VirtualHost *:80>
    ServerName glpi.localhost
    DocumentRoot /var/www/glpi/public

    <Directory /var/www/glpi/public>
        Require all granted
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
</VirtualHost>
```

**Enable Apache rewrite module and GLPI site:**

```bash
sudo a2enmod rewrite
sudo a2ensite glpi.conf
```

**Test Apache configuration:**

```bash
sudo apache2ctl configtest
```

**Reload Apache:**

```bash
sudo systemctl reload apache2
```

A successful `Syntax OK` confirms that the Apache configuration passes the syntax check. GLPI is now configured as an Apache virtual host.

## Step 8: Configure GLPI Local Hostname

Configure a local hostname to access the GLPI application through a web browser.

**Edit the hosts file:**

```bash
sudo nano /etc/hosts
```

**Add the hostname mapping:**

```text
127.0.0.1    glpi.localhost
```

**Verify hostname resolution:**

```bash
getent hosts glpi.localhost
```

**Access GLPI:**

Open the following URL in your browser:

```text
http://glpi.localhost
```
<img width="1357" height="736" alt="Screenshot From 2026-12-02 01-25-16" src="https://github.com/user-attachments/assets/3748c1a8-df42-4dc2-b8da-ff610ded5108" />

# 🐞 Problems Encountered & Solutions

Documenting installation issues and their solutions helps maintain a reliable deployment process and provides a reference for future troubleshooting.

## Problem 1: MariaDB Security Script Deprecation

**Issue:**

Running `mysql_secure_installation` displayed a deprecation warning because Kali Linux uses MariaDB's Debian security configuration, where the script is no longer required.

**Solution:**

Access MariaDB directly using:

```bash
sudo mariadb
```

## Problem 2: GLPI Cache Directory Permission Error

**Issue:**

GLPI reported insufficient write permissions for the `files/_cache/` directory during installation.

**Solution:**

Assign the Apache service ownership and appropriate permissions:

```bash
sudo chown -R www-data:www-data /var/www/glpi/files
sudo chmod -R u+rwX /var/www/glpi/files
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

**Result:** These changes are intended to resolve the cache directory write-access issue.

# 💡 What I Learned

Through this project, I gained practical experience installing and configuring GLPI on Kali Linux and preparing it for deployment in a web server environment.

The key concepts and skills I developed include:

### 1. Apache Web Server Configuration
I learned how to install, configure, and manage Apache HTTP Server to host GLPI.

### 2. MariaDB Database Configuration
I gained experience installing MariaDB, creating databases and user accounts, and configuring database privileges.

### 3. PHP Environment Setup
I learned how PHP and its required extensions support GLPI application functionality.

### 4. GLPI Installation and Deployment
I gained practical experience downloading, extracting, and preparing GLPI for deployment on Linux.

### 5. Apache Virtual Host Configuration
I learned how to configure virtual hosts, define document roots, and enable local hostname resolution.

### 6. Linux File Permissions
I developed practical skills in managing directory ownership and permissions to ensure proper application access.

### 7. Troubleshooting and Documentation
I improved my ability to identify installation errors, troubleshoot configuration issues, apply solutions, and document technical procedures.

# 🔐 Security & Ethical Use

This project is intended for educational purposes and authorized system administration. All installation, configuration, and testing activities should be performed on systems owned by the user or with appropriate authorization.

Security best practices, including proper file permissions, secure database credentials, and responsible application configuration, should be maintained throughout the deployment.

# 🛠️ Tools & Resources

The following tools and resources were used in the GLPI installation and configuration project.

- **GLPI:** https://glpi-project.org/
- **Kali Linux:** https://www.kali.org/
- **Apache HTTP Server:** https://httpd.apache.org/
- **MariaDB:** https://mariadb.org/
- **PHP:** https://www.php.net/
- **Oracle VirtualBox:** https://www.virtualbox.org/

# 👤 Author

**Amon Alex**  
BSc Cybersecurity Student | Electronics & Telecommunications Engineering

**LinkedIn:** [Amon Alex](https://www.linkedin.com/in/amon-lowasa-60877a42a/)


# **📌 Project Information**

**Project Title:** GLPI Installation and Configuration | **Institution:** Institute of Accountancy Arusha (IAA) | **Program:** Bachelor of Science in Cybersecurity | **Mentor:** Waqas Karim (CCIE) | **Facilitator:** David Abran | **Platform:** Kali Linux 2026.3 | **Application:** GLPI 12.0.2 | **Web Server:** Apache HTTP Server | **Database Server:** MariaDB | **Project Type:** Installation and Configuration



