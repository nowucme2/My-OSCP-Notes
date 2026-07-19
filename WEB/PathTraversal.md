# OSCP Master Playbook -- Path Traversal

> A comprehensive reference for OSCP preparation and real-world
> penetration testing.

## Table of Contents

1.  Overview
2.  Theory
3.  Difference: Path Traversal vs LFI vs RFI
4.  Root Causes
5.  Discovery Methodology
6.  PortSwigger Learning Tracker
7.  Payload Encyclopedia
8.  Filter Bypass Techniques
9.  High-Value Files
10. Technology-Specific Targets
11. Attack Chains
12. From Traversal to RCE
13. Burp Workflow
14. Enumeration Checklist
15. HTB Practice Tracker
16. THM Practice Tracker
17. CVE Research Notes
18. OSCP Tips
19. Machine Write-up Template
20. Quick Reference

# 1. Overview

Path Traversal (Directory Traversal) allows an attacker to access files
outside the intended directory by manipulating file paths. On its own it
is usually an **information disclosure** issue, but in real engagements
it often becomes the starting point for obtaining credentials,
discovering hidden functionality, achieving Remote Code Execution (RCE),
and escalating privileges.

# 2. Theory

Typical vulnerable code:

``` php
include($_GET['page']);
```

Attacker input:

``` text
../../../etc/passwd
```

# 3. Path Traversal vs LFI vs RFI

  --------------------------------------------------------------------------
  Technique         Reads Files       Executes Code     Typical Goal
  ----------------- ----------------- ----------------- --------------------
  Path Traversal    ✅                ❌                Information
                                                        disclosure

  Local File        ✅                Sometimes         RCE through
  Inclusion                                             poisoning/chaining

  Remote File       N/A               ✅                Direct code
  Inclusion                                             execution (rare
                                                        today)
  --------------------------------------------------------------------------

# 4. Root Causes

-   Unsanitized user-controlled file paths
-   Missing canonicalization
-   Weak blacklist filtering
-   Trusting client-side validation
-   Insecure framework routing

# 5. Discovery Methodology

1.  Identify parameters that reference files.
2.  Test relative paths.
3.  Test absolute paths.
4.  Try Linux and Windows targets.
5.  Test URL encoding and double encoding.
6.  Search for configuration files, backups and source code.

## 6. PortSwigger Learning Tracker

-   [ ] Basic path traversal

-   [ ] Absolute path bypass

-   [ ] Nested traversal sequences

-   [ ] Non-recursive stripping

-   [ ] URL encoding

-   [ ] Double URL encoding

-   [ ] Validation bypass

-   [ ] Null byte

-   [ ] Start-of-path validation

-   [ ] Superfluous URL decode

# 7. Payload Encyclopedia

## Linux

``` text
../../../etc/passwd
../../../../etc/passwd
../../../../../etc/passwd
/etc/passwd
....//....//etc/passwd
..%2f..%2fetc/passwd
..%252f..%252fetc/passwd
```

## Windows

``` text
..\..\..\Windows\win.ini
..\..\..\Windows\System32\drivers\etc\hosts
C:\Windows\win.ini
```

# 8. Filter Bypass Techniques

-   URL Encoding
-   Double Encoding
-   UTF-8 Encoding
-   Mixed separators
-   Absolute paths
-   Prefix/suffix bypass
-   Null byte (legacy)
-   Traversal nesting

# 9. High-Value Files

  Target                   Why        Next Step
  ------------------------ ---------- -------------
  /etc/passwd              Users      Enumeration
  /etc/shadow              Hashes     Crack
  /home/\*/.ssh/id_rsa     SSH        Login
  .env                     Secrets    Reuse
  config.php               DB creds   SSH/DB
  wp-config.php            WP creds   Admin
  application.properties   Spring     DB
  web.config               IIS        WinRM/MSSQL
  backup.zip               Source     Review
  /etc/crontab             PrivEsc    Root
  .bash_history            Commands   Recon

# 10. Technology-Specific Targets

## PHP

-   config.php
-   wp-config.php
-   composer.json
-   vendor/

## Java

-   application.properties
-   application.yml
-   logback.xml

## ASP.NET

-   web.config
-   machine.config

## Node.js

-   package.json
-   .env

## Python

-   settings.py
-   .env

## Containers

-   Dockerfile
-   docker-compose.yml
-   kubeconfig

# 11. Attack Chains

### Chain 1

    Traversal → config.php → DB Password → SSH → User → PrivEsc

### Chain 2

    Traversal → Source Code → Hidden Upload → Web Shell → RCE

### Chain 3

    Traversal → .env → API Key → Admin → RCE

### Chain 4

    Traversal → id_rsa → SSH

### Chain 5

    Traversal → backup.zip → Source → Command Injection

### Chain 6

    LFI → Apache Log Poisoning → Include Log → RCE

### Chain 7

    LFI → Session Poisoning → Include Session → RCE

