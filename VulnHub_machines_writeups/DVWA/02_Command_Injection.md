# DVWA — OS Command Injection

## 1. Executive Summary

This lab explores an Operating System (OS) Command Injection vulnerability using Damn Vulnerable Web Application (DVWA).

The vulnerability occurs when an application incorporates user-controlled input into an operating-system command without appropriate validation or safe command execution.

The objective was to understand how untrusted input can alter the intended command, observe the execution context, evaluate the security implications, and identify secure implementation practices.

**Lab Environment**

| Component | Configuration |
|---|---|
| Attacker / Lab machine | Kali Linux |
| Vulnerable application | DVWA |
| DVWA package | 2.5-0kali1 |
| Web server | Apache |
| Database | MariaDB |
| Application URL | http://127.0.0.1:42001 |
| Security level | Low |
| Vulnerability | OS Command Injection |

All testing was performed against my own local DVWA installation.

## 2. Understanding the Vulnerability

OS Command Injection occurs when an application passes untrusted input to an operating-system shell in a way that allows an attacker to modify the intended command.

For example, a web application may accept an IP address and execute a ping command.

If the application directly concatenates user input into a shell command, specially crafted input may cause additional commands to execute.

### Root Cause

The vulnerable implementation pattern is conceptually similar to:

```php
$target = $_REQUEST['ip'];
$cmd = shell_exec('ping -c 3 ' . $target);
```

The application combines a system command with user-controlled input and passes the resulting string to the shell.

This creates an opportunity for command injection.

## 3. Reconnaissance and Environment Setup

DVWA was installed on Kali Linux using the distribution package.

The required services were started:

```bash
sudo systemctl start apache2
sudo systemctl start mariadb
```

DVWA was launched using:

```bash
sudo dvwa-start
```

The application was accessed locally through:

```text
http://127.0.0.1:42001/login.php
```

Default lab credentials were used, and the DVWA database was initialized through the Setup page.

## 4. Baseline Testing

Before testing for injection, a normal IP address was submitted.

**Input:**

```text
127.0.0.1
```

**Observation:**

The application executed the ping command and displayed the expected ping output.

This established the normal behavior of the application.

## 5. Exploitation — Controlled Command Injection

The security level was set to Low.

A controlled test was performed using:

```text
127.0.0.1; whoami
```

### Observation

The application displayed the ping output followed by:

```text
_dvwa
```

### Technical Analysis

The semicolon (`;`) is a shell command separator.

It allows the shell to execute another command after the preceding command.

The injected command was executed in the operating-system context of the DVWA application process.

This demonstrated that user-controlled input could influence shell command execution.

## 6. Execution Context Enumeration

To understand the privileges of the process executing the injected command, the following command was tested:

```text
127.0.0.1; id
```

**Observed output:**

```text
uid=128(_dvwa) gid=133(_dvwa) groups=133(_dvwa)
```

### Interpretation

| Attribute | Observed value | Meaning |
|---|---|---|
| UID | 128 | Numerical user identifier |
| Username | _dvwa | Account executing the command |
| GID | 133 | Primary group identifier |
| Group | _dvwa | Process group membership |

The results show that the injected command ran under the restricted `_dvwa` account.

It did not execute as the interactive Kali terminal user.

### Security Significance

Running a web application under a restricted service account follows the Principle of Least Privilege.

If an application is compromised, restricted permissions can reduce the potential impact compared with running the application as root.

However, least privilege does not eliminate the underlying command injection vulnerability.

## 7. Security Impact

Depending on the application's execution privileges and system configuration, successful OS Command Injection may allow an attacker to:

- Execute unintended operating-system commands.
- Read accessible files.
- Modify files for which the application account has write permissions.
- Obtain information about the underlying system.
- Potentially compromise additional resources if the application has excessive privileges.

The actual impact depends on the permissions of the executing process and other security controls.

## 8. Secure Software Engineering — Remediation

The preferred remediation is to avoid invoking an operating-system shell when an application can accomplish the same task using a native programming-language API.

For example, instead of constructing a shell command from user input:

```php
$cmd = shell_exec('ping -c 3 ' . $target);
```

Use a safer design:

1. Validate the input against an allowlist.
2. Use an appropriate native networking API where possible.
3. Avoid passing untrusted strings to shell execution functions.
4. Apply least-privilege permissions to the application process.
5. Handle invalid input safely and log security-relevant events.

Input validation is an additional defense, not a replacement for avoiding unsafe shell execution.

## 9. Key Learnings

- Understood the root cause of OS Command Injection.
- Learned how shell command separators can alter intended command execution.
- Distinguished the application execution context from an interactive terminal session.
- Understood the relationship between UID, GID, and Linux process identity.
- Observed the security benefits and limitations of least privilege.
- Identified safer approaches to operating-system command execution.

## 10. Conclusion

This exercise demonstrated how insufficiently controlled user input can influence operating-system command execution in a web application.

The most important lesson is that application security requires more than input validation. Developers should avoid unnecessary shell invocation, use safe APIs, enforce least privilege, and design application components to treat all external input as untrusted.

**Status:** Initial Low-security command injection testing completed.

**Next:** Compare the behavior of the Medium and High security levels and examine the corresponding defensive implementations.

---

*All testing was conducted in an intentionally vulnerable local lab environment.*