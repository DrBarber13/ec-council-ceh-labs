# Module 06: System Hacking

**Course:** CYB400 Ethical Hacking, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** August 2026

Worked through the full attacker chain on Windows and Linux: gaining access, escalating privileges, keeping access and clearing tracks.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Capture an NTLMv2 hash through LLMNR/NBT-NS poisoning and crack it | Responder, John the Ripper | Screenshot |
| 1.2 | Get a reverse shell on a remote system | Reverse Shell Generator, msfvenom, Netcat | Screenshot |
| 1.3 | Exploit a stack buffer overflow to get a shell | Vulnserver, Immunity Debugger | Screenshot |
| 2.1 | Bypass UAC to reach SYSTEM, and abuse Sticky Keys | Metasploit, Meterpreter | Screenshot |
| 3.1 | Monitor user activity with surveillance software | Spyrix | Write-up only |
| 3.2 | Keep access by adding a registry Run key | Metasploit | Screenshot |
| 4.1 | Clear Windows event logs | Windows utilities | Write-up only |
| 4.2 | Clear Linux shell history | Bash (shred, history) | Screenshot |

## Results

- Captured an NTLMv2 hash with Responder and cracked a weak password offline with John the Ripper.
- Built a buffer overflow exploit step by step: spiking, fuzzing, finding the EIP offset, checking bad characters and picking a module without memory protections.
- Escalated a Meterpreter session running as a local admin account to NT AUTHORITY\SYSTEM by bypassing UAC.

## Skills demonstrated

Credential attacks, Exploit development basics, Privilege escalation, Persistence, Anti-forensics awareness

## MITRE ATT&CK techniques practiced

My own mapping of the lab activity to ATT&CK.

| ID | Technique |
|---|---|
| [T1557.001](https://attack.mitre.org/techniques/T1557/001/) | LLMNR/NBT-NS Poisoning |
| [T1110.002](https://attack.mitre.org/techniques/T1110/002/) | Password Cracking |
| [T1548.002](https://attack.mitre.org/techniques/T1548/002/) | Bypass User Account Control |
| [T1546.008](https://attack.mitre.org/techniques/T1546/008/) | Accessibility Features |
| [T1547.001](https://attack.mitre.org/techniques/T1547/001/) | Registry Run Keys |
| [T1070.001](https://attack.mitre.org/techniques/T1070/001/) | Clear Windows Event Logs |
| [T1070.003](https://attack.mitre.org/techniques/T1070/003/) | Clear Command History |

## Defender's takeaway

Disable LLMNR and NBT-NS, enforce strong passwords, keep UAC at its highest level, and forward logs off-host so clearing them leaves a gap you can alert on.

## Related write-ups

- [System hacking and malware threats report (CYB400L)](https://github.com/DrBarber13/cybersecurity_coursework/tree/main/02-threat-analysis-and-vulnerability-assessment/system-hacking-and-malware-threats)

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 6 screenshots</summary>

**Lab 1.1:** Capture an NTLMv2 hash through LLMNR/NBT-NS poisoning and crack it

![Lab 1.1: Capture an NTLMv2 hash through LLMNR/NBT-NS poisoning and crack it](images/lab1-task1.webp)

**Lab 1.2:** Get a reverse shell on a remote system

![Lab 1.2: Get a reverse shell on a remote system](images/lab1-task2.webp)

**Lab 1.3:** Exploit a stack buffer overflow to get a shell

![Lab 1.3: Exploit a stack buffer overflow to get a shell](images/lab1-task3.webp)

**Lab 2.1:** Bypass UAC to reach SYSTEM, and abuse Sticky Keys

![Lab 2.1: Bypass UAC to reach SYSTEM, and abuse Sticky Keys](images/lab2-task1.webp)

**Lab 3.2:** Keep access by adding a registry Run key

![Lab 3.2: Keep access by adding a registry Run key](images/lab3-task2.webp)

**Lab 4.2:** Clear Linux shell history

![Lab 4.2: Clear Linux shell history](images/lab4-task2.webp)

</details>

[Back to all modules](../../README.md)
