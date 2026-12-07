# Module 02: Footprinting and Reconnaissance

**Course:** CYB400 Ethical Hacking, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** August 2026

Built a profile of a practice target using only public sources and light active checks, then used AI to generate the same recon workflow.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Find indexed pages and documents with advanced Google operators (site, inurl, intitle, filetype) | Google | Screenshot (2) |
| 2.1 | Map domains, subdomains, hosts and mail servers | Netcraft, DNSdumpster | Screenshot (2) |
| 3.1 | Search for a username across social networking sites | Sherlock | Screenshot |
| 4.1 | Look up domain registration records | DomainTools Whois | Screenshot |
| 5.1 | Query DNS records, including the authoritative name server | nslookup | Screenshot (2) |
| 6.1 | Trace the network path to the target from Windows and Linux | tracert, traceroute | Screenshot (2) |
| 7.1 | Trace an email header back to its sending servers | eMailTrackerPro | Screenshot |
| 8.1 | Run recon modules in workspaces and export a report | Recon-ng | Screenshot (4) |
| 9.1 | Generate and run recon commands from plain-language prompts | ShellGPT | Screenshot (2) |

## Results

- Mapped the target's domains, subdomains, hosts, IP addresses, DNS servers and mail servers without touching its systems.
- Used Recon-ng workspaces and modules for host discovery, reverse resolution and contact harvesting, then exported an HTML report.
- Had ShellGPT build DNSRecon, theHarvester, Sherlock, Whois and traceroute commands, and checked its output by hand because AI results can be incomplete.

## Skills demonstrated

OSINT, Passive and active reconnaissance, DNS and Whois analysis, Email header analysis, AI-assisted recon

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1593](https://attack.mitre.org/techniques/T1593/) | Search Open Websites/Domains |
| [T1596](https://attack.mitre.org/techniques/T1596/) | Search Open Technical Databases |
| [T1589](https://attack.mitre.org/techniques/T1589/) | Gather Victim Identity Information |
| [T1590](https://attack.mitre.org/techniques/T1590/) | Gather Victim Network Information |

## Defender's takeaway

Limit what public records and indexed pages reveal, review DNS and subdomain exposure, and watch for recon patterns against public services.

## Related write-ups

- [Reconnaissance assessment mapped to MITRE ATT&CK (CYB400L)](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/reconnaissance-assessment-mitre-attack)

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 17 screenshots</summary>

**Lab 1.1:** Find indexed pages and documents with advanced Google operators (site, inurl, intitle, filetype)

![Lab 1.1: Find indexed pages and documents with advanced Google operators (site, inurl, intitle, filetype)](images/lab1-task1-2.webp)

**Lab 1.1:** Find indexed pages and documents with advanced Google operators (site, inurl, intitle, filetype)

![Lab 1.1: Find indexed pages and documents with advanced Google operators (site, inurl, intitle, filetype)](images/lab1-task1.webp)

**Lab 2.1:** Map domains, subdomains, hosts and mail servers

![Lab 2.1: Map domains, subdomains, hosts and mail servers](images/lab2-task1-2.webp)

**Lab 2.1:** Map domains, subdomains, hosts and mail servers

![Lab 2.1: Map domains, subdomains, hosts and mail servers](images/lab2-task1.webp)

**Lab 3.1:** Search for a username across social networking sites

![Lab 3.1: Search for a username across social networking sites](images/lab3-task1.webp)

**Lab 4.1:** Look up domain registration records

![Lab 4.1: Look up domain registration records](images/lab4-task1.webp)

**Lab 5.1:** Query DNS records, including the authoritative name server

![Lab 5.1: Query DNS records, including the authoritative name server](images/lab5-task1-2.webp)

**Lab 5.1:** Query DNS records, including the authoritative name server

![Lab 5.1: Query DNS records, including the authoritative name server](images/lab5-task1.webp)

**Lab 6.1:** Trace the network path to the target from Windows and Linux

![Lab 6.1: Trace the network path to the target from Windows and Linux](images/lab6-task1-2.webp)

**Lab 6.1:** Trace the network path to the target from Windows and Linux

![Lab 6.1: Trace the network path to the target from Windows and Linux](images/lab6-task1.webp)

**Lab 7.1:** Trace an email header back to its sending servers

![Lab 7.1: Trace an email header back to its sending servers](images/lab7-task1.webp)

**Lab 8.1:** Run recon modules in workspaces and export a report

![Lab 8.1: Run recon modules in workspaces and export a report](images/lab8-task1-2.webp)

**Lab 8.1:** Run recon modules in workspaces and export a report

![Lab 8.1: Run recon modules in workspaces and export a report](images/lab8-task1-3.webp)

**Lab 8.1:** Run recon modules in workspaces and export a report

![Lab 8.1: Run recon modules in workspaces and export a report](images/lab8-task1-4.webp)

**Lab 8.1:** Run recon modules in workspaces and export a report

![Lab 8.1: Run recon modules in workspaces and export a report](images/lab8-task1.webp)

**Lab 9.1:** Generate and run recon commands from plain-language prompts

![Lab 9.1: Generate and run recon commands from plain-language prompts](images/lab9-task1-2.webp)

**Lab 9.1:** Generate and run recon commands from plain-language prompts

![Lab 9.1: Generate and run recon commands from plain-language prompts](images/lab9-task1.webp)

</details>

[Back to all modules](../../README.md)
