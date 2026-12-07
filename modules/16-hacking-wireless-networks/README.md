# Module 16: Hacking Wireless Networks

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Analyzed 802.11 traffic and cracked a WPA2 handshake offline.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Analyze a Wi-Fi packet capture | Wireshark | Screenshot |
| 2.2 | Crack a WPA2 handshake with a wordlist | aircrack-ng | Screenshot |

## Results

- Read radiotap headers to identify protocol, encryption, frame length and MAC addresses.
- Recovered a WPA2 passphrase from a captured handshake with a dictionary attack.

## Skills demonstrated

Wireless traffic analysis, WPA2 attacks

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1040](https://attack.mitre.org/techniques/T1040/) | Network Sniffing |
| [T1110.002](https://attack.mitre.org/techniques/T1110/002/) | Password Cracking |

## Defender's takeaway

Use long WPA2/WPA3 passphrases or 802.1X enterprise authentication.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 2 screenshots</summary>

**Lab 1.1:** Analyze a Wi-Fi packet capture

![Lab 1.1: Analyze a Wi-Fi packet capture](images/lab1-task1.webp)

**Lab 2.2:** Crack a WPA2 handshake with a wordlist

![Lab 2.2: Crack a WPA2 handshake with a wordlist](images/lab2-task2.webp)

</details>

[Back to all modules](../../README.md)
