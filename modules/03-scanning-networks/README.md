# Module 03: Scanning Networks

**Course:** CYB400 Ethical Hacking, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** August 2026

Found live hosts, open ports, services and operating systems on a lab network, including scans built to slip past an IDS or firewall.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Discover live hosts | Nmap (ARP and ICMP ping scans) | Screenshot |
| 2.1 | Compare scan types: TCP connect, SYN, UDP, ACK, Xmas and Maimon | Nmap | Write-up only |
| 2.2 | Discover ports and services with a GUI scanner | NetScanTools Pro | Not documented |
| 3.1 | Identify operating systems with NSE scripts | Nmap smb-os-discovery | Screenshot |
| 4.1 | Scan past an IDS/firewall with fragmentation, source-port, decoy, MTU and MAC-spoofing options | Nmap, Wireshark | Screenshot (2) |
| 5.1 | Sweep a subnet with auxiliary scanner modules | Metasploit | Screenshot (2) |
| 6.1 | Run OS discovery from a plain-language prompt | ShellGPT | Screenshot (2) |

## Results

- Identified live hosts and their services, then fingerprinted a Windows Server 2022 host with NSE scripts.
- Watched evasion scans (fragmented, decoy and spoofed probes) in Wireshark to see what a defender would see.
- Used Metasploit's port scan and SMB version modules as a second scanner to confirm results.

## Skills demonstrated

Host discovery, Port and service scanning, OS fingerprinting, IDS/firewall evasion, Packet analysis

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1595.001](https://attack.mitre.org/techniques/T1595/001/) | Active Scanning: Scanning IP Blocks |
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery |
| [T1018](https://attack.mitre.org/techniques/T1018/) | Remote System Discovery |

## Defender's takeaway

Alert on scan patterns (many ports or hosts from one source), drop malformed and fragmented probes at the edge, and close unneeded services.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 8 screenshots</summary>

**Lab 1.1:** Discover live hosts

![Lab 1.1: Discover live hosts](images/lab1-task1.webp)

**Lab 3.1:** Identify operating systems with NSE scripts

![Lab 3.1: Identify operating systems with NSE scripts](images/lab3-task1.webp)

**Lab 4.1:** Scan past an IDS/firewall with fragmentation, source-port, decoy, MTU and MAC-spoofing options

![Lab 4.1: Scan past an IDS/firewall with fragmentation, source-port, decoy, MTU and MAC-spoofing options](images/lab4-task1-2.webp)

**Lab 4.1:** Scan past an IDS/firewall with fragmentation, source-port, decoy, MTU and MAC-spoofing options

![Lab 4.1: Scan past an IDS/firewall with fragmentation, source-port, decoy, MTU and MAC-spoofing options](images/lab4-task1.webp)

**Lab 5.1:** Sweep a subnet with auxiliary scanner modules

![Lab 5.1: Sweep a subnet with auxiliary scanner modules](images/lab5-task1-2.webp)

**Lab 5.1:** Sweep a subnet with auxiliary scanner modules

![Lab 5.1: Sweep a subnet with auxiliary scanner modules](images/lab5-task1.webp)

**Lab 6.1:** Run OS discovery from a plain-language prompt

![Lab 6.1: Run OS discovery from a plain-language prompt](images/lab6-task1-2.webp)

**Lab 6.1:** Run OS discovery from a plain-language prompt

![Lab 6.1: Run OS discovery from a plain-language prompt](images/lab6-task1.webp)

</details>

[Back to all modules](../../README.md)
