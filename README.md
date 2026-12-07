# EC-Council CEH v13 iLabs: Hands-On Lab Portfolio

Hands-on ethical hacking labs I completed in EC-Council's CEH v13 iLabs for my B.S. in Cybersecurity at ECPI University, across **CYB400 Ethical Hacking** and **CYB400L Ethical Hacking Lab** (Summer 2026) and **CYB410 Ethical Hacking II** and **CYB410L Ethical Hacking II with AI Lab** (Fall 2026). Every module page lists what I did, the tools I used, what I found, how a defender would catch it, and my screenshots.

## At a glance

- **19 CEH v13 iLab modules**, from reconnaissance through cloud and cryptography
- **88 lab tasks**, 79 backed by screenshots (99 screenshots in total)
- **8 AI-assisted tasks** using ShellGPT or ChatGPT to turn plain-language prompts into commands
- Attack and detection side by side: Snort, Cowrie, Wireshark, OpenVAS and OWASP ZAP alongside Nmap, Metasploit, Burp Suite and sqlmap

## Modules

| # | Module | Course | Highlights | Tasks with screenshots |
|---|---|---|---|---|
| 02 | [Footprinting and Reconnaissance](modules/02-footprinting-and-reconnaissance/) | CYB400 | Built a profile of a practice target using only public sources and light active checks, then used AI to generate the same recon workflow. | 9 of 9 |
| 03 | [Scanning Networks](modules/03-scanning-networks/) | CYB400 | Found live hosts, open ports, services and operating systems on a lab network, including scans built to slip past an IDS or firewall. | 5 of 7 |
| 04 | [Enumeration](modules/04-enumeration/) | CYB400 | Pulled user, share, service and directory details from Windows and Linux hosts through NetBIOS, SNMP, LDAP, NFS, DNS and SMTP. | 7 of 8 |
| 05 | [Vulnerability Analysis](modules/05-vulnerability-analysis/) | CYB400 | Researched weaknesses in public databases, ran a vulnerability scanner against a Windows server, and drove web scanners through AI prompts. | 3 of 3 |
| 06 | [System Hacking](modules/06-system-hacking/) | CYB400 | Worked through the full attacker chain on Windows and Linux: gaining access, escalating privileges, keeping access and clearing tracks. | 6 of 8 |
| 07 | [Malware Threats](modules/07-malware-threats/) | CYB400 | Ran a remote access trojan and a virus builder in the lab, then analyzed malware statically and while it ran. | 7 of 7 |
| 08 | [Sniffing](modules/08-sniffing/) | CYB400 | Attacked switch and DHCP behavior, captured cleartext credentials, and then detected the same attacks. | 4 of 4 |
| 09 | [Social Engineering](modules/09-social-engineering/) | CYB400 | Cloned a login page to harvest credentials, used a browser tool to flag phishing sites, and saw how AI makes phishing emails more convincing. | 3 of 3 |
| 10 | [Denial of Service](modules/10-denial-of-service/) | CYB400 | Generated DDoS traffic against a lab server, then detected and limited it. | 2 of 2 |
| 11 | [Session Hijacking](modules/11-session-hijacking/) | CYB410 | Intercepted and took over web sessions with proxy tools, then detected session hijacking on the network. | 3 of 3 |
| 12 | [Evading IDS, Firewalls and Honeypots](modules/12-evading-ids-firewalls-and-honeypots/) | CYB410 | Deployed an IDS and a honeypot, proved they caught attack traffic, then moved a payload past a host firewall. | 3 of 3 |
| 13 | [Hacking Web Servers](modules/13-hacking-web-servers/) | CYB410 | Fingerprinted web servers, cracked FTP credentials and exploited Log4Shell to get a shell. | 4 of 5 |
| 14 | [Hacking Web Applications](modules/14-hacking-web-applications/) | CYB410 | Mapped and scanned web applications, brute-forced a WordPress login and exploited a vulnerable plugin for remote code execution. | 7 of 7 |
| 15 | [SQL Injection](modules/15-sql-injection/) | CYB410 | Exploited SQL injection in an MSSQL-backed site from data dump to OS shell, then detected it with a scanner. | 3 of 3 |
| 16 | [Hacking Wireless Networks](modules/16-hacking-wireless-networks/) | CYB410 | Analyzed 802.11 traffic and cracked a WPA2 handshake offline. | 2 of 2 |
| 17 | [Hacking Mobile Platforms](modules/17-hacking-mobile-platforms/) | CYB410 | Took over Android devices through an exposed debug interface and a malicious app, then scanned a device for threats. | 3 of 3 |
| 18 | [IoT and OT Hacking](modules/18-iot-and-ot-hacking/) | CYB410 | Found exposed IoT devices with search tools, analyzed MQTT traffic and replayed CAN bus messages against a simulated vehicle. | 3 of 3 |
| 19 | [Cloud Computing](modules/19-cloud-computing/) | CYB410 | Scanned a container image for vulnerabilities. The Azure and AWS exercises could not be completed in the lab environment. | 1 of 4 |
| 20 | [Cryptography](modules/20-cryptography/) | CYB410 | Hashed, encrypted and signed data, created a self-signed certificate and encrypted a disk volume. | 4 of 4 |

