<div align="center">
 
<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0b0f1a,60:1b1f3a,100:e31b23&text=Ahmadou%20N%27Diaye&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=DFIR%20%C2%B7%20Blue%20Team%20%C2%B7%20Detection%20Engineering&descAlignY=60&descSize=18" alt="Ahmadou N'Diaye — DFIR · Blue Team · Detection Engineering" width="100%"/>
 
<a href="https://github.com/Amadoundiay">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1400&color=00E5A0&center=true&vCenter=true&width=760&lines=Reconstructing+intrusions+from+raw+telemetry;Domain+compromise+%E2%86%92+ransomware+%E2%86%92+full+attack+chains;Six+published+investigation+reports+%7C+three+hands-on+SOC+labs;Open+to+SOC+%26+DFIR+roles+in+Canada+(outside+Quebec)" alt="Typing animation"/>
</a>
 
<br/>
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmadoundiaye)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@ndiayeahmadou911)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ndiayeahmadou911@gmail.com)
![Profile Views](https://komarev.com/ghpvc/?username=Amadoundiay&color=brightgreen&style=for-the-badge)
 
**SOC & DFIR analyst** · Tunis → **Canada (outside Quebec)** · Francophone Mobility (C16) · LMIA-exempt · open to SOC & DFIR roles
 
<sub>[🔴 Investigations](#-investigation-reports) · [📊 At a glance](#-the-six-at-a-glance) · [🧪 Projects](#-hands-on-soc-projects) · [🛡️ IRIS](#️-iris--incident-response-intelligence-system) · [⚙️ Stack](#️-core-stack) · [📜 Certifications](#-certifications)</sub>
 
</div>
 
---
 
I didn't wait for opportunity. I built the environment, ran the simulations, broke things intentionally, and reverse-engineered why.
 
No shortcuts. Thousands of hours of deliberate practice — log analysis, failed detections that eventually became good ones, and investigations held to the standard of the analysts I study: DFIR Report, Mandiant, Microsoft DART.
 
I don't treat security as a certification track. I treat it as a discipline that demands **methodical thinking, forensic precision, and the ability to communicate findings clearly under pressure**.
 
```
  LOG FIRST.       Not assumptions.
  RECONSTRUCT.     Behavior, not just indicators.
  DETECT.          What, when, and how — not just if.
  COMMUNICATE.     Technical precision, executive clarity.
```
 
---
 
## 🔴 Investigation Reports
 
Six reports, written as client deliverables. Every one follows the same anatomy: **findings & IOCs → summary → 5W1H → recommendations → technical evidence**. Each conclusion is tied to telemetry, and each report says plainly what the evidence does *not* establish.
 
<table>
<tr>
<td width="50%" valign="top">
 
### 🏆 Paging Dr. Warlock
**Full Active Directory compromise → ransomware** · *🥇 1st place, CTF*
 
One phishing email impersonating an NHS Spine security update. About two hours later, Warlock ransomware was running on the domain controller, the backup server and a workstation.
 
- **Entry** — `.7z` lure with a fake certificate tool; external NTLM/RDP logons from the first minutes<br>
- **Persistence ×4** — scheduled task, Velociraptor service, `adminbak` Domain Admin backdoor, VS Code Remote Tunnel<br>
- **Credentials** — KeePass vault, WDigest enabled, LSASS dump via `comsvcs.dll`<br>
- **Pre-encryption** — `loot.zip` staged, `cloudflared` tunnel, shadow copies deleted, backups stopped, logs cleared<br>
- **Scope** — 3 hosts, 2 accounts, full timeline and ~30 mapped ATT&CK techniques
 
`Splunk` `Active Directory` `Lateral movement (WMI)` `Ransomware`
 
📄 **[Read the report →](https://app.notion.com/p/Paging-Dr-Warlock-Reconstruction-of-a-Real-World-Active-Directory-Compromise-Featuring-Stealthy--2ee169bd8bbf80f6b7fcd4c67aa76ad2)**
 
</td>
<td width="50%" valign="top">
 
### ⌨️ Hands-on Keyboard Attack
**Neshta file infector + IFEO hijack** · *`MTS-ContractorPC1`*
 
A compromised administrator account over RDP, then a multi-component toolkit. Every executable on the host ended up infected, so the verdict was a full reimage.
 
- **Proxy execution** — Neshta intercepts launches through `svchost.com`<br>
- **IFEO abuse** — Image File Execution Options hijacked to run attacker batch files<br>
- **Weakening the host** — NLA off, WDigest on, Defender exclusions and behavior monitoring disabled<br>
- **Persistence** — scheduled task every minute, Run keys, startup LNK, AsyncRAT, a kernel-level visibility control<br>
- **Caution flagged** — any account that authenticated after WDigest was enabled is treated as exposed
 
`Process tree analysis` `IFEO` `Neshta` `AsyncRAT` `Defense evasion`
 
📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-Hands-on-Keyboard-Attack-3f1169bd8bbf802eb351f4ac55351b2b)**
 
</td>
</tr>
<tr>
<td width="50%" valign="top">
 
### 🎤 HIGH CPU Observed
**A "performance issue" that was a domain-controller compromise** · *`mts-dc` · presented live*
 
Requested by a client in a simulated environment. The reported CPU spike was a Monero miner running alongside a full credential harvest. I walked through the findings in a **live debrief session**.
 
- **Cover story** — cryptomining explained the CPU spike while LSASS was being read<br>
- **Credential theft** — a renamed Mimikatz function (`Invoke-Cats`) ran in memory; 1,721,658 bytes read from LSASS means every domain credential is compromised<br>
- **Persistence ×7** — three services and four scheduled tasks as LocalSystem, each backing up the others<br>
- **LOLBins & C2** — VBS via `wscript.exe`, a victim-aware beacon, SMB 445 blocked and competing malware removed to keep the box exclusive<br>
- **Rebuilt with** — `LogonID` correlation across `DeviceEvents`
 
`Microsoft Sentinel` `KQL` `LogonID correlation` `DeviceEvents` `VirusTotal`
 
📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-HIGH-CPU-Observed-333169bd8bbf803aa323fecaaee4b21f)**
 
</td>
<td width="50%" valign="top">
 
### 🧰 Compromised Device & Attack Disruption
**Defender killed, rclone, then months of proxy-style traffic** · *`MTS-ContractorPC1`*
 
Access through the built-in `wdagutilityaccount`. Within about five minutes a tool disabled Defender protections and deleted itself.
 
- **Staging** — PowerShell with execution-policy bypass pulled `rclone`, which retrieved an archive from the attacker's Google Drive<br>
- **Payload** — WinRAR unpacked `VNLIKE247.exe` and its config files<br>
- **Behavior** — three days of outbound connections to Meta, Telegram and Google ranges plus many failed `*.proxyfb.com` attempts; consistent with proxy relay or account automation<br>
- **Honest scoping** — whether data left the host *cannot be confirmed* from the available telemetry, and the report says so
 
`Defender tampering` `rclone` `RDP` `Network analysis` `Scoping`
 
📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-Compromise-Device-Attack-Disruption-3fe169bd8bbf8021b276da3599423ade)**
 
