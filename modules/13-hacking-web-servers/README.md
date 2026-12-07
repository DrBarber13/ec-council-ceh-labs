# Module 13: Hacking Web Servers

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Fingerprinted web servers, cracked FTP credentials and exploited Log4Shell to get a shell.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Grab server banners | Netcat, Telnet | Screenshot |
| 1.2 | Enumerate the server with NSE scripts (http-enum, http-trace, http-waf-detect) | Nmap | Screenshot |
| 2.1 | Crack FTP credentials with a dictionary attack | THC Hydra | Screenshot |
| 2.2 | Exploit the Log4j vulnerability for a shell | searchsploit, Netcat | Screenshot |
| 3.1 | Footprint and attack the server from prompts | ShellGPT | Not documented |

## Results

- Confirmed cracked FTP credentials by logging in and creating a directory.
- Exploited Log4Shell (CVE-2021-44228) on an Apache server and caught the shell with a Netcat listener.

## Skills demonstrated

Web server fingerprinting, Password attacks, Public exploit use

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Password Guessing |

## Defender's takeaway

Patch internet-facing software quickly, disable FTP or require strong passwords and lockout, and hide version banners.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 4 screenshots</summary>

**Lab 1.1:** Grab server banners

![Lab 1.1: Grab server banners](images/lab1-task1.webp)

**Lab 1.2:** Enumerate the server with NSE scripts (http-enum, http-trace, http-waf-detect)

![Lab 1.2: Enumerate the server with NSE scripts (http-enum, http-trace, http-waf-detect)](images/lab1-task2.webp)

**Lab 2.1:** Crack FTP credentials with a dictionary attack

![Lab 2.1: Crack FTP credentials with a dictionary attack](images/lab2-task1.webp)

**Lab 2.2:** Exploit the Log4j vulnerability for a shell

![Lab 2.2: Exploit the Log4j vulnerability for a shell](images/lab2-task2.webp)

</details>

[Back to all modules](../../README.md)
