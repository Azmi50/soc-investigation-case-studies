# Case 01 - Phishing Email Investigation

## Executive Summary

A suspicious email impersonating **PayPal** was received by the victim. The email claimed that the recipient had won a PayPal reward and urged them to confirm the reward by clicking a hyperlink.

During the investigation, multiple phishing indicators were identified, including spoofed sender information, suspicious email infrastructure, and a malicious URL hosted on Google Cloud Storage.

Threat intelligence enrichment confirmed that the embedded URL had been detected by multiple security vendors as phishing, leading to the incident being classified as a phishing attack with **High Confidence**.

---

# Incident Details

| Field | Value |
|-------|-------|
| Case ID | CASE-001 |
| Category | Phishing |
| Severity | High |
| Status | Closed |
| Analyst | Adnan Khan |
| Investigation Platform | LetsDefend |

---

# Investigation Timeline

| Time | Activity |
|------|----------|
| 09:00 | Suspicious PayPal email received |
| 09:03 | Email opened for initial review |
| 09:07 | Email headers extracted |
| 09:12 | Sender infrastructure analyzed |
| 09:18 | Embedded URL extracted |
| 09:22 | VirusTotal threat intelligence enrichment |
| 09:30 | Investigation completed |

---

# Initial Observations

Before performing technical analysis, several suspicious characteristics were immediately observed:

- Email impersonated PayPal.
- German language used to target the recipient.
- Claimed the recipient won a PayPal reward.
- Created urgency by requesting immediate confirmation.
- Embedded hyperlink encouraged the recipient to click.

These characteristics suggested a likely phishing attempt requiring further investigation.

---

# Email Header Analysis

## Sender Address

**Displayed Sender**

```
"P.A.Y.P.A.L"
```

**Actual Sender**

```
IHKH0MFEWW@kodehexa.net
```

The sender attempted to impersonate PayPal while using an unrelated domain.

---

## Return-Path

```
bounce@rjttznyzjjzydnillquh.designclub.uk.com
```

The Return-Path does not belong to PayPal infrastructure and appears randomly generated.

---

## Recipient Analysis

Although the email body referenced the victim's Gmail address, the **To:** field contained a completely different address.

```
[an18]@itlgopk.uk
```

This indicates the message was likely distributed as part of a bulk phishing campaign.

---

## SMTP Infrastructure

```
134.195.196.43
```

The SMTP server delivering the email is unrelated to PayPal infrastructure.

---

# Indicators of Compromise (IOCs)

| IOC | Type | Assessment |
|------|------|------------|
| IHKH0MFEWW@kodehexa.net | Email Address | Suspicious |
| kodehexa.net | Domain | Suspicious |
| designclub.uk.com | Return-Path Domain | Suspicious |
| storage.googleapis.com/hqyoqzatqthj/aemmfcylvxeo.html | URL | Malicious |
| 134.195.196.43 | SMTP IP Address | Clean |

---

# Threat Intelligence Analysis

## VirusTotal URL Analysis

The embedded hyperlink was submitted to VirusTotal.

**Detection Result**

```
6 / 92 Security Vendors
```

Multiple security vendors classified the URL as:

- Phishing
- Malware
- Malicious

This confirms the landing page has previously been identified as malicious.

![VirusTotal URL](evidence/04-vt-url.png)

---

## VirusTotal Domain Analysis

The sender domain **kodehexa.net** was analyzed.

No security vendors flagged the domain as malicious.

This demonstrates that attackers often abuse domains that have not yet accumulated a malicious reputation.

![VirusTotal Domain](evidence/06-vt-domain.png)

---

## VirusTotal IP Analysis

SMTP IP Address:

```
134.195.196.43
```

VirusTotal did not report the IP as malicious.

This indicates the SMTP relay itself was not known to be malicious and highlights the importance of correlating multiple indicators rather than relying on IP reputation alone.

![VirusTotal IP](evidence/05-vt-ip.png)

---

# MITRE ATT&CK Mapping

| Tactic | Technique |
|---------|-----------|
| Initial Access | T1566.002 - Spearphishing Link |
| Credential Access | T1056 - Input Capture (Potential) |

---

# Analyst Assessment

The investigation identified multiple indicators consistent with a phishing campaign.

Although the sender domain and SMTP infrastructure were not flagged by VirusTotal, the embedded URL hosted on Google Cloud Storage was positively identified as phishing by multiple security vendors.

This demonstrates a common attacker technique of abusing trusted cloud infrastructure while using clean email infrastructure to bypass reputation-based detection.

Based on the collected evidence, the email is assessed as a phishing attempt with **High Confidence**.

---

# Containment Recommendations

- Block the malicious URL at the proxy or firewall.
- Block the sender domain and email address.
- Search the environment for additional emails containing the same indicators.
- Notify affected users.
- Reset user credentials if interaction with the phishing page occurred.
- Continue monitoring for additional phishing activity.

---

# Lessons Learned

This investigation demonstrates that not every indicator will appear malicious when analyzed individually.

Instead, analysts should correlate:

- Email headers
- Sender reputation
- Return-Path
- URL reputation
- Infrastructure
- Social engineering techniques

Threat intelligence should support analyst judgment rather than replace it.

---

# Investigation Evidence

## Figure 1 – Challenge Overview

<img width="1212" height="492" alt="image" src="https://github.com/user-attachments/assets/42e2119e-b5a1-4941-bcbd-76d65838a608" />


---

## Figure 2 – Suspicious Email

<img width="1080" height="902" alt="image" src="https://github.com/user-attachments/assets/8a3b9e65-3ef3-43b7-b022-7c5be8b9f479" />


---

## Figure 3 – Email Header

<img width="1080" height="902" alt="image" src="https://github.com/user-attachments/assets/77855613-5111-4764-ba3f-ed5689e7836f" />


---

## Figure 4 – VirusTotal URL Analysis

<img width="1890" height="1028" alt="Screenshot 2026-07-08 213900" src="https://github.com/user-attachments/assets/f94beacb-4817-478d-b284-b37f3df6b4a0" />


---

## Figure 5 – VirusTotal IP Analysis

<img width="1917" height="1017" alt="Screenshot 2026-07-08 213823" src="https://github.com/user-attachments/assets/79d230bc-5413-4b77-b412-335e5bfa1cb9" />


---

## Figure 6 – VirusTotal Domain Analysis

<img width="1860" height="1026" alt="image" src="https://github.com/user-attachments/assets/b5131950-4e01-4a85-9f61-2152c4b41212" />