Module numbers follow the CEH v13 course (module 01 is the course introduction, which has no lab).

## Skills by area

| Area | What I can show | Modules |
|---|---|---|
| Reconnaissance and OSINT | OSINT, Passive and active reconnaissance, DNS and Whois analysis, Email header analysis, AI-assisted recon | [02](modules/02-footprinting-and-reconnaissance/) |
| Scanning and enumeration | Host discovery, Port and service scanning, OS fingerprinting, IDS/firewall evasion, Packet analysis, Service enumeration, Active Directory and LDAP, SNMP, NFS, SMTP and DNS, Vulnerability research (CVE, CVSS) | [03](modules/03-scanning-networks/), [04](modules/04-enumeration/) |
| Vulnerability assessment | Vulnerability scanning, CWE and CVE research, Finding triage by severity, AI-assisted scanning, Container image scanning | [05](modules/05-vulnerability-analysis/), [19](modules/19-cloud-computing/) |
| Exploitation and post-exploitation | Credential attacks, Exploit development basics, Privilege escalation, Persistence, Anti-forensics awareness, Web server fingerprinting, Password attacks, Public exploit use, Web app recon, DAST scanning, Burp Suite, OWASP Top 10, SQL injection, sqlmap, Web vulnerability detection | [06](modules/06-system-hacking/), [13](modules/13-hacking-web-servers/), [14](modules/14-hacking-web-applications/), [15](modules/15-sql-injection/) |
| Malware analysis | Static malware analysis, Dynamic malware analysis, Indicator collection, Sandbox use | [07](modules/07-malware-threats/) |
| Network attacks and detection | Packet capture and filtering, Layer 2 attacks, Attack detection in Wireshark, DoS and DDoS attack types, Traffic monitoring, Rate limiting and mitigation, Web proxies, Session security, Man-in-the-middle detection, IDS deployment and rule writing, Honeypot deployment, Defense evasion techniques | [08](modules/08-sniffing/), [10](modules/10-denial-of-service/), [11](modules/11-session-hijacking/), [12](modules/12-evading-ids-firewalls-and-honeypots/) |
| Wireless, mobile and IoT/OT | Wireless traffic analysis, WPA2 attacks, Mobile attack surface, Android security, IoT/OT reconnaissance, Protocol analysis (MQTT, CAN), Replay attacks | [16](modules/16-hacking-wireless-networks/), [17](modules/17-hacking-mobile-platforms/), [18](modules/18-iot-and-ot-hacking/) |
| Cryptography and PKI | Hashing and integrity, Symmetric encryption, PKI and certificates, Disk encryption | [20](modules/20-cryptography/) |
| Social engineering | Phishing awareness, Credential harvesting techniques, Security awareness training ideas | [09](modules/09-social-engineering/) |
| AI-assisted security testing | Turning plain-language prompts into recon, scanning, exploitation and crypto commands, then validating the output | [02](modules/02-footprinting-and-reconnaissance/), [03](modules/03-scanning-networks/), [04](modules/04-enumeration/), [05](modules/05-vulnerability-analysis/), [09](modules/09-social-engineering/), [14](modules/14-hacking-web-applications/), [15](modules/15-sql-injection/), [20](modules/20-cryptography/) |

## MITRE ATT&CK coverage

My own mapping of the lab activity to ATT&CK Enterprise techniques.

