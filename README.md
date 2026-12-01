
<div align="center">

# GLPI Installation and IT Asset Management

Deploying and configuring GLPI to demonstrate centralized IT asset management and endpoint monitoring.

<p align="center">
  <img src="https://img.shields.io/badge/Project-GLPI%20IT%20Asset%20Management-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Application-GLPI-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-IT%20Asset%20Management-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Technology-ITSM%20%7C%20ITAM-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Program-IAA-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Mentor-Waqas%20Karim%20(CCIE)-C00000?style=flat-square" />
  <img src="https://img.shields.io/badge/Facilitator-David%20Abran-C00000?style=flat-square" />
</p>

</div>

## 🖥️ Installation and Lab Overview

This project documents the installation and configuration of **GLPI (Gestionnaire Libre de Parc Informatique)** on Kali Linux to establish a centralized IT asset management system.

The project focuses on hardware and software inventory, endpoint monitoring, and IT asset administration. GLPI Agents will be deployed on virtual machines to collect system information and report it to the central GLPI server, demonstrating centralized computer inventory management.

## 🎯 Lab setup objectives

The primary objectives of this project are to:

- Install and configure GLPI on Kali Linux.
- Set up and configure the required web server and database.
- Access and configure the GLPI management interface.
- Establish GLPI as a centralized IT asset management platform.
- Deploy GLPI Agents on virtual machines.
- Configure communication between GLPI Agents and the central server.
- Collect and monitor hardware and software inventory.
- Demonstrate centralized computer inventory management.
- Document the installation, configuration, and troubleshooting process.


## 🛡️ Lab Purpose and Scope

This project focuses on deploying GLPI as a centralized IT asset management platform to improve asset visibility, inventory tracking, and endpoint administration.

It supports practical implementation in the following areas:

- Centralized IT asset management
- Hardware inventory and tracking
- Software inventory and monitoring
- Endpoint management using GLPI Agents
- Computer asset identification and documentation
- IT incident and service request management
- System administration and asset reporting
- IT infrastructure monitoring and management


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
