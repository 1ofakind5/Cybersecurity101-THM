# 🛡️ SIEM Triage for SOC

A learning module covering how Security Operations Center (SOC) analysts use Security Information and Event Management (SIEM) solutions to detect early warning signs of attacks, investigate security alerts, correlate logs across multiple sources, and build a complete incident timeline.

## 🎯 Learning Objectives

By completing this module, I developed an understanding of how SOC teams:

- Explain how SIEM solutions ingest, normalize, and correlate logs to detect and analyse malicious behaviour.
- Use Splunk to triage alerts, search log data, and investigate malicious activity efficiently.
- Use the Elastic Stack (ELK) to investigate alerts by analysing logs and spotting threats.
- Combine ELK knowledge to reconstruct a multi-stage security incident from raw telemetry.
- Investigate a compromised host end-to-end using SIEM triage methodologies and log correlation.

## 🗺️ Module Roadmap

| Topic | Main Focus | Practical SOC Value |
| :--- | :--- | :--- |
| **Log Analysis with SIEM** | SIEM architecture, log ingestion, and detection logic | Understand how SIEMs turn raw logs into actionable detections |
| **Alert Triage With Splunk** | Splunk search processing language and alert investigation | Efficiently triage alerts and pivot across data sources in Splunk |
| **Alert Triage With Elastic** | Kibana dashboards, Discover, and KQL investigations | Investigate alerts and spot threats using the Elastic Stack |
| **ItsyBitsy** | Hands-on ELK incident investigation | Apply ELK querying skills to reconstruct an active incident |
| **Benign** | Compromised host investigation | Conduct a full host triage workflow and build an incident timeline |

---

## 📑 Detailed Topics

### 1. Log Analysis with SIEM

**Log Analysis with SIEM** establishes the foundation of SIEM operations: how log data from endpoints, network devices, and applications is collected, parsed, normalized, and correlated to surface security incidents. It explains why centralization and correlation are essential for modern SOC operations.

#### Core SIEM Concepts

| Concept | Description | Analyst Note |
| :--- | :--- | :--- |
| **Log Ingestion** | Collecting logs from diverse sources via forwarders/agents. | Garbage in, garbage out—source visibility is critical. |
| **Parsing & Normalization** | Extracting fields and mapping them to a common schema. | Enables cross-source correlation (e.g., matching an IP across firewall and auth logs). |
| **Correlation Rules** | Logic that triggers alerts when specific event patterns occur. | Reduces noise by combining multiple weak signals into one high-fidelity alert. |
| **Dashboards & Visualisation** | Graphical representations of security posture and trends. | Useful for executive reporting and spotting anomalies at a glance. |
| **Retention & Indexing** | Storing logs for fast retrieval during investigations. | Determines how far back an analyst can hunt during an incident. |

#### Defensive Application

- Understanding how detections are written helps analysts tune out false positives and identify coverage gaps.
- Correlating authentication logs with network logs reveals the full story of a compromise, from initial access to lateral movement.
- Centralized logging ensures evidence survives even if an attacker wipes local host logs.

---

### 2. Alert Triage With Splunk

**Alert Triage With Splunk** focuses on using Splunk as a SOC analyst's primary investigation tool. It covers navigating the Splunk interface, writing effective searches using the Search Processing Language (SPL), and following a structured triage workflow to determine whether an alert is a true positive.

#### Splunk Triage Essentials

| Component | Purpose | Example / Note |
| :--- | :--- | :--- |
| **SPL (Search Processing Language)** | Querying and transforming indexed data. | `index=main sourcetype=sysmon EventCode=1` |
| **Sourcetypes** | Categorizing incoming data formats. | Essential for narrowing searches before adding filters. |
| **Pipes (`\|`)** | Chaining commands for data transformation. | `\| stats count by src_ip`, `\| table _time, user, host` |
| **Alerts & Notable Events** | Pre-configured detections surfacing suspicious activity. | Starting point for triage; always validate the underlying event. |
| **Time Range Selection** | Scoping the investigation window. | Start broad around the alert time, then narrow as evidence emerges. |