</td>
</tr>
<tr>
<td width="50%" valign="top">
 
### 👤 Unauthorized Account Creation & Defense Evasion
**Backdoor admin, quarantined payload, hidden persistence** · *`KCD-WEB`*
 
An external administrator logon, then a backdoor account within seconds.
 
- **Backdoor** — `admin0` created and added to Administrators right after the network logon<br>
- **Evasion** — endpoint protection weakened; `boot.exe` was detected and quarantined<br>
- **Persistence** — scheduled task named `system` launching a lookalike `System32.exe`, which then tried to resolve a suspected C2 (a `portmap` tunnel domain)<br>
- **Cleanup** — a second wave from different IPs enumerated accounts and groups, then deleted several accounts, including the backdoor<br>
- **Scoping** — four source IPs showing the same pattern; no lateral movement in the telemetry
 
`Account manipulation` `Masquerading` `Scheduled task` `Multi-IP correlation`
 
📄 **[Read the report →](https://app.notion.com/p/Security-Incident-Investigation-Report-Unauthorized-Account-Creation-and-Defense-Evasion-40d169bd8bbf80b88362c2e460a7acbb)**
 
</td>
<td width="50%" valign="top">
 
### 🖥️ Unauthorized RDP to a Domain Controller
**Defender tampering, mass scanning and a rogue account** · *`mts-dc`*
 
External administrator logon over RDP, then Defender real-time, behavior and IOAV protections were switched off.
 
- **Recon** — process listing redirected to a client share; a discovery batch file blocked by Defender<br>
- **Scanning tool** — `masscan` extracted from an archive, country IP lists pulled from `ipdeny.com`, RDP (3389) and port ranges probed<br>
- **Backdoor** — account `sale` created and added to Administrators<br>
- **C2** — `BTMob.exe` created key material consistent with encrypted, authenticated C2<br>
- **Response guidance** — memory capture *before* isolation, double `krbtgt` reset with a wait between resets
 
`RDP` `Defender tampering` `masscan` `Backdoor account` `C2`
 
📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-Unauthorized-RDP-access-to-domain-controller-with-Defender-tampering-and-rogu-407169bd8bbf80f4bf7fcc01b101efde)**
 
</td>
</tr>
</table>
 
