# SOC Lab – Wazuh SIEM Endpoint Detection & Investigation

A hands-on Security Operations Center (SOC) lab built with **Wazuh SIEM**, simulating endpoint monitoring, malware detection, and authentication-failure investigation across a Windows/Linux environment.

## Architecture

| Component | Role |
|---|---|
| Ubuntu Server VM | Wazuh Manager, Indexer, and Dashboard (SIEM core) |
| Windows 10 VM | Monitored endpoint, running Wazuh Agent (`WazuhSvc`) and Microsoft Defender Antivirus |

Both VMs are connected on the same virtual network, allowing the Windows endpoint to forward Security Event Logs and Microsoft Defender Operational logs to the Wazuh Manager for correlation and analysis.

Full setup and verification steps: [`01-Environment-Setup/VM-Setup-Notes.md`](SOC-Lab-Wazuh-Project/01-Environment-Setup/VM-Setup-Notes.md)

## Core Components

- **Wazuh SIEM** — log collection, correlation, and dashboard visualization
- **Windows Security Event Logs** — authentication and system telemetry
- **Microsoft Defender Antivirus** — endpoint malware detection, logged via the Windows Defender Operational log
- **Wazuh Agent** — endpoint-side log forwarding, registered and verified running on the Windows 10 VM

Endpoint onboarding details: [`02-Endpoint-Onboarding/`](SOC-Lab-Wazuh-Project/02-Endpoint-Onboarding/)

## Security Scenarios Investigated

### 1. Malware Detection — EICAR Test Case
The EICAR standard antivirus test file was executed on the Windows 10 endpoint. Microsoft Defender detected and blocked it, logging the action to the Windows Defender Operational log, which Wazuh ingested and correlated into alerts.

Full write-up: [`03-Malware-Detection/Investigation-Notes.md`](SOC-Lab-Wazuh-Project/03-Malware-Detection/Investigation-Notes.md)

### 2. Brute-Force Investigation — Event ID 4625
Repeated failed logon attempts (Event ID 4625, Logon Type 2) were generated against the Windows 10 endpoint and analysed for authentication-failure patterns — target user, source system account, workstation name, and attempt frequency — using Wazuh's Threat Hunting dashboard.

Full write-up: [`04-Brute-Force-Investigation/Investigation-Notes.md`](SOC-Lab-Wazuh-Project/04-Brute-Force-Investigation/Investigation-Notes.md)

## Skills Demonstrated

- SIEM deployment and configuration (Wazuh Manager, Indexer, Dashboard)
- Endpoint agent deployment and verification
- Windows Security Event Log analysis (Event ID 4625 and others)
- Microsoft Defender Antivirus log integration and correlation
- Malware detection validation using a controlled EICAR test
- Authentication-failure / brute-force pattern investigation
- Structured incident documentation and reporting

## Key Learnings

A summary of technical and analytical takeaways from the project: [`05-Key-Learnings/SOC-Learning-Summary.md`](SOC-Lab-Wazuh-Project/05-Key-Learnings/SOC-Learning-Summary.md)

## Repository Structure

```
SOC-Lab-Wazuh-Project/
├── 00-Project-Overview/        Project summary and scope
├── 01-Environment-Setup/       VM setup, networking, agent deployment
├── 02-Endpoint-Onboarding/     Wazuh agent installation and verification
├── 03-Malware-Detection/       EICAR test case investigation
├── 04-Brute-Force-Investigation/  Event ID 4625 authentication analysis
└── 05-Key-Learnings/           Summary of skills and takeaways
```
