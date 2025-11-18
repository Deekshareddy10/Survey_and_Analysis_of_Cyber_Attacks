### Assignment 1 — Cyber & Infrastructure Defense

Author: Deeksha Reddy Patlolla

## Overview

Assignment 1 is divided into two major components:

## Conceptual Cybersecurity Assignments

Incident analysis

Understanding APT tactics & MITRE ATT&CK

Research on two major APT Groups

Reflection on APT detection and defense

## Hands-On Practical Labs

Virtual cybersecurity testbed setup

Linux basics & system enumeration

Network configuration and troubleshooting

VM connectivity testing

Port scanning, process analysis, and security interpretation

This assignment provides both theoretical and practical foundations in modern cyber and infrastructure defense.

Section 1 — Conceptual Assignments
Cybersecurity Incident Analysis

Analyzed two major real-world incidents:

## Incident 1 — MOVEit Transfer Data Theft (2023)

Zero-day SQL injection (CVE-2023-34362)

Cl0p ransomware group deployed LEMURLOOT web shell

Massive data exfiltration and global impact

CIA Triad violations: Confidentiality, Integrity, Availability

Defenses: Patch management, WAF rules, DLP, monitoring

## Incident 2 — XZ Utils Supply-Chain Backdoor (2024)

Malicious backdoor inserted into official release tarballs

Targeted OpenSSH authentication bypass

Potential global compromise → caught early

CIA Triad violations: Confidentiality, Integrity

Defenses: Signature verification, SSH hardening, EDR detections

Understanding APTs & MITRE ATT&CK

Explored tactics and techniques under:

Initial Access (TA0001)

Persistence (TA0003)

Exfiltration (TA0010)

Examples studied include:

Spearphishing attachments (T1566.001)

Exploiting public-facing applications (T1190)

Boot autostart execution (T1547)

Account manipulation (T1098)

Exfiltration via web services & C2 channels (T1567.002, T1041)

Research on Two APT Groups

APT29 (Cozy Bear / NOBELIUM / YTTRIUM)

Russia-based espionage group

Campaigns: SolarWinds supply-chain attack, Microsoft corporate email compromise

Techniques: Supply chain compromise, password spraying, valid accounts misuse

Targets: Government, think tanks, IT, NATO nations

APT41 (Double Dragon)

China-based espionage + financially motivated group

Campaigns: DUST campaign (2023–24), Zoho ManageEngine exploitation

Techniques: Zero-day exploitation, web shells, spearphishing

Targets: Healthcare, telecom, finance, media, tech, gaming

Written Reflections

Three short-essay reflections covering:

Challenges in detecting APTs

Challenges defending against APTs

Insights gained from using the MITRE ATT&CK framework

## Section 2 — Practical Assignments
## Cybersecurity Testbed Setup

Configured a 3-VM environment:

Attacker VM: Kali Linux

Victim VM: Metasploitable2

Defense VM

Tasks included:

VM hardware configuration

Login verification

Bridged networking setup

Linux Basics & System Info

Executed and interpreted:

uname -a → Kernel & architecture

uptime → System load

whoami → Current user

df -h → Disk usage

Network Configuration

Using ifconfig, ip a, and ip route, documented:

Assigned IPs & MAC addresses

Subnet verification (192.168.10.0/24)

Gateway correctness

Fixing connectivity issues using:

Bridged networking

ARP flush

MAC resets

DHCP refresh

VM Connectivity Testing

Validated ping success in all directions:

0% packet loss

1–1.5 ms latency

Troubleshooting differences in NAT vs bridged modes

Port Scanning (Nmap)

Performed:

nmap -p 1-1024 <Metasploitable2-IP>


Identified open ports & risks:

FTP (21) – cleartext credentials

SSH (22)

Telnet (23) – insecure

HTTP (80) – vulnerable CGI/app versions

DNS (53) – potential zone transfer issues

Attack surface analysis provided for each.

Process & Connection Inspection

Used:

ps aux

netstat -tulnp

ss -tulpen

Findings:

Normal system processes

No malicious binaries

Recommendation to disable unnecessary services like ModemManager

Defense VM Promiscuous Mode

Enabled “Allow VMs” mode

Verified PROMISC on interface

Prepared the VM for future packet sniffing tasks

Submission Contents

a1_report.md

a1_report.pdf (

a1_report

)

screenshots/ folder



## Summary

This assignment built a strong foundation in:

Real-world cyber incident analysis

Understanding APT operations and MITRE ATT&CK

Hands-on testbed creation

Linux system enumeration

Network troubleshooting

Port scanning & process analysis

It prepares the groundwork for more advanced cyber defense labs, threat modeling, and incident response tasks.