### 📊 The six at a glance
 
| # | Case | Host | Entry point | Defining tradecraft | Outcome |
|:-:|------|------|-------------|---------------------|---------|
| 1 | **Warlock** 🥇 | `VHR-WS-1` → `VHR-DC01` → `VHR-BACKUP` | Phishing (`.7z` lure) + valid accounts | 4 persistence layers, cloud tunnels, double extortion | Ransomware on 3 hosts |
| 2 | **Hands-on Keyboard** | `MTS-ContractorPC1` | Compromised admin over RDP | Neshta proxy execution, IFEO hijack, AsyncRAT | Full reimage required |
| 3 | **HIGH CPU** 🎤 | `mts-dc` | Compromised admin over SMB | Renamed Mimikatz in memory, 7 persistence mechanisms | All domain creds at risk |
| 4 | **Device & Attack Disruption** | `MTS-ContractorPC1` | Compromised account over RDP | Self-deleting Defender killer, rclone + cloud-hosted payload | Exfiltration unconfirmed |
| 5 | **Account Creation & Evasion** | `KCD-WEB` | Compromised admin (external logon) | Backdoor account, masquerading binary, account deletion | Payload quarantined |
| 6 | **RDP to Domain Controller** | `mts-dc` | Compromised admin over RDP | Defender tampering, masscan, encrypted C2 | Contained to the DC |
 
> **Pattern across the cases:** valid credentials come first, **Defender is tampered with early**, and a **backdoor account or hidden persistence** follows. Four of the six reports sit in the same environment (`MTS`), so the repeat visits were correlated across cases instead of treated as isolated incidents.
 
---
 
## 🧪 Hands-on SOC Projects
 
Three labs, in the order I'd walk you through them: **response automation → cloud SIEM → the foundations**.
 
### 1️⃣ Attack-to-Response — A Wazuh SOC Challenge
 
**Simulated attack → custom detection → AI-assisted triage → analyst approval → automated containment**
 
Windows and Linux endpoints attacked from Kali, monitored with Wazuh and Sysmon, and defended by a **Tines SOAR workflow that keeps the analyst in control of containment**.
 
```mermaid
flowchart LR
    A["Kali attacker<br/>SSH brute force · Meterpreter C2"] --> B["Windows + Linux endpoints<br/>Sysmon · FIM"]
    B --> C["Wazuh<br/>custom rule 100101"]
    C --> D["Tines webhook"]
    D --> E["AI agent triage<br/>AbuseIPDB · VirusTotal"]
    E --> F["Slack report<br/>+ approval form"]
    F -->|Analyst approves| G["Wazuh API<br/>firewall-drop"]
    F -->|Analyst declines| H["No block<br/>analyst keeps control"]
```
 
- **Custom detection** — rule `100101` correlates 3 SSH failures from one source within 120 seconds (parent rule `5760`, level 10, mapped to **T1110**)<br>
- **Telemetry & FIM** — Windows account events (4720 / 4732 / 4726), SSH failures on Linux, file integrity monitoring on both platforms, dashboards for authentication and account changes<br>
- **C2 simulation** — Metasploit reverse-TCP sessions; post-exploitation (account creation, Run-key persistence) reconstructed from Sysmon process and command-line telemetry<br>
- **SOAR with human-in-the-loop** — Tines enriches the alert, posts a report to Slack, and blocks via the Wazuh API only after the analyst clicks **Yes**<br>
- **Verified end to end** — containment confirmed with `iptables` DROP rules in the `INPUT` and `FORWARD` chains
 
`Wazuh` `Sysmon` `Tines` `Slack` `Metasploit` `MITRE ATT&CK`
 
