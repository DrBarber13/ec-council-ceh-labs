# Module 08: Sniffing

**Course:** CYB400 Ethical Hacking, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** August 2026

Attacked switch and DHCP behavior, captured cleartext credentials, and then detected the same attacks.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Flood a switch's CAM table with fake MAC addresses | macof | Screenshot (2) |
| 1.2 | Exhaust a DHCP server's address pool | Yersinia | Screenshot (2) |
| 2.1 | Capture credentials from HTTP POST requests | Wireshark | Screenshot |
| 3.1 | Detect ARP poisoning and hosts in promiscuous mode | Wireshark, Nmap sniffer-detect | Screenshot (2) |

## Results

- Filtered HTTP POST traffic in Wireshark to show how credentials sent over plain HTTP can be read.
- Spotted ARP poisoning through Wireshark's duplicate-IP warnings and found a promiscuous interface with an Nmap script.

## Skills demonstrated

Packet capture and filtering, Layer 2 attacks, Attack detection in Wireshark

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1040](https://attack.mitre.org/techniques/T1040/) | Network Sniffing |
| [T1557.002](https://attack.mitre.org/techniques/T1557/002/) | ARP Cache Poisoning |

## Defender's takeaway

Enable port security, DHCP snooping and dynamic ARP inspection, and require encrypted protocols such as HTTPS.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 7 screenshots</summary>

**Lab 1.1:** Flood a switch's CAM table with fake MAC addresses

![Lab 1.1: Flood a switch's CAM table with fake MAC addresses](images/lab1-task1-2.webp)

**Lab 1.1:** Flood a switch's CAM table with fake MAC addresses

![Lab 1.1: Flood a switch's CAM table with fake MAC addresses](images/lab1-task1.webp)

**Lab 1.2:** Exhaust a DHCP server's address pool

![Lab 1.2: Exhaust a DHCP server's address pool](images/lab1-task2-2.webp)

**Lab 1.2:** Exhaust a DHCP server's address pool

![Lab 1.2: Exhaust a DHCP server's address pool](images/lab1-task2.webp)

**Lab 2.1:** Capture credentials from HTTP POST requests

![Lab 2.1: Capture credentials from HTTP POST requests](images/lab2-task1.webp)

**Lab 3.1:** Detect ARP poisoning and hosts in promiscuous mode

![Lab 3.1: Detect ARP poisoning and hosts in promiscuous mode](images/lab3-task1-2.webp)

**Lab 3.1:** Detect ARP poisoning and hosts in promiscuous mode

![Lab 3.1: Detect ARP poisoning and hosts in promiscuous mode](images/lab3-task1.webp)

</details>

[Back to all modules](../../README.md)
