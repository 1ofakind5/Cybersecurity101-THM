# 🛡️ My Cybersecurity Journey (Blue Team Edition)

Welcome to my central repository for tracking my progress, hands-on labs, and technical notes as I train to become a Defensive Security Analyst.

---

## 👨‍💻 About Me
* 🎯 **Current Focus:** Developing strong fundamentals in infrastructure security, threat analysis, and digital forensics.
* 🚀 **Objective:** Building a solid foundation on TryHackMe to transition into active Security Operations Center (SOC) engineering and Incident Response.
* 🛠️ **Current Lab Environment:** Windows 11 / Linux (Blackwell Architecture Powered Engine)

---

## 📊 TryHackMe Progress Tracker

| Learning Path | Status | Key Defensive Skills Learned |
| :--- | :---: | :--- |
| **Pre-Security** | ✅ 100% | Network traffic flow, Linux system basics, Web architecture |
| **Cyber Security 101** | 🔄 In Progress | Threat landscapes, OSINT verification, Vulnerability identification |

---

## 📚 Technical Reference Notes

Here is a breakdown of the specific rooms and concepts I have documented so far. Click the links below to view my synthesized notes:

### 🔍 Threat Intelligence & OSINT
* [Search Skills](./Search-Skills.md) – Investigating indicators of compromise (IoCs) using Shodan, VirusTotal, and cross-referencing CVE/NVD databases for patch management.
### 🐧 Linux System Administration & Defense
* [Linux Fundamentals](./Linux-Fundamentals.md) – A defensive cheat sheet covering directory navigation, log filtering with grep, and file permission structures.
### 🪟 Windows System Administration & Defense
* [Windows Fundamentals](./Windows-Fundamentals.md) – An endpoint security reference sheet covering core administrative utilities, Registry persistence, and critical Event Viewer IDs for incident triage.
### 🔍 Core Operating System Environments
* [Module 04: Shells & Command Line](./CommandLines.md) – A consolidated reference guide for Windows CMD, Linux shell redirection, and advanced PowerShell object filtering (`Get-Service`) used during live incident triage.
### 🖥️ Windows Security & Enterprise Incident Response
* [Active Directory Basics](./Active-Directory-Basics.md) – A technical reference guide covering AD architecture, domain controllers, Kerberos authentication principles, and defensive enumeration.
* [Investigating Windows (Forensics Case Study)](./Investigating-Windows.md) – A deep-dive Incident Response write-up tracking a live enterprise server compromise. Documents practical tracking of registry persistence, malicious scheduled tasks (`nc.ps1`), credential dumping artifacts (Mimikatz), and firewall audit logging.
### 🖥️ Windows Security & Enterprise Incident Response
* [Hacking with PowerShell (Execution Analysis)](./Hacking-with-Powershell.md) – An auditing reference guide analyzing file transfer cmdlets (`Invoke-WebRequest`), in-memory execution via `Invoke-Expression` (IEX), and the high-priority Event IDs (4104/4103) required to hunt for malicious PowerShell scripts.
### 🌐 Network Fundamentals & Packet Analysis
* [Networking & Traffic Analysis](./Networking.md) – A technical guide covering TCP/IP vs OSI layers, secure protocol transitions (HTTP/HTTPS, Telnet/SSH), traffic analysis with Wireshark and Tcpdump, and network discovery using Nmap.
### 🔐 Cryptosystem
* [RSA Sequential Prime Generation Flaw (`q = primo(p)`)](./Cryptosystem.md) – Technical analysis of an RSA key generation flaw where prime factors are chosen sequentially, enabling instant key factorization via Fermat's algorithm.
## 📂 Security Modules
* [Cryptography](./Cryptography.md) – Overview of public-key infrastructure, hash functions, and password auditing methodology with John the Ripper.
### 🎯 Exploitation Basics
* [Exploitation Basics](./Exploitation-Basics.md) – Technical reference documenting framework architecture (Metasploit/Meterpreter), client-side hyperlink flaws (CVE-2024-21413), and forensic detection standards for SMBv1 buffer overflows (MS17-010).
### 🌐 Web Hacking & Application Security
* [Web Hacking & Application Security](./Web-Hacking.md) – Technical reference covering HTTP protocol architecture, client-side JavaScript execution context, SQL injection mechanics, and proxy-based vulnerability analysis with Burp Suite.
### 🛠️ Offensive Security Tooling
* [Offensive Security Tooling](./Offensive-Security-Tooling.md) – Technical reference covering execution mechanics, SIEM log telemetry (Event ID 4625, HTTP 404/403 spikes), and defensive mitigations for brute-forcing (Hydra), web enumeration (Gobuster), SQL injection (SQLMap), and shell process lineage detection.
### 🛡️ Defensive Security
* [Defensive Security](./Defensive-Security.md) – Technical reference covering SOC tiering and alert triage, digital forensics evidence handling (chain of custody, volatile data acquisition), NIST/SANS incident response lifecycle, and log source correlation across system, application, and security logs.
### 🛡️ Security Solutions & Threat Detection
* [Security Solutions](./Security-Solutions.md) – A layered defense reference covering perimeter filtering (firewalls), centralized log correlation (SIEM), signature/anomaly-based intrusion detection (IDS), proactive weakness identification (vulnerability scanning), and hands-on Snort rule writing.
### 🛡️ Defensive Security Tooling
* [Defensive Security Tooling](./Defensive-Security-Tooling.md) – A malware analysis and triage reference covering static capability detection (CAPA), data decoding and deobfuscation (CyberChef), and dedicated reverse-engineering environments for Linux and Windows (REMnux, FlareVM).
### 🕸️ OWASP Top 10 (2025)
* [OWASP Top 10 (2025)](./OWASP.md) – An application security reference covering broken authentication and access control (IAAA Failures), insecure architecture and business logic (Application Design Flaws), and weak protection of sensitive data (Insecure Data Handling).
### 🎣 Phishing Simulation
* [Phishing Simulation](./Phishing-Simulation.md) – Covers phishing detection, suspicious email analysis, true-positive classification, incident response, alert resolution, and defensive security controls.
### 🛡️ Core SOC Solutions
* [Core SOC Solutions](./Core-SOC-Solutions.md) – A technical learning reference covering EDR, SIEM, Splunk, Elastic Stack, and SOAR, including endpoint telemetry, centralized log monitoring, security investigations, detection workflows, and automated incident response.
### 🛡️ Cyber Defence Frameworks
* [Cyber Defence Frameworks](./Cyber-Defence-Frameworks.md) – A technical learning reference covering the Pyramid of Pain, Cyber Kill Chain, Unified Kill Chain, and MITRE ATT&CK, including indicator ranking, intrusion phase mapping, technique correlation, and hands-on SOC challenges.
### 🪝Phishing Analysis
* [Phishing Analysis](./Phishing-Analysis.md) – A technical learning reference covering email structure, phishing indicators, investigation tooling, and email authentication, including header forensics, attachment analysis, campaign reconstruction, and live SOC incident triage.
### 🛜 Network Traffic Analysis
* [Network Traffic Analysis](./Network-Traffic-Analysis.md) – A technical learning reference covering traffic collection and observability, Wireshark packet and display-filter operations, anomaly detection, and network forensics with NetworkMiner, including scan fingerprinting, tunnelling detection, and artefact extraction.
### 🕸️ Web Security Monitoring
* [Web Security Monitoring](./Web-Security-Monitoring.md) – A SOC-oriented learning reference covering web fundamentals and common risks, detection of web attacks through log and traffic analysis, web shell identification via file system and network telemetry, and DDoS attack recognition with mitigation strategies.
### 🖥️ Windows Security Monitoring
* [Windows Security Monitoring & Threat Detection](./windows-security-monitoring.md) – Comprehensive reference documenting Windows Event Log architecture, key detection Event IDs (4624, 4688, 4104, 7045), and behavioral analysis for initial access, execution, and persistence mechanisms.
### 🐧 Linux Security Monitoring
* [Linux Security Monitoring](./Linux-Security-Monitoring.md) – A SOC-oriented learning reference covering Linux log sources and triage, detection of initial access and exploitation, post-exploitation persistence and privilege escalation, and recognition of lateral movement, exfiltration, and anti-forensics across the Linux attack lifecycle.
### 🦠 Malware Concepts for SOC
* [Malware Concepts for SOC](./Malware-Concepts-for-SOC.md) – A SOC-oriented learning reference covering malware classification and taxonomy, safe static and dynamic file analysis techniques, detection of Living Off the Land (LotL) attacks abusing legitimate Windows tools, and practical hands-on tracing of malware infection sources.
### 🛠️ Threat Analysis Tools
* [Threat Analysis Tools](./Threat-Analysis-Tools.md) – A SOC-oriented learning reference covering cyber threat intelligence frameworks and standards, enrichment of file and hash artefacts, investigation of IP and domain infrastructure using OSINT, and the synthesis of disparate indicators into actionable threat intelligence.
### 🛡️ SIEM Triage for SOC
* [SIEM Triage for SOC](./SIEM-Triage-for-SOC.md) – A SOC-oriented learning reference covering SIEM log ingestion and correlation, alert triage workflows in Splunk (SPL) and Elastic (KQL/Kibana), hands-on ELK incident investigation, and end-to-end compromised host triage with timeline reconstruction.

---

## ⚙️ Core Toolset & Technologies
Below are the defensive tools and platforms I am getting hands-on experience with during my training:

* **Threat Intel & Scouting:** VirusTotal (Malware/Hash analysis), Shodan, NVD/CVE Databases
* **Network Defense & Analysis:** Wireshark (Traffic analysis), Nmap (Asset discovery)
* **Environments:** Learn on Demand Labs, TryHackMe Blue Team Labs, Local Virtual Machines
