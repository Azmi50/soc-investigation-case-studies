# Case 02 - Windows Endpoint Investigation Using Sysmon

## Executive Summary

A Windows endpoint was suspected of being compromised after abnormal process activity was detected. The investigation focused on analyzing Sysmon logs to reconstruct the attack timeline, identify the attacker's techniques, and determine the overall impact.

Using Sysmon Event Logs together with forensic analysis tools, the attack chain was reconstructed from initial execution through privilege escalation, credential dumping, and execution of a second-stage payload.

---

# Incident Details

| Field | Value |
|-------|-------|
| Case ID | CASE-002 |
| Category | Windows Endpoint Investigation |
| Severity | Critical |
| Status | Closed |
| Analyst | Khan Adnan |
| Investigation Platform | LetsDefend |

---

# Investigation Objective

The objective of this investigation was to determine:

- Initial access vector
- Privilege escalation method
- Registry modifications
- Malware dropped on the endpoint
- Credential theft techniques
- Additional payload execution
- MITRE ATT&CK mapping

---

# Investigation Timeline

| Phase | Findings |
|--------|----------|
| Initial Access | Suspicious execution of IDM.exe |
| Privilege Escalation | UAC bypass using fodhelper.exe |
| Registry Modification | Registry keys modified for UAC bypass |
| Malware Deployment | Mimikatz dropped onto disk |
| Credential Theft | OS Credential Dumping detected |
| Lateral Movement Preparation | Pass-the-Hash activity identified |
| Post Exploitation | Elevated PowerShell executed |
| Second Stage | Additional payload downloaded and executed |

---

# Sysmon Analysis

## Event ID 1 – Process Creation

The investigation began by filtering Sysmon logs for **Event ID 1 (Process Creation)**.

During process review, a suspicious executable (**IDM.exe**) spawned **cmd.exe**, indicating potential malicious execution.

This event marked the initial compromise.

---

## Event ID 13 – Registry Value Set

Registry activity revealed modifications associated with **fodhelper.exe**.

The attacker modified the following registry location:

```
HKCU\Software\Classes\ms-settings\shell\open\command
```

This registry modification enabled a **User Account Control (UAC) Bypass**.

---

## Event ID 11 – File Creation

File creation events showed a suspicious executable being dropped onto the system.

```
mimikatz.exe
```

Mimikatz is a well-known post-exploitation tool used for credential theft.

---

## Credential Theft

Further analysis showed that Mimikatz was executed successfully.

Its behavior was consistent with:

- Credential dumping
- Privilege abuse
- Credential access

---

## Elevated PowerShell Execution

Sysmon logs revealed that Mimikatz spawned **powershell.exe**.

Reviewing the event XML confirmed that PowerShell executed with **High Integrity**, indicating elevated privileges.

---

## Second-Stage Payload

The attacker later downloaded an additional executable using PowerShell.

Downloaded file:

```
012e382049b88808e2d0b26e016dc189f608deea9b6cc993ce24a57c99dd93d1.exe
```

PowerShell subsequently launched the downloaded payload using **Start-Process**.

---

# Indicators of Compromise (IOCs)

| IOC | Type |
|------|------|
| IDM.exe | Initial Access |
| fodhelper.exe | UAC Bypass |
| mimikatz.exe | Credential Theft |
| powershell.exe | Post Exploitation |
| HKCU\Software\Classes\ms-settings\shell\open\command | Registry Persistence |
| 012e382049b88808e2d0b26e016dc189f608deea9b6cc993ce24a57c99dd93d1.exe | Second Stage Payload |

---

# MITRE ATT&CK Mapping

| Tactic | Technique |
|---------|-----------|
| Execution | T1059.001 – PowerShell |
| Privilege Escalation | T1548.002 – Bypass User Account Control |
| Credential Access | T1003 – OS Credential Dumping |
| Defense Evasion | T1112 – Modify Registry |
| Lateral Movement | T1550.002 – Pass the Hash |

