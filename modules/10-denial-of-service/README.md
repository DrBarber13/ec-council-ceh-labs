# Module 10: Denial of Service

**Course:** CYB400 Ethical Hacking, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** August 2026

Generated DDoS traffic against a lab server, then detected and limited it.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Launch a DDoS against a lab target | ISB, UltraDDOS-v2 | Screenshot |
| 2.1 | Detect and block DDoS traffic | Anti DDoS Guardian | Screenshot |

## Results

- Watched the target's CPU load climb in Resource Monitor during the attack, then used Anti DDoS Guardian to restrict connections and limit bandwidth.
- In my CYB400L report I covered SYN, UDP, ICMP, HTTP and Slowloris floods, CVE-2023-44487 (HTTP/2 Rapid Reset) and the 2011 to 2013 campaign against U.S. banks.

## Skills demonstrated

DoS and DDoS attack types, Traffic monitoring, Rate limiting and mitigation

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1498](https://attack.mitre.org/techniques/T1498/) | Network Denial of Service |
| [T1499](https://attack.mitre.org/techniques/T1499/) | Endpoint Denial of Service |

## Defender's takeaway

Combine local rate limits with upstream DDoS protection, monitor baselines, and keep a response plan ready.

## Related write-ups

- [DoS attacks and layered defenses report (CYB400L)](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/denial-of-service-attacks-and-defenses)

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 2 screenshots</summary>

**Lab 1.1:** Launch a DDoS against a lab target

![Lab 1.1: Launch a DDoS against a lab target](images/lab1-task1.webp)

**Lab 2.1:** Detect and block DDoS traffic

![Lab 2.1: Detect and block DDoS traffic](images/lab2-task1.webp)

</details>

[Back to all modules](../../README.md)
