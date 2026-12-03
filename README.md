<div align="center">

```
╔══════════════════════════════════════════════════════════════════════════╗
║                                                                          ║
║        AHMADOU N'DIAYE  ·  DFIR  ·  BLUE TEAM  ·  DETECTION ENG          ║
║                                                                          ║
╚══════════════════════════════════════════════════════════════════════════╝
```

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmadoundiaye)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@ndiayeahmadou911)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/ahmadoundiaye)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ndiayeahmadou911@gmail.com)

![Profile Views](https://komarev.com/ghpvc/?username=Amadoundiay&color=brightgreen&style=for-the-badge)

**SOC & DFIR analyst** · Tunis → **Canada (outside Quebec)** · Francophone Mobility (C16) · open to SOC & DFIR roles

</div>

---

I didn't wait for opportunity. I built the environment, ran the simulations, broke things intentionally, and reverse-engineered why.

No shortcuts. Thousands of hours of deliberate practice — log analysis, failed detections that eventually became good ones, and investigations held to the standard of the analysts I study: DFIR Report, Mandiant, Microsoft DART.

I don't treat security as a certification track. I treat it as a discipline that demands **methodical thinking, forensic precision, and the ability to communicate findings clearly under pressure**.

The work in these repositories reflects that standard. Not aspirationally — demonstrably.

```
  LOG FIRST.       Not assumptions.
  RECONSTRUCT.     Behavior, not just indicators.
  DETECT.          What, when, and how — not just if.
  COMMUNICATE.     Technical precision, executive clarity.
```

---

## 🔴 Recent Investigations

Six investigations, six published reports. Every report follows the same anatomy: what happened, how it was reconstructed, what the defender should do next.

<table>
<tr>
<td width="50%" valign="top">

**🔴 Warlock** — *1st place, CTF*

Full domain compromise from a single phishing event.

• **Entry** — one phishing email, full domain foothold<br>
• **Credentials** — KeePass database harvested, WDigest enabled for cleartext passwords<br>
• **Impact** — DC and backup server compromised, shadow copies deleted, `warlock.exe` pushed to multiple hosts at once

`Splunk` `Active Directory` `Event log analysis` `Lateral movement`

📄 **[Investigation report →](https://www.notion.so/Paging-Dr-Warlock-Reconstruction-of-a-Real-World-Active-Directory-Compromise-Featuring-Stealthy--2ee169bd8bbf80f6b7fcd4c67aa76ad2)**

</td>
<td width="50%" valign="top">

**🔴 KCD-Web** — *pre-ransomware staging*

22-day compromise of a healthcare provider. Caught during staging — encryption never executed.

• **Dwell** — 22 days, two threat actors<br>
• **Tradecraft** — LSASS dump, Java RDP brute forcer masquerading as `svchost.exe`, fake installer beacon alive 55+ hours<br>
• **Outcome** — ransomware command arrived, encryption never ran

`Splunk` `Sysmon` `Process GUID` `BAM registry`

📄 **[Investigation report →](https://www.notion.so/Investigation-Report-322169bd8bbf8090a2fae1afa6a30962)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🔴 MTS Ransomware** — *double extortion*

Multi-stage ransomware with Neshta file infection across `mts-contractorpc1`.

• **Delivery** — `sfx-i386-amd64.exe` master dropper carrying the full toolkit<br>
• **Spread** — Neshta infected every executable on the host within minutes<br>
• **Impact** — BitLocker suspended, VHDs dismounted, recovery destroyed; five days of staging before encryption triggered

`Microsoft Sentinel` `KQL` `FileRenamed analysis` `Neshta` `pay2key`

📄 **[Investigation report →](https://www.notion.so/CONFIDENTIAL-Incident-Response-Report-342169bd8bbf80e6b254f5a3b8a8d6d0)**

</td>
<td width="50%" valign="top">

**🔴 MTS** — *credential stuffing*

Multi-objective attack on a Domain Controller, disguised as a performance issue.

• **Cover** — Monero cryptomining made it look like a CPU problem<br>
• **Tradecraft** — LSASS dump through a renamed Mimikatz function; six binaries in under two minutes; seven persistence mechanisms across services and scheduled tasks<br>
• **Detection** — LogonID correlation rebuilt the entire attacker session

`Microsoft Sentinel` `KQL` `LogonID correlation` `DeviceEvents` `VirusTotal`

📄 **[Investigation report →](https://www.notion.so/Investigation-Report-HIGH-CPU-Observed-333169bd8bbf803aa323fecaaee4b21f)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🔴 AMIRMAHDI** — *credential stuffing*

A compromised server used as a pivot, so the criminal activity appeared to come from a trusted network.

• **Pivot** — attacker-controlled access from a legitimate-looking host<br>
• **Scale** — 277,000+ stolen credentials tested against Steam, ExpressVPN and IPVanish<br>
• **Attribution** — infrastructure and authentication patterns correlated across sources

`Splunk` `Sysmon` `Authentication analysis` `Threat actor attribution`

📄 **[Investigation report →](https://www.notion.so/INCIDENT-REPORT-ID-1276-313169bd8bbf800295fae5a8b6bd544e)**

</td>
<td width="50%" valign="top">

**🟠 TA577** — *malware analysis*

End-to-end analysis of a malicious ZIP attributed to TA577.

• **Delivery** — JavaScript stager inside the ZIP<br>
• **Chain** — DLL pulled from three attacker-controlled domains, injected into `SearchProtocolHost.exe`<br>
• **C2** — beaconing every 3 minutes

`Static analysis` `Dynamic analysis` `CAPA` `ANY.RUN` `VirusTotal`

📄 **[Lab report →](https://github.com/Amadoundiay/SOC-Labs)**

</td>
</tr>
</table>

---

## 📊 Investigation Stats

<div align="center">

| Metric | Value |
|--------|-------|
| 🔴 Critical investigations published | 6 |
| 🛠️ DFIR techniques mastered | 15+ |
| 📋 MITRE ATT&CK techniques documented | 30+ |
| 🔎 Telemetry sources pivoted across | 7 |
| 🏆 CTF placements | 1st place (Warlock) |

</div>

---

## 🛠️ What I Build

<table>
<tr>
<td width="50%" valign="top">

**🚨 DFIR incident reports**

Professional-grade forensic investigations reconstructing real intrusion scenarios from raw telemetry. Every report includes the full attack chain, IOC extraction, 5W1H analysis and client-facing recommendations.

📂 **[DFIR-Report →](https://github.com/Amadoundiay/DFIR-Report)**

</td>
<td width="50%" valign="top">

**🔬 SOC investigation labs**

Structured threat detection exercises covering phishing forensics, BEC analysis, network forensics and malware analysis — written to analyst standards.

📂 **[SOC-Labs →](https://github.com/Amadoundiay/SOC-Labs)**

</td>
</tr>
</table>

### 🛡️ IRIS — Incident Response Intelligence System

<sub>*Compromise assessment platform built during my DFIR internship at EY.*</sub>

Automated compromise assessment: **KAPE** collects 8 forensic artifact types → normalization → **55 MITRE ATT&CK detection rules** across Windows and Linux → AI-assisted attack chain reconstruction → technical and executive reports, in a cross-platform dashboard with SQLite case management.

> **Investigation time: ~4 hours → 20–25 minutes.**

| Scenario | Findings | Critical | Detection rate |
|----------------|----------|----------|----------------|
| Ransomware | 336 | 81 | 92% |
| Credential theft | 86 | 18 | 88% |
| APT simulation | 278 | 103 | 92% |
| Linux persistence | 18 | 8 | 85% |

<sub>Detection rate = rules fired against the simulated techniques, per scenario.</sub>

### 📡 Detection Engineering

Custom Sysmon configurations and Wazuh detection rules built from real attack simulations — covering credential dumping, defense evasion, persistence and C2 beaconing patterns observed in live investigations.

`Sysmon` `Wazuh` `SIGMA` `MITRE ATT&CK`

---

## ⚙️ Core Stack

<div align="center">

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3AABE5?style=flat-square&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=flat-square&logo=windows&logoColor=white)
![KAPE](https://img.shields.io/badge/KAPE-555555?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![YARA](https://img.shields.io/badge/YARA-FF6B35?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=flat-square)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-E31B23?style=flat-square)

</div>

---

## 🔍 Investigation Methodology

Every investigation follows a structured, evidence-first approach:

```
01  SCOPE          →  Identify affected assets, accounts, and time window
02  TRIAGE         →  Authentication anomalies, known malicious indicators
03  TELEMETRY      →  Sysmon process tree, network connections, file events
04  PIVOT          →  Process GUID, LogonID correlation, BAM registry artifacts
05  OSINT          →  VirusTotal, AbuseIPDB, Shodan, threat intelligence
06  RECONSTRUCT    →  Full chronological attack chain with attacker intent
07  REPORT         →  5W1H, IOCs, MITRE mapping, client-facing recommendations
```

> *"The IOC opens the investigation. It does not close it."*

---

## 🏆 Key Techniques

| Technique | Application |
|-----------|------------|
| **LogonID Correlation** | Connect an entire attacker session across telemetry sources in one query |
| **Process GUID Pivoting** | Track the full attack chain through legitimate parent processes |
| **BAM Registry Analysis** | Recover execution artifacts after Sysmon termination |
| **Cross-Investigation Correlation** | Link threat actor infrastructure across multiple incidents |

---

## 📜 Certifications

| Credential | Status |
|-----------|--------|
| CompTIA Security+ | ✅ Completed |
| Microsoft SC-200 — Security Operations Analyst | ✅ Completed |
| (ISC)² CC — Certified in Cybersecurity | ✅ Completed |
| TryHackMe SOC Analyst Level 1 (SAL1) | ✅ Completed |
| OSCP (OffSec) | 🎯 In progress |

---

## 🌍 Community

**MyDFIR Community — Moderator** *(selected by founder Steven Mah)*

I review junior analysts' investigation reports and give structured feedback on methodology and reporting: what the evidence actually supports, where the reasoning jumps, what a client would need to read. I also answer beginner questions and take part in collaborative investigation exercises.

Mentoring forces you to justify every step of an investigation — which is the fastest way to find the holes in your own.

---

<div align="center">

**SOC Analyst intern at DefensyLab** — building a Windows/Linux SOC with Wazuh and Sysmon, and automating triage with Tines under human approval.

📩 Open to **SOC Analyst** and **DFIR** roles in **Canada (outside Quebec)** — Francophone Mobility (C16), LMIA-exempt.

[Let's connect →](https://www.linkedin.com/in/ahmadoundiaye)

</div>