#### Defensive Application

- Starting with a broad time window and progressively filtering with SPL clauses prevents missing context.
- Pivoting from an alerted IP or username to all associated events builds a timeline in minutes.
- Understanding SPL `stats`, `eval`, and `rex` commands enables rapid enrichment and anomaly detection across large datasets.

---

### 3. Alert Triage With Elastic

**Alert Triage With Elastic** covers the Elastic Stack (Elasticsearch, Logstash, Kibana) from an analyst's perspective. It focuses on using Kibana to investigate alerts, write Kibana Query Language (KQL), and leverage dashboards and Discover views to spot threats.

#### Elastic Triage Essentials

| Component | Purpose | Analyst Note |
| :--- | :--- | :--- |
| **Kibana Discover** | Interactive log exploration and filtering. | The analyst's primary workspace for raw event review. |
| **KQL (Kibana Query Language)** | Querying indexed documents. | `event.action : "login" and user.name : "admin"` |
| **Data Views / Index Patterns** | Defining which indices are searched. | Ensures you are looking at the right data source. |
| **Dashboards** | Pre-built visualisations of security metrics. | Quick situational awareness and pattern spotting. |
| **Alerts & Cases** | Native detection rules and investigation tracking. | Connects detections directly to triage workflows. |

#### Defensive Application

- Field-based filtering in Kibana makes it easy to isolate events for a single host or user across multiple log sources.
- Visualisations (e.g., login attempts over time) quickly reveal brute-force patterns or off-hours activity.
- Saving searches and creating custom dashboards streamlines repeatable triage tasks.

---

### 4. ItsyBitsy

**ItsyBitsy** is a hands-on challenge room that consolidates ELK knowledge into a realistic incident investigation. The analyst must use Kibana to hunt through logs, identify indicators of compromise, and reconstruct what happened during a simulated security event.

#### Investigation Workflow

| Step | Activity |
| :--- | :--- |
| **Review the Alert** | Identify the initial indicator or alert triggering the investigation. |
| **Scope the Data** | Determine relevant indices, timeframes, and hosts. |
| **Query with KQL** | Filter and pivot across log sources to find related events. |
| **Correlate Findings** | Connect authentication, process, and network events into a timeline. |
| **Conclude** | Determine the attack vector, impact, and key indicators. |

#### Defensive Application

- Reinforces the habit of validating every alert against raw logs before escalating.
- Demonstrates how seemingly unrelated events (e.g., a failed login and a file download) combine into a coherent attack narrative.
- Builds confidence in using Kibana under time pressure.

---

### 5. Benign

**Benign** is a challenge room focused on investigating a compromised host. It requires the analyst to perform end-to-end SIEM triage: identifying the compromised asset, determining the initial access vector, mapping attacker actions, and building a detailed incident timeline.

#### Host Compromise Triage

| Phase | Analyst Focus |
| :--- | :--- |
| **Identification** | Which host is compromised, and what alerted on it? |
| **Initial Access** | How did the attacker get in (phishing, vulnerable service, credential abuse)? |
| **Execution & Persistence** | What malicious processes, scheduled tasks, or services were created? |
| **Privilege Escalation** | Did the attacker move from a standard user to admin/root? |
| **Lateral Movement** | Did the host connect to other internal systems? |
| **Exfiltration / Impact** | Was data transferred out, or was ransomware deployed? |
| **Timeline Construction** | Order all events chronologically to tell the complete story. |

#### Defensive Application

- A structured timeline is the core deliverable of incident triage—it supports containment, eradication, and root-cause analysis.
- Correlating process creation logs with network connections reveals command-and-control (C2) activity.
- Documenting the full attack chain helps improve detection rules and close visibility gaps.
