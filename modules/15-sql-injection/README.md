# Module 15: SQL Injection

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Exploited SQL injection in an MSSQL-backed site from data dump to OS shell, then detected it with a scanner.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Enumerate and dump databases, then open an OS shell | sqlmap | Screenshot |
| 2.1 | Detect SQL injection and map findings to CWE IDs | OWASP ZAP | Screenshot |
| 3.1 | Run sqlmap from plain-language prompts | ShellGPT | Screenshot |

## Results

- Reused an authenticated session cookie with sqlmap to list databases and tables, dump data and get a command shell on the database host.
- Validated the stolen credentials by logging in with them.

## Skills demonstrated

SQL injection, sqlmap, Web vulnerability detection

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application |
| [T1059](https://attack.mitre.org/techniques/T1059/) | Command and Scripting Interpreter |

## Defender's takeaway

Use parameterized queries, least-privilege database accounts, generic error pages and a WAF.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 3 screenshots</summary>

**Lab 1.1:** Enumerate and dump databases, then open an OS shell

![Lab 1.1: Enumerate and dump databases, then open an OS shell](images/lab1-task1.webp)

**Lab 2.1:** Detect SQL injection and map findings to CWE IDs

![Lab 2.1: Detect SQL injection and map findings to CWE IDs](images/lab2-task1.webp)

**Lab 3.1:** Run sqlmap from plain-language prompts

![Lab 3.1: Run sqlmap from plain-language prompts](images/lab3-task1.webp)

</details>

[Back to all modules](../../README.md)