### Chain 8

    Traversal → web.config → MSSQL → xp_cmdshell

### Chain 9

    Traversal → Tomcat users.xml → Manager → WAR Upload

### Chain 10

    Traversal → Cron Script → Writable Script → Root

### Chain 11

    Traversal → Git repo → Secrets → Access

### Chain 12

    Traversal → Laravel APP_KEY → Framework Abuse

# 12. From Traversal to RCE

Possible pivots: - Credential reuse (SSH/FTP/SMB/WinRM) - Hidden upload
functionality - Hidden admin endpoints - Command injection in source
code - Log poisoning - Session poisoning - Database access - Backup
analysis

# 13. Burp Workflow

1.  Proxy
2.  Repeater
3.  Decoder
4.  Intruder
5.  Compare responses
6.  Save interesting files

# 14. Enumeration Checklist

-   [ ] Read /etc/passwd

-   [ ] Read config files

-   [ ] Read source code

-   [ ] Read backups

-   [ ] Read logs

-   [ ] Search API keys

-   [ ] Search SSH keys

-   [ ] Search DB credentials

-   [ ] Test credential reuse

-   [ ] Search upload locations

-   [ ] Search cron jobs

-   [ ] Search hidden endpoints

# 15. HTB Practice Tracker

-   [ ] **Poison** --- LFI→Log Poisoning→RCE

-   [ ] **OpenAdmin** --- Credentials→SSH

-   [ ] **NodeBlog** --- Source Review

-   [ ] **Jerry** --- Tomcat

-   [ ] **Snoopy** --- Web Enumeration

# 16. THM Practice Tracker

-   [ ] OWASP Top 10

-   [ ] File Inclusion

-   [ ] Linux PrivEsc

-   [ ] Windows PrivEsc

# 17. CVE Research Notes

Use this section to add interesting CVEs involving path traversal and
summarize: - Root cause - Exploitation - Lessons learned

# 18. OSCP Tips

-   Always think in attack chains.
-   Ask: What can I read? What secret did I obtain? How can I turn that
    into code execution?
-   Do not stop after reading `/etc/passwd`.

# 19. Machine Write-up Template

## Machine

-   Status: \[ \]
-   Platform:
-   Initial Enumeration:
-   Traversal Payload:
-   Valuable Files:
-   Credentials:
-   Initial Shell:
-   Privilege Escalation:
-   Lessons Learned:

# 20. Quick Reference

## Goal

Traversal → Secret → Access → RCE → PrivEsc

## Common Targets

-   /etc/passwd
-   .env
-   config.php
-   id_rsa
-   web.config
-   backup.zip
-   application.properties

-   Hack The Box machines worth studying

These are good examples where file disclosure, LFI, or path traversal concepts are part of the attack path (sometimes combined with another bug):

Machine	Initial Foothold	What you learn
OpenAdmin	Configuration/source disclosure → credentials → RCE	Chaining information disclosure into shell access
Poison	LFI/Log poisoning	Turning file read into RCE through log poisoning
NodeBlog	File inclusion/source disclosure	Reading source code and abusing application logic
Jerry	Configuration disclosure	Extracting credentials and obtaining a shell
Snoopy	Web enumeration + file access concepts	Chaining web vulnerabilities into compromise

These machines emphasize that the vulnerability itself rarely gives you a shell; the chain does.

TryHackMe rooms

I would recommend these in order:

OWASP Top 10 (includes Path Traversal/LFI basics)
File Inclusion
Linux PrivEsc
Windows PrivEsc
Relevant web exploitation rooms that combine multiple vulnerabilities rather than focusing on one.

##
Common Payloads (PortSwigger)
Linux
../../../etc/passwd
../../../../etc/passwd
....//....//....//etc/passwd
..%2f..%2f..%2fetc/passwd
..%252f..%252fetc/passwd
..%c0%af
..%ef%bc%8f

Absolute path:

/etc/passwd
Windows
..\..\..\windows\win.ini
..\..\..\Windows\System32\drivers\etc\hosts
C:\Windows\win.ini
High-Value Files
Linux
File	Why it matters
/etc/passwd	Enumerate users
/etc/shadow	Password hashes (if readable)
/etc/crontab	Privilege escalation opportunities
/home/*/.ssh/id_rsa	SSH private keys
/home/*/.bash_history	Previously executed commands
/root/.bash_history	Root command history
/var/www/html/config.php	Database credentials
.env	API keys and secrets
wp-config.php	WordPress credentials
database.yml	Database configuration
application.properties	Spring Boot secrets
nginx.conf / apache2.conf	Web server configuration
backup.zip	Source code
config.php.bak	Backup configuration
Windows
File	Why it matters
web.config	Database credentials
applicationHost.config	IIS configuration
Unattend.xml	Administrator passwords
sysprep.inf	Deployment credentials
hosts	Internal network mapping
SAM	Local password database (requires privilege)
SYSTEM	Required with SAM for hash extraction