---

# Attack Chain

```
IDM.exe
        │
        ▼
cmd.exe
        │
        ▼
fodhelper.exe
        │
        ▼
Registry Modification
        │
        ▼
Privilege Escalation
        │
        ▼
mimikatz.exe
        │
        ▼
Credential Dumping
        │
        ▼
powershell.exe
        │
        ▼
Download Second Stage Payload
        │
        ▼
Payload Execution
```

---

# Analyst Assessment

The attacker successfully compromised the endpoint through a suspicious executable and abused Windows native components to escalate privileges.

Following privilege escalation, Mimikatz was deployed to obtain credentials, after which PowerShell executed additional malicious payloads.

The attack demonstrates a complete post-exploitation workflow commonly observed during real-world intrusions.

---

# Containment Recommendations

- Isolate the affected endpoint.
- Remove malicious executables.
- Reset all compromised credentials.
- Block execution of unauthorized PowerShell scripts.
- Monitor Sysmon Event IDs 1, 11, and 13.
- Enable PowerShell Script Block Logging.
- Deploy Endpoint Detection and Response (EDR).

---

# Lessons Learned

This investigation demonstrates how Sysmon telemetry enables defenders to reconstruct complex attack chains.

Key findings include:

- Process creation events provide valuable insight into attacker execution.
- Registry events reveal privilege escalation attempts.
- File creation events expose malware deployment.
- Correlating multiple Sysmon Event IDs allows analysts to reconstruct the full intrusion timeline.

---

# Evidence

## Figure 1 – Challenge Overview

<img width="1142" height="526" alt="image" src="https://github.com/user-attachments/assets/62e240e3-d398-4ef9-bb39-6d537966562c" />


---

## Figure 2 – Event ID 1 Analysis

<img width="784" height="718" alt="image" src="https://github.com/user-attachments/assets/a750fab6-08f0-43c5-b0d8-26c381709727" />


<img width="806" height="776" alt="image" src="https://github.com/user-attachments/assets/ad0f3511-0b34-449b-93d4-d6eeeeacecc9" />


<img width="1192" height="852" alt="Screenshot 2026-07-11 144611" src="https://github.com/user-attachments/assets/e2172f65-2583-4f10-b2e9-314e0b1c14ef" />





---

## Figure 3 – Registry Modification

<img width="778" height="696" alt="image" src="https://github.com/user-attachments/assets/1093b37b-c100-403c-9ef9-67f47fc1fb31" />


<img width="1277" height="898" alt="Screenshot 2026-07-11 145242" src="https://github.com/user-attachments/assets/680ed863-7e9e-4d46-b4fb-df919bf3f907" />


---

## Figure 4 – File Creation Event

<img width="775" height="699" alt="image" src="https://github.com/user-attachments/assets/00056ba4-e895-4cc9-9cc5-ca36dabffc2e" />

<img width="1272" height="902" alt="image" src="https://github.com/user-attachments/assets/6fce4a1a-0a9f-43f7-a2ba-0bd440e116b1" />



---

## Figure 5 – Elevated PowerShell Execution

<img width="812" height="558" alt="image" src="https://github.com/user-attachments/assets/fe1901fa-1ba7-4b24-b657-9bab293c249c" />



---

## Figure 6 – Attack Timeline

```text
IDM.exe
   │
   ▼
cmd.exe
   │
   ▼
fodhelper.exe
   │
   ▼
Registry Modification
(HKCU\Software\Classes\
ms-settings\shell\open\command)
   │
   ▼
Privilege Escalation
   │
   ▼
mimikatz.exe
   │
   ▼
OS Credential Dumping
(T1003)
   │
   ▼
powershell.exe
(High Integrity)
   │
   ▼
Download Second-Stage Payload
   │
   ▼
Execute Payload
```





---

## References

- Microsoft Sysmon Documentation
- MITRE ATT&CK Framework
- Eric Zimmerman Forensic Tools
- Event Log viewer
