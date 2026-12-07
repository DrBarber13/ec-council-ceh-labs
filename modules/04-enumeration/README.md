# Module 04: Enumeration

**Course:** CYB400 Ethical Hacking, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** August 2026

Pulled user, share, service and directory details from Windows and Linux hosts through NetBIOS, SNMP, LDAP, NFS, DNS and SMTP.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Enumerate NetBIOS names and shares | nbtstat, net view | Screenshot |
| 2.1 | Walk SNMP data using the default community string | SnmpWalk | Screenshot |
| 3.1 | Browse the directory over LDAP | AD Explorer | Screenshot |
| 4.1 | Enumerate NFS exports and RPC services | RPCScan, SuperEnum | Screenshot (2) |
| 5.1 | Attempt DNS zone transfers | dig AXFR, nslookup | Screenshot (2) |
| 6.1 | List supported SMTP commands | Nmap smtp-commands | Write-up only |
| 7.1 | Inventory hosts, users, services and shares | Global Network Inventory | Screenshot |
| 8.1 | Run an LDAP brute-force NSE script from a prompt | ShellGPT, Nmap | Screenshot |

## Results

- Found SNMP v1/v2c answering to the default 'public' community string, the clearest weakness in the module.
- Zone transfer requests were refused, which is the correct, hardened behavior.
- In my CYB400L report I tied this exposure discovery to the 2025 Oracle E-Business Suite campaign (CVE-2025-61882, CVSS 9.8), where attackers exploited internet-facing systems.

## Skills demonstrated

Service enumeration, Active Directory and LDAP, SNMP, NFS, SMTP and DNS, Vulnerability research (CVE, CVSS)

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1087](https://attack.mitre.org/techniques/T1087/) | Account Discovery |
| [T1135](https://attack.mitre.org/techniques/T1135/) | Network Share Discovery |
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery |

## Defender's takeaway

Disable SNMP v1/v2c or change default community strings, restrict zone transfers, and limit anonymous NetBIOS, LDAP and NFS access.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 9 screenshots</summary>

**Lab 1.1:** Enumerate NetBIOS names and shares

![Lab 1.1: Enumerate NetBIOS names and shares](images/lab1-task1.webp)

**Lab 2.1:** Walk SNMP data using the default community string

![Lab 2.1: Walk SNMP data using the default community string](images/lab2-task1.webp)

**Lab 3.1:** Browse the directory over LDAP

![Lab 3.1: Browse the directory over LDAP](images/lab3-task1.webp)

**Lab 4.1:** Enumerate NFS exports and RPC services

![Lab 4.1: Enumerate NFS exports and RPC services](images/lab4-task1-2.webp)

**Lab 4.1:** Enumerate NFS exports and RPC services

![Lab 4.1: Enumerate NFS exports and RPC services](images/lab4-task1.webp)

**Lab 5.1:** Attempt DNS zone transfers

![Lab 5.1: Attempt DNS zone transfers](images/lab5-task1-2.webp)

**Lab 5.1:** Attempt DNS zone transfers

![Lab 5.1: Attempt DNS zone transfers](images/lab5-task1.webp)

**Lab 7.1:** Inventory hosts, users, services and shares

![Lab 7.1: Inventory hosts, users, services and shares](images/lab7-task1.webp)

**Lab 8.1:** Run an LDAP brute-force NSE script from a prompt

![Lab 8.1: Run an LDAP brute-force NSE script from a prompt](images/lab8-task1.webp)

</details>

[Back to all modules](../../README.md)
