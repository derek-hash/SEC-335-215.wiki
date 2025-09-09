Reflection
This week, I completed the Port Scanning lab, where I explored different techniques for discovering open ports on network hosts. I learned that port scanning involves understanding TCP handshakes at the packet level, not just running commands. The lab showed me how different scanning methods reveal different information about target systems.
One key insight was discovering that /dev/tcp isn't actually a file - it's a bash feature that creates network connections automatically. I also gained experience with Wireshark by observing the difference between open ports (SYN, ACK response) and closed ports (RST, ACK response). Understanding these TCP flags helped me interpret what nmap was actually doing during scans.

Port Scanning
Objective
Learn multiple port scanning techniques using bash commands, custom scripts, and nmap while analyzing network traffic with Wireshark.
Tools Used

Wireshark – packet capture and TCP flag analysis
Custom Bash script – automated port scanning with error checking
nmap – professional port scanning tool
netcat – manual TCP connections


Wireshark TCP Analysis
Observed TCP handshake behavior during port scans:

Open Port (22): SYN → SYN,ACK → ACK (connection accepted)
Closed Port (443): SYN → RST,ACK (connection rejected)
3-way handshake: Complete establishment and teardown visible
nmap behavior: ICMP echo, SYN to 80/443, then systematic port sweep

Key learning: TCP flags indicate port status - SYN,ACK means open, RST,ACK means closed.

Enhanced Port Scanner Script
bash#!/bin/bash
# Simple port scanner - Team: Derek + teammates
# Enhancement: Added basic error checking and CSV headers

# Error checking
if [ $# -ne 2 ]; then
    echo "Usage: $0 hostfile portfile"
    exit 1
fi

hostfile=$1
portfile=$2

# CSV header enhancement
echo "host,port,status"

for host in $(cat $hostfile); do
    for port in $(cat $portfile); do
        if timeout 1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null; then
            echo "$host,$port,open"
        else
            echo "$host,$port,closed"
        fi
    done
done

Purpose: Scans multiple hosts and ports using /dev/tcp, provides CSV output with basic error handling.

Manual TCP Connection
bashecho "GET / HTTP/1.1\r\nHost: 10.0.5.20\r\n\r\n" > /dev/tcp/10.0.5.20/80
Demonstrated manual HTTP request over TCP to observe complete handshake process.
nmap Scanning Variations
bash# Basic scan
sudo nmap 10.0.5.20

# Single port with sudo (SYN scan)
sudo nmap 10.0.5.20 -p 3389

# Single port without sudo (TCP connect scan)
nmap 10.0.5.20 -p 3389

# Skip host discovery
sudo nmap 10.0.5.20 -p 3389 -Pn
Key Discoveries
Target Networks: 10.0.5.20, 10.0.5.22 (adjusted from lab's 10.0.5.31 due to network configuration)
Open Ports Found: 22 (SSH), 80 (HTTP), various others depending on target
Sudo vs Non-sudo Scanning:

With sudo: Uses SYN scan (raw sockets, more stealthy)
Without sudo: Uses TCP connect scan (completes full handshake)

/dev/tcp Research Finding
/dev/tcp is not a real filesystem entry but a bash feature. When bash sees /dev/tcp/host/port, it automatically creates a TCP connection to that destination. This allows network communication without external tools like netcat or telnet.
Lessons Learned

TCP flag interpretation – SYN,ACK indicates open ports, RST,ACK indicates closed
Scanning privileges – sudo enables raw socket access for stealth scanning
Network adaptation – lab targets may not match your network, adjust IP ranges accordingly
Wireshark filtering – tcp.port == X isolates specific port traffic for analysis
Script enhancement – basic error checking and output formatting improve usability
Tool comparison –

Manual /dev/tcp: Educational, shows underlying mechanics
Custom script: Good for learning automation
nmap: Professional standard with advanced features

***

Important Commands learned through Assignment 2.2 - Port Scanning

* A = is an aggressive scan that enables OS detection, version detection, script scanning, and traceroute all in one active scan.
* sV = is a version detection, specifies the software and the version that is being run on each port.
* sS = is a TCP SYN scan, it's also called a stealth scan, due to it sending SYN packets but not completing the TCP handshake.
* p = is used to define what port you want to view

VERY IMPORTANT
Note to Self: You must enabled remote desktop on windows pc, or else nothing will work. Once that is done then you can proceed to connect to the pc!!! (I struggled for an hour then realized I didn't do this, once I did this it worked flawlessly)

Last updated: Week 2 – Technical Journal