📂 **[View the project →](https://github.com/Amadoundiay/Attack-to-Response-A-Wazuh-SOC-Challenge)**
 
---
 
### 2️⃣ Azure Sentinel SOC Lab
 
**A cloud honeypot, a KQL detection and a live attack map**
 
An exposed Windows VM on Azure collects real-world brute-force traffic, ships it into **Microsoft Sentinel**, and turns raw failed logons into geolocated attacker data.
 
- **Build** — resource group, VNet, Windows 10 VM, deliberately open NSG for honeypot use<br>
- **Ingestion** — Log Analytics workspace, Windows Security Events via AMA, a data collection rule for all security events<br>
- **Detection** — KQL on **Event ID 4625** (failed logons)<br>
- **Enrichment** — a GeoIP **watchlist** joined with `leftouter` to attach country, city and coordinates to each attacker IP<br>
- **Visualization** — a Sentinel **workbook** that plots attack sources on a world map
 
```kql
let GeoIP_DB = _GetWatchlist("geoip");
SecurityEvent
| where EventID == 4625
| extend AttackerIP = tostring(IpAddress)
| join kind=leftouter (GeoIP_DB | project IP_Address, Country, City, Latitude, Longitude)
    on $left.AttackerIP == $right.IP_Address
| project TimeGenerated, Account, AttackerIP, Country, City, Latitude, Longitude
| order by TimeGenerated desc
```
 
`Microsoft Sentinel` `Azure` `KQL` `Watchlists` `Workbooks` `AMA`
 
📂 **[View the project →](https://github.com/Amadoundiay/Azure-Sentinel-SOC-Lab)**
 
---
 
### 3️⃣ Active Directory Project
 
**The foundations: a four-VM lab with a domain, a SIEM and adversary simulation**
 
A VirtualBox lab on a shared NAT network: **Windows Server 2022** domain controller (`demodomain.local`), a domain-joined **Windows 10** target, **Kali** as the attacker, and an **Ubuntu** server running **Splunk**.
 
- **Telemetry pipeline** — Sysmon (modular config) and Splunk Universal Forwarder feeding a dedicated `endpoint` index<br>
- **Domain build** — AD DS, OUs and users, domain join, RDP access<br>
- **Attack and analysis** — Crowbar RDP brute force against a domain user, then analysis in Splunk using `4625` bursts and the `4624` success<br>
- **Detection-gap finding** — Atomic Red Team test **T1136.001** (create local account) produced no matching events, which exposed a gap in the logging configuration
 
<sub>Built while following MyDFIR's lab tutorial, extended with my own analysis.</sub>
 
`Active Directory` `Splunk` `Sysmon` `Atomic Red Team` `Crowbar` `PowerShell`
 
📂 **[View the project →](https://github.com/Amadoundiay/Active-Directory-Project)**
 
---
 
## 📊 Investigation Stats
 
<div align="center">
 
| Metric | Value |
|--------|-------|
| 🔴 Investigation reports published | 6 |
| 🧪 Hands-on SOC labs | 3 |
| 🛠️ DFIR techniques mastered | 15+ |
| 📋 MITRE ATT&CK techniques documented | 30+ |
| 🔎 Telemetry sources pivoted across | 7 |
| 🏆 CTF placements | 1st place (Warlock) |
| 🎤 Live debriefs delivered | HIGH CPU Observed |
 
</div>
 
---
 
## 🛡️ IRIS — Incident Response Intelligence System
 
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
![Tines](https://img.shields.io/badge/Tines-6C47FF?style=flat-square)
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
03  TELEMETRY      →  Process trees, network connections, registry and file events
04  PIVOT          →  LogonID correlation, hashes, workstation names, parent/child chains
05  OSINT          →  VirusTotal, AbuseIPDB, Shodan, threat intelligence
06  RECONSTRUCT    →  Full chronological attack chain with attacker intent
07  REPORT         →  5W1H, IOCs, MITRE mapping, client-facing recommendations
```
 
> *"The IOC opens the investigation. It does not close it."*
 
---
 
## 🏆 Key Techniques
 
| Technique | Where it shows up |
|-----------|-------------------|
| **LogonID Correlation** | Rebuilt an entire attacker session in the HIGH CPU investigation |
| **Process Tree Analysis** | Exposed Neshta's `svchost.com` proxy execution chain |
| **Persistence Hunting** | IFEO hijacks, rogue services, disguised scheduled tasks, backdoor accounts |
| **Cross-Case Correlation** | Linked repeat intrusions across the same `MTS` environment |
| **Evidence-Bounded Scoping** | States what the telemetry proves, and what it does not (e.g. unconfirmed exfiltration) |
 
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
 
**MyDFIR Community — Moderator**
 
I review junior analysts' investigation reports and give structured feedback on methodology and reporting: what the evidence actually supports, where the reasoning jumps, what a client would need to read. I also answer beginner questions and take part in collaborative investigation exercises.
 
Mentoring forces you to justify every step of an investigation — which is the fastest way to find the holes in your own.
 
---
 
<div align="center">
 
**SOC Analyst intern at DefensyLab** — building a Windows/Linux SOC with Wazuh and Sysmon, and automating triage with Tines under human approval.
 
📩 Open to **SOC Analyst** and **DFIR** roles in **Canada (outside Quebec)** — Francophone Mobility (C16), LMIA-exempt.
 
[**Let's connect →**](https://www.linkedin.com/in/ahmadoundiaye)
 
<sub>More work: [DFIR-Report](https://github.com/Amadoundiay/DFIR-Report) · [SOC-Labs](https://github.com/Amadoundiay/SOC-Labs)</sub>
 
<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:e31b23,60:1b1f3a,100:0b0f1a&section=footer" alt="" width="100%"/>
 
</div>
 
