# Module 11: Session Hijacking

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Intercepted and took over web sessions with proxy tools, then detected session hijacking on the network.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Intercept traffic and hijack a session | Caido | Screenshot |
| 1.2 | Intercept HTTP traffic through a proxy | Hetty | Screenshot |
| 2.1 | Detect an ARP-spoofing man-in-the-middle | bettercap, Wireshark | Screenshot (2) |

## Results

- Ran a man-in-the-middle with bettercap and identified it in Wireshark from the flood of ARP replies.

## Skills demonstrated

Web proxies, Session security, Man-in-the-middle detection

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1185](https://attack.mitre.org/techniques/T1185/) | Browser Session Hijacking |
| [T1557.002](https://attack.mitre.org/techniques/T1557/002/) | ARP Cache Poisoning |

## Defender's takeaway

Use HTTPS everywhere, secure and HttpOnly cookies, short session lifetimes, and ARP inspection on switches.

## Related write-ups

- [Session hijacking and IDS evasion write-up](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/session-hijacking-and-ids-evasion-lab)

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 4 screenshots</summary>

**Lab 1.1:** Intercept traffic and hijack a session

![Lab 1.1: Intercept traffic and hijack a session](images/lab1-task1.webp)

**Lab 1.2:** Intercept HTTP traffic through a proxy

![Lab 1.2: Intercept HTTP traffic through a proxy](images/lab1-task2.webp)

**Lab 2.1:** Detect an ARP-spoofing man-in-the-middle

![Lab 2.1: Detect an ARP-spoofing man-in-the-middle](images/lab2-task1-2.webp)

**Lab 2.1:** Detect an ARP-spoofing man-in-the-middle

![Lab 2.1: Detect an ARP-spoofing man-in-the-middle](images/lab2-task1.webp)

</details>

[Back to all modules](../../README.md)
