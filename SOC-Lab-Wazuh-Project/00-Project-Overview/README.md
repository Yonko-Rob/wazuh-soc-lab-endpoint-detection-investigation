# SOC Lab – Wazuh SIEM Endpoint Detection Project

## Overview
This project is a Security Operations Center (SOC) lab built using Wazuh SIEM. It simulates a real-world enterprise environment with endpoint monitoring, malware detection, and authentication failure investigation.

The goal of this project is to demonstrate practical SOC analyst skills including SIEM deployment, endpoint onboarding, log analysis, and incident investigation.

---

## Lab Architecture
- Ubuntu Server (Wazuh Manager + Dashboard)
- Windows 10 Endpoint (Wazuh Agent)
- Microsoft Defender Antivirus
- Wazuh SIEM for log collection and correlation

---

## Core Components
- Wazuh SIEM (Log collection and correlation)
- Windows Security Event Logs
- Microsoft Defender Antivirus logs
- Wazuh Agent (Endpoint monitoring)

---

## Security Scenarios Simulated

### 1. Malware Detection
- EICAR test file executed on Windows endpoint
- Microsoft Defender detected and blocked the file
- Wazuh ingested Defender Operational logs
- Alerts generated and correlated in SIEM

### 2. Brute Force Investigation
- Analysis of Windows Event ID 4625 (failed logons)
- Identification of repeated authentication failures
- Investigation of user targeting and logon patterns

---

## Skills Demonstrated
- SIEM deployment and configuration
- Endpoint security monitoring
- Windows Event Log analysis
- Malware detection validation
- Authentication failure investigation
- SOC incident response workflow

---

## Outcome
This lab demonstrates the ability to build and operate a SIEM environment, monitor endpoint activity, and investigate security incidents using real Windows telemetry data.

---

## Repository Structure
- Environment Setup
- Endpoint Onboarding
- Malware Detection
- Brute Force Investigation
- Key Learnings