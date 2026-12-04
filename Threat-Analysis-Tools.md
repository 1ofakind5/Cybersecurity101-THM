# 🛠️ Threat Analysis Tools

A learning module covering how Security Operations Center (SOC) analysts leverage threat intelligence and enrichment tools to strengthen their investigations. It focuses on understanding intelligence frameworks, enriching file and hash artefacts, investigating IP and domain indicators, and distilling raw data into actionable intelligence.

## 🎯 Learning Objectives

By completing this module, I developed an understanding of how SOC teams:

- Explain the core concepts of cyber threat intelligence (CTI) and the relevant standards and frameworks used in the industry.
- Enrich file and hash artefacts using open-source threat intelligence to determine their reputation and history.
- Investigate IP addresses and domains to uncover infrastructure insights and assess their risk.
- Extract insights from a set of flagged artefacts and distil that information into usable, actionable threat intelligence.

## 🗺️ Module Roadmap

| Topic | Main Focus | Practical SOC Value |
| :--- | :--- | :--- |
| **Intro to Cyber Threat Intel** | CTI concepts, standards, and frameworks | Understand the strategic value of intelligence and how to structure it |
| **File and Hash Threat Intel** | Enriching file artefacts | Quickly determine if a file is known-malicious and pivot to further context |
| **IP and Domain Threat Intel** | Enriching network artefacts | Assess the reputation of infrastructure and uncover related threats |
| **Invite Only** | Hands-on intelligence gathering | Synthesise multiple data points into a cohesive threat assessment |

---

## 📑 Detailed Topics

### 1. Intro to Cyber Threat Intel

**Intro to Cyber Threat Intel** establishes the foundation of threat intelligence. It moves beyond simply looking up an IP address to explaining the intelligence lifecycle, the difference between tactical, operational, and strategic intelligence, and the frameworks (like MITRE ATT&CK) used to structure and share information.

#### Core CTI Concepts

| Concept | Description |
| :--- | :--- |
| **Intelligence Lifecycle** | Direction, Collection, Processing, Analysis, Dissemination, and Feedback. |
| **Tactical Intelligence** | Immediate, specific indicators (IPs, hashes) used for blocking and alerting. |
| **Operational Intelligence** | Context about specific campaigns, threat actors, and their motivations. |
| **Strategic Intelligence** | High-level trends and risks used for long-term decision-making. |
| **STIX/TAXII** | Standards for formatting and transporting threat intelligence data. |
| **MITRE ATT&CK** | A knowledge base of adversary tactics and techniques based on real-world observations. |

#### Defensive Application

- Understanding the intelligence lifecycle ensures data is not just collected but properly analysed and disseminated to the right stakeholders.
- Using frameworks like MITRE ATT&CK helps map indicators to specific adversary behaviours, moving from "what" to "how."
- Recognising the difference between intelligence and data prevents "analysis paralysis" from raw, uncontextualized feeds.

---

### 2. File and Hash Threat Intel

**File and Hash Threat Intel** focuses on enriching artefacts related to files. When a suspicious file is found, analysts use hashes (MD5, SHA256) and other file properties to query threat intelligence platforms (like VirusTotal, MalwareBazaar) to understand its reputation and behaviour.

#### Enrichment Techniques

| Artefact | Enrichment Method | Analyst Note |
| :--- | :--- | :--- |
| **Hash** | Query VirusTotal or hybrid-analysis for detection ratios and sandbox reports. | The fastest way to identify known malware. |
| **File Name/Path** | Search for known malicious file names or paths (e.g., `C:\Windows\Temp\update.exe`). | Can reveal patterns of specific malware families. |
| **Imports/Exports** | Analyse the PE header to see which Windows APIs the file calls. | Can indicate capabilities (e.g., networking, encryption). |
| **Strings** | Look for embedded URLs, IPs, or commands. | Provides immediate pivoting opportunities. |

#### Defensive Application

- Enriching a hash with threat intelligence can instantly provide a verdict, saving hours of manual analysis.
- Pivoting from a file hash to associated network indicators (C2 domains) allows for proactive blocking.
- Understanding file metadata (e.g., compilation timestamps) can help identify if a file was recently created and likely part of an active campaign.

---

### 3. IP and Domain Threat Intel

**IP and Domain Threat Intel** shifts the focus to network artefacts. It teaches analysts how to investigate IP addresses and domains using open-source intelligence (OSINT) to uncover infrastructure details, hosting providers, geolocation, and historical data.

#### Enrichment Techniques

| Artefact | Enrichment Method | Analyst Note |
| :--- | :--- | :--- |
| **IP Address** | WHOIS, ASN lookup, geolocation, and reputation checks (AbuseIPDB). | Identifies the hosting provider and potential malicious history. |
| **Domain** | WHOIS, DNS records, passive DNS, and SSL certificate transparency. | Can reveal obfuscation techniques like domain fronting or fast flux. |
| **URL** | URLScan.io or VirusTotal to see the page content and redirects. | Useful for analysing phishing sites or malicious download links. |
| **Passive DNS** | Historical DNS records (SecurityTrails, VirusTotal). | Shows what an IP resolved to in the past, revealing infrastructure links. |

#### Defensive Application

- Investigating an IP or domain can reveal a broader campaign infrastructure, allowing for the blocking of entire subnets or related domains.
- Analysing passive DNS can uncover domain generation algorithms (DGAs) or fast-flux networks.
- Geolocation and ASN data can help identify traffic originating from unusual or high-risk regions.

---

### 4. Invite Only

**Invite Only** is a hands-on challenge room that simulates a real-world investigation. It requires the analyst to extract insights from a set of flagged artefacts—combining file, hash, IP, and domain intelligence—and distil that information into a usable threat intelligence report.

#### Investigation Workflow

| Step | Activity |
| :--- | :--- |
| **Initial Triage** | Review the provided artefacts and identify which ones require enrichment. |
| **Artefact Enrichment** | Query multiple intelligence sources for each artefact (hashes, IPs, domains). |
| **Correlation** | Look for links between the artefacts (e.g., a file hash associated with a specific C2 domain). |
| **Analysis** | Determine the nature of the threat, the adversary's likely intent, and the scope of the incident. |
| **Reporting** | Summarise the findings into a clear, actionable intelligence report. |

#### Defensive Application

- Demonstrates how to synthesise disparate pieces of intelligence into a cohesive narrative.
- Highlights the importance of corroborating data from multiple sources to avoid false positives.
- Provides practical experience in producing intelligence that can be used by both technical and non-technical stakeholders.
