<div align="center">

<img src="assets/hero.svg" alt="Ahmadou N'Diaye, SOC and DFIR analyst. Six investigation reports, three SOC labs, open to remote and relocation." width="100%"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmadoundiaye)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@ndiayeahmadou911)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ndiayeahmadou911@gmail.com)
![Open to work](https://img.shields.io/badge/Open_to_work-SOC_%26_DFIR-43D9AD?style=for-the-badge)
![Profile Views](https://komarev.com/ghpvc/?username=Amadoundiay&color=F5B93A&style=for-the-badge)

<sub>
<a href="#-investigation-reports">Investigations</a> &nbsp;|&nbsp;
<a href="#-iris-incident-response-intelligence-system">IRIS</a> &nbsp;|&nbsp;
<a href="#-from-cases-to-detections">Detections</a> &nbsp;|&nbsp;
<a href="#-hands-on-soc-projects">Projects</a> &nbsp;|&nbsp;
<a href="#-stack">Stack</a> &nbsp;|&nbsp;
<a href="#-certifications">Certifications</a>
</sub>

</div>

<br/>

## 🎯 Snapshot

| Area | Summary |
|---|---|
| **Targeting** | SOC Analyst, DFIR and Detection Engineering roles |
| Where | Tunis · open to Abidjan, Côte d'Ivoire and francophone Africa · remote, Europe or Canada (relocation) · Canada path: Francophone Mobility (C16) — conditions to verify |
| **What I do** | Reconstruct intrusions from raw telemetry, write them up as client-ready reports, then turn the findings into detections and automation |
| **Proof** | 6 investigation reports · 🥇 1st place CTF · a live client-style debrief · IRIS, a compromise-assessment platform built at EY (~4 h → 20–25 min) · moderator at MyDFIR |
| **Daily drivers** | Microsoft Sentinel and Defender (KQL) · Splunk · Wazuh · Sysmon · Python · PowerShell |

> [!TIP]
> **Short on time?** Read **Warlock** (a full ransomware chain, 1st place CTF), then **HIGH CPU** (the report I presented live), then **IRIS** (the engineering side).

I didn't wait for opportunity. I built the environment, ran the simulations, broke things on purpose, and reverse-engineered why. Thousands of hours of deliberate practice: log analysis, failed detections that eventually became good ones, and reports held to the standard of the teams I study (The DFIR Report, Mandiant, Microsoft DART).

```
  LOG FIRST.       Not assumptions.
  RECONSTRUCT.     Behavior, not just indicators.
  DETECT.          What, when, and how, not just if.
  COMMUNICATE.     Technical precision, executive clarity.
```

<img src="assets/divider.svg" width="100%" alt=""/>

## 🔴 Investigation Reports

Six reports, written as client deliverables. Five were investigated in **Microsoft Sentinel with Defender telemetry**, one in **Splunk**. Every report follows the same anatomy: **findings and IOCs → summary → 5W1H → recommendations → technical evidence**. Each conclusion is tied to telemetry, and each report says plainly what the evidence does *not* establish.

<div align="center">
<img src="assets/warlock-timeline.svg" alt="Animated replay of the Warlock intrusion on 14 January 2026, from the first external logon at 20:33 UTC to ransomware execution at 22:27 UTC." width="100%"/>
</div>

<table>
<tr>
<td width="50%" valign="top">

### 🏆 Paging Dr. Warlock
**Full Active Directory compromise → ransomware** · *🥇 1st place, CTF*

<sub>January 2026 · Severity HIGH · escalated to MyDFIR</sub>

One phishing email impersonating an NHS Spine security update. About two hours later, Warlock ransomware was running on the domain controller, the backup server and a workstation.

- **Entry** — `.7z` lure with a fake certificate tool; external NTLM/RDP logons within minutes<br>
- **Persistence ×4** — scheduled task, Velociraptor service, `adminbak` Domain Admin backdoor, VS Code Remote Tunnel<br>
- **Credentials** — KeePass vault, WDigest enabled, LSASS dump via `comsvcs.dll`<br>
- **Pre-encryption** — `loot.zip` staged, `cloudflared` tunnel, shadow copies deleted, backups stopped, logs cleared<br>
- **Scope** — 3 hosts, 2 accounts, full timeline, ~30 mapped ATT&CK techniques

💡 *The payload was downloaded on each host instead of pushed laterally, which sidesteps east-west detections. Early alerts on credential abuse and privilege escalation would have broken the chain.*

`Microsoft Sentinel` `Microsoft Defender` `KQL` `Active Directory` `Ransomware`

📄 **[Read the report →](https://app.notion.com/p/Paging-Dr-Warlock-Reconstruction-of-a-Real-World-Active-Directory-Compromise-Featuring-Stealthy--2ee169bd8bbf80f6b7fcd4c67aa76ad2)**

</td>
<td width="50%" valign="top">

### ⌨️ Hands-on Keyboard Attack
**Neshta file infector + IFEO hijack** · *`MTS-ContractorPC1`*

<sub>September 2026</sub>

A compromised administrator account over RDP, then a multi-component toolkit. Every executable on the host ended up infected, so the verdict was a full reimage.

- **Proxy execution** — Neshta intercepts launches through `svchost.com`<br>
- **IFEO abuse** — Image File Execution Options hijacked to run attacker batch files<br>
- **Weakening the host** — NLA off, WDigest on, Defender exclusions and behavior monitoring disabled<br>
- **Persistence** — scheduled task every minute, Run keys, startup LNK, AsyncRAT, a kernel-level visibility control<br>
- **Caution flagged** — any account that authenticated after WDigest was enabled is treated as exposed

💡 *Hunt by hash and behavior, not filename or IP. Lookalike `svchost` files defeat name-based searches.*

`Microsoft Sentinel` `Microsoft Defender` `KQL` `IFEO` `Neshta` `AsyncRAT`

📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-Hands-on-Keyboard-Attack-3f1169bd8bbf802eb351f4ac55351b2b)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎤 HIGH CPU Observed
**A "performance issue" that was a domain-controller compromise** · *`mts-dc` · presented live*

<sub>March 2026 · client request in a simulated environment</sub>

The reported CPU spike was a Monero miner running next to a full credential harvest. I walked through the findings in a **live debrief session**.

- **Cover story** — cryptomining explained the CPU spike while LSASS was being read<br>
- **Credential theft** — a renamed Mimikatz function (`Invoke-Cats`) ran in memory; 1,721,658 bytes read from LSASS means every domain credential is compromised<br>
- **Persistence ×7** — three services and four scheduled tasks as LocalSystem, each backing up the others<br>
- **LOLBins and C2** — VBS via `wscript.exe`, a victim-aware beacon, SMB 445 blocked and competing malware removed to keep the box exclusive<br>
- **Rebuilt with** — `LogonID` correlation across `DeviceEvents`

💡 *The symptom was the distraction. A renamed tool beats signatures, so detect the behavior: reads from LSASS memory.*

`Microsoft Sentinel` `Microsoft Defender` `KQL` `LogonID correlation` `VirusTotal`

📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-HIGH-CPU-Observed-333169bd8bbf803aa323fecaaee4b21f)**

</td>
<td width="50%" valign="top">

### 🧰 Compromised Device & Attack Disruption
**Defender killed, rclone, then three days of proxy-style traffic** · *`MTS-ContractorPC1`*

<sub>October 2026</sub>

Access through the built-in `wdagutilityaccount`. Within about five minutes a tool disabled Defender protections and deleted itself.

- **Staging** — PowerShell with execution-policy bypass pulled `rclone`, which retrieved an archive from the attacker's Google Drive<br>
- **Payload** — WinRAR unpacked `VNLIKE247.exe` and its config files<br>
- **Behavior** — three days of outbound connections to Meta, Telegram and Google ranges plus many failed `*.proxyfb.com` attempts; consistent with proxy relay or account automation<br>
- **Honest scoping** — whether data left the host *cannot be confirmed* from the available telemetry, and the report says so

💡 *Knowing where the evidence stops is part of the job: the outbound connections are proven, data theft is not.*

`Microsoft Sentinel` `Microsoft Defender` `KQL` `rclone` `Defender tampering`

📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-Compromise-Device-Attack-Disruption-3fe169bd8bbf8021b276da3599423ade)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👤 Unauthorized Account Creation & Defense Evasion
**Backdoor admin, quarantined payload, hidden persistence** · *`KCD-WEB`*

