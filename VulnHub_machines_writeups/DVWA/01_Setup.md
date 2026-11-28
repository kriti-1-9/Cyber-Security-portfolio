# DVWA — Lab Setup and Environment Configuration

## 1. Overview

This document describes the setup and configuration of Damn Vulnerable Web Application (DVWA), an intentionally vulnerable web application used to practice web application security testing.

The lab provides a controlled environment for understanding common web vulnerabilities, analyzing insecure application implementations, testing security mechanisms, and studying secure coding practices.

All practical testing is performed within an isolated, locally controlled lab environment.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows |
| Virtualization Platform | Oracle VirtualBox |
| Attacker / Testing Machine | Kali Linux |
| Vulnerable Application | DVWA |
| DVWA Installation | Kali Linux package |
| Web Server | Apache 2.4 |
| Database Server | MariaDB 11.8 |
| PHP Version | PHP 8.4 |
| DVWA Package Version | 2.5-0kali1 |
| Browser | Firefox |
| Application URL | http://127.0.0.1:42001 |

## 3. Installation

DVWA was installed on Kali Linux using the APT package manager.

### Step 1: Update package repositories

```bash
sudo apt update
```

### Step 2: Install DVWA

```bash
sudo apt install dvwa -y
```

### Step 3: Verify installation

```bash
dpkg -l | grep dvwa
```

The installed package was:

```text
dvwa 2.5-0kali1
```

## 4. Starting Required Services

Apache and MariaDB are required for the web application and its database functionality.

The services can be started manually:

```bash
sudo systemctl start apache2
sudo systemctl start mariadb
```

Alternatively, Kali's DVWA package provides a startup script:

```bash
sudo dvwa-start
```

According to the package documentation, this starts the required services and opens the DVWA login page.

### Accessing DVWA

Open the following URL in Firefox:

```text
http://127.0.0.1:42001/login.php
```

### Default Login Credentials

| Field | Value |
|---|---|
| Username | admin |
| Password | password |

These are default credentials for the local intentionally vulnerable lab.

## 5. Database Configuration

On the first run, DVWA requires database initialization.

Procedure:

1. Log in to DVWA.
2. Open the Setup page.
3. Locate the **Create / Reset Database** button.
4. Click the button.
5. Wait for the database initialization confirmation.

The Kali package provides a sample database configuration at:

```text
/etc/dvwa/config/config.inc.php.dist
```

The default configuration specifies:

| Setting | Value |
|---|---|
| Database | dvwa |
| Database user | dvwa |
| Database password | p@ssw0rd |
| Database host | 127.0.0.1 |
| Database port | 3306 |

**Note:** The database used by DVWA should be dedicated to this lab. Its reset operation can delete and recreate the configured database.

## 6. DVWA Security Levels

DVWA provides different security levels to demonstrate how application defenses affect vulnerability exploitation.

| Level | Purpose |
|---|---|
| Low | Minimal security controls; useful for understanding vulnerability root causes |
| Medium | Introduces additional defensive checks |
| High | Implements stronger restrictions and input handling |
| Impossible | Demonstrates security-oriented implementation practices |

The security level can be changed through the **DVWA Security** page.

For each vulnerability, testing will begin with Low security and progressively examine the other levels.

## 7. Lab Network Configuration

DVWA is hosted directly on Kali Linux and accessed through the loopback address:

```text
127.0.0.1
```

This means the application and the testing environment are on the same machine.

Metasploitable 2 is maintained as a separate vulnerable virtual machine for additional Linux and network security exercises.

VirtualBox networking:

- NAT: Provides Kali with internet connectivity for package installation and updates.
- Host-only Adapter: Used when communication between Kali and Metasploitable 2 is required.

The two network configurations can be used together through separate virtual network adapters.

## 8. Stopping DVWA

To stop the DVWA environment, use:

```bash
sudo dvwa-stop
```

The package documentation identifies this as the corresponding shutdown command.

## 9. Security and Lab Scope

- Testing is restricted to the locally hosted DVWA application and intentionally vulnerable lab machines.
- No unauthorized external systems are targeted.
- Default credentials are used only within the local lab.
- DVWA must not be exposed to public networks or production environments.
- Vulnerability testing is performed for educational and defensive security research.

## 10. Learning Objectives

Through this lab, the following topics will be explored:

- OS Command Injection
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- File Inclusion
- File Upload vulnerabilities
- Authentication weaknesses
- Session management vulnerabilities
- Secure coding and vulnerability remediation

Each module will have its own technical documentation containing the vulnerability explanation, practical observations, security-level comparisons, impact analysis, and remediation recommendations.

## 11. References

- DVWA Official Repository: https://github.com/digininja/DVWA
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- Kali Linux Documentation: https://www.kali.org/docs/

---

**Project:** Web Application Security Testing with DVWA

**Environment:** Local VirtualBox Lab

**Status:** Environment configured and operational.