# SEC-335 Tech Journal: Linux Permission Vulnerabilities Lab
**Author:** Derek Aquino  
**Date:** December 4, 2025  
**Lab:** Class Activity 10.1 - Linux Permission Vulnerabilities

---

## Lab Overview

This lab focused on understanding and exploiting Linux permission vulnerabilities, specifically SUID (Set User ID) programs and world-writable files. These are common privilege escalation vectors used in penetration testing to gain elevated access on compromised systems.

---

## Deliverable 1: Creating and Testing SUID Program

### Creating the effective_user.c Program

First, I created a C program that displays the effective user ID of the running process. This demonstrates how SUID programs execute with different permissions than the user running them.

**Steps taken:**
```bash
cd ~/week12
nano effective_user.c
```

I added the following code from the lab instructions:

```c
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
    struct passwd *pw;
    uid_t uid;
    
    uid = geteuid();
    pw = getpwuid(uid);
    if (pw)
    {
        puts(pw->pw_name);
        exit(EXIT_SUCCESS);
    }
    else
    {
        puts("Error");
        exit(EXIT_FAILURE);
    }
}
```

**Compilation:**
```bash
gcc effective_user.c -o effective_user
```

### Setting Up SUID Permissions

To make the program run with root privileges regardless of who executes it, I changed ownership to root and set the SUID bit:

```bash
sudo chown root:root effective_user
sudo chmod u+s effective_user
```

### Testing the Program

When I ran `./effective_user` as my regular user (champuser), the program printed **"root"** instead of "champuser". This confirms the SUID bit is working - the program executes with the effective user ID of the file owner (root), not the user running it.

**Key takeaway:** SUID programs are powerful but dangerous. If a SUID root program has vulnerabilities, it can be exploited to gain root access.

---

## Deliverable 2: Understanding Octal Permissions

### Analyzing /usr/bin/passwd

I examined the permissions of the system's `passwd` program using both `ls -l` and `stat`:

```bash
stat /usr/bin/passwd
```

**Results:**
- Octal permissions: **4755**
- Breaking this down:
  - **4** = SUID bit set
  - **7** = Owner (root) has rwx (4+2+1)
  - **5** = Group has r-x (4+0+1)
  - **5** = Others have r-x (4+0+1)

The leading **4** in the octal code indicates the SUID bit is set. In `ls -l` output, this appears as `rwsr-xr-x` where the 's' replaces the 'x' in the owner's execute position.

### My effective_user Program

I then checked my own program:

```bash
ls -l effective_user
```

**Output:** `-rwsrwxr-x 1 root root 16112 Dec 4 20:45 effective_user`

The permissions show the SUID bit is set (the 's' in `rws`), and the file is owned by root.

---

## Deliverable 3: Confirming SUID Execution

After setting up the SUID bit, I executed the program as a normal user (champuser):

```bash
./effective_user
```

**Output:** `root`

This confirms that even though I'm logged in as `champuser`, the program runs with root's effective UID because of the SUID bit. This is exactly how legitimate system programs like `passwd` work - they need elevated privileges to modify system files.

---

## Deliverable 4: Finding SUID Programs System-Wide

### The Hunt for SUID Files

To find all SUID programs on my Kali system, I used the `find` command:

```bash
find / -perm -4000 2>/dev/null
```

**Command breakdown:**
- `find /` - Search starting from root directory
- `-perm -4000` - Find files with SUID bit set
- `2>/dev/null` - Redirect permission errors to nowhere (suppress "Permission denied" messages)

### Results Found

The command returned numerous SUID programs, including:
- `/usr/bin/sudo` (expected)
- `/usr/bin/passwd` (expected)
- `/usr/bin/su` (expected)
- `/usr/bin/mount` and `/usr/bin/umount` (expected)
- `/home/champuser/week12/effective_user` (my own program!)

And many others related to system utilities and capabilities.

**Security note:** Each of these SUID programs is a potential privilege escalation vector if it has vulnerabilities. Attackers often search for unusual or custom SUID programs that might have security flaws.

---

## Deliverable 5: Remote SUID Hunting (Rocky System)

**Issue encountered:** I was unable to SSH into the sec335-rocky system (10.0.17.200) using my cyber.local credentials. The authentication kept failing with "Permission denied."

**What I should have done:**
```bash
ssh derek.aquino@cyber.local@sec335-rocky "find / -perm -4000 2>/dev/null | grep '/b'"
```

This would search for SUID files starting with 'b' on the remote system.

