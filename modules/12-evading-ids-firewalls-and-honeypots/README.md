# Module 12: Evading IDS, Firewalls and Honeypots

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Deployed an IDS and a honeypot, proved they caught attack traffic, then moved a payload past a host firewall.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Install Snort, write a custom rule and confirm it alerts | Snort | Screenshot |
| 1.2 | Deploy a honeypot and confirm it logs an attack | Cowrie | Screenshot |
| 2.1 | Transfer a payload past Windows Firewall | BITSAdmin, msfvenom, Apache | Screenshot (2) |

## Results

- Configured Snort on Windows 11 and wrote a rule that detected ICMP probes from the attack machine.
- Deployed Cowrie on Ubuntu and confirmed it recorded an Nmap scan, SSH password guessing and the commands run after login.
- Used the built-in BITSAdmin tool to pull a Meterpreter payload through the firewall, because its traffic looks like normal Windows transfers.

## Skills demonstrated

IDS deployment and rule writing, Honeypot deployment, Defense evasion techniques

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1197](https://attack.mitre.org/techniques/T1197/) | BITS Jobs |
| [T1105](https://attack.mitre.org/techniques/T1105/) | Ingress Tool Transfer |

## Defender's takeaway

Watch for BITS jobs pointing to unusual hosts, alert on honeypot touches, and tune IDS rules to the environment.

## Related write-ups

- [Session hijacking and IDS evasion write-up](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/session-hijacking-and-ids-evasion-lab)

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 4 screenshots</summary>

**Lab 1.1:** Install Snort, write a custom rule and confirm it alerts

![Lab 1.1: Install Snort, write a custom rule and confirm it alerts](images/lab1-task1.webp)

**Lab 1.2:** Deploy a honeypot and confirm it logs an attack

![Lab 1.2: Deploy a honeypot and confirm it logs an attack](images/lab1-task2.webp)

**Lab 2.1:** Transfer a payload past Windows Firewall

![Lab 2.1: Transfer a payload past Windows Firewall](images/lab2-task1-2.webp)

**Lab 2.1:** Transfer a payload past Windows Firewall

![Lab 2.1: Transfer a payload past Windows Firewall](images/lab2-task1.webp)

</details>

[Back to all modules](../../README.md)
