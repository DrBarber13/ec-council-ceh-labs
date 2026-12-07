# Module 14: Hacking Web Applications

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Mapped and scanned web applications, brute-forced a WordPress login and exploited a vulnerable plugin for remote code execution.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Recon the application stack | Whois, Nmap, Telnet | Screenshot (2) |
| 1.2 | Spider the site | OWASP ZAP | Screenshot |
| 1.3 | Scan for vulnerabilities | SmartScanner | Screenshot |
| 2.1 | Brute-force a WordPress login | Burp Suite Intruder | Screenshot |
| 2.2 | Get remote code execution through a vulnerable plugin | WPScan, curl | Screenshot |
| 3.1 | Produce an automated vulnerability report | Wapiti | Screenshot |
| 4.1 | Detect WAFs and load balancers from prompts | ShellGPT, wafw00f | Screenshot |

## Results

- SmartScanner flagged passwords sent over HTTP and missing headers that allow clickjacking and MIME sniffing.
- Ran a cluster bomb attack in Burp Suite, found a vulnerable plugin with WPScan, and exploited it with crafted curl requests.

## Skills demonstrated

Web app recon, DAST scanning, Burp Suite, OWASP Top 10

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application |
| [T1110](https://attack.mitre.org/techniques/T1110/) | Brute Force |

## Defender's takeaway

Patch and remove unused plugins, add login rate limits and MFA, and set security headers.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 8 screenshots</summary>

**Lab 1.1:** Recon the application stack

![Lab 1.1: Recon the application stack](images/lab1-task1-2.webp)

**Lab 1.1:** Recon the application stack

![Lab 1.1: Recon the application stack](images/lab1-task1.webp)

**Lab 1.2:** Spider the site

![Lab 1.2: Spider the site](images/lab1-task2.webp)

**Lab 1.3:** Scan for vulnerabilities

![Lab 1.3: Scan for vulnerabilities](images/lab1-task3.webp)

**Lab 2.1:** Brute-force a WordPress login

![Lab 2.1: Brute-force a WordPress login](images/lab2-task1.webp)

**Lab 2.2:** Get remote code execution through a vulnerable plugin

![Lab 2.2: Get remote code execution through a vulnerable plugin](images/lab2-task2.webp)

**Lab 3.1:** Produce an automated vulnerability report

![Lab 3.1: Produce an automated vulnerability report](images/lab3-task1.webp)

**Lab 4.1:** Detect WAFs and load balancers from prompts

![Lab 4.1: Detect WAFs and load balancers from prompts](images/lab4-task1.webp)

</details>

[Back to all modules](../../README.md)
