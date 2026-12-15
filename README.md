Network Reconnaissance & Port Scanning Audit

Project Overview

This project focuses on performing network reconnaissance and port scanning against an authorized Metasploitable 2 virtual machine in an isolated lab environment.

The objective is to identify open ports, detect running services, determine the target operating system, and analyze network traffic using Nmap and Wireshark.

Tools Used

- Kali Linux
- Nmap
- Wireshark
- VMware Workstation
- Metasploitable 2

Lab Environment

Component| Details
Attacker Machine| Kali Linux
Target Machine| Metasploitable 2
Target IP| 192.168.199.129
Network| VMware Host-Only
Scanning Tools| Nmap and Wireshark

Tasks Performed

1. TCP SYN Scan

Command:
"nmap -sS 192.168.199.129"

Identified open TCP ports and their associated services.

2. UDP Scan

Command:
"sudo nmap -sU --top-ports 20 192.168.199.129"

Analyzed UDP ports and their states.

3. Service Version Detection

Command:
"nmap -sV 192.168.199.129"

Identified running services and their detected software versions.

4. Operating System Detection

Command:
"sudo nmap -O 192.168.199.129"

Detected the target operating system as Linux 2.6.X.

5. Wireshark Traffic Analysis

- Captured ICMP network traffic.
- Analyzed FTP communication.
- Observed unencrypted FTP authentication traffic in the isolated lab environment.

Key Findings

- Identified 23 open TCP ports in the TCP SYN scan.
- Identified DNS and NetBIOS-related UDP services.
- Detected multiple network services running on older software versions.
- Identified potential security risks associated with unencrypted protocols.
- Observed the target operating system as an older Linux kernel.

Security Recommendations

- Disable unnecessary open ports and services.
- Replace FTP and Telnet with encrypted alternatives.
- Update outdated software and operating systems.
- Restrict access to database and remote administration services.
- Apply firewall rules and continuous network monitoring.

Evidence

Screenshots of the Nmap scans and Wireshark analysis are available in the "Screenshots" folder.

Conclusion

This project provided practical experience in network reconnaissance, port scanning, service identification, operating system detection, and packet analysis.

It helped develop hands-on skills in identifying potential network security weaknesses and understanding the importance of secure network configurations.

Disclaimer

This assessment was performed strictly within an authorized, isolated virtual lab environment using Metasploitable 2 for educational purposes.

No unauthorized systems or networks were scanned.