| ID | Technique | Modules |
|---|---|---|
| [S0385](https://attack.mitre.org/software/S0385/) | njRAT (software) | [07](modules/07-malware-threats/) |
| [T1018](https://attack.mitre.org/techniques/T1018/) | Remote System Discovery | [03](modules/03-scanning-networks/) |
| [T1040](https://attack.mitre.org/techniques/T1040/) | Network Sniffing | [08](modules/08-sniffing/), [16](modules/16-hacking-wireless-networks/) |
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery | [03](modules/03-scanning-networks/), [04](modules/04-enumeration/) |
| [T1056.001](https://attack.mitre.org/techniques/T1056/001/) | Keylogging | [07](modules/07-malware-threats/) |
| [T1059](https://attack.mitre.org/techniques/T1059/) | Command and Scripting Interpreter | [15](modules/15-sql-injection/) |
| [T1070.001](https://attack.mitre.org/techniques/T1070/001/) | Clear Windows Event Logs | [06](modules/06-system-hacking/) |
| [T1070.003](https://attack.mitre.org/techniques/T1070/003/) | Clear Command History | [06](modules/06-system-hacking/) |
| [T1087](https://attack.mitre.org/techniques/T1087/) | Account Discovery | [04](modules/04-enumeration/) |
| [T1105](https://attack.mitre.org/techniques/T1105/) | Ingress Tool Transfer | [12](modules/12-evading-ids-firewalls-and-honeypots/) |
| [T1110](https://attack.mitre.org/techniques/T1110/) | Brute Force | [14](modules/14-hacking-web-applications/) |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Password Guessing | [13](modules/13-hacking-web-servers/) |
| [T1110.002](https://attack.mitre.org/techniques/T1110/002/) | Password Cracking | [06](modules/06-system-hacking/), [16](modules/16-hacking-wireless-networks/) |
| [T1135](https://attack.mitre.org/techniques/T1135/) | Network Share Discovery | [04](modules/04-enumeration/) |
| [T1185](https://attack.mitre.org/techniques/T1185/) | Browser Session Hijacking | [11](modules/11-session-hijacking/) |
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | [13](modules/13-hacking-web-servers/), [14](modules/14-hacking-web-applications/), [15](modules/15-sql-injection/) |
| [T1197](https://attack.mitre.org/techniques/T1197/) | BITS Jobs | [12](modules/12-evading-ids-firewalls-and-honeypots/) |
| [T1498](https://attack.mitre.org/techniques/T1498/) | Network Denial of Service | [10](modules/10-denial-of-service/) |
| [T1499](https://attack.mitre.org/techniques/T1499/) | Endpoint Denial of Service | [10](modules/10-denial-of-service/) |
| [T1546.008](https://attack.mitre.org/techniques/T1546/008/) | Accessibility Features | [06](modules/06-system-hacking/) |
| [T1547.001](https://attack.mitre.org/techniques/T1547/001/) | Registry Run Keys | [06](modules/06-system-hacking/) |
| [T1548.002](https://attack.mitre.org/techniques/T1548/002/) | Bypass User Account Control | [06](modules/06-system-hacking/) |
| [T1557.001](https://attack.mitre.org/techniques/T1557/001/) | LLMNR/NBT-NS Poisoning | [06](modules/06-system-hacking/) |
| [T1557.002](https://attack.mitre.org/techniques/T1557/002/) | ARP Cache Poisoning | [08](modules/08-sniffing/), [11](modules/11-session-hijacking/) |
| [T1566](https://attack.mitre.org/techniques/T1566/) | Phishing | [09](modules/09-social-engineering/) |
| [T1589](https://attack.mitre.org/techniques/T1589/) | Gather Victim Identity Information | [02](modules/02-footprinting-and-reconnaissance/) |
| [T1590](https://attack.mitre.org/techniques/T1590/) | Gather Victim Network Information | [02](modules/02-footprinting-and-reconnaissance/) |
| [T1593](https://attack.mitre.org/techniques/T1593/) | Search Open Websites/Domains | [02](modules/02-footprinting-and-reconnaissance/) |
| [T1595.001](https://attack.mitre.org/techniques/T1595/001/) | Active Scanning: Scanning IP Blocks | [03](modules/03-scanning-networks/) |
| [T1595.002](https://attack.mitre.org/techniques/T1595/002/) | Active Scanning: Vulnerability Scanning | [05](modules/05-vulnerability-analysis/) |
| [T1596](https://attack.mitre.org/techniques/T1596/) | Search Open Technical Databases | [02](modules/02-footprinting-and-reconnaissance/) |
| [T1598](https://attack.mitre.org/techniques/T1598/) | Phishing for Information | [09](modules/09-social-engineering/) |

## Tools used

AD Explorer (04), aircrack-ng (16), AndroRAT (17), Anti DDoS Guardian (10), Apache (12, 17), AVG Mobile Security (17), Bash (06), bettercap (11), BITSAdmin (12), Burp Suite Intruder (14), Caido (11), can-utils (18), ChatGPT (09), Cowrie (12), CryptoForge (20), curl (14), CurrPorts (07), CWE (05), CyberChef (20), Detect It Easy (07), dig AXFR (04), DNSdumpster (02), DomainTools Whois (02), eMailTrackerPro (02), Global Network Inventory (04), Google (02), Google Hacking Database (18), Hetty (11), Hybrid Analysis (07), ICSim (18), IDA (07), IIS on Windows Server 2019 (20), Immunity Debugger (06), IoT simulator (18), ISB (10), John the Ripper (06), JPS Virus Maker (07), macof (08), Metasploit (03, 06), Meterpreter (06), MQTT broker (18), msfvenom (06, 12), nbtstat (04), net view (04), Netcat (06, 13), Netcraft (02), Netcraft extension (09), Nikto (05), njRAT (07), Nmap (03, 04, 05, 13, 14), Nmap smb-os-discovery (03), Nmap smtp-commands (04), Nmap sniffer-detect (08), nslookup (02, 04), OllyDbg (07), OpenVAS (05), OWASP ZAP (14, 15), PhoneSploit-Pro (17), Process Monitor (07), Recon-ng (02), Responder (06), Reverse Shell Generator (06), RPCScan (04), searchsploit (13), ShellGPT (02, 03, 04, 05, 14, 15, 20), Sherlock (02), Shodan (18), Skipfish (05), SmartScanner (14), SnmpWalk (04), Snort (12), Social-Engineer Toolkit (09), Spyrix (06), sqlmap (15), SuperEnum (04), TCPView (07), Telnet (13, 14), THC Hydra (13), traceroute (02), tracert (02), Trivy (19), UltraDDOS-v2 (10), VeraCrypt (20), Vulnserver (06), wafw00f (14), Wapiti (14), Whois (14, 18), Windows utilities (06), Wireshark (03, 08, 11, 16, 18), WPScan (14), Yersinia (08)

## Companion lab courses

**CYB400L Ethical Hacking Lab** paired each iLab week with an analysis report. Highlights:

- [Reconnaissance assessment mapped to MITRE ATT&CK](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/reconnaissance-assessment-mitre-attack)
- Vulnerability research on the 2025 Oracle E-Business Suite campaign (CVE-2025-61882, CVSS 9.8), linked to the enumeration labs
- [System hacking and malware threats report](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/system-hacking-and-malware-threats), including Stuxnet as a case study
- Sniffing and social engineering report, with the 2023 MGM Resorts help-desk attack as a case study
- [DoS attacks and layered defenses report](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/denial-of-service-attacks-and-defenses)
- [Ethical hacking workflow final presentation](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/ethical-hacking-workflow-presentation)

**CYB410L Ethical Hacking II with AI Lab** worked through one simulated client engagement with the course's AI assistant: scoping and rules of engagement, reconnaissance and threat modeling, vulnerability identification, exploitation planning, then a final report and executive briefing. This was written planning and reporting, not iLab work, so it is not counted above.

- [Penetration test final report for the simulated engagement](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/penetration-test-final-report)

## How to read the evidence column

- **Screenshot:** a screenshot from my lab session is on the module page.
- **Write-up only:** I did the task and described it in my lab summary or report, but did not include a screenshot.
- **Blocked by lab:** the lab environment would not run the task (for example, a cloud account needed admin approval).
- **Not documented:** I have no evidence for this task, so I do not claim it.

## Scope and ethics

All activity took place inside EC-Council's isolated iLabs virtual machines against their practice targets (such as certifiedhacker.com, moviescope.com and goodshopping.com). Nothing here was run against real systems.

Task titles follow EC-Council's lab structure. The descriptions, results and analysis are my own; EC-Council lab guides, review questions and grades are not included. CEH and iLabs are EC-Council trademarks, and this repository is not affiliated with EC-Council.

## More of my work

- [Cybersecurity coursework portfolio](https://github.com/DrBarber13/cybersecurity_coursework)
- [Splunk SOC home lab](https://github.com/DrBarber13/soc-home-lab)
- [Incident response case studies](https://github.com/DrBarber13/incident-response-case-studies)
- [Active Directory home lab](https://github.com/DrBarber13/active-directory-home-lab)