<sub>September 2026 · investigated in Splunk</sub>

An external administrator logon, then a backdoor account within seconds.

- **Backdoor** — `admin0` created and added to Administrators right after the network logon<br>
- **Evasion** — endpoint protection weakened; `boot.exe` was detected and quarantined<br>
- **Persistence** — scheduled task named `system` launching a lookalike `System32.exe`, which then tried to resolve a suspected C2 (a `portmap` tunnel domain)<br>
- **Cleanup** — a second wave from different IPs enumerated accounts and groups, then deleted several accounts, including the backdoor<br>
- **Scoping** — multiple external IPs with the same pattern; no lateral movement in the telemetry

💡 *A new admin account seconds after an external admin logon is a high-signal detection on its own.*

`Splunk` `Account manipulation` `Masquerading` `Scheduled task` `Multi-IP correlation`

📄 **[Read the report →](https://app.notion.com/p/Security-Incident-Investigation-Report-Unauthorized-Account-Creation-and-Defense-Evasion-40d169bd8bbf80b88362c2e460a7acbb)**

</td>
<td width="50%" valign="top">

### 🖥️ Unauthorized RDP to a Domain Controller
**Defender tampering, mass scanning and a rogue account** · *`mts-dc`*

<sub>October 2026</sub>

External administrator logon over RDP, then Defender real-time, behavior and IOAV protections were switched off.

- **Recon** — process listing redirected to a client share; a discovery batch file blocked by Defender<br>
- **Scanning tool** — `masscan` extracted from an archive, country IP lists pulled from `ipdeny.com`, RDP (3389) and port ranges probed<br>
- **Backdoor** — account `sale` created and added to Administrators<br>
- **C2** — `BTMob.exe` created key material consistent with encrypted, authenticated C2<br>
- **Response guidance** — memory capture *before* isolation, double `krbtgt` reset with a wait between resets

💡 *Volatile evidence first: capture memory and the C2 key material before isolation changes the host's state.*

`Microsoft Sentinel` `Microsoft Defender` `KQL` `RDP` `masscan` `Backdoor account`

📄 **[Read the report →](https://app.notion.com/p/Investigation-Report-Unauthorized-RDP-access-to-domain-controller-with-Defender-tampering-and-rogu-407169bd8bbf80f4bf7fcc01b101efde)**

</td>
</tr>
</table>

### 📊 The six at a glance

| # | Case | Platform | Entry point | Defining tradecraft | Outcome |
|:-:|------|----------|-------------|---------------------|---------|
| 1 | **Warlock** 🥇 | Sentinel + Defender | Phishing (`.7z` lure) + valid accounts | 4 persistence layers, cloud tunnels, double extortion | Ransomware on 3 hosts |
| 2 | **Hands-on Keyboard** | Sentinel + Defender | Compromised admin over RDP | Neshta proxy execution, IFEO hijack, AsyncRAT | Full reimage required |
| 3 | **HIGH CPU** 🎤 | Sentinel + Defender | Compromised admin over SMB | Renamed Mimikatz in memory, 7 persistence mechanisms | All domain credentials at risk |
| 4 | **Device & Attack Disruption** | Sentinel + Defender | Compromised account over RDP | Self-deleting Defender killer, rclone with a cloud-hosted payload | Exfiltration unconfirmed |
| 5 | **Account Creation & Evasion** | Splunk | Compromised admin (external logon) | Backdoor account, masquerading binary, account deletion | Payload quarantined |
| 6 | **RDP to Domain Controller** | Sentinel + Defender | Compromised admin over RDP | Defender tampering, masscan, encrypted C2 | Contained to the DC |

> **Pattern across the cases:** valid credentials come first, **Defender is tampered with early**, and a **backdoor account or hidden persistence** follows. Four of the six reports sit in the same environment (`MTS`), so repeat visits were correlated across cases instead of treated as isolated incidents.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚨 IRIS: Incident Response Intelligence System

<sub>*Compromise assessment platform built during my DFIR internship at EY.*</sub>

Automated compromise assessment, from raw artifacts to a report an executive can read.

```mermaid
flowchart LR
    A["KAPE<br/>8 artifact types"] --> B["Normalization"]
    B --> C["55 MITRE ATT&CK<br/>detection rules<br/>Windows + Linux"]
    C --> D["AI-assisted attack<br/>chain reconstruction"]
    D --> E["Technical and<br/>executive reports"]
    D --> F["Cross-platform dashboard<br/>SQLite case management"]
```

> **Investigation time: ~4 hours → 20–25 minutes.**

| Scenario | Findings | Critical | Detection rate |
|----------------|----------|----------|----------------|
| Ransomware | 336 | 81 | 92% |
| Credential theft | 86 | 18 | 88% |
| APT simulation | 278 | 103 | 92% |
| Linux persistence | 18 | 8 | 85% |

<sub>Detection rate = rules fired against the simulated techniques, per scenario.</sub>

<img src="assets/divider.svg" width="100%" alt=""/>

## 📡 From cases to detections

Every report ends with recommendations. I turn the repeatable ones into detections. This is where the six cases feed the work I'd do on a detection engineering team.

| Seen in | Behavior | Detection idea |
|---------|----------|----------------|
| Warlock, Hands-on Keyboard | WDigest enabled to cache cleartext credentials | Alert on `UseLogonCredential = 1` |
| Hands-on Keyboard, RDP to DC, Device Disruption | Defender real-time, behavior and IOAV protections disabled | Alert on Defender disable values in the registry |
| Hands-on Keyboard | IFEO `Debugger` hijack of an executable name | Alert on any `Debugger` value under IFEO |
| Account Creation, RDP to DC, Warlock | Backdoor admin account soon after an external logon | Correlate external logon with account creation or admin-group add |
| Warlock, HIGH CPU | New services, scheduled tasks, tunneling tools | Alert on service install and task creation events |

<details>
<summary><b>▶ KQL starting points (Microsoft Defender tables)</b></summary>

<br/>

<sub>Starting points, not production content. Check column names against your schema and tune before alerting.</sub>

**WDigest cleartext caching turned on**

```kql
DeviceRegistryEvents
| where Timestamp > ago(7d)
| where ActionType == "RegistryValueSet"
| where RegistryKey has @"SecurityProviders\WDigest"
| where RegistryValueName =~ "UseLogonCredential" and RegistryValueData == "1"
| project Timestamp, DeviceName, InitiatingProcessAccountName,
          InitiatingProcessFileName, InitiatingProcessCommandLine
```

**Defender protections disabled through the registry**

```kql
DeviceRegistryEvents
| where Timestamp > ago(7d)
| where ActionType == "RegistryValueSet"
| where RegistryKey has "Windows Defender"
| where RegistryValueName in~ ("DisableRealtimeMonitoring", "DisableBehaviorMonitoring",
                               "DisableIOAVProtection", "DisableAntiSpyware")
| where RegistryValueData == "1"
| project Timestamp, DeviceName, RegistryValueName,
          InitiatingProcessAccountName, InitiatingProcessFileName
```

**IFEO debugger hijack**

```kql
DeviceRegistryEvents
| where Timestamp > ago(7d)
| where ActionType == "RegistryValueSet"
| where RegistryKey has @"Image File Execution Options" and RegistryValueName =~ "Debugger"
| project Timestamp, DeviceName, RegistryKey, RegistryValueData, InitiatingProcessFileName
```

**External logon followed by account creation or admin-group add (15 minutes)**

```kql
let window = 15m;
DeviceLogonEvents
| where Timestamp > ago(7d)
| where ActionType == "LogonSuccess" and LogonType in ("RemoteInteractive", "Network")
| where isnotempty(RemoteIP) and not(ipv4_is_private(RemoteIP))
| project LogonTime = Timestamp, DeviceId, DeviceName, AccountName, RemoteIP
| join kind=inner (
    DeviceEvents
    | where ActionType in ("UserAccountCreated", "UserAccountAddedToLocalGroup")
    | project EventTime = Timestamp, DeviceId, ActionType, AdditionalFields
) on DeviceId
| where EventTime between (LogonTime .. LogonTime + window)
| project LogonTime, EventTime, DeviceName, AccountName, RemoteIP, ActionType, AdditionalFields
```

</details>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧪 Hands-on SOC Projects

Three labs, in the order I'd walk you through them: **response automation → cloud SIEM → the foundations**.

### 1️⃣ Attack-to-Response: A Wazuh SOC Challenge

**Simulated attack → custom detection → AI-assisted triage → analyst approval → automated containment**

Windows and Linux endpoints attacked from Kali, monitored with Wazuh and Sysmon, and defended by a **Tines SOAR workflow that keeps the analyst in control of containment**.

```mermaid
flowchart LR
    A["Kali attacker<br/>SSH brute force, Meterpreter C2"] --> B["Windows + Linux endpoints<br/>Sysmon, FIM"]
    B --> C["Wazuh<br/>custom rule 100101"]
    C --> D["Tines webhook"]
    D --> E["AI agent triage<br/>AbuseIPDB, VirusTotal"]
    E --> F["Slack report<br/>+ approval form"]
    F -->|Analyst approves| G["Wazuh API<br/>firewall-drop"]
    F -->|Analyst declines| H["No block<br/>analyst keeps control"]
```

- **Custom detection** — rule `100101` correlates 3 SSH failures from one source within 120 seconds (parent rule `5760`, level 10, mapped to **T1110**)<br>
- **Telemetry and FIM** — Windows account events (4720 / 4732 / 4726), SSH failures on Linux, file integrity monitoring on both platforms, dashboards for authentication and account changes<br>
- **C2 simulation** — Metasploit reverse-TCP sessions; post-exploitation (account creation, Run-key persistence) reconstructed from Sysmon process and command-line telemetry<br>
- **SOAR with a human in the loop** — Tines enriches the alert, posts a report to Slack, and blocks via the Wazuh API only after the analyst clicks **Yes**<br>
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
- **Enrichment** — a GeoIP **watchlist** joined to attach country, city and coordinates to each attacker IP<br>
- **Visualization** — a Sentinel **workbook** that plots attack sources on a world map

<details>
<summary><b>▶ The enrichment query</b></summary>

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

</details>

`Microsoft Sentinel` `Azure` `KQL` `Watchlists` `Workbooks` `AMA`

📂 **[View the project →](https://github.com/Amadoundiay/Azure-Sentinel-SOC-Lab)**

---

### 3️⃣ Active Directory Project

**The foundations: a four-VM lab with a domain, a SIEM and adversary simulation**

A VirtualBox lab on a shared NAT network: a **Windows Server 2022** domain controller (`demodomain.local`), a domain-joined **Windows 10** target, **Kali** as the attacker, and an **Ubuntu** server running **Splunk**.

- **Telemetry pipeline** — Sysmon (modular config) and Splunk Universal Forwarder feeding a dedicated `endpoint` index<br>
- **Domain build** — AD DS, OUs and users, domain join, RDP access<br>
- **Attack and analysis** — Crowbar RDP brute force against a domain user, then analysis in Splunk using the `4625` burst and the `4624` success<br>
- **Detection-gap finding** — Atomic Red Team test **T1136.001** (create local account) produced no matching events, which exposed a gap in the logging configuration

<sub>Built while following MyDFIR's lab tutorial, extended with my own analysis.</sub>

`Active Directory` `Splunk` `Sysmon` `Atomic Red Team` `Crowbar` `PowerShell`

📂 **[View the project →](https://github.com/Amadoundiay/Active-Directory-Project)**

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧰 Stack

| Area | Tools |
|------|-------|
| **SIEM and cloud** | ![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![Microsoft Defender](https://img.shields.io/badge/Microsoft_Defender-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white) ![Wazuh](https://img.shields.io/badge/Wazuh-3AABE5?style=flat-square&logoColor=white) ![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white) |
| **Query and scripting** | ![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) |
| **Endpoint and forensics** | ![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=flat-square&logo=windows&logoColor=white) ![KAPE](https://img.shields.io/badge/KAPE-555555?style=flat-square) ![YARA](https://img.shields.io/badge/YARA-FF6B35?style=flat-square) ![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) |
| **Automation** | ![Tines](https://img.shields.io/badge/Tines-6C47FF?style=flat-square) ![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white) |
| **Frameworks and simulation** | ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-E31B23?style=flat-square) ![SIGMA](https://img.shields.io/badge/SIGMA-444444?style=flat-square) ![Atomic Red Team](https://img.shields.io/badge/Atomic_Red_Team-B22222?style=flat-square) ![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white) |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🔍 Investigation Methodology

<div align="center">
<img src="assets/methodology.svg" alt="Seven steps: scope, triage, telemetry, pivot, OSINT, reconstruct, report." width="100%"/>
</div>

<details>
<summary><b>▶ Techniques I lean on</b></summary>

<br/>

| Technique | Where it shows up |
|-----------|-------------------|
| **LogonID correlation** | Rebuilt an entire attacker session in HIGH CPU Observed |
| **Process tree analysis** | Exposed Neshta's `svchost.com` proxy execution chain |
| **Persistence hunting** | IFEO hijacks, rogue services, disguised scheduled tasks, backdoor accounts |
| **Cross-case correlation** | Linked repeat intrusions across the same `MTS` environment |
| **Evidence-bounded scoping** | Says what the telemetry proves and what it does not (for example, unconfirmed exfiltration) |

</details>

<img src="assets/divider.svg" width="100%" alt=""/>

## 📜 Certifications

| Credential | Status |
|-----------|--------|
| CompTIA Security+ | ✅ Completed |
| Microsoft SC-200: Security Operations Analyst | ✅ Completed |
| (ISC)² CC: Certified in Cybersecurity | ✅ Completed |
| TryHackMe SOC Analyst Level 1 (SAL1) | ✅ Completed |
| OSCP (OffSec) | 🎯 In progress |

## 🌍 Community

**MyDFIR Community, Moderator.** I review junior analysts' investigation reports and give structured feedback on methodology and reporting: what the evidence actually supports, where the reasoning jumps, what a client would need to read. I also answer beginner questions and take part in collaborative investigation exercises.

Mentoring forces you to justify every step of an investigation, which is the fastest way to find the holes in your own.

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

**SOC Analyst intern at DefensyLab**: building a Windows/Linux SOC with Wazuh and Sysmon, and automating triage with Tines under human approval.

📩 Open to **SOC Analyst** and **DFIR** roles · remote, Europe, or **Canada** (Francophone Mobility **C16**, LMIA-exempt)

[**Let's connect →**](https://www.linkedin.com/in/ahmadoundiaye)

<sub>CV: [EN](cv/CV_Ahmadou_Ndiaye_EN.pdf) · [FR](cv/CV_Ahmadou_Ndiaye_FR.pdf)</sub>

<sub>More work: [DFIR-Report](https://github.com/Amadoundiay/DFIR-Report) · [SOC-Labs](https://github.com/Amadoundiay/SOC-Labs)</sub>

</div>

<!--
OPTIONAL: contribution snake.
1. Add .github/workflows/snake.yml (included in this package) and run it once from the Actions tab.
2. When the "output" branch exists, delete these comment markers to show it.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Amadoundiay/Amadoundiay/output/github-snake-dark.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Amadoundiay/Amadoundiay/output/github-snake.svg" width="100%"/>
</picture>
</div>
-->
