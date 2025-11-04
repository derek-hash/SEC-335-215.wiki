# Gloin Target Exploitation Lab Report

## Objective
The purpose of this lab was to exploit a vulnerable target named Gloin and gain access to sensitive information through enumeration and privilege escalation techniques. The exercise demonstrates the process of obtaining an initial foothold, locating user information, and retrieving the user flag.

## Tools and Commands Used
- **dirb** – For web directory brute-forcing
- **cd, ls, cat** – Basic Linux navigation and file viewing commands
- **Web Browser** – To manually explore discovered directories

## Procedure

### Step 1: Initial Enumeration
I started by using `dirb` to scan the target URL for hidden or unlisted directories. This helped me identify multiple subdirectories that were not visible through normal browsing.

**Example command:**
```bash
dirb http://<target-ip>/
```

The scan revealed several directories, including one named `db/` which seemed interesting.

### Step 2: Directory Exploration
I manually navigated to the discovered directories using my web browser. Within the `db/` directory, I found a downloadable file that contained an admin password and the account name.

This gave me valuable credentials that could potentially be used to access restricted areas of the target system.

### Step 3: Locating the User Flag
To find the user flag, I navigated one level up in the directory structure:

**Commands used:**
```bash
cd ..
ls
```

Listing the contents revealed a file named `user-flag.txt`. I opened it using:
```bash
cat user-flag.txt
```

The user flag was displayed in the terminal.

## Results
- Successfully identified hidden directories using `dirb`.
- Extracted credentials from the `db/` directory.
- Located and retrieved the `user-flag.txt` file.

## Reflection
This lab reinforced the importance of enumeration in the penetration testing process. The ability to systematically explore hidden directories and analyze discovered files is crucial for obtaining footholds in real-world environments. Additionally, this exercise demonstrated how simple directory traversal and file inspection can reveal sensitive information if proper access controls are not in place.