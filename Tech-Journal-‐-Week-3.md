# DNS Enumeration Lab - Week 2

## Overview
This lab focused on DNS enumeration techniques to discover hosts and services within the 10.0.5.0/24 network. DNS enumeration is a critical reconnaissance technique used to gather information about network infrastructure and identify potential targets.

## Shell Scripts Developed

### Port Scanner
**File:** [[PortScanner2.sh](https://github.com/derek-hash/SEC-335-215/blob/main/week2/scanning/PortScanner2.sh)](https://github.com/derek-hash/SEC-335-215/blob/main/week2/scanning/PortScanner2.sh)

'''
#!/bin/bash

prefix="10.0.5"
port=53

echo "ip,port"

#Scans for each address from 1 to 254
for i in $(seq 1 254)
do
	ip="$prefix.$i"
	#Tries to connect to port 53 (DNS)
	timeout 1 bash -c "echo > /dev/tcp/$ip/$port" >/dev/null 2>&1

	if [ $? -eq 0 ]
	then
		echo "$ip,$port"
	fi
done
'''

This script scans the entire /24 network for hosts with port 53 (DNS) open. The timeout command prevents hanging on unreachable hosts.

### Reverse DNS Lookup Script
**File:** [[reverse-dns-lookup.sh](https://github.com/derek-hash/SEC-335-215/blob/main/week2/scanning/reverse-dns-lookup.sh)](https://github.com/derek-hash/SEC-335-215/blob/main/week2/scanning/reverse-dns-lookup.sh)

'''
#!/bin/bash

# Script: reverse-dns-lookup.sh
# Purpose: Perform reverse DNS lookups on a /24 network using a specific DNS server
# Usage: ./reverse-dns-lookup.sh <network_prefix> <dns_server>
# Example: ./reverse-dns-lookup.sh 10.0.5 10.0.5.22

# Check if correct number of arguments provided
if [ $# -ne 2 ]; then
    echo "Usage: $0 <network_prefix> <dns_server>"
    echo "Example: $0 10.0.5 10.0.5.22"
    exit 1
fi

# Get arguments
network_prefix=$1
dns_server=$2

echo "dns resolution for $network_prefix.0"

# Loop through all IPs in the /24 network
for i in $(seq 1 254); do
    ip="$network_prefix.$i"
    
    # Perform reverse DNS lookup using nslookup with specific DNS server
    result=$(nslookup $ip $dns_server 2>/dev/null)
    
    # Check if we got a valid response (not "can't find" or timeout)
    if echo "$result" | grep -q "name ="; then
        # Extract the hostname from the result and format exactly like the screenshot
        hostname=$(echo "$result" | grep "name =" | awk '{print $4}')
        echo "$ip.in-addr.arpa name = $hostname"
    fi
done
'''

Usage: `./reverse-dns-lookup.sh 10.0.5 10.0.5.22`

## Interactive Commands Used

### nslookup Commands
- **Basic DNS lookup:** `nslookup <hostname> <dns_server>`
- **Reverse DNS lookup:** `nslookup <ip_address> <dns_server>`
- **Zone transfer attempt:** `nslookup -type=AXFR <domain> <dns_server>`

### nmap Commands
- **Host discovery:** `sudo nmap -sn 10.0.5.0/24 -oG dns-servers2.txt`
- **Reverse DNS enumeration:** `sudo nmap -sL 10.0.5.0/24 | grep -E "Nmap scan report"`

## Key Findings
- Identified DNS server at 10.0.5.22
- Discovered multiple hosts with reverse DNS entries in the shire.org domain
- Port 53 was open on the DNS server for queries
- Zone transfers were properly secured (failed as expected)

## Network Hosts Discovered
- 10.0.5.1 - mail.shire.org
- 10.0.5.4 - www.shire.org  
- 10.0.5.22 - dns-server.shire.org
- Multiple other hosts in the shire.org domain

## Security Implications
DNS enumeration reveals network topology and naming conventions, providing valuable reconnaissance information for both defensive and offensive security operations.