**Lesson learned:** Need to troubleshoot SSH authentication issues - possibly related to SSH keys, known_hosts file, or account configuration on the rocky system.

---

## Deliverable 6: Finding World-Writable Files

### Creating a Test File

I created a world-writable file in `/etc/` to practice finding such files:

```bash
sudo touch /etc/test_file
sudo chmod 777 /etc/test_file
```

### Hunting for World-Writable Files

To find world-writable files across the system, I used:

```bash
find / -perm -ow 2>/dev/null
```

**Alternative command:**
```bash
find / -type f -perm -002 2>/dev/null
```

**Command breakdown:**
- `-perm -ow` or `-perm -002` - Find files where "others" have write permission
- `-type f` - Only regular files (not directories)
- `2>/dev/null` - Suppress permission errors

**Why this matters:** World-writable files in sensitive locations like `/etc/` are serious security vulnerabilities. An attacker could modify configuration files, inject malicious code into scripts, or manipulate system behavior.

---

## Deliverable 7: Remote World-Writable File Hunt

**Issue encountered:** Again, couldn't SSH into the rocky system to complete this deliverable.

**What I should have done:**
```bash
ssh derek.aquino@cyber.local@sec335-rocky "find / -type f -perm -002 -not -path '/proc/*' -not -path '/sys/*' 2>/dev/null | grep '/s'"
```

This would find world-writable files starting with 's', while excluding false positives from `/proc/` and `/sys/`.

---

## Key Techniques Learned

### 1. SUID Program Hunting

**Primary command:**
```bash
find / -perm -4000 2>/dev/null
```

**Use case:** Privilege escalation during pentesting. Look for unusual SUID programs that might be vulnerable.

### 2. World-Writable File Hunting

**Primary command:**
```bash
find / -type f -perm -002 -not -path "/proc/*" -not -path "/sys/*" 2>/dev/null
```

**Use case:** Finding misconfigurations that could allow unauthorized modifications to system files.

### 3. Remote Enumeration

**Template:**
```bash
ssh user@host "find / -perm -4000 2>/dev/null"
```

**Use case:** Enumerate vulnerabilities on remote systems after gaining initial access.

---

## Challenges and Troubleshooting

### SSH Authentication Issues

I encountered persistent SSH authentication failures when trying to connect to sec335-rocky (10.0.17.200):
- Credentials didn't work
- Need to investigate: SSH key issues, known_hosts conflicts, or account setup problems

**Next steps:**
- Try `ssh-keygen -R 10.0.17.200` to clear old host keys
- Use `ssh -v` for verbose output to diagnose the issue
- Verify account exists on rocky system

---

## Security Implications

### Why This Matters for Penetration Testing

1. **SUID programs** are high-value targets because they execute with elevated privileges
2. **World-writable files** in system directories can be modified to inject malicious code
3. These techniques are standard practice in privilege escalation after gaining initial foothold
4. Automated tools like LinPEAS use similar techniques to enumerate vulnerabilities

### Real-World Application

During a pentest, after compromising a low-privilege account, I would:
1. Search for SUID binaries
2. Check each for known vulnerabilities (GTFOBins)
3. Look for world-writable scripts or configuration files
4. Exploit misconfigurations to escalate to root

---

## Commands Reference

```bash
# Find all SUID programs
find / -perm -4000 2>/dev/null

# Find world-writable files
find / -type f -perm -002 2>/dev/null

# Find world-writable files (excluding proc/sys)
find / -type f -perm -002 -not -path "/proc/*" -not -path "/sys/*" 2>/dev/null

# Check file permissions with stat
stat filename

# Set SUID bit
sudo chmod u+s filename

# Remove SUID bit
sudo chmod u-s filename

# Create world-writable file
sudo chmod 777 filename
```

---

## Reflection

This lab reinforced the importance of proper permission management in Linux systems. SUID programs and world-writable files represent common misconfigurations that can be exploited for privilege escalation. Understanding how to find and analyze these vulnerabilities is essential for both offensive security (pentesting) and defensive security (hardening systems).

The SSH authentication issues I encountered highlight the importance of proper credential management and troubleshooting skills - not everything works smoothly in real-world scenarios.

---

## References

- SEC-335 Lab Materials: Class Activity 10.1
- StackOverflow: How to get username in C/C++ in Linux (https://stackoverflow.com/questions/8953424/)
- GTFOBins: https://gtfobins.github.io/ (for exploitable SUID binaries)