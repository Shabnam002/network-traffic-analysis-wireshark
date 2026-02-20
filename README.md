# network-traffic-analysis-wireshark
Basic network traffic analysis using Wireshark in Kali Linux virtual machine
# Wireshark Network Traffic Analysis (Kali Linux)

## Overview
This project demonstrates basic network traffic analysis using Wireshark in a Kali Linux virtual machine. The goal was to understand how network communication works and how common protocols appear in real traffic.

## Environment
- Kali Linux (Virtual Machine)
- Oracle VirtualBox (NAT networking)
- Wireshark

## Objectives
- Verify network connectivity
- Capture live packets
- Analyze DNS queries
- Observe HTTPS/TLS traffic
- Understand real network behavior

## Steps Performed

### 1. Started Packet Capture
Selected the active interface (eth0) and began live capture.

### 2. Generated Network Traffic
Opened web pages to produce real traffic for analysis.

### 3. DNS Analysis
Applied the filter:

dns

Observed domain name resolution requests and responses.

### 4. Secure Traffic Analysis
Examined TLS packets generated during HTTPS browsing.

### 5. Stopped Capture
Stopped the capture after collecting sufficient data.

## Key Observations
- DNS queries resolve domain names to IP addresses
- TLS traffic appears encrypted during secure connections
- Multiple protocols operate simultaneously during web browsing

## Outcome
This project provided hands-on experience with network monitoring and basic troubleshooting concepts relevant to IT Support and NOC roles.
