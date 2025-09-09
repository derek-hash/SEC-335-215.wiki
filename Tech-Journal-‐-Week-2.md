## Reflection

This week I completed the Host Discovery lab, where I experimented with multiple techniques for finding live hosts on a subnet. I learned that host discovery isn't just about running one command — it requires comparing tools and analyzing packet behavior to really understand the results.

One lesson that stuck with me was how a script that looks fine at first can still miss hosts because of how its output is filtered. Adjusting my grep pattern from an exact match to `"64 bytes"` made the difference. I also gained more confidence with Wireshark after realizing that timestamp requests and "Destination Unreachable" messages are part of normal ICMP behavior, not necessarily errors.

---

## Host Discovery – Technical Documentation

### Objective

Identify live hosts on the `10.0.5.0/24` network using manual scans, scripting, and packet analysis.

### Tools Used

* **Wireshark** – network packet capture and protocol analysis
* **Custom Bash script** – automated ICMP ping sweep
* **fping** – efficient network sweep utility
* **nmap** – versatile host discovery tool

---

### Wireshark Analysis

Observed ICMP and TCP packets exchanged during discovery:

1. ICMP Echo Request → VM to `10.0.5.21`
2. ICMP Timestamp Request → verify target network time
3. ICMP Destination Unreachable → from failed SYN handshake
4. ICMP Echo Reply → `10.0.5.21` confirmed alive

*Protocols observed: primarily ICMP, with TCP SYN attempts also visible.*

---

### Custom Ping Sweep Script

```bash
#!/bin/bash
echo "Scanning network for IPs 2-50"
echo "Derek is the best"
echo "==================="

for i in {2..50}
do
    result=$(ping -c 1 -W 1 10.0.5.$i 2>/dev/null | grep "64 bytes")
    if [ ! -z "$result" ]; then
        timing=$(echo "$result" | cut -d ":" -f4 | tr -d " ")
        echo "10.0.5.$i is UP - $timing"
    fi
done

echo "=================="
echo "Scan is done"
```

**Purpose:** Automates pings from .2 through .50, filters only live hosts, and records response times.

### fping Sweep

```bash
fping -aq -g 10.0.5.0/24 >> sweep2.txt
```

* `-a` – show alive hosts
* `-q` – quiet output  
* `-g` – generate target list from CIDR
* Output redirected to `sweep2.txt`

### nmap Scan

```bash
nmap -sn 10.0.5.2-50 | grep "Nmap scan report" | awk '{print $5}' >> nmap_results.txt
```

* `-sn` disables port scanning (ping only)
* IP range: 10.0.5.2–50
* Output filtered to extract IPs and saved to `nmap_results.txt`

### Discovered Hosts

Confirmed online across all methods:

```
10.0.5.2
10.0.5.21
10.0.5.22
10.0.5.23
10.0.5.24
10.0.5.25
10.0.5.26
10.0.5.27
10.0.5.28
10.0.5.31
10.0.5.32
10.0.5.250
```

### Lessons Learned

* **Script debugging** – filtering matters; too strict and you miss results
* **Wireshark interpretation** – timestamp requests and unreachable messages are normal parts of ICMP reconnaissance
* **Tool comparison** –
  * Custom script: most educational
  * fping: fastest for big ranges
  * nmap: most flexible and feature-rich
  * Wireshark: best for protocol-level understanding
* **Efficiency** – setting a 1-second timeout in the script saved runtime
* **Permissions** – some scans require elevated privileges for full results

---

*Last updated: Week 2 — Technical Journal*