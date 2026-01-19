# LockBit Ransomware–MITRE ATT&CK Analysis

## Executive Summary
This project analyzes a LockBit ransomware campaign by mapping observed adversary behavior to the MITRE ATT&CK framework. The objective is to understand the end-to-end attack narrative, classify attacker TTPs, and identify high-level detection opportunities. The analysis is based on public reporting and focuses on validated behaviors rather than tool names.

## MITRE ATT&CK Mapping

| Tactic         | Technique | MITRE ID |              Overview of LockBit                               | Threa Relevance |
|----------------|-----------|----------|--------------------------------------------------|-------------------------------------------|
| Initial Access | Phishing | T1566.001 | Sends malicious emails with attachments or links | Email used to trick users into opening malware |
| Execution | User Execution | T1204.002 | Victim opens malicious attachment | Requires user interaction to execute payload |
| Execution | PowerShell | T1059.001 | Executes commands using PowerShell | PowerShell used to run malicious code |
| Persistence | Scheduled Task/Job | T1053.005 | Creates scheduled tasks | Maintains access after reboot |
| Privilege Escalation | Exploitation for Privilege Escalation | T1068 | Exploits system vulnerabilities | Gains higher-level privileges |
| Credential Access | Credential Dumping | T1003.001 | Dumps LSASS memory | Extracts Windows credentials |
| Lateral Movement | Remote Services | T1021.001 | Uses RDP with stolen creds | Moves to other systems |
| Defense Evasion | Obfuscated Files or Information | T1027 | Uses packed/encrypted payloads | Evades security tools |
| Command and Control | Application Layer Protocol | T1071.001 | Communicates over HTTPS | Blends with normal web traffic |
| Impact | Data Encrypted for Impact | T1486 | Encrypts victim files | Primary ransomware objective |

## Detection Opportunities

| Technique               | Detection|
|----------------------|----------------------|
| Phishing (T1566.001) | Email gateway alerts, user reports |
| PowerShell (T1059.001) | PowerShell Script Block Logging |
| Scheduled Task (T1053.005) | Windows Event ID 4698 |
| Credential Dumping (T1003.001) | EDR alerts for LSASS access |
| Remote Services (T1021.001) | Unusual RDP login activity |
| Encryption (T1486) | Mass file rename or entropy alerts |

## Analyst Note
This analysis focuses on validated attacker behaviors described in public reporting. Speculative claims and tool-specific assumptions were excluded to reduce noise. Techniques were mapped based on observed actions rather than malware family names.

## Threat Observations
- Ransomware campaigns rely heavily on phishing and user execution
- Credential access enables rapid lateral movement in poorly segmented networks
- Behavior-based analysis provides more value than static indicators alone
